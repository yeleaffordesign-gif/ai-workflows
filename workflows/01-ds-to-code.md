# 01 · Design System 从 0-1 冷启动到生产治理

本工作流用于将设计规范转化为**单一事实源驱动、多端可消费、脱离 AI 也能确定性运行**的代码化设计系统。

> **配套资产**：AI 执行边界与铁律（单一事实源）见 [`skills/ds-human-ai-boundaries.md`](../skills/ds-human-ai-boundaries.md)；阶段二元验收门禁见 [`evaluations/ds-pipeline-gates.md`](../evaluations/ds-pipeline-gates.md)。

## 核心真源链路

```text
设计定稿源（默认 Figma Variables；无插件阶段为人工拍板的定稿表）
  └── 导出 / 誊录 ──▶ tokens/（DTCG JSON 产物 · 只读，禁止手改）
                        └── Style Dictionary 编译 ──▶ build/（多端再派生产物 · 只读，禁止手改）
                                                        └── 产品业务与组件层消费
```

**单向依赖铁律**：`design-system/` 自成一体，只被产品代码引用，绝不反向 `import` 业务组件或业务常量，确保随时可独立抽离为独立仓库。

## 端到端流程图

```mermaid
flowchart TB
    subgraph P1["阶段 1 · 立骨（Once）"]
        S1["1. 创建 DS 目录骨架<br/>确立单向依赖与真源边界（不碰业务 src）"]
    end

    subgraph P2["阶段 2 · Primitive 原子提取（多源分流 · 只扫描不归一）"]
        direction LR
        I1["2.1 结构化输入（页面 DSL / 源码 / Figma MCP）<br/>精确解析字面值 + 去重贴阶（精度最高 · 首选）"]
        I2["2.2 视觉图片输入（兜底）<br/>无源文件时拆原子逐类扫描（Color / Typo / Shadow）"]
        I3["2.3 品牌色阶生成<br/>算法生成统一色阶子树"]
    end

    H1{{"人工审计闸门<br/>人在 Figma / 表格完成归一、取舍与 Semantic 映射"}}

    subgraph P3["阶段 3 · 权威入库（零判断落位 + 只读断链自检）"]
        direction LR
        J1["3.1 无插件路径：截图定稿表誊录<br/>逐格回显 OCR + 校验别名链"]
        J2["3.2 插件路径：Token Studio 导出搬运<br/>逐字节落位 + 输出 Diff 与断链清单"]
    end

    subgraph P4["阶段 4 · 确定性管线搭建（配完 AI 退出）"]
        direction LR
        B1["4.0 Style Dictionary 编译管线<br/>证据 A：保留 var() 引用不拍平<br/>证据 B：断链响亮报错中断构建"]
        B2["4.1 第三方组件库适配（可选）<br/>Antd v5 Seed Token 映射 + 双向缺口清单"]
        B1 --> B2
    end

    subgraph P5["阶段 5 · 生产消费与版本治理（脱离 AI 独立运行）"]
        direction LR
        C1["多模式消费<br/>React 组件 / 静态 HTML+Vanilla JS / 纯 CSS 变量"]
        C2["AI 消费护栏<br/>布局 Anti-pattern 规范 + Onboarding 模板"]
        C3["SemVer 变更契约<br/>minor 新增别名 / major 改值与废弃迁移"]
    end

    P1 --> P2 --> H1 --> P3 --> P4 --> P5
```

## 阶段 2 输入源选择优先级（按精度从高到低）

1. **页面 DSL / 样式源码（首选）**：精确解析源码字面量，走 [`02.1`](../templates/ds-bootstrap/02.1-extract-primitive-from-dsl.md)。
2. **Figma 链接 / Figma MCP（次选）**：直接读取画板节点属性，同样适用 [`02.1`](../templates/ds-bootstrap/02.1-extract-primitive-from-dsl.md) 的防脑补与核对表规则。
3. **视觉截图（兜底）**：无插件或无源文件时使用，走 [`02.2`](../templates/ds-bootstrap/02.2-extract-primitive-from-image.md) 拆原子逐类扫描。

## 分阶段人机分工与模板映射

| 阶段 | 对应模板 | 频次 | AI 角色与职责 | 人的职责与决策权 | 阶段出口闸门 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 立骨** | [`01-repo-scaffold.md`](../templates/ds-bootstrap/01-repo-scaffold.md) | 一次性 | 搭建独立目录与合法空 DTCG 骨架，不碰业务代码 | 确认目录边界与 README 真源声明 | `design-system/` 独立成体，单条干净 commit |
| **2. 提取** | [`02.1`](../templates/ds-bootstrap/02.1-extract-primitive-from-dsl.md) / [`02.2`](../templates/ds-bootstrap/02.2-extract-primitive-from-image.md) / [`02.3`](../templates/ds-bootstrap/02.3-generate-antd-color-scale.md) | 一次性 / 按需 | 取值扫描工具：逐字提取、拆原子、去重贴阶、跑色阶脚本；`02.1` 仅做只读解析并输出核对表与待审 DTCG JSON 草稿（不写入只读的 `tokens/` 目录），经人工审计定稿后再由阶段 3 正式入库 | **握有归一权**：审查相近值是否合并、决定无归属类去处、定义 Semantic 映射 | 核对表 + 扫描覆盖说明，无私自归一与语义命名 |
| **3. 入库** | [`03.1`](../templates/ds-bootstrap/03.1-transcribe-finalized-tables.md) / [`03.2`](../templates/ds-bootstrap/03.2-place-token-studio-export.md) | 多次 | 零判断搬运工 / 誊录员：忠实转写、逐字节落位、只读查断链 | 核对 OCR 原值与 Diff，手动修复任何断链或缺失 Primitive | 落位映射表 + Diff + 断链清单归零后提交 |
| **4. 建管线** | [`04.0`](../templates/ds-bootstrap/04.0-style-dictionary-pipeline.md) / [`04.1`](../templates/ds-bootstrap/04.1-antd-theme-config.md) | 一次性 | 先核对最新包 API 再写编译配置；适配第三方库仅映 Seed Token | 验收证据 A/B 与 Antd 双向缺口清单，确认后 AI 退出构建环 | `npm run build:tokens` 确定性运行，双证据通过 |
| **5. 治理** | [`05-consumer-onboarding.md`](../templates/ds-bootstrap/05-consumer-onboarding.md)<br/>案例见 [`enterprise-ds-repo.md`](../cases/enterprise-ds-repo.md) | 持续 | 在消费侧按 [`ds-layout-antipatterns.md`](../skills/ds-layout-antipatterns.md) 与 [`05-consumer-onboarding.md`](../templates/ds-bootstrap/05-consumer-onboarding.md) 接入并生成业务界面，不漂移 | 维护组件层、执行 SemVer 变更契约与视觉预览校准 | `tsc --noEmit` 通过 + 消费方 6 项自检通过 + 静态预览页视觉对齐 |

## 结构演进说明：双文件模式 vs. 三层拆分模式

* **冷启动轻量模式（本流程默认）**：使用 `tokens/primitive/primitive.json` 与 `tokens/semantic/semantic.json` 两个文件，内部按 `color / dimension / font` 嵌套分组，与 Figma 的两个 set 严格一对一，将冷启动阶段的文件映射与断链维护成本降到最低。
* **大型多端生产模式**：当系统沉淀出稳定的跨项目组件与上百个变量时，可自然演进为按品类拆分目录并引入 `tokens/component/` 层的三层架构（具体目录与消费形态见 [`cases/enterprise-ds-repo.md`](../cases/enterprise-ds-repo.md)）。
