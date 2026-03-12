# Architecture Overview

## 技术栈

| 层级 | 技术 | 用途 |
| --- | --- | --- |
| 页面与路由 | Astro 5 + `<ClientRouter />` | 页面、API 端点、客户端导航 |
| 客户端交互 | Svelte 5 + 原生 TypeScript runtime | 岛组件与页面脚本 |
| 样式 | Tailwind CSS 4 + 全局 CSS | 布局、主题、动画、骨架屏 |
| 图片放大 | Fancybox 6 | 正文、相册与通用 `data-fancybox` 预览 |
| 滚动容器 | OverlayScrollbars 2 | 自定义滚动条初始化 |
| CMS / ACL | Directus + SDK 21 | 数据、用户、文件、访问控制 |
| Markdown | unified（remark/rehype） | 服务端 Markdown 渲染链路 |
| 缓存 / 限流 | Upstash Redis（生产） | 限流与缓存 |
| 部署 | Vercel + `@astrojs/vercel` | 静态资源 + Serverless API |

## 高层架构

```mermaid
graph TB
    Browser["浏览器"] --> Pages["Astro 页面 / Layouts"]
    Browser --> API["/api/v1/**"]
    Browser --> AuthAPI["/api/auth/**"]

    Pages --> LayoutShell["Layout.astro"]
    LayoutShell --> MainGrid["MainGridLayout.astro"]
    MainGrid --> LayoutRuntime["src/scripts/layout/index.ts"]
    LayoutRuntime --> TransitionRuntime["transition-hooks.ts + transition-layout-utils.ts"]
    LayoutRuntime --> ScrollRuntime["layout-controller.ts + scroll-ui.ts"]
    LayoutRuntime --> DynamicInit["runDynamicPageInit()"]
    LayoutRuntime --> Enhancers["Fancybox / KaTeX / Progress Overlay"]

    API --> Router["src/server/api/v1/router.ts"]
    AuthAPI --> DirectusAuth["src/server/directus-auth.ts"]
    Router --> DirectusClient["src/server/directus/client.ts"]
    Router --> Domain["src/server/domain/**"]
    DirectusAuth --> Directus
    DirectusClient --> Directus
```

## 前端页面壳层

### `src/layouts/Layout.astro`

`Layout.astro` 是全站 HTML 壳层，负责：

- 注入 `<ClientRouter fallback="swap" />`，启用 Astro 客户端导航
- 注入字体预加载、主题首帧同步、CSRF token 回填、桌面端守卫
- 通过 `ConfigCarrier.astro` 将 `ResolvedSiteSettings` 注入 `window.__CIALLI_RUNTIME_SETTINGS__`
- 根据当前路由首屏写入 `data-layout-mode`、`data-route-home`、`data-route-archive`、`data-route-post-editor`
- 在 `<body>` 内挂载全局持久节点，例如音乐播放器、页面高度扩展占位
- 通过 `bootstrapLayoutRuntime()` 启动前端布局运行时

当前实现把首屏主题、banner 高度扩展、页面缩放都前置到内联脚本中，目的是避免首帧闪烁和导航期间的错位。

### `src/layouts/MainGridLayout.astro`

`MainGridLayout.astro` 是大多数业务页的结构宿主，负责：

- 输出 navbar、banner、主面板、左右侧栏、TOC 容器和固定浮层锚点
- 提供稳定的 `#main-grid`、`#main-container`、`#content-wrapper`、`#sidebar`、`#right-sidebar-slot`
- 提供 `#main-panel-transition-proxy` 宿主和 `TransitionProxySkeletonTemplates`
- 为默认内容区输出 `fallback` 骨架模板
- 对发布页 / 编辑页启用全宽工作台布局

布局形态本身不直接写死在模板里，而是由 `src/utils/main-grid-layout-utils.ts` 根据站点设置、路由类型和 widget 分布计算：

- 是否显示 banner
- 是否显示左栏 / 右栏
- TOC 走浮动模式还是右栏模式
- 是否启用发布页工作台
- 当前网格列数和主内容列位置

## 前端布局运行时

前端导航、骨架屏与布局切换现在是一个完整子系统，而不是单一动画文件。

### 运行时分层

| 分层 | 入口 | 职责 |
| --- | --- | --- |
| 静态宿主 | `Layout.astro` / `MainGridLayout.astro` | 输出稳定 DOM 结构、根节点 class/data attribute、代理壳宿主 |
| 布局推导 | `src/utils/main-grid-layout-utils.ts` | 根据站点设置与路由计算三栏网格、TOC、banner 初始态 |
| 状态模型 | `src/scripts/layout/layout-state.ts` | 维护 `banner` / `collapsed` / `none` 三态 reducer |
| 控制器 | `src/scripts/layout/layout-controller.ts` | 串起 reducer 与 DOM adapter，并处理首页 Logo / 同页导航去重 |
| DOM 适配器 | `src/scripts/layout/layout-dom-adapter.ts` | 统一写入 body class、banner 可见性、navbar、TOC 与滚动补偿 |
| 滚动意图 | `src/scripts/layout/scroll-ui.ts` | 监听 scroll / resize，驱动 `SCROLL_UPDATE`、`COLLAPSE_BANNER` |
| 导航意图 | `src/scripts/layout/transition-hooks.ts` | 接 Astro 生命周期事件，协调骨架屏、代理壳、sidebar 保活、导航收尾 |
| 过渡工具 | `src/scripts/layout/transition-layout-utils.ts` | 管理过渡 class、代理壳装配、几何位移计算、根节点运行时同步 |
| 路由映射 | `src/scripts/layout/enter-skeleton.ts` | 把路由映射到 `EnterSkeletonMode` 与 `TransitionProxyLayoutKey` |
| 第三方增强 | `src/scripts/layout/fancybox-init.ts` / `katex-loader.ts` / `banner-carousel.ts` | 重建放大图、数学公式样式、banner 轮播状态 |
| 页面专属初始化 | `src/scripts/layout/index.ts` | 在首屏与 `cialli:navigation:settled` 后重新挂载页面模块 |

### 当前导航路径

前端运行时实际维护三条切页路径：

1. `banner -> spec`
   当前首页真实处于 banner 布局态时，启动宏观上推动画、显示 transition proxy，并在 swap 前后保持布局连续性。
2. `spec -> banner`
   从普通页回首页时，先把 incoming 文档冻结成 spec 布局提交，再在路由提交后恢复首页 banner，避免 navbar 一帧闪烁。
3. `spec -> spec`
   普通页面之间切换时，不做首页宏观位移，但仍会使用 enter skeleton 与 transition proxy 保持内容连续性。

### Astro 生命周期衔接

根据 Astro 官方 View Transitions 文档，当前实现实际接入这些事件：

- `astro:before-preparation`
  记录导航 token、清理旧状态、决定本次走哪条切页路径，并在当前文档上预热骨架或代理壳。
- `astro:before-swap`
  把当前运行时 class / style / `data-*` 状态同步到 incoming 文档，按 incoming DOM 修正代理壳布局，并处理 sidebar 保活。
- `astro:after-swap`
  标记内容已替换，回填保留的 sidebar，准备 reveal 阶段。
- `astro:page-load`
  等待 View Transition 与自定义 reveal 收尾，再恢复 Fancybox、KaTeX、TOC、页面专属脚本。
- `cialli:navigation:settled`
  在自定义过渡彻底结束后触发，用于延后重初始化较重的页面模块。

> Astro 官方文档里还定义了 `astro:after-preparation`，但当前项目未监听该事件。

## 代理壳与骨架模板

### 活跃的代理壳布局键

当前 resolver 实际会命中的 `TransitionProxyLayoutKey` 只有以下 6 个：

| `layoutKey` | 对应页面形态 |
| --- | --- |
| `sidebar-main` | 左栏 + 主内容，无独立右栏的普通页面 |
| `sidebar-main-right-default` | 左栏 + 主内容 + 默认右栏，例如文章详情 |
| `sidebar-main-right-archive` | 左栏 + 主内容 + 归档筛选右栏 |
| `sidebar-main-right-bangumi` | 左栏 + 主内容 + Bangumi 筛选右栏 |
| `sidebar-main-right-albums` | 左栏 + 主内容 + 相册筛选右栏 |
| `full-width-post-editor` | 发布 / 编辑页全宽工作台 |

`TransitionProxySkeletonTemplates.astro` 中还保留了 `auth-login-split` 与 `main-only` 模板，但当前 `enter-skeleton.ts` 和 `transition-layout-utils.ts` 的 resolver 不会命中它们，它们应视为保留模板，不是现网活跃布局。

### 典型页面接入方式

页面和组件通过统一的 DOM 契约接入骨架与代理壳：

- 列表卡片：`PostCard.astro` 使用 `data-enter-skeleton-target="post-card"`
- 文章详情：`src/pages/posts/[id].astro` 使用 `data-enter-skeleton-target="post-detail"`
- 日记详情：`src/pages/[username]/diary/[id].astro` 复用 `post-detail` 风格骨架入口，但映射为 `diary-detail`
- 用户页、Bangumi、相册、日记列表、后台页、设置页：统一使用 `data-enter-skeleton-page="..."` + `data-enter-skeleton-target="..."`
- 登录 / 注册 / 发布页：分别复用 `AuthLoginSkeletonCard`、`RegisterFormSkeleton`、`PublishPageSkeleton`

## 服务端与数据访问

前端重构没有改变 BFF 与 Directus 授权边界，当前服务端主链路仍然是：

- 入口：`src/pages/api/v1/[...segments].ts`
- 分发：`src/server/api/v1.ts` -> `src/server/api/v1/router.ts`
- Directus 访问：`src/server/directus/client.ts`
- 认证与 session：`src/server/directus-auth.ts`、`src/server/auth/session.ts`
- ACL：`src/server/auth/acl.ts`
- 站点设置：`src/server/site-settings/service.ts`

其中 `site-settings/service.ts` 对前端布局尤其重要，因为 `Layout.astro`、`MainGridLayout.astro` 和 `src/config.ts` 都依赖其归一化结果来确定：

- 主题与字体
- banner / wallpaper / TOC / page scaling
- 音乐播放器、樱花效果、统计脚本等运行时开关

## 请求生命周期

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Layout.astro
    participant R as layout/index.ts
    participant T as transition-hooks.ts
    participant P as 页面专属脚本
    participant API as /api/v1/**

    C->>L: 首屏请求
    L->>L: 注入 ClientRouter / body data / runtime settings
    L->>R: bootstrapLayoutRuntime()
    R->>T: 绑定 Astro 导航生命周期
    R->>P: 首屏 runDynamicPageInit()

    C->>T: 客户端导航
    T->>T: before-preparation 选择骨架与代理壳
    T->>T: before-swap 同步 incoming 文档运行时状态
    T->>T: after-swap 处理 sidebar 保活与 reveal 准备
    T->>P: page-load / navigation:settled 后恢复 Fancybox、KaTeX、页面脚本

    C->>API: 数据请求
    API->>API: Router / Auth / Validation / Domain
    API-->>C: JSON / 资源代理响应
```

## 当前安全边界

当前真正的访问控制仍然是：

1. Directus Public policy
2. Directus Member / capability policies
3. Directus Site Admin policy
4. Directus Administrator

BFF 继续负责产品层安全与编排：

- CSRF
- 限流
- Markdown 安全渲染
- 文件引用清理
- 第三方 API 聚合
- viewer-aware 内容过滤与缓存失效
