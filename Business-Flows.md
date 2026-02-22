# Business Flows

本页描述当前代码实现下的核心业务流程。

## 1. 文章发布流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as /posts/new
    participant Upload as /api/v1/uploads
    participant API as /api/v1/me/articles
    participant ACL as ACL
    participant D as Directus

    U->>P: 填写标题与 Markdown
    opt 上传封面
        U->>Upload: POST multipart (purpose=article-cover)
        Upload->>ACL: assertCan(can_upload_files)
        Upload->>D: 上传并清洗图片
        D-->>Upload: file_id
        Upload-->>U: { file: { id } }
    end

    U->>API: POST /api/v1/me/articles
    API->>ACL: requireAccess + assertCan(can_publish_articles)
    API->>D: createWithShortId(app_articles)
    D-->>API: article
    API-->>U: { ok: true, item }
```

## 2. 文章浏览与交互

```mermaid
sequenceDiagram
    participant V as 访客
    participant Pub as /api/v1/public/articles/:id
    participant Cmt as /api/v1/articles/:id/comments
    participant Like as /api/v1/me/article-likes

    V->>Pub: GET 文章详情
    Pub-->>V: published + is_public 文章

    V->>Cmt: GET 评论列表
    Cmt-->>V: 评论树（最多三级，含点赞态）

    opt 登录用户点赞
        V->>Like: POST { article_id }
        Like-->>V: liked true/false（toggle）
    end
```

### 点赞反馈机制（文章/日记/评论）

为降低慢网络下的“点击无反馈”体感，点赞交互统一为以下策略：

1. 前端乐观更新：点击后立即切换点赞态并更新计数，不等待接口返回。
2. 单按钮锁定：同一按钮请求未完成前不允许重复触发，避免并发竞态。
3. 失败回滚：接口失败时回滚到点击前状态，并展示错误提示。
4. 成功对账：接口成功后使用服务端返回的 `liked` 和 `like_count` 覆盖本地状态。

后端配套优化：

1. 点赞切换接口维持原响应结构不变（兼容现有前端）。
2. 点赞记录查询（`limit: 1`）仅请求 `id/status` 字段，减少读放大。
3. 内容可见性校验与当前用户点赞记录查询并行执行，降低尾延迟。

对应实现文件：

- 前端列表卡片：`src/scripts/post-interactions.ts`
- 前端详情浮动：`src/components/control/DetailActionFloat.astro`
- 前端评论列表：`src/components/comment/index.astro`
- 后端点赞接口：`src/server/api/v1/me/likes.ts`
- 回归测试：`src/server/api/v1/me/__tests__/likes.test.ts`

## 3. 日记与图片流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant DApi as /api/v1/me/diaries
    participant Img as /api/v1/me/diaries/:id/images

    U->>DApi: POST 创建日记
    DApi-->>U: diary(short_id)

    U->>Img: POST 新增图片
    Img-->>U: image

    U->>DApi: PATCH 更新日记
    U->>Img: PATCH/DELETE 更新或删除图片
```

## 4. 相册与照片流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant Album as /api/v1/me/albums
    participant Photo as /api/v1/me/albums/:id/photos

    U->>Album: POST 创建相册
    Album-->>U: album(short_id)

    U->>Photo: POST 新增照片
    Photo-->>U: photo

    U->>Photo: PATCH/DELETE 修改或删除照片
```

## 5. 注册申请与审核流程

```mermaid
sequenceDiagram
    participant User as 申请者
    participant Public as /api/v1/public/registration-requests
    participant Admin as /api/v1/admin/registration-requests/:id
    participant D as Directus

    User->>Public: POST 提交申请
    Public->>D: create app_user_registration_requests
    Public-->>User: set dc_registration_request cookie

    opt 用户撤回
        User->>Public: PATCH /registration-requests/:id {action:"cancel"}
        Public->>D: request_status=cancelled
    end

    Admin->>Admin: PATCH {action:"approve|reject|cancel"}
    alt approve
        Admin->>D: create directus_users + app_user_profiles + app_user_permissions
        Admin->>D: 更新 request_status=approved
    else reject/cancel
        Admin->>D: 更新 request_status + reject_reason
    end
```

## 6. 管理后台流程

```mermaid
sequenceDiagram
    participant A as 管理员
    participant API as /api/v1/admin/**
    participant D as Directus

    A->>API: 访问管理接口
    API->>API: requireAdmin

    opt 用户管理
        A->>API: GET/PATCH/DELETE /admin/users
        A->>API: POST /admin/users/:id/reset-password
    end

    opt 内容管理
        A->>API: GET /admin/content?module=...
        A->>API: PATCH/DELETE /admin/content/:module/:id
    end

    opt 站点设置
        A->>API: GET/PATCH /admin/settings/site
        A->>API: GET/PATCH /admin/settings/bulletin
        A->>API: POST /admin/settings/bulletin/preview
        A->>API: GET/PATCH /admin/settings/about
        A->>API: POST /admin/settings/about/preview
    end

    API->>D: 读写 app_* / directus_*
```

## 7. Markdown 渲染链路

```mermaid
graph LR
    Input[Markdown] --> Render[renderMarkdown]
    Render --> Remark[remark plugins]
    Remark --> Rehype[rehype plugins]
    Rehype --> Sanitize[sanitizeMarkdownHtml]
    Sanitize --> Output[HTML]
```

关键文件：

- `src/server/markdown/render.ts`
- `src/server/markdown/pipeline.ts`
- `src/server/markdown/sanitize.ts`

## 8. 资源代理链路

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant Proxy as /api/v1/public/assets/:id
    participant D as Directus /assets/:id

    B->>Proxy: GET 资源
    Proxy->>D: 携带静态 Token 拉取
    D-->>Proxy: 文件流
    Proxy-->>B: 返回白名单响应头并应用缓存策略
```

资源 URL 构建统一使用 `buildDirectusAssetUrl()`。

代理层关键行为：

- 仅接受 UUID 文件 ID。
- `403/404` 统一映射为 `404`。
- 图片资源默认长缓存（`public, max-age=31536000, immutable`）。

## 9. 密码保护内容

- 密文前缀：`CL2:`。
- 浏览器端通过 Web Crypto 解密。
- 服务端不保留明文密码与密钥。

### 工作原理

```mermaid
flowchart TD
    A[用户输入密码] --> B[读取 CL2 密文]
    B --> C[Base64URL 解码并解析载荷 JSON]
    C --> D{载荷是否有效?}
    D -- 否 --> X[失败: 载荷无效]
    D -- 是 --> E[PBKDF2 SHA-256 导出 AES-256 密钥]
    E --> F[AES-GCM 解密密文 ct]
    F --> G{明文前缀为 CIALLI-VERIFY:?}
    G -- 否 --> H[失败: 密码错误]
    G -- 是 --> I[解析受保护内容 JSON]
    I --> J{包含 html 字段?}
    J -- 否 --> K[失败: 内容格式无效]
    J -- 是 --> L[成功: 渲染内容]
```

说明：

- 前端不会直接使用“用户密码”进行 AES 解密，而是先使用 `PBKDF2(SHA-256)`、随机盐值（`s`）和迭代次数（`it`）派生密钥。
- `AES-GCM` 提供机密性与完整性校验；密码错误时通常在解密阶段抛错（浏览器侧常见 `OperationError`）。
- 解密后必须命中 `CIALLI-VERIFY:` 前缀，再继续解析 JSON，避免把随机字节误当成合法内容。

关键文件：`src/server/crypto/protected-content.ts`。

## 10. 受保护跳转

- 前端通过 `data-auth-target-href` / `data-needs-login` 标记受保护链接。
- 未登录弹出登录提示；登录后恢复真实 `href`。
- 页面跳转统一调用 `navigateToPage()`。

关键文件：

- `src/components/Navbar.astro`
- `src/utils/navigation-utils.ts`
- `src/scripts/auth-state.ts`
