> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-mcp

一个小型、独立的 Model Context Protocol 客户端。它不依赖官方 MCP SDK 或其他 pi 包。

该包提供与传输方式无关的客户端核心、stdio 与 Streamable HTTP 传输、通过管道连接在别处启动的程序的 stdio 传输，以及内存中的测试传输。

## 用法

```typescript
import { McpClient, StdioTransport } from "@earendil-works/pi-mcp";

const transport = new StdioTransport({
	command: "npx",
	args: ["-y", "@modelcontextprotocol/server-filesystem", "/workspace"],
});
const client = new McpClient({
	name: "my-client",
	version: "1.0.0",
	roots: [{ uri: "file:///workspace", name: "workspace" }],
});

await client.connect(transport);
const tools = await client.listTools();
const result = await client.callTool("search", { query: "MCP" });
await client.close();
```

对于远程服务器，使用 `new StreamableHttpTransport({ url, headers })`。可以为代理或自定义网络注入 `fetch`。

MCP 传输负责分帧和 I/O。它将单条 JSON-RPC 消息投递给 `McpClient`；客户端负责请求关联、初始化、超时、取消、服务器请求以及协议级辅助函数。

### 协议版本

MCP `2026-07-28` 是无状态修订版：没有 `initialize` 握手，也没有会话，每个请求都在 `_meta` 中携带协议版本以及客户端的信息和能力。更早的修订版以 `initialize` 开始。

`McpClient` 会先发送 `initialize`，因此所有更早修订版的服务器都能看到它们一直看到的内容。同时支持两种修订版的服务器会响应它并停留在更早的修订版。只有当服务器拒绝 `initialize`（返回 JSON-RPC 错误，或通过 HTTP 返回状态 400）时，客户端才发送 `server/discover`，并且当服务器列出 `2026-07-28` 时使用该修订版。如果 `server/discover` 也失败，`connect()` 会以 `McpInitializeRejectedError`（`rejection`、`discoverError`）失败。一些只支持 `2026-07-28` 的 stdio 服务器在拒绝 `initialize` 后会退出，或在该进程上拒绝 `server/discover`；用 `protocol: "2026-07-28"` 建立的新进程连接可与它们配合，pi 的编码智能体就是这样做的。`protocol: "2026-07-28"` 会跳过 `initialize`，只使用无状态修订版，对同时支持两种修订版的服务器也是如此。

在无状态修订版上，客户端会：

- 对于要求输入的响应（`resultType: "input_required"`），使用该输入请求方法对应的处理器作答（`roots/list` 由 `roots` 提供，或来自通过 `setRequestHandler` 注册的处理器），并在带上答案后重新发送请求。没有对应处理器的输入会使请求失败。
- 通过 HTTP（带 `sendsHeaders` 的传输）发送 `Mcp-Method`、`Mcp-Name` 以及工具的 `x-mcp-header` 注解所要求的 `Mcp-Param-*` 标头；略去注解无效的工具（通过 `onError` 报告）；当服务器报告标头不匹配时，重新列出一次工具。
- 设置了 `logLevel` 选项时，在每个请求中请求该级别的日志消息。
- 由于该修订版没有 `ping`，改用 `server/discover` 发送 ping。

#### 扩展

MCP 扩展（例如用于文件上传的 `io.modelcontextprotocol/files`）在 `capabilities.extensions` 中声明，并随每个请求发送；`serverCapabilities.extensions` 保存服务器支持的内容。除非请求指定了 `onExtensionResult`，否则扩展自身结果类型的结果会使请求失败。该处理器接收完整结果，执行扩展要求的工作，并返回要继续使用的 `requestState`；客户端带上该 `requestState` 重新发送同一请求（相同参数和标头，新 id）。如果处理器抛出异常，或后续尝试失败，不会再发送任何内容。

```typescript
const client = new McpClient({
	name: "my-app",
	version: "1.0.0",
	capabilities: { extensions: { "io.modelcontextprotocol/files": { upload: {} } } },
});
await client.connect(transport);
const result = await client.callTool("save_to_folder", args, {
	onExtensionResult: async ({ resultType, uploads, requestState }, { signal }) => {
		if (resultType !== "upload_required" || typeof requestState !== "string") throw new Error("Unexpected result");
		await uploadFiles(uploads, signal); // 宿主检查目标并发送字节
		return { requestState };
	},
});
```

`listen(filter)` 打开一个 `subscriptions/listen` 流；此类服务器需要靠它向 `onNotification` 监听器发送 `notifications/tools/list_changed` 等通知。当服务器确认该流时，它会解析完成，并给出服务器同意的通知类型；`closed` 在流结束时落定，`close()` 会结束该流。

### 在别处启动的 stdio 服务器

`PipeTransport` 在由其他程序启动的程序上使用 MCP 的 stdio 分帧，例如在另一台机器上。`open` 启动程序，将其 stdout 和 stderr 连接到给定的处理器，并返回一个 `McpPipe`（`write`、`closeStdin`、用于杀死的 `close`，以及 `exited` promise）。`@earendil-works/pi-env` 的 `openProcess()` 无需适配器即可返回一个：

```typescript
import { openProcess } from "@earendil-works/pi-env";
import { PipeTransport } from "@earendil-works/pi-mcp";

const transport = new PipeTransport({
	open: (handlers) => openProcess(connection, { cwd, argv, ...handlers }),
});
await client.connect(transport);
```

关闭传输会关闭程序的 stdin，如果程序在 `closeTimeoutMs`（默认 2000）后仍未退出，则将其杀死。程序结束时传输也会关闭。

### 提供给 LLM 的工具

`toLlmContent(result)` 将 `CallToolResult` 转换为模型可用的文本和图像内容，形式与 `@earendil-works/pi-ai` 的 `TextContent` 和 `ImageContent` 一致。文本和图像原样传递，内嵌的文本和图像资源会被解包，而音频、资源链接和二进制资源会变成简短的文本占位符。没有内容块但包含 `structuredContent` 的结果会转换为其 JSON。

将 MCP 工具包装为 `pi-agent-core` 的 `AgentTool`：

```typescript
import type { AgentTool } from "@earendil-works/pi-agent-core";
import { toLlmContent } from "@earendil-works/pi-mcp";

const tools: AgentTool[] = (await client.listTools()).map((tool) => ({
	// 提供方最多允许 64 个 [A-Za-z0-9_-] 字符。
	name: `mcp_${tool.name}`.replace(/[^A-Za-z0-9_-]/g, "_").slice(0, 64),
	label: tool.title ?? tool.name,
	description: tool.description ?? tool.name,
	// 提供方要求对象 schema，有些提供方会拒绝没有 `properties` 的 schema。
	parameters: { ...tool.inputSchema, type: "object", properties: tool.inputSchema.properties ?? {} },
	execute: async (_toolCallId, params, signal) => {
		const result = await client.callTool(tool.name, params as Record<string, unknown>, { signal });
		// MCP 在结果中报告工具失败，而不是将其作为协议错误。
		return { content: toLlmContent(result), details: undefined, isError: result.isError === true };
	},
}));
```

对于像 pi 的编码智能体那样命名工具的应用：`createMcpToolName(server, tool, isTaken)` 会构建 `mcp__<server>__<tool>`，限制为提供方可接受的字符和 64 字符长度，并为过长的名称以及 `isTaken` 报告已被其他工具使用的名称添加哈希后缀。`mcpNamespace(server)` 是服务器工具名称的前缀。`normalizeMcpInputSchema()` 将输入 schema 转换为带 `properties` 的对象 schema，而 `limitMcpContent(content, saveOutput)` 通过截断中间部分，将面向模型的文本控制在 `MCP_OUTPUT_MAX_BYTES`（20KB）以内；提供 `saveOutput` 时，它会保存完整文本并返回模型可读取该文本的路径。`toMcpModelContent(server, result, { saveOutput, readResourceTool })` 按 pi 的方式为模型转换结果的各个块：文本 blob 作为文本，二进制资源通过 `saveOutput` 保存，资源链接则指向 `readResourceTool`。`createMcpResultSchema(tool.outputSchema)` 是面向程序（例如代码模式脚本）的输出 schema，这些程序会获得工具的完整 `CallToolResult`，并以工具自身的输出 schema 作为 `structuredContent`。

[mcp-codemode 示例](https://github.com/earendil-works/pi/tree/main/packages/agent/examples/mcp-codemode)还会转发进度、透传 `structuredContent`，并允许 `@earendil-works/pi-codemode` 脚本调用这些工具。

### OAuth

`@earendil-works/pi-mcp/oauth` 提供 MCP OAuth 客户端子集，不依赖官方 SDK：

```typescript
import { McpClient, StreamableHttpTransport } from "@earendil-works/pi-mcp";
import {
	adaptOAuthProvider,
	authorizeMcp,
	McpOAuthAuthorizationRequiredError,
	McpOAuthProvider,
	OAuthCallbackServer,
} from "@earendil-works/pi-mcp/oauth";

const serverUrl = "https://mcp.example.com/mcp";
const callback = await OAuthCallbackServer.listen();
let authorizationUrl: URL | undefined;
const oauth = new McpOAuthProvider({
	serverUrl,
	redirectUrl: callback.redirectUrl,
	clientMetadata: { client_name: "My MCP client" },
	onRedirect: (url) => {
		authorizationUrl = url;
	},
});

const connect = () => {
	const client = new McpClient({ name: "my-client", version: "1.0.0" });
	return {
		client,
		connected: client.connect(
			new StreamableHttpTransport({ url: serverUrl, authProvider: adaptOAuthProvider(oauth) }),
		),
	};
};

const first = connect();
try {
	await first.connected;
} catch (error) {
	if (!(error instanceof McpOAuthAuthorizationRequiredError)) throw error;
	const state = await oauth.state();
	const result = callback.waitForCallback(state);
	// 在此处在用户的浏览器中打开 authorizationUrl。
	const { code } = await result;
	await authorizeMcp(oauth, { serverUrl, authorizationCode: code });
}

const { client, connected } = connect();
await connected;
```

将 `McpOAuthStateStore` 注入 `McpOAuthProvider` 可获得持久凭据。该包不会打开浏览器，也不会选择凭据的存储位置。

#### 分两步登录

`startMcpSignIn()` 和 `completeMcpSignIn()` 执行 pi 使用的登录，但被拆成两半，使后一半能在另一个请求中使用相同的状态存储（`McpOAuthServerStore`：带刷新锁的状态存储）运行。调用方选择重定向 URI：回环 URI，或自己的 HTTPS 回调路由。`startMcpSignIn()` 会首先尝试在存储的刷新锁下刷新已存储的令牌，因此切勿在持有该锁时调用它；它的 `redirect` 结果是纯数据，应用可以将其持久化，直到响应到达。向 `completeMcpSignIn()` 传入相同的选项，包括你选择的重定向 URI（不是 `started.redirectUrl`，后者可能是特定于 MCP 服务器的变体）。

```typescript
import { completeMcpSignIn, responseFromRedirectUrl, startMcpSignIn } from "@earendil-works/pi-mcp/oauth";

const signIn = { serverUrl, store, settings: {}, redirectUrl: "https://app.example/mcp/callback", clientName: "My app" };
const started = await startMcpSignIn(signIn);
if (started.kind === "redirect") {
	// 将浏览器发送到 started.authorizationUrl；保留 `started` 直到响应到达。
	// 之后，回调路由从其查询参数构建 { code, state, iss }；粘贴的 URL 则通过同一函数处理：
	const response = responseFromRedirectUrl(pastedUrl, started);
	await completeMcpSignIn({ ...signIn, authorization: started, response });
}
```

对于同一机器上的浏览器，`listenForLoopbackSignIn()` 启动回环回调服务器并返回其重定向 URI，`waitForLoopbackSignIn()` 等待其上的响应或粘贴的重定向 URL。`clientMetadataDocuments` 让支持客户端 ID 元数据文档（Client ID Metadata Documents）的授权服务器通过应用发布的文档来识别应用，而不必注册客户端。`createMcpAuthProvider()` 是连接对应的 `AuthProvider`：它刷新已存储的令牌，并在用户必须登录时抛出 `McpOAuthAuthorizationRequiredError`。

OAuth 实现改编自采用 MIT 许可证的 Model Context Protocol TypeScript SDK v1.29.0。其许可证包含在 `THIRD_PARTY_NOTICES/` 下。

### 配置

`validateMcpServerConfig(name, entry, options)` 校验 MCP 客户端共享的 `mcpServers` 结构中的一个条目：stdio 服务器（`command`、`args`、`env`、`cwd`）、Streamable HTTP 服务器（`url`、`headers`、`oauth`），以及 `enabled`、`description`、`timeout` 和 `protocol`。它返回 `{ kind: "stdio" | "http", config }` 或 `{ kind: "invalid", error }`。它不认识的字段会保留在 `config` 中，类型为 `unknown`，由应用随后根据需要在相应 `kind` 下检查。解析 `${VAR}` 引用和相对路径留给应用处理。`oauth.clientRegistration: "cimd"` 仅在提供 `options.checkMetadataDocumentCallback` 时被接受，该回调检查应用的客户端 ID 元数据文档列出了该回调。

```typescript
import { validateMcpServerConfig } from "@earendil-works/pi-mcp";

for (const [name, entry] of Object.entries(file.mcpServers)) {
	const result = validateMcpServerConfig(name, entry);
	if (result.kind === "invalid") errors.push(result.error);
	else if (result.config.shared !== undefined && typeof result.config.shared !== "boolean") {
		errors.push(`server "${name}": shared must be a boolean`);
	} else servers.set(name, result);
}
```

对不含 `command`、`url` 或 `type` 的条目，`isMcpServerOverride(entry)` 返回 true；应用将它们视为覆盖另一个文件中定义的服务器中的少数几个字段。

`@earendil-works/pi-mcp/config-schema` 具有与 JSON Schema 相同的结构，使用 [`@earendil-works/pi-schema`](../schema/README.md) 构建；上述配置类型由它派生。`McpStdioServerSchema` 和 `McpHttpServerSchema` 是封闭的条目 schema，例如可用于配置文件的编辑器 schema。应用若要添加自己的字段，可使用相同的 pi-schema 副本从属性映射（`mcpStdioServerProperties`、`mcpHttpServerProperties`、`mcpServerBaseProperties`、`mcpOAuthProperties`）构建条目。它不表达跨字段规则（传输方式选择、端口一致性、`cimd`）：加载文件的检查仍由 `validateMcpServerConfig` 负责。

```typescript
import { mcpServerBaseProperties, mcpStdioServerProperties } from "@earendil-works/pi-mcp/config-schema";
import { bool, obj, opt } from "@earendil-works/pi-schema";

const StdioEntrySchema = obj({ ...mcpStdioServerProperties, ...mcpServerBaseProperties, shared: opt(bool()) });
```

## 支持的协议范围

- MCP 协议版本 `2025-11-25`，并接受协商 `2025-06-18`、`2025-03-26` 或 `2024-11-05` 的服务器
- 适用于拒绝 `initialize` 的服务器（见[协议版本](#protocol-versions)）的无状态修订版 `2026-07-28`，支持 `server/discover`、多轮请求以及 `Mcp-*` HTTP 标头
- 初始化与 `notifications/initialized`
- ping
- 分页的 `tools/list`
- `tools/call`，包括结构化内容
- 进度通知与超时续期
- 请求取消
- Streamable HTTP 会话、带重连的服务器到客户端 GET 流，以及通过 `Last-Event-ID` 恢复中断的响应流
- 按规范进行 stdio 关闭（关闭 stdin，然后发送 SIGTERM，再发送 SIGKILL），并应用于服务器的整个进程组
- 通过调用方提供的管道使用 stdio（`PipeTransport`）
- 服务器发起的 `ping` 和 `roots/list` 请求
- 通过通用通知 API 接收日志和工具列表变更通知
- OAuth 受保护资源与授权服务器发现
- PKCE 授权码流程、动态客户端注册、令牌刷新（并发的 401 共享一次刷新），以及针对 `insufficient_scope` 的升级授权（step-up authorization）

批量 JSON-RPC 消息、旧版 HTTP+SSE、服务器、采样和任务不在初始核心范围内。

## 测试

`@earendil-works/pi-mcp/testing` 导出 `createInMemoryTransportPair()`，用于客户端和适配器测试。