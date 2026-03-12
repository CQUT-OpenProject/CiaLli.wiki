# API Reference

## 概述

CiaLli 的 BFF API 统一挂载在 `/api/v1/**`，认证接口挂载在 `/api/auth/**`。

当前特点：

- 写操作统一经过 Origin + CSRF + 限流
- 认证使用 Directus token cookie
- 业务授权由 Directus 原生 ACL 裁决
- 资源代理分为公开与登录态两类

## 认证 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/logout` | 登出 |
| GET | `/api/auth/me` | 当前登录用户摘要 |
| GET | `/api/auth/csrf` | 获取 CSRF token |

## v1 路由分发

| 前缀 | 处理器 |
| ---- | ---- |
| `public/*` | `handlePublic` |
| `users/*` | `handleUserHome` |
| `assets/*` | `handleAuthenticatedAsset` |
| `me/*` | `handleMe` |
| `articles/*` | `handleArticleComments` |
| `diaries/*` | `handleDiaryComments` |
| `uploads` | `handleUploads` |
| `admin/users/*` | `handleAdminUsers` |
| `admin/registration-requests/*` | `handleAdminRegistrationRequests` |
| `admin/content/*` | `handleAdminContent` |
| `admin/settings/*` | `handleAdminSettings` |

## 资源代理

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/public/assets/:id` | 公开资源代理，依赖 Public policy |
| GET | `/api/v1/assets/:id` | 登录态资源代理，依赖当前用户 token |

说明：

- 公开页、公开图片、公开封面统一使用公开代理
- 编辑页、owner/private 场景统一使用登录态代理

## 公开 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/public/site-settings` | 公开站点设置 |
| GET | `/api/v1/public/friends` | 友链列表 |
| GET | `/api/v1/public/articles` | 文章列表 |
| GET | `/api/v1/public/articles/:id` | 文章详情 |
| GET | `/api/v1/public/diaries` | 日记列表 |
| GET | `/api/v1/public/diaries/:id` | 日记详情 |
| GET | `/api/v1/public/albums` | 相册列表 |
| GET | `/api/v1/public/albums/:id` | 相册详情 |
| GET | `/api/v1/public/home-feed` | 首页聚合 Feed；登录 owner 的结果会额外置顶自己的 working draft |
| POST | `/api/v1/public/registration-requests` | 提交注册申请 |
| PATCH | `/api/v1/public/registration-requests/:id` | 取消申请 |
| GET | `/api/v1/public/registration-check` | 校验邮箱 / 用户名可用性 |
| DELETE | `/api/v1/public/registration-session` | 清理注册 Cookie |

## 用户主页 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/users/:username/home` | 主页聚合 |
| GET | `/api/v1/users/:username/bangumi` | Bangumi 收藏 |
| GET | `/api/v1/users/:username/diary` | 日记列表 |
| GET | `/api/v1/users/:username/albums` | 相册列表 |
| GET | `/api/v1/users/:username/diary/:id` | 日记详情 |
| GET | `/api/v1/users/:username/albums/:id` | 相册详情 |

owner 视图会使用当前用户 token 读私有内容；访客视图只依赖 Public policy。

## 登录后 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET/PATCH | `/api/v1/me/profile` | 个人资料 |
| GET/PATCH | `/api/v1/me/privacy` | 隐私设置 |
| GET | `/api/v1/me/permissions` | 当前能力快照（由 Directus role/policies 映射） |
| GET/POST/DELETE | `/api/v1/me/blocks` / `/api/v1/me/blocks/:id` | 屏蔽管理 |
| GET/POST | `/api/v1/me/article-likes` | 文章点赞 |
| GET/POST | `/api/v1/me/diary-likes` | 日记点赞 |
| POST | `/api/v1/me/article-comment-likes` | 文章评论点赞 |
| POST | `/api/v1/me/diary-comment-likes` | 日记评论点赞 |
| GET/POST | `/api/v1/me/articles` | 文章列表 / 创建已发布文章 |
| GET/PUT | `/api/v1/me/articles/working-draft` | 读取 / 保存当前作者唯一工作草稿 |
| GET/PATCH/DELETE | `/api/v1/me/articles/:id` | 文章详情 / 更新 / 删除 |
| POST | `/api/v1/me/articles/preview` | 文章预览 |
| GET/POST | `/api/v1/me/diaries` | 日记列表 / 创建 |
| GET/PATCH/DELETE | `/api/v1/me/diaries/:id` | 日记详情 / 更新 / 删除 |
| POST | `/api/v1/me/diaries/preview` | 日记预览 |
| POST | `/api/v1/me/diaries/:id/images` | 新增日记图片 |
| PATCH/DELETE | `/api/v1/me/diaries/:id/images/:imageId` | 更新 / 删除日记图片 |
| GET/POST | `/api/v1/me/albums` | 相册列表 / 创建 |
| GET/PATCH/DELETE | `/api/v1/me/albums/:id` | 相册详情 / 更新 / 删除 |
| POST | `/api/v1/me/albums/:id/photos` | 新增相册照片 |
| PATCH/DELETE | `/api/v1/me/albums/:id/photos/:photoId` | 更新 / 删除相册照片 |

文章接口补充说明：

- `POST /api/v1/me/articles`
  - 用于直接创建已发布文章
  - 仍要求标题与正文完整
- `GET /api/v1/me/articles/working-draft`
  - 返回当前作者最新的 `status=draft` 文章
  - 无草稿时返回 `item: null`
- `PUT /api/v1/me/articles/working-draft`
  - 创建或覆盖当前作者唯一工作草稿
  - `status` 固定为 `draft`
  - 允许 `title` / `body_markdown` 为空字符串
- `PATCH /api/v1/me/articles/:id`
  - 保留文章更新、draft 发布、published 编辑等场景
  - 不再自动把 draft 强制改成 `published`
  - 替换 `cover_file` 或删除正文中的资源引用时，会尝试回收失去引用且归属当前作者的旧文件
- `DELETE /api/v1/me/articles/:id`
  - 删除文章后，会按同一口径回收封面、正文与关联评论中失去引用的文件
  - 实际 `directus_files` 清理由共享回收器统一提升到 `service access`

## 评论 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET/POST | `/api/v1/articles/:id/comments` | 文章评论列表 / 发表评论 |
| PATCH/DELETE | `/api/v1/articles/comments/:id` | 更新 / 删除文章评论 |
| POST | `/api/v1/articles/comments/preview` | 文章评论预览 |
| GET/POST | `/api/v1/diaries/:id/comments` | 日记评论列表 / 发表评论 |
| PATCH/DELETE | `/api/v1/diaries/comments/:id` | 更新 / 删除日记评论 |
| POST | `/api/v1/diaries/comments/preview` | 日记评论预览 |

评论接口补充说明：

- `PATCH /api/v1/articles/comments/:id` 与 `PATCH /api/v1/diaries/comments/:id`
  - 即使由管理员代作者修改，评论图片的 owner 仍保持为评论作者
- `DELETE /api/v1/articles/comments/:id` 与 `DELETE /api/v1/diaries/comments/:id`
  - 删除时会递归处理整棵评论树
  - 会合并根评论与全部子评论作者的文件 owner 候选，再统一回收无引用文件

## 上传 API

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| POST | `/api/v1/uploads` | 文件上传 |

当前上传默认策略：

- 内容类文件默认写为 `public`
- 资料私有资源按后续公开性回写为 `private`

文章资源补充说明：

- 发布页上传的封面与正文图片会先进入 `/api/v1/uploads`
- 真正的公开性以文章最终状态为准：
  - `draft` / `archived` → 资源同步为 `private`
  - `published && is_public=true` → 资源同步为 `public`

## 管理员 API

### 用户管理

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/admin/users` | 用户列表（含站点角色 / capability snapshot） |
| PATCH | `/api/v1/admin/users/:id` | 更新用户资料、站点角色与 capability policies |
| DELETE | `/api/v1/admin/users/:id` | 删除用户 |
| POST | `/api/v1/admin/users/:id/reset-password` | 重置密码 |

### 注册审核

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/admin/registration-requests` | 申请列表 |
| PATCH | `/api/v1/admin/registration-requests/:id` | `approve / reject / cancel` |

### 内容管理

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET | `/api/v1/admin/content` | 管理内容列表 |
| PATCH/DELETE | `/api/v1/admin/content/:module/:id` | 更新 / 删除内容 |

说明：

- 删除管理内容时，会按模块收集文章封面/正文、日记正文/图片、相册照片、评论正文中的文件引用，并仅清理无引用文件。
- 后台删除评论时与前台评论删除口径一致，都会走评论树递归删除与多 owner 文件回收。

### 站点设置

| 方法 | 端点 | 说明 |
| ---- | ---- | ---- |
| GET/PATCH | `/api/v1/admin/settings/site` | 站点设置 |
| GET/PATCH | `/api/v1/admin/settings/bulletin` | 公告 |
| POST | `/api/v1/admin/settings/bulletin/preview` | 公告预览 |
| GET/PATCH | `/api/v1/admin/settings/about` | 关于页 |
| POST | `/api/v1/admin/settings/about/preview` | 关于页预览 |

站点设置补充说明：

- `GET /api/v1/public/site-settings`
  - 返回公开站点设置快照
  - `settings.site.timeZone` 为原始可编辑值，可能是 IANA 时区字符串，也可能是 `null`
- `GET/PATCH /api/v1/admin/settings/site`
  - 当前“站点时区”由 `settings.site.timeZone` 控制
  - 合法值为 IANA 时区字符串，例如 `Asia/Shanghai`
  - 传入 `null` 表示“跟随环境”
  - 非法时区会返回 `400`，错误码为 `INVALID_TIME_ZONE`
- 运行时页面实际使用的是解析后的 `system.timeZone`，而不是直接使用原始 `settings.site.timeZone`
