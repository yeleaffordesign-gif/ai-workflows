# 案例：企业级多模式 Design System 仓库架构（脱敏版）

> **脱敏说明**：本案例提炼自真实企业级工作台设计系统生产仓库。所有内部项目代称、内网路径、包名与变量前缀均已替换为通用命名（`workspace-ds` / `--ds-*`），仅保留可复用的目录架构、Token 治理模型、渐进式消费方案与版本契约。

## 1. 背景与设计目标

面对中大型企业工作台同时存在 React 现代应用、轻量静态页/非 React 页面、以及仅需视觉对齐的自定义业务样式等混合技术栈现状，设计系统仓库需要同时解决三个核心问题：

1. **视觉与代码同源**：以 W3C / DTCG JSON 作为唯一机器可读源，经 Style Dictionary 编译输出多端产物。
2. **渐进式低阻力接入**：不强迫所有业务方一次性切换框架，提供三种互不冲突的消费层级，共享同一份底层 Tokens。
3. **长期演进可控**：通过严格的 Token 分层边界、类型检查与 SemVer 变更策略，降低升级破坏性。

## 2. 仓库目录架构

```text
workspace-ds/
├── README.md
├── package.json              # style-dictionary 依赖与 build / typecheck 脚本
├── build/
│   ├── build.mjs             # Style Dictionary 编译入口
│   ├── README.md             # 构建层说明
│   ├── css/                  # 编译产物：CSS 变量（primitive / semantic / component / index）
│   ├── js/                   # 编译产物：tokens.mjs + tokens.d.ts + vanilla.mjs
│   ├── json/                 # 编译产物：嵌套 / 扁平 JSON
│   └── components/           # 编译产物：React 组件 ESM + d.ts + components.css
├── tokens/
│   ├── primitive/            # 原始值层（color / dimension / typography）
│   ├── semantic/             # 语义别名层（color / radius / shadow / space / typography）
│   └── component/            # 组件级 token（avatar / brand / nav-item / panel / project-picker / sidebar）
├── components/               # React 组件源码（Avatar / Brand / NavItem / Panel / ProjectPicker / SideMenu）
├── js/
│   └── vanilla.mjs           # Vanilla JS 交互层源码（bindAll / bindSideMenu / bindProjectPicker）
├── docs/
│   ├── tokens.md             # Token 全表（primitive + semantic 映射）
│   ├── layout-guidelines.md  # 消费方骨架布局规范与常见 anti-pattern
│   ├── vanilla.md            # 静态 HTML 消费方接入指南
│   └── consumer-onboarding.md# 消费方接入指南 + 给 AI 的 Prompt 模板
└── examples/
    ├── index.html            # 静态预览页（对齐设计稿，直接消费 build/css/ 产物）
    └── styles.css            # 预览页样式（仅消费 semantic tokens）
```

> 说明：本生产案例将构建脚本 `build.mjs` 放在 `build/` 顶层，其子目录 `css/`、`js/`、`json/`、`components/` 为只读编译产物；冷启动模板则建议将脚本与只读产物目录分离。

## 3. Token 分层与命名约定

```text
┌────────────────────────────────────────────────────────┐
│ Product Code / Components                              │
│ 只消费 Semantic Tokens                                  │
└──────────────────────────┬─────────────────────────────┘
                           │ aliases
                           ▼
┌────────────────────────────────────────────────────────┐
│ Semantic Tokens (tokens/semantic/*.json)               │
│ 例：color.bg.surface / color.text.primary              │
└──────────────────────────┬─────────────────────────────┘
                           │ references
                           ▼
┌────────────────────────────────────────────────────────┐
│ Primitive Tokens (tokens/primitive/*.json)             │
│ 例：color.neutral.600 / font.size.lg / radius.xl       │
└────────────────────────────────────────────────────────┘
```

* **职责隔离**：`Primitive` 定义“取值”（什么颜色、多大字号）；`Semantic` 定义“意图”（在什么场景下使用）。业务代码**只引用 `semantic` 层**，允许品牌方独立调整 `primitive` 而不破坏消费方代码。
* **编译引用保真**：编译时 `semantic.css` 开启 `outputReferences: true` 保留 `var()` 引用，避免调整 `primitive` 值时丢失语义链路，而 `primitive.css` 输出最终解析值。
* **体量规模**：全套共沉淀 196 个 `--ds-*` CSS 变量。
* **命名规范**：
  * 统一 Namespace 前缀：`ds`。
  * JSON 内采用点分嵌套层级：`color.bg.surface`。
  * 编译后 CSS 变量对应：`--ds-color-bg-surface`。
  * 尺度阶梯统一使用 `xs / sm / md / lg / xl`，单一维度不够时辅以数字阶梯（如 `space.1..7`）。

## 4. 三种渐进式消费模式

所有消费方式共享同一份底层 Tokens 与 CSS 变量，彼此不冲突，业务方按场景任选其一：

| 模式 | 适用场景 | 接入内容 | 特征 |
| :--- | :--- | :--- | :--- |
| **A. React 应用（推荐）** | 标准 React 业务线 | 引入 tokens CSS + 组件 CSS + React 组件 | 组件与三态/下拉等交互全内置，无需额外 JS |
| **B. 静态 HTML / 非 React** | 轻量页面、原型页、异构框架 | 引入 tokens CSS + 组件 CSS + DS 骨架类 + `vanilla.mjs` | 通过 `bindAll()` 自动接管 Shell 导航三态与 Picker 下拉交互 |
| **C. 纯 CSS Tokens（最轻）** | 业务样式高度自造，仅需视觉对齐 | 仅引入 `build/css/index.css` | 只消费 196 个 `--ds-*` 变量，不引入任何组件包袱 |

**模式 A · React 消费示例**

```tsx
import 'workspace-ds/css';            // --ds-* CSS 变量
import 'workspace-ds/components/css'; // 组件运行时样式
import { Brand, NavItem, Panel, ProjectPicker, SideMenu } from 'workspace-ds/components';

<SideMenu brand={<Brand />} main={<Panel padding="lg">内容</Panel>}>
  <ProjectPicker options={[{ value: 'a', label: '项目 A' }]} />
  <ul>
    <NavItem selected>上下文</NavItem>
  </ul>
</SideMenu>
```

**模式 B · 静态 HTML + Vanilla JS 示例**

```html
<link rel="stylesheet" href="workspace-ds/build/css/index.css" />
<link rel="stylesheet" href="workspace-ds/build/components/components.css" />

<div class="ds-shell" data-menu-state="expanded">
  <aside class="ds-sidebar">
    <div class="ds-project-picker" data-open="false" data-value="a">...</div>
  </aside>
  <main class="ds-main">
    <section class="ds-panel" data-padding="lg">内容</section>
  </main>
</div>

<script type="module">
  import { bindAll } from 'workspace-ds/js/vanilla';
  bindAll(); // 自动接管 shell 三态与 ProjectPicker 下拉
</script>
```

**模式 C · 纯 Token 样式示例**

```css
.my-card {
  background: var(--ds-color-bg-surface);
  color: var(--ds-color-text-primary);
  border: var(--ds-border-width-thin) solid var(--ds-color-border-subtle);
  border-radius: var(--ds-radius-card);
  padding: var(--ds-space-6);
}
```

## 5. 本地构建验收与 SemVer 变更契约

**本地研发闭环命令**

```bash
npm run build      # 编译 tokens + React 组件 + vanilla JS 至 build/
npm run typecheck  # tsc --noEmit 校验 TS 类型定义完整性
npx serve examples # 打开 examples/index.html 静态预览页，逐项对齐设计稿
```

**SemVer 变更策略**

| 变更场景 | 版本等级 | 影响说明与治理动作 |
| :--- | :--- | :--- |
| 新增 `semantic` 别名 | `minor` | 向前兼容，消费方无破坏性影响 |
| 修改 `primitive` 取值 | `major` | 视觉整体调整；消费方无需改代码，但视觉表现会变化 |
| 重命名 / 删除 `semantic` token | `major` + 废弃期 | 破坏性变更，必须在 changelog 中标注清晰迁移路径 |

## 6. 为 AI 编码预埋的规则文档层

仓库 `docs/` 目录除了服务前端研发，还明确沉淀了两份面向 AI 编码工具的约束层（本仓库已将其脱敏抽象为通用资产）：

* `docs/layout-guidelines.md`：定义消费方骨架布局规范与常见 anti-pattern，用于防止 AI 生成界面时破坏侧栏/主区层级或混用硬编码间距 → 通用抽象版见 [`skills/ds-layout-antipatterns.md`](../skills/ds-layout-antipatterns.md)。
* `docs/consumer-onboarding.md`：提供消费方接入指南与现成的 AI Prompt 模板，确保 Coding Agent 从第一轮起就按指定消费模式正确调用 `--ds-*` 变量与骨架组件 → 通用抽象版见 [`templates/ds-bootstrap/05-consumer-onboarding.md`](../templates/ds-bootstrap/05-consumer-onboarding.md)。

## 7. 过程记录与复盘（TODO）

* [ ] 补充：冷启动阶段在多端消费适配上踩过的真实坑与取舍。
* [x] 补充：从 `layout-guidelines.md` 与 `consumer-onboarding.md` 抽象出的通用反模式与接入模板链接（见 [`skills/ds-layout-antipatterns.md`](../skills/ds-layout-antipatterns.md) 与 [`templates/ds-bootstrap/05-consumer-onboarding.md`](../templates/ds-bootstrap/05-consumer-onboarding.md)）。
