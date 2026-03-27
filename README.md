# Markdown 渲染样式说明

本目录用于提供一个可预览、可复用的 Markdown 渲染方案。

当前文件职责如下：

- `index.html`：控制页，负责上传、输入、字体切换和外层布局。
- `shell.css`：控制页壳层样式，不参与 Markdown 内容渲染。
- `preview.html`：独立的 Markdown 预览页，通过 `iframe` 嵌入到控制页中。
- `preview-shell.css`：预览页壳层样式，只负责预览页背景、留白和空状态。
- `markdown.css`：纯 Markdown 基础样式层，可单独复制到其他项目中使用。
- `markdown-runtime.css`：当前预览器的运行时扩展样式，主要承接代码行号、脚注、callout。
- `preview.js`：Markdown 解析、脚注处理、代码行号和高度同步逻辑。
- `app.js`：控制页脚本，负责向 `iframe` 发送渲染内容和字体设置。

## 使用建议

如果你的项目只需要一份通用 Markdown 内容样式：

```html
<link rel="stylesheet" href="./markdown.css">
```

可直接复制文件至Obsidian样式文件夹内 `./.obsidian/snippets`

## 基础 Token

这些 token 定义在 `markdown.css` 的 `:root` 中，是整个 Markdown 视觉规范的基础。

### 色彩 Token

| Token | 值 | 用途 |
| --- | --- | --- |
| `--line` | `rgba(24, 144, 255, 0.14)` | 常规分隔线、弱边框 |
| `--line-strong` | `rgba(24, 144, 255, 0.24)` | 强分隔线，如 H1 下边线 |
| `--text` | `#243447` | 正文主文本 |
| `--text-soft` | `#5f748d` | 次级文本，如脚注区文字 |
| `--heading` | `#10243e` | 标题和强强调文本 |
| `--accent` | `#1890ff` | 主题色、链接、列表 marker |
| `--accent-soft` | `rgba(24, 144, 255, 0.14)` | 主题弱化背景 |
| `--quote` | `#47617d` | 引用文字 |
| `--quote-bg` | `rgba(24, 144, 255, 0.05)` | 引用背景 |
| `--emphasis` | `#2f5f93` | 斜体、轻强调文字 |
| `--code-bg` | `#0f1b2d` | 代码块背景 |
| `--code-border` | `rgba(117, 192, 255, 0.2)` | 代码块边框 |
| `--code-text` | `#eaf4ff` | 代码块文字 |
| `--inline-code-bg` | `rgba(24, 144, 255, 0.1)` | 行内代码背景 |
| `--inline-code-text` | `#0958d9` | 行内代码文字 |
| `--table-head-bg` | `rgba(24, 144, 255, 0.08)` | 表头背景 |
| `--mark-bg` | `linear-gradient(120deg, rgba(24, 144, 255, 0.16), rgba(111, 199, 255, 0.28))` | 高亮标记背景 |

### 圆角 Token

| Token | 值 | 用途 |
| --- | --- | --- |
| `--radius-lg` | `16px` | 大圆角，用于图片等大块元素 |
| `--radius-md` | `8px` | 中圆角，当前与大圆角保持一致 |
| `--radius-sm` | `4px` | 小圆角，用于行内代码等小元素 |

### 字体与宽度 Token

| Token | 值 | 用途 |
| --- | --- | --- |
| `--font-body` | `"Microsoft YaHei", "微软雅黑", "PingFang SC", "Hiragino Sans GB", sans-serif` | 正文字体 |
| `--font-mono` | `"Microsoft YaHei", "微软雅黑", "PingFang SC", "Hiragino Sans GB", sans-serif` | 当前代码相关字体 |
| `--content-width` | `800px` | Markdown 实际阅读宽度 |

## 排版规范

### 正文

- 字号：`16px`
- 字重：`400`
- 行高：`1.8`
- 段落间距：`16px`
- 阅读宽度：`800px`

### 标题

| 层级 | 字号 | 字重 | 行高 | 上下间距 |
| --- | --- | --- | --- | --- |
| `h1` | `24px` | `700` | `1.5` | `28px 0 14px` |
| `h2` | `20px` | `700` | `1.5` | `28px 0 14px` |
| `h3` | `18px` | `700` | `1.5` | `28px 0 14px` |
| `h4` | `16px` | `700` | `1.5` | `28px 0 14px` |
| `h5` | `16px` | `700` | `1.5` | `28px 0 14px` |
| `h6` | `16px` | `700` | `1.5` | `28px 0 14px` |

附加规则：

- `h1` 带底部分隔线。
- `h2` 带左侧主题色强调线。

## 元素规范

### 链接

- 使用 `--accent`
- 默认底部 1px 细线
- `hover` 状态加粗到底部 2px

### 行内代码

- 背景：`--inline-code-bg`
- 文本：`--inline-code-text`
- 圆角：`4px`
- 字号：正文的 `0.88em`

### 代码块

- 背景：`--code-bg`
- 文本：`--code-text`
- 外边距：`24px 0`
- 内边距：`22px 24px`
- 圆角：`8px`
- 边框：`1px solid var(--code-border)`

### 引用块

- 外边距：`24px 0`
- 内边距：`0.72em 1em`
- 左侧边框：`4px solid rgba(24, 144, 255, 0.5)`
- 背景：`--quote-bg`
- 文本：`--quote`
- 圆角：右侧 `8px`

### 列表

- 列表外边距：`1.1em 0 1.1em 1.4em`
- 列表项间距：`0.45em`
- marker 颜色：`--accent`

### 表格

- 外边距：`24px 0`
- 字号：`14px`
- 单元格内边距：`8px`
- 表头背景：`--table-head-bg`
- 偶数行背景：`rgba(24, 144, 255, 0.04)`
- 外轮廓：`box-shadow: 0 0 0 1px rgba(24, 144, 255, 0.14)`
- 圆角：`8px`

### 图片

- 最大宽度：`100%`
- 居中展示
- 外边距：`1.8em auto`
- 圆角：`16px`

### 分割线

- 高度：`1px`
- 外边距：`24px 0`
- 颜色：蓝色透明渐变

### 高亮标记

- 背景：`--mark-bg`
- 内边距：`0.12em 0.28em`

## 运行时扩展规范

这些规则不属于“纯 Markdown 基础样式”，已经被拆到 `markdown-runtime.css`。

### 代码行号

- 依赖 `preview.js` 生成 `.has-line-numbers`、`.code-line`、`.code-line__content`
- 行号列宽：`36px`
- 内容列：`minmax(0, 1fr)`
- 列间距：`12px`
- 内容自动换行，不出现横向滚动条

### 脚注

- 脚注区顶部有独立分隔线
- 脚注标题字号：`14px`
- 脚注内容字号：`14px`
- 正文中的脚注引用字号：`12px`
- 正文中的脚注引用左右间距：`4px`

### Callout

- 当前仅保留块级外边距：`1.8em 0`


