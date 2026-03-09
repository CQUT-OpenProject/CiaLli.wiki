# Architecture Overview

## 技术栈

| 层级 | 技术 | 用途 |
| ----- | ----- | ----- |
| 框架 | Astro 5 | 页面、路由、API 端点 |
| 交互 | Svelte 5 | 客户端交互组件 |
| 样式 | Tailwind CSS 4 | 样式系统 |
| CMS / ACL | Directus + SDK 21 | 数据、用户、文件、原生访问控制 |
| Markdown | unified（remark/rehype） | 服务端渲染链路 |
| 缓存 / 限流 | Upstash Redis（生产） | 限流与缓存 |
| 部署 | Vercel + `@astrojs/vercel` | 静态资源 + Serverless API |

## 高层架构

```mermaid
graph TB
    Browser["浏览器"] --> Pages["Astro 页面"]
    Browser --> API["/api/v1/**"]
    Browser --> AuthAPI["/api/auth/**"]

    Pages --> Middleware["src/middleware.ts"]
    API --> Router["src/server/api/v1/router.ts"]
    AuthAPI --> DirectusAuth["src/server/directus-auth.ts"]

    Router --> Shared["shared helpers / loaders"]
    Router --> Feed["home-feed"]
    Router --> DirectusClient["src/server/directus/client.ts"]
    DirectusAuth --> Directus
    DirectusClient --> Directus
```

## 分层设计

### 页面层

- 所有页面入口位于 `src/pages/`
- 大部分业务页使用运行时渲染
- 页面本身可以做 SSR 门禁，但真正安全边界仍在 API / Directus ACL

### BFF 层

- 入口：`src/server/api/v1.ts`
- 分发：`src/server/api/v1/router.ts`
- 路由域：
  - `public/`
  - `me/`
  - `admin/`
  - `shared/`
  - `comments.ts`
  - `uploads.ts`
  - `public-data.ts`

其中与文章工作草稿直接相关的入口：

- `src/server/api/v1/me/articles.ts`
  - 工作草稿读取 / 保存
  - 已发布文章创建 / 更新 / 删除
  - 封面与正文图片替换、删除后的孤儿文件回收
  - draft -> published 状态转换
- `src/server/recommendation/home-feed.ts`
  - 首页最终 Feed 组装
  - owner 工作草稿置顶注入
- `src/utils/content-utils.ts`
  - 归档页文章列表、标签、分类的 viewer-aware 构建
- `src/pages/posts/[id].astro`
  - 公开详情读取 + owner 回退查询
  - 文章分享 payload 构建与详情交互挂载

### Directus 访问层

`src/server/directus/client.ts` 现在承载三类上下文：

- `runWithDirectusServiceAccess()`
- `runWithDirectusPublicAccess()`
- `runWithDirectusUserAccess()`

这三类上下文是当前授权架构的核心。

### 认证与权限层

- `src/server/directus-auth.ts`
  负责登录、刷新、登出、`/users/me`
- `src/server/auth/session.ts`
  负责会话解析与 `SessionUser`
- `src/server/auth/acl.ts`
  将 Directus role/policies 映射成站点能力快照
- `src/server/auth/directus-access.ts`
  站点角色、策略、能力映射常量
- `src/server/auth/directus-registry.ts`
  角色 / 策略 ID 与名称注册表缓存

## 请求生命周期

```mermaid
sequenceDiagram
    participant C as Client
    participant M as Middleware
    participant R as Router
    participant A as Auth/ACL
    participant D as Directus

    C->>M: Request
    M->>M: requestId + env + csrf cookie
    M->>R: /api/v1/**
    R->>A: Origin / CSRF / RateLimit
    A->>D: public access / user access / service access
    D-->>R: data or forbidden
    R-->>C: JSON / asset response
```

## 路由与资源

### 公开资源

- `/api/v1/public/assets/:id`
- 底层使用 Directus Public policy

### 登录态资源

- `/api/v1/assets/:id`
- 底层使用当前用户 token

### 公开内容

- `/api/v1/public/articles`
- `/api/v1/public/diaries`
- `/api/v1/public/albums`
- `/api/v1/users/:username/*`

### 登录后内容

- `/api/v1/me/**`

### 首页与归档的草稿可见性

- 首页：
  - 公共候选池只缓存公开已发布文章
  - owner 的 working draft 作为 viewer 专属结果单独拼接到最终 Feed 顶部
- 归档：
  - 页面 SSR 时读取当前会话用户
  - 查询结果 = 公开已发布文章 + owner 自己的 draft
- 因此，草稿不会污染游客缓存，也不会出现在其他用户的公开列表里

### 管理内容

- `/api/v1/admin/**`

## 当前安全边界

当前真正的授权边界不再是应用层布尔权限表，而是：

1. Directus Public policy
2. Directus Member / capability policies
3. Directus Site Admin policy
4. Directus Administrator

BFF 仍保留产品逻辑边界：

- CSRF
- 限流
- Markdown 安全渲染
- 缓存失效
- Bangumi 外部 API 聚合
- 孤儿文件清理（引用扫描 + 所有权校验，仅回收无引用文件）
