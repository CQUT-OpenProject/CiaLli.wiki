# Deployment

## 环境变量

部署前至少配置：

1. `DIRECTUS_URL`
2. `DIRECTUS_STATIC_TOKEN`
3. `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 当前 Directus 前置要求

实例中必须存在：

- `Member` 角色
- `Site Admin` 角色
- Public policy
- `Member`
- `Publish Articles`
- `Comment Articles`
- `Manage Diaries`
- `Comment Diaries`
- `Manage Albums`
- `Upload Files`
- `Site Admin`

并确保 `directus_files` 上存在：

- `app_owner_user_id`
- `app_visibility`

## 构建

```bash
pnpm check
pnpm lint
pnpm test
pnpm build
pnpm format
```

## Vercel 区域

当前仓库通过 `vercel.json` 固定：

```json
{
  "regions": ["hkg1"]
}
```

目的：

1. 让 Vercel Serverless 运行位置尽量靠近 `DIRECTUS_URL`
2. 降低跨区 RTT 对 `fetch failed`、连接超时和瞬时尖峰的放大效应

调整规则：

- 如果 Directus 部署区域发生变化，需要同步评估并更新 `regions`
- 不要把 Vercel region 视为“性能优化项”；对当前架构来说，它是连接稳定性的基础配置

## 部署后核对

1. 匿名访问公开页能正常加载封面与正文图片
2. 登录后编辑私有内容时能正常加载 `/api/v1/assets/:id`
3. 普通成员无法访问 `/api/v1/admin/**`
4. `Site Admin` 可以访问后台但不是 Directus `Administrator`
5. 注册提交后能生成待激活 Directus 用户

## 常见错误

### `DIRECTUS_URL` / `DIRECTUS_STATIC_TOKEN` 缺失

症状：中间件或 API 初始化阶段直接报错。

处理：检查平台环境变量与 `.env`。

### 公开图片 403

处理：

1. 检查页面是否误用了 `/api/v1/assets/:id`
2. 检查 `directus_files.app_visibility`
3. 检查对应内容是否在公开创建 / 更新时完成了可见性同步

### Vercel 间歇性 500 / `fetch failed`

症状：

- Vercel 日志出现 `[directus/client] ... 失败: fetch failed`
- 常见于 `app_site_settings`、首页 Feed、归档派生数据等首批上游读取

处理：

1. 先看服务端日志里的 `scope`、`targetHost`、`timeoutMs`
2. 再看是否带有 `causeMessage` / `causeCode`
3. 核对 Vercel `regions` 与 Directus 实际部署地是否接近
4. 若问题集中在缓存过期窗口，优先检查站点设置与首页 Feed 是否正处于缓存 miss 重建阶段

### 管理员变成最后一个系统管理员

Directus 不允许把系统最后一个 `Administrator` 降级。站点管理与平台管理要分开维护：

- `Site Admin` 由站点后台管理
- `Administrator` 由 Directus 平台后台维护
