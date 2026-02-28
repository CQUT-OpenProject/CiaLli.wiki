# Deployment

> 参考：`astro.config.mjs`、`vercel.json`、`.github/workflows/CI.yml`

## 部署前准备

1. 配置环境变量：`DIRECTUS_URL`、`DIRECTUS_STATIC_TOKEN`、`BANGUMI_TOKEN_ENCRYPTION_KEY`。
2. 生产建议配置：`KV_REST_API_URL`、`KV_REST_API_TOKEN`。
3. 确认 Directus 中业务集合可读写，且存在 `app_site_settings` 数据。
4. 更新站点地址：
   - `astro.config.mjs` 的 `site`
   - `src/config.ts` 的 `systemSiteConfig.siteURL`

## 构建命令

`pnpm build` 当前流程：

```text
node scripts/build-font-assets.js -> astro build
```

- 字体构建产物在 `public/assets/font/`（woff2、`generated-fonts.css`、`manifest.json`）。
- 运行时字体清单模块为 `src/generated/font-manifest.ts`（构建自动更新）。

## Vercel（默认）

项目已启用 `@astrojs/vercel` adapter。

建议配置：

- Framework: Astro
- Install Command: `pnpm install`
- Build Command: `pnpm build`
- Output Directory: `dist`
- Node.js: 22+

## CI/CD

源文件：`.github/workflows/CI.yml`

```text
pnpm install --frozen-lockfile
pnpm check && pnpm lint && pnpm build
pnpm exec prettier --check .
```

## 故障排查

### 缺少必需环境变量

症状：启动或请求时报 `DIRECTUS_URL` / `DIRECTUS_STATIC_TOKEN` / `BANGUMI_TOKEN_ENCRYPTION_KEY` 缺失。

### 页面无数据

1. 验证 `DIRECTUS_URL` 可访问。
2. 验证 `DIRECTUS_STATIC_TOKEN` 权限。
3. 验证目标集合存在已发布数据。

### 登录后 401/403

1. 检查 Directus 用户状态（`active`）。
2. 检查 `app_user_permissions` 功能开关。
3. 检查代理是否转发 Cookie。
