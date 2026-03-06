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

## 用户与注册

用户生命周期：

1. 提交申请时创建 `directus_users(status=draft)`
2. 写入 `app_user_registration_requests`
3. 审批通过后激活用户并分配 role/policies
4. 审批拒绝 / 取消时删除待激活用户

这意味着 Directus 用户已成为站点用户的单一身份源，`app_user_profiles` 只负责档案与公开性配置。
