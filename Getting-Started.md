# Getting Started

## 前提

- Node.js 22
- `pnpm`
- 可访问的 Directus 实例

## 安装

```bash
pnpm install
```

## 必需环境变量

- `DIRECTUS_URL`
- `DIRECTUS_STATIC_TOKEN`
- `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 开发命令

| 命令 | 说明 |
| ---- | ---- |
| `pnpm dev` | 启动开发环境 |
| `pnpm check` | Astro / i18n / desktop-only 检查 |
| `pnpm lint` | ESLint |
| `pnpm test` | Vitest |
| `pnpm build` | 构建 |
| `pnpm format` | Prettier |
| `pnpm font:build` | 重建字体资产 |

## Directus 当前口径

仓库假定 Directus 已完成以下配置：

- 原生角色：`Member`、`Site Admin`
- 原生策略：`Member`、`Publish Articles`、`Comment Articles`、`Manage Diaries`、`Comment Diaries`、`Manage Albums`、`Upload Files`、`Site Admin`
- 文件自定义字段：`app_owner_user_id`、`app_visibility`
- 注册申请字段：`pending_user_id`

## 运行时要点

- 登录后业务请求使用当前用户 token 访问 Directus
- 公开请求依赖 Public policy
- 静态 Token 只用于 service access，不再代替普通用户权限
