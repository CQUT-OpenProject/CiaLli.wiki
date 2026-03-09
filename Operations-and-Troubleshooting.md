# Operations and Troubleshooting

## 常见启动问题

症状：启动或请求阶段直接失败。

优先检查：

1. `DIRECTUS_URL`
2. `DIRECTUS_STATIC_TOKEN`
3. `BANGUMI_TOKEN_ENCRYPTION_KEY`

## 登录后 401 / 403

排查顺序：

1. Directus 用户 `status` 是否为 `active`
2. 用户 `role` 是否正确
3. 用户是否绑定了所需 capability policy
4. BFF 是否在正确的 `public/user/service` access 上下文内执行

## 图片无法加载

当前文件访问分两种：

- 公开：`/api/v1/public/assets/:id`
- 登录态：`/api/v1/assets/:id`

若图片打不开，优先检查：

1. 页面是否用了错误的资源 URL
2. `directus_files.app_visibility` 是否与内容公开性一致
3. `directus_files.app_owner_user_id` 是否被正确写入
4. 对应内容是否在创建 / 更新时同步了文件公开性
5. 若是更新或删除后的残留/误删问题，检查正文、评论或站点设置里是否仍保留项目生成的资源 URL 引用

快速判断：

- 匿名请求 Directus `/assets/:id`
  - `200` 代表资源公开
  - `403` 代表资源私有

补充说明：

- 当前文件回收器只识别 `/api/v1/public/assets/:id`、`/api/v1/assets/:id` 与 `PUBLIC_ASSET_BASE_URL` 对应外链。
- 文件删除前会先校验 `app_owner_user_id` / `uploaded_by`，不属于当前业务主体的候选文件不会被回收。

## 草稿卡片对外泄漏 / 卡片可见但详情 404

若出现“首页或归档能看到文章卡片，但点进详情页是 404”，优先检查：

1. 首页 Feed 公共候选池是否只查询 `published && is_public`
2. 归档页是否走了 viewer-aware 的文章过滤，而不是仅按 `is_public` 查文章
3. 是否错误保留了 `import.meta.env.PROD` 条件分支，导致列表口径和详情页口径不一致
4. 首页推荐缓存版本是否已升级，避免旧候选池把 draft 延续到新代码里

当前正确口径：

- guest / 非 owner：
  - 首页、归档、详情都不可见 draft
- owner：
  - 首页可见自己的 working draft，且固定置顶
  - 归档可见自己的 draft
  - 详情可通过 owner 回退查询访问

相关代码入口：

- 首页：`src/server/recommendation/home-feed.ts`
- 归档：`src/utils/content-utils.ts`
- 详情：`src/pages/posts/[id].astro`

## 草稿标题显示成后端 ID

若首页或归档把未命名草稿标题显示成 `article.id`，说明展示层回退逻辑没有单独识别 `draft`。

当前正确口径：

1. `title` 有值 → 显示 `title`
2. `status=draft` 且标题为空 → 前端展示为“新建文章”
3. 不回写数据库，不修改后端真实 `title`

相关代码入口：

- 归档/列表：`src/utils/content-utils.ts`
- 首页 Feed：`src/server/recommendation/home-feed-helpers.ts`

## 注册审批异常

当前注册流使用待激活 Directus 用户：

- 申请提交时创建 `draft` 用户
- `app_user_registration_requests.pending_user_id` 指向该用户
- 审批通过时激活并赋权
- 审批拒绝 / 取消时删除待激活用户

若审批异常，优先核对：

1. `pending_user_id` 是否存在
2. 对应 Directus 用户是否还在
3. 目标 role / policy 是否存在

## lint / check / build

标准门禁：

```bash
pnpm check
pnpm lint
pnpm test
pnpm build
pnpm format
```

## 字体相关

字体产物位于：

- `public/assets/font/*.woff2`
- `public/assets/font/generated-fonts.css`
- `public/assets/font/manifest.json`
- `src/generated/font-manifest.ts`

异常时先执行：

```bash
pnpm font:build
```
