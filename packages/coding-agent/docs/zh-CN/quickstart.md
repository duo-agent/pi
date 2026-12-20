# 快速开始

Pi 在你的终端中运行，并操作你机器上的文件。使用它需要一个通过受支持模型提供方访问的模型，可以是订阅、API 密钥或本地模型。

原生 Windows 设置请阅读 [Windows 设置](windows.md)。Android 请阅读 [Termux 设置](termux.md)。

## 1. 安装 Pi

在 macOS、Linux 或 Windows 上使用安装脚本安装 Pi：

```bash tab="macOS / Linux"
curl -fsSL https://pi.dev/install.sh | sh
```

```powershell tab="Windows"
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

两个安装脚本都会锁定所有依赖，并通过 `pi update` 更新 Pi。另一种方式是从 npm 安装 Pi，这种方式不锁定传递依赖，且需要 Node.js 22.19 或更高版本：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

正常的 npm 安装不需要依赖的生命周期脚本。

在 macOS 或 Linux 上使用 Nix 时，可以从 Pi 的 flake 安装最新版本。Nix 会从源码构建 Pi：

```bash
nix profile add github:earendil-works/pi/stable
```

较旧的 Nix 版本改用 `nix profile install`。使用 `nix profile upgrade pi` 更新；`pi update` 无法更新 Nix 安装。要固定版本，请使用类似 `github:earendil-works/pi/v1.0.0` 的标签。

验证安装：

```bash
pi --version
```

## 2. 启动 Pi

切换到你想让 Pi 工作的文件夹，然后启动它：

```bash
cd /path/to/folder
pi
```

工作文件夹帮助 Pi 发现相关文件、指令和配置，Pi 也用它来分组保存的会话。

<p align="center"><img src="../images/interactive-mode.png" alt="Pi running in a terminal with a conversation, input editor, and status footer" width="750"></p>

界面显示你的对话、用于输入提示词和命令的编辑器，以及显示当前文件夹、模型和会话状态的页脚。参见[在终端中使用 Pi](usage.md)，了解如何添加文件、运行命令、指导进行中的工作和管理结果。

<a id="3-choose-a-model"></a>

## 3. 选择模型

**模型**生成 Pi 的响应。**模型提供方**是 Pi 用来访问该模型的服务或账号。

在 Pi 中运行：

```text
/login
```

选择一个模型提供方，然后按提示使用订阅或保存 API 密钥。之后如果想选择另一个可用模型，请运行 `/model`。

受支持的模型提供方、环境变量认证、本地模型和自定义端点请参见[选择模型和提供方](models.md)。

## 4. 给 Pi 一个任务

Pi 会显示它执行的每次文件读取、搜索、命令和编辑，但不会在每次工具调用前询问。

输入一个与你的工作相符的任务，例如：

```text
Summarize @meeting-notes.md and save the action items to action-items.md.
```

```text
Explain how this repository is structured and how to run its checks.
```

```text
Compare @previous.csv with @current.csv and summarize the important changes.
```

在编辑器中输入 `@` 可以搜索文件，而不必输入完整路径。Pi 完成后，请检查其响应和所有被修改的文件。重要工作请使用版本控制或备份。对于不可信或无人值守的工作，请使用容器或其他沙箱。参见[安全](security.md)。

## 之后继续

Pi 会自动保存会话。退出 Pi 后，用以下命令恢复同一工作文件夹最近的会话：

```bash
pi --continue
```

使用 `/resume` 选择另一个已保存的会话。会话命名、分支、压缩、导出和分享请参见[继续或分支会话](sessions.md)。

## 后续步骤

- [交互式使用 Pi](usage.md)，了解输入、命令、快捷键和排队消息。
- [添加指令](configuration.md#context-files)，让 Pi 在该文件夹中工作时始终遵循。
- [选择模型和提供方](models.md)。

<a id="choose-how-to-customize-pi"></a>

### 选择如何定制 Pi

从能满足需求的最简单机制开始：

| 需求 | 从何开始 |
|---|---|
| 为文件夹给 Pi 设定持久指令 | [`AGENTS.md`](configuration.md#context-files) |
| 从 `/` 菜单复用提示词 | [提示词模板](prompt-templates.md) |
| 添加任务专属指令和辅助文件 | [技能](skills.md) |
| 添加可执行工具、命令或事件处理器 | [扩展](extensions.md) |
| 构建自定义终端组件 | [终端界面](tui.md) |
| 连接尚不支持的模型服务 | [自定义模型提供方](custom-provider.md) |
| 安装或分发多个资源 | [Pi 包](packages.md) |

## 卸载 Pi

如果你通过 npm 安装 Pi，请运行：

```bash
npm uninstall -g @earendil-works/pi-coding-agent
```

如果你使用了安装脚本，请再次运行它并选择 **Uninstall Pi**：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

如果你通过 Nix 安装 Pi，请运行：

```bash
nix profile remove pi
```

以上方法都不会移除 `~/.pi/agent/` 中的配置、凭据、会话或已安装的 Pi 包。
