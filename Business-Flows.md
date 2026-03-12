# Business Flows

## 1. 文章工作草稿与发布

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as /posts/new
    participant Upload as /api/v1/uploads
    participant DraftAPI as /api/v1/me/articles/working-draft
    participant API as /api/v1/me/articles(:id)
    participant D as Directus

    U->>Upload: POST multipart (purpose=article-cover / general)
    Upload->>D: user access + Upload Files policy
    D-->>Upload: file_id

    U->>DraftAPI: GET 当前 working draft
    DraftAPI->>D: 读取 author_id=currentUser 且 status=draft 的最新文章
    D-->>DraftAPI: draft | null

    U->>DraftAPI: PUT 保存工作草稿
    DraftAPI->>D: create/update status=draft
    DraftAPI->>D: sync body / cover files => app_visibility=private
    D-->>DraftAPI: article(draft)

    U->>API: POST 创建已发布文章 或 PATCH draft -> published
    API->>D: create/update article
    API->>D: sync body / cover files => published&&is_public ? public : private
    D-->>API: article
```

说明：

- 当前文章编辑器采用“单工作草稿”模型：`/posts/new` 只维护当前作者的 1 篇工作草稿。
- 工作草稿保存到 `app_articles.status = draft`，不再使用 `sessionStorage` 作为文章草稿主存储。
- `title` / `body_markdown` 在 `draft` 阶段允许为空；只有进入 `published` 时才强校验完整性。
- 草稿与归档文章的封面和正文资源一律回写为 `private`；只有 `published && is_public=true` 才会回写为 `public`。
- 文章更新或删除时，会对旧封面与正文中移除的资源执行孤儿文件回收；仅当文件已无引用且归属当前作者时才会真正删除。
- 删除文章时，会在删除前额外收集关联评论中的资源候选；内容删完后，再统一做全局引用扫描与文件回收。
- `directus_files` 的实际删除统一由共享回收器提升到 `service access` 执行。
- 公开可交互文章的详情页提供分享入口，分享海报在前端生成，不额外引入分享 API。
- 密码正文场景下，分享入口会等正文解密后再展示。
- 发布页核心代码入口：
  - 客户端：`src/scripts/publish-page.ts`、`src/scripts/publish-page-submit.ts`
  - 服务端：`src/server/api/v1/me/articles.ts`

## 1.1 首页 / 归档对草稿的可见性

```mermaid
sequenceDiagram
    participant Viewer as 当前访问者
    participant Home as 首页 Feed
    participant Archive as 归档页
    participant D as Directus

    Home->>D: 公共候选池仅查询 published && is_public
    Home->>D: 若 viewer 已登录，再单独查询 viewer 自己的 working draft
    D-->>Home: public items + owner draft(only owner)

    Archive->>D: 查询 published && is_public
    Archive->>D: 若 viewer 已登录，再并入 viewer 自己的 draft
    D-->>Archive: public items + owner draft(only owner)
```

说明：

- 未登录用户和非 owner 永远不会在首页、归档看到任何 draft 卡片。
- owner 登录后：
  - 首页会把自己的 working draft 固定置顶
  - 归档页会把自己的 draft 一并带入文章列表、标签统计和分类统计
- 相关代码入口：
  - 首页：`src/server/recommendation/home-feed.ts`、`src/server/recommendation/home-feed-pool.ts`
  - 归档：`src/utils/content-utils.ts`、`src/pages/posts/index.astro`
- 草稿详情页仍通过 owner 回退查询可见；其他用户访问同一路由会得到 `404`。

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
- 管理员代作者编辑评论时，图片 owner 仍保持为评论作者，不会改绑到操作者
- 删除评论时，会递归收集根评论与子评论正文中的资源引用，再统一回收已失去引用的自有文件
- 评论树删除会合并根评论与全部子评论作者的 owner 候选，避免不同作者的回复图片残留
- 递归删除后的 `directus_files` 清理由共享回收器统一提升到 `service access`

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

说明：

- 删除日记时，会同时收集日记正文、`app_diary_images` 与关联评论正文中的资源候选
- 内容删除后再做全局引用扫描，只有真正失去引用的文件才会被删除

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

文件回收补充口径：

- 引用扫描只识别项目生成的资源 URL：`/api/v1/public/assets/:id`、`/api/v1/assets/:id` 与 `PUBLIC_ASSET_BASE_URL` 对应外链。
- 正文中的普通 UUID 文本不会被当成文件引用。
