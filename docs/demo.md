# 🐧 SeeMD — 特性展示

> 欢迎！这份示例文档展示了 SeeMD 支持的全部功能。
>
> **提示：** 你也可以从文件管理器拖入任意 `.md` 文件到浏览器窗口。

---

## ✨ 格式支持

**粗体** · *斜体* · ~~删除线~~ · ==高亮== · `行内代码`

- 无序列表
- 二级项
  - 嵌套列表

1. 有序列表
2. 第二项
   - 混合嵌套

- [x] 已完成任务
- [ ] 待办事项

---

## 📊 表格

| 工具 | 安装 | 大小 | WSL 支持 |
|------|------|------|---------|
| **SeeMD** | 0 步 | 82 KB | ✅ 原生 |
| Typora | 3 步 | 80 MB | ❌ |
| VS Code | 3 步 | 300 MB | ⚠️ 需 Remote |

---

## 📐 数学公式

行内公式: $E = mc^2$

块级公式:

$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

---

## 📊 Mermaid 图表

```mermaid
graph TD
    A[拖入 .md 文件] --> B{marked.js 解析}
    B --> C[GFM 渲染]
    B --> D[代码高亮]
    B --> E[Mermaid / KaTeX]
    C --> F[HTML 输出]
    D --> F
    E --> F
```

```mermaid
sequenceDiagram
    用户->>SeeMD: 拖入文件
    SeeMD->>marked.js: 解析 Markdown
    marked.js->>SeeMD: 返回 HTML
    SeeMD->>highlight.js: 代码高亮
    SeeMD->>用户: 渲染完成
```

---

## 💻 代码高亮

**Python:**
```python
def hello(name: str) -> str:
    """SeeMD 支持 190+ 语言语法高亮"""
    return f"Hello, {name}!"

print(hello("World"))
```

**JavaScript:**
```javascript
const handler = async (req, res) => {
  const { file } = req.query;
  const content = await readFile(file);
  res.json({ content, length: content.length });
};
```

**Go:**
```go
package main

import "fmt"

func main() {
    tabs := []string{"README.md", "API.md", "notes.md"}
    for _, tab := range tabs {
        fmt.Printf("Opening: %s\n", tab)
    }
}
```

---

## 📑 引用块

> 单层引用
>
> > 嵌套引用
> >
> > > 三层嵌套
>
> 回到外层

---

## 锚点导航

右侧的大纲面板会自动生成标题树，点击即可跳转。Scroll spy 高亮当前阅读位置。

---

## 状态持久化

关闭页面后，标签页、主题、WSL 收藏目录会自动保存，下次打开自动恢复。
