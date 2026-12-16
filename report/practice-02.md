# 实践 02｜小组组织建仓与 Pi Agent 源码阅读

- 姓名：周家浩
- GitHub：zj818136
- 小组：第 6 组
- 日期：2026-12-17
- 小组代码仓库：<https://github.com/astudytissue/pi-hunnu-2026>
- 实际 clone 地址：`git clone --branch main https://github.com/astudytissue/pi-hunnu-2026.git`
- 本地仓库：`oss-course/pi-hunnu-2026`
- 当前分支：`main`
- 当前提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 环境：PowerShell 5.1、Node.js v24.16.0、npm 11.13.0、Git 2.45.1

## 一、源码获取与来源核对

组长已经把课程仓库 fork 到小组组织 `astudytissue`。下图显示 `astudytissue/pi-hunnu-2026` 是公开仓库，页面标明 forked from `hunnuOpenSourceSoftware2026/pi-hunnu-2026`，当前分支为 `main`。

![小组组织仓库页面](practice-02/group-repo.png)

我在自己的实验目录中确认本地 clone 的信息：

- `origin` 指向 `https://github.com/astudytissue/pi-hunnu-2026.git`；
- 当前分支为 `main`；
- HEAD 为 `c3cc91632d0a1950fb122605b190233f2aa0006e`；
- `git status --short` 为空，没有未提交的源码修改。

![本地仓库信息](practice-02/repo-info.png)

本地 `packages/` 下有 12 个子目录：`agent`、`ai`、`chord`、`codemode`、`coding-agent`、`durable`、`env`、`evals`、`mcp`、`schema`、`telemetry`、`tui`。根构建脚本实际编译其中 11 个模块；`evals` 是评测相关包，不在根构建顺序里，也没有 `build` 脚本。因此下文模块分析表沿用作业给出的 11 个模块，并说明这一差异。

![源码目录与包列表](practice-02/source-tree.png)

## 二、根构建顺序

根 `package.json` 的 `scripts.build` 用 `&&` 依次进入以下目录并执行各包的 `npm run build`：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

根 `package.json` 还声明 `engines.node >=22.19.0` 和 npm workspaces（`packages/*`、`apps/*` 及示例目录）。本次环境使用 Node.js 24.16.0。`build:offline` 使用同样的包顺序，但 `ai` 改为 `build:offline`，复用已经生成的模型目录数据。

## 三、模块功能、构建与直接依赖

下表的“直接依赖”仅统计各包 `package.json` 的 `dependencies` 字段中的内部包，并按目录名书写。11 个模块之间没有内部 `devDependencies`；`evals` 不在根构建路径中，但它作为开发依赖引用了 `pi-ai` 和 `pi-coding-agent`，不画入本次 11 模块图。

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据 |
|---|---|---|---|---|
| `telemetry` | 提供与厂商无关的遥测契约和类型化 schema 工具，为其他包提供事件与观测数据结构。 | `tsc -p tsconfig.build.json`；生成 `dist` 下的 JS 和类型声明。 | 无 | [`packages/telemetry/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/telemetry/package.json)、README |
| `schema` | 不依赖 `eval` 的 JSON Schema 校验库，支持 draft 2020-12 和 draft 7，把 schema 编译成闭包；用于配置、工具参数等校验。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | 无 | [`packages/schema/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/schema/package.json)、README |
| `chord` | 跨进程对象运行时：contracts、documents、store、links、可热重载插件，以及 HTTP、worker、web 和 terminal 客户端。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | `schema`、`telemetry` | [`packages/chord/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/chord/package.json)、README |
| `tui` | 终端 UI 库：差分渲染、同步输出、主屏/备用屏渲染和输入交互等。 | `tsc -p tsconfig.build.json`；生成 `dist`。根构建只执行 TypeScript 编译，`build:native:*` 需另外调用。 | 无 | [`packages/tui/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/tui/package.json)、README |
| `codemode` | 在 QuickJS（WASM）沙箱中运行模型生成的 JavaScript；唯一能力是调用注入的 tools，嵌套工具调用不进入模型上下文。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | 无 | [`packages/codemode/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/codemode/package.json)、README |
| `mcp` | 独立的 Model Context Protocol 客户端，连接 MCP server，并向调用方提供 MCP 工具与资源。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | 无 | [`packages/mcp/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/mcp/package.json)、README |
| `ai` | 统一 LLM API：模型目录与能力数据、provider 配置与认证解析、流式调用、token/成本统计、上下文持久化与模型交接。 | `generate-models` 先联网抓取模型目录并生成 `src/models.generated.ts` 和 `src/providers/data/`；随后 `build:offline` 执行数据检查、`tsc` 并复制 provider 数据到 `dist/providers`。这里生成的是模型元数据，不是大模型权重。 | `schema`、`telemetry` | [`packages/ai/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/ai/package.json)、README |
| `durable` | Pi 的持久化会话、任务和文档运行时；借助 Chord、AI、Codemode 等提供持久化与执行能力。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | `chord`、`ai`、`codemode`、`schema`、`telemetry` | [`packages/durable/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/durable/package.json)、README |
| `env` | Pi Durable 的远程执行环境：通过 SSH 部署的小型 daemon 以及 ExecutionEnv 客户端。 | `tsc -p tsconfig.build.json`；生成 `dist`。`build:daemon` 是独立的 Cargo 构建，不在根 `build` 中执行。 | `chord`、`durable` | [`packages/env/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/env/package.json)、README |
| `agent` | 通用 Agent 核心：agent loop、工具执行、状态管理、传输抽象和附件支持；在调用模型边界把 Agent 消息转换成 LLM Message。 | `tsc -p tsconfig.build.json`；生成 `dist`。 | `ai`、`schema` | [`packages/agent/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/agent/package.json)、[`agent-loop.ts`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/agent/src/agent-loop.ts)、[`agent.ts`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/agent/src/agent.ts) |
| `coding-agent` | 面向编码的 CLI/交互代理：read、bash、edit、write 工具，会话管理，TUI、扩展和命令入口。 | `build:unbundled` 先用 `tsc` 编译、给 CLI 入口加可执行标记并复制主题/模板等资源，然后运行打包脚本生成 bundle；生成 `dist`，并可用 `dist/bundle/cli.js` 运行 CLI。 | `agent`（包名 `@earendil-works/pi-agent-core`）、`ai`、`codemode`、`mcp`、`tui` | [`packages/coding-agent/package.json`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/coding-agent/package.json)、[`cli.ts`](https://github.com/astudytissue/pi-hunnu-2026/blob/main/packages/coding-agent/src/cli.ts) |

## 四、层级与依赖关系图

层级划分依据是“职责 + 直接依赖方向”，不是构建顺序，也不是说上一层只能依赖紧邻的下一层：

- **L1 应用入口层**：`coding-agent`。用户从这里进入 Pi，使用工具和会话。
- **L2 编排/运行时层**：`agent`、`durable`、`env`。负责 Agent 循环、持久化任务和远程执行环境。
- **L3 核心能力层**：`ai`、`chord`、`tui`、`codemode`、`mcp`。提供模型调用、对象运行时、终端界面、沙箱代码和 MCP 客户端等公共能力。
- **L4 基础层**：`schema`、`telemetry`。提供校验和遥测基础。

图中箭头统一为“使用方 → 被依赖方”；边来自 `package.json` 的直接 `dependencies`。例如 `env` 属于编排层，但会直接依赖核心能力层的 `chord`，所以存在跨层的直接边。

![模块依赖图](practice-02/dependency-graph.png)

可编辑图源（Mermaid）：[module-dependencies.mmd](practice-02/module-dependencies.mmd)

```mermaid
flowchart TB
  subgraph L1["L1 应用入口层"]
    CA["coding-agent"]
  end
  subgraph L2["L2 编排 / 运行时层"]
    AG["agent"]
    DU["durable"]
    EN["env"]
  end
  subgraph L3["L3 核心能力层"]
    AI["ai"]
    CH["chord"]
    TU["tui"]
    CM["codemode"]
    MC["mcp"]
  end
  subgraph L4["L4 基础层"]
    SC["schema"]
    TE["telemetry"]
  end
  CA --> AG
  CA --> AI
  CA --> CM
  CA --> MC
  CA --> TU
  AG --> AI
  AG --> SC
  DU --> CH
  DU --> AI
  DU --> CM
  DU --> SC
  DU --> TE
  EN --> DU
  EN --> CH
  CH --> SC
  CH --> TE
  AI --> SC
  AI --> TE
```

## 五、三个问题的回答

### 1. 根目录与子模块的 `npm run build` 分别读取什么、执行什么？

- 根目录的 `npm run build` 读取根 `package.json` 的 `scripts.build`。这个脚本用 `cd packages/<模块> && npm run build` 串起 11 个子包，`&&` 表示前一步成功才继续；它不是 npm 自动给所有项目执行的统一编译。根 `workspaces` 用于 npm 管理工作区依赖，不会把子包自动变成并行构建。
- 每个子包执行时，npm 读取该子包自己的 `package.json` 中的 `scripts.build`。多数包执行 `tsc -p tsconfig.build.json`，由 TypeScript 读取该包构建配置并把源码编译到 `dist`；`ai` 还先运行模型目录生成脚本；`coding-agent` 则由未打包构建和 bundle 打包脚本组成。
- 根 `engines.node` 要求 `>=22.19.0`；实际环境为 Node.js 24.16.0。`npm run build` 成功不代表下载了模型权重；`ai` 生成的是模型/provider 的目录数据。

### 2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序保证“被依赖者先构建”：`schema` 和 `telemetry` 在最前，`chord`/`ai` 在中间，使用它们的 `durable`、`agent` 及最终的 `coding-agent` 在后。实际直接依赖均满足“依赖先于使用方”。

但相邻构建的模块**不一定互相依赖**。例如：

- `chord` 之后构建 `tui`，但 `tui` 没有内部依赖；
- `tui` 之后构建 `codemode`，`codemode` 没有任何内部 Pi 依赖；
- `codemode` 之后构建 `mcp`，两者没有内部依赖关系；
- `mcp` 之后构建 `ai`，但 `ai` 只依赖 `schema`、`telemetry`，不依赖 `mcp`；
- `env` 之后构建 `agent`，而 `agent` 不依赖 `env`；
- 末尾的 `agent` → `coding-agent` 确实有直接依赖。

因此构建顺序是人为编排的依赖安全顺序，不是“相邻包两两相关”的链条；独立包只要排在依赖它的包之前即可。

### 3. 选择一条涉及至少三个模块的依赖路径，说明分工

选择：`coding-agent → agent → ai → schema`。

- `coding-agent`：负责 CLI/交互入口、工具集合和会话管理，把用户请求交给 Agent 核心；它把 `agent`、`ai`、`codemode`、`mcp`、`tui` 等组合起来。
- `agent`：提供通用 Agent 循环、状态与工具执行。`packages/agent/src/agent-loop.ts` 的循环在每一轮把上下文交给模型，并根据返回的 tool call 执行工具、把工具结果再放回上下文。
- `ai`：屏蔽具体模型服务差异，提供模型选择、认证解析、流式调用和 token/成本记录；它不实现具体业务代理逻辑。
- `schema`：为工具参数和配置等提供 JSON Schema 校验，是这条链下端的基础库。

这条路径说明了“入口层 → 循环编排 → 模型能力 → 基础校验”的分工，而不是每个包都直接调用用户界面。

## 六、本人重点分析的模块

我重点查看了 `coding-agent`、`agent` 和 `ai` 这一条主调用链：从 `packages/coding-agent/src/cli.ts` 的入口，到 `packages/agent/src/agent-loop.ts` 的循环，以及 `ai` 的模型目录生成和 provider 配置。其余模块我结合各自的 `package.json`、README 和构建脚本核对了功能与直接依赖，用于完整表格和依赖图。

## 七、小结

1. 这是一个 npm workspaces monorepo；目录名和包名不完全相同（如 `agent` 目录对应 `@earendil-works/pi-agent-core`）。
2. 根构建是显式的顺序脚本，不是 npm 自动递归构建；每个模块的编译语言和打包方式由自己的脚本决定。
3. 依赖应看 `package.json` 的直接依赖，并与构建顺序互相校验；构建顺序相邻并不等于存在依赖。
4. 实际仓库有 12 个包目录，根构建覆盖 11 个；`evals` 不属于这 11 个构建模块，这个差异需要在报告中说明。
5. 图片和 Mermaid 图源都放在本报告所在目录，便于后续团队开发时继续修改。
