# Evaluation · Design System 管线质量验收门禁

本清单用于对 [`01-ds-to-code.md`](../workflows/01-ds-to-code.md) 做**二元验收（Pass / Fail）**，配套的执行规则（单一事实源）见 [`skills/ds-human-ai-boundaries.md`](../skills/ds-human-ai-boundaries.md)。不绑定特定模型或工具——更换任何新模型或新 IDE 时，均可直接用这 5 组门禁测试其工程可靠性。

---

## Gate 1：结构与边界门禁（立骨 & 日常提交）

- [ ] **目录隔离**：`design-system/` 与产品 `src/` 平级独立存在，未修改、移动或删除任何产品侧源码与根构建配置。
- [ ] **单向依赖**：全文检索 `design-system/`，零反向 `import` 产品侧组件、常量或工具函数。
- [ ] **DTCG 嵌套规范**：所有 Token JSON 均为合法嵌套对象（如 `color.gray.100`），无扁平连字符键，无非法 JSON 语法。
- [ ] **元数据零污染**：JSON 文件中仅含规范字段（`$value` / `$type` / `$description`），未混入「候选用途」「命名参照」「OCR 原值」等审计列。
- [ ] **无硬编码样式**：组件源码与预览页样式中无散落的硬编码 `hex` 或裸 `px`，全部消费 `var(--*)` Semantic 变量。

## Gate 2：提取与入库保真门禁（防静默失真）

- [ ] **无私自归一**：相近字面值（如 `#f5f5f5` vs `#f4f4f4`、`15px` vs `16px`）均独立保留，未出现未经确认的合并。
- [ ] **缺口显式暴露**：未解析的间接引用、截图模糊项均清晰标注「未解析 / 未读准」，未发现 AI 自行脑补的伪造值。
- [ ] **扫描覆盖透明**：结构化提取（DSL / Figma MCP / 源码）交付了【扫描覆盖】范围说明，可核对是否遗漏整块文件或选择器。
- [ ] **零断链且无降级绕过**：`semantic.json` 中每一条 `{...}` 引用均在 `primitive.json` 中逐层命中同名节点；不存在把断链偷偷改为字面值或私自新增 Primitive 的行为。
- [ ] **覆盖留痕**：对已有 Token 文件更新前输出了完整 Diff，并经人工确认后才执行 `git commit`。

## Gate 3：编译管线双证据门禁（确定性核心）

配置完 Style Dictionary 后，必须用最小测试样例现场跑通**正向 + 反向双证据**，验收后清理测试样例恢复仓库干净：

| 证据项 | 测试构造 | 必须满足的 Pass 标准 | 常见 Fail 信号 |
| :--- | :--- | :--- | :--- |
| **证据 A（正向：保留引用）** | 造 2–3 个 Primitive + 引用它们的 Semantic，执行 `npm run build:tokens` | 生成的 CSS 中 Primitive 输出字面值，Semantic 输出 `var(--color-gray-100)` 引用（`outputReferences` 生效），且路径转为 kebab-case | Semantic 被拍平编译成了 `#f5f5f5`，导致两层架构失效 |
| **证据 B（反向：响亮报错）** | 故意写入一条指向不存在节点的断链别名，重新执行构建 | 构建**立即中断并抛错**，错误信息明确点出坏掉的引用路径 | 构建静默成功，或在 CSS 中输出空的 `var()` / 原样字符串 |

附加检查：
- [ ] **Token Studio 预处理器已显式启用**，并为 `shadow` / `typography` 等复合值预留展开能力。
- [ ] **多端产物对齐**：若产品侧需对接 Antd 等 JS-in-CSS 方案，同步产出 `build/tokens.js`（以及生产级仓库的 `tokens.d.ts`）。
- [ ] **类型与视觉双检**（生产仓库）：`npm run typecheck`（`tsc --noEmit`）零报错；`examples/index.html` 预览页与设计稿逐项对齐。
- [ ] **AI 已退场**：构建仅靠单一 `npm run build:tokens` 命令即可确定性复现，无运行时 AI 依赖。

## Gate 4：第三方组件库主题适配门禁（以 Antd v5 为例）

- [ ] **API 时效核对**：配置写法与当前锁定的 `antd` 主版本 `ConfigProvider` API 一致，未混用旧版本写法。
- [ ] **只映 Seed / 全局 Token**：通过少量 Seed / 全局 Token 让组件库算法自动级联，未暴力枚举映射数百个衍生 Token。
- [ ] **例外可追溯**：仅在级联效果确实不符时使用 `components` 块点对点覆盖，且每条覆盖在核对表中写明了“为何要修”。
- [ ] **单一事实源引用**：每个映射值均 `import` 自 `build/tokens.js` 中的真实 Semantic 导出，零硬编码字面值、零直接引用 Primitive。
- [ ] **双向缺口审计完整**：交付了「组件库有、DS 无对应」与「DS 有、组件库未用上」两张清单，供设计师补齐或确认非漏映。

## Gate 5：版本发布与对外公开门禁

- [ ] **SemVer 契约一致**：新增 Semantic 走 `minor`；改 Primitive 取值走 `major`；重命名/删除 Semantic 走 `major` + 废弃期并在 changelog 写明迁移路径。
- [ ] **脱敏扫描清零（公开仓库专用）**：发布至公开仓库前，全文检索确认零残留内部域名、私密笔记链接、内部项目代称、专有前缀与员工个人信息。
