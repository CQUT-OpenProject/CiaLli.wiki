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
├── components/             # 组件（admin, album, auth, comment, control, widget 等）
├── constants/
├── generated/              # 构建时生成（忽略提交）
├── i18n/                   # 国际化配置与键名
├── layouts/
├── pages/                  # 页面、API 入口
├── plugins/
├── scripts/                # 客户端交互脚本
├── server/                 # 服务端逻辑（BFF, Domain, Security, Recommendation）
├── styles/                 # 全局与组件样式
├── types/
└── utils/                  # 通用工具函数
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
│       ├── comments.ts          # 评论聚合
│       ├── comments-*.ts        # 评论业务拆分（article, diary, shared）
│       ├── uploads.ts
│       ├── public-data.ts       # 公共数据聚合
│       ├── public-data-*.ts     # 公共数据拆分（album, helpers）
│       ├── public/
│       ├── me/
│       ├── admin/
│       └── shared/            # 共享能力（文件回收、公共工具等）
├── auth/
├── cache/
├── directus/
├── domain/
├── markdown/
├── recommendation/
│   ├── home-feed.ts            # 首页 Feed 聚合
│   └── home-feed-*.ts          # Feed 逻辑拆分（pool, scoring, helpers）
├── security/
└── directus-auth.ts
```

### 客户端脚本（`src/scripts/`）

```text
src/scripts/
├── layout/                     # 布局与过渡逻辑
├── admin-*-helpers.ts          # 后台页面助手
├── article-share-dialog.ts     # 文章分享弹窗与海报导出
├── comments-*.ts               # 评论交互逻辑
├── diary-editor-*.ts           # 日记编辑器逻辑
├── mermaid-*.ts                # Mermaid 运行时渲染与缩放交互
├── publish-page-*.ts           # 发布页拆分逻辑
├── me-page-*.ts                # 个人中心拆分逻辑
├── ...
└── running-days-runtime.ts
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
