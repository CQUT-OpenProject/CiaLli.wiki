# API Reference

## 概述

CiaLli 的 BFF API 统一挂载在 `/api/v1/**`，入口为 `src/pages/api/v1/[...segments].ts`，分发器在 `src/server/api/v1/router.ts`。

认证相关接口挂载在 `/api/auth/**`（`src/pages/api/auth/*.ts`）。

## 通用约定

- 响应：统一 JSON。
- 成功：`{ ok: true, ... }`。
- 失败：`{ ok: false, error: { code, message } }`。
- 写操作：`POST/PATCH/DELETE` 必须通过 `Origin` + CSRF（`cialli_csrf` + `x-csrf-token`）校验。
- 限流：写操作按分类限流（`auth/write/upload/comment/admin-write`）。
- 认证：通过 Cookie（`cialli_directus_access` / `cialli_directus_refresh`）。
- 请求追踪：中间件注入 `X-Request-ID`。
- 资源代理：`/api/v1/public/assets/:id` 仅接受 UUID 格式文件 ID。

## 错误响应

```typescript
type ApiErrorResponse = {
  ok: false;
  error: {
    code: string;
    message: string;
  };
};
```

常见错误码（按实现）包括：`VALIDATION_ERROR`、`UNAUTHORIZED`、`FORBIDDEN`、`CSRF_INVALID`、`RATE_LIMITED`、`ITEM_NOT_FOUND`、`UNKNOWN_ERROR`。

## 速率限制

源文件：`src/server/security/rate-limit.ts`

| 分类 | 限额 | 窗口 | 覆盖范围 |
| ----- | ----- | ----- | ----- |
| `auth` | 10 次 | 5 分钟 | `/api/auth/login` |
| `write` | 60 次 | 1 分钟 | 默认写操作 |
| `upload` | 20 次 | 1 分钟 | `/api/v1/uploads` |
| `comment` | 15 次 | 1 分钟 | 评论写操作 |
| `admin-write` | 120 次 | 1 分钟 | `/api/v1/admin/*` 写操作 |

## 认证 API（`/api/auth/`）

源文件：`src/pages/api/auth/login.ts`、`src/pages/api/auth/logout.ts`、`src/pages/api/auth/me.ts`

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| POST | `/api/auth/login` | 登录（`auth` 分类限流，按 IP + 邮箱双维度） |
| POST | `/api/auth/logout` | 登出 |
| GET | `/api/auth/me` | 获取当前登录用户 |

## 路由分发（`/api/v1/**`）

源文件：`src/server/api/v1/router.ts`

| 前缀 | 处理器 |
| ----- | ----- |
| `public/*` | `handlePublic` |
| `users/*` | `handleUserHome` |
| `me/*` | `handleMe` |
| `articles/*` | `handleArticleComments` |
| `diaries/*` | `handleDiaryComments` |
| `uploads` | `handleUploads` |
| `admin/users/*` | `handleAdminUsers` |
| `admin/registration-requests/*` | `handleAdminRegistrationRequests` |
| `admin/content/*` | `handleAdminContent` |
| `admin/settings/*` | `handleAdminSettings` |

`GET /api/v1` 返回健康响应：`{ ok: true, message: "ok" }`。

## 公开 API（`/api/v1/public/`）

源文件：`src/server/api/v1/public/`

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET | `/api/v1/public/assets/:id` | 资源代理 |
| GET | `/api/v1/public/site-settings` | 公开站点设置 |
| GET | `/api/v1/public/friends` | 友链列表 |
| GET | `/api/v1/public/articles` | 文章列表 |
| GET | `/api/v1/public/articles/:id` | 文章详情（支持 UUID/short_id/特殊 slug） |
| GET | `/api/v1/public/diaries` | 日记列表 |
| GET | `/api/v1/public/diaries/:id` | 日记详情 |
| GET | `/api/v1/public/albums` | 相册列表 |
| GET | `/api/v1/public/albums/:id` | 相册详情 |
| POST | `/api/v1/public/registration-requests` | 提交注册申请 |
| PATCH | `/api/v1/public/registration-requests/:id` | 取消注册申请（`action=cancel`） |
| GET | `/api/v1/public/registration-check` | 校验邮箱/用户名可用性 |
| DELETE | `/api/v1/public/registration-session` | 清理注册会话 Cookie |

说明：图片资源代理响应默认使用长缓存（`public, max-age=31536000, immutable`）。

## 用户主页 API（`/api/v1/users/:username/*`）

由 `src/server/api/v1/public/user-home.ts` 处理。

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET | `/api/v1/users/:username/home` | 用户主页聚合数据 |
| GET | `/api/v1/users/:username/bangumi` | Bangumi 收藏列表 |
| GET | `/api/v1/users/:username/diary` | 日记列表 |
| GET | `/api/v1/users/:username/albums` | 相册列表 |
| GET | `/api/v1/users/:username/diary/:id` | 日记详情 |
| GET | `/api/v1/users/:username/albums/:id` | 相册详情 |

说明：用户主页模块路由以 `home|bangumi|diary|albums` 为准。

## 用户 API（`/api/v1/me/`）

源文件：`src/server/api/v1/me/`

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET/PATCH | `/api/v1/me/profile` | 个人资料 |
| GET/PATCH | `/api/v1/me/privacy` | 隐私设置 |
| GET | `/api/v1/me/permissions` | 当前权限 |
| GET/POST/DELETE | `/api/v1/me/blocks` / `/api/v1/me/blocks/:id` | 屏蔽管理 |
| GET/POST | `/api/v1/me/article-likes` | 文章点赞列表 / 点赞切换 |
| GET/POST | `/api/v1/me/diary-likes` | 日记点赞列表 / 点赞切换 |
| POST | `/api/v1/me/article-comment-likes` | 文章评论点赞切换 |
| POST | `/api/v1/me/diary-comment-likes` | 日记评论点赞切换 |
| GET/POST | `/api/v1/me/articles` | 文章列表 / 创建 |
| GET/PATCH/DELETE | `/api/v1/me/articles/:id` | 文章详情 / 更新 / 删除 |
| POST | `/api/v1/me/articles/preview` | 文章 Markdown 预览 |
| GET/POST | `/api/v1/me/diaries` | 日记列表 / 创建 |
| GET/PATCH/DELETE | `/api/v1/me/diaries/:id` | 日记详情 / 更新 / 删除 |
| POST | `/api/v1/me/diaries/preview` | 日记 Markdown 预览 |
| POST | `/api/v1/me/diaries/:id/images` | 新增日记图片 |
| PATCH/DELETE | `/api/v1/me/diaries/:id/images/:imageId` | 更新/删除日记图片 |
| GET/POST | `/api/v1/me/albums` | 相册列表 / 创建 |
| GET/PATCH/DELETE | `/api/v1/me/albums/:id` | 相册详情 / 更新 / 删除 |
| POST | `/api/v1/me/albums/:id/photos` | 新增相册照片 |
| PATCH/DELETE | `/api/v1/me/albums/:id/photos/:photoId` | 更新/删除相册照片 |

## 评论 API

源文件：`src/server/api/v1/comments.ts`

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET/POST | `/api/v1/articles/:id/comments` | 文章评论列表 / 发表评论 |
| PATCH/DELETE | `/api/v1/articles/comments/:id` | 更新/删除文章评论 |
| POST | `/api/v1/articles/comments/preview` | 文章评论预览 |
| GET/POST | `/api/v1/diaries/:id/comments` | 日记评论列表 / 发表评论 |
| PATCH/DELETE | `/api/v1/diaries/comments/:id` | 更新/删除日记评论 |
| POST | `/api/v1/diaries/comments/preview` | 日记评论预览 |

说明：

- 评论树最大深度为三级（根评论 + 两级回复）。
- 评论列表项返回 `like_count`、`liked_by_viewer` 字段用于前端点赞态渲染。

## 上传 API（`/api/v1/uploads`）

源文件：`src/server/api/v1/uploads.ts`

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| POST | `/api/v1/uploads` | 文件上传（`multipart/form-data`） |

`purpose` 及大小限制（`src/constants/upload-limits.ts`）：

| purpose | 大小限制 |
| ----- | ----- |
| `avatar` | 1.5 MB |
| `registration-avatar` | 1.5 MB |
| `favicon` | 500 KB |
| `banner` | 2 MB |
| `diary-image` | 5 MB |
| `album-photo` | 15 MB |
| `article-cover` | 5 MB |
| `general` | 10 MB |

上传链路包含：权限检查、文件大小校验、魔数校验、图片尺寸校验、图片净化、可选 ICO 转换。

## 管理员 API（`/api/v1/admin/`）

源文件：`src/server/api/v1/admin/`

### 用户管理

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET | `/api/v1/admin/users` | 用户列表 |
| PATCH | `/api/v1/admin/users/:id` | 更新用户资料/权限 |
| DELETE | `/api/v1/admin/users/:id` | 删除用户 |
| POST | `/api/v1/admin/users/:id/reset-password` | 重置密码 |

### 注册审核

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET | `/api/v1/admin/registration-requests` | 申请列表 |
| PATCH | `/api/v1/admin/registration-requests/:id` | 审核操作（`action=approve|reject|cancel`） |

### 内容管理

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET | `/api/v1/admin/content` | 管理内容列表（支持 `?module=`） |
| PATCH/DELETE | `/api/v1/admin/content/:module/:id` | 更新/删除内容 |

`module` 对应：`articles`、`diaries`、`albums`、`article-comments`、`diary-comments`。

### 站点设置

| 方法 | 端点 | 说明 |
| ----- | ----- | ----- |
| GET/PATCH | `/api/v1/admin/settings/site` | 站点设置 |
| GET/PATCH | `/api/v1/admin/settings/bulletin` | 公告 |
| POST | `/api/v1/admin/settings/bulletin/preview` | 公告预览 |
| GET/PATCH | `/api/v1/admin/settings/about` | 关于页内容 |
| POST | `/api/v1/admin/settings/about/preview` | 关于页预览 |

## 其他端点

| 方法 | 端点 | 源文件 | 说明 |
| ----- | ----- | ----- | ----- |
| GET | `/api/calendar-data.json` | `src/pages/api/calendar-data.json.ts` | 日历热力图数据 |
| GET | `/rss.xml` | `src/pages/rss.xml.ts` | RSS Feed |
| GET | `/atom.xml` | `src/pages/atom.xml.ts` | Atom Feed |
| GET | `/og/[...slug].png` | `src/pages/og/[...slug].png.ts` | OG 图生成 |
| GET | `/robots.txt` | `src/pages/robots.txt.ts` | robots |

## 作者缓存

源文件：`src/server/api/v1/shared/author-cache.ts`

公开内容接口使用作者信息缓存（默认 5 分钟 TTL）降低重复查询成本。
