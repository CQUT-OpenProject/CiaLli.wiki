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
└── vercel.json             # Vercel 头部与路由配置
```

## `src/` 结构

```text
src/
├── __tests__/
├── assets/
├── components/
├── constants/
├── generated/              # 构建时生成（如 font-manifest，通常忽略提交）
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

### 页面与路由（`src/pages/`）

```text
src/pages/
├── [...page].astro
├── posts/[id].astro
├── [username]/
├── me/
├── auth/
├── admin/
└── api/
    ├── auth/
    │   ├── login.ts
    │   ├── logout.ts
    │   ├── me.ts
    │   └── csrf.ts
    ├── v1/[...segments].ts
    └── calendar-data.json.ts
```

### 服务端（`src/server/`）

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
│       │   ├── home-feed.ts
│       │   └── ...
│       ├── me/
│       ├── admin/
│       └── shared/
│           ├── article-interaction.ts
│           └── ...
├── auth/
├── cache/
├── directus/
├── domain/
├── markdown/
├── security/
├── recommendation/
└── directus-auth.ts
```

### 客户端脚本（`src/scripts/`）

```text
src/scripts/
├── layout/
│   ├── index.ts
│   ├── layout-state.ts
│   ├── layout-dom-adapter.ts
│   ├── layout-controller.ts
│   ├── scroll-ui.ts
│   ├── transition-hooks.ts
│   ├── banner-carousel.ts
│   └── ...
├── running-days-runtime.ts
└── ...
```

## 构建与生成文件

| 路径/脚本 | 说明 |
| ----- | ----- |
| `scripts/build-font-assets.js` | 字体构建主脚本，生成 `public/assets/font/*`、`manifest.json` 与运行时清单模块 |
| `src/generated/font-manifest.ts` | 构建生成文件，供布局层读取字体清单（通常由构建流程覆盖） |
| `public/assets/font/generated-fonts.css` | 生成的字体 CSS 入口 |

## 关键入口速查

| 入口 | 文件 |
| ----- | ----- |
| BFF 入口 | `src/pages/api/v1/[...segments].ts` -> `src/server/api/v1.ts` |
| 路由分发 | `src/server/api/v1/router.ts` |
| Markdown 渲染 | `src/server/markdown/render.ts` |
| CSRF | `src/server/security/csrf.ts` + `src/pages/api/auth/csrf.ts` |
| 布局过渡 | `src/scripts/layout/transition-hooks.ts` |
