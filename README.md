# ai-workflows

个人 AI 协作资产库（Playbook）——沉淀可复用的设计工程工作流、人机协作边界规则、标准交接模板与质量验收门禁。

本仓库是纯粹的**指令与知识层（Instruction & Knowledge Layer）**，不绑定特定前端框架、构建运行时或单一 AI 工具。所有内容以纯 Markdown 组织，既作为个人日常开发时喂给 Coding Agent 的上下文约束，也作为设计工程方法论的演进记录。

## 沉淀原则

AI 工具与模型迭代极快，具体软件的按钮操作和“绕弯子提示词”属于快衰变资产；本仓库刻意只沉淀**慢衰变层**：

1. **人机权责切分**：明确哪些步骤交给 AI 扫描、搬运与装配，哪些判断权（归一、语义命名、异常取舍）必须留在人手里。
2. **契约与闸门先于生成**：每条流程自带可验证的通过/失败标准、防幻觉约束与人工复核点，不盲信一次性输出。
3. **用 AI 建确定性，建完 AI 退出**：优先用 AI 一次性搭建可重复执行的确定性管线，而不是把高频构建做成依赖 AI 的黑盒。
4. **随时做减法**：只收录在真实项目中反复生效的规则；当模型能力进化、某条约束不再必要时，直接删减。

## 仓库目录

| 目录 | 定位 | 当前已收录（v0.2 · DS + Vibe Coding） | 规划补充 |
| :--- | :--- | :--- | :--- |
| `workflows/` | 端到端协作链路与人机分工 | [`01-ds-to-code.md`](./workflows/01-ds-to-code.md)<br/>[`02-vibe-coding-mvp.md`](./workflows/02-vibe-coding-mvp.md) | — |
| `skills/` | 可直接喂给 AI 的通用规则与约束 | [`ds-human-ai-boundaries.md`](./skills/ds-human-ai-boundaries.md)<br/>[`ds-layout-antipatterns.md`](./skills/ds-layout-antipatterns.md)<br/>[`vibe-coding-rules.md`](./skills/vibe-coding-rules.md) | — |
| `templates/` | 标准化的阶段交接 Prompt 模板 | [`ds-bootstrap/`](./templates/ds-bootstrap/INDEX.md)（8 份冷启动模板 + 1 份消费方接入模板 [`05-consumer-onboarding.md`](./templates/ds-bootstrap/05-consumer-onboarding.md) + `INDEX.md` 索引说明） | — |
| `cases/` | 脱敏后的生产架构与实战复盘 | [`enterprise-ds-repo.md`](./cases/enterprise-ds-repo.md)<br/>[`cherrys-life.md`](./cases/cherrys-life.md) | — |
| `evaluations/` | 二元验收门禁与质量基准清单 | [`ds-pipeline-gates.md`](./evaluations/ds-pipeline-gates.md)<br/>[`vibe-coding-gates.md`](./evaluations/vibe-coding-gates.md) | — |

## 使用方式

* **给 AI 用**：在开启设计系统搭建或界面开发任务前，将 `skills/` 下对应规则文件加入 Agent 上下文，按阶段调用 `templates/` 中的交接模板。
* **给人用**：通过 `workflows/` 快速对齐端到端真源流向，在关键节点用 `evaluations/` 逐项过门禁后再 `git commit`。
