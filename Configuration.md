# Configuration

## 必需环境变量

| 变量 | 用途 |
| --- | --- |
| `DIRECTUS_URL` | Directus 地址 |
| `DIRECTUS_STATIC_TOKEN` | 服务端 service access token |
| `BANGUMI_TOKEN_ENCRYPTION_KEY` | Bangumi token 加解密 |

## 静态 Token 的职责

`DIRECTUS_STATIC_TOKEN` 现在只用于：

- Directus service access
- schema / role / policy 维护
- 少量后台编排任务

普通用户业务读写不再依赖静态 Token 放权。

## Astro 导航基础配置

### `astro.config.mjs`

当前与客户端导航体感直接相关的 Astro 配置是：

| 配置 | 当前值 | 作用 |
| --- | --- | --- |
| `output` | `"static"` | 页面构建输出模式 |
| `prefetch.prefetchAll` | `false` | 不做全站预取 |
| `prefetch.defaultStrategy` | `"hover"` | 鼠标悬停时预取目标页面 |

### `Layout.astro`

`Layout.astro` 里额外定义了导航运行时基线：

| 配置 / 节点 | 当前值 / 行为 | 作用 |
| --- | --- | --- |
| `<ClientRouter fallback="swap" />` | 启用 Astro 客户端导航 | 当前浏览器支持 View Transitions 时走 Astro 导航生命周期；不支持时退回直接 swap |
| `data-overlayscrollbars-initialize` | 写在 `<html>` 与 `<body>` 上 | 让 OverlayScrollbars 预先知道需要初始化的容器 |
| `body[data-layout-mode]` | 首屏按首页 / 普通页写入 `banner` 或 `none` | 避免首帧 banner 高度延迟切换 |
| `body[data-route-post-editor]` | 发布 / 编辑页写为 `true` | 工作台模式锁定全屏高度并禁用全局滚动 |

## 资源 URL

- `buildPublicAssetUrl(fileId)`：
  公开资源 URL；若配置了 `PUBLIC_ASSET_BASE_URL`，会直接拼接外部地址，否则回退到站内 BFF 代理
- `buildDirectusAssetUrl(fileId)`：
  登录态资源 URL，默认走 `/api/v1/assets/:id`

不要把 Directus 文件 URL helper 与“站外绝对 URL 图片渲染”混为一谈：

- 公开页面、公开头像、公开封面、公开正文图片使用 `buildPublicAssetUrl()`
- 编辑器、owner/private 视图使用 `buildDirectusAssetUrl()`
- 第三方绝对 URL 图片不要手写裸 `<img>`，统一走：
  - `src/components/misc/ExternalImage.astro`：无装饰 plain `<img>` 场景
  - `src/components/misc/ImageWrapper.astro`：需要包装层/遮罩的场景

## 站点素材

站点内置静态文件仍位于：

- `public/`
- `public/assets/`
- `public/assets/font/`

这些与 Directus 文件代理是两套概念：

- `public/assets/*` 是仓库内静态素材
- `/api/v1/public/assets/:id` 与 `/api/v1/assets/:id` 是 Directus 文件代理
- `https://...` 这类站外绝对地址不会走 BFF 文件代理，而是浏览器直接请求

## 站点运行时设置

站点展示配置不是来自环境变量，而是来自 Directus 的 `app_site_settings.settings`。`src/server/site-settings/service.ts` 会把原始配置归一化为 `ResolvedSiteSettings`，再由 `src/config.ts` 构建前端最终消费的 `SiteConfig`。

### 当前与前端布局运行时直接相关的字段

| 字段 | 当前消费方 | 作用 |
| --- | --- | --- |
| `system.pageScaling.enable` / `targetWidth` | `Layout.astro` 内联脚本 | 首屏与切页后按视口宽度调整根字号 |
| `settings.wallpaperMode.defaultMode` | `MainGridLayout.astro`、`layout-state.ts` | 决定首页首屏是 `banner` 还是 `none` |
| `settings.banner.src` | `getBannerImages()` | 决定 banner 图片源 |
| `settings.banner.imageApi.enable` / `url` | `getBannerImages()` | 可选从外部 API 拉取 banner 列表 |
| `settings.banner.position` | `MainGridLayout.astro` | 控制 banner 图像定位 |
| `settings.banner.carousel.enable` / `interval` | `banner-carousel.ts` | 控制首页轮播是否启用与轮播间隔 |
| `settings.banner.waves.enable` | `MainGridLayout.astro`、`main-grid-layout.css` | 控制顶部波浪与过渡背景波浪是否渲染 |
| `settings.banner.homeText.*` | `MainGridLayout.astro` | 控制首页 banner 文案与打字机效果 |
| `settings.banner.navbar.transparentMode` | `layout-state.ts`、`layout-dom-adapter.ts` | 控制 navbar 透明模式与 `scrolled` 切换逻辑 |
| `settings.toc.enable` / `mode` / `depth` | `main-grid-layout-utils.ts`、TOC 组件 | 决定 TOC 走浮动还是右栏，以及渲染深度 |
| `settings.sakura.enable` | `layout/index.ts` | 首屏或 DOMContentLoaded 后初始化樱花特效 |
| `settings.musicPlayer.enable` | `Layout.astro` | 是否输出持久音乐播放器壳层 |
| `settings.analytics.gtmId` / `clarityId` | `Layout.astro` | 延迟加载第三方统计脚本 |
| `settings.umami.enabled` / `scripts` | `Layout.astro` | 是否注入 Umami 脚本片段 |

### 时区规则

- `settings.site.timeZone` 使用 IANA 时区字符串，例如 `Asia/Shanghai`
- 保存为 `null` 时表示“跟随环境”
- 运行时不会直接把这个原始值交给页面使用，而是先解析为 `ResolvedSiteSettings.system.timeZone`
- 页面和客户端脚本统一读取 `window.__CIALLI_RUNTIME_SETTINGS__.system.timeZone`

因此，文章详情、日记详情、评论、注册状态页等时间展示，都会跟随站点解析后的最终时区，而不是浏览器自己的默认时区。

## 布局运行时默认值

这些默认值来自 `src/config.ts`，当 Directus 站点设置缺失时会作为回退：

| 字段 | 默认值 |
| --- | --- |
| `wallpaperMode.defaultMode` | `banner` |
| `banner.carousel.enable` | `true` |
| `banner.carousel.interval` | `5` |
| `banner.waves.enable` | `true` |
| `banner.navbar.transparentMode` | `semifull` |
| `toc.enable` | `true` |
| `toc.mode` | `sidebar` |
| `toc.depth` | `2` |
| `system.pageScaling.enable` | `true` |
| `system.pageScaling.targetWidth` | `2000` |
| `sakura.enable` | `false` |

## 启动失败排查

若中间件阶段直接失败，优先检查：

1. `DIRECTUS_URL`
2. `DIRECTUS_STATIC_TOKEN`
3. `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 文件公开性

Directus 侧文件公开性依赖：

- `directus_files.app_owner_user_id`
- `directus_files.app_visibility`

内容类资源默认应为 `public`，仅显式私有场景才降为 `private`。
