# Data Model

> 代码基准：`src/types/app.ts`、`src/server/directus/schema.ts`

## 说明

- 本文以当前运行中的 Directus schema 为准

## 业务集合总览

| 集合 | 用途 |
| ---- | ---- |
| `app_user_profiles` | 用户档案、主页公开性、Bangumi 配置 |
| `app_articles` | 文章 |
| `app_article_comments` | 文章评论 |
| `app_article_likes` | 文章点赞 |
| `app_article_comment_likes` | 文章评论点赞 |
| `app_diaries` | 日记 |
| `app_diary_images` | 日记图片 |
| `app_diary_comments` | 日记评论 |
| `app_diary_likes` | 日记点赞 |
| `app_diary_comment_likes` | 日记评论点赞 |
| `app_albums` | 相册 |
| `app_album_photos` | 相册照片 |
| `app_friends` | 友链 |
| `app_user_blocks` | 屏蔽关系 |
| `app_user_registration_requests` | 注册申请 |
| `app_site_settings` | 站点设置 |

系统集合中当前与站点强相关的有：

- `directus_users`
- `directus_files`
- `directus_roles`
- `directus_policies`
- `directus_permissions`

## 核心关系

```mermaid
erDiagram
    directus_users ||--o| app_user_profiles : user_id

    directus_users ||--o{ app_articles : author_id
    app_articles ||--o{ app_article_comments : article_id
    app_article_comments ||--o{ app_article_comment_likes : article_comment_id
    app_articles ||--o{ app_article_likes : article_id

    directus_users ||--o{ app_diaries : author_id
    app_diaries ||--o{ app_diary_images : diary_id
    app_diaries ||--o{ app_diary_comments : diary_id
    app_diary_comments ||--o{ app_diary_comment_likes : diary_comment_id
    app_diaries ||--o{ app_diary_likes : diary_id

    directus_users ||--o{ app_albums : author_id
    app_albums ||--o{ app_album_photos : album_id

    directus_users ||--o{ directus_files : app_owner_user_id
```

## 权限与文件模型

### `directus_users`

关键字段：

- `id`
- `email`
- `description`
- `avatar`
- `status`
- `role`
- `policies`

用户权限不再从业务集合读取，而由 `role + policies` 决定。

### `directus_files`

除 Directus 自带字段外，CiaLli 使用以下自定义字段：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `app_owner_user_id` | uuid\|null | 站点侧文件归属用户 |
| `app_visibility` | `public/private` | 站点侧文件公开性 |

规则：

- 公开文章封面、正文图片、评论图片、日记图片、相册图片、站点素材默认 `public`
- 头像等受资料公开性影响的文件可为 `private`
- 孤儿文件回收先检查 `app_owner_user_id`，回退到 `uploaded_by`
- 评论树 / 文章 / 日记删除时允许合并多个 owner 候选，但仍只会删除“已无引用且 owner 命中候选集合”的文件

### `app_user_profiles`

关键字段：

- `user_id`
- `username`
- `display_name`
- `header_file`
- `profile_public`
- `show_articles_on_profile`
- `show_diaries_on_profile`
- `show_bangumi_on_profile`
- `show_albums_on_profile`
- `show_comments_on_profile`
- `bangumi_username`
- `bangumi_include_private`
- `bangumi_access_token_encrypted`
- `social_links`
- `home_section_order`
- `is_official`

### `app_user_registration_requests`

关键字段：

- `email`
- `username`
- `display_name`
- `avatar_file`
- `registration_reason`
- `request_status`
- `pending_user_id`
- `approved_user_id`
- `reviewed_by`
- `reviewed_at`
- `reject_reason`

### `app_articles`

关键字段：

- `short_id`
- `author_id`
- `title`
- `slug`
- `summary`
- `body_markdown`
- `cover_file`
- `cover_url`
- `tags`
- `category`
- `allow_comments`
- `is_public`
- `status`

补充说明：

- `status` 当前用于区分 `draft / published / archived`
- `title` 与 `body_markdown` 在工作草稿阶段允许为空
- 是否对外公开，统一以 `status=published && is_public=true` 为准

### `app_article_comments`

关键字段：

- `article_id`
- `author_id`
- `parent_id`
- `body`
- `is_public`
- `show_on_profile`
- `status`

### `app_diaries`

关键字段：

- `short_id`
- `author_id`
- `content`
- `allow_comments`
- `praviate`
- `status`

说明：`praviate=true` 表示对外公开，这是历史字段命名。

### `app_diary_images`

关键字段：

- `diary_id`
- `file_id`
- `image_url`
- `caption`
- `is_public`
- `show_on_profile`
- `status`

### `app_albums`

关键字段：

- `short_id`
- `author_id`
- `title`
- `slug`
- `description`
- `cover_file`
- `cover_url`
- `date`
- `location`
- `tags`
- `category`
- `layout`
- `columns`
- `is_public`
- `status`

### `app_album_photos`

关键字段：

- `album_id`
- `file_id`
- `image_url`
- `title`
- `description`
- `tags`
- `taken_at`
- `location`

### `app_site_settings`

关键字段：

- `key`
- `status`
- `settings.site.title`
- `settings.site.lang`
- `settings.site.timeZone`
- `settings.site.favicon`
- `settings.profile`
- `settings.banner`
- `settings.navBar`

说明：

- `app_site_settings` 的核心业务字段都放在 `settings` JSON 中，不拆成独立列
- `settings.site.timeZone` 为 IANA 时区字符串或 `null`
- 当 `settings.site.timeZone = null` 时，站点运行时会回退到服务器环境时区
- 页面和客户端脚本最终读取的是解析后的 `ResolvedSiteSettings.system.timeZone`
- `is_public`
- `show_on_profile`
- `sort`
- `status`

## Bangumi

Bangumi 数据不使用本地业务表，而由服务端实时调用 Bangumi API 并缓存聚合。

与 Bangumi 相关的持久字段都在 `app_user_profiles`：

- `bangumi_username`
- `bangumi_include_private`
- `bangumi_access_token_encrypted`
