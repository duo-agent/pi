# 文档目录

本文档根据 [docs.json](docs.json) 生成，用于按导航结构浏览 Pi 的中文文档。

## 开始使用

- [概览](index.md)
- [快速开始](quickstart.md)
- [Pi 的工作原理](how-pi-works.md)

## 指南

### 运行 Pi

- [在终端中使用 Pi](usage.md)
- [选择模型](models.md)
- [管理会话与上下文](sessions.md)
- [安全地运行 Pi](security.md)
- [隔离 Pi](containerization.md)
- [运行本地模型](llama-cpp.md)
- [在 NVIDIA RTX 上运行本地模型](nvidia-rtx-llama-cpp.md)
- [配置终端](terminal-setup.md)
- [配置 shell 命令](shell-aliases.md)
- [在 tmux 中运行 Pi](tmux.md)
- [在 Windows 上运行 Pi](windows.md)
- [在 Android 上运行 Pi](termux.md)

### 定制 Pi

- [配置 Pi](configuration.md)
- [创建提示词模板](prompt-templates.md)
- [添加技能](skills.md)
- [创建主题](themes.md)
- [使用 Pi 包](packages.md)
- [连接 MCP 服务器](mcp.md)

### 基于 Pi 构建

- [构建扩展](extensions.md)
- [添加自定义模型提供方](custom-provider.md)
- [使用虚拟模型路由](virtual-models.md)
- [构建终端界面组件](tui.md)
- [与 CLI 集成](cli-integration.md)
- [使用 SDK](sdk.md)

## 参考

- [CLI](cli.md)
- [Codemode](codemode.md)
- [斜杠命令](slash-commands.md)
- [设置](settings.md)
- [模型配置](models-configuration.md)
- [环境变量](environment-variables.md)
- [键位绑定](keybindings.md)
- [模型提供方](providers.md)
- [订阅](subscriptions.md)
- [会话文件格式](session-format.md)
- [压缩与分支摘要](compaction.md)
- [JSON 事件流](json.md)
- [RPC 协议](rpc.md)
- [RPC 命令](rpc-commands.md)
- [RPC 扩展界面](rpc-extension-ui.md)
- [消息类型](message-types.md)

## 重定向

以下旧页面路径重定向到新的文档：

| 原路径 | 重定向到 |
| --- | --- |
| `development.md` | [index.md](index.md) |
| `session.md` | [session-format.md](session-format.md) |
| `tree.md` | [sessions.md](sessions.md) |
| `process-integration.md` | [cli-integration.md](cli-integration.md) |