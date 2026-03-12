# Operations and Troubleshooting

## 常见启动问题

症状：启动或请求阶段直接失败。

优先检查：

1. `DIRECTUS_URL`
2. `DIRECTUS_STATIC_TOKEN`
3. `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 前端布局与导航运行时

### 页面切换后骨架残留

症状：

- 页面已经完成切换，但真实内容仍被骨架遮住
- `html` 上持续保留 `enter-skeleton-active`
- 有时同时残留 `enter-skeleton-awaiting-replace`

优先检查：

1. 是否触发了 `astro:page-load`
2. 是否触发了 `finalizePageView()` 里的 `deactivateEnterSkeleton()`
3. 导航是否被未保存拦截取消，但没有触发 `cialli:unsaved-navigation-cancel`
4. 当前 `html[data-nav-phase]` 是否卡在 `preparing` 或 `swapped`

快速判断：

- `document.documentElement.getAttribute("data-enter-skeleton-mode")`
- `document.documentElement.classList.contains("enter-skeleton-active")`
- `document.documentElement.classList.contains("enter-skeleton-awaiting-replace")`

### 页面切换后代理壳不消失

症状：

- 内容已经可见，但 `#main-panel-transition-proxy` 仍覆盖在主面板上
- `html` 上持续保留 `layout-banner-to-spec-proxy-visible`

优先检查：

1. `layout-banner-to-spec-proxy-revealing` 是否已经进入并退出
2. `clearBannerToSpecTransitionVisualState()` 是否执行
3. 当前导航 token 是否在 reveal 期间被新的导航打断
4. `applyTransitionProxySkeleton()` 是否返回了有效壳层，导致状态机进入了 reveal 路径

快速判断：

- `document.documentElement.getAttribute("data-banner-route-proxy-mode")`
- `document.documentElement.getAttribute("data-transition-proxy-layout")`
- `document.getElementById("main-panel-transition-proxy")?.hasAttribute("hidden")`

### 首页到内容页位移不对 / 页面顶部露底

症状：

- 从首页进入文章或普通页时，主面板上推距离不对
- banner 与主面板之间出现空缝或露底
- sidebar 看起来比主内容早到位或晚到位

优先检查：

1. 当前页离场前是否仍满足 `body[data-layout-mode="banner"]`
2. `shouldStartBannerToSpecTransition()` 是否错误返回了 `false`
3. `.main-panel-wrapper`、`#sidebar`、`#right-sidebar-slot` 当前的 viewport top 是否异常
4. `--layout-banner-route-up-shift` 与 `--layout-banner-route-bg-overshoot` 是否被正确写入

快速判断：

- `getComputedStyle(document.documentElement).getPropertyValue("--layout-banner-route-up-shift")`
- `getComputedStyle(document.documentElement).getPropertyValue("--layout-banner-route-bg-overshoot")`
- `document.body.dataset.layoutMode`

### 普通页返回首页时 navbar 一闪

症状：

- 从普通页回首页时 navbar 背景、圆角或 `scrolled` 态闪一下

优先检查：

1. `pendingSpecToBannerFreeze` 是否生效
2. 交换前后是否正确加上 `layout-spec-to-banner-transition`
3. 路由提交阶段是否短暂加上 `layout-banner-to-spec-navbar-commit-freeze`
4. 是否有其他脚本在导航窗口期直接改写 `#navbar` 的 class

### 切页后 Fancybox / KaTeX / TOC / 页面脚本不工作

症状：

- 正文图片点开不再弹 Fancybox
- KaTeX 样式缺失
- TOC 不更新
- 发布页、后台、`/me` 页面脚本没有重新挂上

优先检查：

1. `astro:page-load` 是否到达
2. `cialli:navigation:settled` 是否触发
3. `runDynamicPageInit()` 是否覆盖了当前路由
4. `createFancyboxController().initFancybox()` 是否在 reveal 之后重新执行

当前由布局运行时统一恢复的能力：

- Fancybox
- KaTeX CSS 与滚动条
- 浮动 TOC / 右栏 TOC
- 发布页、归档筛选、Bangumi 筛选、相册筛选、后台页、个人页初始化

### 发布 / 编辑页工作台高度或滚动锁异常

症状：

- `/posts/new` 或 `/posts/:id/edit` 出现双滚动条
- 工作台高度没有铺满可视区
- 切页后 Monaco 布局不更新

优先检查：

1. `html` 与 `body` 是否带有 `route-post-editor`
2. `body[data-route-post-editor]` 是否为 `true`
3. `full-width-post-editor` 代理壳是否被正确命中
4. `publish-page.ts` 是否在 `cialli:navigation:settled` 后重新触发 layout

### 同页同 URL 点击仍触发导航

优先检查：

1. 链接的 `pathname + search + hash` 是否真的完全相同
2. 链接是否带 `download`
3. `target` 是否是 `_self`
4. 是否为跨域链接或非 `http/https` 协议

相关代码入口：

- `src/scripts/layout/navigation-dedupe.ts`
- `src/scripts/layout/layout-controller.ts`

### OverlayScrollbars 初始化异常

若出现滚动条样式错乱或初始化时机不稳定，优先检查：

1. `<html>` 与 `<body>` 上是否仍保留 `data-overlayscrollbars-initialize`
2. 是否有页面在切页期间把根节点整块替换为不带该属性的新宿主

## Vercel 间歇性 500 / `fetch failed`

症状：

- Vercel 日志出现 `[directus/client] ... 失败: fetch failed`
- 同一时段多个页面都可能偶发失败，但随后自行恢复
- 常见首发点是 `app_site_settings`

先明确一个口径：

- `app_site_settings` 经常只是“首个失败的上游查询”
- 这通常意味着 **Vercel 到 Directus 的连接类错误**，不等同于“站点设置集合本身出错”

当前运行时保护：

1. 站点设置读取使用 single-flight
2. 站点设置失败后进入短 TTL 退避，避免连续重试
3. 首页 Feed 结果、候选池和偏好画像在缓存 miss 时做 single-flight
4. 归档 / 标签 / 分类共享同一次文章全集加载
5. Directus 错误日志会输出 `scope`、`targetHost`、`timeoutMs`、`causeMessage`、`causeCode`

排查顺序：

1. 先看日志里的 `targetHost` 是否符合当前 `DIRECTUS_URL`
2. 看 `scope` 是 `public`、`user` 还是 `service`
3. 看 `causeCode` / `causeMessage`，区分连接超时、连接重置、TLS 失败还是纯 `fetch failed`
4. 核对问题是否发生在缓存过期或冷启动窗口
5. 核对 Vercel region 与 Directus 部署地是否接近
6. 若 region 正常，再检查 Directus / Nginx / 数据库侧的连接上限与瞬时负载

## 登录后 401 / 403

排查顺序：

1. Directus 用户 `status` 是否为 `active`
2. 用户 `role` 是否正确
3. 用户是否绑定了所需 capability policy
4. BFF 是否在正确的 `public/user/service` access 上下文内执行

## 图片无法加载

当前图片访问分三种：

- 公开：`/api/v1/public/assets/:id`
- 登录态：`/api/v1/assets/:id`
- 站外绝对 URL：浏览器直接请求第三方地址

若图片打不开，优先检查：

1. 页面是否用了错误的资源 URL
2. `directus_files.app_visibility` 是否与内容公开性一致
3. `directus_files.app_owner_user_id` 是否被正确写入
4. 对应内容是否在创建 / 更新时同步了文件公开性
5. 若是更新或删除后的残留/误删问题，检查正文、评论或站点设置里是否仍保留项目生成的资源 URL 引用

若是站外绝对 URL 图片 403，优先检查：

1. 当前渲染入口是否用了 `ExternalImage.astro` 或 `ImageWrapper.astro`
2. 最终 `<img>` 是否带有 `referrerpolicy="no-referrer"`
3. 若页面启用了 Fancybox，正文图上是否存在 `data-referrer-policy`
4. Fancybox 放大层与底部缩略图是否已经走 `src/scripts/layout/fancybox-init.ts` 的自定义外链兼容逻辑

快速判断：

- 匿名请求 Directus `/assets/:id`
  - `200` 代表资源公开
  - `403` 代表资源私有

补充说明：

- 当前文件回收器只识别 `/api/v1/public/assets/:id`、`/api/v1/assets/:id` 与 `PUBLIC_ASSET_BASE_URL` 对应外链。
- 文件删除前会先校验 `app_owner_user_id` / `uploaded_by`，不属于当前业务主体的候选文件不会被回收。
- 前台删除链路最终会把 `directus_files` 清理提升到 `service access`；如果内容删掉但文件仍残留，优先检查服务端日志里的共享回收器报错。
- 评论删除会递归处理整棵评论树；若怀疑是“回复图片残留”，优先检查子评论作者的 owner 是否被错误改绑。
- 文章 / 日记删除会预收集关联评论中的资源候选；若文件未删，优先确认对应评论记录是否真的已随父内容删除。
- 站外绝对 URL 不参与 Directus 文件回收，它们的故障通常是第三方防盗链，而不是 `directus_files.app_visibility`。

## 草稿卡片对外泄漏 / 卡片可见但详情 404

若出现“首页或归档能看到文章卡片，但点进详情页是 404”，优先检查：

1. 首页 Feed 公共候选池是否只查询 `published && is_public`
2. 归档页是否走了 viewer-aware 的文章过滤，而不是仅按 `is_public` 查文章
3. 是否错误保留了 `import.meta.env.PROD` 条件分支，导致列表口径和详情页口径不一致
4. 首页推荐缓存版本是否已升级，避免旧候选池把 draft 延续到新代码里

当前正确口径：

- guest / 非 owner：
  - 首页、归档、详情都不可见 draft
- owner：
  - 首页可见自己的 working draft，且固定置顶
  - 首页结果在缓存 miss 时不会并发重复重建
  - 归档可见自己的 draft
  - 归档的标签、分类与文章列表共享同一份文章全集结果
  - 详情可通过 owner 回退查询访问

相关代码入口：

- 首页：`src/server/recommendation/home-feed.ts`
- 归档：`src/utils/content-utils.ts`
- 详情：`src/pages/posts/[id].astro`

## 草稿标题显示成后端 ID

若首页或归档把未命名草稿标题显示成 `article.id`，说明展示层回退逻辑没有单独识别 `draft`。

当前正确口径：

1. `title` 有值 -> 显示 `title`
2. `status=draft` 且标题为空 -> 前端展示为“新建文章”
3. 不回写数据库，不修改后端真实 `title`

相关代码入口：

- 归档/列表：`src/utils/content-utils.ts`
- 首页 Feed：`src/server/recommendation/home-feed-helpers.ts`

## 注册审批异常

当前注册流使用待激活 Directus 用户：

- 申请提交时创建 `draft` 用户
- `app_user_registration_requests.pending_user_id` 指向该用户
- 审批通过时激活并赋权
- 审批拒绝 / 取消时删除待激活用户

若审批异常，优先核对：

1. `pending_user_id` 是否存在
2. 对应 Directus 用户是否还在
3. 目标 role / policy 是否存在

## lint / check / build

标准门禁：

```bash
pnpm check
pnpm lint
pnpm build
pnpm format
pnpm test
```

## 字体相关

字体产物位于：

- `public/assets/font/*.woff2`
- `public/assets/font/generated-fonts.css`
- `public/assets/font/manifest.json`
- `src/generated/font-manifest.ts`

异常时先执行：

```bash
pnpm font:build
```
