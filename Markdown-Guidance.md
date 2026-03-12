# Markdown Guidance

> 源文件：`src/server/markdown/render.ts`、`src/server/markdown/pipeline.ts`、`src/server/markdown/sanitize.ts`、`src/plugins/rehype-image-width.mjs`、`src/styles/markdown-extend.styl`

## 单一真相

### 服务端渲染唯一入口

统一使用 `src/server/markdown/render.ts`：

```typescript
import { renderMarkdown, renderMarkdownHtml, renderMarkdownForFeed } from "@/server/markdown/render";

const html = await renderMarkdown(markdown, { target: "page" });
const html2 = await renderMarkdownHtml(markdown);
const encryptedHtml = await renderMarkdown(markdown, { target: "encrypted" });
const feedHtml = await renderMarkdownForFeed(markdown, site);
```

业务页面不要自行创建新的 `unified().use(...)` 链路。

### 插件配置唯一来源

- `remarkPlugins` / `rehypePlugins` 统一在 `src/server/markdown/pipeline.ts`。
- `astro.config.mjs` 与 `render.ts` 共用该配置。

### 安全净化唯一入口

统一净化函数：`sanitizeMarkdownHtml()`。

## v0.9.2 安全变更

- 可信 iframe 源白名单（如 YouTube、Bilibili、Apple Music、Notion）命中后授予受控 sandbox。
- 用户提供的 iframe `sandbox` 会被覆盖为安全值。
- 协议相对 URL 与异常 iframe 路径会被规范化。
- 样式白名单收敛：仅保留基础排版样式与受控 iframe 布局样式。
- 默认不允许 `img data:`，`blob:` 仅在受控预览链路可选放开（`allowBlobImages`）。
- 对绝对 `http/https` Markdown 图片自动补 `referrerpolicy="no-referrer"`。
- 同步写入 Fancybox 复用的 `data-referrer-policy` / `data-cross-origin`，避免放大层与底部缩略图重新触发第三方防盗链。

## 外链图片策略

当前 Markdown 外链图片不走 `/api/v1/public/assets/:id` 或 `/api/v1/assets/:id` 代理，而是直接渲染为浏览器原生 `<img src="https://...">` 请求。

为降低第三方图床防盗链 403，统一规则如下：

- 绝对 `http/https` 图片：自动补 `referrerpolicy="no-referrer"`。
- 已知高风险域名（当前为 `hdslb.com` 族）：额外补 `crossorigin="anonymous"`。
- 站内相对路径、Directus 代理图、`blob:` 预览图不套用外链防盗链属性。

Fancybox 图片查看链路会继承正文图片上的这些属性：

- 放大层主图：`src/scripts/layout/fancybox-init.ts` + `src/utils/fancybox-zoomable-image.ts`
- 底部缩略图栏：`src/scripts/layout/fancybox-init.ts` 在 `Carousel.thumbs:ready` 后回填属性

## 渲染目标

| 目标 | 说明 |
| ---- | ---- |
| `page` | 页面正文渲染：完整插件链 + Expressive Code 二次处理 |
| `encrypted` | 密码保护内容渲染 |
| `feed` | Feed 渲染：图片地址绝对化，移除页面交互依赖 |

## 页面接入标准

```astro
---
import Markdown from "@components/misc/Markdown.astro";
import { renderMarkdown } from "@/server/markdown/render";

const html = await renderMarkdown(String(markdownSource || ""), { target: "page" });
---

<Markdown class="markdown-content">
  <Fragment set:html={html} />
</Markdown>
```

## 语法支持（精简）

### GFM

- 表格
- 删除线
- 任务列表

### 数学公式

```markdown
$$
E = mc^2
$$
```

### 警示框

```markdown
> [!NOTE]
> 这是一个提示
```

### Directive 组件

```markdown
::github{repo="owner/repo"}
```

### 图片块扩展

- 独立成段的 Markdown 图片，以及“链接包裹图片”会被自动包裹成 `<figure class="md-image-figure">`。
- 图片 `alt` 文本默认会同时作为 `alt` 与 `<figcaption class="md-image-caption">` 的来源。
- `w-60%` 这类宽度标记会被写入图片 `width` 属性，并从最终 `alt` / 图注文本中剥离。
- `{center}` 是图片块级布局标记，会为 `<figure>` 追加 `md-image-figure--center`，同时让图片与图注居中；未声明时继续保持左对齐。
- 上述扩展只作用于独立图片块，不作用于夹在正文段落中的内联图片。

```markdown
![默认左对齐图片](https://example.com/demo.png)

![居中图片 {center}](https://example.com/demo.png)

![居中且限制宽度的图片 w-60% {center}](https://example.com/demo.png)

[![链接图片 {center}](https://example.com/demo.png)](https://example.com)
```

### Mermaid

```mermaid
graph LR
  A[开始] --> B[结束]
```

- 页面正文与密码解锁后的正文容器默认带 `data-mermaid-interactive="true"`，由统一运行时接管 Mermaid 渲染。
- 桌面端支持滚轮缩放、拖拽平移与重置按钮；粗指针设备默认关闭交互，避免与页面滚动冲突。
- Mermaid 会在布局稳定后再渲染，避免过渡动画或宽度为 `0` 的容器生成异常 SVG 尺寸。

## 故障排查

1. 页面渲染异常：检查 `render.ts` 入口与 `pipeline.ts` 插件顺序。
2. 标签/属性被过滤：检查 `sanitize.ts` 白名单与 transform 逻辑。
3. iframe 不显示：检查是否命中可信 host、`src` 是否被规范化、样式是否在白名单中。
4. 预览图片失效：确认预览链路是否启用了 `allowBlobImages`。
5. `{center}` 或 `w-60%` 不生效：确认图片是“单独成段”写法，而不是夹在正文段落里的内联图片。
6. 外链图片页内能显示但 Fancybox 报错：检查正文 `<img>` 上是否存在 `referrerpolicy` 与 `data-referrer-policy`，再检查 `fancybox-init.ts` 是否已接入自定义 Zoomable/Thumbs 兼容逻辑。
7. Mermaid 图无法缩放或尺寸异常：检查容器是否保留 `data-mermaid-interactive="true"`，确认当前不是粗指针设备，并等待布局过渡结束后再排查。

## 相关文件

- `src/server/markdown/render.ts`
- `src/server/markdown/pipeline.ts`
- `src/server/markdown/sanitize.ts`
- `src/plugins/rehype-image-width.mjs`
- `src/server/markdown/__tests__/render.test.ts`
- `src/server/markdown/__tests__/sanitize.test.ts`
- `src/utils/external-image-policy.ts`
- `src/utils/fancybox-zoomable-image.ts`
- `src/styles/markdown.css`
- `src/styles/markdown-extend.styl`
