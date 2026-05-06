<p align="center">
  <img src="docs/logo.svg" alt="SeeMD" width="80">
</p>

<h1 align="center">🐧 SeeMD</h1>

<p align="center">
  <strong>零安装 · 拖入即看 · WSL 友好</strong>
</p>

<p align="center">
  <em>一个 HTML 文件，双击打开，拖入 Markdown 就能看。</em>
</p>

<p align="center">
  <a href="https://github.com/ksamantha/seemd/releases">
    <img src="https://img.shields.io/github/v/release/ksamantha/seemd?color=4a9eff&label=version" alt="Version">
  </a>
  <img src="https://img.shields.io/badge/size-82%20KB-brightgreen" alt="Size">
  <img src="https://img.shields.io/github/license/ksamantha/seemd?color=blue" alt="License">
  <img src="https://img.shields.io/badge/WSL-ready-%234a9eff" alt="WSL Ready">
</p>

<br>

<p align="center">
  <img src="docs/screenshot.png" alt="SeeMD Screenshot" width="800">
  <br>
  <em>← 拖入 .md 文件 → 立即渲染，无需任何安装</em>
</p>

---

## ✨ 为什么用 SeeMD？

> **装一个 IDE 只看个 README？太重了。**

| 场景 | 传统做法 | SeeMD |
|------|---------|-------|
| 下载了 GitHub 项目想看 README | 打开 VS Code / 装 Typora | 双击 `seemd.html` → 拖入 |
| WSL 终端里有个 .md 想看渲染效果 | `cat` 看纯文本 / 启动 IDE | `explorer.exe seemd.html` → 拖入 |
| 朋友发来一个 .md 文件 | 打开笔记软件 / 找在线工具 | 双击 → 拖入 |
| U 盘拷了一堆 .md 文档 | 需要对方电脑也有 MD 工具 | 把 `seemd.html` 一起拷进去 |

**一个文件，解决所有「临时看 MD」的场景。**

---

## 🚀 一分钟上手

### 📥 下载

```bash
# 一键获取（推荐）
curl -LO https://github.com/ksamantha/seemd/releases/latest/download/seemd.html

# 或者 clone 仓库
git clone https://github.com/ksamantha/seemd.git
```

### ▶️ 使用

```bash
# Windows / macOS / Linux
双击 seemd.html → 浏览器打开 → 拖入 .md 文件

# WSL 用户
explorer.exe seemd.html
# 然后在浏览器顶栏粘贴 WSL 路径 → 一键打开目录 → 拖入
```

> 🎬 **效果演示：** *（GIF 动图待补充）*

---

## 🎯 核心特性

| 特性 | 说明 |
|------|------|
| 🪶 **零安装** | 一个 82KB 的 HTML 文件，双击即用 |
| 📂 **拖入即看** | 从文件管理器拖拽 .md 文件到浏览器，即刻渲染 |
| 🐧 **WSL 原生支持** | 粘贴 WSL 路径（如 `/home/hw/README.md`），一键转换 UNC 路径并打开 Explorer |
| 📑 **多标签页** | 同时打开多个文件，支持拖拽排序 |
| 🌙 **亮/暗主题** | 一键切换，跟随系统 |
| 🎨 **代码高亮** | highlight.js 190+ 语言语法高亮 |
| 🧭 **大纲导航** | 自动生成文档大纲，scroll spy 实时跟踪 |
| 🔍 **页面搜索** | Ctrl+F 全文搜索，高亮匹配 |
| 📐 **数学公式** | KaTeX 按需加载 |
| 📊 **Mermaid 图表** | 流程图、时序图等按需加载 |
| ⚡ **快捷键** | Ctrl+O 打开 · Ctrl+W 关闭 · Ctrl+D 主题切换 |
| 💾 **状态持久化** | 标签页、主题、WSL 收藏等设置自动保存 |
| 🔒 **完全离线** | CDN 缓存一次后不依赖网络 |
| 🕵️ **隐私优先** | 文件不上传任何服务器 |

---

## 🎮 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+O` | 打开文件 |
| `Ctrl+W` | 关闭标签页 |
| `Ctrl+Tab` | 切换标签页 |
| `Ctrl+D` | 切换主题 |
| `Ctrl+F` | 页面搜索 |
| `Ctrl+\` | 切换大纲 |
| `Ctrl+Shift+S` | 源码/渲染视图 |

---

## 🛠 技术栈

- **[marked.js](https://marked.js.org/)** — Markdown 渲染引擎
- **[highlight.js](https://highlightjs.org/)** — 代码语法高亮（190+ 语言）
- **[Mermaid](https://mermaid.js.org/)** — 图表渲染（按需加载）
- **[KaTeX](https://katex.org/)** — 数学公式（按需加载）
- **Vanilla JS** — 零框架，纯原生

---

## 📸 竞品对比

| | SeeMD | MDHTML | Typora | VS Code | glow |
|---|-------|--------|--------|---------|------|
| **安装** | 0 步 | 0 步 | 3 步 | 3 步 | 1 步 |
| **大小** | 82 KB | ~100 KB | ~80 MB | ~300 MB | ~10 MB |
| **WSL 支持** | ✅ 原生 | ❌ | ❌ | ❌（需 Remote） | ❌ |
| **图形化** | ✅ 完整 | 部分 | ✅ | ✅ | ❌ 终端 |
| **离线** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Mermaid/KaTeX** | ✅ | ❌ | ✅ | ✅ | ❌ |

> 完整的竞品分析见 [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md)

---

## 🤝 贡献

Issues 和 PR 欢迎！想提需求或报 Bug，直接开 [Issue](https://github.com/ksamantha/seemd/issues/new)。

开发方向（见 [TASKS.md](TASKS.md)）：
- Phase 1 ✅ — 核心 MVP（完成）
- Phase 2 ✅ — 完善功能（完成）
- Phase 3 🚧 — 社区反馈迭代

---

## 📄 许可

MIT © [ksamantha](https://github.com/ksamantha)
