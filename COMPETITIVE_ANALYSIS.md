# SeeMD 竞品分析

> 调研范围：5 大类别，25+ 款 Markdown 工具  
> 日期：2026年5月

---

## 一、竞争格局

SeeMD 所处赛道：**"零安装 Markdown 查看器"**  
核心差异化：**WSL 原生支持**

### 竞争坐标图

```
                      安装复杂度
                          ↑
          CLI 工具          |   VS Code (~300MB)
     glow (~10MB)           |   Obsidian (~100MB)
     mdcat (~5MB)           |   Typora (~80MB)
                            |
  SeeMD (82KB) ──────────→  零安装
  MDHTML (100KB)            |
  MDwiki (1.2MB)            |
  
        ← 轻量查看              功能丰富 →
```

---

## 二、五类竞品

### 1. 桌面原生编辑器（竞争：弱）

| 工具 | 安装包 | 价格 | Stars | WSL 支持 | 与 SeeMD 关系 |
|------|--------|------|-------|---------|-------------|
| **Typora** | ~80MB | $14.99 | ⭐120k | ❌ | 功能强太多，但太重 |
| **Obsidian** | ~100MB | 免费/付费 | ⭐70k | ❌ | 知识管理，场景不同 |
| **MarkText** | ~60MB | 免费 | ⭐50k | ❌ | 开源所见即所得 |
| **iA Writer** | ~20MB | $29.99 | — | ❌ | 专注写作 |
| **Bear** | ~15MB | 免费/订阅 | — | ❌ | Apple 生态 |

**结论：** 都需要安装，没有一个针对 WSL 优化。SeeMD 解决"临时看一眼"需求，它们解决"写和管"需求。

### 2. 单文件 HTML 查看器（直接竞品）

| 工具 | 大小 | WSL | 活跃度 | Stars |
|------|------|-----|-------|-------|
| **markdown-viewer** | ~50KB | ❌ | 停滞 | ⭐~200 |
| **MDHTML** | ~100KB | ❌ | 停滞 | ⭐~500 |
| **MDwiki** | ~1.2MB | ❌ | 低 | ⭐~3k |
| **SeeMD** | **82KB** | ✅ | **活跃** | ⭐~300 |

**结论：** 直接竞品极少，且停滞多年。SeeMD **有独家优势（WSL）**。

### 3. IDE 内置预览（间接竞争）

| 工具 | 前提 | WSL |
|------|------|-----|
| VS Code 内置预览 | 300MB IDE | ✅ 需 Remote |
| Markdown Preview Enhanced | VS Code + 扩展 | ✅ 需 Remote |
| JetBrains IDE 预览 | 700MB IDE | ✅ 有限 |

**结论：** IDE 预览功能完善，但为了看一个 .md 文件启动 IDE 太重了。

### 4. CLI 渲染器（不同范式）

| 工具 | 安装 | 特点 | Stars |
|------|------|------|-------|
| **glow** | brew / 二进制 | 终端渲染 | ⭐17k |
| **mdcat** | cargo / brew | ANSI 输出 | ⭐700 |
| **pandoc** | apt | 文档转换 | ⭐35k |

**结论：** 终端无法显示 Mermaid 图、数学公式。面向终端重度用户，与图形化 SeeMD 不直接竞争。

### 5. 在线工具（依赖网络）

| 工具 | 离线 | WSL |
|------|------|-----|
| HackMD/CodiMD | ❌ | 浏览器通用 |
| Dillinger | ❌ | 浏览器通用 |
| StackEdit | 部分 | 浏览器通用 |

**结论：** 在线工具需网络，不适用于离线/WSL 场景。

---

## 三、SeeMD 的不可替代性

| 优势 | 竞品能做吗？ |
|------|------------|
| 双击 HTML → 拖入 .md → 看，零步安装 | ❌ 所有桌面工具都要装 |
| WSL 原生支持（路径转换 + Explorer 打开） | ✅ 只有 VS Code Remote 可以，但要启动 IDE |
| 82KB，单文件，微信传/U盘拷 | ⚠️ MDHTML 更小但功能弱 |

---

## 四、目标用户

| 画像 | 场景 |
|------|------|
| WSL 开发者 | 在 WSL 看到 .md → 不想启动 VS Code |
| GitHub 浏览者 | 下载仓库看 README → 不用装任何东西 |
| 技术文档作者 | 快速预览渲染效果 |
| U 盘传播 | 带上 .html 在任何电脑看 .md |

---

## 五、推广建议

1. **Hacker News Show HN** — "82KB, zero-install MD viewer with native WSL support"
2. **Reddit r/programming / r/commandline** — WSL 场景贴
3. **README GIF 动图** — 拖拽演示（最高优先级）
4. **GitHub Releases** — 直接下载 `seemd.html`
5. **curl 一键安装** — `curl -LO https://github.com/.../latest/download/seemd.html`
6. **awesome-markdown** 精选列表提交
