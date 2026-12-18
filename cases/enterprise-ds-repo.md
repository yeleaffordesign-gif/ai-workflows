# Case · 在企业活仓库中落地设计系统

在一个**已有产品代码的企业仓库**里，从零引入设计系统（DS）的落地记录。流程依据 [workflows/01-ds-to-code.md](../workflows/01-ds-to-code.md)。

## 背景

- 仓库性质：已有产品代码的活仓库，DS 以 `design-system/` 目录形式与 `src/` 平级引入。
- 约束：立骨与 token 阶段不得改动任何产品代码；DS 不接入产品构建流程，保持惰性。
- 产品侧部分组件依赖 antd，需要额外的主题适配层（04.1）。

## 关键决策

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| DS 放哪 | 仓库根 `design-system/`，与 `src/` 平级 | 单向依赖，便于将来拎出独立成 repo |
| token 文件粒度 | 只两个：`primitive.json` + `semantic.json` | 与 Figma 两个 set 一对一，避免导出变多文件 |
| JSON 结构 | DTCG 嵌套分组 + 点分别名 | 保证别名解析与 `$type` 继承 |
| 编译 | Style Dictionary + sd-transforms，semantic 保留 `var()` | 维持两层架构；断链构建失败 |
| antd | 额外编译 `build/tokens.js`，产品侧只映 seed / 全局 token | 让 antd 算法级联，避免全量映射 |

## 过程记录

<!-- 按实际执行补充：每一步用了哪个模板、AI 输出了什么、人改了什么 -->

- [ ] 01 立骨：
- [ ] 02.x 抽 primitive：
- [ ] 人工定稿：
- [ ] 03.x 落 JSON：
- [ ] 04.0 编译管线（证据 A / B）：
- [ ] 04.1 antd 映射结果（可作为模板样例回填）：

## 复盘

- 有效做法：
- 踩过的坑：
- 需要回写进模板 / 闸门的改进：
