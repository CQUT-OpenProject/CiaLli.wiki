# Auth and Permissions

## 总览

CiaLli 当前采用 **Directus 原生认证 + Directus 原生访问控制**：

- 认证：Directus `login / refresh / logout / users/me`
- 授权：Directus `role + policies + permissions / presets / validation`
- BFF：仅负责 Cookie、CSRF、限流、缓存、Markdown 渲染与产品编排

应用层已不再以 `app_user_permissions` 作为授权事实源。

## 会话与登录

站内仍通过 Cookie 保存 Directus token：

- `cialli_directus_access`
- `cialli_directus_refresh`
- `cialli_remember`
- `cialli_csrf`

核心文件：

- `src/server/directus-auth.ts`
- `src/server/auth/session.ts`
- `src/server/auth/acl.ts`
- `src/server/security/csrf.ts`
- `src/pages/api/auth/csrf.ts`

登录流程：

```mermaid
sequenceDiagram
    participant U as 用户
    participant API as /api/auth/login
    participant RL as RateLimit(auth)
    participant D as Directus

    U->>API: POST email/password
    API->>API: Origin + CSRF
    API->>RL: auth 限流
    API->>D: directusLogin()
    D-->>API: access + refresh
    API-->>U: Set-Cookie + 当前用户摘要
```

`getSessionUser(context)` 的职责：

1. 读取 access token
2. 命中 access-token 级别缓存时直接返回
3. access 失效则使用 refresh token 刷新
4. 调用 `/users/me`
5. 结合 `directus_users.role` 与 `directus_users.policies` 生成 `SessionUser`

## Directus 原生 ACL

当前站点使用的角色：

- `Administrator`
  平台管理员，保留 Directus 完整控制能力
- `Site Admin`
  站点管理员，管理 CiaLli 业务内容与站点设置，但不是 Directus 超级管理员
- `Member`
  普通用户角色

当前站点使用的策略：

- `Member`
  成员基础读写能力
- `Publish Articles`
- `Comment Articles`
- `Manage Diaries`
- `Comment Diaries`
- `Manage Albums`
- `Upload Files`
- `Site Admin`
- Directus 内建 Public policy

`SessionUser.isSystemAdmin` 仍来自 access token 的 `admin_access` claim，但站点管理员判定不再依赖旧的 `app_role` 双因子。

`getAppAccessContext()` 现在只做两件事：

1. 确保 `app_user_profiles` 存在
2. 将 Directus role/policies 映射为站内能力快照

`isAdmin` 规则：

- `Administrator` 或 `Site Admin` 均视为站点管理员

`assertCan()` 规则：

- 普通用户按 Directus policy 映射出来的 `can_*` 快照检查
- 站点管理员直接放行

## 资源访问

图片/文件分成三条链路：

- 公开资源：`/api/v1/public/assets/:id`
- 登录态资源：`/api/v1/assets/:id`
- 站外绝对 URL：浏览器直接请求第三方图片地址

`buildPublicAssetUrl(fileId)`：

- 用于公开页面、公开头像、公开封面、公开正文图片
- 底层依赖 Directus Public policy

`buildDirectusAssetUrl(fileId)`：

- 用于 owner / 已登录可见的编辑场景
- 底层使用当前用户 token 请求 Directus

站外绝对 URL 不参与 Directus 权限判断，但渲染时必须带外链兼容属性：

- plain `<img>` 统一使用 `ExternalImage.astro`
- 带包装层的场景使用 `ImageWrapper.astro`
- Markdown 正文由 `sanitizeMarkdownHtml()` 自动补齐
- Fancybox 放大图与缩略图会继承原图属性，避免二次请求被第三方防盗链拦截

`directus_files` 额外维护两个字段：

- `app_owner_user_id`
- `app_visibility`，取值 `public | private`

默认规则：

- 文章封面、文章正文图片、评论图片、日记图片、相册照片、站点素材默认 `public`
- 头像等跟随资料公开性或明确私密语义的资源可降为 `private`

## 注册审批

公开注册已切换为“待激活用户”模式：

1. 用户提交申请时即创建 Directus 用户，`status=draft`
2. `app_user_registration_requests.pending_user_id` 记录该待审批用户
3. 审批通过时激活用户并分配最终 role / policies
4. 审批拒绝或取消时删除该待激活 Directus 用户

申请表中不再暂存密码。

## 限流与 CSRF

写操作统一通过：

- Origin 校验
- 双提交 CSRF
- 分类限流

限流分类：

- `auth`
- `write`
- `upload`
- `comment`
- `admin-write`

## 现有接口口径

- `/api/auth/me`
  返回当前登录用户与 `is_admin`
- `/api/v1/me/permissions`
  返回基于 Directus role/policies 映射的站点能力快照，供前端做能力探测
- `/api/v1/admin/**`
  统一要求 `Site Admin` 或 `Administrator`
