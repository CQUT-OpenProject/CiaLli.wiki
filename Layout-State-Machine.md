# Layout State Machine

> 相关源文件：`src/layouts/Layout.astro`、`src/layouts/MainGridLayout.astro`、`src/utils/main-grid-layout-utils.ts`、`src/components/layout/TransitionProxySkeletonTemplates.astro`、`src/scripts/layout/*`

## 目的

当前前端不再把“布局”“切页动画”“骨架屏”“侧栏保活”拆成彼此独立的零散脚本，而是统一收敛为一个布局运行时。它负责：

- 决定首页 banner、折叠态与普通页的主面板位置
- 在 Astro 客户端导航期间维持视觉连续性
- 根据路由切换到对应的 enter skeleton 与 transition proxy
- 控制 navbar、TOC、back-to-top、sidebar 与页面专属初始化的时序
- 在切页后重新恢复 Fancybox、KaTeX、发布页 / 后台 / 个人页脚本

## 静态宿主契约

运行时成立的前提，是模板层输出了一套稳定 DOM 宿主。

| 宿主 | 关键节点 | 职责 |
| --- | --- | --- |
| `Layout.astro` | `<ClientRouter fallback="swap" />`、`body[data-layout-mode]`、`#page-height-extend` | 全局 HTML 壳层、根状态、导航基础设施 |
| `MainGridLayout.astro` | `#top-row`、`#banner-wrapper`、`.main-panel-wrapper`、`#main-grid` | navbar、banner、主内容区与侧栏宿主 |
| `MainGridLayout.astro` | `#sidebar`、`#right-sidebar-slot`、`#toc-wrapper` | 侧栏和 TOC 的稳定挂载点 |
| `MainGridLayout.astro` | `#main-panel-transition-proxy` | 代理壳插槽；导航期间临时承载骨架模板 |
| `TransitionProxySkeletonTemplates.astro` | `data-transition-proxy-shell`、`data-transition-proxy-template` | 所有代理壳布局与内容模板 |
| 页面 / 组件 | `data-enter-skeleton-*` | 定义该页面在导航进入时显示哪种骨架 |

### 页面侧必须遵守的 `data-*` 契约

| 属性 | 用途 |
| --- | --- |
| `data-enter-skeleton-page` | 声明页面级骨架模式，例如 `user-home`、`auth-login` |
| `data-enter-skeleton-target` | 声明局部或页面级切换目标 |
| `data-enter-skeleton-content` | 真实内容容器 |
| `data-enter-skeleton-placeholder` | 与真实内容一一对应的骨架占位 |
| `data-enter-skeleton-inline-content` | 页面级 inline 内容容器 |
| `data-enter-skeleton-inline-placeholder` | 页面级 inline 骨架容器 |
| `data-transition-proxy-shell` | 代理壳布局模板键 |
| `data-transition-proxy-template` | 代理壳主内容模板键 |
| `data-sidebar-uid` | sidebar 保活时的身份判定 |
| `data-sidebar-layout-key` | sidebar 保活时的布局兼容判定 |
| `data-scrollable` | sidebar 是否使用内部滚动 |

## 状态模型

布局运行时至少维护两层状态：布局 reducer 状态与导航过渡状态。

### `LayoutState`

`src/scripts/layout/layout-state.ts` 负责纯状态迁移：

```ts
export type LayoutMode = "banner" | "collapsed" | "none";

export type LayoutState = {
  mode: LayoutMode;
  isHome: boolean;
  bannerEnabled: boolean;
  navbarTransparentMode: "semi" | "full" | "semifull";
  scrollTop: number;
  viewportWidth: number;
  reason:
    | "initial"
    | "route-change"
    | "scroll-update"
    | "scroll-collapse"
    | "logo-click"
    | "expand"
    | "resize";
};
```

当前 reducer 只关心布局本身：

- 当前是不是首页
- banner 是否启用
- 当前处于 `banner`、`collapsed` 还是 `none`
- 当前滚动位置和视口宽度
- 本次变化由什么意图触发

### `LayoutIntent`

`layout-controller.ts` 会派发这些意图：

- `INIT_PAGE`
- `ROUTE_CHANGED`
- `SCROLL_UPDATE`
- `COLLAPSE_BANNER`
- `EXPAND_BANNER`
- `LOGO_CLICK`
- `RESIZE`

这些意图本身不直接写 DOM，真正的 DOM 写入全部集中在 `layout-dom-adapter.ts`。

### `TransitionState`

`src/scripts/layout/transition-layout-utils.ts` 维护导航过渡的临时状态。当前主流程真正依赖的字段可以概括为：

```ts
type TransitionState = {
  pendingBannerToSpecRoutePath: string | null;
  pendingTransitionProxyRoutePath: string | null;
  pendingSidebarProfilePatch: SidebarProfilePatch | null;
  transitionProxyMode: EnterSkeletonMode | null;
  transitionProxyLayoutKey: TransitionProxyLayoutKey | null;
  pendingSpecToBannerFreeze: boolean;
  bannerToSpecAnimationStartedAt: number | null;
  bannerToSpecMotionDurationMs: number;
  proxyEnterFrameId: number | null;
  proxyEnterTimerId: number | null;
  proxyRevealTimerId: number | null;
  viewTransitionFinished: Promise<void> | null;
  navigationInProgress: boolean;
  navigationToken: number;
};
```

其核心职责不是描述页面布局，而是描述“这次导航还处于哪个过渡窗口”：

- 是否正在做首页 `banner -> spec` 宏观位移
- 当前待显示的代理壳模式与布局键是什么
- 是否需要冻结 `spec -> home` 的提交阶段
- 当前 reveal / settle 的定时器是否还活着
- 当前 sidebar 是否需要保活与补丁回填

## 运行时分层

### 1. 布局推导层

`src/utils/main-grid-layout-utils.ts` 依据：

- 路由类型
- `settings.wallpaperMode.defaultMode`
- `settings.banner.*`
- `settings.toc.*`
- 左右 widget 分布

推导出：

- `initialWallpaperMode`
- `gridCols`
- `desktopShowLeftSidebar`
- `effectiveShowRightSidebar`
- `shouldRenderDedicatedPostToc`
- `isPostEditorPage`

这一步发生在 Astro 模板渲染时，决定静态宿主的初始形态。

### 2. Reducer 与控制器

`layout-state.ts` 只做纯状态迁移；`layout-controller.ts` 负责：

- 创建初始状态
- 把 reducer 结果交给 DOM adapter
- 在捕获阶段拦截首页 Logo 点击
- 在捕获阶段调用 `navigation-dedupe.ts`，阻止“同页同 URL”重复导航

### 3. DOM 适配器

`layout-dom-adapter.ts` 是唯一允许根据 `LayoutState` 写入 DOM 的地方。它负责：

- 同步 `body[data-layout-mode]` 与 legacy class
- 控制 `#banner-wrapper` 与 `.main-panel-wrapper`
- 同步 navbar 透明态与 `scrolled`
- 按 banner 高度隐藏 / 恢复 TOC
- 在首页 `banner -> collapsed` 时做滚动补偿，避免内容突然跳一下

### 4. 滚动意图源

`scroll-ui.ts` 监听 `scroll` / `resize`，并在必要时：

- 触发 `SCROLL_UPDATE`
- 超过阈值时触发 `COLLAPSE_BANNER`
- 更新 back-to-top 按钮显示
- 在过渡窗口期冻结折叠判定，避免滚动与切页互相抢写

### 5. 导航意图源

`transition-hooks.ts` 监听 Astro 客户端导航事件，是整个切页逻辑的中枢。它负责：

- 进入导航前清理旧状态与旧计时器
- 决定使用 enter skeleton、transition proxy 还是首页宏观过渡
- 在 incoming 文档准备阶段同步根节点运行时状态
- 在 swap 后恢复 sidebar、TOC、Fancybox、KaTeX 和页面专属脚本

### 6. 第三方增强与页面专属初始化

`src/scripts/layout/index.ts` 负责把全局运行时串起来：

- `ensureProgressOverlayBridge()`
- `createFancyboxController()`
- `checkKatex()`
- `setupPanelOutsideHandler(panelManager)`
- `setupBannerRuntime()`
- `setupHashOffsetNavigation()`
- `runDynamicPageInit()`

其中 `runDynamicPageInit()` 当前会在首屏与 `cialli:navigation:settled` 后按路由动态加载：

- `/me` -> `initMePage()`
- `/posts/new`、`/posts/:id/edit` -> `initPublishPage()`
- `/posts` -> `initArchiveFilter()`
- `/admin/users` -> `initAdminUsersPage()`
- `/admin/settings/*` -> 对应后台设置页初始化
- `/me/homepage` -> `initMeHomepagePage()`
- `/:username/albums` / `bangumi` -> 对应筛选页初始化

## 导航阶段

运行时通过 `html[data-nav-phase]` 标记当前导航阶段。

| 阶段 | 触发点 | 当前文档动作 | incoming 文档动作 |
| --- | --- | --- | --- |
| `idle` | 空闲态 | 无 | 无 |
| `preparing` | `astro:before-preparation` | 清理旧状态、决定导航路径、可能在当前页显示 proxy | 无 |
| `swapped` | `astro:before-swap` / `astro:after-swap` | 剥离高风险 onload 动画、准备保活 sidebar | 同步根状态、装配代理壳、必要时冻结首页布局态 |
| `settling` | `finalizePageView()` 开始 | 提交 `ROUTE_CHANGED`、恢复滚动与主题态 | reveal 结束前保持 proxy / skeleton |
| `idle` | `finishAfterReveal()` 完成 | 清理 class、timer、placeholder | 完成重初始化 |

## 三种导航路径

### `banner -> spec`

成立条件由 `shouldStartBannerToSpecTransition()` 判定：

- 当前页必须是首页
- 目标页不能还是首页
- `body[data-layout-mode]` 必须还是 `banner`
- `#banner-wrapper` 不能已经被隐藏

这条路径会：

1. 记录 `pendingBannerToSpecRoutePath`
2. 立即在当前首页文档上装配 transition proxy
3. 启动 `.main-panel-wrapper` 与 `.banner-container` 的宏观上推动画
4. 等待 loader 和自定义位移动画都完成后再进入 swap

### `spec -> banner`

从普通页回首页时不会反向复制首页离场动画，而是：

1. 先把 incoming 文档冻结成 spec 布局
2. 在 `ROUTE_CHANGED` 提交阶段通过 navbar commit freeze 避免一帧闪烁
3. reveal 完成后恢复首页 banner 与 banner text

### `spec -> spec`

普通页面之间切换时：

- 不做首页宏观上推动画
- 仍然会根据路由装配 transition proxy
- 若没有可用代理壳，则退回 enter skeleton

## Enter Skeleton 与 Transition Proxy 映射

### 当前活跃的骨架模式

`src/scripts/layout/enter-skeleton.ts` 当前维护这些 `EnterSkeletonMode`：

- `post-card`
- `post-detail`
- `diary-detail`
- `publish-page`
- `user-home`
- `user-bangumi`
- `user-albums`
- `user-diary`
- `me-homepage`
- `admin-dashboard`
- `admin-users`
- `admin-site-settings`
- `admin-bulletin-settings`
- `admin-about-settings`
- `me-settings`
- `about-page`
- `friends-page`
- `stats-page`
- `bulletin-page`
- `auth-login`
- `auth-register`
- `rss-page`
- `atom-page`
- `fallback`

### 路由到骨架 / 代理壳的稳定映射

| 路由族 | `EnterSkeletonMode` | `TransitionProxyLayoutKey` | 主要模板来源 |
| --- | --- | --- | --- |
| `/posts` | `post-card` | `sidebar-main-right-archive` | `PostCard.astro` + archive 右栏模板 |
| `/posts/:id` | `post-detail` | `sidebar-main-right-default` | 文章详情骨架模板 |
| `/:username/diary/:id` | `diary-detail` | `sidebar-main` | 日记详情骨架模板 |
| `/posts/new`、`/posts/:id/edit` | `publish-page` | `full-width-post-editor` | `PublishPageSkeleton.astro` |
| `/:username` | `user-home` | `sidebar-main` | 用户主页模板 |
| `/:username/bangumi` | `user-bangumi` | `sidebar-main-right-bangumi` | Bangumi 模板 + 专用右栏 |
| `/:username/albums` | `user-albums` | `sidebar-main-right-albums` | 相册模板 + 专用右栏 |
| `/:username/diary` | `user-diary` | `sidebar-main` | 日记列表模板 |
| `/me/homepage` | `me-homepage` | `sidebar-main` | 个人主页设置模板 |
| `/admin` | `admin-dashboard` | `sidebar-main` | 后台首页模板 |
| `/admin/users` | `admin-users` | `sidebar-main` | 后台用户页模板 |
| `/admin/settings/site` | `admin-site-settings` | `sidebar-main` | 后台设置模板 |
| `/admin/settings/bulletin` | `admin-bulletin-settings` | `sidebar-main` | 后台设置模板 |
| `/admin/settings/about` | `admin-about-settings` | `sidebar-main` | 后台设置模板 |
| `/me` | `me-settings` | `sidebar-main` | 个人设置模板 |
| `/about`、`/friends`、`/stats`、`/bulletin` | 各自页面 mode | `sidebar-main` | 静态页模板 |
| `/auth/login` | `auth-login` | `sidebar-main` | `AuthLoginShell` + `AuthLoginSkeletonCard` |
| `/auth/register` | `auth-register` | `sidebar-main` | `RegisterFormSkeleton` |
| `/rss`、`/atom` | 各自页面 mode | `sidebar-main` | Feed 页面模板 |
| 其他未命中页面 | `fallback` | `sidebar-main` | `fallback` 模板 |

`resolveTransitionProxyPayloadFromDocument()` 还会在 swap 前根据 incoming DOM 再次修正右栏布局，例如：

- 发现 `.archive-filter-panel` -> 强制归档右栏壳
- 发现 `.bangumi-filter-panel` -> 强制 Bangumi 右栏壳
- 发现 `.album-filter-panel` -> 强制相册右栏壳
- 发现 `body[data-route-post-editor="true"]` -> 强制全宽工作台壳

这一步是为了避免“路由正则猜到的布局”和“真实 incoming DOM 结构”不一致。

## Sidebar 保活

导航期间 sidebar 不是简单销毁重建，而是根据以下契约决定是否保活：

- `data-sidebar-uid`
- `data-sidebar-layout-key`
- `data-scrollable`

`resolveSidebarPreservation()` 的规则是：

1. `uid` 相同且布局 key 不冲突 -> 保活
2. `uid` 不同但布局 key 相同，且新 sidebar 能导出 profile patch -> 保活并应用 patch
3. 同一 `uid` 但布局 key 不兼容 -> 不保活

保活后，`sidebar-profile-sync.ts` 还会负责：

- 从新 sidebar 提取展示名、简介、头像、社交链接
- 在 swap 后把这些数据补丁回旧 sidebar DOM
- 同步头像局部骨架加载态

## 过渡中的根节点状态

这些 class / `data-*` 是当前排障与阅读逻辑时最重要的观测点。

### `html` 级 class

| 标记 | 含义 |
| --- | --- |
| `layout-banner-to-spec-transition` | 当前导航正在首页离场宏观过渡窗口 |
| `layout-banner-to-spec-transition-preparing` | 已进入 banner->spec 预备态，还未开始 live move |
| `layout-banner-to-spec-live-active` | 当前页正在播放 banner->spec 上推动画 |
| `layout-banner-to-spec-settled` | incoming 文档已处于 settle 阶段 |
| `layout-spec-to-banner-transition` | 正在执行 spec->home 的提交冻结 |
| `layout-banner-to-spec-proxy-visible` | 代理壳已显示 |
| `layout-banner-to-spec-proxy-entering` | 代理壳正在进入 |
| `layout-banner-to-spec-proxy-revealing` | 代理壳正在退出并揭示真实内容 |
| `enter-skeleton-active` | 当前文档正在显示 enter skeleton |
| `enter-skeleton-awaiting-replace` | 准备切页但尚未真正替换内容 |

### 根节点 `data-*`

| 属性 | 含义 |
| --- | --- |
| `data-nav-phase` | `idle / preparing / swapped / settling` |
| `data-enter-skeleton-mode` | 当前 active skeleton mode |
| `data-banner-route-proxy-mode` | 当前代理壳主内容 mode |
| `data-transition-proxy-layout` | 当前代理壳布局键 |
| `body[data-layout-mode]` | `banner / collapsed / none` |
| `body[data-route-home]` | 当前文档是否视为首页 |
| `body[data-route-post-editor]` | 当前文档是否为发布/编辑页工作台 |

## 样式层职责

### `src/styles/main-grid-layout.css`

负责：

- banner/spec 宏观过渡位移
- 代理壳进入 / reveal 样式
- `.main-panel-wrapper` 与 banner 的联动
- 发布页工作台高度锁定
- 侧栏 sticky 行为

### `src/styles/transition.css`

负责：

- `.transition-main`、`.transition-leaving`、`.onload-animation`
- 在导航窗口期禁用高风险 onload 动画
- 关闭 root View Transition 默认交叉淡化

### `src/styles/skeleton.css`

负责：

- MD3 风格骨架基元
- 各 `EnterSkeletonMode` 的真实内容 / 占位切换规则
- sidebar 头像局部骨架

## 当前保留但未接线的工具

`src/scripts/layout/transition-layout-utils.ts` 里仍保留了一组测试覆盖完整、但当前主流程未直接接线的 helper：

- `captureBannerWaveAnimationSnapshot()`
- `primeBannerWaveAnimationSnapshot()`
- `applyBannerWaveAnimationSnapshot()`
- `bridgeCurrentBannerToIncomingDocument()`
- `prepareIncomingBannerToSpecDocument()`
- `applyVtDurationFromElapsed()`

它们当前仍是工具层实现的一部分，也有单测覆盖，但不应在文档中被描述为“现网切页主流程一定会执行的步骤”。

## 调试与排障建议

### 推荐先看的节点

- `document.documentElement.className`
- `document.documentElement.getAttribute("data-nav-phase")`
- `document.documentElement.getAttribute("data-enter-skeleton-mode")`
- `document.body.dataset.layoutMode`
- `#main-panel-transition-proxy`
- `#sidebar[data-sidebar-preserved]`

### 常见判断方法

1. 骨架不消失：
   看 `enter-skeleton-active` 和 `enter-skeleton-awaiting-replace` 是否还残留。
2. 代理壳不消失：
   看 `layout-banner-to-spec-proxy-visible` / `layout-banner-to-spec-proxy-revealing` 是否清理。
3. 首页离场时内容跳一下：
   看 `body[data-layout-mode]` 是否在出发前已经变成 `collapsed` 或 `none`。
4. 同页点击仍触发切页：
   看 `navigation-dedupe.ts` 是否拿到完全相同的 `pathname + search + hash`。
5. 切页后 Fancybox / KaTeX / 页面脚本不工作：
   看 `cialli:navigation:settled` 是否触发，以及 `runDynamicPageInit()` 是否覆盖该路由。

## 参考

- Astro View Transitions 指南：<https://docs.astro.build/en/guides/view-transitions/>
- Astro Transitions API 参考：<https://docs.astro.build/en/reference/modules/astro-transitions/>
