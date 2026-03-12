# Repository Structure

## 顶层目录

```text
CiaLli/
├── .github/                # CI/CD、Issue 模板、Dependabot
├── .vscode/                # 编辑器配置
├── assets/                 # 站外/说明类静态资源
├── CiaLli.wiki/            # 项目 Wiki 文档
├── public/                 # 站点静态资源（含字体构建产物）
├── scripts/                # 构建与运维脚本
├── src/                    # 应用源码
├── AGENTS.md               # Agent 统一指令
├── astro.config.mjs        # Astro 配置
├── package.json            # 脚本与依赖
├── pnpm-lock.yaml          # pnpm 锁文件
├── tsconfig.json           # TypeScript 配置
└── vercel.json             # Vercel 头部、路由与运行 region 配置
```

## `src/` 结构

```text
src/
├── __tests__/
├── assets/
├── components/
├── constants/
├── generated/              # 构建时生成（字体 manifest 等）
├── i18n/
├── layouts/
├── pages/
├── plugins/
├── scripts/
├── server/
├── styles/
├── types/
└── utils/
```

## 前端布局与过渡相关目录

### 页面壳层与布局

```text
src/layouts/
├── Layout.astro            # 全局 HTML 壳层、ClientRouter、运行时 bootstrap
└── MainGridLayout.astro    # 主面板、banner、侧栏、代理壳宿主
```

### 骨架与代理壳组件

```text
src/components/
├── layout/
│   ├── RightSideBar.astro
│   ├── TransitionProxySkeletonTemplates.astro
│   ├── TransitionProxySidebarSkeleton.astro
│   └── TransitionProxyRightSidebarSkeleton.astro
├── auth/
│   ├── AuthLoginShell.astro
│   ├── AuthLoginSkeletonCard.astro
│   └── RegisterFormSkeleton.astro
├── publish/
│   └── PublishPageSkeleton.astro
└── PostCard.astro          # 归档/首页文章卡片骨架入口
```

### 布局运行时子系统

```text
src/scripts/layout/
├── index.ts                        # 运行时总入口，绑定全局生命周期与动态页面初始化
├── layout-state.ts                 # LayoutState reducer
├── layout-controller.ts            # 控制器，连接 reducer 与 DOM adapter
├── layout-dom-adapter.ts           # 统一 DOM 写入、滚动补偿与 navbar/TOC 同步
├── scroll-ui.ts                    # scroll/resize 意图源
├── transition-hooks.ts             # Astro 生命周期事件编排
├── transition-layout-utils.ts      # 代理壳、位移、根节点状态、清理工具
├── enter-skeleton.ts               # 路由 -> 骨架模式 / 代理壳布局键映射
├── navigation-dedupe.ts            # 同页同 URL 导航去重
├── banner-carousel.ts              # 首页 banner 轮播暂停/恢复
├── sidebar-profile-sync.ts         # sidebar 保活与头像加载态同步
├── fancybox-init.ts                # Fancybox 延迟加载与重新绑定
└── katex-loader.ts                 # KaTeX 样式按需加载
```

### 布局样式层

```text
src/styles/
├── main-grid-layout.css     # 主布局、banner/spec 宏观过渡、代理壳显隐
├── transition.css           # onload / leaving / root VT 相关动画基线
├── skeleton.css             # enter skeleton 基元与显隐规则
├── panel-animations.css     # 浮层面板统一动画
├── progress-overlay.css     # 任务进度覆盖层样式
├── wallpaper-navbar-transparent.css
├── fancybox-custom.css
└── main.css                 # 样式总入口（内部再导入 transition.css）
```

### 布局决策工具

```text
src/utils/
└── main-grid-layout-utils.ts # 依据站点设置、路由与 widget 分布推导网格状态
```

## 页面与路由（`src/pages/`）

```text
src/pages/
├── [...page].astro          # 首页 Feed 与旧分页重定向
├── posts/
│   ├── index.astro
│   ├── [id].astro
│   ├── [id]/edit.astro
│   └── new.astro
├── [username]/
│   ├── index.astro
│   ├── bangumi.astro
│   ├── albums.astro
│   ├── diary.astro
│   └── diary/[id].astro
├── auth/
│   ├── login.astro
│   └── register.astro
├── admin/
│   ├── index.astro
│   ├── users/index.astro
│   └── settings/
│       ├── site.astro
│       ├── bulletin.astro
│       └── about.astro
├── me/
│   ├── index.astro
│   └── homepage.astro
└── api/
    ├── auth/
    ├── v1/[...segments].ts
    └── calendar-data.json.ts
```

这些页面中，凡是参与客户端切页骨架或代理壳的页面，都会显式输出：

- `data-enter-skeleton-page`
- `data-enter-skeleton-target`
- `data-enter-skeleton-content` / `data-enter-skeleton-placeholder`
- 或 `data-enter-skeleton-inline-content` / `data-enter-skeleton-inline-placeholder`

## 服务端（`src/server/`）

```text
src/server/
├── api/
│   ├── v1.ts
│   ├── validate.ts
│   ├── schemas/
│   └── v1/
│       ├── router.ts
│       ├── comments.ts
│       ├── uploads.ts
│       ├── public-data.ts
│       ├── public/
│       ├── me/
│       ├── admin/
│       └── shared/
├── auth/
├── cache/
├── directus/
├── domain/
├── markdown/
├── recommendation/
├── security/
├── site-settings/
├── utils/
└── directus-auth.ts
```

## 构建与生成文件

| 路径/脚本 | 说明 |
| --- | --- |
| `scripts/build-font-assets.js` | 字体构建主脚本，生成 `public/assets/font/*`、`manifest.json` 与运行时清单模块 |
| `src/generated/font-manifest.ts` | 构建生成文件，供 `Layout.astro` 首屏字体预加载使用 |
| `public/assets/font/generated-fonts.css` | 生成的字体 CSS 入口 |

## 关键入口速查

| 入口 | 文件 |
| --- | --- |
| 全局页面壳层 | `src/layouts/Layout.astro` |
| 主网格与代理壳宿主 | `src/layouts/MainGridLayout.astro` |
| 布局状态 reducer | `src/scripts/layout/layout-state.ts` |
| 布局控制器 | `src/scripts/layout/layout-controller.ts` |
| DOM 写入层 | `src/scripts/layout/layout-dom-adapter.ts` |
| 滚动意图源 | `src/scripts/layout/scroll-ui.ts` |
| 导航时序编排 | `src/scripts/layout/transition-hooks.ts` |
| 过渡工具集 | `src/scripts/layout/transition-layout-utils.ts` |
| 骨架模式映射 | `src/scripts/layout/enter-skeleton.ts` |
| 同页导航去重 | `src/scripts/layout/navigation-dedupe.ts` |
| Skeleton / Proxy 模板 | `src/components/layout/TransitionProxySkeletonTemplates.astro` |
| 登录骨架壳层 | `src/components/auth/AuthLoginShell.astro` |
| 发布页骨架 | `src/components/publish/PublishPageSkeleton.astro` |
| 网格状态计算 | `src/utils/main-grid-layout-utils.ts` |
| Fancybox 运行时 | `src/scripts/layout/fancybox-init.ts` |
| Markdown 渲染 | `src/server/markdown/render.ts` |
| CSRF | `src/server/security/csrf.ts` + `src/pages/api/auth/csrf.ts` |
| BFF 入口 | `src/pages/api/v1/[...segments].ts` -> `src/server/api/v1.ts` |
