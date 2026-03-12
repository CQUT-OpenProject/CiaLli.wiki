# Testing

## 概述

项目使用 Vitest，当前测试覆盖重点包括：

- 领域规则与服务测试
- API 工具与路由测试
- Zod Schema 测试
- Markdown 渲染与外链图片策略测试
- 客户端脚本单测
- 前端布局运行时测试（骨架映射、代理壳、导航去重、过渡几何与清理）

## 运行命令

`package.json` 当前测试脚本：

```bash
pnpm test
pnpm test:watch
pnpm test:coverage
pnpm test:unit
pnpm test:integration
```

## 测试目录

```text
src/
├── __tests__/
│   ├── setup.ts
│   └── helpers/
├── constants/__tests__/
├── scripts/__tests__/
├── scripts/layout/__tests__/
├── utils/__tests__/
└── server/
    ├── api/__tests__/
    ├── api/schemas/__tests__/
    ├── api/v1/__tests__/
    ├── api/v1/admin/__tests__/
    ├── api/v1/me/__tests__/
    ├── api/v1/shared/__tests__/
    ├── auth/__tests__/
    ├── domain/__tests__/
    ├── markdown/__tests__/
    └── middleware/__tests__/
```

## 测试工具库

路径：`src/__tests__/helpers/`

- `mock-data.ts`：mock 数据工厂
- `mock-access.ts`：访问上下文工厂
- `mock-api-context.ts`：APIContext 工厂
- `assertions.ts`：响应断言
- `index.ts`：统一导出

## 前端布局运行时重点测试

### `src/scripts/layout/__tests__/enter-skeleton.test.ts`

覆盖：

- `prepareEnterSkeletonForIncomingDocument()` 只给 incoming 文档打骨架态
- 路由到 `EnterSkeletonMode` 的稳定映射
- 路由到 `TransitionProxyLayoutKey` 的稳定映射
- `resolveTransitionProxyPayloadFromPath()` 同时返回 mode 与 layoutKey

这组测试保证“页面接入的 `data-enter-skeleton-*` 契约”和“运行时路由正则”不会悄悄漂移。

### `src/scripts/layout/__tests__/navigation-dedupe.test.ts`

覆盖：

- `normalizeNavigationPathname()` 的尾斜杠归一化
- `shouldIgnoreSamePageNavigation()` 对同页同 URL 点击的拦截
- `hash`、`query`、跨域、`download`、`target="_blank"` 等例外分支

这组测试用于保证首页 Logo 与普通链接在捕获阶段不会意外触发重复导航。

### `src/scripts/layout/__tests__/transition-layout-utils.test.ts`

覆盖：

- banner -> spec 宏观过渡剩余时长计算
- 位移几何计算：`resolveMainPanelShiftFromViewportPositions()` 与 `resolveBannerToSpecShiftMetricsFromViewportPositions()`
- `applyTransitionProxySkeleton()` 的宿主装配
- transition proxy 的 `mount -> enter -> reveal -> clear` 四阶段显隐
- `resolveTransitionProxyPayloadFromDocument()` 对 incoming DOM 的二次修正
- `primeBannerLayoutStateForIncomingDocument()` 对首页初始布局态的伪装
- 保留工具的单测：banner 波浪动画快照、incoming banner bridge、VT 剩余时长同步

注意：

- 测试覆盖里包含若干“工具层已实现但当前主流程未直接接线”的 helper，这代表这些函数有稳定接口与预期行为，但不等于导航主流程一定会调用它们。

## 与页面过渡相关的其他脚本测试

| 文件 | 覆盖重点 |
| --- | --- |
| `src/scripts/__tests__/progress-overlay-manager.test.ts` | 进度覆盖层锁定 body、节点创建与状态更新 |
| `src/scripts/__tests__/publish-editor-monaco-styles.test.ts` | 发布页编辑器样式与布局相关行为 |
| `src/scripts/__tests__/publish-editor-markdown-diagnostics.test.ts` | 发布页编辑器诊断逻辑 |
| `src/scripts/__tests__/unsaved-changes-guard-helpers.test.ts` | 未保存导航拦截的辅助逻辑 |

## 编写建议

### 规则函数测试

- 直接调用纯函数。
- 不依赖外部 IO。

### Service 测试

- `vi.mock()` repository。
- 关注编排逻辑、状态转换、错误分支。

### API Handler 测试

- mock `@/server/directus/client`。
- 用 `createMockAPIContext` 构建请求。
- 断言 `ok/fail` 响应结构与状态码。

### 布局运行时测试

- 优先抽测试工具函数，而不是直接对整页导航做黑盒测试
- 对 `Document`、`HTMLElement`、`HTMLTemplateElement` 做最小可行 mock
- 把“根节点 class / `data-*` 是否正确切换”当作一等断言目标
- 对切页时序相关逻辑，优先断言定时器、phase 与状态清理，而不是动画视觉本身

## 全局测试环境

`src/__tests__/setup.ts` 会注入测试环境变量，避免真实外部依赖。

## 覆盖率

- Provider：V8
- 命令：`pnpm test:coverage`
- 建议重点关注：
  - `src/server/**`
  - `src/scripts/layout/**`
  - `src/scripts/**` 中与导航和覆盖层有关的模块

## 当前与 Markdown / Fancybox 相关的重点测试

- `src/server/markdown/__tests__/sanitize.test.ts`
  - 校验 Markdown 外链图片的 `referrerpolicy` / `data-referrer-policy`
- `src/server/markdown/__tests__/render.test.ts`
  - 校验渲染后图注、外链属性与 blob 预览行为
- `src/utils/__tests__/external-image-policy.test.ts`
  - 校验外链图片策略 helper 的 URL 判定、属性导出与回读
- `src/utils/__tests__/fancybox-zoomable-image.test.ts`
  - 校验 Fancybox 放大图属性继承与模板输出
