# Directus Overview

## 简介

CiaLli 使用 [Directus](https://directus.io/) 作为 Headless CMS 后端，负责数据存储、用户管理和文件托管。前端通过 `@directus/sdk`（v21.1）与 Directus 通信，所有请求均经由站内 BFF 层代理，前端不直接暴露 Directus 地址。

## 接入架构

```mermaid
graph LR
    Browser["浏览器"] -->|/api/v1/**| BFF["BFF API 层"]
    BFF -->|Directus SDK<br/>Static Token| Directus["Directus CMS"]
    Directus --> DB["数据库"]
    Directus --> Storage["文件存储"]
```

### 关键设计决策

1. **BFF 代理模式**：前端永远不直接请求 Directus，所有数据访问通过 `/api/v1/**` 代理
2. **Static Token 鉴权**：服务端使用 `DIRECTUS_STATIC_TOKEN` 访问 Directus，具有全集合读写权限
3. **用户认证分离**：用户登录/注销通过 Directus 用户系统实现，但 Token 由站内 Cookie 管理
4. **资源代理**：Directus 文件通过 `/api/v1/public/assets/:id` 代理访问

## SDK 客户端封装

> 源文件：`src/server/directus/client.ts`

### 客户端创建

```typescript
import { createDirectus, rest, staticToken } from "@directus/sdk";

const client = createDirectus<DirectusSchema>(DIRECTUS_URL)
  .with(staticToken(DIRECTUS_STATIC_TOKEN))
  .with(rest());
```

### 通用 CRUD 方法

`getDirectusClient()` 是私有函数，不导出。

| 方法 | 说明 |
| ---- | ---- |
| `readMany(collection, query?)` | 批量读取（支持分页、排序、过滤）；`directus_users` 自动走 `readUsers`，`directus_files` 自动走 `readFiles` |
| `readOneById(collection, id, query?)` | 按 ID 读取单条，未找到返回 `null` |
| `countItems(collection, filter?)` | 计数 |
| `createOne(collection, payload)` | 创建单条（仅 `app_*` 集合，系统集合抛异常） |
| `updateOne(collection, id, payload)` | 更新单条（仅 `app_*` 集合，系统集合抛异常） |
| `deleteOne(collection, id)` | 删除单条（仅 `app_*` 集合，系统集合抛异常） |
| `updateManyItemsByFilter({ collection, filter, data })` | 按条件批量更新 |

### 用户管理方法

直接操作 Directus 系统集合 `directus_users`：

| 方法 | 说明 |
| ---- | ---- |
| `createDirectusUser(payload)` | 创建 Directus 用户，返回 `{ id }` |
| `updateDirectusUser(id, payload)` | 更新 Directus 用户，返回 `{ id }` |
| `deleteDirectusUser(id)` | 删除 Directus 用户 |
| `listDirectusUsers(params?)` | 批量读取用户列表（支持 `limit`/`offset`/`search`），返回 `AppUser[]` |

### 文件管理方法

| 方法 | 说明 |
| ---- | ---- |
| `uploadDirectusFile({ file, title?, folder? })` | 上传文件到 Directus，返回 `{ id, title?, filename_download? }` |
| `updateDirectusFileMetadata(id, payload)` | 更新文件元数据（title/description/folder 等） |
| `deleteDirectusFile(fileId)` | 删除 Directus 文件（失败仅警告不抛异常） |
| `readDirectusAssetResponse({ fileId, query? })` | 读取 Directus 文件资源，返回 `Response` 对象 |

## Schema 类型映射

> 源文件：`src/server/directus/schema.ts`

```typescript
export type DirectusSchema = {
  app_user_profiles: AppProfile[];
  app_user_permissions: AppPermissions[];
  app_articles: AppArticle[];
  app_article_comments: AppArticleComment[];
  app_article_likes: AppArticleLike[];
  app_diaries: AppDiary[];
  app_diary_images: AppDiaryImage[];
  app_diary_comments: AppDiaryComment[];
  app_diary_likes: AppDiaryLike[];
  app_albums: AppAlbum[];
  app_album_photos: AppAlbumPhoto[];
  app_friends: AppFriend[];
  app_user_blocks: AppUserBlock[];
  app_user_registration_requests: AppUserRegistrationRequest[];
  app_site_settings: AppSiteSettings[];
  directus_users: AppUser[];
  directus_files: AppFile[];
};
```

共 19 个集合映射，其中 17 个为 `app_*` 业务集合，2 个为 Directus 系统集合扩展。

## 集合命名规范

所有业务集合统一使用 `app_` 前缀，避免与 Directus 系统集合冲突：

- `app_user_profiles` 而非 `user_profiles`
- `app_articles` 而非 `articles` / `posts`

## 公共字段约定

所有业务集合包含以下标准字段：

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `id` | `string` (UUID) | 主键 |
| `status` | `AppStatus` | 状态：`draft` / `published` / `archived` |
| `sort` | `number \| null` | 排序权重 |
| `user_created` | `string \| null` | 创建者 ID |
| `date_created` | `string \| null` | 创建时间 |
| `user_updated` | `string \| null` | 更新者 ID |
| `date_updated` | `string \| null` | 更新时间 |

## 安全守卫

`client.ts` 中的 `assertNonSystemCollection()` 是私有函数，在 `createOne`/`updateOne`/`deleteOne` 内部调用，确保这三个通用写入方法不会意外操作 Directus 系统集合（如 `directus_users`、`directus_files` 等），防止权限逃逸。系统集合的写操作必须使用专用方法（如 `createDirectusUser`、`uploadDirectusFile` 等）。

## SDK 使用指南

CiaLli 前端和服务端通过 `@directus/sdk`（v21.1）与 Directus 通信。

### 创建客户端

```typescript
import { createDirectus, rest, staticToken } from "@directus/sdk";
import type { DirectusSchema } from "./schema";

// 服务端 Static Token 客户端
const client = createDirectus<DirectusSchema>(DIRECTUS_URL)
  .with(staticToken(DIRECTUS_STATIC_TOKEN))
  .with(rest());
```

### 常用请求方法

```typescript
import { readItems, readItem, createItem, updateItem, deleteItem } from "@directus/sdk";

// 读取列表
const items = await client.request(
  readItems("app_articles", {
    filter: { status: { _eq: "published" } },
    sort: ["-date_created"],
    fields: ["id", "title", "body_markdown"],
    limit: 10,
  })
);

// 读取单条
const item = await client.request(readItem("app_articles", id));

// 创建
const newItem = await client.request(createItem("app_articles", data));

// 更新
await client.request(updateItem("app_articles", id, data));

// 删除
await client.request(deleteItem("app_articles", id));
```

### 查询参数

| 参数 | 说明 | 示例 |
| ---- | ---- | ---- |
| `fields` | 返回字段 | `["id", "title", "user_created.*"]` |
| `filter` | 过滤条件 | `{ status: { _eq: "published" } }` |
| `sort` | 排序 | `["-date_created"]`（降序） |
| `limit` | 限制数量 | `10` |
| `page` | 分页 | `1` |
| `search` | 全文搜索 | `"keyword"` |

### 嵌套读取

```typescript
const articles = await client.request(
  readItems("app_articles", {
    fields: [
      "id",
      "title",
      // 展开关联的用户信息
      "user_created.id",
      "user_created.first_name",
      "user_created.avatar",
      // 展开关联的评论
      "comments.id",
      "comments.content",
    ],
  })
);
```

### 错误处理

```typescript
import { isDirectusError } from "@directus/sdk";

try {
  const result = await client.request(readItems("app_articles"));
} catch (error) {
  if (isDirectusError(error)) {
    // Directus API 返回的错误
    console.error("API Error:", error.errors);
  } else {
    // 其他错误（网络、解析等）
    console.error("Unknown Error:", error);
  }
}
```

### 自定义端点

```typescript
import { customEndpoint } from "@directus/sdk";

const result = await client.request(
  customEndpoint<{ message: string }>({
    path: "/custom/endpoint",
    method: "GET",
  })
);
```

## 更多信息

- 完整数据模型：[Data Model](Data-Model)
- 认证集成：[Auth and Permissions](Auth-and-Permissions)
- Directus SDK 官方文档：<https://docs.directus.io/guides/sdk/getting-started.html>
