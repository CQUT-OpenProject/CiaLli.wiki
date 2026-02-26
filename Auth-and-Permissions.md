# Auth and Permissions

## 认证架构

CiaLli 使用 Directus 登录，站内通过 Cookie 维护会话。

- Access Cookie：`cialli_directus_access`
- Refresh Cookie：`cialli_directus_refresh`
- Remember Cookie：`cialli_remember`
- CSRF Cookie：`cialli_csrf`

核心文件：

- `src/server/directus-auth.ts`
- `src/server/auth/session.ts`
- `src/server/auth/acl.ts`
- `src/server/security/csrf.ts`

## 登录流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant API as /api/auth/login
    participant RL as RateLimit(auth)
    participant D as Directus

    U->>API: POST email/password
    API->>API: assertSameOrigin + assertCsrfToken
    API->>RL: applyRateLimit(ip, auth)
    API->>D: directusLogin
    D-->>API: access+refresh
    API-->>U: Set-Cookie + user
```

补充：

- 登录限流使用双维度键：`IP` 与 `email`（都走 `auth` 分类）。
- 登录成功后会轮换 CSRF Cookie（`rotateCsrfCookie`）。

## CSRF 防护

- 模式：双提交 Token（Cookie + Header）。
- Header 名：`x-csrf-token`。
- v1 写请求统一校验：`src/server/api/v1/router.ts`。
- `/api/auth/login` 与 `/api/auth/logout` 也单独校验。

## 会话管理

`getSessionUser(context)` 逻辑：

1. 读取 Access Token。
2. 若失效且有 Refresh Token，则刷新并回写 Cookie。
3. 读取 `/users/me` 拼装 `SessionUser`。
4. `SessionUser.isSystemAdmin` 来自 Access Token 的 `admin_access` claim。

并发刷新通过内部刷新任务缓存进行复用。

### 鉴权错误与系统错误的区分处理

`session.ts` 在刷新 Token 或调用 `/users/me` 时，对错误类型做了区分处理：

| 错误类型 | 处理策略 |
| -------- | -------- |
| **401 / 403（鉴权错误）** | 清除 Access Cookie 和 Refresh Cookie，视为会话失效 |
| **网络错误 / 5xx（系统错误）** | 不清除 Cookie，保留现有会话，等待下次请求重试 |

## ACL（访问控制）

`requireAccess()` 与 `requireAdmin()` 位于 `src/server/api/v1/shared/auth.ts`。

主要检查链路：

1. 是否已登录。
2. `getAppAccessContext()`（确保 profile + permissions 存在）。
3. 功能开关（`assertCan`）。
4. 资源 owner/admin 校验（`assertOwnerOrAdmin`）。

`isAdmin` 判定规则：`user.isSystemAdmin && permissions.app_role === "admin"`。

### `AppAccessContext`

```typescript
type AppAccessContext = {
  user: SessionUser;
  profile: AppProfile;
  permissions: AppPermissions;
  isAdmin: boolean;
};
```

### 功能开关字段

`app_user_permissions`：

- `can_publish_articles`
- `can_comment_articles`
- `can_manage_diaries`
- `can_comment_diaries`
- `can_manage_anime`
- `can_manage_albums`
- `can_upload_files`

## 公开可见性规则

- 通用规则：`status = published` 且公开字段为真。
- 文章/Bangumi 收藏/相册等：使用 `is_public`。
- 日记：使用 `praviate = true`（历史字段名）。
- 用户主页还受 profile 模块开关控制（如 `show_diaries_on_profile`）。

## 注册与审核

公开端点：

- `POST /api/v1/public/registration-requests`（提交）
- `PATCH /api/v1/public/registration-requests/:id`（仅 `action=cancel`）
- `GET /api/v1/public/registration-check`
- `DELETE /api/v1/public/registration-session`

管理端审核：

- `PATCH /api/v1/admin/registration-requests/:id`
- `action=approve|reject|cancel`

注册申请 Cookie：`dc_registration_request`（`src/server/auth/registration-request-cookie.ts`）。

## 限流

`src/server/security/rate-limit.ts`：

- `auth` / `write` / `upload` / `comment` / `admin-write`
- 生产优先 Upstash，开发可回退内存限流。
