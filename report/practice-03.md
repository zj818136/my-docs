# 实践 03｜Pi Agent 源码获取、依赖安装与本地编译

- 姓名：周家浩
- GitHub：zj818136
- 小组：第 6 组
- 日期：2026-12-17
- 小组仓库：<https://github.com/astudytissue/pi-hunnu-2026>
- 本地路径：`oss-course/pi-hunnu-2026`
- 分支 / 提交：`main` / `c3cc91632d0a1950fb122605b190233f2aa0006e`

## 一、环境检查

实际版本：

```text
Node.js  v24.16.0
npm      11.13.0
Git      git version 2.45.1.windows.1
```

![环境版本](practice-03/env-versions.png)

课程要求根项目 Node.js 为 `>=22.19.0`，并建议使用 Node.js 24 LTS。本次 Node.js 24.16.0 满足要求，因此没有再切换 Node 版本；npm 随 Node.js 安装。

## 二、源码获取与版本确认

小组仓库属于组织 `astudytissue`，是课程仓库的 fork；我本地 clone 的 `origin` 指向小组仓库，当前在 `main`，HEAD 为 `c3cc91632d0a1950fb122605b190233f2aa0006e`，`git status --short` 为空。

![小组组织仓库](practice-03/group-repo.png)

![本地 clone 信息](practice-03/repo-info.png)

源码根目录和 `packages/` 下的目录：

![源码目录](practice-03/source-tree.png)

实际 clone 地址：

```powershell
git clone --branch main https://github.com/astudytissue/pi-hunnu-2026.git
```

## 三、阅读根配置：Node 要求与构建命令的来源

- Node.js 版本要求来自根 `package.json` 的 `engines.node`，本次值为 `>=22.19.0`。
- `npm run build` 的宏命令来自根 `package.json` 的 `scripts.build`；它只是 npm 读取并执行的脚本名对应的命令，实际编译由脚本里的 `tsc`、模型目录生成脚本和打包脚本完成。
- 为了截图显示完整，下面把根 `scripts.build` 按 `&&` 拆成多行；它本质是一个 PowerShell 中顺序执行的长命令。根脚本依次进入 11 个包；子包执行时又读取自己的 `package.json` 中的 `scripts.build`。

![根配置](practice-03/config.png)

实际检查时，根 `scripts.build` 的包顺序为：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

根 `package.json` 还使用 npm workspaces 管理 `packages/*` 等目录，并设置了 `build:offline` 变体（`ai` 包不重新联网生成模型目录）。`ai` 首次构建会抓取 models.dev、OpenRouter 等模型目录数据并生成源码；它生成的是模型配置/能力元数据，不是大模型权重。

## 四、安装项目依赖

在仓库根目录执行：

```powershell
npm install --ignore-scripts
```

- 没有 `-g`，安装的是当前仓库的依赖和开发工具，写入仓库的 `node_modules`，并链接工作区的本地包。
- `--ignore-scripts` 跳过安装阶段的 `postinstall`、`prepare` 等生命周期脚本；并不阻止之后手动执行 `npm run build`。
- 本次安装结束的汇总和退出码见截图：`INSTALL_EXIT=0`。输出中的 `npm warn Unknown project config "min-release-age-exclude"` 是配置警告，不是安装失败；依赖审计显示 `8 vulnerabilities (1 moderate, 5 high, 2 critical)`。这些是依赖树审计结果，不能直接等同于构建失败，也不应贸然执行 `npm audit fix --force`，因为它可能改变课程锁定的依赖版本。

![依赖安装结束输出](practice-03/install.png)

安装首次运行时也出现过 `deprecated prebuild-install`、`deprecated node-domexception` 之类的弃用提示；它们属于警告，命令仍然成功结束。

## 五、本地编译、产物和版本验证

按课程要求执行完整构建：

```powershell
npm run build
```

本次构建成功，退出码为 0，日志最后一段显示：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

为了确认不是只有某个子包成功，我又验证了根构建的最终入口和版本：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
node .\packages\coding-agent\dist\bundle\cli.js --version
```

结果分别为 `True` 和 `1.5.2`。同时截图中的 `BUILD_EXIT=0` 是整条 `npm run build` 结束后的退出码。

![完整构建的结尾与产物验证](practice-03/build.png)

后续只要模型目录数据仍有效，可使用根目录的 `npm run build:offline` 重新编译；本次首次构建时联网成功，不需要使用离线命令。

## 六、启动本地源码版本并完成会话

源码入口：

```powershell
.\pi-test.bat --version
.\pi-test.bat --tui-mode regular
```

![本地源码版本检查](practice-03/source-version.png)

`pi-test.bat` 调用的 `pi-test.ps1` 最终执行 Node 并使用 `packages/coding-agent/src/experimental/source-resolver.ts` 加载源码入口 `packages/coding-agent/src/cli.ts`。我在仓库根目录启动，工作目录和脚本加载的资源都属于本次 clone 的小组仓库，因此可以确认运行的是本地源码，而不是全局安装的 `pi`。界面显示版本 `1.5.2`，也提示已有全局新版本 `1.10.0` 可用；这正是本地源码版本较旧的证据之一。

![本地源码启动信息](practice-03/source-start.png)

本地源码版默认与全局 Pi 共用 `~/.pi/agent` 用户配置，因此已有模型凭据/模型配置可以复用；共享配置不代表运行的是全局程序。启动后我在界面中提问：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

模型回复：

> 源码是人类可读的、用编程语言写成的原始文本，而编译产物是编译器将源码翻译、优化后生成的机器可直接执行（或更接近执行）的二进制或中间文件。

![本地源码会话](practice-03/source-session.png)

源码入口与 `dist/bundle/cli.js` 入口的适用场景：

- `.\pi-test.bat`：开发调试时用，直接加载 `src` 下的 TypeScript 源码和项目上下文，改代码后很快能验证；不依赖先打包。
- `node .\packages\coding-agent\dist\bundle\cli.js`：构建验证/分发时用，运行的是打包后的产物，更接近用户拿到的 CLI；不用于直接修改源码后的调试。
- 要验证“当前源码是否真的能编译并运行”，应先 `npm run build`，再检查 `dist/bundle/cli.js` 存在并用它运行 `--version`；要验证“我改的源码生效了”，则用 `.\pi-test.bat` 启动源码版。

## 七、遇到的问题与解决

1. **Node 版本与依赖要求**：根项目要求 `>=22.19.0`，某些旧依赖可能触发 `EBADENGINE`。本次直接使用 Node.js 24.16.0，安装日志中没有引擎版本错误，因此不需要切换 fnm。
2. **安装警告和漏洞审计**：安装输出了弃用提示、未知配置警告和 8 个依赖审计告警，但退出码为 0。我的处理是记录并区分“警告/审计结果”和“导致命令失败的错误”，没有执行 `npm audit fix --force`，避免改变锁文件。
3. **首次构建需要联网生成模型目录**：`npm run build` 进入 `ai` 包时会抓取模型目录数据，所以构建比单纯的 `tsc` 慢；如果断网，首次构建可能失败。已在联网状态完成首次构建，后续可改用 `npm run build:offline`。
4. **输出太长导致终端看不到退出码**：完整构建日志远超一屏，直接在终端里容易只看到中间某个子包的日志。处理方式是把完整输出重定向到日志文件，再查看最后一段并打印 `$LASTEXITCODE`，同时独立验证入口文件和 `--version`；这样才能证明整个根构建成功，而不是只证明某个子包成功。
5. **源码与编译产物的区别**：我通过源码入口 `.\pi-test.bat` 和 `dist/bundle/cli.js` 两个入口分别理解开发态与构建态；在报告中明确区分“启动本地源码”和“运行构建后的 bundle”。

## 八、小结

- `npm install --ignore-scripts` 只装依赖，不执行安装脚本；`npm run build` 才触发项目定义的编译/生成/打包。
- 根构建是顺序执行的宏命令；每个子包的构建方式由自己的脚本决定。
- 本次成功验证：退出码 0、`dist/bundle/cli.js` 存在、`--version` 输出 `1.5.2`，并通过 `.\pi-test.bat` 实际启动了本地源码 Pi 并完成问答。
