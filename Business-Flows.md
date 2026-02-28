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

## 2. 文章浏览、首页 Feed 与交互

```mermaid
sequenceDiagram
    participant V as 访客
    participant Pub as /api/v1/public/articles/:id
    participant Feed as /api/v1/public/home-feed
    participant Cmt as /api/v1/articles/:id/comments
    participant Like as /api/v1/me/article-likes

    V->>Feed: GET ?offset=0&limit=20
    Feed-->>V: items + next_offset + has_more

    V->>Pub: GET 文章详情
    Pub-->>V: published + is_public 文章

    V->>Cmt: GET 评论列表
    Cmt-->>V: 评论树（最多三级）

    opt 登录用户点赞
        V->>Like: POST { article_id }
        Like-->>V: liked true/false（toggle）
    end
```

### 点赞反馈机制（文章/日记/评论）

1. 前端乐观更新：点击后立即切换点赞态并更新计数。
2. 单按钮锁定：同一按钮请求未完成前不重复触发。
3. 失败回滚：接口失败时回滚并提示。
4. 成功对账：以服务端返回 `liked`、`like_count` 覆盖本地状态。

后端配套：

- 点赞记录查询最小字段读取，减少读放大。
- 可见性校验与用户点赞状态查询并行。
- 点赞/评论/内容变更会联动失效 `home-feed` 缓存域，降低首页推荐滞后。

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

    Admin->>Admin: PATCH {action:"approve|reject|cancel"}
    Admin->>D: 更新审核结果
```

## 6. 管理后台流程

```mermaid
sequenceDiagram
    participant A as 管理员
    participant API as /api/v1/admin/**
    participant D as Directus

    A->>API: 访问管理接口
    API->>API: requireAdmin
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

v0.9.2 安全增强：

- `sanitizeMarkdownHtml()` 引入可信 iframe host 识别与 `sandbox` 强制覆盖。
- 内联样式白名单收敛，仅保留基础排版与受控 iframe 布局样式。
- 默认禁止 `img data:`，`blob:` 仅在受控预览链路可选放开。

## 8. 资源代理链路

- 前端资源访问统一经 `/api/v1/public/assets/:id`。
- URL 构建统一使用 `buildDirectusAssetUrl()`。
- 图片资源默认长缓存（`public, max-age=31536000, immutable`）。
