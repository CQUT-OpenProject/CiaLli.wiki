# Repository Structure

## 顶层目录

```text
CiaLli/
├── .github/                # CI/CD、Issue 模板、Dependabot
├── .vscode/                # 编辑器配置
├── assets/                 # 站外/说明类静态资源
├── CiaLli.wiki/            # 项目 Wiki 文档
├── public/                 # 站点静态资源
├── scripts/                # 构建与运维脚本
├── src/                    # 应用源码
├── AGENTS.md               # Agent 统一指令
├── CLAUDE.md               # 指令软链接（指向 AGENTS.md）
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
│   ├── setup.ts
│   └── helpers/
├── assets/
├── components/
├── constants/
├── generated/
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
├── [...page].astro                    # 首页（动态入口）
├── 404.astro
├── about.astro
├── bulletin.astro
├── friends.astro
├── stats.astro
├── atom.astro
├── rss.astro
├── atom.xml.ts
├── rss.xml.ts
├── robots.txt.ts
├── og/[...slug].png.ts
├── posts/
│   ├── index.astro
│   ├── new.astro
│   ├── [id].astro
│   └── [id]/edit.astro
├── [username]/
│   ├── index.astro
│   ├── bangumi.astro
│   ├── diary.astro
│   ├── diary/new.astro
│   ├── diary/[id].astro
│   ├── diary/[id]/edit.astro
│   ├── albums.astro
│   ├── albums/new.astro
│   └── albums/[id].astro
├── me/
│   ├── index.astro
│   └── homepage.astro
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
└── api/
    ├── auth/
    │   ├── login.ts
    │   ├── logout.ts
    │   └── me.ts
    ├── v1/[...segments].ts
    └── calendar-data.json.ts
```

### 服务端（`src/server/`）

```text
src/server/
├── api/
│   ├── v1.ts
│   ├── errors.ts
│   ├── logger.ts
│   ├── response.ts
│   ├── utils.ts
│   ├── validate.ts
│   ├── schemas/
│   │   ├── index.ts
│   │   ├── common.ts
│   │   ├── article.ts
│   │   ├── diary.ts
│   │   ├── album.ts
│   │   ├── comment.ts
│   │   ├── profile.ts
│   │   └── admin.ts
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
│   ├── acl.ts
│   ├── session.ts
│   ├── username.ts
│   └── registration-request-cookie.ts
├── cache/
├── bangumi/
│   ├── client.ts
│   ├── service.ts
│   ├── token.ts
│   └── types.ts
├── crypto/
│   └── protected-content.ts
├── directus/
│   ├── client.ts
│   └── schema.ts
├── domain/
│   ├── shared/
│   ├── article/
│   ├── user/
│   └── __tests__/
├── env/
│   └── required.ts
├── markdown/
│   ├── pipeline.ts
│   ├── render.ts
│   └── sanitize.ts
├── middleware/
│   └── error-handler.ts
├── security/
│   ├── csrf.ts
│   ├── file-validation.ts
│   ├── image-sanitize.ts
│   └── rate-limit.ts
├── site-settings/
│   └── service.ts
├── utils/
│   └── short-id.ts
└── directus-auth.ts
```

### 组件（`src/components/`）

```text
src/components/
├── album/
├── auth/
├── comment/
├── control/
│   ├── BackToTop.astro
│   ├── ButtonLink.astro
│   ├── ButtonTag.astro
│   ├── DetailActionFloat.astro
│   ├── FloatingTOC.astro
│   └── Pagination.astro
├── home/
├── layout/
├── misc/
├── widget/
├── ConfigCarrier.astro
├── CustomScrollbar.astro
├── DiaryCard.astro
├── Encryptor.astro
├── Footer.astro
├── GlobalStyles.astro
├── LightDarkSwitch.svelte
├── Navbar.astro
├── PasswordProtection.astro
├── PostCard.astro
├── PostMeta.astro
├── PostPage.astro
└── TypewriterText.astro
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
│   ├── swup-hooks.ts
│   ├── banner-carousel.ts
│   ├── sidebar-profile-sync.ts
│   ├── enter-skeleton.ts
│   ├── fancybox-init.ts
│   └── katex-loader.ts
├── admin-about-page.ts
├── admin-bulletin-page.ts
├── admin-users-page.ts
├── album-filter.ts
├── archive-filter.ts
├── auth-state.ts
├── code-copy.ts
├── code-collapse.js
├── diary-editor-page.ts
├── dialogs.ts
├── github-card-runtime.ts
├── image-crop-modal.ts
├── markdown-image-paste.ts
├── markdown-preview-client.ts
├── me-homepage-page.ts
├── me-page.ts
├── mermaid-runtime.ts
├── overlay-dialog.ts
├── post-interactions.ts
├── progress-overlay-manager.ts
├── publish-page.ts
├── right-sidebar-layout.js
├── save-progress-overlay.ts
├── site-settings-page.ts
└── theme-optimizer.js
```

### 其他关键目录

- `src/utils/`：导航、内容处理、TOC、URL、主题与页面初始化工具。
- `src/styles/`：全局样式、Markdown 样式、动画与主题变量。
- `src/constants/`：文本限制、上传限制、图标与链接预设。
- `src/plugins/`：remark/rehype 插件与 expressive-code 扩展。
- `src/types/`：应用类型、配置类型、JSON 类型与品牌类型。

## 脚本（`scripts/`）

| 脚本 | 说明 |
| ----- | ----- |
| `build-font-assets.js` | 字体资产构建主脚本（生成 `src/generated/font-manifest.ts`） |
| `font-build.config.js` | 字体构建配置（字体文件路径、字符子集规则等） |
| `check-desktop-only.mjs` | 桌面端限制检查 |
| `export-directus-content.js` | Directus 内容导出 |
| `indexnow-submit.js` | IndexNow 推送 |
| `load-env.js` | 脚本环境变量加载 |

## 测试目录

```text
src/
├── __tests__/setup.ts
├── constants/__tests__/
├── scripts/__tests__/
└── server/
    ├── api/__tests__/
    ├── api/schemas/__tests__/
    ├── api/v1/__tests__/
    ├── api/v1/admin/__tests__/
    ├── api/v1/me/__tests__/
    ├── api/v1/shared/__tests__/
    ├── auth/__tests__/
    ├── domain/__tests__/
    ├── markdown/__tests__/
    └── middleware/__tests__/
```

## CI/CD

```text
.github/
├── workflows/CI.yml
├── dependabot.yml
├── pull_request_template.md
└── ISSUE_TEMPLATE/
```
