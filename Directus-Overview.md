# Directus Overview

## 简介

CiaLli 使用 Directus 作为内容、用户、文件与访问控制后端。

当前关键点：

1. 前端仍不直连 Directus，统一走站内 BFF
2. 认证使用 Directus 原生 token
3. 授权使用 Directus 原生 `role + policies + permissions`
4. BFF 按三类访问上下文使用 Directus SDK：
   - `service access`
   - `public access`
   - `user access`

## 接入架构

```mermaid
graph LR
    Browser["浏览器"] -->|/api/v1/**| BFF["BFF API 层"]
    BFF -->|public access| Directus["Directus CMS"]
    BFF -->|user access| Directus
    BFF -->|service access| Directus
    Directus --> DB["数据库"]
    Directus --> Storage["文件存储"]
```

## Directus 客户端分层

源文件：`src/server/directus/client.ts`

### Service Access

适用场景：

- 注册审批编排
- Directus 角色 / 策略 / schema 迁移
- 少量不适合挂在用户请求上下文的后台任务

使用 `DIRECTUS_STATIC_TOKEN`。

### Public Access

适用场景：

- 公开列表页
- 公开详情页
- 公开资源代理 `/api/v1/public/assets/:id`

不附带用户 token，完全依赖 Directus Public policy。

### User Access

适用场景：

- `/api/v1/me/**`
- `/api/v1/admin/**`
- owner 回退查询
- 登录态资源代理 `/api/v1/assets/:id`

通过 `runWithDirectusUserAccess(accessToken, task)` 将当前 Directus access token 注入请求上下文，最终由 Directus 原生 ACL 裁决。

## 运行时保护与诊断

Directus 访问层除了“按 access context 区分权限”之外，现在还承担两类稳定性职责：

### 并发击穿保护

- `src/server/site-settings/service.ts`
  - 对 `app_site_settings` 的读取做 single-flight。
  - Directus 短暂不可用时进入短 TTL 退避，避免每个 Vercel 实例都立即重试。
- `src/server/recommendation/home-feed.ts`
  - 对最终首页 Feed 结果做 single-flight。
- `src/server/recommendation/home-feed-pool.ts`
  - 对候选池和偏好画像做 single-flight。

### 服务端诊断字段

当 Directus 请求失败时，BFF 日志会附带以下字段，帮助区分“HTTP 业务错误”和“连接类错误”：

- `scope`
- `targetHost`
- `timeoutMs`
- `causeMessage`
- `causeCode`

这些字段写入服务端日志，不会直接暴露给前端 JSON 响应。

## 当前站点使用的 Directus 系统模型

### 角色

- `Administrator`
- `Site Admin`
- `Member`

### 策略

- `Member`
- `Publish Articles`
- `Comment Articles`
- `Manage Diaries`
- `Comment Diaries`
- `Manage Albums`
- `Upload Files`
- `Site Admin`
- Public policy（Directus 内建）

### 自定义字段

`directus_files`：

- `app_owner_user_id`
- `app_visibility`

`app_user_registration_requests`：

- `pending_user_id`

## 运行时集合映射

`src/server/directus/schema.ts` 当前映射的业务集合：

```ts
type DirectusSchema = {
  app_user_profiles: AppProfile[];
  app_articles: AppArticle[];
  app_article_comments: AppArticleComment[];
  app_article_comment_likes: AppArticleCommentLike[];
  app_article_likes: AppArticleLike[];
  app_diaries: AppDiary[];
  app_diary_images: AppDiaryImage[];
  app_diary_comments: AppDiaryComment[];
  app_diary_comment_likes: AppDiaryCommentLike[];
  app_diary_likes: AppDiaryLike[];
  app_albums: AppAlbum[];
  app_album_photos: AppAlbumPhoto[];
  app_friends: AppFriend[];
  app_user_blocks: AppUserBlock[];
  app_user_registration_requests: AppUserRegistrationRequest[];
  app_site_settings: AppSiteSettings[];
  directus_users: AppUser[];
  directus_files: AppFile[];
};
```

`app_user_permissions` 已从运行时模型移除。

## 文件访问

统一通过代理：

- 公开：`/api/v1/public/assets/:id`
- 登录态：`/api/v1/assets/:id`

URL 构建：

- `buildPublicAssetUrl()`
- `buildDirectusAssetUrl()`

文件公开性由 `directus_files.app_visibility` 决定，而不是由 BFF 私自放权。

文件回收补充说明：

- 业务删除入口虽然可能运行在 `user access` 下，但真正的孤儿文件扫描与 `directus_files` 删除统一提升到 `service access`。
- 删除文章 / 日记时，会先预收集正文、封面 / 图片以及关联评论里的资源候选，再在内容删除后做全局引用扫描。
- 删除评论时，会递归收集根评论与所有子评论的 `body + author_id`，按整棵评论树的 owner 集合回收文件。

## 用户与注册

用户生命周期：

1. 提交申请时创建 `directus_users(status=draft)`
2. 写入 `app_user_registration_requests`
3. 审批通过后激活用户并分配 role/policies
4. 审批拒绝 / 取消时删除待激活用户

这意味着 Directus 用户已成为站点用户的单一身份源，`app_user_profiles` 只负责档案与公开性配置。
