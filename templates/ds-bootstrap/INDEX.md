# DS 流程 · AI 交接 Prompt 模板说明

> 来源：个人「Prompt 集合」（已脱敏归档，不含任何私有链接）。
> 本目录是设计系统（DS）从 0 起步时交给 AI 执行的 Prompt 模板集，按流水线顺序编号。

## 通用约定

- **token 文件只有两个**：`primitive/primitive.json`、`semantic/semantic.json`；内部按 `color/dimension/font` 分组。
- **JSON 一律嵌套组**（`color → gray → 100`），不用扁平键——扁平会破坏别名解析和 `$type` 继承。
- **别名** `{color.gray.100}`（花括号+点分），不用连字符；CSS 产物 `--color-gray-100` 由构建自动生成，不用管。
- **set ↔ 文件绑死**：Figma 里 primitive 始终一个 set、semantic 始终一个 set；别按品类拆 set，一拆导出就变多文件、和"两文件"打架。
- **三版角色分工**：①结构化抽取（会判断：去重/贴阶，但不归一）、②截图誊录（零判断，忠实转写+查别名）、③导出搬运（零判断，逐字节落位+只读自检）。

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

```mermaid
flowchart LR
  A["01 Repo 骨架"] --> B["02.x 抽 primitive"]
  B --> C["03.x 落 JSON"]
  C --> D["04.0 编译管线"]
  D --> E["04.1 antd 主题（可选）"]
```
