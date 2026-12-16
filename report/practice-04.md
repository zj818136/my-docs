# 实践 04｜Pi Agent 的模型调用与运行流程

- 姓名：周家浩
- GitHub：zj818136
- 小组：第 6 组
- 日期：2026-12-17
- 仓库：`oss-course/pi-hunnu-2026`（小组组织仓库）
- Pi 版本：本地源码 1.5.2
- 模型：`deepseek/deepseek-v4-pro`（两次会话相同）

## 一、源码修改

修改文件：`packages/agent/src/agent-loop.ts`。

在工具结果写入 `currentContext.messages` 后增加日志，在调用模型前增加日志：

```diff
@@ -282,6 +282,7 @@ async function runLoop(
 
 				for (const result of toolResults) {
 					currentContext.messages.push(result);
+					console.error("[P4] 工具结果已加入上下文");
 					newMessages.push(result);
 				}
 			}
@@ -409,6 +410,7 @@ async function streamAssistantResponse(
 	const resolvedApiKey =
 		(config.getApiKey ? await config.getApiKey(config.model.provider) : undefined) || config.apiKey;
 
+	console.error("[P4] Agent 即将请求模型");
 	const response = await streamFunction(config.model, llmContext, {
 		...config,
 		apiKey: resolvedApiKey,
```

修改后的行号：

- `console.error("[P4] 工具结果已加入上下文");` 位于第 285 行，紧接 `currentContext.messages.push(result);`。
- `console.error("[P4] Agent 即将请求模型");` 位于第 413 行，紧接其后的第 414 行是 `const response = await streamFunction(...)`。

![工具结果日志位置](practice-04/code-285.png)

![模型请求日志位置](practice-04/code-413.png)

> 上两张是按当前源码的实际行号渲染的文件片段，显示文件名、路径、行号和新增行；由于本机 PowerShell ISE 会把无 BOM 的 UTF-8 文件中的中文按错误编码显示，因此没有把乱码截图作为证据。

## 二、重新编译与启动

在仓库根目录执行：

```powershell
npm run build
```

截图中的构建过程最后完成 `coding-agent` 的 bundle 复制，并返回 `LASTEXITCODE=0`。随后验证了 `packages/coding-agent/dist/bundle/cli.js` 存在，版本为 1.5.2。

![重新编译与退出码](practice-04/build.png)

用于会话的编译产物入口：

```powershell
node .\packages\coding-agent\dist\cli.js --tui-mode regular --model deepseek/deepseek-v4-pro
```

为了在截图中保留两行 stderr 日志，实际运行时把 stderr 重定向到了单独的日志文件（`p4-A.log` / `p4-B.log`）；Pi 的交互界面仍由 stdout 正常显示。截图分别展示命令上下文、Pi 界面和日志原文。

![启动编译产物](practice-04/sessionA-command.png)

![编译产物进入 Pi 界面](practice-04/sessionA-start.png)

## 三、会话 A：直接问答

输入指令：

> 请直接用一句话解释什么是 Git 分支。

本轮没有调用工具（没有 `read` 等工具调用），模型在一次请求中直接回答：

> Git 分支是一个指向某次提交的可移动指针，让你在不影响主线的情况下并行开发。

![会话 A 的输入与回复](practice-04/sessionA-reply.png)

A 的 stderr 日志只有一行 `[P4] Agent 即将请求模型`，说明只进入了 1 轮模型调用；没有出现“工具结果已加入上下文”。

## 四、会话 B：读取文件

目录中的 `practice4.txt` 内容：

```text
实验代号：P4-ZJH-7Q9K
```

输入指令（只给出了文件名，没有在指令中透露代号）：

> 请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。

Pi 的工具记录显示 `read practice4.txt`，最终回复：

> 实验代号是 P4-ZJH-7Q9K。

![会话 B 的输入、read 工具和回复](practice-04/sessionB-reply.png)

## 五、两次会话的日志顺序

将 stderr 日志按实际发生顺序读出：

```text
=== A (direct answer) ===
[P4] Agent 即将请求模型
=== B (read file) ===
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

![A/B 的 P4 日志](practice-04/logs.png)

对照表：

| 会话 | 是否调用工具 | 进入模型调用轮数 | 按顺序的 [P4] 日志 | 最终回复 |
|---|---|---:|---|---|
| A 直接问答 | 否 | 1 | `即将请求模型` | Git 分支是一个指向某次提交的可移动指针，让你在不影响主线的情况下并行开发。 |
| B 读取文件 | 是（`read practice4.txt`） | 2 | `即将请求模型` → `工具结果已加入上下文` → `即将请求模型` | 实验代号是 P4-ZJH-7Q9K。 |

分析与回答：

1. **谁实际读了文件？** 远程模型服务没有直接访问本地文件系统；它只发出 `read` 工具调用。实际执行读取的是本地 tools 层中的 `read` 工具，它从文件系统读取 `practice4.txt`，生成 `toolResult`。
2. **下一轮模型请求多带了什么？** 多带了上一轮 assistant 的 tool call 以及包含文件内容的 tool result；日志中的“工具结果已加入上下文”说明 `currentContext.messages.push(result)` 已经执行，随后循环再次进入模型调用。
3. **日志的意义：** “Agent 即将请求模型”位于 `streamAssistantResponse` 中调用 `streamFunction` 之前；“工具结果已加入上下文”位于 `runLoop` 中工具结果写入 messages 之后。前者按模型调用次数出现，后者按写入上下文的工具结果条数出现。

## 六、运行流程简图

```mermaid
flowchart LR
  U["用户"] --> CA["coding-agent<br/>CLI / TUI / 工具 / 会话"]
  CA --> AG["agent<br/>Agent loop"]
  AG -->|"上下文：system / user / tool results"| AI["ai<br/>LLM API 与 provider 适配"]
  AI -->|"HTTPS 请求"| M[("远程模型服务")]
  M -->|"文本或 toolCall"| AI
  AI --> AG
  AG -->|"执行 read 工具"| R["read 工具<br/>读取 practice4.txt"]
  R -->|"toolResult"| AG
  AG --> CA
  CA --> U
```

可编辑图源：[practice04-flow.mmd](practice-04/practice04-flow.mmd)

解释：

- `coding-agent` 负责交互、工具注册和会话管理，把用户输入交给 Agent。
- `agent` 负责循环：组织上下文 → 请求模型 → 如果回复包含 toolCall，执行工具 → 把结果写回上下文 → 再次请求模型。
- `ai` 负责把 Agent 的上下文转换为 provider 请求，完成认证、流式调用和 token/cost 记录。
- 远程模型服务只接收请求并返回文本或 toolCall；本地文件读取由本地 `read` 工具完成。
- A 没有工具步骤，因此只有一次“Agent 即将请求模型”；B 多了本地 read 以及其后的第二次模型调用。

## 七、遇到的问题与解决

1. **stderr 日志不在 TUI 对话区**：`console.error` 写入 stderr，Pi 的交互界面重绘时会覆盖终端上之前的普通输出。解决方式是为会话把 stderr 重定向到文件，再按 UTF-8 读取，保留完整的两类日志并截图。
2. **目录联接路径导致构建类型冲突**：尝试用目录联接（junction）缩短控制台显示路径时，`durable` 的 `tsc` 把同一份 `pi-ai` 识别成两个不同路径的类型，报 `TS2322`/`TS2769`。改回实际仓库路径构建后成功。这说明 monorepo 构建时应使用真实的仓库路径，避免同一包的源路径类型身份不一致。
3. **PowerShell 5.1 的 stderr 重定向包装**：使用 PowerShell 的 `2>` 时，stderr 会带 `NativeCommandError` 包装；为得到干净日志，改用 `cmd /c "node ... 2> log"` 让 cmd 进行 stderr 重定向。最终日志中按实际顺序看到两类 [P4] 行。

## 八、小结

- 两行日志把“模型请求前”和“工具结果写回上下文后”两个关键生命周期位置标了出来，因此仅看日志就能推断模型调用轮数和工具使用情况。
- 直接问答不需要工具，只要 1 轮模型调用；读取文件需要至少 2 轮，中间多了 `read` 工具的真实执行和 tool result 写回。
- Agent 循环是“模型调用 → 工具调用 → 工具结果回填 → 再调用模型”的迭代过程，而不是一次请求就结束。
