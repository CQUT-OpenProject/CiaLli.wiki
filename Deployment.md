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

1. **build-font-assets.js**：读取 `font-build.config.js` 配置，提取页面所用字符子集并生成 `src/generated/font-manifest.ts`，供后续构建使用。
2. **astro build**：Astro 静态生成 + Serverless Functions 打包，构建时依赖 `font-manifest.ts` 中的字体映射。

## Vercel（默认）

项目已启用 `@astrojs/vercel` adapter。

建议配置：

- Framework: Astro
- Install Command: `pnpm install`
- Build Command: `pnpm build`
- Output Directory: `dist`
- Node.js: 22+

`vercel.json` 主要配置：

- `cleanUrls: true`：自动去除 URL 中的 `.html` 后缀。
- **安全响应头**：`X-Content-Type-Options`、`X-Frame-Options`、`X-XSS-Protection`、`Referrer-Policy`、`Permissions-Policy`，适用于所有路由。
- **静态资源长期缓存**：`/_astro/*`、`/fonts/*` 等路径设置 `Cache-Control: public, max-age=31536000, immutable`，利用内容哈希保证缓存安全。

## 其他平台

- Netlify：需切换 adapter 到 `@astrojs/netlify`。
- Cloudflare Pages：需切换 adapter 到 `@astrojs/cloudflare`。
- 自托管静态资源：可使用 `dist/`，但 `/api/*` 需要对应运行时支持。

## CI/CD

源文件：`.github/workflows/CI.yml`

### 触发条件

- push 到 `master`
- pull request 到 `master`
- `workflow_dispatch`

### 流程

```text
pnpm install --frozen-lockfile
pnpm check && pnpm lint && pnpm build
pnpm exec prettier --check .
```

运行环境：`ubuntu-latest` + Node 22 + pnpm 10.22.0。

## Dependabot

源文件：`.github/dependabot.yml`

- 生态：npm
- 频率：monthly
- 分组：patch-updates、minor-updates
- major：忽略

## 故障排查

### 缺少必需环境变量

症状：启动或请求时报 `DIRECTUS_URL` / `DIRECTUS_STATIC_TOKEN` / `BANGUMI_TOKEN_ENCRYPTION_KEY` 缺失。

处理：检查部署平台环境变量配置与拼写。

### 页面无数据

1. 验证 `DIRECTUS_URL` 可访问。
2. 验证 `DIRECTUS_STATIC_TOKEN` 权限。
3. 验证目标集合存在已发布数据。

### 登录后 401/403

1. 检查 Directus 用户状态（`active`）。
2. 检查 `app_user_permissions` 功能开关。
3. 检查代理是否转发 Cookie。

## 部署检查清单

- [ ] `DIRECTUS_URL`、`DIRECTUS_STATIC_TOKEN`、`BANGUMI_TOKEN_ENCRYPTION_KEY` 已设置
- [ ] 生产限流所需 Upstash 变量已设置
- [ ] `app_site_settings` 已有可用设置
- [ ] `siteURL` 已同步到 Astro 与系统配置
- [ ] `pnpm check && pnpm lint && pnpm build` 通过
- [ ] 安全头部配置符合目标环境
