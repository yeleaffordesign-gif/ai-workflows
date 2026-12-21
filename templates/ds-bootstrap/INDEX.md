# DS 流程 · AI 交接 Prompt 模板说明

> 来源：个人「Prompt 集合」（已脱敏归档，不含任何私有链接）。
> 本目录是设计系统（DS）冷启动阶段交给 AI 执行的 Prompt 模板集，按流水线顺序编号。完整的人机协作边界、DTCG 嵌套与断链铁律以 [`skills/ds-human-ai-boundaries.md`](../../skills/ds-human-ai-boundaries.md) 为单一事实源；使用本组模板时只需额外确认一点：**冷启动默认双文件模式**（Figma 的 `primitive` / `semantic` set 与 `tokens/primitive/primitive.json`、`tokens/semantic/semantic.json` 严格一对一，不按品类拆分 set）。

## 模板索引

| 序号 | 文件 | 阶段 | 频次 | 用途 |
| --- | --- | --- | --- | --- |
| 01 | [01-repo-scaffold.md](./01-repo-scaffold.md) | Repo | 一次性 | 在活仓库里搭 `design-system/` 空骨架 |
| 02.1 | [02.1-extract-primitive-from-dsl.md](./02.1-extract-primitive-from-dsl.md) | primitive | 一次性 | 解析结构化输入（DSL/源码），抽 primitive，去重贴阶不归一 |
| 02.2 | [02.2-extract-primitive-from-image.md](./02.2-extract-primitive-from-image.md) | primitive | 一次性 | 图片输入时逐类（色/字/阴影）抽原始字面值 |
| 02.3 | [02.3-generate-antd-color-scale.md](./02.3-generate-antd-color-scale.md) | primitive | 多次 | 按 antd 色阶算法从品牌主色生成色阶 |
| 03.1 | [03.1-transcribe-finalized-tables.md](./03.1-transcribe-finalized-tables.md) | json | 多次 | 无插件时把截图定稿表忠实誊录进两个 JSON |
| 03.2 | [03.2-place-token-studio-export.md](./03.2-place-token-studio-export.md) | json | 多次 | Token Studio 导出逐字节落位 + 只读自检 |
| 04.0 | [04.0-style-dictionary-pipeline.md](./04.0-style-dictionary-pipeline.md) | build | 一次性 | 搭 Style Dictionary 编译管线（CSS，可选 JS/ESM） |
| 04.1 | [04.1-antd-theme-config.md](./04.1-antd-theme-config.md) | build | 按需 | 产品侧部分组件用 antd 时，产出 theme 映射配置 |
| 05 | [05-consumer-onboarding.md](./05-consumer-onboarding.md) | 阶段 5 · consumer | 按需 | 消费方接入的 3 种渐进式 Prompt 模板（纯 Token / 静态 HTML / React）与自检闭环 |

```mermaid
flowchart LR
  A["01 Repo 骨架"] --> B["02.x 抽 primitive"]
  B --> C["03.x 落 JSON"]
  C --> D["04.0 编译管线"]
  D --> E["04.1 antd 主题（可选）"]
  D --> F["05 消费方接入"]
```
