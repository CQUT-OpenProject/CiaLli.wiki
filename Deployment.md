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

### 管理员变成最后一个系统管理员

Directus 不允许把系统最后一个 `Administrator` 降级。站点管理与平台管理要分开维护：

- `Site Admin` 由站点后台管理
- `Administrator` 由 Directus 平台后台维护
