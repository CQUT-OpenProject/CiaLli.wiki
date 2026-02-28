# Layout State Machine

> 源文件：`src/scripts/layout/layout-state.ts`、`src/scripts/layout/layout-dom-adapter.ts`

## 目的

布局运行时使用单一状态源，统一驱动 Banner 可见性、导航栏行为、TOC 可见性以及全局布局偏移。

## 状态结构

```ts
export type LayoutMode = "banner" | "collapsed" | "none";

export type LayoutState = {
  mode: LayoutMode;
  isHome: boolean;
  bannerEnabled: boolean;
  navbarTransparentMode: "semi" | "full" | "semifull";
  scrollTop: number;
  viewportWidth: number;
  reason:
    | "initial"
    | "route-change"
    | "scroll-update"
    | "scroll-collapse"
    | "logo-click"
    | "expand"
    | "resize";
};
```

## 意图（Intents）

- `INIT_PAGE` - 页面初始化
- `ROUTE_CHANGED` - 路由变化（Astro 导航后）
- `SCROLL_UPDATE` - 滚动更新
- `COLLAPSE_BANNER` - 折叠 Banner
- `EXPAND_BANNER` - 展开 Banner
- `LOGO_CLICK` - 点击 Logo
- `RESIZE` - 视口大小变化

## 运行时分层

1. **Reducer**：纯状态迁移（`layout-state.ts`）
2. **DOM 适配器**：唯一允许写入 DOM 的位置（`layout-dom-adapter.ts`）
3. **意图来源**：滚动 + 过渡事件生产者（`scroll-ui.ts`、`transition-hooks.ts`）

## Astro View Transitions 事件语义

`src/scripts/layout/transition-hooks.ts` 通过以下事件管理布局过渡：

- `astro:before-preparation`：导航准备阶段，冻结/预设过渡状态。
- `astro:before-swap`：新旧文档交换前，处理关键类名与运行时状态衔接。
- `astro:page-load`：导航完成后恢复页面交互增强（Fancybox/KaTeX/TOC 等）。

## 调试建议

```typescript
console.log(layoutState.getState());

layoutState.subscribe((state, prevState) => {
  console.log("State changed:", prevState.mode, "->", state.mode);
  console.log("Reason:", state.reason);
});
```
