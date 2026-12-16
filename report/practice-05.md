# 实践 05｜Pi Agent 工具调用与会话恢复

- 姓名：周家浩
- GitHub：zj818136
- 小组：第 6 组
- 日期：2026-12-17
- 仓库：`oss-course/pi-hunnu-2026`
- 本地构建版本：Pi 1.5.2
- 模型：`deepseek/deepseek-v4-pro`

> 作业文档把报告文件名写成了 `practive-05.md`，这里按要求使用该文件名，并另留一份 `practice-05.md` 方便检索。两份内容相同，图片放在 `practice-05/` 目录。

## A. 单轮交互与 read 工具（复用实践 04 的运行环境）

工作目录中的 `handoff.txt`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-8351
```

运行本地构建产物：

```powershell
node .\packages\coding-agent\dist\cli.js --tui-mode regular --model deepseek/deepseek-v4-pro
```

输入指令：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

观察结果：Pi 发出了 `read handoff.txt` 工具调用，模型最终回答：

> handoff.txt 内容如下：
>
> - 待办：补充 README 的启动说明
> - 启动命令：`npm run demo -- --profile river-8351`

![A 阶段读取 handoff.txt](practice-05/p5_A_handoff.png)

这一轮用户输入触发了两次模型请求（一次产生 `read` toolCall，一次读取结果后生成最终回答），P4 日志也记录了：`[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型`。文件确实被执行了读取，而不是模型凭空猜测。

## B. 退出并比较“恢复旧会话”和“新建会话”

### B1. 使用 `-c` 恢复原会话

结束 A 阶段的 Pi 进程后，在同一个仓库目录重新启动，并加上 `-c`（`--continue`）：

```powershell
node .\packages\coding-agent\dist\cli.js -c --tui-mode regular --model deepseek/deepseek-v4-pro
```

恢复后的终端中可以看到 A 阶段的提问、`read handoff.txt` 记录和启动命令回复。

![恢复旧会话的历史](practice-05/p5_resume_history.png)

接着输入同一段要求：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

回答（没有重新调用工具）：

> 根据本次会话中唯一可用的信息（handoff.txt），README 启动说明草稿如下：
>
> ```markdown
> ## 启动
>
> 运行以下命令启动演示：
>
> npm run demo -- --profile river-8351
> ```
>
> 缺少的信息：handoff.txt 只给出了这一条命令，没有说明 demo 具体做什么、`--profile river-8351` 参数含义、前置依赖（如是否需要先 `npm install`），因此以上草稿仅包含启动命令本身，未补充这些上下文。

![恢复会话后的回答](practice-05/p5_resume_reply.png)

### B2. 使用 `/new` 新建会话

在恢复后的 Pi 中输入 `/new`，界面出现 `New session started`；聊天历史被清空。

![使用 /new 新建会话](practice-05/p5_new_session.png)

输入与 B1 完全相同的要求。模型回答：

> 我无法完成这个任务。
>
> 本次会话中没有任何“交接单”或启动命令的信息，也没有此前的待办内容可供引用。要起草这条 README 启动说明，我需要至少知道：
>
> 1. 交接单里记录的完整启动命令（以及运行目录、环境变量、端口等上下文）
> 2. README 中准备插入该说明的位置或现有章节结构
>
> 请把交接单原文或其中的启动命令贴过来，我再据此起草。

![新建会话后的回答](practice-05/p5_new_reply.png)

### B3. 两种情况的对比

| 情况 | 启动/操作 | 是否会看到 A 的历史 | 用户追问后有无工具调用 | 回答是否包含完整启动命令 |
|---|---|---|---|---|
| 恢复旧会话 | `node ... dist/cli.js -c` | 是，恢复了 A 的 messages | 没有重新调用工具 | 是，包含 `npm run demo -- --profile river-8351` |
| 新建会话 | 输入 `/new` 后提问 | 否，新会话聊天历史为空 | 没有调用工具 | 否，说明缺少交接单和命令 |

结论：`-c` 的恢复效果来自会话历史被重新加载；`/new` 只创建空会话。模型本身不会“记住”上一个进程或另一个会话的聊天内容。

## 图 1：单轮工具调用的代码级时序图

![图1 单轮工具调用时序图](practice-05/practice05-figure1.png)

可编辑图源：[practice05-figure1.mmd](practice-05/practice05-figure1.mmd)

图中对应的源码位置：

- **输入入口**：`packages/coding-agent/src/modes/interactive/interactive-mode.ts` 的 `setupEditorSubmitHandler()` 设置 `defaultEditor.onSubmit`。主循环通过 `getUserInput()` 取得输入后执行 `this.session.prompt(userInput)`。
- **会话到 Agent**：`packages/coding-agent/src/core/agent-session.ts` 的 `prompt()` 处理用户输入；其运行流程最终调用 `this.agent.prompt(messages)`。
- **Agent 循环**：`packages/agent/src/agent.ts` 的 `prompt()` → `runPromptMessages()` → `runAgentLoop()`；`packages/agent/src/agent-loop.ts` 的 `runLoop()` 负责多轮循环。
- **模型请求边界**：`agent-loop.ts` 的 `streamAssistantResponse()` 调用 `streamFunction(config.model, llmContext, ...)`；`packages/coding-agent/src/core/sdk.ts` 用 `setDefaultStreamFn(streamSimple)` 安装默认实现。`ai` 的 provider 适配器再通过 HTTPS 请求远端模型服务，并流式返回 assistant 内容或 toolCall。
- **工具执行**：`runLoop()` 提取 `toolCalls` 后调用 `executeToolCalls(...)`；coding-agent 的 `read` 工具定义在 `packages/coding-agent/src/core/tools/read.ts`。
- **文件读取方式**：`read` 工具的 `execute` 在文本路径上先调用 `resolveReadPathAsync()`、`ops.access()`，然后检查 `isStreamableRange(offset, limit)`。对本例的 `handoff.txt` 没有指定 offset/limit，`isStreamableRange(undefined, undefined)` 为 true，且默认 operations 提供 `createReadStream`，因此走 `selectLinesFromStream(ops.createReadStream(...))` 的流式读取路径；只有在没有 `createReadStream` 或范围参数不适合流式读取时才使用 `selectLinesFromBuffer(await ops.readFile(...))` 的整文件 Buffer 路径。
- **工具结果回填**：`runLoop()` 中对每个结果执行 `currentContext.messages.push(result)`，随后进入第二轮 `streamAssistantResponse()`。
- **显示回复**：`interactive-mode.ts` 的 `subscribeToAgent()` 订阅 `AgentSession` 事件并调用 `handleEvent(event)`；其中 `message_update` 更新流式组件，`message_end` 调用 `updateContent(...)` 完成最终显示，用户因此在终端看到回复。

## 图 2：恢复旧会话与新建会话的对照

![图2 恢复和新建会话对照](practice-05/practice05-figure2.png)

可编辑图源：[practice05-figure2.mmd](practice-05/practice05-figure2.mmd)

源码与行为的对应：

- **恢复旧会话**：`packages/coding-agent/src/main.ts` 中 `createSessionManager()` 遇到 `parsed.continue` 为 true 时调用 `SessionManager.continueRecent(cwd, sessionDir)`。创建运行时后，`sdk.ts` 通过 `sessionManager.buildSessionContext()` 检查并恢复历史 messages；因此下一次 `Agent.prompt` 的上下文中包含 A 阶段的 system、用户消息、toolCall、toolResult 和 assistant 回复。本实验恢复了 A 的历史，所以模型知道 `handoff.txt` 中的启动命令，且没有重新读文件。
- **新建会话**：`/new` 由 `interactive-mode.ts` 的分支识别，调用 `handleClearCommand()`；它通过 `runtimeHost.newSession()` 创建会话。`agent-session-runtime.ts` 的 `newSession()` 使用 `SessionManager.create(cwd, sessionDir)` 创建空历史会话。下一次追问只带 system 消息和这次新提问，所以模型无法回答交接单的内容。

## 源码阅读结论

1. 一次用户输入是一轮交互，但 Agent 内部可以发生多次模型调用；当模型返回 toolCall 时，工具结果会写回上下文并触发新的模型请求。
2. `read` 工具对本例文本采用流式读取路径（`selectLinesFromStream` + `createReadStream`），不是默认的整文件 Buffer 读取；流式路径仍会把选中的输出文本保存在内存中以完成截断和返回。
3. `-c` 通过 `SessionManager.continueRecent` 恢复同一会话的消息历史；`/new` 通过 `SessionManager.create` 创建新会话，模型只能看到新会话自己的上下文。
