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
- `src/pages/api/auth/csrf.ts`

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

客户端 token 来源：

1. 优先读取 `<meta name="cialli-csrf-token">`。
2. 若缺失，`getCsrfToken()` 会异步触发 `ensureCsrfToken()`。
3. `ensureCsrfToken()` 调用 `GET /api/auth/csrf` 拉取 token，并回填 meta。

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

## 限流

`src/server/security/rate-limit.ts`：

- `auth` / `write` / `upload` / `comment` / `admin-write`
- 生产优先 Upstash，开发可回退内存限流。
