# MCP 服务器

Pi 通过 stdio 或可流式 HTTP 连接到 [Model Context Protocol](https://modelcontextprotocol.io) 服务器，并使它们的工具和资源对模型可用。

<a id="quick-setup"></a>

## 快速设置

添加本地 stdio 服务器，检查连接，然后启动 Pi：

```bash
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
pi mcp list
pi
```

注意：`--` 是分隔符，后面是启动服务器的命令，不是 `pi mcp add` 的选项。

对于远程服务器：

```bash
pi mcp add docs --url https://example.com/mcp --bearer-token-env-var DOCS_TOKEN
pi mcp list
```

这些命令默认添加用户级服务器。添加 `--local` 或 `-l` 改为写入项目配置：

```bash
pi mcp add -l tools --env API_KEY='${TOOLS_KEY}' -- uvx tools-mcp
```

在交互式会话中使用 `/mcp` 检查连接、登录、重新连接、更改暴露方式，或启用和禁用服务器。在会话外添加、移除或更改服务器后，运行 `/reload`。

<a id="configure-servers"></a>

## 配置服务器

Pi 从 `~/.pi/agent/mcp.json` 读取用户级服务器，从 `.pi/mcp.json` 读取项目服务器。只有授予[项目信任](security.md#understand-project-trust)后才读取项目配置。项目条目替换同名的用户级条目。

没有 `command`、`url` 或 `type` 的项目条目只覆盖同名用户级服务器的 `enabled`、`exposure` 和 `toolExposure`，保留其余部分，包括 `env`、`headers` 和 `auth`。例如，这在一个项目中关闭用户级服务器：

```json
{
  "mcpServers": {
    "internal-tools": { "enabled": false }
  }
}
```

格式与其他 MCP 客户端一致：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    },
    "docs": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" },
      "description": "Search and read the product documentation"
    }
  }
}
```

在 `mcp.json` 中添加 `"$schema": "https://pi.dev/schemas/mcp.schema.json"` 以启用编辑器校验和补全。Pi 在加载时保留未知字段，因此拼错的字段名会静默改变行为；schema 会在编辑器中标记它。

Stdio 服务器使用 `command`、`args`、`env` 和 `cwd`。`cwd` 值相对于会话目录解析。`command`、参数或 `cwd` 中的前导 `~/` 表示主目录。

HTTP 服务器使用 `url`、`headers`、`oauth`（参见[使用 OAuth 认证](#authenticate-with-oauth)）和 `auth`（参见[发送提供方令牌而不是 OAuth](#send-a-provider-token-instead-of-oauth)）。不支持旧版 SSE 传输。

两种服务器类型都支持：

- `timeout`：每请求超时，单位为秒（默认 60）。进度通知会重置它。
- `protocol`：`"2026-07-28"` 仅使用无状态 MCP 修订版（参见[协议版本](#protocol-versions)）。默认：`"auto"`。
- `enabled: false`：保留条目不连接。
- `exposure` 和 `toolExposure`：控制工具如何到达模型（参见[控制工具暴露方式](#control-tool-exposure)）。
- `description`：一句话说明服务器提供什么。它会在系统提示词中列出服务器（参见[控制工具暴露方式](#control-tool-exposure)），工具搜索按其排序服务器的工具，codemode 的 `describeNamespace()` 返回它。没有它时，服务器连接后使用服务器指令的第一行。

将个人服务器和带凭据的服务器放在用户级文件中。项目文件只用于项目所需的服务器，且仅在受信任的项目中。

<a id="configuration-rules"></a>

### 配置规则

- 服务器名称只能包含字母、数字、`_` 和 `-`。工具命名为 `mcp__<server>__<tool>`，除字母、数字和 `_` 之外的每个字符都替换为 `_`；名称因此冲突的服务器工具都会获得哈希后缀。仅在 `-` 和 `_` 上不同的服务器名称视为同一服务器：第二个会被拒绝，且 `mcp.json` 服务器覆盖已注册的服务器。
- `type` 可选。`command` 选择 stdio，`url` 选择可流式 HTTP。存在时，`type` 必须是 `stdio`、`http` 或 `streamable-http`。
- 拒绝 `sse`。记录 SSE 端点的服务器通常也提供可流式 HTTP，通常在 `/mcp` 而不是 `/sse`。
- `command` 是一个可执行文件，`args` 包含其参数。它不是 shell 命令字符串。
- `env` 和 `headers` 值可以使用环境变量，例如 `${GITHUB_TOKEN}`。它们也可以用 `!command` 运行命令，但命令必须构成整个值，例如 `"Authorization": "!echo Bearer $(gh auth token)"`。
- 无效条目会被报告并跳过，而不阻止其他服务器连接。

`pi mcp add` 和 `pi mcp remove` 涵盖从 shell 进行的常见更改。其选项请参见 [MCP 命令](cli.md#mcp-commands)。

<a id="inspect-or-change-a-server"></a>

### 检查或更改服务器

`/mcp` 列出已配置的服务器及其状态、工具数量、暴露方式和配置来源。需要关注的服务器排在最前面。选择一个服务器可检查其工具和连接详情、重新连接、登录或退出、更改暴露方式，或启用和禁用它。

暴露方式和启用状态的更改会保存到定义该服务器的文件，而不替换无关内容。在受信任的项目中，"Enable in this project" 和 "Disable in this project" 为用户级服务器添加项目覆盖；之后对该服务器的更改会保存到覆盖中。已禁用的服务器仍会列出。在交互式 TUI 之外，`/mcp` 打印服务器状态；`/mcp login <server>`、`/mcp logout <server>` 和 `/mcp reconnect <server>` 直接执行那些操作。

Shell 命令无需会话即可工作：`pi mcp add`、`pi mcp remove`、`pi mcp list`、`pi mcp login` 和 `pi mcp logout`。Shell 命令不加载扩展。

<a id="diagnose-connection-problems"></a>

### 诊断连接问题

运行 `pi mcp list` 连接每个已启用的服务器并打印其状态、工具和错误。当条目无效或已启用的服务器未连接时以状态 1 退出。`/mcp` 显示完整的连接错误以及失败的 stdio 服务器的 stderr 尾部。

Pi 在启动后报告一次配置错误、连接失败和需要登录。服务器日志通知追加到 `~/.pi/agent/mcp.log`，格式为 `<time> [<server>] <level> <logger>: <message>`。文件超过 5 MB 后移动到 `mcp.log.1`。

Pi 在会话开始时在后台连接每个已启用的服务器。服务器的工具在连接后出现；`codemode` 工具的描述不会随服务器连接而改变。第一条提示词最多等待具有 `direct` 工具的服务器 10 秒，因为这些工具必须在其请求中声明。其他服务器在需要时才等待。当具有 `codemode` 或 `deferred` 工具的服务器连接时尚未注册工具（第一次连接，以及失败后的重新连接或登录），它在 `codemode` 段落中列为正在连接，脚本对其工具的调用（`tools.mcp__<server>__<tool>`）会等待它，最多一分钟；`api()` 和指出该服务器的其他查找也是如此。对失败服务器的调用会说明原因。`tool_search` 和资源工具等待所有服务器。HTTP 网络错误和临时状态码（408、429 和 5xx）重试两次。断开的连接显示为已断开，并在下一次调用时重新连接。当服务器宣布工具列表更改时，新工具被添加，撤回的工具变为不可达。

停止 stdio 服务器会关闭其 stdin，发送 SIGTERM，然后向其进程组发送 SIGKILL。这也会停止通过 `npx` 或 `uvx` 等包装器启动的服务器。

<a id="protocol-versions"></a>

### 协议版本

MCP `2026-07-28` 是无状态修订版，没有早期修订版的 `initialize` 握手。Pi 像早期修订版的服务器所期望的那样以 `initialize` 开始每个连接，因此它们照常工作。同时支持两种修订版的服务器会应答它并使用较早的版本：较旧的服务器会在任何它不知道的请求上出错（mcp 1.9.4 之前的 Python 服务器停止应答），因此 pi 不会询问它们是否也支持 `2026-07-28`。

拒绝 `initialize` 的服务器会通过 `server/discover` 被询问，并以 `2026-07-28` 通信。在拒绝 `initialize` 后退出、或在那个进程上拒绝 `server/discover` 的 stdio 服务器会以 `2026-07-28` 再次启动一次。

设置 `"protocol": "2026-07-28"` 以对同时支持两种版本的服务器使用无状态修订版。

对于 `2026-07-28` 服务器，pi 应答它们对工作区根的请求，并让请求其他输入（elicitation 或 sampling）的工具调用失败，pi 不支持这些。Pi 在 `subscriptions/listen` 流上跟踪它们的工具列表变化，并在流结束时重新打开它。

## 从其他客户端迁移配置

将转换后的条目移到 `mcp.json` 中的 `mcpServers` 下，然后运行 `pi mcp list` 验证它。

| 客户端 | 转换 |
|---|---|
| Claude Desktop、Claude Code 或 Cursor | 复制现有的 `mcpServers` 条目。 |
| VS Code | 从顶层 `servers` 对象移出条目，并用 `${NAME}` 环境变量替换 `${input:...}` 提示。 |
| Codex | 将 `[mcp_servers.<name>]` 的 TOML 字段（如 `command`、`args`、`env` 和 `url`）转换为 JSON。 |
| OpenCode | 将 `"type": "local"` 转换为 stdio 条目，把其 `command` 数组拆分为 `command` 和 `args`，将 `environment` 重命名为 `env`，并用 `${NAME}` 替换 `{env:NAME}`。将 `"type": "remote"` 转换为 URL 条目。 |

<a id="authenticate-with-oauth"></a>

## 使用 OAuth 认证

使用 OAuth 的远程服务器（例如 Sentry）无需在 `mcp.json` 中提供凭据：

```json
{
  "mcpServers": {
    "sentry": { "url": "https://mcp.sentry.dev/mcp" }
  }
}
```

当服务器拒绝未认证的连接时，`/mcp` 显示它需要登录。选择 "Sign in"，运行 `/mcp login sentry`，或运行 `pi mcp login sentry`。Pi 打开授权页面并等待批准。如果浏览器运行在另一台机器上（例如通过 SSH），请将其重定向 URL 粘贴到登录屏幕。运行中的会话在下一次轮次使用新凭据。

Pi 通过其 Client ID Metadata Document 或注册客户端来向授权服务器标识自身，将令牌存储在 `~/.pi/agent/mcp-auth.json` 中，并在访问令牌过期或服务器拒绝它们时刷新。如果服务器之后请求额外范围，Pi 再次要求登录。退出登录会删除存储的凭据。

凭据属于服务器名称和 URL。相同 URL 使用不同名称的服务器（例如每个账户一个）分别登录；不同 `mcp.json` 文件中相同名称和 URL 的服务器共享一次登录。

OAuth 适用于既未配置 `Authorization` 头也未配置 `auth` 的 HTTP 服务器。对于不支持动态客户端注册的服务器，请配置已注册的客户端：

```json
{
  "mcpServers": {
    "example": {
      "url": "https://mcp.example.com/mcp",
      "oauth": { "clientId": "my-client", "clientSecret": "${EXAMPLE_SECRET}", "callbackPort": 8765 }
    }
  }
}
```

重定向 URI 必须与注册的 URI 匹配。`callbackPort` 使用 `http://127.0.0.1:<port>/callback`。要使用其他 URI，请设置 `callbackUrl`；它必须使用 `localhost`、`127.0.0.1` 或 `[::1]` 上的 HTTP。Pi 按其原样发送。当 `callbackUrl` 省略端口时，Pi 使用 `callbackPort` 或空闲端口并将其添加到 URI，这符合 RFC 8252 对回环重定向的允许。`clientSecret` 可选，可以使用环境变量或命令。

对于不公布所需范围的服务器，将 `scope` 设为空格分隔的列表。否则，Pi 请求公布的范围。后续范围请求会添加到配置值中。

Pi 以 `pi` 注册。某些服务器只接受已知客户端的注册。设置 `clientName` 发送另一个名称：

```json
{
  "mcpServers": {
    "figma": { "url": "https://mcp.figma.com/mcp", "oauth": { "clientName": "Claude Code" } }
  }
}
```

该名称仅在 Pi 注册客户端时发送。要以新名称重新注册，请先退出登录。

没有 `clientId` 时，当授权服务器公布支持文档和公共客户端时，Pi 在 pi.dev 上通过其 Client ID Metadata Document 标识自身。否则它动态注册客户端。先前注册的客户端在其重定向 URI 匹配期间保持使用，直到你退出登录。使用文档时，客户端 ID 为 `https://pi.dev/oauth/client.json`，重定向 URI 为 `http://127.0.0.1:<port>/callback`。如果授权服务器在授权响应中不发送 `iss` 参数（RFC 9207），Pi 改用特定于该 MCP 服务器的文档和重定向路径：`https://pi.dev/oauth/<id>/client.json` 配合 `http://127.0.0.1:<port>/callback/<id>`。

当设置了 `clientName`，或 `callbackUrl` 不是 `localhost` 或 `127.0.0.1` 上的 `/callback` 时，Pi 改为注册而不是使用文档。设置 `clientRegistration` 选择方法：`auto`（默认）如上所述，`dcr` 始终注册，`cimd` 始终使用文档。使用 `cimd` 时，如果授权服务器不支持公共客户端文档，登录失败。当授权页面报告无效客户端时，请使用 `dcr`：

```json
{
  "mcpServers": {
    "example": { "url": "https://mcp.example.com/mcp", "oauth": { "clientRegistration": "dcr" } }
  }
}
```

`pi mcp add --oauth-client-registration <mode>` 在添加服务器时设置它。`cimd` 不能与 `clientId` 或 `clientName` 组合，且 `callbackUrl` 必须使用 `localhost` 或 `127.0.0.1`，路径为 `/callback`。

Pi 通过服务器的受保护资源元数据（RFC 9728）查找授权服务器，并检查授权服务器的元数据是否命名了预期的颁发者（RFC 8414）。某些服务器公布错误的授权服务器或没有公布，因此登录会打开不存在的页面。将 `authServerMetadataUrl` 设为正确授权服务器的元数据文档：

```json
{
  "mcpServers": {
    "example": {
      "url": "https://mcp.example.com/mcp",
      "oauth": { "authServerMetadataUrl": "https://example.okta.com/.well-known/openid-configuration" }
    }
  }
}
```

Pi 使用该文档而不是发现，并按其配置信任它，因此只指向你信任的文档。URL 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 除外。

<a id="send-a-provider-token-instead-of-oauth"></a>

### 发送提供方令牌而不是 OAuth

对于接受 Pi [模型提供方](providers.md)凭据（通过 `/login` 登录或为其配置密钥的提供方）的服务器，请设置 `auth` 而不是配置 OAuth：

```json
{
  "mcpServers": {
    "internal": { "url": "https://mcp.example.com/mcp", "auth": { "provider": "mycompany" } }
  }
}
```

Pi 将提供方的当前凭据作为 bearer `Authorization` 头发送，并为每次 MCP 调用重新查找它，因此刷新的凭据无需重新连接即可生效。当服务器应答 401 时，Pi 报告需要 `/login <provider>`。凭据发送到 `url`：因此 `auth` 仅允许在用户级 `mcp.json` 中，这样项目配置无法将存储的凭据定向到它选择的 URL，且 `url` 必须使用 HTTPS，`localhost`、`127.0.0.1` 或 `[::1]` 除外。

<a id="control-tool-exposure"></a>

## 控制工具暴露方式

每个服务器工具注册为 `mcp__<server>__<tool>`。服务器的 `exposure` 决定模型如何到达它：

| 暴露方式 | 行为 | 典型用途 |
|---|---|---|
| `codemode`（默认） | 可从 [`codemode`](cli.md#tools) 脚本调用，但不声明给模型。脚本用 `api()` 查找工具。 | 一般 MCP 服务器，尤其是脚本应组合或过滤调用时。 |
| `deferred` | 直到 [`tool_search`](cli.md#tools) 为下一次模型调用加载匹配项才声明。 | 工具应在发现后直接调用的大型服务器。 |
| `direct` | 像内置工具一样声明给模型，也可从 codemode 调用。 | 小型、频繁使用的工具集。 |
| `hidden` | 已注册但不可达。 | 应保持不可用的服务器或工具。 |

`codemode-deferred` 接受作为 `codemode` 的别名。

具有 `codemode` 或 `deferred` 工具的服务器列在系统提示词的 `mcp_servers` 段落中，附有其工具的到达方式以及来自配置的 `description` 的一行，或在连接后来自服务器指令的一行。Pi 在提示词开始时更新该段落，在此之前等待具有 `direct` 工具的服务器。当它更改时（例如服务器连接且其摘要变得可用），Pi 将新段落追加到对话中而不是更改工具声明，因此较早的消息保持缓存。当 `codemode` 激活时，正在连接或已连接的服务器改在 `codemode` 段落中列为具有相同摘要的命名空间（参见[查找工具](codemode.md#find-tools)）；`mcp_servers` 段落保留失败或需要登录的服务器。`api()`、`describeNamespace()` 和 `searchTools()` 的 `namespace` 选项接受 `mcp__dev-radius`、`mcp__dev_radius`、`dev-radius` 或 `dev_radius`。

当具有 `codemode` 暴露方式的服务器连接时，Pi 激活 `codemode`。对于具有 `deferred` 暴露方式的服务器，它激活 `tool_search`。要让模型无需搜索就看到工具，请用 `toolExposure` 给它 `direct` 暴露方式。具有某些提供方拒绝的参数名称（字母、数字、`_`、`.` 和 `-` 之外的任何字符，例如 `$vectorSearch`）的 `direct` 工具改从 codemode 到达，因为声明它会使每个请求失败；Pi 会在其他需要关注的问题中说明。

`toolExposure` 为单个工具覆盖服务器暴露方式。键是精确的服务器工具名称或模式，其中 `*` 匹配任意字符。精确名称胜过模式；在模式中，第一个匹配胜出。具有 `hidden` 暴露方式的服务器可以只暴露选定的工具：

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "exposure": "deferred",
      "toolExposure": {
        "search_code": "direct",
        "get_*": "codemode",
        "delete_*": "hidden"
      }
    }
  }
}
```

`pi mcp list` 标记暴露方式与服务器不同的工具。`/mcp` 中的 Tools 视图也显示生效的暴露方式。

具有 `codemode` 或 `deferred` 暴露方式的工具可以通过任一间接机制到达：codemode 脚本可以调用它们，`tool_search` 可以加载它们。Codemode 调用不依赖活动工具集，因此在 `/tree`、恢复和分叉之后仍可用。由 `tool_search` 加载的工具记录在对话记录中，并在该分支上保持声明。

除非其条目之一以 `mcp__` 开头，否则 `--tools` 不移除 MCP 工具；`pi --tools read,codemode,'mcp__radius__*'` 只保留 `radius` 的工具。`--exclude-tools` 接受相同的模式，`--no-mcp` 为单次运行禁用 MCP（参见[工具](cli.md#mcp-tools)）。

要在没有 MCP 服务器的情况下保持 `codemode` 激活，请将 `"defaultTools": ["+codemode"]` 添加到[设置](settings.md#tools)。要防止自动激活 codemode，请在 `mcpServers` 旁设置 `"autoEnableCodemode": false`。项目值覆盖用户级值。当 `codemode` 和 `tool_search` 都未激活且非 direct 工具无法调用时，Pi 警告一次。

超过 20 KB 的文本结果到达模型时，中间部分被替换为 `…N chars truncated…` 标记。完整文本保存到结果中命名的临时文件。Codemode 脚本接收完整结果，并可以在将输出返回给模型之前缩减它。

Codemode 脚本接收完整的 MCP `CallToolResult`，包括 `content`、`structuredContent` 和 `isError`。带 `isError` 的结果在脚本内解析，但对直接调用报告为错误。`image(result.content[0])` 转发图片块。服务器指令不属于任何工具描述；指令较短时 `api("<server>")` 将其与服务器的工具一起显示，`describeNamespace("mcp__<server>")` 完整返回它们以及服务器的工具名称。

<a id="use-resources"></a>

## 使用资源

当已连接的服务器提供[资源](https://modelcontextprotocol.io/specification/2025-11-25/server/resources)时，Pi 添加 Codex 和 OpenCode 使用的资源工具：

- `list_mcp_resources` 以 JSON 列出资源：`{ server?, resources: [{ server, uri, name, ... }], nextCursor? }`。带 `server` 时列出一页；`cursor` 继续下一页。不带 `server` 时列出每个服务器的每个资源。
- `list_mcp_resource_templates` 列出服务器未直接列出的资源的 URI 模板。
- `read_mcp_resource` 按 `server` 和 `uri` 读取资源。文本以文本到达模型，图片以图片到达。其他二进制资源保存到临时文件，模型接收路径。脚本接收 `{ server, uri, contents }`。

这些工具到达每个已启用、非 hidden 且有资源的服务器。它们的暴露方式是这些服务器中最宽的：`direct`，然后是 `codemode` 或 `deferred`。工具结果中的资源链接标识 `read_mcp_resource` 和服务器。

MCP Apps 的资源（由 `ui://` URI 或 `text/html;profile=mcp-app` 标识）被省略，因为 Pi 不渲染它们。资源图标也被省略。

读取和列出资源在临时 HTTP 错误（408、429 或 5xx）后重试一次。工具调用不重试，因为服务器可能已经执行了它们。

<a id="permissions"></a>

## 权限

每次 MCP 调用都经过 Pi 的工具管道。因此扩展的 `tool_call` 和 `tool_result` 处理器（包括权限门控）适用于 MCP 工具。从 codemode 脚本发起的调用携带 codemode 调用 ID 作为 `parentToolCallId`。

`pi.getAllTools()` 报告每个服务器声明的注解：`readOnlyHint`、`destructiveHint`、`idempotentHint` 和 `openWorldHint`。权限扩展可以使用这些提示决定哪些调用需要确认（参见[工具暴露方式](extensions.md#tool-exposure)）。资源工具标记为只读。

<a id="extensions-and-sdk"></a>

## 扩展与 SDK

<a id="add-servers-from-extensions"></a>

### 从扩展添加服务器

扩展可以使用 `pi.registerMcpServer(name, config)` 为当前会话添加服务器，形状与 `mcpServers` 条目相同（参见[扩展中的 MCP 服务器](extensions.md#mcp-servers)）。已注册的服务器像已配置的服务器一样连接，并在 `/mcp` 中以该扩展为来源出现。

启用状态或暴露方式的更改仅适用于当前会话。同名的文件配置服务器优先，`/mcp` 列出被覆盖的注册。`pi mcp` shell 命令不加载扩展，只看到文件配置的服务器。

<a id="replace-the-built-in-mcp-support"></a>

### 替换内置 MCP 支持

注册 `/mcp` 的已安装扩展（例如 `pi-mcp-adapter`）会替换会话的内置 MCP 支持。Pi 随后不在会话中读取 `mcp.json` 或连接其服务器，`/mcp` 属于该扩展。移除扩展以恢复内置行为。要在没有替换的情况下禁用内置 MCP 支持，请在 `pi config` 的 Built-in 下禁用 `mcp`，或在[设置](settings.md#resources)中设置 `"extensions": ["-builtin:mcp"]`。`--no-mcp` 为单次运行禁用它。

注册 `codemode` 或 `tool_search` 的扩展同样会用该名称替换内置工具。Pi 为 MCP 服务器激活替换，并仅在其声明 [`reachesTools`](extensions.md#tool-exposure) 时才等待其调用所需的服务器。Shell 级 `pi mcp` 命令始终使用内置实现。

<a id="use-mcp-from-the-sdk"></a>

### 从 SDK 使用 MCP

SDK 会话不加载内置扩展。将 MCP 扩展、用于 `codemode` 服务器的 codemode 扩展以及用于 `deferred` 服务器的工具搜索扩展添加到资源加载器。参见 [Codemode 与 MCP](sdk.md#codemode-mcp)。