# SDK

`@earendil-works/pi-coding-agent` 把 Pi 嵌入 Node.js 或 Bun 进程。它提供对命令行应用所用的智能体、会话、工具、模型和资源的直接 TypeScript 访问。

进程内 TypeScript 集成请使用 SDK。与语言无关的隔离子进程请参见[CLI 集成](cli-integration.md)。

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();

try {
  await session.prompt("What files are in the current directory?");
  console.log(session.getLastAssistantText());
} finally {
  session.dispose();
}
```

这会使用工作目录、发现的资源、已存储的设置和已配置的凭据。`prompt()` 在运行结束时解析完成。

[完整的最小示例](../../examples/sdk/01-minimal.ts)还会流式输出文本事件。所有 [SDK 示例](../../examples/sdk/)都会随仓库一起做类型检查。

<a id="session-management"></a>

## 会话生命周期

`createAgentSession()` 创建一个 `AgentSession`。会话拥有一次对话、其模型和工具、排队的消息、压缩状态以及扩展运行时。

通过 `session.messages`、`session.model`、`session.thinkingLevel`、`session.systemPrompt` 和 `session.getActiveToolNames()` 读取当前状态。

`session.systemPrompt` 是只读的，返回当前生效的系统提示词，包括尚未发送给模型的更改。工具变更会在下一次请求之前声明给模型。

<a id="sessionmanager-api"></a>

### 会话存储

会话默认是持久化的。`SessionManager` 拥有持久化或内存中的条目树，并跟踪其活动叶节点。分支会更改该叶节点，但不会删除被放弃的分支。Pi 重建模型上下文时，管理器选择活动分支并应用压缩。

`SessionManager` 是最终模型上下文的权威来源。要恢复外部历史，请使用包含这些条目的管理器构造会话。给 `session.agent.state.messages` 赋值不会替换持久化的上下文。

当宿主不需要会话文件时，使用内存管理器：

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
});
```

经检查的[会话示例](../../examples/sdk/11-sessions.ts)展示了创建、打开、继续、列出和分叉会话。[会话文件格式](session-format.md)定义了持久化的 JSONL 约定，[消息类型](message-types.md)定义了对话记录值。精确的方法和签名请使用导出的 TypeScript 声明或 [`session-manager.ts`](../../src/core/session-manager.ts)。

`cwd` 选择用于项目资源发现、上下文文件、会话分组和内置工具路径的工作区。当目标不同于 `process.cwd()` 时请显式传入。

`session.dispose()` 中止活动工作、使扩展上下文失效、从智能体断开并移除事件监听器。不再需要会话时调用它。

`AgentSessionRuntime` 增加了 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。每个操作都会替换活动的 `AgentSession`，并为目标工作目录重建服务。被替换的模型运行时会释放，因此工厂每次必须返回新的运行时或同一个运行时，绝不能返回更早的运行时。

运行时替换后，订阅属于旧的 `AgentSession`，必须重新绑定。参见[会话运行时示例](../../examples/sdk/13-session-runtime.ts)。

## 发送提示词

`prompt()` 会处理扩展命令并展开基于文件的提示词模板，然后普通用户消息才进入智能体。对于被接受的智能体运行，它在运行结束时（包括自动重试）解析完成。

当会话已经在流式输出时发送的提示词必须指明是引导当前运行还是跟随其后。不带该选择调用 `prompt()` 会被拒绝，而不是猜测。这也适用于会话空闲时发送的提示词：如果另一个提示词在这次 `prompt()` 运行其 `input` 处理器或认证检查时启动了运行（例如同一 tick 内的两个 `prompt()` 调用），它会排入该运行或以同样方式被拒绝。

引导消息在当前助手轮次及其工具调用之后进入。后续消息在当前运行完成待办工作后进入。`steer()` 和 `followUp()` 直接暴露这些行为，并在输入被排队时（包括经过扩展转换后）返回 `"queued"`，或在被扩展消费时返回 `"handled"`。

`abort()` 停止当前操作并等待会话变为空闲。`waitForIdle()` 等待但不中止它。

## 订阅事件

当宿主需要流式输出时，请在发送提示词之前订阅：

```typescript
const unsubscribe = session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

try {
  await session.prompt("Explain this repository");
} finally {
  unsubscribe();
}
```

会话事件报告消息更新、工具执行、队列、压缩、重试和运行生命周期变化。

`message_end` 包含权威的完整消息。`agent_end` 标记一次底层智能体运行的结束，但自动恢复或排队工作仍可能继续。

当宿主需要知道 Pi 不会自动继续时，请使用 `agent_settled`。

## 配置会话

没有覆盖项时，工厂会创建一个 `ModelRuntime`、基于文件的 `SettingsManager`、持久化的 `SessionManager`、`DefaultResourceLoader` 以及已配置的默认工具。

每个边界都可以显式提供：

- `modelRuntime`、`model`、`thinkingLevel` 和 `scopedModels` 控制模型访问和选择。
- `settingsManager` 提供合并后的设置或内存配置。
- `sessionManager` 提供持久化或内存中的对话历史。
- `resourceLoader` 提供扩展、技能、提示词模板、主题和上下文文件。
- `tools`、`noTools`、`excludeTools` 和 `customTools` 控制活动工具集。

当你想要标准发现并带有选定覆盖项时，使用 `DefaultResourceLoader`。当宿主完全拥有资源存储和发现时，提供自定义 `ResourceLoader`。

<a id="inlineextension"></a>

内联扩展工厂可以通过 `DefaultResourceLoader` 提供。只在需要在诊断和启动输出中有稳定名称时，才为 `InlineExtension` 指定名称。带名称且 `replaceable: true` 的内联扩展，在另一个扩展注册了与其加载期间所注册名称相同的工具、命令或标志时会被省略，而不是两者带着冲突加载。CLI 内置的 codemode、tool search 和 MCP 扩展是可替换的。带名称且 `builtin: true` 的条目不是内联扩展：它提供 `builtin:<name>` 扩展的代码，加载方式与已配置的扩展文件相同。它默认加载，列在 `pi config` 中，可通过 `extensions` 设置中的 `-builtin:<name>` 或 `noExtensions` 禁用；`additionalExtensionPaths: ["builtin:<name>"]` 显式加载它。它在项目信任解析后加载，因此无法处理 `project_trust`。CLI 的内置扩展使用了此机制。

<a id="codemode-mcp"></a>

CLI 将 `codemode`、`tool_search` 和 MCP 作为内置扩展加载。SDK 会话不会；请把 `createCodemodeExtension()`、`createToolSearchExtension()` 和 `createMcpExtension()` 添加到 `DefaultResourceLoader` 的 `extensionFactories` 中。`codemode` 和 `tool_search` 以未激活状态注册：通过 `defaultTools` 设置启用它们（`["+codemode", "+tool_search"]` 会保留其他默认工具），或让 MCP 扩展激活它们：`codemode` 对应使用 `codemode` 暴露方式的服务器，`tool_search` 对应使用 `deferred` 暴露方式的服务器。MCP 扩展在 `session_start` 时连接其服务器，因此请调用 `session.bindExtensions()`。参见 [Codemode 与 MCP](../../examples/sdk/14-codemode-mcp.ts)。

[模型](../../examples/sdk/02-custom-model.ts)、[工具](../../examples/sdk/05-tools.ts)、[扩展](../../examples/sdk/06-extensions.ts)和[完全控制](../../examples/sdk/12-full-control.ts)的专题示例请参见对应链接。

## 示例

| 示例 | 用途 |
|---|---|
| [最小示例](../../examples/sdk/01-minimal.ts) | 创建、发送提示词、观察并释放会话 |
| [自定义模型](../../examples/sdk/02-custom-model.ts) | 选择模型和思考级别 |
| [系统提示词](../../examples/sdk/03-custom-prompt.ts) | 替换或追加系统提示词 |
| [技能](../../examples/sdk/04-skills.ts) | 发现、过滤并添加技能 |
| [工具](../../examples/sdk/05-tools.ts) | 选择内置工具及其工作目录 |
| [扩展](../../examples/sdk/06-extensions.ts) | 加载基于文件的扩展和内联扩展 |
| [上下文文件](../../examples/sdk/07-context-files.ts) | 添加或替换项目指令 |
| [提示词模板](../../examples/sdk/08-prompt-templates.ts) | 添加文件形式的提示词模板 |
| [凭据](../../examples/sdk/09-api-keys-and-oauth.ts) | 配置凭据和模型存储 |
| [设置](../../examples/sdk/10-settings.ts) | 提供基于文件或内存的设置 |
| [会话](../../examples/sdk/11-sessions.ts) | 控制会话持久化和恢复 |
| [完全控制](../../examples/sdk/12-full-control.ts) | 替换默认的发现和状态服务 |
| [会话运行时](../../examples/sdk/13-session-runtime.ts) | 安全地替换活动会话 |
| [Codemode 与 MCP](../../examples/sdk/14-codemode-mcp.ts) | 添加 `codemode`、`tool_search` 和 MCP 扩展 |

<a id="exports"></a>

## 资源

- [选择模型](models.md)涵盖模型选择和兼容端点；[模型提供方](providers.md)涵盖凭据和提供方专属设置。
- [配置](configuration.md)说明常规发现和设置；[设置](settings.md)列出所有设置。
- [会话与上下文](sessions.md)说明会话行为；[会话格式](session-format.md)定义持久化条目；[消息类型](message-types.md)定义共享的对话记录值。
- [扩展](extensions.md)、[技能](skills.md)和[提示词模板](prompt-templates.md)记录了通过 `ResourceLoader` 提供的资源。
- [CLI 集成](cli-integration.md)介绍了进程内 SDK 集成之外的打印、JSON 和 RPC 替代方案。