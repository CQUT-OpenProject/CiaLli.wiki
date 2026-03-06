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

快速判断：

- 匿名请求 Directus `/assets/:id`
  - `200` 代表资源公开
  - `403` 代表资源私有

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
