# Skill：Design System 消费方骨架布局规范与常见反模式

> **适用场景**：在消费方业务仓库（React SPA / 静态 HTML / 混合项目）接入企业级 Design System 骨架与 Token 时，将本文件作为前置规则加载给 Coding Agent，防止 AI 破坏视觉层级、硬编码样式或污染 DS 命名空间。
> **命名约定**：下文代码与类名示例统一以 `ds`（`.ds-*` / `--ds-*`）作为命名空间占位符；实际使用时替换为目标设计系统的保留前缀。

## 1. 四条核心原则

1. **骨架容器由 DS 提供，严禁在消费方自造平行类**：应用外壳、侧栏、主区、顶栏、品牌区、底部区由 DS 统一收敛。React 消费方直接使用骨架组件（如 `<SideMenu>`），静态页面直接使用 DS 提供的 `.ds-shell` / `.ds-sidebar` / `.ds-main` 等骨架类，不另起炉灶写 `.my-shell` / `.my-sidebar`。
2. **视觉分区靠卡片容器（Panel），不靠手画分隔线**：若侧栏与主区画布刻意共用同一背景 token（如 `--ds-color-bg-panel` / `--ds-color-bg-app`），视觉层级由主区内的 Panel 卡片（`surface` 底色 + 圆角 + 细边框/轻阴影）自然浮起承担；不要给侧栏或顶栏强加分割线，避免画蛇添足。
3. **Semantic Token 是唯一的取值来源**：颜色、尺寸、圆角、间距、字号、行高、阴影一律消费 `var(--ds-*)` 语义变量。业务样式里出现 `#333333`、`12px`、`rgba(...)` 等字面量均视为异常。
4. **通过 Slot 与 API 扩展，不覆写组件内部样式**：组件的内容插槽（如 `brand` / `topbar` / `children` / `footer` / `main`）直接传节点或按标准 DOM 嵌套，严禁用消费方 CSS 覆盖 DS 组件内部 class 的 `padding` / `width` / `margin` 等布局契约。

## 2. DS 骨架类速查模型（以典型工作台骨架为例）

静态 HTML 或 Vanilla JS 消费方直接复用 DS 输出的骨架类，无需自补 `padding / bg / radius / border`：

| 骨架类（示例） | 职责说明 | 消费方能否直接挂载 |
| :--- | :--- | :--- |
| `.ds-shell` | 应用外壳（flex 布局容器，挂载 `data-menu-state`） | 可直接使用 |
| `.ds-sidebar` | 侧栏容器（固定宽度 + 画布底色） | 可直接使用 |
| `.ds-sidebar__brand` | 侧栏顶部品牌区 | 可直接使用 |
| `.ds-sidebar__body` | 侧栏正文区（选择器 + 导航列表） | 可直接使用 |
| `.ds-sidebar__footer` | 侧栏底部区（头像 / 设置 / 主题切换） | 可直接使用 |
| `.ds-main` | 主内容容器区（flex 自适应 + 画布底色） | 可直接使用 |
| `.ds-topbar` | 收起态顶栏（仅在侧栏 collapsed / hover 时显现） | 仅用于侧栏三态 |
| `.ds-panel` | 主内容卡片（surface + border + radius + shadow） | 可直接使用 |
| `.ds-nav__item` / `.ds-project-picker` / `.ds-avatar` | 侧栏标准原子组件类 | 可直接使用 |

## 3. 六大常见 Anti-Pattern（AI 编码高频翻车点）

### 3.1 禁止给 Sidebar 加 `border-right`

```css
/* Bad */
.ds-sidebar {
  border-right: 1px solid var(--ds-color-border-subtle);
}
```

* **为什么不对**：侧栏与主区刻意共用同一底色，靠主区内的 Panel 卡片浮起形成视觉分区；强加边框会破坏“一整片画布 + 一张内容卡”的整体结构。
* **正确做法**：主内容统一用 `<Panel>`（或 `.ds-panel`）包裹，由 Panel 自身的 `border + radius + shadow` 承担分区。

### 3.2 禁止给 Topbar 加 `border-bottom`

```css
/* Bad */
.app-topbar {
  border-bottom: 1px solid var(--ds-color-border-subtle);
}
```

* **为什么不对**：主区 Panel 顶部已有细边框，在 Topbar 底部再画一条平行线会形成生硬的“双重细线”。
* **正确做法**：若需拉开视觉层次，给 Topbar 使用间距 token 留白（如 `padding-bottom: var(--ds-space-4)`）。

### 3.3 禁止自造 `.my-shell` / `.my-sidebar` / `.my-main` 平行骨架

```html
<!-- Bad -->
<div class="my-shell">
  <aside class="my-sidebar">...</aside>
  <main class="my-main">...</main>
</div>
```

* **为什么不对**：被迫在消费方重写一遍 DS 已封装好的 `width / padding / bg / flex` 布局规则，既冗余又极易在 DS 升级后产生尺寸漂移。
* **正确做法**：直接使用 DS 提供的骨架 class（或 React 骨架组件），消费方 CSS 只写“业务特有”的局部样式。

### 3.4 禁止硬编码颜色、间距、圆角与字号

```css
/* Bad */
.header { color: #333333; padding: 16px; border-radius: 8px; }

/* Good */
.header {
  color: var(--ds-color-text-primary);
  padding: var(--ds-space-5);
  border-radius: var(--ds-radius-button);
}
```

### 3.5 禁止用消费方 CSS 覆盖 DS 组件内部规则

```css
/* Bad */
.ds-sidebar__brand { padding: 30px; }   /* 破坏 DS 内部间距契约 */
.ds-project-picker { width: 300px; }    /* 强改组件内置宽度 */
```

* **为什么不对**：直接破坏组件在设计规范中的尺寸契约，DS 升级版本时可能引发隐蔽错位。
* **正确做法**：如业务确需定制尺寸，优先通过组件公开 API（`props` / `data-*` 属性）或仅在作用域内覆盖 DS 明确开放的组件级 CSS 变量：

```css
/* Good：仅覆盖 DS 公开允许定制的组件 token，而非 override 组件内部 class */
:root {
  --ds-project-picker-width: 300px;
}
```

### 3.6 禁止占用 DS 保留前缀自造业务 class

```html
<!-- Bad：消费方借用 DS 前缀起自定义业务类名 -->
<div class="ds-doc-sidebar__brand-name">...</div>
<button class="ds-doc-theme-toggle">...</button>
```

* **为什么不对**：
  1. 会误导后续开发者和 Coding Agent 以为这是 DS 原生类，照抄并向全仓扩散；
  2. 未来 DS 新增同名 class 时会发生命名碰撞，导致升级破坏消费方视觉；
  3. 模糊“哪些是 DS 契约、哪些是消费方业务代码”的边界，代码评审时难以判断修改归属。
* **正确做法**：消费方业务类必须使用非 DS 前缀（如项目缩写 `.biz-*`、业务模块名 `.dashboard-*` 或通用 `.app-*`）：

```html
<!-- Good -->
<div class="biz-sidebar__brand-name">...</div>
<button class="biz-theme-toggle">...</button>
```

> **判定口诀**：如果某个类名既不在 DS 骨架速查表里，也不是 DS `components.css` 中已定义的 BEM 子元素类，就**绝对不能**以 DS 保留前缀开头。消费方可在 HTML 中挂载官方 BEM 子元素类以复用样式，但不可在业务 CSS 中覆盖其内部规则（见 3.5）。

## 4. 可复用标准骨架模板

**静态 HTML / Vanilla JS 消费方**

```html
<link rel="stylesheet" href="./ds/index.css" />
<link rel="stylesheet" href="./ds/components.css" />

<div class="ds-shell" data-menu-state="expanded">
  <aside class="ds-sidebar">
    <div class="ds-sidebar__brand"><!-- 品牌 slot --></div>
    <div class="ds-sidebar__body"><!-- 项目选择器 + 菜单 --></div>
    <div class="ds-sidebar__footer"><!-- 头像 / 主题切换 --></div>
  </aside>
  <main class="ds-main">
    <section class="ds-panel" data-padding="lg">
      <!-- 业务页面内容 -->
    </section>
  </main>
</div>
```

**React 消费方**

```tsx
import 'workspace-ds/css';
import 'workspace-ds/components/css';
import { SideMenu, Panel, ProjectPicker, NavItem, Avatar } from 'workspace-ds/components';

<SideMenu
  brand={<Brand />}
  footer={<Avatar>U</Avatar>}
  main={<Panel padding="lg">{/* 主区内容 */}</Panel>}
>
  <ProjectPicker options={[/* ... */]} />
  <ul>
    <NavItem selected>概览</NavItem>
    <NavItem>工作流</NavItem>
  </ul>
</SideMenu>
```

## 5. 交付前 6 项强制自检清单（Gate）

每次在消费方仓库接入或修改页面后，逐项核对以下 6 项，全部通过后再交付：

- [ ] 是否直接使用了 DS 提供的骨架类或骨架组件（而非自造 `.my-shell` / `.doc-sidebar`）？
- [ ] 消费方所有自造业务 class 是否均未占用 DS 保留前缀（见 3.6）？
- [ ] 页面是否没有把 `border` 直接加在 Sidebar 边缘或 Topbar 底部？
- [ ] 所有颜色、间距、圆角、字号等设计属性是否均使用 `var(--ds-*)` 语义变量、零硬编码？
- [ ] 主区视觉分区是否仅由 Panel 卡片承担，消费方未额外绘制多余分隔线？
- [ ] 是否没有用消费方 CSS 覆盖 DS 组件内部的 `padding` / `width` / `margin` 等布局规则？
