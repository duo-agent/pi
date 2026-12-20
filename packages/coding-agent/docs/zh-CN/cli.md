<a id="cli-and-modes-reference"></a>

# 命令行

本页记录 Pi 的内置命令行命令和选项。运行 `pi --help` 或在命令后附加 `--help` 查看已安装版本的确切界面。顶层帮助还包括已加载扩展注册的选项。

```sh
pi [options] [--] [@files...] [messages...]
pi install <source> [options]
pi remove <source> [options]
pi uninstall <source> [options]
pi update [target] [options]
pi list
pi config [options]
pi auth login <provider> [--api-key] [--no-browser]
pi auth logout <provider>
pi auth <check|print-api-key|print-bearer-token> [options]
pi mcp <add|remove|list|login|logout> [options]
```

<a id="modes"></a>

<a id="invocation-and-output"></a>

## 调用与输出

```sh
pi
pi --print "Summarize this repository"
git diff | pi --print "Review this change"
pi --mode json "Inspect this repository" > events.jsonl
```

当 stdin 和 stdout 是终端时，Pi 打开终端 UI，除非 `--print`、`--mode json` 或 `--mode rpc` 选择其他界面。当任一流传被重定向且未选择 JSON 或 RPC 模式时，Pi 使用 print 模式。交互式、print、JSON、RPC 和 SDK 集成之间的选择请参见 [CLI 集成](cli-integration.md)。

| 输入 | 行为 |
|---|---|
| `message` | 提供初始提示词 |
| `@path` | 在第一条提示词中包含文本文件或图片 |
| 管道 stdin | 将其内容前置到第一条提示词 |
| `--` | 停止选项解析，使提示词可以以 `-` 开头 |

Pi 从当前工作目录解析 `@path`。工作目录还控制项目配置、资源发现和会话分组。

`--print` 控制 Pi 是否运行一次后退出。`--mode` 选择输出界面。当 stdin 和 stdout 是终端时，`--mode text` 不会强制一次性执行；请使用 `--print` 获得该行为。

| 选项 | 行为 |
|---|---|
| `-p`, `--print` | 运行提供的提示词，将最终助手文本写入 stdout，然后退出 |
| `--mode text` | 选择文本输出；当 stdin 和 stdout 是终端时仍打开终端 UI |
| `--mode json` | 运行提供的提示词，将 JSONL 事件写入 stdout，然后退出 |
| `--mode rpc` | 从 stdin 读取 JSONL 命令，将响应和事件写入 stdout，直到关闭 |
| `--export <input> [output]` | 将会话文件导出为 HTML 并退出；省略 `output` 时推导目标位置 |

RPC 模式拒绝 `@file` 参数。JSON 和 RPC 模式保留 stdout 用于协议记录。参见 [JSON 事件流](json.md)和 [RPC 协议](rpc.md)。

<a id="model-options"></a>

## 模型

```sh
pi --model sonnet:high
```

模型选择请参见[选择模型](models.md)，凭据请参见[模型提供方](providers.md)。

- `--provider <name>`<br>
  将 `--model` 查找限制在一个模型提供方。需要 `--model`。
- `--model <pattern>`<br>
  按精确 ID 或模糊 ID/名称匹配选择。接受 `provider/id` 和可选的 `:<thinking>` 后缀。如果多个提供方匹配，Pi 优先选择有凭据的那个，否则要求 `--provider`。
- `--api-key <key>`<br>
  使用非持久的 API 密钥覆盖。需要已通过 `--model` 或 `--models` 选择的模型。它不在提供同一模型的多个提供方之间做选择。
- `--thinking <level>`<br>
  设置 `off`、`minimal`、`low`、`medium`、`high`、`xhigh` 或 `max`。覆盖 `--model` 后缀，并限制为模型能力范围内。
- `--models <patterns>`<br>
  设置用于启动和循环的逗号分隔范围。接受精确 ID、模糊匹配、不区分大小写的 glob，以及可选的 `:<thinking>` 后缀。多个提供方提供的模型会为每个提供方各添加一次，并给出警告。
- `--list-models [search]`<br>
  列出可用模型（可选地按模糊搜索过滤），然后退出。

<a id="session-options"></a>

## 会话

```sh
pi --continue
```

恢复、分叉、命名和存储会话请参见[会话与上下文](sessions.md)。

- `-c`, `--continue`<br>
  继续当前目录最近的会话。
- `-r`, `--resume`<br>
  打开会话选择器，并在所选会话的工作目录中恢复它。按 Tab 可包括其他目录的会话。
- `--session <path|id>`<br>
  按文件路径或完整/部分 ID 打开会话，并在其工作目录中恢复。如果该 ID 仅匹配为另一个目录存储的会话，Pi 会提供将其分叉到当前目录的选项。
- `--session-id <id>`<br>
  打开当前目录中具有该 ID 的现有会话，否则创建它。ID 接受字母、数字、`.`、`_` 和 `-`。
- `--fork <path|id>`<br>
  将按文件路径或完整/部分 ID 选择的会话分叉到当前目录的新会话中。
- `--session-dir <dir>`<br>
  覆盖存储和查找。优先于 `PI_CODING_AGENT_SESSION_DIR` 和 `sessionDir` 设置。
- `--agent-dir <dir>`<br>
  使用 `<dir>` 作为配置目录（设置、认证、模型、资源和默认会话存储）而不是 `~/.pi/agent`。优先于 `PI_CODING_AGENT_DIR`，并传递给 Pi 启动的进程。也适用于子命令，例如 `pi --agent-dir <dir> install <source>`。
- `--no-session`<br>
  使用不持久化的内存会话。
- `-n`, `--name <name>`<br>
  设置会话显示名称。

约束：

- 会话 ID 必须以字母或数字开头和结尾。
- `--fork` 不能与 `--session`、`--continue`、`--resume` 或 `--no-session` 组合。
- `--session-id` 不能与 `--session`、`--continue` 或 `--resume` 组合。与 `--fork` 组合以选择新 ID。

<a id="tool-options"></a>

<a id="tools"></a>

## 工具

```sh
pi --tools read,grep,find,ls --print "Review this project"
```

配置默认工具选择请参见[设置](settings.md#tools)。

- `-t`, `--tools <list>`<br>
  用逗号分隔的内置、扩展或自定义工具允许列表替换默认选择。条目是工具名称或模式，其中 `*` 匹配任意字符。除非条目以 `mcp__` 开头，否则保留 MCP 工具（参见 [MCP 工具](#mcp-tools)）。只包含 `+name` 和 `-name` 条目的列表不是允许列表；它改为更改默认选择。
- `-xt`, `--exclude-tools <list>`<br>
  在所有其他选择选项之后禁用逗号分隔的工具名称或模式，包括 MCP 工具。
- `-nbt`, `--no-builtin-tools`<br>
  禁用默认内置工具，保留扩展和自定义工具。
- `-nt`, `--no-tools`<br>
  启动时禁用所有内置、扩展、自定义和 MCP 工具。

默认启用的工具是 `read`、`bash`、`edit` 和 `write`，除非 `defaultTools` 更改它们。带普通名称的 `--tools` 替换整个选择，因此请列出你想要的每个工具。与 `defaultTools` 一样，它也接受只含 `+name` 和 `-name` 条目的列表，用于向默认选择添加或从中移除工具：`pi --tools +codemode,-write` 保留其他默认工具、启用 `codemode` 并禁用 `write`。这些条目接受精确工具名称，而不是 `*` 模式；按模式禁用工具请使用 `--exclude-tools`。普通名称与 `+name`/`-name` 条目不能混用。`/reload` 启用新添加到 `defaultTools` 的工具，但用 `-name` 移除的工具保持移除。

<a id="mcp-tools"></a>

`--tools` 选择声明给模型的工具。它不移除 MCP 工具，MCP 工具的触及范围由其[暴露方式](mcp.md#control-tool-exposure)设置：`pi --tools read,codemode` 保留每个可从 codemode 脚本调用的 MCP 工具。没有任何条目命名或匹配的 MCP 工具无论其暴露方式如何都不会被直接声明；只有 `tool_search`（如果列出）可以加载它。一旦有条目以 `mcp__` 开头，`--tools` 也会过滤 MCP 工具，因此以下只保留 `radius` 服务器的工具：

```sh
pi --tools read,bash,codemode,'mcp__radius__*'
```

MCP 资源工具（`list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource`）算作 MCP 工具。要移除 MCP 工具，请使用 `--exclude-tools 'mcp__*'` 或 [`--no-mcp`](#resource-options)。

| 内置 | 用途 |
|---|---|
| `read` | 读取文本文件和支持的图片 |
| `bash` | 运行 shell 命令 |
| `powershell` | 在 Windows 上运行 PowerShell 命令 |
| `edit` | 对现有文件应用精确文本替换 |
| `write` | 创建或覆盖文件 |
| `grep` | 搜索文件内容 |
| `find` | 使用 glob 模式查找路径 |
| `ls` | 列出目录内容 |

内置扩展又添加两个工具。它们默认关闭；当 MCP 服务器需要时，MCP 扩展会打开它们（参见 [MCP](mcp.md#control-tool-exposure)）。要自行启用，请在 `--tools` 或 `defaultTools` 中指定它们。

| 内置扩展 | 用途 |
|---|---|
| `codemode` | 运行调用其他工具的 JavaScript，例如用 `Promise.allSettled` 并行；只有脚本的输出到达模型 |
| `tool_search` | 搜索未声明给模型的工具（`codemode` 和 `deferred` 暴露方式，例如 MCP 工具），并为下一次调用声明匹配项 |

<a id="enable-codemode"></a>

### 启用 codemode

要为每个会话打开 `codemode`，请将其添加到 `~/.pi/agent/settings.json` 或项目 `.pi/settings.json` 的默认工具中：

```json
{
  "defaultTools": ["+codemode"]
}
```

这会保留 `read`、`bash`、`edit` 和 `write` 并添加 `codemode`。对于单次调用，用 `--tools` 添加：

```sh
pi --tools +codemode
```

没有 MCP 时 codemode 也很有用：脚本可以并行运行多个工具调用、在大型输出到达模型之前过滤它、通过 `models.classify()` 调用决策模型（如 TypeSafe 的 Jev，参见[使用决策模型](models.md#use-decision-models)），以及通过 `models.generateImages()` 生成图片（参见[使用图片模型](models.md#use-image-models)）。

### codemode 如何工作

脚本在 QuickJS 沙箱中运行，通过 `tools.<name>(args)` 访问其他工具。[Codemode](codemode.md) 描述了脚本 API、工具如何被列出和查找、`store()` 和 `models` 全局对象以及限制。

### 工具搜索

`tool_search` 默认关闭；用 `"defaultTools": ["+tool_search"]` 或 `--tools` 启用。它对尚未声明的工具使用与 `searchTools()` 相同的排序，并为下一次模型调用声明匹配项。已加载的工具像其他工具更改一样记录在会话中，因此它们在该分支上保持声明。

<a id="resource-options"></a>

<a id="resources"></a>

## 资源

```sh
pi --extension ./review.ts
```

常规目录和项目信任请参见[配置](configuration.md)，配置路径请参见[设置](settings.md#resources)，包来源请参见 [Pi 包](packages.md)。

- `-e`, `--extension <path>`<br>
  加载扩展文件或目录，或内置扩展（如 `builtin:mcp`），可重复。
- `-ne`, `--no-extensions`<br>
  禁用发现、配置和内置扩展。显式 `-e` 路径仍会加载，因此 `pi -ne -e builtin:mcp` 只保留内置 MCP 支持。
- `--no-mcp`<br>
  本次运行禁用内置 MCP 支持：没有服务器连接，也没有 MCP 工具或 `/mcp`。不影响替换内置 MCP 支持的扩展。
- `--skill <path>`<br>
  加载技能文件或目录，可重复。
- `-ns`, `--no-skills`<br>
  禁用发现和配置的技能。显式 `--skill` 路径仍会加载。
- `--prompt-template <path>`<br>
  加载提示词模板文件或目录，可重复。
- `-np`, `--no-prompt-templates`<br>
  禁用发现和配置的模板。显式 `--prompt-template` 路径仍会加载。
- `--theme <path>`<br>
  加载主题文件或目录，可重复。
- `--use-theme <name[/name]>`<br>
  为本次运行选择初始交互主题。
- `--no-themes`<br>
  禁用发现和配置的主题。显式 `--theme` 路径仍会加载。
- `-nc`, `--no-context-files`<br>
  禁用 `AGENTS.md` 和 `CLAUDE.md` 发现。

资源路径仅适用于当前进程。相对路径从当前工作目录解析。

<a id="prompt-and-display-options"></a>

## 提示词与进程

```sh
pi --append-system-prompt ./instructions.md
```

已保存的配置请参见[配置](configuration.md)，项目信任请参见[安全](security.md#understand-project-trust)，进程控制请参见[环境变量](environment-variables.md)。

- `--system-prompt <text|path>`<br>
  用文本或现有文件的内容替换默认系统提示词。
- `--append-system-prompt <text|path>`<br>
  将文本或现有文件追加到系统提示词，可重复。
- `--tui-mode <mode>`<br>
  使用 `fullscreen`（默认）或 `regular` 终端模式。
- `--verbose`<br>
  显示详细的交互式启动信息，覆盖 `quietStartup`。
- `-a`, `--approve`<br>
  为此进程信任项目本地配置和资源。
- `-na`, `--no-approve`<br>
  为此进程忽略受信任门控的项目本地配置和资源。
- `--offline`<br>
  禁用自动网络活动，包括模型目录刷新。等同于 `PI_OFFLINE=1`。
- `-h`, `--help`<br>
  显示帮助，包括已加载扩展注册的标志，然后退出。
- `-v`, `--version`<br>
  显示 Pi 版本，然后退出。

扩展可以注册额外的长选项。未知短选项会被拒绝。

<a id="package-commands"></a>

## 包命令

```sh
pi install npm:@scope/package
```

来源格式、过滤、安装和项目范围请参见 [Pi 包](packages.md)。

### 常见任务

| 任务 | 命令 |
|---|---|
| 安装包 | `pi install <source>` |
| 列出已配置的包 | `pi list` |
| 移除包及其设置条目 | `pi remove <source>` |
| 配置加载哪些包资源 | `pi config` |

在 `install`、`remove`、`uninstall` 或 `config` 后添加 `--local` 或 `-l`，以使用项目设置而不是全局设置。

### 更新 Pi 或包

不带目标运行 `pi update` 会更新 Pi 本身。

| 任务 | 命令 |
|---|---|
| 更新 Pi | `pi update` |
| 更新所有已安装的包 | `pi update --extensions` |
| 更新一个已安装的包 | `pi update <source>` |
| 刷新模型目录 | `pi update --models` |
| 更新 Pi 和所有已安装的包 | `pi update --all` |

当所选更新包含 Pi 时，添加 `--force` 重新安装 Pi。

当 Pi 由其他包管理器（例如 Nix）提供时，`pi update` 无法更新 Pi。请用该包管理器更新 Pi，例如 `nix profile upgrade pi`。包和模型目录更新仍然有效。

<a id="custom-update-command"></a>

#### 自定义更新命令

如果包装器或其他包管理器提供 Pi，请设置 `PI_SELF_UPDATE_COMMAND`，使 `pi update` 运行其更新命令：

```sh
export PI_SELF_UPDATE_COMMAND="mise use -g npm:{packageName}@{version}"
```

`pi update` 仅在 pi.dev 有更新的发布版本时运行它，用该发布版本替换 `{packageName}`、`{version}` 和 `{installSpec}`（`{packageName}@{version}`）。值按空格拆分。对于含空格的参数，请改用 `~/.pi/agent/settings.json` 中的 `selfUpdateCommand` 设置，一个 argv 数组，例如 `["nix", "profile", "upgrade", "pi"]`。

### 别名和命令选项

- `pi uninstall <source>` 是 `pi remove <source>` 的别名。
- `pi update --self`、`pi update self` 和 `pi update pi` 是 `pi update` 的别名。
- `pi update --extension <source>` 是 `pi update <source>` 的别名。
- `-a`, `--approve` 为单条命令信任项目本地文件。`-na`, `--no-approve` 忽略受信任门控的项目本地文件。
- 在命令后附加 `-h` 或 `--help` 查看其确切用法和选项约束。

## 凭据命令

`pi auth login <provider>` 在终端中登录模型提供方并退出，不启动会话。它使用账户登录并打开浏览器，与 `/login <provider>` 类似。没有账户登录的模型提供方会要求 API 密钥。登录 Radius 还会在尚无全局服务器使用该登录时把 Radius MCP 服务器添加到 `~/.pi/agent/mcp.json`。它需要交互式终端。

| 选项 | 说明 |
|---|---|
| `--api-key` | 保存 API 密钥而不是用账户登录；密钥读取时不回显 |
| `--no-browser` | 不打开浏览器；使用模型提供方的其他登录方式，例如设备代码（如通过 SSH）。有多种方式时会询问。不允许与 `--api-key` 一起使用 |

`pi auth logout <provider>` 移除 `pi auth login` 或 `/login` 存储的凭据，与 `/logout` 类似。环境变量和 `models.json` 配置不变。没有存储任何内容时以状态 `0` 退出，因此重复运行是安全的。

```sh
pi auth login radius
pi auth logout radius
pi auth check --provider openai --json
```

其他认证命令需要 `--provider <provider>` 或 `--model <model>`。支持的方法请参见[模型提供方](providers.md)。

| 命令 | 说明 |
|---|---|
| `pi auth check` | 打印 `ready`、`not_ready` 或 `invalid`；分别以状态 `0`、`1` 或 `2` 退出 |
| `pi auth print-api-key` | 打印解析出的 API 密钥 |
| `pi auth print-bearer-token` | 打印解析出的 OAuth bearer 令牌 |

| 选项 | 适用于 | 说明 |
|---|---|---|
| `--provider <provider>` | 全部 | 为模型提供方解析凭据 |
| `--model <model>` | 全部 | 从模型解析凭据；可与 `--provider` 组合 |
| `--json` | `auth check` | 将结构化结果作为 JSON 写入 |
| `--credentials` | `auth check` | 就绪时输出解析出的凭据 |
| `--no-refresh` | `auth check` | 不刷新过期的 OAuth 凭据；默认刷新 |
| `--min-expiry <duration>` | `print-bearer-token` | 要求剩余令牌生命周期，使用 `ms`、`s`、`m` 或 `h`，例如 `30m` |

打印凭据的命令将机密写入 stdout。

<a id="mcp-commands"></a>

## MCP 命令

这些命令在会话之外工作，因此智能体可以通过 `bash` 运行它们。参见 [MCP 服务器](mcp.md)。

| 命令 | 说明 |
|---|---|
| `pi mcp add <server> [options] -- <command> [args...]` | 在 `mcp.json` 中添加或替换 stdio 服务器；`--env KEY=VALUE`（可重复）和 `--cwd <dir>` 设置其环境和工作目录。命令后的参数传递给它 |
| `pi mcp add <server> [options] --url <url>` | 添加或替换可流式 HTTP 服务器；`--header KEY=VALUE`（可重复）、`--bearer-token-env-var <NAME>`（发送 `Authorization: Bearer ${NAME}`）、`--oauth-client-id`、`--oauth-client-secret`、`--oauth-callback-port`、`--oauth-client-name` 和 `--oauth-client-registration`（`auto`、`cimd` 或 `dcr`）配置认证 |
| `pi mcp remove <server>` | 从 `mcp.json` 移除服务器；保留存储的 OAuth 凭据 |
| `pi mcp list [--json]` | 连接到每个已启用的服务器并打印其状态、工具和错误；当配置条目无效或已启用的服务器未连接时以 `1` 退出 |
| `pi mcp login <server> [-l] [--timeout <seconds>]` | 登录 OAuth 服务器：打开授权页面并等待浏览器；终端还接受粘贴的重定向 URL。`--timeout` 限制整个登录过程，包括对授权服务器的请求（默认 300 秒）。`-l` 要求服务器定义在项目的 `.pi/mcp.json` 中 |
| `pi mcp logout <server> [-l]` | 删除服务器存储的 OAuth 凭据 |

`add` 和 `remove` 更改 `~/.pi/agent/mcp.json`，或配合 `--local`（`-l`）更改当前目录的 `.pi/mcp.json`。`add` 还接受 `--exposure <mode>`（参见[暴露方式](mcp.md#control-tool-exposure)）和 `--description <text>`，且不连接；运行 `pi mcp list` 检查服务器。

只有对已受信任的项目才读取项目 `.pi/mcp.json` 文件。
