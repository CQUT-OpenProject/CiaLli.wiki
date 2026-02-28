# Operations and Troubleshooting

## 运维脚本

### 内容导出

```bash
node scripts/export-directus-content.js
```

### 搜索引擎推送

```bash
node scripts/indexnow-submit.js
```

### 字体资产构建

```bash
pnpm font:build
```

该命令执行 `scripts/build-font-assets.js`，根据 `scripts/font-build.config.js` 生成：

- `public/assets/font/*.woff2`
- `public/assets/font/generated-fonts.css`
- `public/assets/font/manifest.json`
- 运行时清单模块 `src/generated/font-manifest.ts`

`pnpm dev`、`pnpm build`、`pnpm check` 会自动先执行此步骤。

## 常见问题

### 1. 环境变量缺失

症状：服务端报错或 API 500。

处理：确认 `DIRECTUS_URL`、`DIRECTUS_STATIC_TOKEN`、`BANGUMI_TOKEN_ENCRYPTION_KEY` 已设置。

### 2. 登录相关问题

- 401/403：检查 Directus 用户状态与 `app_user_permissions`。
- 429：触发限流，等待窗口或清理限流状态。
- CSRF：确认请求带 `Origin` 与 `x-csrf-token`。

### 3. CSRF token 获取失败

排查顺序：

1. 请求 `GET /api/auth/csrf` 是否返回 `{ ok: true, token }`。
2. 浏览器是否收到并保留 `cialli_csrf` Cookie。
3. 页面 `<meta name="cialli-csrf-token">` 是否写入 token。
4. 写请求 header 是否携带 `x-csrf-token`。

### 4. 页面无数据

- 检查 Directus 可访问性与静态 Token 权限。
- 检查目标集合是否有符合公开条件的数据。

### 5. 首页 Feed 不刷新或滞后

排查：

1. 检查 `/api/v1/public/home-feed` 返回是否有更新。
2. 检查内容变更链路是否触发 `home-feed` 缓存域失效。
3. 检查缓存后端（Upstash/内存）可用性。

### 6. 上传失败

按顺序排查：权限 -> `purpose/size` -> 魔数校验 -> 尺寸校验与图片清洗。

### 7. 图片 403 或无法显示

确保前端使用 `/api/v1/public/assets/:id` 或 `buildDirectusAssetUrl()`，不要直连 Directus 私有资源 URL。

### 8. Markdown 渲染异常

检查：

- `src/server/markdown/pipeline.ts`
- `src/server/markdown/render.ts`
- `src/server/markdown/sanitize.ts`

## 性能与可观测性

### 作者缓存

- 文件：`src/server/api/v1/shared/author-cache.ts`

### 交互聚合缓存

- 文件：`src/server/api/v1/shared/article-interaction.ts`
- 用于文章详情点赞/评论计数与访问者点赞态聚合。

### Token 刷新并发控制

- 文件：`src/server/auth/session.ts`
- 401/403 清理 Cookie；网络错误或 5xx 不清 Cookie。

### 结构化日志

- 文件：`src/server/api/logger.ts`
- API 日志包含：`requestId`、`method`、`path`、`status`、`latency`。

## 安全事项

- 写请求安全链路：同源校验 + CSRF + 限流。
- Markdown 输出必须经 `sanitizeMarkdownHtml()`。
- 密码保护内容使用 `CL2:` 密文格式（浏览器端解密）。
