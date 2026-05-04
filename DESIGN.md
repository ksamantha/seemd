# SeeMD — 设计文档

> **版本**: v1.1（WSL 支持）  
> **日期**: 2026-05-04  
> **配套需求**: REQUIREMENTS.md v2.1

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
│       ├── WSL 面板              # 🆕 WSL 快速访问
│       ├── 底栏
│       └── 工具类 / 动画
├── <body>
│   ├── #app
│   │   ├── #toolbar             # 顶栏（含 WSL 路径输入 + 工具按钮）
│   │   ├── #tab-bar             # 标签页栏
│   │   ├── #main
│   │   │   ├── #content         # 渲染/源码内容
│   │   │   └── #wsl-panel       # 🆕 WSL 快速访问面板（可折叠）
│   │   ├── #search-bar          # 搜索栏（默认隐藏）
│   │   ├── #status-bar          # 底栏
│   │   ├── #drop-overlay        # 拖拽视觉反馈层
│   │   └── #empty-state         # 无文件时的引导页（含 WSL 路径输入）
│   └── <!-- 拖拽层 -->
└── <script>
    ├── [Marked 库]               # Phase 1: CDN; Phase 2: 内嵌
    ├── [Highlight.js 库]         # Phase 2: CDN 按需
    ├── 状态管理模块
    ├── 文件处理模块
    ├── 标签页模块
    ├── 渲染模块
    ├── 主题模块
    ├── WSL 桥接模块              # 🆕 路径转换、发行版检测、快速访问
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
│  toolbar | tab-bar | content | wsl-panel │
├─────────────────────────────────────────┤
│           Module Layer                   │  ← 业务逻辑
│  Tabs | Renderer | Theme | WslBridge|... │
├─────────────────────────────────────────┤
│           State Layer                    │  ← 单一数据源
│  state { tabs, activeTabId, theme, wsl } │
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
        ┌──────────────┼───────────────┐
        ▼              ▼               ▼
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
   │  │Search│ │Outline │ │WslBrdg│ │  ← 🆕
   │  └──────┘ └────────┘ └───────┘ │
   │  ┌────────┐                    │
   │  │FileIO  │                    │
   │  └────────┘                    │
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
    //   path: "C:\\...\\README.md",   // 🆕 原始完整路径（用于 WSL 定位）
    //   content: "# Hello\n...",      // 原始文本
    // },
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
  fontSize: 16,
  fontFamily: "sans",
  contentWidth: 800,

  // === 搜索状态 ===
  searchQuery: "",
  searchResults: [],
  searchIndex: -1,

  // === 🆕 WSL 配置 ===
  wsl: {
    distro: "Ubuntu-24.04",           // WSL 发行版名称
    distroDetected: false,            // 是否自动检测到
    quickDirs: [                      // 快速访问目录（localStorage 持久化）
      // { path: "/home/hw/workspace", label: "workspace" }
    ],
  },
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
| `wsl:distroDetected` 🆕 | 发行版检测完成 | `{ distro }` |
| `wsl:dirAdded` 🆕 | 添加快捷目录 | `{ dir }` |
| `wsl:dirRemoved` 🆕 | 移除快捷目录 | `{ path }` |

### 3.3 持久化

```javascript
const STORAGE_KEY = "seemd_state";

function saveState() {
  const slim = {
    tabs: state.tabs.map(t => ({
      id: t.id,
      name: t.name,
      path: t.path,         // 🆕 保存路径
      content: t.content,
    })),
    activeTabId: state.activeTabId,
    theme: state.theme,
    viewMode: state.viewMode,
    fontSize: state.fontSize,
    fontFamily: state.fontFamily,
    contentWidth: state.contentWidth,
    wsl: state.wsl,         // 🆕 保存 WSL 配置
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

---

## 4. 核心模块设计

### 4.1 TabManager — 标签页管理

**职责**：标签页的增删改查、激活切换、拖拽排序、DOM 渲染。

**接口**：

```javascript
const TabManager = {
  // 添加标签页（若同名+同路径已存在则激活已有）
  add(name, content, path) → tabId,  // 🆕 path 参数
  remove(tabId) → nextTabId | null,
  activate(tabId),
  getActive() → tab | null,
  reorder(fromIndex, toIndex),

  // 内部
  renderTabBar(),        // 重新渲染标签页栏 DOM
  bindDragEvents(),      // 绑定标签页拖拽事件
};
```

**标签页拖拽**：`dragstart` / `drop` 两个事件，拖拽过程用 CSS `opacity` 反馈。

**标签页关闭逻辑**：

```
关闭当前 → 激活右侧邻居 → 无右侧则激活左侧 → 无左侧则清空
```

**标签页标题显示**：
- 显示文件名（不含路径）
- tooltip 显示完整路径
- 超过 30 字符截断 + "..."

### 4.2 FileHandler — 文件处理

**职责**：监听拖拽事件，校验文件类型，用 FileReader 读取内容，交给 TabManager。

**接口**：

```javascript
const FileHandler = {
  init(),               // 绑定 document 级拖拽事件
  handleDrop(event),    // 处理 drop 事件
  readFile(file),       // 读取单个文件 → Promise<{name, content, path}>
};
```

**拖拽流程**：

```
用户拖拽文件进入窗口
  ↓
dragover: preventDefault() + 显示 drop-overlay（蓝色虚线边框呼吸动画）
  ↓
dragleave: 隐藏 drop-overlay
  ↓
drop: 
  1. 隐藏 drop-overlay
  2. 提取 files = e.dataTransfer.files
  3. 过滤：仅保留 .md / .markdown
  4. 逐文件 FileReader.readAsText()
  5. 提取文件路径：🆕 item.getAsFileSystemHandle() 优先判断是否 WSL 文件
  6. TabManager.add(name, content, path)
  7. 如果是第一个文件 → activate
  8. saveState()
```

**文件路径提取（WSL 感知）**🆕：

```javascript
// 尝试从 File 对象提取完整路径
function getFilePath(file) {
  // 优先：File System Access API（Chrome 86+）
  // 次选：webkitGetAsEntry → fileEntry.fullPath（仅限拖入）
  // 兜底：file.name 仅文件名
  if (file.path) return file.path;  // Electron/某些环境
  return file.name;  // 浏览器 file:// 中通常只有 name
}
```

> 注：浏览器安全限制下，从 `file://` 协议拖入的文件通常只能拿到 `name`，无法获取完整路径。但 WSL 路径定位功能（WslBridge）不依赖此信息。

### 4.3 Renderer — Markdown 渲染

**职责**：将 Markdown 文本转 HTML，做后处理（锚点、代码高亮等），插入 DOM。

**接口**：

```javascript
const Renderer = {
  render(tabId),                    // 渲染指定标签页
  renderCurrent(),                  // 渲染当前激活标签页
  renderSource(tabId),              // 渲染源码视图
  postProcess(containerEl),         // DOM 后处理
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
  breaks: false,
  pedantic: false,
  sanitize: false,
  smartLists: true,
  smartypants: true,
  highlight: null,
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

- 通过 `document.documentElement.dataset.theme` 控制
- CSS 变量用属性选择器切换：`[data-theme="dark"] { --bg: #1a1a2e; }`
- 系统主题监听：`window.matchMedia('(prefers-color-scheme: dark)')`

```
         ┌──────────┐
    ┌───►│  light   │◄──── toggle
    │    └─────┬────┘
    │          │ toggle
    │    ┌─────▼────┐
    │    │   dark   │
    │    └──────────┘
    │
    └──── auto ────► 跟随系统
```

### 4.5 Outline — 大纲导航（Phase 2）

**职责**：扫描渲染后的 DOM 标题层级，构建树形大纲，点击跳转，滚动高亮。

**接口**：

```javascript
const Outline = {
  build(tabId),
  render(),
  scrollToHeading(id),
  updateActive(),       // IntersectionObserver scroll spy
};
```

**扫描算法**：栈式解析 + 递归渲染。

### 4.6 Search — 页面内搜索（Phase 2）

**职责**：在渲染后的当前文档中搜索文本，高亮匹配项，导航跳转。

**接口**：

```javascript
const Search = {
  open(), close(),
  search(query),
  next(), prev(),
};
```

**搜索算法**：textContent → indexOf 循环 → Range API 定位 → `<mark>` 包裹。

### 4.7 Keyboard — 快捷键（Phase 2）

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
  "s":    {ctrl: true, shift: true, handler: () => toggleViewMode()},
};
```

---

### 4.8 WslBridge — WSL 路径桥接 🆕

**职责**：WSL 路径 ↔ UNC 路径转换、发行版名称检测、快速目录管理、打开 Explorer。

**背景**：

- 用户在 WSL 终端中看到路径如 `/home/hw/workspace/README.md`
- 浏览器 `file://` 协议不能直接读取 Linux 文件系统
- 但可以通过 `\\wsl.localhost\<distro>\...` UNC 路径在 Windows 资源管理器中定位

**接口**：

```javascript
const WslBridge = {
  init(),                              // 检测发行版 + 渲染面板

  // === 路径转换 ===
  wslToUnc(wslPath) → string,         // /home/hw/a.md → \\wsl.localhost\Ubuntu-24.04\home\hw\a.md
  wslToFileUrl(wslPath) → string,     // → file://wsl.localhost/Ubuntu-24.04/home/hw/a.md
  uncToWsl(uncPath) → string | null,  // UNC → WSL（如果能匹配）

  // === 发行版检测 ===
  detectDistro(),                      // 从 location.href 解析发行版名
  setDistro(name),                     // 手动设置

  // === Explorer 集成 ===
  openInExplorer(wslPath),             // 打开 WSL 目录在 Windows 资源管理器
  openInExplorerByUnc(uncDir),         // 直接用 UNC 路径打开

  // === 快速访问 ===
  addQuickDir(path, label),
  removeQuickDir(path),
  renderQuickDirs(),                   // 渲染快速访问面板

  // === UI ===
  renderWslInput(),                    // 渲染顶栏 WSL 路径输入框
  handleWslPathSubmit(path),           // 处理用户粘贴的 WSL 路径
};
```

#### 4.8.1 发行版名称检测

```javascript
function detectDistro() {
  const href = window.location.href;

  // 模式 1: 页面通过 UNC 路径打开
  // file://wsl.localhost/Ubuntu-24.04/home/hw/workspace/seemd/seemd.html
  let m = href.match(/\/\/wsl\.localhost\/([^/]+)/i);
  if (m) {
    return {
      distro: decodeURIComponent(m[1]),
      source: "url",
    };
  }

  // 模式 2: 页面通过 unc 路径打开 (旧式)
  // file://///wsl$/Ubuntu-24.04/...
  m = href.match(/\/\/\/\/\/wsl\$\/([^/]+)/i);
  if (m) {
    return {
      distro: decodeURIComponent(m[1]),
      source: "url_legacy",
    };
  }

  // 模式 3: http://localhost 服务 — 无法检测，用 localStorage 缓存
  const cached = localStorage.getItem("seemd_wsl_distro");
  if (cached) {
    return { distro: cached, source: "cached" };
  }

  return { distro: "Ubuntu-24.04", source: "default" };
}
```

#### 4.8.2 路径转换

```javascript
const UNC_PREFIX = `\\\\wsl.localhost\\${state.wsl.distro}`;

function wslToUnc(wslPath) {
  // 规范化输入：去掉尾部斜杠
  let p = wslPath.replace(/\/+$/, "");

  // 如果是相对路径，报错
  if (!p.startsWith("/")) {
    throw new Error("WSL 路径必须是绝对路径（以 / 开头）");
  }

  // /home/hw/docs  →  \home\hw\docs
  const rel = p.substring(1).replace(/\//g, "\\");

  return `${UNC_PREFIX}\\${rel}`;
}

function wslToFileUrl(wslPath) {
  // file://wsl.localhost/Ubuntu-24.04/home/hw/docs
  const rel = wslPath.substring(1);
  return `file://wsl.localhost/${state.wsl.distro}/${rel}`;
}

function uncToWsl(uncPath) {
  // \\wsl.localhost\Ubuntu-24.04\home\hw\docs → /home/hw/docs
  const prefix = UNC_PREFIX.toLowerCase();
  const p = uncPath.toLowerCase();
  if (!p.startsWith(prefix)) return null;
  return "/" + uncPath.substring(UNC_PREFIX.length + 1).replace(/\\/g, "/");
}
```

#### 4.8.3 打开 Explorer

```javascript
function openInExplorer(wslPath) {
  // 确定是文件还是目录
  // 简单策略：如果以 .md / .markdown 结尾 → 打开所在目录
  // 否则 → 直接打开该目录
  let dirPath = wslPath;
  if (/\.(md|markdown)$/i.test(wslPath)) {
    dirPath = wslPath.substring(0, wslPath.lastIndexOf("/"));
  }

  const unc = wslToUnc(dirPath);

  // 尝试方法 1: window.open UNC 路径
  const win = window.open(unc, "_blank");
  if (!win) {
    // 方法 2: 使用 iframe 触发
    const iframe = document.createElement("iframe");
    iframe.style.display = "none";
    iframe.src = wslToFileUrl(dirPath);
    document.body.appendChild(iframe);
    setTimeout(() => iframe.remove(), 5000);
  }
}
```

> 注：`window.open()` 打开 UNC 路径在 Chrome 中有效（需要用户在 Chrome 设置中允许 `file://` 访问）。对于 WSL UNC 路径，Windows 会将其转发到 Explorer。

#### 4.8.4 快速访问面板

```html
<div id="wsl-panel" class="wsl-panel">
  <div class="wsl-panel-header">
    <span>🐧 WSL 快速访问</span>
    <span class="wsl-distro-badge">Ubuntu-24.04</span>
  </div>
  <ul class="wsl-dir-list">
    <!-- 动态生成 -->
    <li class="wsl-dir-item">
      <span class="wsl-dir-icon">📁</span>
      <span class="wsl-dir-label">workspace</span>
      <span class="wsl-dir-path">/home/hw/workspace</span>
      <button class="wsl-dir-open" title="在资源管理器中打开">📂</button>
      <button class="wsl-dir-remove" title="移除">×</button>
    </li>
  </ul>
  <div class="wsl-add-dir">
    <input type="text" placeholder="/home/hw/..." id="wsl-add-input" />
    <button id="wsl-add-btn">+ 添加</button>
  </div>
</div>
```

#### 4.8.5 WSL 路径输入框（顶栏）

```html
<div id="wsl-input-group">
  <span class="wsl-icon">🐧</span>
  <input
    type="text"
    id="wsl-path-input"
    placeholder="WSL 路径: /home/hw/..."
    title="粘贴 WSL 路径，自动转换并打开目录"
  />
  <button id="wsl-path-go" title="在资源管理器中打开">📂</button>
</div>
```

**交互流程**：

```
用户粘贴 /home/hw/workspace/seemd/REQUIREMENTS.md
  ↓
按 Enter 或点击 📂
  ↓
WslBridge.handleWslPathSubmit(path)
  ├─ 校验：必须以 / 开头
  ├─ 转换为 UNC：\\wsl.localhost\Ubuntu-24.04\home\hw\workspace\seemd
  ├─ 调用 openInExplorer()
  │   └─ 成功：状态栏显示 "已打开 WSL 目录"
  │   └─ 失败：显示 UNC 路径 + "复制"按钮（供用户手动粘贴到资源管理器地址栏）
  └─ 可选：自动添加到快速访问列表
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

  /* === WSL 面板 🆕 === */
  --color-wsl-bg:        #f0f7ff;
  --color-wsl-border:    #c8ddf8;
  --color-wsl-hover:     #e0efff;
  --color-wsl-badge:     #4a9eff;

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

[data-theme="dark"] {
  --color-bg:            #1a1a2e;
  --color-bg-secondary:  #16213e;
  --color-text:          #e0e0e0;
  --color-text-secondary:#a0a0a0;
  --color-border:        #2a2a4a;
  --color-accent:        #5badff;
  --color-accent-hover:  #7bbfff;
  --color-wsl-bg:        #1a2744;
  --color-wsl-border:    #2a3a5e;
  --color-wsl-hover:     #233056;
  --color-wsl-badge:     #5badff;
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

/* 内容区 + WSL 面板 🆕 */
#main {
  display: grid;
  grid-template-columns: 1fr 260px;  /* 内容 | WSL面板 */
  overflow: hidden;
}

/* WSL 面板隐藏时 */
#main.wsl-hidden {
  grid-template-columns: 1fr;
}
```

**层级**：

```
#app (100vh grid)
├── #toolbar          height: 44px  (🆕 含 WSL 输入框)
├── #tab-bar          height: 36px
├── #main             flex: 1
│   ├── #content      overflow-y: auto
│   └── #wsl-panel    width: 260px  🆕
└── #status-bar       height: 28px
```

### 5.3 响应式策略

- 宽度 < 768px：WSL 面板自动隐藏，可通过按钮切换
- 宽度 < 480px：顶栏 WSL 输入框收起到汉堡菜单
- 代码块和表格：`max-width: 100%; overflow-x: auto`

---

## 6. 第三方库集成

（同原文档，略）

---

## 7. 关键交互流程

### 7.1 首次打开页面 🆕 更新

```
DOMContentLoaded
  ↓
1. WslBridge.detectDistro()  — 🆕 检测发行版（最先执行）
  ↓
2. loadState() — 恢复上次状态
  ↓
3. 如果有保存的标签页 → 恢复 + 渲染
  ↓
4. 如果没有 → 显示 #empty-state（含 WSL 路径输入引导）
  ↓
5. ThemeManager.init()
  ↓
6. FileHandler.init()
  ↓
7. WslBridge.renderWslInput()   — 🆕 渲染顶栏输入框
  ↓
8. WslBridge.renderQuickDirs()  — 🆕 渲染快速访问面板
  ↓
9. [Phase 2] Keyboard.init()
```

### 7.2 WSL 路径输入 → 打开 Explorer 🆕

```
用户在顶栏输入 /home/hw/workspace/seemd/README.md 按回车
  ↓
WslBridge.handleWslPathSubmit(path)
  ├─ 1. 校验路径格式：必须以 / 开头
  ├─ 2. 判断是文件还是目录（.md结尾 → 取所在目录）
  ├─ 3. wslToUnc(dirPath) → \\wsl.localhost\Ubuntu-24.04\home\hw\workspace\seemd
  ├─ 4. openInExplorer() 
  │     ├─ window.open(uncPath)  → 成功
  │     └─ 失败 → 显示 UNC 路径 + 复制按钮 + 使用说明
  ├─ 5. 状态栏提示 "已打开资源管理器"
  └─ 6. 如果路径未被收藏 → 提示 "添加到快速访问？"
```

### 7.3 拖入文件 → 渲染

```
用户拖入 README.md
  ↓
FileHandler.handleDrop()
  ↓ TabManager.add("README.md", content, path)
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

### 7.4 切换标签页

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
state.tabs[i]._cached = {
  html: "...",
  outlines: [...],
};
// 切换回来时直接 innerHTML = cached.html，跳过 marked.parse()
```

### 8.2 代码高亮延迟

```javascript
function postProcess(container) {
  addAnchorIds(container);
  wrapTables(container);
  requestIdleCallback(() => highlightCodeBlocks(container));
  requestIdleCallback(() => renderMermaidBlocks(container));
  requestIdleCallback(() => renderMathBlocks(container));
}
```

### 8.3 大文件策略

- > 500KB：提示 "文件较大，渲染可能需要几秒"
- > 2MB：拒绝渲染
- 渲染超时 5 秒中断

---

## 9. 文件大小估算 🆕 更新

| 部分 | Phase 1 | Phase 2 |
|------|---------|---------|
| HTML 骨架 | ~1KB | ~1KB |
| CSS 样式 | ~7KB | ~10KB |
| JS 逻辑 | ~12KB | ~25KB |
| marked.js (CDN) | 0 (外部) | ~35KB (内嵌) |
| highlight.js (CDN) | 0 | ~120KB (内嵌精简) |
| **总计** | **~20KB** | **~191KB** |

> Phase 1 含完整 WSL 支持，约 20KB。

---

## 10. 空状态 / 错误处理 🆕 更新

### 空状态（无打开文件）

```html
<div id="empty-state">
  <div class="empty-icon">📂</div>
  <h2>SeeMD</h2>
  <p>拖拽 Markdown 文件到此处打开</p>
  <p class="empty-hint">支持 .md / .markdown</p>

  <!-- 🆕 WSL 路径输入区域 -->
  <div class="empty-wsl-section">
    <p class="wsl-hint">🐧 查看 WSL 文件？粘贴 Linux 路径：</p>
    <div class="wsl-input-row">
      <input type="text" placeholder="/home/hw/..." id="empty-wsl-input" />
      <button id="empty-wsl-go">打开目录</button>
    </div>
  </div>

  <button id="btn-open-file">或点击选择文件</button>
</div>
```

### 错误状态

- 文件不是 .md → 忽略（静默）
- FileReader 读取失败 → toast "无法读取文件: xxx.md"
- marked.js CDN 失败 → "marked.js 加载失败，请检查网络连接后刷新页面"
- WSL 路径无效 → toast "路径必须以 / 开头，例如 /home/hw/docs/"
- Explorer 打开失败 → 弹窗显示 UNC 路径 + 复制按钮 + 操作指引
- 渲染异常 → try/catch，显示 "渲染失败: [错误信息]"

---

> 📎 设计文档完毕。下一步：开始编码 Phase 1 MVP。
