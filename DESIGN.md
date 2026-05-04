# SeeMD — 设计文档

> **版本**: v1.0  
> **日期**: 2026-05-04  
> **配套需求**: REQUIREMENTS.md v2.0

---

## 1. 文件骨架

单文件 `seemd.html` 的内部结构：

```
seemd.html
├── <!DOCTYPE html>
├── <head>
│   ├── <meta>                    # charset, viewport
│   ├── <title>SeeMD</title>
│   ├── <link>                    # KaTeX CSS（CDN，按需生效）
│   └── <style>                   # 全部 CSS（内嵌）
│       ├── CSS 变量（亮色）
│       ├── CSS 变量（暗色）
│       ├── 布局
│       ├── 标签页栏
│       ├── 内容区 / 排版
│       ├── 大纲面板
│       ├── 搜索栏
│       ├── 底栏
│       └── 工具类 / 动画
├── <body>
│   ├── #app
│   │   ├── #toolbar             # 顶栏
│   │   ├── #tab-bar             # 标签页栏
│   │   ├── #main
│   │   │   ├── #content         # 渲染/源码内容
│   │   │   └── #outline-panel   # 大纲面板
│   │   ├── #search-bar          # 搜索栏（默认隐藏）
│   │   ├── #status-bar          # 底栏
│   │   ├── #drop-overlay        # 拖拽视觉反馈层
│   │   └── #empty-state         # 无文件时的引导页
│   └── <!-- 拖拽层 -->
└── <script>
    ├── [Marked 库]               # Phase 1: CDN; Phase 2: 内嵌
    ├── [Highlight.js 库]         # Phase 2: CDN 按需
    ├── 状态管理模块
    ├── 文件处理模块
    ├── 标签页模块
    ├── 渲染模块
    ├── 主题模块
    ├── 大纲模块（Phase 2）
    ├── 搜索模块（Phase 2）
    ├── 快捷键模块（Phase 2）
    └── 应用入口（初始化 + 事件绑定）
```

---

## 2. 架构概览

### 2.1 分层架构

```
┌─────────────────────────────────────────┐
│               UI Layer                   │  ← DOM 操作、事件绑定
│  toolbar | tab-bar | content | outline   │
├─────────────────────────────────────────┤
│           Module Layer                   │  ← 业务逻辑
│  Tabs | Renderer | Theme | Search | ...  │
├─────────────────────────────────────────┤
│           State Layer                    │  ← 单一数据源
│  state { tabs, activeTabId, theme, ... } │
├─────────────────────────────────────────┤
│           Platform                      │
│  FileReader API | localStorage | DOM     │
└─────────────────────────────────────────┘
```

**原则**：
- 单向数据流：State 变化 → UI 重新渲染
- 模块之间不直接调用，通过 State 通信
- 每个模块只操作自己负责的 DOM 区域

### 2.2 模块依赖关系

```
                    ┌──────┐
                    │ App  │ (入口，组装一切)
                    └──┬───┘
        ┌──────────────┼──────────────┐
        ▼              ▼              ▼
   ┌─────────┐   ┌──────────┐   ┌──────────┐
   │  State  │◄──│  Events  │   │   UI     │
   │ (数据)   │   │ (事件总线) │   │ (DOM渲染) │
   └────┬────┘   └──────────┘   └────┬─────┘
        │                            │
   ┌────┴────────────────────────────┤
   │        Business Modules         │
   │  ┌──────┐ ┌────────┐ ┌───────┐ │
   │  │ Tabs │ │Renderer│ │ Theme │ │
   │  └──────┘ └────────┘ └───────┘ │
   │  ┌──────┐ ┌────────┐ ┌───────┐ │
   │  │Search│ │Outline │ │FileIO │ │
   │  └──────┘ └────────┘ └───────┘ │
   └────────────────────────────────┘
```

State 是全局单例，所有模块读写同一个 State 对象。

---

## 3. 状态管理

### 3.1 数据结构

```javascript
const state = {
  // === 标签页 ===
  tabs: [
    // {
    //   id: "tab_1714857600_0",       // 唯一 ID（时间戳+序号）
    //   name: "README.md",            // 文件名
    //   content: "# Hello\n...",      // 原始文本
    //   dirty: false,                 // 未使用（为未来保留）
    // }
  ],
  activeTabId: null,                  // 当前激活标签页 ID

  // === 主题 ===
  theme: "auto",                      // "auto" | "light" | "dark"

  // === 视图 ===
  viewMode: "render",                 // "render" | "source" | "split"

  // === 面板 ===
  outlineVisible: true,               // 大纲面板显隐
  searchVisible: false,               // 搜索栏显隐

  // === 排版 ===
  fontSize: 16,                       // 基础字号
  fontFamily: "sans",                 // "sans" | "serif"
  contentWidth: 800,                  // 内容最大宽度(px)

  // === 搜索状态 ===
  searchQuery: "",
  searchResults: [],                  // 当前文档的匹配项索引
  searchIndex: -1,                    // 当前高亮第几个
};
```

### 3.2 变更通知

不引入完整响应式框架，使用简单的 **发布/订阅** 模式：

```javascript
const bus = {
  _listeners: {},

  on(event, fn) {
    (this._listeners[event] ??= []).push(fn);
  },

  off(event, fn) {
    const arr = this._listeners[event];
    if (arr) this._listeners[event] = arr.filter(f => f !== fn);
  },

  emit(event, data) {
    (this._listeners[event] ?? []).forEach(fn => fn(data));
  },
};
```

**事件列表**：

| 事件 | 触发时机 | 携带数据 |
|------|---------|---------|
| `tab:added` | 新增标签页 | `{ tab }` |
| `tab:removed` | 关闭标签页 | `{ tabId }` |
| `tab:activated` | 切换标签页 | `{ tabId }` |
| `tab:reordered` | 拖拽排序 | `{ tabs }` |
| `theme:changed` | 主题切换 | `{ theme }` |
| `view:changed` | 视图模式切换 | `{ mode }` |
| `content:rendered` | 渲染完成 | `{ tabId }` |
| `search:updated` | 搜索更新 | `{ query, results, index }` |
| `state:loaded` | 状态恢复 | — |

### 3.3 持久化

```javascript
const STORAGE_KEY = "seemd_state";

function saveState() {
  const slim = {
    tabs: state.tabs.map(t => ({
      id: t.id,
      name: t.name,
      content: t.content,   // 保存原始文本以便恢复
    })),
    activeTabId: state.activeTabId,
    theme: state.theme,
    viewMode: state.viewMode,
    fontSize: state.fontSize,
    fontFamily: state.fontFamily,
    contentWidth: state.contentWidth,
  };
  localStorage.setItem(STORAGE_KEY, JSON.stringify(slim));
}

function loadState() {
  const raw = localStorage.getItem(STORAGE_KEY);
  if (!raw) return false;
  try {
    const saved = JSON.parse(raw);
    // 合并到 state ...
    return true;
  } catch { return false; }
}
```

> 注：关闭标签页需用户手动操作。刷新恢复上次打开的所有标签页（包括未手动关闭的）。

---

## 4. 核心模块设计

### 4.1 TabManager — 标签页管理

**职责**：标签页的增删改查、激活切换、拖拽排序、DOM 渲染。

**接口**：

```javascript
const TabManager = {
  // 添加标签页（若同名已存在则激活已有）
  add(name, content) → tabId,

  // 移除标签页，返回下一个激活的 tabId
  remove(tabId) → nextTabId | null,

  // 激活标签页
  activate(tabId),

  // 获取当前激活标签页
  getActive() → tab | null,

  // 重排（拖拽后调用）
  reorder(fromIndex, toIndex),

  // === 内部 ===
  renderTabBar(),        // 重新渲染标签页栏 DOM
  bindDragEvents(),      // 绑定标签页拖拽事件
};
```

**标签页拖拽算法**：

```
dragstart: 记录 dragIndex, 设置 dataTransfer
dragenter: 计算目标位置, 重排 tabs 数组并重渲染
dragend:   清理拖拽状态
```

原理：每次 `dragenter` 时，判断鼠标在目标标签页的左半还是右半，决定插入位置，实时移动 DOM 元素（不改变数组，纯 CSS transform 实现视觉反馈），`drop` 时才真正更新 `state.tabs` 顺序。

简化为 MVP：`dragstart` / `drop` 两个事件即可，拖拽过程用 CSS `opacity` 反馈。

**标签页关闭逻辑**：

```
关闭当前 → 激活右侧邻居 → 无右侧则激活左侧 → 无左侧则清空
```

### 4.2 FileHandler — 文件处理

**职责**：监听拖拽事件，校验文件类型，用 FileReader 读取内容，交给 TabManager。

**接口**：

```javascript
const FileHandler = {
  init(),           // 绑定 document 级拖拽事件
  handleDrop(event), // 处理 drop 事件
  readFile(file),   // 读取单个文件 → Promise<{name, content}>
};
```

**拖拽流程**：

```
用户拖拽文件进入窗口
  ↓
dragover: preventDefault() + 显示 drop-overlay（蓝色边框呼吸动画）
  ↓
dragleave: 隐藏 drop-overlay
  ↓
drop: 
  1. 隐藏 drop-overlay
  2. 提取 files = e.dataTransfer.files
  3. 过滤：仅保留 .md / .markdown
  4. 逐文件 FileReader.readAsText()
  5. TabManager.add(name, content)
  6. 如果是第一个文件 → activate
  7. saveState()
```

**文件校验**：

```javascript
function isMarkdown(file) {
  return /\.(md|markdown)$/i.test(file.name);
}
```

**拖拽视觉反馈**：

```css
#drop-overlay {
  position: fixed; inset: 0;
  pointer-events: none;
  border: 4px dashed var(--color-accent);
  background: var(--color-drop-bg);
  opacity: 0;
  transition: opacity 0.15s;
  z-index: 9999;
}
#drop-overlay.active { opacity: 1; }
```

### 4.3 Renderer — Markdown 渲染

**职责**：将 Markdown 文本转 HTML，做后处理（锚点、代码高亮等），插入 DOM。

**接口**：

```javascript
const Renderer = {
  render(tabId),                    // 渲染指定标签页
  renderCurrent(),                  // 渲染当前激活标签页
  renderSource(tabId),              // 渲染源码视图
  postProcess(containerEl),         // DOM 后处理
  // 内部
  mdToHtml(markdown) → string,
  addAnchorIds(containerEl),
  highlightCodeBlocks(containerEl),
  renderMermaidBlocks(containerEl), // Phase 2
  renderMathBlocks(containerEl),    // Phase 2
};
```

**渲染管线**：

```
原始 Markdown 文本
  ↓
marked.parse(text)           ← 核心转换
  ↓
HTML 字符串
  ↓
插入 #content.innerHTML
  ↓
后处理（遍历 DOM）:
  1. 给每个 h1-h6 添加 id 锚点
  2. <pre><code> 套 highlight.js 外壳
  3. 表格添加 wrapper 实现横向滚动
  4. 图片添加 loading="lazy"
  5. 外部链接 target="_blank" rel="noopener"
  6. [Phase 2] Mermaid 代码块 → <div class="mermaid">
  7. [Phase 2] 数学公式 $$...$$ → KaTeX 渲染
  ↓
emit("content:rendered", { tabId })
```

**marked.js 配置**：

```javascript
marked.setOptions({
  gfm: true,
  breaks: false,       // 单个换行不转 <br>
  pedantic: false,
  sanitize: false,      // Phase 2 加 DOMPurify
  smartLists: true,
  smartypants: true,
  highlight: null,      // Phase 1 不配置，Phase 2 用 hljs
});
```

**锚点生成**：

```javascript
function addAnchorIds(container) {
  container.querySelectorAll("h1,h2,h3,h4,h5,h6").forEach(h => {
    const id = h.textContent
      .toLowerCase()
      .replace(/[^\w\u4e00-\u9fff]+/g, "-")
      .replace(/(^-|-$)/g, "");
    h.id = id;
    // 插入锚点链接 <a class="anchor" href="#id">#</a>
    const anchor = document.createElement("a");
    anchor.className = "anchor";
    anchor.href = `#${id}`;
    anchor.textContent = "#";
    h.prepend(anchor);
  });
}
```

### 4.4 ThemeManager — 主题管理

**职责**：监听系统主题变化，切换亮色/暗色，持久化选择。

**接口**：

```javascript
const ThemeManager = {
  init(),
  setTheme(mode),        // "auto" | "light" | "dark"
  getEffectiveTheme(),   // 解析 auto → light/dark
  toggle(),              // light ↔ dark
};
```

**实现**：

- 通过 `document.documentElement.dataset.theme` 控制
- CSS 变量用属性选择器切换：`[data-theme="dark"] { --bg: #1a1a2e; }`
- 系统主题监听：`window.matchMedia('(prefers-color-scheme: dark)')`

**主题状态机**：

```
         ┌──────────┐
    ┌───►│  light   │◄──── toggle
    │    └─────┬────┘
    │          │ toggle
    │    ┌─────▼────┐
    │    │   dark   │
    │    └──────────┘
    │
    └──── auto ────► 跟随系统，首次加载默认此模式
```

auto 模式下，CSS 用 `prefers-color-scheme` 媒体查询自动适配，无需 JS 干预。

### 4.5 Outline — 大纲导航（Phase 2）

**职责**：扫描渲染后的 DOM 标题层级，构建树形大纲，点击跳转，滚动高亮。

**接口**：

```javascript
const Outline = {
  build(tabId),         // 扫描标题 → 生成大纲 DOM
  render(),             // 渲染大纲面板
  scrollToHeading(id),  // 平滑滚动到指定标题
  updateActive(),       // 滚动时高亮当前标题（scroll spy）
};
```

**扫描算法**：

```
querySelectorAll("h1,h2,h3,h4,h5,h6") → 遍历
  ↓
  维护一个栈 [root]
  ↓
  遇到标题 h，弹出栈中层级 >= h 的项
  将 h 挂到栈顶的 children
  将 h 压入栈
  ↓
  得到树形结构 → 递归渲染为嵌套 <ul>
```

**Scroll Spy**：用 IntersectionObserver 监听标题元素进入/离开视口，更新大纲高亮。

### 4.6 Search — 页面内搜索（Phase 2）

**职责**：在渲染后的当前文档中搜索文本，高亮匹配项，导航跳转。

**接口**：

```javascript
const Search = {
  open(),               // 显示搜索栏，聚焦输入框
  close(),              // 隐藏搜索栏，清除高亮
  search(query),        // 执行搜索
  next(),               // 跳到下一个匹配
  prev(),               // 跳到上一个匹配
};
```

**搜索算法**：

```
1. 清除上一次高亮
2. 获取 #content 的 textContent
3. 用 indexOf 循环查找所有匹配位置
4. 对每个匹配位置，用 Range API 在文本节点中定位
5. 包裹 <mark class="search-highlight"> 标签
6. 记录所有高亮元素到 state.searchResults
7. 第一个高亮设为 .active
8. 首次匹配滚动到视口内
```

**高亮 CSS**：

```css
mark.search-highlight {
  background: var(--color-search-highlight);
  color: inherit;
  border-radius: 2px;
}
mark.search-highlight.active {
  background: var(--color-search-active);
  outline: 2px solid var(--color-accent);
}
```

### 4.7 Keyboard — 快捷键（Phase 2）

**职责**：全局键盘事件监听，分发到对应模块。

**接口**：

```javascript
const Keyboard = {
  init(),
  bind(combo, handler),     // 注册快捷键
  unbind(combo),
};
```

**快捷键映射**：

```javascript
const SHORTCUTS = {
  "Ctrl+o":        () => FileHandler.openDialog(),
  "w":    {ctrl: true, handler: () => TabManager.remove(state.activeTabId)},
  "Tab": {ctrl: true, handler: () => TabManager.activateNext()},
  "Shift+Tab": {ctrl: true, handler: () => TabManager.activatePrev()},
  "d":    {ctrl: true, handler: () => ThemeManager.toggle()},
  "f":    {ctrl: true, handler: () => Search.open()},
  "Escape":        () => Search.close(),
  "Enter": {inSearch: true, handler: () => Search.next()},
  "Shift+Enter": {inSearch: true, handler: () => Search.prev()},
  "=":    {ctrl: true, handler: () => changeFontSize(+1)},
  "-":    {ctrl: true, handler: () => changeFontSize(-1)},
  "0":    {ctrl: true, handler: () => resetFontSize()},
  "F11":           () => document.documentElement.requestFullscreen(),
  "b":    {ctrl: true, handler: () => toggleOutline()},
  "\\":   {ctrl: true, handler: () => toggleOutline()},
  "s":    {ctrl: true, shift: true, handler: () => toggleViewMode()},
};
```

---

## 5. CSS 设计

### 5.1 CSS 变量体系

```css
:root {
  /* === 颜色 === */
  --color-bg:            #ffffff;
  --color-bg-secondary:  #f8f9fa;
  --color-text:          #1a1a2e;
  --color-text-secondary:#6c757d;
  --color-border:        #e9ecef;
  --color-accent:        #4a9eff;
  --color-accent-hover:  #3a8eef;

  /* === 排版 === */
  --font-sans:   "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  --font-serif:  "Georgia", "Times New Roman", serif;
  --font-mono:   "JetBrains Mono", "Fira Code", "Cascadia Code", monospace;
  --font-size:   16px;
  --line-height: 1.75;
  --content-width: 800px;

  /* === 间距 === */
  --space-xs:  4px;
  --space-sm:  8px;
  --space-md:  16px;
  --space-lg:  24px;
  --space-xl:  32px;

  /* === 圆角 === */
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;

  /* === 阴影 === */
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.08);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.1);

  /* === 代码块 === */
  --color-code-bg:       #f4f5f7;
  --color-code-text:     #1a1a2e;
  --color-inline-code:   #e83e8c;

  /* === 表格 === */
  --color-table-border:  #dee2e6;
  --color-table-stripe:  #f8f9fa;
  --color-table-header:  #e9ecef;

  /* === 搜索 === */
  --color-search-highlight: #ffd54f;
  --color-search-active:    #ffab00;

  /* === 拖拽 === */
  --color-drop-bg: rgba(74, 158, 255, 0.08);

  /* === 滚动条 === */
  --color-scrollbar:       #c1c1c1;
  --color-scrollbar-hover: #a1a1a1;
}

/* 暗色主题 */
[data-theme="dark"] {
  --color-bg:            #1a1a2e;
  --color-bg-secondary:  #16213e;
  --color-text:          #e0e0e0;
  --color-text-secondary:#a0a0a0;
  --color-border:        #2a2a4a;
  --color-accent:        #5badff;
  --color-accent-hover:  #7bbfff;
  --color-code-bg:       #0f3460;
  --color-code-text:     #e0e0e0;
  --color-inline-code:   #f78c6c;
  --color-table-border:  #2a2a4a;
  --color-table-stripe:  #1e2a4a;
  --color-table-header:  #233056;
  --color-scrollbar:       #444;
  --color-scrollbar-hover: #555;
  --color-drop-bg: rgba(91, 173, 255, 0.12);
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.3);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.4);
}
```

### 5.2 布局系统

使用 CSS Grid 作为主布局：

```css
#app {
  display: grid;
  grid-template-rows: auto auto 1fr auto;
  grid-template-columns: 1fr;
  height: 100vh;
  overflow: hidden;
}

/* 内容区 + 大纲 */
#main {
  display: grid;
  grid-template-columns: 1fr auto;  /* 内容 | 大纲 */
  overflow: hidden;
}

/* 大纲隐藏时 */
#main.outline-hidden {
  grid-template-columns: 1fr;
}
```

**层级**：

```
#app (100vh grid)
├── #toolbar          height: 40px
├── #tab-bar          height: 36px
├── #main             flex: 1
│   ├── #content      overflow-y: auto
│   └── #outline      width: 240px
└── #status-bar       height: 28px
```

### 5.3 响应式策略

- 宽度 < 768px：大纲面板自动隐藏，可作为抽屉滑出
- 宽度 < 480px：标签页标题截断为 80px + "..."
- 代码块和表格：`max-width: 100%; overflow-x: auto`
- 图片：`max-width: 100%; height: auto`

---

## 6. 第三方库集成

### 6.1 Phase 1（离线可用）

| 库 | 集成方式 | 加载时机 |
|----|---------|---------|
| marked.js | CDN `<script>` | 页面加载 |

```html
<script src="https://cdn.jsdelivr.net/npm/marked@12/marked.min.js"></script>
```

如果 CDN 失败 → 显示错误提示："marked.js 加载失败，请检查网络"

### 6.2 Phase 2（离线可用 / 按需加载）

| 库 | 集成方式 | 加载时机 |
|----|---------|---------|
| marked.js | 内嵌 Base64 | 页面加载 |
| highlight.js | 内嵌（精简语言包） | 页面加载 |
| Mermaid | 动态 `<script>` 加载 | 检测到 ` ```mermaid` |
| KaTeX | 动态 `<link>` + `<script>` | 检测到 `$$` 或 `$` |

**按需加载实现**：

```javascript
const lazyLoaders = {
  mermaid: {
    loaded: false,
    loading: false,
    css: null,
    async load() {
      if (this.loaded) return;
      if (this.loading) return this._promise;
      this.loading = true;
      this._promise = new Promise((resolve, reject) => {
        const script = document.createElement("script");
        script.src = "https://cdn.jsdelivr.net/npm/mermaid@10/dist/mermaid.min.js";
        script.onload = () => { this.loaded = true; resolve(); };
        script.onerror = reject;
        document.head.appendChild(script);
      });
      return this._promise;
    },
  },
  katex: { /* 类似结构 */ },
};
```

**检测函数**：

```javascript
function hasMermaid(content) {
  return /```mermaid/.test(content);
}
function hasMath(content) {
  return /\$\$[\s\S]*?\$\$|\$[^$]+\$/.test(content);
}
```

---

## 7. 关键交互流程

### 7.1 首次打开页面

```
DOMContentLoaded
  ↓
1. loadState() — 尝试恢复上次状态
  ↓
2. 如果有保存的标签页 → 恢复 + 渲染
  ↓
3. 如果没有 → 显示 #empty-state 引导："拖拽 .md 文件到此处打开"
  ↓
4. ThemeManager.init()
  ↓
5. FileHandler.init()
  ↓
6. [Phase 2] Keyboard.init()
```

### 7.2 拖入文件 → 渲染

```
用户拖入 README.md
  ↓
FileHandler.handleDrop()
  ↓ TabManager.add("README.md", content)
  ├─ 追加到 state.tabs
  ├─ 设 state.activeTabId = 新 ID
  ├─ renderTabBar()
  └─ Renderer.render(tabId)
       ├─ mdToHtml(content)
       ├─ content.innerHTML = html
       ├─ postProcess(content)
       └─ [Phase 2] Outline.build()
  ↓
saveState()
```

### 7.3 切换标签页

```
用户点击 "CHANGES.md" 标签
  ↓
TabManager.activate(tabId)
  ├─ state.activeTabId = tabId
  ├─ 更新标签页激活样式
  └─ Renderer.renderCurrent()
       ├─ 获取 state 中该 tab 的 content
       ├─ 如果已缓存渲染结果 → 直接用
       ├─ 否则 → 完整渲染管线
       └─ [Phase 2] Outline.build()
```

---

## 8. 性能设计

### 8.1 渲染缓存

```javascript
// 每个标签页缓存渲染后的 HTML
state.tabs[i]._cached = {
  html: "...",            // 渲染后的 HTML 字符串
  outlines: [...],        // 标题数组（Phase 2）
};

// 切换回来时直接 innerHTML = cached.html，跳过 marked.parse()
```

缓存失效条件：标签页内容变化时清除（当前版本内容不变，实际不会失效）。

### 8.2 代码高亮延迟

```javascript
// 先渲染，再高亮，避免阻塞首屏
function postProcess(container) {
  // 同步操作
  addAnchorIds(container);
  wrapTables(container);

  // 异步操作（requestIdleCallback / setTimeout）
  requestIdleCallback(() => {
    highlightCodeBlocks(container);
  });

  // Phase 2 更重的操作
  requestIdleCallback(() => {
    renderMermaidBlocks(container);
    renderMathBlocks(container);
  });
}
```

### 8.3 大文件策略

- 文件 > 500KB：显示提示 "文件较大，渲染可能需要几秒"
- 文件 > 2MB：拒绝渲染，提示 "文件过大 (>2MB)，建议用编辑器打开"
- 渲染超时：5 秒未完成则中断并报错

---

## 9. 文件大小估算

| 部分 | Phase 1 | Phase 2 |
|------|---------|---------|
| HTML 骨架 | ~1KB | ~1KB |
| CSS 样式 | ~5KB | ~8KB |
| JS 逻辑 | ~8KB | ~20KB |
| marked.js (CDN) | 0 (外部) | ~35KB (内嵌) |
| highlight.js (CDN) | 0 | ~120KB (内嵌精简) |
| **总计** | **~14KB** | **~184KB** |

Phase 1 的 `seemd.html` 不到 15KB，极其轻量。

---

## 10. 空状态 / 错误处理

### 空状态（无打开文件）

```html
<div id="empty-state">
  <div class="empty-icon">📂</div>
  <h2>SeeMD</h2>
  <p>拖拽 Markdown 文件到此处打开</p>
  <p class="empty-hint">支持 .md / .markdown</p>
  <button id="btn-open-file">或点击选择文件</button>
</div>
```

### 错误状态

- 文件不是 .md → 忽略（静默）
- FileReader 读取失败 → toast 提示 "无法读取文件: xxx.md"
- marked.js CDN 加载失败 → 显示 "marked.js 加载失败，请检查网络连接后刷新页面"
- 渲染异常 → try/catch 包裹，显示 "渲染失败: [错误信息]"

---

> 📎 设计文档完毕。下一步：开始编码 Phase 1 MVP。
