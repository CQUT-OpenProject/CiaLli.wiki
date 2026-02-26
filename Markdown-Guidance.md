# Markdown Guidance

> 源文件：`src/server/markdown/render.ts`、`src/server/markdown/pipeline.ts`、`src/server/markdown/sanitize.ts`

## 单一真相

### 服务端渲染唯一入口

统一使用 `src/server/markdown/render.ts`：

```typescript
import { renderMarkdown, renderMarkdownHtml, renderMarkdownForFeed } from "@/server/markdown/render";

// 页面渲染
const html = await renderMarkdown(markdown, { target: "page" });

// 页面渲染（快捷方式，等价于 target: "page"）
const html2 = await renderMarkdownHtml(markdown);

// 密码保护内容渲染
const encryptedHtml = await renderMarkdown(markdown, { target: "encrypted" });

// Feed 渲染
const feedHtml = await renderMarkdownForFeed(markdown, site);
```

业务页面**不得**自行创建 `unified().use(...)` 新链路。

### 插件配置唯一来源

统一插件定义在 `src/server/markdown/pipeline.ts`：

- `remarkPlugins`：remark 解析插件
- `rehypePlugins`：rehype HTML 处理插件

`astro.config.mjs` 与 `render.ts` 都引用该文件，确保插件逻辑一致。

### 安全净化唯一入口

统一净化函数：`src/server/markdown/sanitize.ts` 中的 `sanitizeMarkdownHtml()`。

禁止绕过此函数直接输出未净化 HTML。

当前净化策略要点：

- 默认仅允许 `http/https/mailto/tel`，图片默认不允许 `blob:`（预览链路可按需开启）。
- `iframe` 强制写入空 `sandbox`。
- 仅允许基础排版样式，阻断可覆盖页面的高风险样式能力。

## 全链路架构

### 渲染目标

`MarkdownRenderTarget`（定义于 `render.ts`）控制渲染管线行为：

| 目标 | 说明 |
| ---- | ---- |
| `"page"` | 页面正文渲染：完整插件链 + Expressive Code 二次处理 |
| `"encrypted"` | 密码保护内容渲染：与 `page` 类似，客户端解密后渲染 |
| `"feed"` | RSS/Atom Feed 渲染：不注入交互 UI，图片地址绝对化 |

```text
Directus body_markdown / 本地文章正文
  -> renderMarkdown()                        [src/server/markdown/render.ts]
     -> remarkParse
     -> remarkPlugins                        [src/server/markdown/pipeline.ts]
     -> remarkRehype + rehypeRaw
     -> rehypePlugins                        [src/server/markdown/pipeline.ts]
     -> rehypeStringify
     -> sanitizeMarkdownHtml()               [src/server/markdown/sanitize.ts]
     -> (page/encrypted) expressive-code 二次处理
     -> 页面 <Fragment set:html={html}>
     -> <Markdown/> 容器样式与 runtime 注入 [src/components/misc/Markdown.astro]
     -> 客户端增强（复制/TOC/Mermaid/GitHub 卡片）
```

## 插件顺序与职责

### remark 插件（解析阶段）

1. `remarkMath`：数学语法解析
2. `remarkGfm`：GFM（表格、删除线、任务列表等）
3. `remarkContent`：提取摘要、阅读时长、字数
4. `remarkGithubAdmonitionsToDirectives`：GitHub admonition 转 directive
5. `remarkDirective`：启用 directive 语法
6. `remarkSectionize`：章节化结构
7. `parseDirectiveNode`：directive AST 到 hName/hProperties
8. `remarkMermaid`：Mermaid 代码块转占位节点

### rehype 插件（HTML 生成阶段）

1. `rehypeKatex`：公式 HTML 化
2. `rehypeSlug`：为标题生成 id
3. `rehypeWrapTable`：表格包裹 `.table-wrapper`
4. `rehypeMermaid`：Mermaid 占位节点转渲染容器
5. `rehypeImageWidth`：图片宽度语法与 figure/figcaption 处理
6. `rehype-components`：指令组件映射
7. `rehype-autolink-headings`：标题锚点 `#` 注入

## 页面接入标准

### 页面正文接入

```astro
---
import Markdown from "@components/misc/Markdown.astro";
import { renderMarkdown } from "@/server/markdown/render";

const html = await renderMarkdown(String(markdownSource || ""), {
  target: "page",
});
---

<Markdown class="markdown-content">
  <Fragment set:html={html} />
</Markdown>
```

参考：`src/pages/posts/[id].astro`、`src/pages/[username]/diary/[id].astro`

### Feed 接入

```typescript
import { renderMarkdownForFeed } from "@/server/markdown/render";

const html = await renderMarkdownForFeed(article.body_markdown, site);
```

Feed 输出会：

- 不注入 Expressive Code 交互 UI
- 图片地址绝对化
- 保持安全净化

## 支持的 Markdown 语法

### GFM 扩展

- 表格
- 删除线 `~~text~~`
- 任务列表 `- [ ] task`
- 自动链接识别

### 数学公式

行内公式：`$E=mc^2$`

块级公式：

```markdown
$$
E = mc^2
$$
```

### 警示框

```markdown
> [!NOTE]
> 这是一个提示

> [!WARNING]
> 这是一个警告

> [!TIP]
> 这是一个建议
```

### Directive 组件

```markdown
::github{repo="owner/repo"}

:spoiler[点击展开]{summary="摘要"}
隐藏的内容
::
```

### 图片增强

`rehypeImageWidth` 插件（`src/plugins/rehype-image-width.mjs`）为图片提供增强语法支持：

**基本图注**：图片标题（`title` 属性）将自动渲染为 `<figcaption>` 图注，整体包裹在 `<figure>` 内。

```markdown
![alt](image.jpg "这是图注文字")
```

输出：

```html
<figure>
  <img src="image.jpg" alt="alt" />
  <figcaption>这是图注文字</figcaption>
</figure>
```

**`w-N%` 宽度语法**：在 alt 文字末尾追加 `|w-N%` 控制图片显示宽度（N 为 1–100 整数）。

```markdown
![图片说明|w-60%](image.jpg "图注")
```

输出图片宽度为 60%，alt 中的 `|w-60%` 部分会被自动剥离不显示。

**链接包裹图片**：图片外层的 `<a>` 链接与 `<figure>` 兼容，链接元素会移至 figure 内图片上方，figcaption 保留在 figure 底部。

```markdown
[![alt](image.jpg "图注")](https://example.com)
```

### Mermaid 图表

```mermaid
graph LR
  A[开始] --> B{判断}
  B -->|是| C[执行]
  B -->|否| D[结束]
```

## 常见问题排障

### GFM 删除线 `~~` 不生效

- 检查 `pipeline.ts` 是否包含 `remarkGfm`
- 渲染入口是否经过 `renderMarkdown()`
- sanitize 是否允许 `del` 标签

### 代码块无高亮

- `render.ts` 是否检测到 `<pre><code>`
- `rehype-expressive-code` 是否执行成功
- 页面是否加载 `expressive-code.css`

### 复制按钮点击无效

- HTML 是否有 `.copy-btn`
- `setupCodeCopyDelegation()` 是否执行
- 是否被重复初始化

### TOC 不生成或高亮错乱

- 标题是否存在 id（`rehypeSlug`）
- Markdown 容器选择器是否匹配
- Swup 切页后是否触发 TOC reinit

### TOC 跳转被导航栏遮挡

- 是否通过 `scrollToHashBelowTocBaseline`
- `toc-offset.ts` 是否正确计算导航栏高度
- 避免直接使用 `scrollIntoView()`

### Mermaid 不渲染

- Markdown 中代码块语言是否为 `mermaid`
- `remark-mermaid` 与 `rehype-mermaid` 是否执行
- `mermaid-runtime.ts` 是否加载且 CDN 可用

### 图片未显示 figure / 图注不出现

- 图片是否带 `title` 属性（即 `![alt](url "title")`），无 title 不生成 figcaption
- `rehypeImageWidth` 是否在 `pipeline.ts` 的 rehype 插件链中
- `w-N%` 语法中 N 须为整数（1–100），格式为 `|w-N%` 紧接在 alt 末尾
- 检查 `sanitize.ts` 白名单是否包含 `figure`、`figcaption` 标签

## 扩展新能力的标准流程

1. 判断归属层：
   - 语法解析变化 → `remark` 层
   - HTML 结构变换 → `rehype` 层
   - 安全边界变化 → `sanitize.ts`
   - 代码块视觉与交互 → `render.ts` + `expressive-code.css`
   - 运行时交互 → `src/scripts/*runtime*.ts`
   - 仅样式变化 → CSS 文件

2. 在 `pipeline.ts` 或插件中实现最小变更
3. 确认 `render.ts` 是否需要分支处理（feed/page）
4. 更新 `sanitize.ts` 白名单（若新增标签/属性）
5. 添加或调整样式文件
6. 如需交互，接入统一 runtime 初始化机制

## 禁止事项

1. 在页面文件里直接写新的 `unified()` 渲染器
2. 跳过 `sanitizeMarkdownHtml()` 直接输出 HTML
3. 自己再写一套代码复制按钮绑定逻辑
4. 自己再写一套 TOC 标题抓取与锚点滚动逻辑
5. 在 Markdown 锚点跳转中直接使用 `scrollIntoView()`
6. 将同一语法在多个插件重复处理

## 关键文件总览

### 渲染与安全

- `src/server/markdown/render.ts` - 渲染入口
- `src/server/markdown/pipeline.ts` - 插件配置
- `src/server/markdown/sanitize.ts` - HTML 净化
- `src/plugins/rehype-image-width.mjs` - 图片增强插件（figure/figcaption/宽度语法）

### 客户端增强

- `src/components/misc/Markdown.astro` - 容器组件
- `src/scripts/code-copy.ts` - 代码复制
- `src/scripts/mermaid-runtime.ts` - Mermaid 渲染
- `src/scripts/github-card-runtime.ts` - GitHub 卡片
- `src/utils/markdown-toc.ts` - TOC 标题收集
- `src/utils/hash-scroll.ts` - 锚点滚动

### 样式

- `src/styles/markdown.css` - 基础样式
- `src/styles/markdown-extend.styl` - 扩展样式
- `src/styles/expressive-code.css` - 代码块 UI
