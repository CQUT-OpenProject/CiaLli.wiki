# Architecture Overview

## 技术栈

| 层级 | 技术 | 用途 |
| ----- | ----- | ----- |
| 框架 | Astro 5.17 | 页面、路由、API 端点 |
| 交互 | Svelte 5 | 客户端交互组件 |
| 样式 | Tailwind CSS 4 | 样式系统 |
| CMS | Directus + SDK 21 | 数据、用户、文件 |
| Markdown | unified（remark/rehype） | 服务端渲染链路 |
| 缓存/限流 | Upstash Redis（生产） | 限流与缓存后端 |
| 部署 | Vercel + `@astrojs/vercel` | 静态资源 + Serverless API |

## 高层架构

```mermaid
graph TB
    Browser["浏览器"] --> Pages["Astro 页面"]
    Browser --> API["/api/v1/**"]
    Browser --> AuthAPI["/api/auth/**"]

    Pages --> Middleware["src/middleware.ts"]
    Pages --> Transition["Astro View Transitions + transition-hooks.ts"]
    API --> Router["src/server/api/v1/router.ts"]
    AuthAPI --> DirectusAuth["src/server/directus-auth.ts"]

    Router --> Domain["src/server/domain/*"]
    Router --> Shared["src/server/api/v1/shared/*"]
    Router --> Feed["src/server/recommendation/home-feed.ts"]
    Domain --> DirectusClient["src/server/directus/client.ts"]
    Shared --> DirectusClient
    Feed --> DirectusClient
    DirectusAuth --> Directus
    DirectusClient --> Directus["Directus"]
```

## 分层设计

### 页面层（`src/pages/`）

- 页面、Feed、OG、API 入口都在 `src/pages`。
- 当前多数页面为运行时渲染（`prerender = false`），少量静态端点如 `robots.txt` 与部分 OG 路由为 `prerender = true`。
- 路由过渡由 Astro View Transitions 事件驱动，运行时钩子在 `src/scripts/layout/transition-hooks.ts`。

### BFF 层（`src/server/api/`）

- 入口：`src/server/api/v1.ts`。
- 分发：`src/server/api/v1/router.ts`。
- 子域模块：
  - `public/`
  - `me/`
  - `admin/`
  - `shared/`
  - 核心模块（聚合）：`comments.ts`、`uploads.ts`、`public-data.ts`（逻辑已按需拆分为 `*-helpers.ts` 或独立文件）

### 领域层（`src/server/domain/`）

- 试点：`article`、`user`。
- 模式：`rules`（纯函数）→ `repository`（数据访问）→ `service`（业务编排）。

### Directus 访问层（`src/server/directus/`）

- `client.ts`：统一 SDK 封装与异常转换。
- `schema.ts`：集合类型映射。

### 认证与权限层（`src/server/auth/` + `src/server/directus-auth.ts`）

- 会话解析：`session.ts`
- ACL：`acl.ts`
- 注册申请 Cookie：`registration-request-cookie.ts`
- Directus 登录/刷新/登出：`directus-auth.ts`
- CSRF token 拉取端点：`src/pages/api/auth/csrf.ts`

### 安全层（`src/server/security/`）

- `csrf.ts`：CSRF 双提交。
- `rate-limit.ts`：分级限流。
- `file-validation.ts`：魔数与尺寸校验。
- `image-sanitize.ts`：图片元数据清理。

## 请求生命周期

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant R as Router
    participant A as ACL/Security
    participant H as Handler
    participant D as Directus

    C->>M: Request
    M->>M: assertRequiredEnv + ensureCsrfCookie + requestId
    M->>R: /api/v1/**
    R->>A: Origin/CSRF/RateLimit（写操作）
    R->>H: domain handler
    H->>D: Directus SDK
    D-->>H: Data
    H-->>C: JSON + X-Request-ID
```

## 路由与模块要点

- 用户主页模块：`/api/v1/users/:username/home|bangumi|diary|albums`。
- 首页聚合 Feed：`/api/v1/public/home-feed`（由 `src/server/recommendation/home-feed.ts` 聚合处理）。
- 文章/日记预览：`/api/v1/me/articles/preview`、`/api/v1/me/diaries/preview`。
- 点赞接口：`/api/v1/me/article-likes`、`/api/v1/me/diary-likes`（`GET/POST`）。
- 交互聚合缓存：`src/server/api/v1/shared/article-interaction.ts`。

## 资源代理

前端资源访问统一通过代理：

- `/api/v1/public/assets/:id`
- URL 构建函数：`buildDirectusAssetUrl()`（`src/server/directus-auth.ts`）

## 客户端导航

- 统一导航函数：`navigateToPage()`（`src/utils/navigation-utils.ts`）。
- 受保护链接：`data-auth-target-href` + `data-needs-login`（`src/components/Navbar.astro`）。

## 关键文件

- `src/pages/api/v1/[...segments].ts`
- `src/pages/api/auth/csrf.ts`
- `src/server/api/v1.ts`
- `src/server/api/v1/router.ts`
- `src/server/api/v1/public/`
- `src/server/api/v1/me/`
- `src/server/api/v1/admin/`
- `src/server/api/v1/shared/`
- `src/server/recommendation/home-feed.ts`（及其辅助模块）
- `src/server/directus/client.ts`
- `src/server/directus-auth.ts`
- `src/server/auth/acl.ts`
- `src/server/security/*`
- `src/scripts/layout/transition-hooks.ts`
