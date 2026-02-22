# Testing

## 概述

项目使用 Vitest，覆盖：

- 领域规则与服务测试
- API 工具与路由测试
- Zod Schema 测试
- Markdown 渲染测试
- 客户端脚本单测（局部）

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

## 全局测试环境

`src/__tests__/setup.ts` 会注入测试环境变量，避免真实外部依赖。

## 覆盖率

- Provider：V8
- 命令：`pnpm test:coverage`
- 建议重点关注：`src/server/**`
