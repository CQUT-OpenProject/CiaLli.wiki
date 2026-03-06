# Business Flows

## 1. 文章发布

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as /posts/new
    participant Upload as /api/v1/uploads
    participant API as /api/v1/me/articles
    participant D as Directus

    U->>Upload: POST multipart (purpose=article-cover / general)
    Upload->>D: user access + Upload Files policy
    D-->>Upload: file_id

    U->>API: POST /api/v1/me/articles
    API->>D: user access + Publish Articles policy
    API->>D: create article
    API->>D: sync body / cover files => app_visibility=public
    D-->>API: article
```

说明：

- 文章封面默认 `public`
- 正文里的 Directus 图片默认 `public`
- 若文章改为私有，封面与正文资源会同步回写为 `private`

## 2. 评论与评论图片

```mermaid
sequenceDiagram
    participant U as 用户
    participant Upload as markdown image paste
    participant API as /api/v1/articles/:id/comments
    participant D as Directus

    U->>Upload: 粘贴图片
    Upload->>D: /api/v1/uploads (general)
    D-->>Upload: file_id

    U->>API: POST 评论
    API->>D: create comment
    API->>D: sync markdown file visibility
```

说明：

- 公开评论中的图片默认 `public`
- 评论作者编辑为私密时，图片会同步降级为 `private`

## 3. 日记与图片

```mermaid
sequenceDiagram
    participant U as 用户
    participant DApi as /api/v1/me/diaries
    participant Img as /api/v1/me/diaries/:id/images
    participant D as Directus

    U->>DApi: POST 创建日记
    DApi->>D: create diary

    U->>Img: POST 新增图片
    Img->>D: create diary image
    Img->>D: sync file visibility

    U->>DApi: PATCH 更新日记公开性
    DApi->>D: sync related diary image visibility
```

## 4. 相册与照片

```mermaid
sequenceDiagram
    participant U as 用户
    participant Album as /api/v1/me/albums
    participant Photo as /api/v1/me/albums/:id/photos
    participant D as Directus

    U->>Album: POST 创建相册
    Album->>D: create album

    U->>Photo: POST 新增照片
    Photo->>D: create photo
    Photo->>D: sync file visibility

    U->>Album: PATCH 相册公开性
    Album->>D: sync cover + photo file visibility
```

## 5. 注册审批

```mermaid
sequenceDiagram
    participant User as 申请者
    participant Public as /api/v1/public/registration-requests
    participant Admin as /api/v1/admin/registration-requests/:id
    participant D as Directus

    User->>Public: POST 提交申请
    Public->>D: create draft directus_user
    Public->>D: create app_user_registration_requests(pending_user_id)

    Admin->>Admin: PATCH approve
    Admin->>D: activate directus_user
    Admin->>D: set role / policies
    Admin->>D: create app_user_profiles
```

拒绝或取消时会删除对应 `pending_user_id` 的待激活 Directus 用户。

## 6. 管理后台

```mermaid
sequenceDiagram
    participant A as 管理员
    participant API as /api/v1/admin/**
    participant D as Directus

    A->>API: 请求后台接口
    API->>D: user access
    D-->>API: ACL 裁决
```

当前后台允许：

- `Site Admin`
- `Administrator`

## 7. 资源代理

- 公开资源：`/api/v1/public/assets/:id`
- 登录态资源：`/api/v1/assets/:id`

公开页面必须使用公开代理，私有编辑场景必须使用登录态代理。
