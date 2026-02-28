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

### 3. 配置环境变量

```bash
cp .env.example .env
```

必需变量：`DIRECTUS_URL`、`DIRECTUS_STATIC_TOKEN`、`BANGUMI_TOKEN_ENCRYPTION_KEY`。

### 4. 启动开发服务器

```bash
pnpm dev
```

默认访问：`http://localhost:4321`

## 常用命令

| 命令 | 说明 |
| ---- | ---- |
| `pnpm font:build` | 构建字体资产到 `public/assets/font` 并更新运行时清单 |
| `pnpm dev` | 启动开发服务器（自动先执行 `font:build`） |
| `pnpm build` | 生产构建（自动先执行 `font:build`） |
| `pnpm check` | Astro 类型检查（自动先执行 `font:build`） |
| `pnpm lint` | ESLint 代码检查 |
| `pnpm format` | Prettier 格式化 |
| `pnpm check && pnpm lint && pnpm build && pnpm format` | 完整校验流程 |

## 构建流程

执行 `pnpm build` 时，实际按以下步骤运行：

```text
build-font-assets.js -> astro build
```

1. `build-font-assets.js`：读取 `scripts/font-build.config.js`，生成 `public/assets/font/*`、`generated-fonts.css`、`manifest.json`，并更新 `src/generated/font-manifest.ts`。
2. `astro build`：执行静态构建与 Serverless API 打包。

## 路径别名

| 别名 | 映射 |
| ---- | ---- |
| `@/*` | `src/*` |
| `@components/*` | `src/components/*` |
| `@assets/*` | `src/assets/*` |
| `@constants/*` | `src/constants/*` |
| `@utils/*` | `src/utils/*` |
| `@i18n/*` | `src/i18n/*` |
| `@layouts/*` | `src/layouts/*` |
