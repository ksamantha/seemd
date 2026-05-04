# 🐧 SeeMD

> 一个 HTML 文件，双击打开，拖入 Markdown 文件就能看。

[![Version](https://img.shields.io/badge/version-1.1.0-blue)](https://github.com/ksamantha/seemd/releases)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![File Size](https://img.shields.io/badge/size-82%20KB-brightgreen)](seemd.html)

---

## ✨ 特性

- **零安装** — 一个 HTML 文件，双击即用
- **拖拽即看** — 从资源管理器拖入 `.md` 文件，即刻渲染
- **多标签页** — 同时查看多个文档，支持拖拽排序
- **GFM 全语法** — 表格、任务列表、脚注、Emoji、高亮
- **代码高亮** — highlight.js 190+ 语言语法高亮
- **大纲导航** — 自动生成文档大纲，scroll spy 实时跟踪
- **页面搜索** — Ctrl+F 全文搜索，高亮匹配
- **亮/暗主题** — 一键切换，跟随系统
- **WSL 支持** — 粘贴 Linux 路径，一键打开资源管理器
- **离线优先** — 核心功能不依赖网络

## 🚀 使用

### Windows / macOS / Linux

```
双击 seemd.html → 浏览器打开 → 拖入 .md 文件
```

### WSL 用户

```bash
# 在 WSL 终端中
explorer.exe seemd.html
# 顶栏粘贴: /home/user/docs/ → 按回车 → 资源管理器打开 → 拖入
```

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

## 📸 截图

> 拖入 Markdown 文件后的效果，包含大纲导航和代码高亮。

## 🛠 技术栈

- **marked.js** — Markdown 渲染
- **highlight.js** — 代码语法高亮
- **Mermaid** — 图表（按需加载）
- **KaTeX** — 数学公式（按需加载）
- **Vanilla JS** — 零框架，纯原生

## 📄 许可

MIT © ksamantha
