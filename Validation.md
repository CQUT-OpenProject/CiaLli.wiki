# Validation

## 概述

CiaLli 使用 [Zod](https://zod.dev/) 进行请求入参校验。所有写接口（POST/PATCH/DELETE）必须定义 Zod Schema，禁止手写校验逻辑。

## 目录结构

```text
src/server/api/
├── validate.ts            # 校验基础设施（validateBody / validateQuery）
└── schemas/               # Zod Schema 定义（按领域拆分）
    ├── index.ts            # 统一 re-export
    ├── common.ts           # 分页、枚举、可见性、社交链接等通用 Schema
    ├── article.ts          # 文章 CRUD Schema
    ├── diary.ts            # 日记 CRUD Schema
    ├── album.ts            # 相册/照片 CRUD Schema
    ├── comment.ts          # 评论 Schema
    ├── profile.ts          # 个人资料/隐私 Schema
    └── admin.ts            # 管理员操作 Schema
```

## 核心 API

### `validateBody<T>(schema, data): T`

解析并校验请求体。校验失败时自动抛出 `AppError(400, "VALIDATION_ERROR")`。

```typescript
import { validateBody } from "@/server/api/validate";
import { CreateArticleSchema } from "@/server/api/schemas";

const body = await parseJsonBody(context.request);
const input = validateBody(CreateArticleSchema, body);
// input 已通过完整类型校验，可直接使用
```

### `validateQuery<T>(schema, params): T`

校验查询参数（URLSearchParams → 对象 → Zod 校验）。

```typescript
import { validateQuery } from "@/server/api/validate";
import { PaginationSchema } from "@/server/api/schemas";

const query = validateQuery(PaginationSchema, context.url.searchParams);
// query.page: number, query.limit: number
```

## 错误响应格式

校验失败返回统一格式：

```json
{
  "ok": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "title: 必填; status: 值必须为 draft, published, archived 之一"
  }
}
```

## 通用 Schema（`common.ts`）

| Schema | 说明 |
| ----- | ----- |
| `AppStatusSchema` | `z.enum(["draft", "published", "archived"])` |
| `CommentStatusSchema` | `z.enum(["published", "hidden", "archived"])` |
| `WatchStatusSchema` | `z.enum(["watching", "completed", "planned", "onhold", "dropped"])` |
| `AlbumLayoutSchema` | `z.enum(["grid", "masonry"])` |
| `PaginationSchema` | `{ page: number, limit: number }`，支持 coerce |
| `VisibilityPatchSchema` | `{ status?, is_public?, show_on_profile? }`（通用可见性补丁；`app_albums` 仅接收 `is_public`，`status` 由后端自动派生：`true -> published`、`false -> private`） |
| `SocialLinkSchema` | `{ platform, url, enabled }` |
| `TagsSchema` | `string[]`，最多 20 项，每项最长 50 字符 |

## 编写新 Schema 的规范

1. **按领域放置** — 新 Schema 放入对应领域文件（如 `schemas/article.ts`），新领域则创建新文件
2. **从 `index.ts` re-export** — 确保外部统一通过 `@/server/api/schemas` 导入
3. **复用通用定义** — 枚举、标签、分页等从 `common.ts` 导入，避免重复定义
4. **命名约定** — `Create<Entity>Schema`、`Update<Entity>Schema`、`<Entity>QuerySchema`
5. **可选字段** — 更新操作使用 `.partial()` 或逐字段 `.optional()`
6. **默认值** — 通过 `.default()` 提供，避免在 Handler 中硬编码
7. **导入方式** — 使用 `import * as z from "zod"` (Zod 4)

## 文章草稿的校验口径

当前文章相关 Schema 分三类：

1. `CreateArticleSchema`
   - 面向直接创建已发布文章
   - 要求标题与正文完整
2. `UpdateArticleSchema`
   - 面向已存在文章的通用更新
   - 允许 `status` 在 `draft / published / archived` 间转换
   - 进入 `published` 时由 Handler 再做完整性校验
3. `UpsertWorkingDraftSchema`
   - 面向 `/api/v1/me/articles/working-draft`
   - 允许 `title` / `body_markdown` 为空
   - 仅保存 `draft`，不负责发布

说明：

- “校验放宽”只发生在工作草稿保存链路
- 对外公开内容的严格约束仍然保留在发布链路
