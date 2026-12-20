# Pi

Pi 是一个可扩展的 AI 智能体，在你的终端中工作。给它一个目标和一个工作文件夹，它就能检查文件、运行命令、编辑内容，并完成多步骤任务。

你可以用 Pi 进行软件开发、研究笔记、写作项目、处理数据文件或业余爱好。你可以直接使用 Pi，也可以提示它调整自身以适应你的工作流，或者使用 SDK 构建由 Pi 驱动的其他应用。

## 开始使用 Pi

初次使用 Pi？按照[快速开始](quickstart.md)安装 Pi、连接模型并完成第一个任务。

如果已经安装 Pi，请选择你想做的事：

- [交互式使用 Pi](usage.md)：添加文件、运行命令、指导正在进行的工作并导出结果。
- [选择模型](models.md)，或连接订阅、API 密钥、本地模型或兼容端点。
- [继续或分支会话](sessions.md)，在不丢失历史的情况下恢复工作或探索另一种方案。
- [配置 Pi](configuration.md)：设置偏好、工作文件夹、指令和可复用资源。
- [了解 Pi 的工作原理](how-pi-works.md)，包括工具、上下文、会话和智能体循环。

## 定制 Pi

Pi 可以复用提示词、加载专用指令、添加可执行集成、更改终端界面、连接模型服务，并把这些资源作为包分发。
使用[快速开始定制选择器](quickstart.md#choose-how-to-customize-pi)挑选满足需求的最小机制。

## 自动化或嵌入 Pi

- 使用[打印模式](cli.md#invocation-and-output)处理一次性任务和脚本任务。
- 使用 [JSON 事件流模式](json.md)消费单次运行的结构化事件。
- 使用 [RPC 模式](rpc.md)控制独立的 Pi 进程。
- 使用 [TypeScript SDK](sdk.md)在应用内运行 Pi。

## 查找参考和设置信息

使用参考页面查阅 [CLI 选项](cli.md)、[设置](settings.md)、[模型提供方](providers.md)、[键位绑定](keybindings.md)和[环境变量](environment-variables.md)。

平台相关的帮助请参见[终端设置](terminal-setup.md)、[Windows](windows.md)、[tmux](tmux.md)、[Android 上的 Termux](termux.md) 或[容器化](containerization.md)。

## 安全地工作

Pi 的工具和扩展以 Pi 进程的权限运行。项目信任控制 Pi 加载哪些项目资源，但不会对工具调用进行沙箱隔离。在使用不可信的文件、仓库、扩展或无人值守自动化之前，请先阅读[安全](security.md)。