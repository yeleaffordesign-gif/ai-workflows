# Workflow 01 · DS to Code（设计系统：Figma → token → 代码）

把设计系统从 Figma 变量落到产品代码的端到端流程。每一步对应 [templates/ds-bootstrap/](../templates/ds-bootstrap/INDEX.md) 中的一条 Prompt 模板。

## 真源与派生

```mermaid
flowchart LR
  F["Figma variables（唯一真源）"] -->|"Token Studio 导出"| T["tokens/（DTCG 产物·只读）"]
  T -->|"Style Dictionary 编译"| B["build/（再派生·只读）"]
  B --> P["产品消费 tokens.css / tokens.js"]
```

- token 只有两个文件：`tokens/primitive/primitive.json`、`tokens/semantic/semantic.json`。
- semantic 一律用别名 `{color.gray.100}` 引用 primitive；编译后为 `var(--color-gray-100)`。

## 步骤

| 步骤 | 做什么 | 模板 | 频次 |
| --- | --- | --- | --- |
| 1. 立骨 | 在活仓库根目录建 `design-system/` 空骨架，不碰产品代码 | [01](../templates/ds-bootstrap/01-repo-scaffold.md) | 一次性 |
| 2. 抽 primitive | 结构化输入走 02.1；只有图片走 02.2；品牌色阶用 02.3 生成 | [02.1](../templates/ds-bootstrap/02.1-extract-primitive-from-dsl.md) / [02.2](../templates/ds-bootstrap/02.2-extract-primitive-from-image.md) / [02.3](../templates/ds-bootstrap/02.3-generate-antd-color-scale.md) | 一次性 / 多次 |
| 3. 人工定稿 | 人审核对表：归一、取舍、semantic 命名（AI 不做） | — | — |
| 4. 落 JSON | 无插件走 03.1 截图誊录；有 Token Studio 走 03.2 导出搬运 | [03.1](../templates/ds-bootstrap/03.1-transcribe-finalized-tables.md) / [03.2](../templates/ds-bootstrap/03.2-place-token-studio-export.md) | 多次 |
| 5. 编译管线 | 配一次 Style Dictionary，验通 var() 保留 + 断链报错 | [04.0](../templates/ds-bootstrap/04.0-style-dictionary-pipeline.md) | 一次性 |
| 6. antd 适配（可选） | 产品部分组件用 antd 时，基于 `build/tokens.js` 产出 theme 映射 | [04.1](../templates/ds-bootstrap/04.1-antd-theme-config.md) | 按需 |

## 日常改 token

1. 在 Figma variables 里改（唯一入口）；
2. Token Studio 导出 → 03.2 落位 → commit；
3. `npm run build:tokens`；
4. 产品自动跟随。

## 相关

- 人机分工原则：[skills/ds-human-ai-boundaries.md](../skills/ds-human-ai-boundaries.md)
- 各阶段闸门：[evaluations/ds-pipeline-gates.md](../evaluations/ds-pipeline-gates.md)
