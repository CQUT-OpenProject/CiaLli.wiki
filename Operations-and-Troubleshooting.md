# Operations and Troubleshooting

## 运维脚本

### 内容导出

```bash
node scripts/export-directus-content.js
```

环境变量：

- `DIRECTUS_EXPORT_INCLUDE_DRAFTS`
- `DIRECTUS_EXPORT_CLEAN`

### 搜索引擎推送

```bash
node scripts/indexnow-submit.js
```

依赖变量：`INDEXNOW_KEY`、`INDEXNOW_HOST`。

### 字体压缩

```bash
node scripts/compress-fonts.js
```

该脚本会在 `pnpm build` 中自动执行。

## 常见问题

### 1. 环境变量缺失

症状：服务端报错或 API 500。

处理：确认 `DIRECTUS_URL`、`DIRECTUS_STATIC_TOKEN`、`BANGUMI_TOKEN_ENCRYPTION_KEY` 已设置，校验逻辑在 `src/server/env/required.ts`。

### 2. 登录相关问题

- 401/403：检查 Directus 用户状态与 `app_user_permissions`。
- 429：触发限流，等待窗口或清理限流状态。
- CSRF：确认请求带 `Origin` 与 `x-csrf-token`。

### 3. 页面无数据

- 检查 Directus 可访问性。
- 检查静态 Token 权限。
- 检查目标集合是否有符合公开条件的数据。

### 4. 上传失败

按顺序排查：

1. 权限（`can_upload_files`）
2. `purpose` 与大小限制
3. 魔数校验（`file-validation.ts`）
4. 尺寸校验与图片清洗（`image-sanitize.ts`）

### 5. 图片 403 或无法显示

确保前端使用 `/api/v1/public/assets/:id` 或 `buildDirectusAssetUrl()`，不要直连 Directus 私有资源 URL。

### 6. Markdown 渲染异常

检查：

- `src/server/markdown/pipeline.ts` 插件链
- `src/server/markdown/render.ts` 入口
- `src/server/markdown/sanitize.ts` 白名单
- 客户端 runtime：`code-copy.ts`、`mermaid-runtime.ts`、`github-card-runtime.ts`

## 性能与可观测性

### 作者缓存

- 文件：`src/server/api/v1/shared/author-cache.ts`
- 用于公开接口作者信息聚合。

### Token 刷新并发控制

- 文件：`src/server/auth/session.ts`
- 通过刷新任务复用减少并发刷新冲突。

### 结构化日志

- 文件：`src/server/api/logger.ts`
- API 日志包含：`requestId`、`method`、`path`、`status`、`latency`。
- `requestId` 会回传为 `X-Request-ID`。

## 安全事项

- 写请求安全链路：同源校验 + CSRF + 限流。
- Markdown 输出必须经 `sanitizeMarkdownHtml()`。
- 密码保护内容使用 `CL2:` 密文格式（浏览器端解密）。
