# Glossary

## 架构术语

| 术语 | 说明 |
| ----- | ----- |
| BFF | Backend For Frontend，站内 API 层（`/api/v1/**`） |
| Domain Layer | 领域层（Rules/Repository/Service） |
| Static Token | 服务端访问 Directus 的静态令牌 |
| AppAccess | 认证后拼装的访问上下文（用户、档案、权限） |

## 认证与安全

| 术语 | 说明 |
| ----- | ----- |
| `cialli_directus_access` | Access Token Cookie |
| `cialli_directus_refresh` | Refresh Token Cookie |
| `cialli_csrf` | CSRF Cookie（双提交方案） |
| Same Origin | 写请求 `Origin` 必须与站点源一致 |
| Rate Limit | 按分类限流：`auth/write/upload/comment/admin-write` |

## Directus 与数据

| 术语 | 说明 |
| ----- | ----- |
| `app_*` 集合 | 业务集合统一前缀 |
| `directus_users` | Directus 系统用户集合 |
| `directus_files` | Directus 系统文件集合 |
| `short_id` | `CL` + 10 位 base62 的短标识 |
| `praviate` | 日记公开开关字段（历史命名，`true` 表示公开） |

## 路由术语

| 术语 | 说明 |
| ----- | ----- |
| 用户主页模块 | `home`、`bangumi`、`diary`、`albums` |
| 预览端点 | `/api/v1/me/articles/preview`、`/api/v1/me/diaries/preview` |
| 点赞端点 | `/api/v1/me/article-likes`、`/api/v1/me/diary-likes`（GET/POST） |

## Markdown 与内容

| 术语 | 说明 |
| ----- | ----- |
| 渲染入口 | `renderMarkdown()` |
| 安全净化 | `sanitizeMarkdownHtml()` |
| `CL2:` | 密码保护内容的密文版本前缀 |

## 运维术语

| 术语 | 说明 |
| ----- | ----- |
| IndexNow | 搜索引擎主动推送协议 |
| Upstash | 生产环境限流/缓存后端 |
| `X-Request-ID` | 请求追踪头，用于日志关联 |
