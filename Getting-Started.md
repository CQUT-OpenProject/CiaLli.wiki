# Getting Started

## 前置要求

| 依赖 | 版本要求 | 说明 |
| ---- | -------- | ---- |
| Node.js | 22+ | CI 使用 Node 22 |
| pnpm | 10.22+ | 项目强制使用 pnpm（`preinstall` 钩子校验） |
| Directus | 最新稳定版 | 需独立部署或使用 Directus Cloud |

## 安装步骤

### 1. 克隆仓库

```bash
git clone https://github.com/<owner>/CiaLli.git
cd CiaLli
```

### 2. 安装依赖

```bash
pnpm install
```

> 项目通过 `preinstall` 脚本强制使用 pnpm。使用 npm 或 yarn 将被拒绝。

### 3. 配置环境变量

复制示例配置并填入实际值：

```bash
cp .env.example .env
```

**必需变量**：

```env
DIRECTUS_URL=https://your-directus-instance.com
DIRECTUS_STATIC_TOKEN=your-static-token
BANGUMI_TOKEN_ENCRYPTION_KEY=base64-32-byte-key
```

**登录限流（生产环境必需）**：

```env
KV_REST_API_URL=https://your-upstash-url
KV_REST_API_TOKEN=your-upstash-token
```

> 开发环境若未配置 Upstash，将自动回退到内存限流。

**可选变量**：

```env
UMAMI_API_KEY=your-umami-key
INDEXNOW_KEY=your-indexnow-key
INDEXNOW_HOST=your-domain.com
DIRECTUS_EXPORT_INCLUDE_DRAFTS=false
DIRECTUS_EXPORT_CLEAN=false
```

完整变量说明见 [Configuration](Configuration)。

### 4. 启动开发服务器

```bash
pnpm dev
```

默认访问地址：`http://localhost:4321`

### 5. Directus 配置

在 Directus 实例中需要：

1. 创建所有 `app_*` 业务集合（参见 [Data Model](Data-Model)）
2. 创建静态 Token 并授予对应集合的读写权限
3. 确保 `app_site_settings` 集合有至少一条 `status=published` 的记录

## 常用命令

| 命令 | 说明 |
| ---- | ---- |
| `pnpm font:build` | 构建字体资产（生成 `src/generated/font-manifest.ts`） |
| `pnpm dev` | 启动开发服务器（自动先执行 `font:build`） |
| `pnpm build` | 生产构建（自动先执行 `font:build`） |
| `pnpm check` | Astro 类型检查（自动先执行 `font:build`） |
| `pnpm lint` | ESLint 代码检查 |
| `pnpm format` | Prettier 格式化 |
| `pnpm check && pnpm lint && pnpm build && pnpm format` | 完整校验流程 |

## 构建流程

执行 `pnpm build` 时，实际按以下步骤运行：

```text
build-font-assets.js → astro build
```

1. **build-font-assets.js**：读取 `scripts/font-build.config.js` 中的字体配置，提取所需字符子集，生成 `src/generated/font-manifest.ts`（构建时字体映射文件）。
2. **astro build**：依赖 `font-manifest.ts` 中的字体数据进行静态生成与 Serverless Functions 打包。

## 项目路径别名

`tsconfig.json` 中定义了以下路径别名，可在导入时使用：

| 别名 | 映射 |
| ---- | ---- |
| `@/*` | `src/*` |
| `@components/*` | `src/components/*` |
| `@assets/*` | `src/assets/*` |
| `@constants/*` | `src/constants/*` |
| `@utils/*` | `src/utils/*` |
| `@i18n/*` | `src/i18n/*` |
| `@layouts/*` | `src/layouts/*` |

## 下一步

- [Configuration](Configuration) - 详细配置说明
- [Directus Overview](Directus-Overview) - 了解 Directus 集成方式
- [Architecture Overview](Architecture-Overview) - 理解系统架构
