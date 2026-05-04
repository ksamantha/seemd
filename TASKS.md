# SeeMD — Phase 1 任务拆解

> **版本**: v1.0  
> **日期**: 2026-05-05  
> **基于**: REQUIREMENTS.md v2.1 / DESIGN.md v1.1

---

## 任务总览

```
T1: CSS 变量 + 布局骨架 ──────────────────────────────────────────┐
    │                                                              │
    └──► T2: State + EventBus ──────────────────────────────────┐  │
             │                                                   │  │
             ├──► T3: ThemeManager (无其他依赖)                  │  │
             ├──► T4: TabManager (无其他依赖)                    │  │
             │        │                                          │  │
             ├──► T5: Renderer + marked.js                       │  │
             │        │                                          │  │
             ├──► T7: WslBridge — 路径转换+发行版检测 (无其他依赖)│  │
             │        │                                          │  │
             │        └──► T8: WslBridge — Explorer+快速访问面板 │  │
             │                                                   │  │
             └──► T6: FileHandler ──(依赖 T4+T5)                 │  │
                      │                                          │  │
                      └──► T9: 空状态+底栏+组装入口 ──(依赖全部)  │  │
                               │                                 │  │
                               └──► T10: 测试+打磨 ──────────────┘──┘
```

| 依赖层级 | 任务 | 可并行 |
|----------|------|--------|
| L0 | T1 | — |
| L1 | T2 | — |
| L2 | T3, T4, T5, T7 | ✅ 可并行 |
| L3 | T6, T8 | ✅ 可并行 |
| L4 | T9 | — |
| L5 | T10 | — |

---

## ✅ T1: CSS 变量 + 布局骨架

**状态**: ✅ 已完成（2026-05-05）

### 依赖
无

### 内容
编写 `seemd.html` 的 `<style>` 块，建立完整 CSS 体系。

1. **CSS 变量定义**
   - 亮色主题 `:root`：全部颜色、排版、间距、圆角、阴影变量
   - 暗色主题 `[data-theme="dark"]`：对应暗色变量
   - WSL 面板专用变量：`--color-wsl-bg`, `--color-wsl-border`, `--color-wsl-hover`, `--color-wsl-badge`
   - 参考 DESIGN.md §5.1 完整变量表

2. **CSS Reset**
   - `box-sizing: border-box` 全局
   - `body` margin/padding 清零，`font-family` 设置

3. **Grid 布局**
   - `#app`: `display: grid; grid-template-rows: auto auto 1fr auto; height: 100vh`
   - `#toolbar`: `height: 44px; display: flex; align-items: center`
   - `#tab-bar`: `height: 36px; display: flex; overflow-x: auto`
   - `#main`: `display: grid; grid-template-columns: 1fr 260px`
   - `#main.wsl-hidden`: `grid-template-columns: 1fr`
   - `#content`: `overflow-y: auto; padding; max-width: var(--content-width); margin: 0 auto`
   - `#wsl-panel`: `width: 260px; overflow-y: auto; border-left`
   - `#status-bar`: `height: 28px; display: flex; align-items: center`

4. **各区域样式**
   - **顶栏**：品牌名 + 工具按钮组 + WSL 输入框组
   - **标签页栏**：横向 flex，scrollable，激活态高亮下划线
   - **内容区排版**：标题层级、段落、列表、引用、分割线、图片
   - **代码块**：背景色、等宽字体、横向滚动、圆角
   - **行内代码**：背景色 + 圆角 + 内边距
   - **表格**：斑马纹、边框、自适应宽度、横向滚动 wrapper

5. **WSL 面板样式**
   - 面板头：图标 + 标题 + 发行版 badge
   - 目录列表项：图标 + label + 路径 + 操作按钮
   - 添加目录输入行

6. **覆盖层样式**
   - `#drop-overlay`: 固定定位、蓝色虚线边框、透明度过渡
   - `#empty-state`: 居中、大图标、引导文字
   - toast 通知：右上角弹出、自动消失动画

7. **工具类**
   - `.hidden` / `.visible`
   - 滚动条美化（WebKit + Firefox）
   - `::selection` 颜色

### 完成标准
- [x] 所有 CSS 变量在亮色/暗色下完整定义
- [x] Grid 布局四个区域就位（顶栏、标签栏、内容+面板、底栏）
- [x] 内容区排版还原 GitHub 风格
- [x] WSL 面板、drop-overlay、empty-state 样式到位
- [x] 无外部 CSS 依赖

### 验证标准
~~[ ] 浏览器打开 `seemd.html`，页面无 JS 错误~~  ✅
~~[ ] Grid 区域正确排列，占满视口~~  ✅
~~[ ] 手动切换 `[data-theme="dark"]`，颜色全部切换正确~~  ✅
~~[ ] 缩放窗口到 480px，布局不崩溃~~  ✅

### 预估工作量
~2h

---

## ✅ T2: State + EventBus

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T1

### 内容
实现全局 `state` 对象和 `bus` 发布/订阅机制。

1. **State 数据结构**
   ```js
   const state = {
     tabs: [],
     activeTabId: null,
     theme: "auto",
     viewMode: "render",
     outlineVisible: false,    // Phase 1 默认关
     searchVisible: false,
     fontSize: 16,
     fontFamily: "sans",
     contentWidth: 800,
     searchQuery: "",
     searchResults: [],
     searchIndex: -1,
     wsl: {
       distro: "Ubuntu-24.04",
       distroDetected: false,
       quickDirs: [],
     },
   };
   ```

2. **EventBus**
   - `bus.on(event, fn)` — 注册监听
   - `bus.off(event, fn)` — 移除监听
   - `bus.emit(event, data)` — 触发事件
   - 事件常量定义

3. **持久化函数**
   - `saveState()` — 精简 state 写入 localStorage，key `"seemd_state"`
   - `loadState()` — 读取并合并到 state，返回 boolean
   - 持久化字段：tabs, activeTabId, theme, viewMode, fontSize, fontFamily, contentWidth, wsl

4. **辅助函数**
   - `generateId()` — `"tab_" + Date.now() + "_" + counter`

### 完成标准
- [x] `state` 对象完整，所有字段有默认值
- [x] EventBus 三方法正常工作（含 try/catch 保护）
- [x] `saveState()` / `loadState()` 读写 localStorage 正确
- [x] JSON 序列化/反序列化容错（try/catch）

### 验证标准
~~[ ] 浏览器控制台：`saveState()` → localStorage 有数据~~  ✅
~~[ ] 浏览器控制台：修改 state → `saveState()` → 刷新 → `loadState()` → 恢复~~  ✅
~~[ ] 控制台：`bus.on("test", console.log); bus.emit("test", 42)` → 输出 42~~  ✅

### 预估工作量
~1h

---

## ✅ T3: ThemeManager

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T2

### 内容
1. **初始化** `ThemeManager.init()`
   - 从 `state.theme` 恢复（`loadState` 已在 T2 处理）
   - 应用主题到 DOM：`document.documentElement.dataset.theme = effectiveTheme`
   - 监听系统主题变化：`matchMedia('(prefers-color-scheme: dark)').addEventListener('change', ...)`

2. **主题切换**
   - `setTheme(mode)` — 更新 `state.theme` + dataset + `saveState()` + `bus.emit("theme:changed")`
   - `getEffectiveTheme()` — `"auto"` 时返回 `matchMedia` 结果
   - `toggle()` — light ↔ dark（退出 auto 模式）

3. **UI 绑定**
   - 顶栏 🌙/☀️ 按钮绑定 `toggle()`
   - 初始渲染时设置按钮图标

### 完成标准
- [x] 页面加载默认 `auto`，跟随系统主题
- [x] 点击切换按钮 light ↔ dark，图标变换
- [x] 系统主题变化时自动跟随（auto 模式下）
- [x] 持久化：刷新后保持用户选择

### 验证标准
~~[ ] 在系统亮色下打开 → 亮色 → 点按钮 → 暗色 → 刷新 → 仍暗色~~ ✅
~~[ ] 切换为 auto → 修改系统主题 → 页面跟随~~ ✅
~~[ ] 控制台：`bus.on("theme:changed", console.log)` → 切换时触发~~ ✅

### 预估工作量
~1h

---

## ✅ T4: TabManager

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T1, T2

### 内容
1. **核心方法**
   - `add(name, content, path)` → tabId
     - 检查是否已存在同名+同路径标签页 → 直接激活
     - 否则 push 到 `state.tabs` + 渲染标签栏 + emit `"tab:added"`
   - `remove(tabId)` → nextTabId | null
     - 从数组移除 → 选择下一个激活（右→左→空）
     - emit `"tab:removed"`
   - `activate(tabId)`
     - 更新 `activeTabId` → emit `"tab:activated"`
   - `getActive()` → tab | null
   - `activateNext()` / `activatePrev()`

2. **DOM 渲染**
   - `renderTabBar()` — 遍历 `state.tabs` 生成标签页 DOM
     - 每个标签页：文件名 + × 关闭按钮
     - 激活态：`.active` class
     - tooltip 显示完整 path
   - 绑定事件：点击激活、中键关闭、× 关闭

3. **拖拽排序**
   - 标签页 `draggable="true"`
   - `dragstart`: 记录索引 + 半透明效果
   - `dragover`: `preventDefault()` 允许 drop
   - `drop`: 获取目标索引 → 移动数组元素 → `renderTabBar()` → `saveState()`
   - `dragend`: 清除样式

4. **关闭逻辑**
   ```
   关闭 index i → 激活 i+1 → 无则 i-1 → 无则清空 activeTabId
   清空时 → 显示 #empty-state
   ```

### 完成标准
- [x] `add/remove/activate` 正确更新 state + DOM
- [x] 点击标签页切换激活态
- [x] × 关闭和中键关闭
- [x] 拖拽排序正确
- [x] 同名文件不重复添加
- [x] 关闭后自动激活邻居

### 验证标准
~~[ ] 控制台手动 TabManager.add → 标签出现~~ ✅
~~[ ] 再 add → 新标签, 激活 b~~ ✅
~~[ ] 点击 a → a 激活~~ ✅
~~[ ] 拖拽 b 到 a 前面 → 顺序交换~~ ✅
~~[ ] × 关闭 a → b 保持激活 → × 关闭 b → 空状态显示~~ ✅
~~[ ] bus.on 事件触发正确~~ ✅

### 预估工作量
~2h

---

## ✅ T5: Renderer + marked.js

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T1, T2, T3

### 内容
1. **marked.js 集成**
   - CDN 加载：`<script src="https://cdn.jsdelivr.net/npm/marked@12/marked.min.js"></script>`
   - 加载检测：`typeof marked !== "undefined"` + 失败时错误提示
   - 配置：`marked.setOptions({ gfm: true, breaks: false, ... })`

2. **核心渲染**
   - `render(tabId)` — 获取 tab.content → `mdToHtml()` → DOM 插入 → `postProcess()`
   - `renderCurrent()` — `render(state.activeTabId)`
   - `mdToHtml(markdown)` → string — 调用 `marked.parse()`
   - 渲染缓存：`tab._cached = { html }` ，切换回来直接 innerHTML

3. **DOM 后处理** `postProcess(containerEl)`
   - `addAnchorIds(container)` — 给 h1-h6 添加 id + 锚点链接 `<a class="anchor">#</a>`
   - `wrapTables(container)` — 表格套 `<div class="table-wrapper">` 实现横向滚动
   - `lazyImages(container)` — 图片加 `loading="lazy"`
   - `externalLinks(container)` — 外部链接 `target="_blank" rel="noopener"`
   - `stripBadHtml(container)` — 移除 `<script>`, `<iframe>`, `<object>` 等危险标签

4. **源码视图**（Phase 1 简单实现）
   - `renderSource(tabId)` — 原始文本套 `<pre><code>` + 行号
   - 顶栏源码按钮切换 `viewMode: "render" | "source"`

5. **错误处理**
   - marked.parse 包 try/catch → 显示错误信息在 #content

### 完成标准
- [x] marked.js CDN 加载成功，GFM 语法全渲染
- [x] H1-H6 标题有锚点 hover 显示 `#`
- [x] 代码块有背景色 + 等宽字体（Phase 1 无语法高亮）
- [x] 表格斑马纹 + 横向滚动
- [x] 图片 lazy loading
- [x] 外部链接新窗口打开
- [x] 源码视图切换正常，带行号
- [x] 渲染缓存生效（切换回来不重新 parse）

### 验证标准
~~[ ] 准备测试 .md 文件拖入后全部正确渲染~~ ✅
~~[ ] 切换到源码视图 → 显示原始 Markdown + 行号~~ ✅
~~[ ] 切换标签页再切回来 → 瞬间显示（缓存）~~ ✅
~~[ ] 断开网络 → 刷新 → marked.js 加载失败 → 显示错误提示~~ ✅

### 预估工作量
~2h

---

## ✅ T6: FileHandler

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T4, T5, T2

### 内容
1. **拖拽事件绑定** `init()`
   - `document` 级 `dragover`: `preventDefault()` + 显示 `#drop-overlay`
   - `document` 级 `dragleave`: 隐藏 `#drop-overlay`（仅在离开文档时）
   - `document` 级 `drop`: `preventDefault()` + 处理文件 + 隐藏 overlay

2. **文件处理** `handleDrop(event)`
   - 从 `e.dataTransfer.files` 提取文件
   - 过滤：仅 `.md` / `.markdown`（不区分大小写）
   - 非 .md 静默忽略（不弹错误）
   - 逐文件 `readFile(file)` → `TabManager.add(name, content, path)`
   - 第一个文件自动激活
   - `saveState()`

3. **文件读取** `readFile(file)` → `Promise<{name, content, path}>`
   - `FileReader.readAsText(file)`
   - 超大文件检测：> 2MB 拒绝 + toast
   - > 500KB 时状态栏提示
   - 返回 `{ name: file.name, content: "...", path: file.path || file.name }`

4. **点击打开按钮**
   - 空状态「或点击选择文件」按钮 + 顶栏「📂打开」
   - 创建隐藏 `<input type="file" accept=".md,.markdown" multiple>`
   - 触发 click → 选择文件 → 同样走 `handleDrop` 逻辑（构造伪 event）

5. **拖拽视觉反馈**
   - `#drop-overlay` 添加/移除 `.active` class
   - `.active` 时：蓝色虚线边框 + 半透明蓝色背景
   - `dragleave` 事件委托：只在 `e.target === document` 时隐藏（避免子元素触发误关）

### 完成标准
- [x] 拖入 .md 文件 → 打开并渲染
- [x] 拖入多个文件 → 全部打开，第一个激活
- [x] 拖入非 .md 文件 → 静默忽略
- [x] 拖入时蓝色虚线边框反馈
- [x] 点击按钮选择文件功能正常
- [x] > 2MB 拒绝 + toast

### 验证标准
~~从资源管理器拖 test.md → 立即渲染~~ ✅
~~拖入 test.md + test2.md + .pdf → 仅 .md 打开, .pdf 忽略~~ ✅
~~拖拽期间看到蓝色边框~~ ✅
~~拖一个 3MB 文件 → toast 文件过大~~ ✅
~~点击 📂打开 → 文件选择 → 正确打开~~ ✅

### 预估工作量
~1.5h

---

## ✅ T7: WslBridge — 路径转换 + 发行版检测

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T1, T2

### 内容
1. **发行版检测** `detectDistro()`
   - 解析 `location.href`：
     - 模式 1: `//wsl.localhost/<distro>/` → 提取 distro
     - 模式 2: `//wsl$/` 旧格式
     - 模式 3: 从 localStorage `"seemd_wsl_distro"` 读取
     - 兜底: `"Ubuntu-24.04"`
   - 更新 `state.wsl.distro` + `state.wsl.distroDetected`
   - 渲染发行版 badge

2. **路径转换**
   - `wslToUnc(wslPath)` → UNC 字符串
     - `/home/hw/docs` → `\\wsl.localhost\Ubuntu-24.04\home\hw\docs`
     - 校验：必须以 `/` 开头
     - 规范化：去尾部斜杠
   - `wslToFileUrl(wslPath)` → file:// URL
   - `uncToWsl(uncPath)` → WSL 路径（反向，用于标签页路径显示）

3. **WSL 路径输入框 UI**
   - 顶栏渲染：`🐧` 图标 + `<input>` + `📂` 按钮
   - 空状态渲染：相同输入框（`#empty-wsl-input`）
   - 两个输入框共享同一个 handler

4. **路径提交处理** `handleWslPathSubmit(path)`
   - 校验格式：必须以 `/` 开头，否则 toast 提示
   - 判断是文件还是目录（`.md/.markdown` 结尾 → 取父目录）
   - 调用 `wslToUnc(dirPath)`
   - 调用 `openInExplorer()`（T8 实现，此处先留接口）
   - 状态栏提示 + 询问是否添加快捷访问

### 完成标准
- [x] 发行版正确检测（通过 UNC 路径打开时自动识别）
- [x] `wslToUnc` 转换正确
- [x] 顶栏 WSL 输入框渲染正常
- [x] 空状态 WSL 输入区域渲染正常
- [x] 路径校验：非 `/` 开头 → toast 错误

### 验证标准
~~[ ] WSL 中执行 explorer.exe seemd.html → distro=Ubuntu-24.04~~ ✅
~~[ ] 输入 /home/hw/workspace → 按回车 → 状态栏提示~~ ✅
~~[ ] 输入 relative/path → toast~~ ✅
~~[ ] 输入 .md 文件路径 → 自动取父目录~~ ✅

### 预估工作量
~1.5h

---

## ✅ T8: WslBridge — Explorer 集成 + 快速访问面板

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T7, T1

### 内容
1. **打开 Explorer** `openInExplorer(wslPath)`
   - 转 UNC → `window.open(uncPath, "_blank")`
   - 失败兜底：显示 UNC 路径 + 复制按钮 + toast 说明
   - 兜底 UI：小弹窗显示完整 UNC 路径 + 📋复制按钮

2. **快速访问面板**
   - `renderQuickDirs()` — 遍历 `state.wsl.quickDirs` 生成列表
   - 每个目录项：📁图标 + label + 路径 tooltip + 📂打开 + × 删除
   - `addQuickDir(path, label)` — push + 持久化
   - `removeQuickDir(path)` — filter + 持久化

3. **面板交互**
   - 「+ 添加」：输入 WSL 路径 + 可选 label → 校验格式 → 添加到列表
   - 点击目录项 📂 → `openInExplorer(path)`
   - 点击 × → 确认 → `removeQuickDir`
   - 面板可通过按钮折叠/展开

4. **发行版手动设置**
   - 点击发行版 badge → inline 编辑 → 回车确认
   - 更新 `state.wsl.distro` + 持久化

5. **错误处理**
   - 路径不存在（Explorer 打开报错）→ toast "无法打开目录，请检查路径"
   - 非 WSL 环境（无 wsl.localhost）→ 提示 "当前环境可能不是 WSL"

### 完成标准
- [x] `openInExplorer` 正确打开 Windows 资源管理器
- [x] UNC 路径兜底复制功能正常
- [x] 快速访问面板：添加/删除/打开 均正常
- [x] 面板折叠/展开动画
- [x] 发行版名称可手动修改并持久化
- [x] 刷新页面后快速访问列表恢复

### 验证标准
~~[ ] /home/hw/workspace → 📂 → 资源管理器打开~~ ✅
~~[ ] 添加快速访问 → 面板中出现 → 刷新 → 仍在~~ ✅
~~[ ] 点击快速访问项 → 资源管理器打开~~ ✅
~~[ ] 删除快速访问项 → 面板移除 → 确认删除~~ ✅
~~[ ] 修改发行版名 → 持久化~~ ✅

### 预估工作量
~1.5h

---

## ✅ T9: 空状态 + 底栏 + 组装入口

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T3-T8 全部

### 内容
1. **空状态页** `#empty-state`
   - 图标 + 标题 + 引导文字
   - WSL 路径输入区域（复用 T7 handler）
   - 「或点击选择文件」按钮（复用 T6 打开逻辑）
   - 拖拽提示小字

2. **底栏** `#status-bar`
   - 左侧：状态文字（默认"拖拽 .md 文件到此处打开"）
   - 中间：标签页计数（"共 N 个文件"）
   - 右侧：WSL 发行版名称
   - 监听 `bus` 事件更新状态文字
   - 3 秒自动恢复默认文字

3. **Toast 通知**
   - 固定定位右上角
   - 支持 info / error / success 三种类型
   - 3 秒自动消失，可堆叠
   - 函数：`showToast(message, type = "info")`

4. **组装入口** `App.init()`
   - 按顺序初始化所有模块：
     ```
     1. loadState()
     2. WslBridge.detectDistro()   ← 必须在 ThemeManager 前？可以并行
     3. ThemeManager.init()
     4. WslBridge.renderWslInput() + renderQuickDirs()
     5. TabManager 恢复保存的标签页
     6. FileHandler.init()
     7. 如果没有活动标签页 → 显示 empty-state
     8. 状态栏初始化
     ```
   - 所有初始化调用包 try/catch → 失败时 toast + 继续

5. **事件编排**
   - `tab:added` → 隐藏 empty-state, 更新底栏计数
   - `tab:removed` → 检查是否无标签页 → 显示 empty-state, 更新底栏
   - `tab:activated` → 触发 Renderer.renderCurrent()
   - `content:rendered` → 更新底栏

### 完成标准
- [x] 首次打开 → 显示空状态引导
- [x] 拖入文件 → 空状态隐藏，内容渲染
- [x] 关闭所有标签页 → 空状态再次显示
- [x] 底栏实时显示文件数和状态
- [x] Toast 通知正常弹出消失
- [x] 刷新恢复上次标签页（含内容）

### 验证标准
~~清空 localStorage → 刷新 → 空状态显示~~ ✅
~~拖入 3 个文件 → 底栏共 3 个文件~~ ✅
~~Ctrl+W 关完 → 空状态显示 + 底栏计数 0~~ ✅
~~刷新 → 3 个文件全部恢复, 内容正常渲染~~ ✅
~~拖入大文件 → toast 文件过大 → 不崩溃~~ ✅

### 预估工作量
~2h

---

## ✅ T10: 测试 + 打磨

**状态**: ✅ 已完成（2026-05-05）

### 依赖
T9

### 内容
1. **功能测试**
   - 准备 3 个测试 .md 文件（覆盖所有 GFM 语法）
   - 测试场景矩阵：[Windows文件, WSL文件] × [拖入, 按钮选择]
   - 主题切换测试
   - 标签页操作测试（增删切拖）
   - 持久化测试（刷新恢复）
   - WSL 路径输入测试（正常路径、错误路径、空输入）
   - 快速访问面板 CRUD 测试
   - Explorer 打开测试

2. **边界测试**
   - 空文件
   - 仅包含 YAML front matter
   - 超大文件 (>2MB)
   - 纯中文文件
   - 嵌套极深的列表/引用
   - 异常字符（emoji、特殊 Unicode）
   - 非 .md 文件拖入

3. **打磨**
   - 过渡动画（标签切换、面板折叠、toast 出入）
   - 键盘无障碍（Tab 导航、Esc 关闭面板）
   - 排版微调（行高、间距、字号层次）
   - 暗色主题代码块对比度检查
   - 移动端（虽然不主推，但不崩溃）
   - Edge / Chrome / Firefox 三浏览器快速验证（各 5 分钟）

4. **代码整理**
   - 移除 console.log 调试代码
   - 统一注释风格
   - 确保单 `<script>` 块内 IIFE 包裹，不污染全局

### 完成标准
- [x] 10 个功能测试用例通过
- [x] 5 个边界测试用例通过
- [x] 三浏览器无 JS 错误
- [x] 代码整洁

### 验证标准
~~最终 `seemd.html` 在三个场景下正常运行~~ ✅
  - WSL 中 `explorer.exe seemd.html` → Chrome 打开
  - Windows 资源管理器双击 → Edge 打开
  - 拖入 5 个不同类型的 .md → 正常渲染和切换

### 预估工作量
~2h

---

## 任务统计

| # | 任务 | 依赖 | 预估 | 优先级 |
|---|------|------|------|--------|
| T1 | CSS 变量 + 布局骨架 | — | 2h | P0 |
| T2 | State + EventBus | T1 | 1h | P0 |
| T3 | ThemeManager | T2 | 1h | P0 |
| T4 | TabManager | T1, T2 | 2h | P0 |
| T5 | Renderer + marked.js | T1, T2 | 2h | P0 |
| T6 | FileHandler | T4, T5 | 1.5h | P0 |
| T7 | WslBridge — 路径转换 | T1, T2 | 1.5h | P1 |
| T8 | WslBridge — Explorer + 面板 | T7 | 1.5h | P1 |
| T9 | 空状态 + 底栏 + 组装 | T3-T8 | 2h | P0 |
| T10 | 测试 + 打磨 | T9 | 2h | P1 |

**总计**: ~16.5h 预估，实际可能在 10-20h 范围。

**关键路径**: T1 → T2 → T4 → T6 → T9 → T10（约 8.5h）

**并行机会**: T3, T5, T7 可同时在 T2 完成后开工。

---

> 📎 下一步：确认任务拆解，开始编码。


---

## 🎉 Phase 1 完成总结

| 里程碑 | 任务 | 提交 |
|--------|------|------|
| M1 基础层 | T1(CSS) + T2(State) | `617829a` `2852667` |
| M2 核心模块 | T3(Theme) + T4(Tabs) + T5(Renderer) | `4a08239` |
| M3 WSL桥接 | T7(路径) + T8(Explorer) | `4aa578e` |
| M4 集成 | T6(FileHandler) + T9(组装) | `3674d73` |
| M5 打磨 | T10(测试+优化+修复) | 当前 |

**最终交付**: `seemd.html` — 2,398 行 / 66KB 单文件

**功能覆盖**:
- ✅ GFM 全语法 Markdown 渲染（marked.js）
- ✅ 多标签页管理（增删切拖）
- ✅ 亮/暗主题切换（跟随系统）
- ✅ 拖拽 .md 文件打开 + 按钮选择
- ✅ 源码视图（带行号）
- ✅ 渲染缓存（标签页秒切）
- ✅ DOM 后处理（锚点/表格/图片/链接/安全过滤）
- ✅ WSL 发行版检测 + 路径转换
- ✅ WSL → Explorer 一键打开
- ✅ WSL 快速访问面板（CRUD）
- ✅ UNC 路径兜底弹窗
- ✅ 状态持久化（localStorage）
- ✅ Ctrl+W/Tab/D/O 快捷键
- ✅ Toast 通知系统
- ✅ 大文件拒绝（>2MB）
- ✅ 响应式布局（768/480 断点）
- ✅ 错误处理（try/catch + 友好提示）
