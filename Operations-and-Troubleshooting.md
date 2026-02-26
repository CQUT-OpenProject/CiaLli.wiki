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

### 字体资产构建

```bash
pnpm font:build
```

该命令执行 `scripts/build-font-assets.js`，读取 `scripts/font-build.config.js` 中的字体配置，提取字符子集并生成 `src/generated/font-manifest.ts`。`pnpm dev`、`pnpm build`、`pnpm check` 均会自动先执行此步骤；仅在手动修改字体配置或需单独重建字体映射时才需要手动运行。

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

### 3.5. 站点设置拉取失败（配置回退到默认值）

**症状**：站点标题、导航、公告等运行时配置显示为默认值，但 Directus 中数据正常。

**机制**：`src/server/site-settings/service.ts` 拉取 `app_site_settings` 时，若请求失败会自动重试一次（共 2 次尝试）；两次均失败后回退到 `defaultSiteSettings`，不缓存失败结果（下一个请求将重新尝试拉取）。

**排查**：
1. 检查 Directus 是否可访问（`DIRECTUS_URL` 环境变量与网络连通性）。
2. 查看服务端日志，搜索 `site-settings` 或 `getResolvedSiteSettings` 关键词，确认是否有持续报错。
3. 确认 `app_site_settings` 集合中有 `status=published` 的记录。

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
- **错误处理策略**：仅 401/403（鉴权错误）会清除会话 Cookie；网络错误或 5xx 系统错误不清除 Cookie，保留现有会话以防止因后端临时故障误登出用户。

### 结构化日志

- 文件：`src/server/api/logger.ts`
- API 日志包含：`requestId`、`method`、`path`、`status`、`latency`。
- `requestId` 会回传为 `X-Request-ID`。

## 安全事项

- 写请求安全链路：同源校验 + CSRF + 限流。
- Markdown 输出必须经 `sanitizeMarkdownHtml()`。
- 密码保护内容使用 `CL2:` 密文格式（浏览器端解密）。
