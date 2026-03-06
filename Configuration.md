# Configuration

## 必需环境变量

| 变量 | 用途 |
| ---- | ---- |
| `DIRECTUS_URL` | Directus 地址 |
| `DIRECTUS_STATIC_TOKEN` | 服务端 service access token |
| `BANGUMI_TOKEN_ENCRYPTION_KEY` | Bangumi token 加解密 |

## 静态 Token 的职责

`DIRECTUS_STATIC_TOKEN` 现在只用于：

- Directus service access
- schema / role / policy 维护
- 少量后台编排任务

普通用户业务读写不再依赖静态 Token 放权。

## 资源 URL

- `buildPublicAssetUrl(fileId)`：
  公开资源 URL，默认走 `/api/v1/public/assets/:id`
- `buildDirectusAssetUrl(fileId)`：
  登录态资源 URL，默认走 `/api/v1/assets/:id`

不要把两者混用：

- 公开页面、公开头像、公开封面、公开正文图片使用 `buildPublicAssetUrl()`
- 编辑器、owner/private 视图使用 `buildDirectusAssetUrl()`

## 站点素材

站点内置静态文件仍位于：

- `public/`
- `public/assets/`
- `public/assets/font/`

这些与 Directus 文件代理是两套概念：

- `public/assets/*` 是仓库内静态素材
- `/api/v1/public/assets/:id` 与 `/api/v1/assets/:id` 是 Directus 文件代理

## 启动失败排查

若中间件阶段直接失败，优先检查：

1. `DIRECTUS_URL`
2. `DIRECTUS_STATIC_TOKEN`
3. `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 文件公开性

Directus 侧文件公开性依赖：

- `directus_files.app_owner_user_id`
- `directus_files.app_visibility`

内容类资源默认应为 `public`，仅显式私有场景才降为 `private`。
