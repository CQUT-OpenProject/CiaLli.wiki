# Configuration

CiaLli 配置分三层：环境变量、系统配置（编译时）、站点设置（运行时）。

## 1. 环境变量

校验入口：`src/server/env/required.ts`

### 必需变量

| 变量 | 说明 |
| ----- | ----- |
| `DIRECTUS_URL` | Directus 实例地址 |
| `DIRECTUS_STATIC_TOKEN` | 服务端静态 Token |
| `BANGUMI_TOKEN_ENCRYPTION_KEY` | Bangumi AccessToken 加解密密钥（base64 32-byte） |

### 生产推荐变量

| 变量 | 说明 |
| ----- | ----- |
| `KV_REST_API_URL` | Upstash Redis URL（限流/缓存） |
| `KV_REST_API_TOKEN` | Upstash Redis Token |

### 可选变量

| 变量 | 说明 |
| ----- | ----- |
| `PUBLIC_ASSET_BASE_URL` | 公共资源基地址（启用后走外链资源 URL） |
| `UMAMI_API_KEY` | Umami API Key |
| `INDEXNOW_KEY` | IndexNow key |
| `INDEXNOW_HOST` | IndexNow host |
| `DIRECTUS_EXPORT_INCLUDE_DRAFTS` | 导出脚本包含草稿 |
| `DIRECTUS_EXPORT_CLEAN` | 导出前清理历史导出 |

## 2. 系统配置（编译时）

定义位置：`src/config.ts`

### `systemSiteConfig`

主要字段：

- `siteURL`
- `lang`
- `themeColor`
- `font`
- `pageScaling`
- `permalink`
- `expressiveCode`

修改后需重新构建生效。

说明：

- `pnpm build` 实际执行 `pnpm font:build && astro build`（先生成字体资产，再进行 Astro 构建）。
- 番剧数据在运行时由服务端调用 Bangumi API 聚合获取（见 `src/server/bangumi/service.ts`）。

## 3. 站点设置（运行时）

- 默认值：`src/config.ts` 中 `defaultSiteSettings`
- 持久化：`app_site_settings.settings`
- 解析服务：`src/server/site-settings/service.ts`

当 Directus 无可用设置时，回退到 `defaultSiteSettings`。

### 设置结构（`SiteSettingsPayload`）

类型定义：`src/types/site-settings.ts`

- `site`: 标题、副标题、关键词、起始日期、favicon
- `auth`: `register_enabled`
- `navbarTitle`: 标题模式/文本/图标/logo
- `wallpaperMode`: 默认壁纸模式
- `banner`: 横幅图、轮播、波浪、文案
- `toc`: TOC 开关与模式
- `navBar`: 导航菜单（支持 children）
- `profile`: 侧边栏头像与名称
- `license`: 许可信息
- `announcement`: 公告
- `musicPlayer`: 播放器（仅 Meting）
- `sakura`: 樱花效果
- `umami`: Umami 配置
- `analytics`: GTM/Clarity

### `musicPlayer` 字段

- `enable`: 是否启用播放器
- `meting_api`: Meting API 地址模板
- `id`: 播放列表 ID
- `server`: 音乐平台（如 `netease`）
- `type`: 资源类型（如 `playlist`）
- `marqueeSpeed`: 歌名滚动速度

说明：

- `musicPlayer` 使用 `meting_api + id + server + type` 描述播放源。
- 站点资源默认放在 `public/assets/*`，播放器信息由站点设置驱动。

## 4. 资源 URL 相关配置

`src/server/directus-auth.ts`：

- `buildDirectusAssetUrl(fileId)`：默认走 `/api/v1/public/assets/:id`
- `buildPublicAssetUrl(fileId)`：若设置 `PUBLIC_ASSET_BASE_URL` 则拼外链 URL

## 5. 配置加载流程

```mermaid
graph TD
    A[Request] --> B[middleware.ts]
    B --> C[assertRequiredEnv]
    C --> D[getResolvedSiteSettings]
    D --> E{Directus 有 app_site_settings?}
    E -->|是| F[使用数据库 settings]
    E -->|否| G[使用 defaultSiteSettings]
    F --> H[注入 context.locals.siteSettings]
    G --> H
```

## 6. 常见注意事项

- 生产环境若未配置 Upstash，限流与缓存可能退化或报错。
- `DIRECTUS_URL` 与 `DIRECTUS_STATIC_TOKEN` 缺失会在中间件阶段直接失败。
- 站点配置文档口径以 `src/config.ts` 与 `src/types/site-settings.ts` 为准。
- 页面静态资源与站点默认素材统一位于 `public/` 与 `public/assets/`。
