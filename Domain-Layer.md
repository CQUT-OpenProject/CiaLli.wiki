# Domain Layer

## 概述

CiaLli 在 `src/server/domain/` 下试点 DDD（领域驱动设计）分层，将业务逻辑从 API Handler 中分离，使其可单元测试、可复用。

当前试点领域：**Article**（文章）、**User**（用户）。后续新领域（Diary、Album、Anime 等）按同模式扩展。

## 目录结构

```text
src/server/domain/
├── shared/
│   ├── visibility.ts              # 通用公开可见性判定
│   └── status.ts                  # 通用状态转换规则
├── article/
│   ├── article.types.ts           # 领域特有类型
│   ├── article.rules.ts           # 纯函数业务规则
│   ├── article.repository.ts      # Directus 数据访问封装
│   └── article.service.ts         # 业务编排
├── user/
│   ├── user.types.ts              # 领域特有类型
│   ├── user.rules.ts              # 纯函数业务规则
│   ├── user.repository.ts         # 数据访问封装
│   └── user.service.ts            # 业务编排
└── __tests__/
    ├── visibility.test.ts
    ├── status.test.ts
    ├── article.rules.test.ts
    ├── user.rules.test.ts
    ├── article.service.test.ts       # Service 层集成测试
    └── user.service.test.ts          # Service 层集成测试
```

## 三层职责

### Rules（纯函数，无 IO）

- **输入**：实体数据、上下文参数
- **输出**：布尔值、计算结果
- **禁止**：任何 `import` IO 模块（Directus SDK、fetch、fs 等）
- **可测试性**：100% 纯函数，直接 import 调用即可测试

示例：

```typescript
// article.rules.ts
export function isArticlePubliclyVisible(
  article: Pick<AppArticle, "status" | "is_public">,
): boolean {
  return isPubliclyVisible(article);
}

export function canTransitionArticleStatus(
  from: AppStatus, to: AppStatus,
): boolean {
  return isValidTransition(from, to);
}
```

### Repository（数据访问封装）

- **职责**：封装 Directus SDK 调用，提供领域语义化的查询/写入方法
- **缓存**：写入操作自动触发缓存失效（`cacheManager.invalidate` / `invalidateByDomain`）
- **约定**：
  - 查询方法返回实体或 `null`
  - 写入方法返回更新后的实体
  - 使用 `void` 前缀对缓存失效做 fire-and-forget

示例：

```typescript
// article.repository.ts
export async function findById(id: string): Promise<AppArticle | null> {
  return await readOneById("app_articles", id);
}

export async function update(id: string, payload: JsonObject): Promise<AppArticle> {
  const updated = await updateOne("app_articles", id, payload);
  void cacheManager.invalidateByDomain("article-list");
  void cacheManager.invalidate("article-detail", id);
  return updated;
}
```

### Service（业务编排）

- **职责**：协调 Rules + Repository + 副作用（文件清理、缓存等）
- **调用方**：API Handler
- **约定**：
  - 参数使用领域类型（`CreateArticleInput` 等），而非原始 JSON
  - 权限检查、状态校验等调用 Rules 层纯函数
  - 抛出 `AppError`（`badRequest`、`forbidden` 等）表示业务异常

示例：

```typescript
// article.service.ts
export async function updateArticle(
  articleId: string,
  input: UpdateArticleInput,
  userId: string,
  isAdmin: boolean,
): Promise<AppArticle> {
  const article = await articleRepo.findById(articleId);
  if (!article) throw badRequest("ARTICLE_NOT_FOUND", "文章不存在");
  if (!canUserModifyArticle(userId, article.author_id, isAdmin)) throw forbidden();

  if (input.status && input.status !== article.status) {
    if (!canTransitionArticleStatus(article.status, input.status)) {
      throw badRequest("INVALID_STATUS_TRANSITION", "...");
    }
  }

  return await articleRepo.update(articleId, payload);
}
```

## 数据流

```text
API Handler
  ├── 解析入参（Zod validateBody）
  ├── 鉴权（requireAccess / requireAdmin）
  ├── 调用 Domain Service ←──── 业务逻辑在此
  └── 格式化响应（ok / fail）

Domain Service
  ├── 调用 Rules（纯函数判定）
  ├── 调用 Repository（数据读写）
  └── 副作用（缓存失效、文件清理）

Domain Rules（纯函数，无 IO）
  └── 可见性、权限、状态转换等判定

Repository（Directus 数据访问）
  └── SDK 调用、查询构建、缓存失效
```

## 共享规则

### 可见性判定（`shared/visibility.ts`）

| 函数 | 说明 |
| ----- | ----- |
| `isPubliclyVisible(item)` | `status === "published" && is_public === true` |
| `isVisibleOnProfile(item, isOwnerViewing)` | 公开 + `show_on_profile === true`，owner 跳过检查（`app_albums` 不适用） |

### 状态转换（`shared/status.ts`）

| 转换 | 是否允许 |
| ----- | ----- |
| draft → published | 允许 |
| draft → archived | 允许 |
| published → draft | 允许（撤回） |
| published → archived | 允许 |
| archived → draft | 允许（恢复） |
| archived → published | **不允许**（需先恢复为 draft） |

## 测试

使用 vitest 运行测试：

```bash
pnpm test              # 运行所有测试
pnpm test:watch        # 监听模式
pnpm test:coverage     # 覆盖率报告
pnpm test:unit         # 仅纯函数单测（domain/shared/schemas/constants）
pnpm test:integration  # 仅集成测试（api handler）
```

### 测试目录

| 目录 | 说明 |
| ----- | ----- |
| `src/server/domain/__tests__/` | Rules 层纯函数 + Service 层集成测试 |
| `src/server/api/__tests__/` | API 工具函数（errors/response/validate/utils） |
| `src/server/api/v1/shared/__tests__/` | 共享工具（helpers/normalize/routing/parse/comments/file-cleanup） |
| `src/server/api/v1/__tests__/` | 路由分发测试 |
| `src/server/api/v1/me/__tests__/` | 文章 CRUD handler 集成测试 |
| `src/server/api/schemas/__tests__/` | Zod Schema 校验测试 |
| `src/server/auth/__tests__/` | 用户名工具测试 |
| `src/server/middleware/__tests__/` | 中间件测试 |
| `src/constants/__tests__/` | 常量与工具函数测试 |

### 测试工具库

位于 `src/__tests__/helpers/`，详见 [Testing](Testing)。

- **mock-data.ts** — 领域对象 mock 工厂（`mockProfile`、`mockArticle` 等）
- **mock-access.ts** — AppAccess mock 工厂（`createMemberAccess`、`createAdminAccess`）
- **mock-api-context.ts** — APIContext mock 工厂
- **assertions.ts** — 响应断言助手（`expectOk`、`expectFail`）

### 覆盖率

domain 层覆盖率阈值：80%（statements/branches/functions/lines）。

## 扩展新领域

添加新领域（如 Diary）的步骤：

1. 创建 `src/server/domain/<new-domain>/` 目录
2. 定义 `diary.types.ts`（`CreateDiaryInput` 等领域类型）
3. 提取 `diary.rules.ts`（从现有 Handler 中抽取纯函数规则）
4. 封装 `diary.repository.ts`（将 Directus 查询从 Handler 迁移至此）
5. 编排 `diary.service.ts`（协调 Rules + Repository + 副作用）
6. 在 `__tests__/` 下添加 `diary.rules.test.ts`
7. 重构 `me/diaries.ts` Handler 使用 Service 层
