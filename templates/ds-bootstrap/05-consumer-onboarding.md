# 模板 05：消费方接入指南 · 给 AI 的标准 Prompt 模板

> **适用阶段**：阶段 5（消费方接入与工程治理）
> **使用目的**：当你需要在另一个业务仓库中让 Coding Agent 接入已建好的 Design System 时，直接按项目技术栈复制对应场景的 Prompt 并填好 `{{占位符}}`。
> **前置规则**：配合 [`skills/ds-layout-antipatterns.md`](../../skills/ds-layout-antipatterns.md) 使用，避免 AI 盲猜接入方式或踩布局反模式。

---

## 1. 给 AI 发指令前必须交代的 3 条关键事实

如果在别的仓库只说“帮我接入我们的设计系统”，AI 会自行脑补安装路径、组件 API 和样式写法，返工成本极高。每次发接入 Prompt 必须带齐以下 3 项：

1. **DS 源仓库地址 + 分支/版本**（或已发布的 npm 包名与版本）：让 AI 找得到真实的 tokens / 组件 / vanilla JS 源码。
2. **当前消费方仓库类型**（React SPA / 静态 HTML / 混合项目）：决定走哪条导出路径。
3. **消费渠道**（`vendor` 拷贝构建产物 / `file: .tgz` 本地包 / 私有或公有 npm registry）：发包过渡期与正式发包后的操作命令完全不同。

---

## 2. 三种渐进式消费场景的 Prompt 模板

> **注意**：三种场景互斥，请只选一种复制并填空，**不要混用**。

### 场景 A：只消费 CSS Tokens，自写业务样式（最轻）

适用：业务样式高度自造，只需要复用 DS 的语义变量保持视觉一致。

```text
帮我在当前 repo 里引用 {{DS_NAME}}（{{PACKAGE_NAME}}）的 CSS tokens。

来源：
  git remote: {{DS_REPO_URL}}
  分支：      {{DS_BRANCH}}
  版本：      {{DS_VERSION}}

做法（发包前 vendor 拷贝方式；若已发布 npm 则改为直接 npm install 并 import）：
1. 在 {{DS_BRANCH}} 分支上 clone 到本地临时目录；
2. 安装依赖并执行 clean build（如 `npm i && npm run build:clean`）；
3. 将 `build/css/index.css` 拷贝到本 repo 的 `./{{VENDOR_DIR}}/index.css`；
4. 在页面 `<head>` 引入 `<link rel="stylesheet" href="./{{VENDOR_DIR}}/index.css" />`；
5. 本次编写的所有样式中，颜色、间距、字号、圆角均使用 `var(--{{PREFIX}}-*)` 语义变量，严禁硬编码 hex / px 字面值。

参考文档（位于 DS 仓库 {{DS_BRANCH}} 分支）：
  docs/tokens.md    全量 CSS 变量表

交付前自检：
  接入完成后核对所有新增样式均已使用 semantic token，无硬编码字面值。
```

### 场景 B：静态 HTML / 非 React 页面，使用完整骨架 + 组件 + Vanilla JS 交互

适用：非 React 项目（静态站点、原型页、异构框架），希望开箱复用侧栏折叠三态、下拉选择器、主区 Panel 卡片等完整能力。

```text
帮我在当前 repo 里引用 {{DS_NAME}}（{{PACKAGE_NAME}}）的完整骨架 + 组件样式 + vanilla JS 交互。

来源：
  git remote: {{DS_REPO_URL}}
  分支：      {{DS_BRANCH}}
  版本：      {{DS_VERSION}}

做法：
1. 在 {{DS_BRANCH}} 分支上 clone 到本地临时目录，安装依赖并执行 clean build；
2. 将以下 3 个编译产物拷贝到本 repo 的 `./{{VENDOR_DIR}}/` 目录：
   - `build/css/index.css`               -> `./{{VENDOR_DIR}}/index.css`（tokens）
   - `build/components/components.css`   -> `./{{VENDOR_DIR}}/components.css`（组件样式）
   - `build/js/vanilla.mjs`              -> `./{{VENDOR_DIR}}/vanilla.mjs`（交互脚本）
3. 页面 `<head>` 引入两个 `<link>`：
   <link rel="stylesheet" href="./{{VENDOR_DIR}}/index.css" />
   <link rel="stylesheet" href="./{{VENDOR_DIR}}/components.css" />
4. 页面骨架直接使用 DS 提供的标准 class（参考 DS 仓库 `docs/layout-guidelines.md` 骨架类速查表，如 `.{{PREFIX}}-shell`、`data-menu-state="expanded"`、`.{{PREFIX}}-sidebar`、`.{{PREFIX}}-main`、`.{{PREFIX}}-panel` 等）；
5. 页面 `</body>` 前引入并初始化交互接管脚本：
   <script type="module">
     import { bindAll } from './{{VENDOR_DIR}}/vanilla.mjs';
     bindAll();
   </script>

强规范（严禁违反）：
- 不要自造 `.my-shell` / `.doc-sidebar` 这类平行骨架类，直接使用 DS 骨架类；
- 不要占用 `.{{PREFIX}}-*` 保留前缀起自定义业务 class，业务类须使用项目自有前缀；
- 不要给 sidebar 加 `border-right`，也不要给 topbar 加 `border-bottom`（视觉分区由 Panel 卡片承担）；
- 不要用消费方 CSS 覆盖 DS 组件内部的 `padding` / `width` / `margin`；
- 所有颜色、间距、圆角、字号均使用 `var(--{{PREFIX}}-*)`，零硬编码；
- 下拉选择器等易截断选项文本需补充 `title` 属性，保证超长截断后可悬停查看完整内容。

参考文档与可运行样板（位于 DS 仓库）：
  docs/tokens.md             全量变量表
  docs/layout-guidelines.md  骨架布局规范 + 6 大 anti-pattern
  docs/vanilla.md            Vanilla JS API 详解
  参考样板（可选）：{{SAMPLE_BRANCH_OR_PATH}}（可直接读取学习真实静态 HTML 组装方式）

交付前自检：
  接入完成后按 `docs/layout-guidelines.md` 第 5 节的 6 条判定清单逐条自检，修复所有违规项后再汇报。
```

### 场景 C：React 应用（SPA），直接 import 组件与类型

适用：React / TypeScript 业务项目，需要 tree-shaking、完整类型提示与开箱交互。

```text
帮我在当前 React repo 里引用 {{DS_NAME}}（{{PACKAGE_NAME}}）。

来源：
  git remote: {{DS_REPO_URL}}
  分支：      {{DS_BRANCH}}
  版本：      {{DS_VERSION}}

做法（发包前 `file: .tgz` 本地打包过渡方式）：
1. 在 {{DS_BRANCH}} 分支 clone 到本地临时目录，依次执行：
   npm i
   npm run build:clean
   npm pack   # 产出 {{PACKAGE_NAME}}-{{DS_VERSION}}.tgz
2. 将 `.tgz` 拷贝到本 repo 根目录；
3. 在 `package.json` 的 `dependencies` 中加入：
   "{{PACKAGE_NAME}}": "file:./{{PACKAGE_NAME}}-{{DS_VERSION}}.tgz"
4. 执行 `npm i` 完成本地安装；
5. 在应用入口文件（如 `main.tsx` / `App.tsx`）一次性引入样式：
   import '{{PACKAGE_NAME}}/css';
   import '{{PACKAGE_NAME}}/components/css';
6. 在页面中直接 import 组件并使用标准 React API 组装（交互状态由组件内部管理，无需额外 vanilla JS）：
   import { SideMenu, Panel, ProjectPicker, NavItem, Brand, Avatar } from '{{PACKAGE_NAME}}/components';

强规范（严禁违反）：
- 只通过组件 API（props / slots）和 CSS tokens 定制，严禁用消费方 CSS 覆盖组件内部规则；
- 不自造 `.my-shell` / `.doc-sidebar` 等平行骨架类，也不占用 `.{{PREFIX}}-*` 保留前缀写业务 class；
- 所有业务自定义样式均使用 `var(--{{PREFIX}}-*)` 语义变量，零硬编码。

参考文档（位于 DS 仓库 {{DS_BRANCH}} 分支）：
  docs/tokens.md             全量变量表
  docs/layout-guidelines.md  骨架布局规范 + 6 大 anti-pattern

交付前自检：
  接入完成后运行类型检查与构建，并按 `docs/layout-guidelines.md` 第 5 节的 6 条判定清单逐条自检。
```

---

## 3. 正式发布到 npm Registry 后的演进写法

`vendor` 拷贝与 `file: .tgz` 仅用于 DS 尚未发布至 npm registry 的冷启动过渡期。当 DS 包正式发布到私有或公有 npm 源后，接入 Prompt 可大幅简化为两行：

```text
本 repo 安装 `{{PACKAGE_NAME}}@{{DS_VERSION}}`（来自 {{NPM_REGISTRY_NAME}}），
按 {{DS_LAYOUT_GUIDELINES_URL}} 中的规范与 6 条判定清单完成接入并自检。
```

标准发包参考命令（发布前确认 `package.json` 的 `name`、`files` 白名单与 `publishConfig.registry`）：

```bash
git checkout {{RELEASE_BRANCH}}
npm i
npm login --registry={{NPM_REGISTRY_URL}}
npm publish   # 建议通过 prepublishOnly 自动触发 build:clean
```

---

## 4. 让 AI 少犯错的 3 个实战诀窍

1. **在 Prompt 里附带一份可运行的消费样板**：相比纯文字说明，给 Coding Agent 指定一个已经跑通的真实参考页面或样板分支，AI 读取后能直接学会正确的 DOM 结构与拼装方式，结构偏差大幅减少。
2. **显式锁定单一消费模式，别让 AI 自己猜**：三种模式（纯 Token / 静态 HTML + Vanilla JS / React）各自独立，每次只选一个模板复制粘贴，切忌混写导致重复引入样式或交互冲突。
3. **末尾强制挂钩「6 条判定清单」自检**：在每次接入指令的最后固定加上一句“接入完成后按 `layout-guidelines` 的 6 条判定清单逐条自检”，能显著拦住 AI 习惯性加分割线、硬编码 `px/hex` 和自造平行类名的问题。
