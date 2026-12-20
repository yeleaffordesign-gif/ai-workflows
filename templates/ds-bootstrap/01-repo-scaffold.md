# 01 · 创建 Repo 骨架

| 字段 | 值 |
| --- | --- |
| 阶段 | Repo |
| 频次 | 一次性（once time） |
| 摘要 | 在已有产品代码的活仓库根目录下搭 `design-system/` 空骨架，不碰产品代码 |

## Prompt

```text
你已连接我的 GitHub 仓库 {{owner/repo}}——这是一个**已有产品代码的活仓库**。
任务：在仓库根目录下新建 design-system/ 目录，按设计系统标准结构一次性搭出
空骨架。只建目录和占位文件，不填真实 token、不写组件逻辑，**不碰产品任何代码**。

【位置铁律】
- 所有内容都建在仓库根目录的 design-system/ 下，和产品的 src/ 平级。
- 不许散在仓库根目录、也不许塞进 src/ 里面。

【要搭的骨架】
design-system/
  tokens/                  # 从 Figma 导出的 DTCG JSON，导出产物、禁止手改
    primitive/
      primitive.json     # 空 DTCG 骨架：{ "$description": "primitive 原子字面值（Figma 导出）" }
                         # 内部按 color / dimension / font 嵌套分组，不拆多文件
    semantic/
      semantic.json      # 空骨架，注明：$value 用 alias 引用 primitive（如 {color.gray.100}），不写死
    component/
      .gitkeep           # 占位，组件级 token 以后再加
  build/
    .gitkeep             # 再派生产物目录，禁止手改；tokens.css 由 Style Dictionary 编译生成
  components/
    .gitkeep             # 组件库，每组件一个文件夹（button/ 等），以后再填
  README.md              # 见下方内容要求

【README.md 要写清】
- **真源与派生边界（务必按此顺序写清三级）**：
    · 唯一真源是 **Figma variables**（token 的增改在 Figma 里做）。
    · tokens/ 是**从 Figma 导出的 DTCG 产物**，禁止手改。
    · build/ 是**由 tokens/ 编译出的再派生产物**，禁止手改。
    → 一句话：Figma（真源）→ 导出 → tokens/（产物·只读）→ 编译 → build/（再派生·只读）→ 产品消费。
- **改 token 的正确流程（四步）**：
    1. 在 Figma variables 里改（唯一改动入口）；
    2. 用 Token Studio 导出，覆盖 design-system/tokens/ 下对应 JSON，并 commit（附一句变更说明）；
    3. 跑 Style Dictionary 编译，生成 design-system/build/tokens.css；
    4. 产品消费 build/tokens.css，组件自动跟着变。
- **禁止事项**：不许手改 tokens/ 与 build/ 下任何文件（它们都是派生产物）；
  改动只能从 Figma 发起，绝不在 repo 侧对着 JSON/CSS 盲改。
- 组件铁律：只接 var(--token)，代码里不许出现 hex / 硬编码 px。
- 命名遵循 name-is-contract。
- 消费方式：产品侧引用 design-system/build/tokens.css（相对仓库根的路径）。
- 单向依赖铁律：design-system/ 自成一体，只被产品引用，**绝不反向 import
  产品的任何业务组件/常量**——为将来能拎出去独立成 repo 预留。

【空 JSON 骨架格式】
token 只有两个文件：design-system/tokens/primitive/primitive.json 与 design-system/tokens/semantic/semantic.json，
与 Figma 的 primitive set / semantic set 一对一，别按品类拆成多文件。
每个 token 文件给合法的 DTCG 空结构（带 $description 说明该文件放什么），
保证是合法 JSON、能直接被后续导出覆盖，不要塞示例值。

【执行约束】
1. 只在 design-system/ 目录内创建文件；**绝不修改、移动、删除产品任何现有
   文件**（含 src/、package.json、构建配置、路由等）。
2. 不要把 DS 的编译步骤接进产品的构建流程；立骨阶段 DS 保持惰性、不与产品联动。
3. 若 design-system/ 下已存在同名文件：先给我看差异，等我确认再动，别覆盖。
4. 一条干净 commit，信息如 "chore: scaffold design-system structure"。
5. 完成后汇报：建了哪些文件、commit 链接、以及下一步该往哪个文件填什么。
```
