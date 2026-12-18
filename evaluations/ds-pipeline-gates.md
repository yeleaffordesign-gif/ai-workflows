# Evaluation · DS 管线闸门清单

[workflows/01-ds-to-code.md](../workflows/01-ds-to-code.md) 每一步的验收标准。**任一项不过，不进入下一步。**

## 通用闸门（所有写文件步骤）

- [ ] AI 只改了本步白名单内的文件
- [ ] 目标文件已有内容时，先给了 diff，没有盲覆盖
- [ ] 未 commit，等人确认后再提交
- [ ] 问题以清单形式报告，AI 未自行修补

## 01 · Repo 骨架

- [ ] 所有内容位于仓库根 `design-system/`，与 `src/` 平级
- [ ] token 文件只有 `tokens/primitive/primitive.json` 与 `tokens/semantic/semantic.json`
- [ ] 每个 JSON 为合法 DTCG 空结构（仅 `$description`，无示例值）
- [ ] README 写清真源 → 导出 → 编译 → 消费的三级边界
- [ ] 产品文件零改动；DS 未接入产品构建

## 02.x · 抽 primitive

- [ ] JSON 为嵌套分组，无扁平键 / 连字符键
- [ ] 只做了完全相同值的去重，相近值各占一阶
- [ ] 未出现 semantic 名
- [ ] 无归属类（shadow / opacity）只在表里，未落库
- [ ] 「候选用途」「命名示例参照」未混入 JSON
- [ ] 结构化输入附了【扫描覆盖】
- [ ] 02.3 校验：500 阶等于品牌主色；色阶范式与 02.1 一致

## 03.x · 落 JSON

- [ ] 内容与定稿表 / 导出逐格（逐字节）一致
- [ ] semantic `$value` 全部为 `{a.b.c}` 别名，无字面值
- [ ] 断链清单已给出，且无 AI 自造 primitive
- [ ] 03.2：落位映射表已确认；导出布局不符时已停下

## 04.0 · 编译管线

- [ ] 证据 A：primitive 出字面值，semantic 出 `var(--…)` 引用
- [ ] 证据 B：断链别名使构建报错中断并点名
- [ ] 命名为 kebab：`color.gray.100` → `--color-gray-100`
- [ ] 启用了 tokens-studio 预处理器，预留复合值展开
- [ ] `npm run build:tokens` 一条命令可跑；验证样例已清理
- [ ] （可选）启用 js/esm 平台时，`build/tokens.js` 正常产出

## 04.1 · antd 主题

- [ ] 只映 seed / 全局 token；components 例外均注明理由
- [ ] 所有值 import 自 `build/tokens.js`，无写死字面量
- [ ] 附「antd 有、DS 无对应」「DS 有、antd 没用上」两个清单
- [ ] 适配层文件位于产品侧，未改动 DS 目录与 `build/`
