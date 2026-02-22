# Layout State Machine

> 源文件：`src/scripts/layout/layout-state.ts`、`src/scripts/layout/layout-dom-adapter.ts`

## 目的

布局运行时现在使用单一状态源，统一驱动 Banner 可见性、导航栏行为、TOC 可见性以及全局布局偏移。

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
- `ROUTE_CHANGED` - 路由变化（Swup 导航）
- `SCROLL_UPDATE` - 滚动更新
- `COLLAPSE_BANNER` - 折叠 Banner
- `EXPAND_BANNER` - 展开 Banner
- `LOGO_CLICK` - 点击 Logo
- `RESIZE` - 视口大小变化

## 状态迁移规则

1. `ROUTE_CHANGED` 与 `INIT_PAGE` 总是根据 URL 解析路由模式：
   - 首页 + `defaultWallpaperMode=banner` => `mode=banner`
   - 其他情况 => `mode=none`

2. `COLLAPSE_BANNER` 仅在以下条件同时满足时允许触发：
   - `mode=banner`
   - 当前路由是首页
   - 视口宽度 >= 1024

3. `LOGO_CLICK` / `EXPAND_BANNER` 仅在首页将 `collapsed -> banner`。

4. 折叠状态是页面局部状态：路由变化后会按路由规则重置模式。

## 运行时分层

1. **Reducer**：纯状态迁移（`layout-state.ts`）
   - 处理所有意图，返回新状态
   - 无副作用，可测试

2. **DOM 适配器**：唯一允许写入 DOM 的位置（`layout-dom-adapter.ts`）
   - 监听状态变化
   - 更新 DOM 类和样式
   - 触发 CSS 过渡动画

3. **意图来源**：滚动 / swup / 事件生产者（`scroll-ui.ts`、`swup-hooks.ts`）
   - 监听用户交互
   - 分发意图到 Reducer

## 与旧架构的区别

| 旧架构 | 新架构 |
| -------- | -------- |
| 多个独立监听器修改 DOM | 单一状态源驱动 |
| 滚动逻辑分散在各文件 | 统一在 scroll-ui.ts |
| 难以追踪状态变化原因 | 每个状态携带 reason 字段 |
| 路由切换时状态不一致 | 路由变化触发状态重置 |

## 使用场景

### 添加新的布局状态

1. 在 `LayoutMode` 类型中添加新状态
2. 在 Reducer 中处理对应的意图分支
3. 在 DOM 适配器中添加对应样式处理
4. 更新意图来源（如需要）

### 调试状态变化

```typescript
// 在控制台查看当前状态
console.log(layoutState.getState());

// 监听状态变化
layoutState.subscribe((state, prevState) => {
  console.log("State changed:", prevState.mode, "->", state.mode);
  console.log("Reason:", state.reason);
});
```
