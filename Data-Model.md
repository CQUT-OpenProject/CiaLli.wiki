# Data Model

> 代码基准：`src/types/app.ts`、`src/server/directus/schema.ts`
> 数据库基准：Directus `schema()` / `schema(keys=[...])`

## 说明

- 本文以当前 Directus 实例字段为准。
- 代码层（TypeScript）仅消费字段子集，文档同时标注关键数据库字段。
- 运行时直接映射的集合为 19 个：17 个 `app_*` + `directus_users` + `directus_files`。

## Directus 业务集合通用系统字段

所有 `app_*` 集合均带有以下系统字段：

| 字段 | 说明 |
| ---- | ---- |
| `status` | 状态字段 |
| `sort` | 排序字段 |
| `user_created` | 创建人 |
| `date_created` | 创建时间 |
| `user_updated` | 更新人 |
| `date_updated` | 更新时间 |

## 集合总览（19）

| 集合 | 用途 |
| ---- | ---- |
| `app_user_profiles` | 用户档案与主页隐私 |
| `app_user_permissions` | 应用角色与功能开关 |
| `app_articles` | 文章 |
| `app_article_comments` | 文章评论 |
| `app_article_comment_likes` | 文章评论点赞 |
| `app_article_likes` | 文章点赞 |
| `app_diaries` | 日记 |
| `app_diary_images` | 日记图片 |
| `app_diary_comments` | 日记评论 |
| `app_diary_comment_likes` | 日记评论点赞 |
| `app_diary_likes` | 日记点赞 |
| `app_albums` | 相册 |
| `app_album_photos` | 相册照片 |
| `app_friends` | 友链 |
| `app_user_blocks` | 屏蔽关系 |
| `app_user_registration_requests` | 注册申请 |
| `app_site_settings` | 站点设置 |
| `directus_users` | 系统用户 |
| `directus_files` | 系统文件 |

## 核心关系

```mermaid
erDiagram
    directus_users ||--o| app_user_profiles : user_id
    directus_users ||--o| app_user_permissions : user_id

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

    directus_files ||--o{ app_articles : cover_file
    directus_files ||--o{ app_diary_images : file_id
    directus_files ||--o{ app_album_photos : file_id
```

## 各集合字段（关键字段）

### `directus_users`

| 字段 | 类型 |
| ---- | ---- |
| `id` | uuid |
| `email` | string |
| `first_name` | string\|null |
| `last_name` | string\|null |
| `avatar` | uuid\|null |
| `role` | uuid\|object\|null |
| `status` | `draft/invited/unverified/active/suspended/archived` |

### `directus_files`

| 字段 | 类型 |
| ---- | ---- |
| `id` | uuid |
| `title` | string\|null |
| `type` | string\|null |
| `filename_download` | string\|null |
| `uploaded_by` | uuid\|null |
| `modified_by` | uuid\|null |

### `app_user_profiles`

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `user_id` | uuid fk | `directus_users.id` |
| `username` | string | 唯一用户名 |
| `display_name` | string | 显示名 |
| `bio` | text\|null | 简介 |
| `bio_typewriter_enable` | boolean | 打字机开关 |
| `bio_typewriter_speed` | integer | 打字机速度 |
| `avatar_file` | uuid\|null | 头像文件 |
| `avatar_url` | string\|null | 头像 URL |
| `header_file` | uuid\|null | 主页头图 |
| `profile_public` | boolean | 主页公开 |
| `show_articles_on_profile` | boolean | 主页显示文章 |
| `show_diaries_on_profile` | boolean | 主页显示日记 |
| `show_bangumi_on_profile` | boolean | 主页显示 Bangumi 收藏 |
| `show_albums_on_profile` | boolean | 主页显示相册 |
| `show_comments_on_profile` | boolean | 主页显示评论 |
| `bangumi_username` | string\|null | Bangumi 用户名 |
| `bangumi_include_private` | boolean | 是否包含私有收藏 |
| `bangumi_access_token_encrypted` | text\|null | Bangumi Token（加密存储） |
| `social_links` | json\|null | 社交链接数组 |
| `home_section_order` | json\|null | 主页模块顺序 |
| `is_official` | boolean | 官方账号标记 |
| `status` | `AppStatus` | 代码层类型：`draft/published/archived` |

### `app_user_permissions`

| 字段 | 类型 |
| ---- | ---- |
| `user_id` | uuid fk |
| `app_role` | `admin/member` |
| `can_publish_articles` | boolean |
| `can_comment_articles` | boolean |
| `can_manage_diaries` | boolean |
| `can_comment_diaries` | boolean |
| `can_manage_anime` | boolean |
| `can_manage_albums` | boolean |
| `can_upload_files` | boolean |
| `status` | `AppStatus` |

### `app_articles`

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `short_id` | string\|null | 短 ID（CL + base62） |
| `author_id` | uuid fk | 作者 |
| `title` | string | 标题 |
| `slug` | string\|null | slug |
| `summary` | text\|null | 摘要 |
| `body_markdown` | text | 正文 |
| `cover_file` | uuid\|null | 封面文件 |
| `cover_url` | string\|null | 封面 URL |
| `tags` | json\|null | 标签数组 |
| `category` | string\|null | 分类 |
| `allow_comments` | boolean | 可评论 |
| `is_public` | boolean | 公开可见 |
| `published_at` | timestamp\|null | 发布时间 |
| `status` | `AppStatus` | |

说明：`app_articles` 当前无 `show_on_profile` 字段。

### `app_article_comments`

| 字段 | 类型 |
| ---- | ---- |
| `article_id` | uuid fk |
| `author_id` | uuid fk |
| `parent_id` | uuid\|null |
| `body` | text |
| `is_public` | boolean |
| `show_on_profile` | boolean |
| `status` | `published/hidden/archived` |

### `app_article_comment_likes`

| 字段 | 类型 |
| ---- | ---- |
| `article_comment_id` | uuid fk |
| `user_id` | uuid fk |
| `status` | `AppStatus` |

### `app_article_likes`

| 字段 | 类型 |
| ---- | ---- |
| `article_id` | uuid fk |
| `user_id` | uuid fk |
| `status` | `AppStatus` |

### `app_diaries`

| 字段 | 类型 |
| ---- | ---- |
| `short_id` | string\|null |
| `author_id` | uuid fk |
| `content` | text |
| `allow_comments` | boolean |
| `praviate` | boolean（true=公开） |
| `status` | `AppStatus` |

### `app_diary_images`

| 字段 | 类型 |
| ---- | ---- |
| `diary_id` | uuid fk |
| `file_id` | uuid\|null |
| `image_url` | string\|null |
| `caption` | string\|null |
| `is_public` | boolean |
| `show_on_profile` | boolean |
| `status` | `published/archived` |

### `app_diary_comments`

| 字段 | 类型 |
| ---- | ---- |
| `diary_id` | uuid fk |
| `author_id` | uuid fk |
| `parent_id` | uuid\|null |
| `body` | text |
| `is_public` | boolean |
| `show_on_profile` | boolean |
| `status` | `published/hidden/archived` |

### `app_diary_comment_likes`

| 字段 | 类型 |
| ---- | ---- |
| `diary_comment_id` | uuid fk |
| `user_id` | uuid fk |
| `status` | `AppStatus` |

### `app_diary_likes`

| 字段 | 类型 |
| ---- | ---- |
| `diary_id` | uuid fk |
| `user_id` | uuid fk |
| `status` | `AppStatus` |

### Bangumi 数据来源

- 不再使用 `app_anime_entries` 本地集合。
- 番剧数据统一由服务端实时调用 Bangumi 官方 API（`/v0/users/{username}/collections`）并做缓存聚合。
- 是否展示、用户名、是否包含私有收藏与加密 token 均存于 `app_user_profiles`。

### `app_albums`

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `short_id` | string\|null | 短 ID |
| `author_id` | uuid fk | 作者 |
| `title` | string | 标题 |
| `slug` | string | slug |
| `description` | text\|null | 描述 |
| `cover_file` | uuid\|null | 封面文件 |
| `cover_url` | string\|null | 封面 URL |
| `date` | date\|null | 日期 |
| `location` | string\|null | 地点 |
| `tags` | json\|null | 标签数组 |
| `category` | string\|null | 分类 |
| `layout` | `grid/masonry` | 布局 |
| `columns` | integer | 列数 |
| `is_public` | boolean | 公开开关 |
| `status` | `published/private` | 与其它业务集合不同 |

### `app_album_photos`

| 字段 | 类型 |
| ---- | ---- |
| `album_id` | uuid fk |
| `file_id` | uuid\|null |
| `image_url` | string\|null |
| `title` | string\|null |
| `description` | text\|null |
| `tags` | json\|null |
| `taken_at` | timestamp\|null |
| `location` | string\|null |
| `is_public` | boolean |
| `show_on_profile` | boolean |
| `status` | `published/archived` |

### `app_friends`

| 字段 | 类型 |
| ---- | ---- |
| `title` | string |
| `description` | text\|null |
| `site_url` | string |
| `avatar_file` | uuid\|null |
| `avatar_url` | string\|null |
| `tags` | json\|null |
| `is_public` | boolean |
| `status` | `AppStatus` |

### `app_user_blocks`

| 字段 | 类型 |
| ---- | ---- |
| `blocker_id` | uuid fk |
| `blocked_user_id` | uuid fk |
| `reason` | string\|null |
| `note` | text\|null |
| `status` | `AppStatus` |

### `app_user_registration_requests`

| 字段 | 类型 |
| ---- | ---- |
| `email` | string |
| `username` | string |
| `display_name` | string |
| `avatar_file` | uuid\|null |
| `registration_password` | text\|null |
| `registration_reason` | text |
| `request_status` | `pending/approved/rejected/cancelled` |
| `reviewed_by` | uuid\|null |
| `reviewed_at` | timestamp\|null |
| `reject_reason` | text\|null |
| `approved_user_id` | uuid\|null |
| `status` | `AppStatus` |

### `app_site_settings`

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `key` | string | 通常为 `default` |
| `settings` | json\|null | `SiteSettingsPayload` |
| `status` | `AppStatus` | |

## 枚举与类型

代码层核心枚举（`src/types/app.ts`）：

- `AppStatus = "draft" | "published" | "archived"`
- `CommentStatus = "published" | "hidden" | "archived"`
- `AppRole = "admin" | "member"`
- `RegistrationRequestStatus = "pending" | "approved" | "rejected" | "cancelled"`

## 短 ID

源文件：`src/server/utils/short-id.ts`

- 格式：`CL` + 10 位 base62。
- 用于：`app_articles.short_id`、`app_diaries.short_id`、`app_albums.short_id`。
- 创建辅助：`createWithShortId()`。

## 标签字段

`tags/genres` 在 Directus 为 `json` 字段，存原生数组。

- 服务端读取：`safeCsv()`（`src/server/api/v1/shared/helpers.ts`）
- 页面层归一化：`normalizeTags()`（`src/utils/content-utils.ts`）
