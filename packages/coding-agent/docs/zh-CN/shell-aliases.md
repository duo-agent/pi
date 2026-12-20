# 配置 shell 命令

Pi 为每条 Bash 命令启动一个独立的非交互式 shell 进程。非交互式 Bash 默认不展开别名，且通常不会加载交互式终端的启动文件。

使用 `shellPath` 选择 Bash 可执行文件，使用 `shellCommandPrefix` 在每条命令前运行初始化设置。

## 了解 Pi 使用哪个 shell

| 命令来源 | 使用的 shell |
|---|---|
| 模型调用内置 `bash` 工具 | Pi 解析出的 Bash 可执行文件 |
| 你输入 `!command` 或 `!!command` | 同一个解析出的 Bash 可执行文件 |
| 模型调用可选的 `powershell` 工具 | PowerShell 7（`pwsh.exe`）或 Windows PowerShell |
| 扩展提供或替换 shell 工具 | 由该扩展实现的操作 |

Pi 通常以 `bash -c` 调用 Bash。在 Unix 系统上，它依次使用 `/bin/bash`、`PATH` 上的 `bash`，最后在 Bash 不可用时使用 `sh`。原生 Windows 会先检查配置的路径，再检查 Program Files 下的 Git Bash，然后检查 `PATH` 上 `git.exe` 对应的 Git Bash，最后检查 `PATH` 上的 `bash.exe`。

## 选择 Bash 可执行文件

当 Pi 应使用特定可执行文件时，在 `~/.pi/agent/settings.json` 中设置 `shellPath`：

```json
{
  "shellPath": "~/.local/bin/bash"
}
```

在 Windows 上，请使用正斜杠或转义反斜杠：

```json
{
  "shellPath": "C:\\cygwin64\\bin\\bash.exe"
}
```

更改设置后请运行 `/reload`。原生 Windows 的默认值请参见[在 Windows 上运行 Pi](windows.md)。

## 在每条 Bash 命令前运行初始化设置

设置 `shellCommandPrefix`，为内置 `bash` 工具以及用户输入的 `!` 或 `!!` 命令都前置一段 shell 初始化：

```json
{
  "shellCommandPrefix": "export CI=1"
}
```

Pi 用换行符连接前缀和请求的命令。前缀会对每条命令重复执行，因此请保持其快速且不含交互式提示。

## 启用 Bash 别名

将与 Pi 有关的别名存放在 Bash 兼容的文件中，而不是解析整个交互式 shell 配置。

创建 `~/.bash_aliases`：

```bash
alias ll='ls -la'
alias gs='git status --short'
```

然后配置 Pi 开启别名展开并加载该文件：

```json
{
  "shellCommandPrefix": "shopt -s expand_aliases\nsource ~/.bash_aliases"
}
```

运行 `/reload`，然后通过 Pi 验证别名：

```text
!ll
```

该命令应产生与 `ls -la` 相同的列表输出。

别名必须使用 Bash 兼容语法。不要把任意 `.zshrc` 引入 Bash，因为 zsh 的选项、函数和插件在其中可能无法解析或行为不正确。

## 故障排查

### 前缀对 `!` 有效，但对扩展工具无效

`shellCommandPrefix` 配置的是 Pi 内置的 Bash 执行。替换 `bash` 工具或提供自有 shell 操作的扩展自行控制其初始化设置。请查看该扩展的文档。

### 找不到 `shopt`

Pi 已回退到 `sh`，或者 `shellPath` 指向的不是 Bash。在使用 `shopt` 等 Bash 专属设置之前，请安装 Bash 或将 `shellPath` 设为 Bash 可执行文件。

### 初始化命令在等待输入

从 `shellCommandPrefix` 中移除交互式命令。前缀会在每条 Bash 命令之前的非交互式进程中运行。

完整的设置定义请参见 [Shell 设置](settings.md#shell)。