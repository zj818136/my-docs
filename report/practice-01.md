# 实践 01｜Pi Agent 安装与基础使用

- 姓名：周家浩
- GitHub：zj818136
- 日期：2026-12-17
- 环境：Windows 11、Windows PowerShell 5.1（Windows Terminal）、Node.js v24.16.0、npm 11.13.0、Git 2.45.1
- 安装方式：`npm install -g --ignore-scripts @earendil-works/pi-coding-agent`，安装版本 Pi 1.10.0

> 说明：本机访问官方安装地址 `https://pi.dev/install.ps1` 时 HTTP 下载失败，因此采用 Pi 官方 README 给出的 npm 安装路径。安装的是 Pi 客户端，不是本地大模型权重。

## 一、安装与启动

安装完成后在 `oss-course/pi-test` 目录启动。截图显示了当前工作目录 `pi-test`、Pi 版本 1.10.0，以及首次启动尚未配置模型时的提示“No models available”。

![S1a 当前目录与版本](practice-01/S1a-version-cwd.png)

![S1b Pi 启动](practice-01/S1b-pi-started.png)

## 二、配置模型并完成会话

模型凭据通过环境变量方式提供，没有把 API Key 写进报告或截图。配置后 Pi 可用模型包括 `deepseek-v4-pro` 和 `deepseek-flash`。

发送“请只回复：OK”，模型回复“OK”，并且模型选择器中当前模型为 `deepseek-v4-pro`。

![S2 提示与回复](practice-01/S2-prompt-reply.png)

![S2 当前模型信息](practice-01/S2-model-info.png)

另外，为完成下面的图片输入任务，在用户级 `models.json` 中配置了一个兼容 OpenAI Chat Completions 的视觉模型提供方，模型为 `gpt-6.1-sol`（声明 `input: ["text", "image"]`）。这属于模型配置的一部分，没有使用或提交任何密钥内容。

## 三、切换模型与思考级别

1. 模型切换：从 `deepseek-v4-pro` 切换到 `deepseek-flash`。切换后回复中出现 `Model: deepseek-flash`，并继续做了一次短问答，说明会话在新模型上仍正常。
2. 思考级别切换：Pi 的 `/thinking` 菜单原来勾选 `high`（deep reasoning）；改为 `low` 后，会话返回 `Thinking level: low`。菜单中还列出了 `off`、`low`、`high`、`max`。

![S3 切换前模型](practice-01/S2-model-info.png)

![S3 切换后的模型](practice-01/S3-after-model.png)

![S3 切换后继续问答](practice-01/S3-after-model-chat.png)

![S3 思考级别 high](practice-01/S3-thinking-before.png)

![S3 思考级别 low](practice-01/S3-thinking-after.png)

选择依据：简单问答、格式确认和短提示属于低复杂度任务，使用较低的思考级别可以减少等待时间和 token 消耗；分析源码、比较方案和调试错误这类任务再使用较高思考级别。较高思考级别并不保证答案一定更好，会增加时间与用量。

## 四、文件引用与图片输入

### A. 使用 @ 引用代码文件

在 `pi-test/hello.py` 中准备：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在 Pi 输入框输入 `@`，候选列表出现 `hello.py`，选中后输入框显示 `@hello.py`，然后提问解释文件功能。Pi 调用 `read` 读取文件，回答中说明了 `add(a, b)` 返回两数之和，`add(2, 3)` 得到 5 并打印。

![S4 @ 候选](practice-01/S4-at-candidates.png)

![S4 选中 @hello.py](practice-01/S4-at-selected.png)

![S4 文件解释回复](practice-01/S4-file-explain.png)

### B. 粘贴图片

准备一张 200×200 的小图片：白色背景、蓝色方块、黑色数字 7。

![S5 原始小图片](practice-01/S5-original-blue7.png)

在 Pi 输入区按 `Alt+V` 粘贴剪贴板图片，Pi 将图片保存为临时文件路径并插入输入框，随后提问“请描述图片中的颜色、形状和数字”。

实际踩坑：先使用 `deepseek-flash` 时，虽然模型目录标记为支持图片，模型在会话中表示看不到图片，并尝试用 `read`/Python 分析像素。这不算完成图片输入任务。改用具有图片输入的 `gpt-6.1-sol` 后，模型能读取图片并正确回答：白色背景、蓝色正方形、黑色数字 7。

![S5 粘贴图片后的输入](practice-01/S5-image-pasted.png)

![S5 图片识别回复](practice-01/S5-image-reply.png)

结论：模型是否支持图片不能只看模型列表的标记，要在真实会话里验证；图片输入需要具备视觉能力的模型。

## 五、安装并使用插件

选用插件：`pi-web-access`（npm 包 `pi-web-access`，版本 0.48.0）。

- 作用：给 Pi 提供网页搜索、网页内容抓取/解析等工具。
- 安装命令：`pi install npm:pi-web-access`
- 配置：`pi-web-access` 的基础搜索支持零配置；本次只用 `fetch` 抓取页面，没有额外配置 API Key。
- 验证：安装后退出已运行的 Pi，重新运行 `pi`，启动信息出现 `[Extensions] pi-web-access:dist`。

![S6 安装插件](practice-01/S6-plugin-install.png)

![S6 重启后加载扩展](practice-01/S6-extension-loaded.png)

试用：让 Pi 获取 `https://example.com` 的页面标题，Pi 调用 `fetch` 工具读取页面并回答 `Example Domain`。

![S6 web fetch 调用结果](practice-01/S6-web-fetch.png)

> 可选任务“让 AI 安装 PPT Skill”本次没有做；只完成了实践 01 的必做部分。

## 六、小结与知识点

1. Pi 是终端里的 AI 编码代理：模型提供方、会话、工具调用、会话持久化、扩展和技能共同组成工作流。
2. `/login` 或环境变量用于提供模型认证；环境变量适合自动化、便于隐藏密钥；`auth.json` 不能提交。
3. `/model` 切换模型，`/thinking` 或 Shift+Tab 调整思考级别；模型列表和底部状态用于确认当前状态。
4. `@文件` 是文件引用语法，会把文件提供给模型；候选列表选中后才算完成引用。
5. 图片输入要求模型真正支持视觉输入；模型目录标记需要实际调用验证。
6. Extension（插件）扩展工具/命令/界面；Skill 是特定任务的操作说明和资源文件，两者不是一回事。
7. Pi 的扩展可以远程/本地安装；本实践通过 npm 安装并在重启后验证加载，而不是只看安装命令的输出。
