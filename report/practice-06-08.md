# 实践 06–08 小组项目记录（第 6 组）

- 日期：2026-12-18
- 小组仓库：<https://github.com/astudytissue/pi-hunnu-2026>
- 需求 Issue：#2 <https://github.com/astudytissue/pi-hunnu-2026/issues/2>
- 项目看板：<https://github.com/orgs/astudytissue/projects/1>
- 功能 PR：#1 <https://github.com/astudytissue/pi-hunnu-2026/pull/1>
- 我的实践 07 任务：#3 <https://github.com/astudytissue/pi-hunnu-2026/issues/3>
- 我的实践 07 课程仓库 Issue：#741 <https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/741>

> 当前状态：周家浩负责的实践 07 实现与 PR 已完成；PR 经独立验证和评审后由组长合入 `main`，固定交付 tag 为 `v1-session-files`。实践 08 小组验收材料已提交到课程仓库 Issue #763，需求 Issue #2 已关闭。

## 一、实践 06：需求分析

课程版 Pi 基线提交为 `c3cc91632d0a1950fb122605b190233f2aa0006e`（CLI 1.5.2）。实践 06 的需求分析已由组长汇总并定稿在 `main` 的 [practice/06-session-files-requirements.md](https://github.com/astudytissue/pi-hunnu-2026/blob/main/practice/06-session-files-requirements.md)，同时提交为需求 Issue #2。

功能目标：新增项目级扩展 `/session-files`，在当前会话分支中按规范化文件路径汇总成功执行的 `read`、`edit`、`write` 工具调用次数，帮助使用者复核本会话涉及了哪些文件。

现状和需求结论：

- `/session` 只有消息、工具调用总数、token、费用等汇总，不显示文件路径；
- `/export` 导出整个会话，信息完整但对“只看文件清单”的场景太长；
- `git status` / `git diff --stat` 只看工作树，无法看到只读过哪些文件，也不适用于非 Git 目录；
- 新命令只读：不调用模型、不追加会话记录、不写文件；
- 范围只包括当前会话分支中成功完成的直接 `read`/`edit`/`write` 调用，不统计 shell、grep、codemode 等间接操作。

验收条件：

1. 成功 `read` + `edit` `demo.txt` 后，显示 `demo.txt — read×1, edit×1`；
2. 空会话显示 `No successful read/edit/write file operations in this session branch.`，失败的 `read`/`edit` 不进入清单；
3. `/session`、`/export` 原有功能不受影响，工作区文件不被修改。

## 二、实践 07：分工、实现与我的贡献

### 2.1 小组分工

| 任务 Issue | 负责人 | 内容 |
|---|---|---|
| #3 | 周家浩 `zj818136` | 实现 `/session-files` 扩展并提交功能 PR |
| #4 | 刘子瑜 `Liuziyu0714` | 在课程版 Pi 上独立执行正常、空会话、失败调用用例，并在 PR 留下评审 |
| #5 | 朱家豪 `Zhu20060529` | 执行 `/session`、`/export` 和工作区无改动回归，补充运行说明并在 PR 留下评审 |

### 2.2 实现方式

在 `.pi/extensions/session-files.ts` 中注册项目级扩展：

- 通过 `pi.registerCommand("session-files", ...)` 注册 `/session-files`；
- 通过 `ctx.sessionManager.getBranch()` 读取当前会话分支；
- 扫描 assistant 消息的 `toolCall` 块，记录 `read`/`edit`/`write` 的 `toolCallId`、工具名和路径；
- 扫描 `toolResult`，只保留 `isError=false` 的调用；
- 用 `path.resolve(cwd, rawPath)` 规范化路径并按文件汇总 `read`/`edit`/`write` 次数；
- 用 `ctx.ui.notify` 显示清单，没有操作时显示空会话提示。

扩展不注册新工具、不发送模型请求、不追加上下文，也不写磁盘。相对路径以当前工作目录显示，工作目录外路径显示绝对路径；Windows 下按不区分大小写路径去重。

### 2.3 验证结果

正常用例中让 Pi 成功读取并编辑 `demo.txt`，运行 `/session-files` 输出：

```text
Files touched in this session branch (1):
demo.txt — read×1, edit×1
```

空会话和失败调用都会输出空会话提示。`/session` 仍能显示原统计，执行 `/session-files` 不增加会话消息数或费用。完整验证记录和截图见 [practice/07-session-files-verification.md](https://github.com/astudytissue/pi-hunnu-2026/blob/main/practice/07-session-files-verification.md)。

![正常用例](https://raw.githubusercontent.com/astudytissue/pi-hunnu-2026/main/practice/07-session-files/session-files-normal.png)

### 2.4 PR 状态

PR #1 已同步 `main` 并完成评审，组长 maplen1ght 于 2026-12-18 将其合入，功能合并提交为 `babee3bd6e1fb683a14cdc15e57f485a2975af34`。PR 描述中的版本信息、复现步骤和测试结果已按组长提供的模板更新。刘子瑜在任务 #4 完成正常、空会话、失败调用用例的独立验证；朱家豪在任务 #5 完成 `/session`、`/export`、工作区无改动回归和 PR 评审；组长确认后合并。

## 三、实践 08：验收

实践 08 要求选定固定的小组交付版本，由非主要实现者在课程版 Pi 上独立复验，并把验收记录提交到课程仓库。

- 课程版基线：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 固定交付版本：tag `v1-session-files`，指向 `e0056d8d62fba8d4255a4568ed50234e0659c611`；功能合入提交 `babee3bd6e1fb683a14cdc15e57f485a2975af34`
- 交付说明与运行步骤：小组仓库 [README.md](https://github.com/astudytissue/pi-hunnu-2026/blob/v1-session-files/README.md) 的“小组交付”一节
- 独立验证：刘子瑜在任务 #4 完成正常/空会话/失败调用验证，朱家豪在任务 #5 完成回归验证；记录分别见 [任务 #4](https://github.com/astudytissue/pi-hunnu-2026/issues/4#issuecomment-7844741395)、[任务 #5](https://github.com/astudytissue/pi-hunnu-2026/issues/5#issuecomment-7845350212)
- 课程仓库小组验收 Issue：[#763](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/763)
- 需求 Issue #2 已补充验收结论并关闭，Project 状态为 Done。

## 四、知识点

### 4.1 为什么用 Pi 扩展接口而不是改核心代码

`/session` 本身已有统计逻辑，但新增文件维度不需要改变模型、工具执行器或会话格式。扩展接口提供了命令注册、会话分支读取和 UI 通知等能力，适合实现只读的视图；这样不会影响核心 CLI 的回归行为，也便于组员独立复验。

### 4.2 会话分支和工具调用配对

一条 assistant 消息可以包含多个 `toolCall` 块，每个调用有唯一 `toolCallId`；工具执行结束后，会话中会出现对应的 `toolResult`。扩展分别记录调用和结果，再用 `toolCallId` 配对，只有存在成功结果的调用才计入。这样可以排除报错或不存在的文件，也不会把模型“请求调用”和“实际成功”混为一谈。

### 4.3 组内分工与验收关系

需求 Issue 固定用户问题和验收条件；任务 Issue 把实现、独立验证、回归与文档拆开；功能 PR 由作者提交，非作者在课程版 Pi 上复验并留下评审；最后由组长合并并完成实践 08 验收。这样的分工使每条贡献都有可追溯的 Issue、PR、评审和固定交付版本。

## 五、验收与贡献证据

- 个人实践 07 课程仓库 Issue：[#741](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/741)，已补充评审和合并记录；
- 功能 PR：[#1](https://github.com/astudytissue/pi-hunnu-2026/pull/1)，已合入 `main`；
- 朱家豪评审：[PR #1 review](https://github.com/astudytissue/pi-hunnu-2026/pull/1#pullrequestreview-6413379522)；
- 组长确认：[PR #1 review](https://github.com/astudytissue/pi-hunnu-2026/pull/1#pullrequestreview-6413698700)；
- 小组课程验收材料：[Issue #763](https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/763)。
