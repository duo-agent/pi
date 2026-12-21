> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-agent-core

带有工具执行和事件流的有状态智能体。构建于 `@earendil-works/pi-ai` 之上。

## 安装

```bash
npm install @earendil-works/pi-agent-core
```

## 快速开始

```typescript
import { Agent } from "@earendil-works/pi-agent-core";
import { createModels } from "@earendil-works/pi-ai";
import { anthropicProvider } from "@earendil-works/pi-ai/providers/anthropic";

const models = createModels();
models.setProvider(anthropicProvider());
const model = models.getModel("anthropic", "claude-sonnet-4-6");
if (!model) throw new Error("Model not found");

const agent = new Agent({
  initialState: {
    systemPrompt: "You are a helpful assistant.",
    model,
  },
  streamFn: models.streamSimple.bind(models),
});

agent.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    // 仅流式输出新的文本块
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await agent.prompt("Hello!");
```

## 核心概念

### AgentMessage 与 LLM Message 的区别

智能体使用 `AgentMessage`，这是一种灵活的类型，可以包含：
- 标准 LLM 消息（`user`、`assistant`、`toolResult`）
- 通过声明合并添加的自定义应用消息类型

LLM 只理解 `user`、`assistant` 和 `toolResult`。`convertToLlm` 函数在每次调用 LLM 之前过滤并转换消息，从而弥合这一差距。

### 消息流

```
AgentMessage[] → transformContext() → AgentMessage[] → convertToLlm() → Message[] → LLM
                    (optional)                           (required)
```

1. **transformContext**：裁剪旧消息，注入外部上下文
2. **convertToLlm**：过滤仅用于 UI 的消息，将自定义类型转换为 LLM 格式

## 事件流

智能体会发出事件以供 UI 更新。理解事件顺序有助于构建响应式界面。

### prompt() 事件序列

调用 `prompt("Hello")` 时：

```
prompt("Hello")
├─ agent_start
├─ turn_start
├─ message_start   { message: userMessage }      // 你的提示词
├─ message_end     { message: userMessage }
├─ message_start   { message: assistantMessage } // LLM 开始响应
├─ message_update  { message: partial... }       // 流式分块
├─ message_update  { message: partial... }
├─ message_end     { message: assistantMessage } // 完整响应
├─ turn_end        { message, toolResults: [] }
└─ agent_end       { messages: [...] }
```

### 带工具调用时

如果助手调用工具，循环会继续：

```
prompt("Read config.json")
├─ agent_start
├─ turn_start
├─ message_start/end  { userMessage }
├─ message_start      { assistantMessage with toolCall }
├─ message_update...
├─ message_end        { assistantMessage }
├─ tool_execution_start  { toolCallId, toolName, args }
├─ tool_execution_update { partialResult }           // 如果工具流式输出
├─ tool_execution_end    { toolCallId, result }
├─ message_start/end  { toolResultMessage }
├─ turn_end           { message, toolResults: [toolResult] }
│
├─ turn_start                                        // 下一个回合
├─ message_start      { assistantMessage }           // LLM 对工具结果作出响应
├─ message_update...
├─ message_end
├─ turn_end
└─ agent_end
```

工具执行模式可配置：

- `parallel`（默认）：顺序预检工具调用，并发执行允许的工具，每个工具最终确定后立即发出 `tool_execution_end`，然后按助手消息中的原始顺序发出 toolResult 消息和 `turn_end.toolResults`
- `sequential`：逐个执行工具调用，与过去的行为一致

在并行模式下，工具完成事件遵循工具完成顺序，但持久化的 toolResult 消息仍遵循助手消息中的原始顺序。

可通过智能体配置中的 `toolExecution` 全局设置该模式，也可通过 `AgentTool` 上的 `executionMode` 按工具设置。如果批次中任何工具调用指向带 `executionMode: "sequential"` 的工具，无论全局设置如何，整个批次都会顺序执行。

`beforeToolCall` 钩子在 `tool_execution_start` 和参数解析校验之后运行。它可以阻止执行，并在被阻止的结果上附加 `terminate: true`。`afterToolCall` 钩子在工具执行完成之后、且在发出 `tool_execution_end` 和最终工具结果消息事件之前运行。

工具、被阻止的 `beforeToolCall` 结果以及 `afterToolCall` 覆盖项都可以返回 `terminate: true`，以提示应跳过自动的后续 LLM 调用。只有当该批次中每个最终确定的工具结果都设置 `terminate: true` 时，循环才会提前停止。混合批次照常继续。

使用 `Agent` 类时，助手 `message_end` 的处理被视为工具预检开始前的屏障。这意味着 `beforeToolCall` 看到的智能体状态已经包含请求该工具调用的助手消息。

### 请求准备与回合收尾

`prepareRequest` 在每个对话式提供方请求之前立即运行，包括第一个请求。用于在待处理输入发出之后安装规范化的持久上下文：

```typescript
agent.prepareRequest = async ({ context }) => ({
  context: { ...context, messages: await session.loadModelContext() },
});
```

`prepareRequest` 不会轮询队列。在其运行期间排队的 steering 会等待下一次正常的 steering 轮询。

`finishTurn` 在助手消息和所有工具结果最终确定之后、`turn_end` 之前运行。它会在正常、错误和中止响应中运行：

```typescript
agent.finishTurn = async ({ message }) => {
  if (message.stopReason === "error" || message.stopReason === "aborted") return;
  if (shouldEndRun(message)) return { action: "end" };
  return needsAnotherResponse(message) ? { action: "continue" } : undefined;
};
```

返回 `undefined` 会保留正常的调度逻辑。`{ action: "end" }` 会在 `turn_end` 后立即停止，不再轮询 steering 或 follow-up 队列，也不再准备下一次请求。对于正常响应，`{ action: "continue" }` 确保再进行一次提供方请求。如果工具结果、steering 或 follow-up 已经引发该请求，它们就满足这一决定，不会发出额外请求；否则循环会发出一次仅带上下文的请求。错误和中止响应仍是硬退出，因此其决定会被忽略。下一次请求后 `finishTurn` 会再次运行，因此无条件返回 `{ action: "continue" }` 会造成无限循环。

要从已移除的 `shouldStopAfterTurn` 迁移，请返回 `{ action: "end" }`。请对错误和中止响应加保护，以保留旧钩子仅在正常响应时调用的行为，尤其在谓词有副作用或假设响应成功时：

```typescript
finishTurn: async (turn, signal) => {
  if (turn.message.stopReason === "error" || turn.message.stopReason === "aborted") return;
  return (await shouldStop(turn, signal)) ? { action: "end" } : undefined;
},
```

每个提供方回合都遵循以下生命周期：

```text
选中的输入事件
→ prepareRequest
→ 提供方响应
→ 工具结果
→ finishTurn
→ turn_end
→ 现有的继续调度或 agent_end
```

### continue() 与排队输入

`continue()` 保留其现有的队列行为。空对话记录和仅含系统消息的对话记录会被拒绝，且不消耗队列。非助手结尾会从现有上下文继续：启动时会轮询 steering，而 follow-up 输入会等到响应自然停止后再处理。

```typescript
agent.followUp({ role: "user", content: "After the retry", timestamp: Date.now() });
await agent.continue(); // 第一次请求会重试现有的 user/toolResult 结尾。
```

助手结尾无法直接发送，因此 `continue()` 会回退到一批排队的 steering，然后是一批排队的 follow-up。队列模式仍然控制该选中批次包含一条消息还是全部消息：

```typescript
agent.steer({ role: "user", content: "Continue from here", timestamp: Date.now() });
await agent.continue(); // 仅因为结尾是助手消息，才使用排队的消息。
```

### 事件类型

| 事件 | 说明 |
|-------|-------------|
| `agent_start` | 智能体开始处理 |
| `agent_end` | 本次运行的最终事件。对此事件进行等待的订阅者仍计入落定 |
| `turn_start` | 新回合开始（一次 LLM 调用 + 工具执行） |
| `turn_end` | 回合完成，携带助手消息和工具结果 |
| `message_start` | 任意消息开始（user、assistant、toolResult） |
| `message_update` | **仅助手消息。** 包含带增量的 `assistantMessageEvent` |
| `message_end` | 消息完成 |
| `tool_execution_start` | 工具开始执行 |
| `tool_execution_update` | 工具流式输出进度 |
| `tool_execution_end` | 工具执行完成 |

`Agent.subscribe()` 监听器按注册顺序等待。`agent_end` 表示不会再发出循环事件，但 `await agent.waitForIdle()` 和 `await agent.prompt(...)` 只会在等待中的 `agent_end` 监听器完成后才落定。

## Agent 选项

```typescript
const agent = new Agent({
  // 初始状态。systemPrompt 和 tools 会成为开头的系统消息，
  // 除非 messages 已经以系统消息开头。
  initialState: {
    systemPrompt: string,
    model: Model<any>,
    thinkingLevel: "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max",
    tools: AgentTool<any>[],
    messages: AgentMessage[],
  },

  // 将 AgentMessage[] 转换为 LLM Message[]（自定义消息类型必需）
  convertToLlm: (messages) => messages.filter(...),

  // 在 convertToLlm 之前转换上下文（用于裁剪、压缩）
  transformContext: async (messages, signal) => pruneOldMessages(messages),

  // Steering 模式："one-at-a-time"（默认）或 "all"
  steeringMode: "one-at-a-time",

  // Follow-up 模式："one-at-a-time"（默认）或 "all"
  followUpMode: "one-at-a-time",

  // 必需的流函数。接收 TranscriptContext：提示词和工具
  // 位于对话记录的系统消息中，而不在 context 上。
  streamFn: models.streamSimple.bind(models),

  // 用于提供方缓存的会话 ID
  sessionId: "session-123",

  // 请求如何向提供方标识应用（pi-ai ClientIdentity），合并到
  // DEFAULT_AGENT_IDENTITY（{ attribution: PI_ATTRIBUTION, client: "pi-agent-core" }：提供方归属标头标明 pi）。
  // 传入应用的归属信息，或传入 null 不发送任何归属信息。
  identity: { attribution: { name: "my-app", url: "https://my-app.example" } },

  // 动态解析 API 密钥（用于会过期的 OAuth 令牌）
  getApiKey: async (provider) => refreshToken(),

  // 工具执行模式："parallel"（默认）或 "sequential"
  toolExecution: "parallel",

  // 在参数校验后预检每个工具调用。可以阻止执行。
  beforeToolCall: async ({ toolCall, args, context }) => {
    if (toolCall.name === "bash") {
      return { block: true, reason: "bash is disabled", terminate: true };
    }
  },

  // 在发出最终工具事件之前对每个工具结果进行后处理。
  afterToolCall: async ({ toolCall, result, isError, context }) => {
    if (toolCall.name === "notify_done" && !isError) {
      return { terminate: true };
    }
    if (!isError) {
      return { details: { ...result.details, audited: true } };
    }
  },

  // 调用不在 context.tools 中的工具时的错误文本（默认："Tool <name> not found"）。
  missingToolError: (toolCall) =>
    scriptOnly.has(toolCall.name) ? `Call ${toolCall.name} from a script instead` : undefined,

  // 在每个提供方请求之前立即重建最终确定的上下文。
  prepareRequest: async ({ context }, signal) => {
    return { context: { ...context, messages: await loadCanonicalMessages(signal) } };
  },

  // 在发出 turn_end 之前完成一个已完成的回合。
  // `continue` 确保进行一次后续请求；现有的工具/队列调度可以满足它。
  // `end` 在 turn_end 后结束本次运行，不再轮询队列。
  finishTurn: async ({ message, toolResults }, signal) => {
    return shouldContinue(message, toolResults) ? { action: "continue" } : undefined;
  },

  // 面向基于词元的提供方的自定义思考预算
  thinkingBudgets: {
    minimal: 128,
    low: 512,
    medium: 1024,
    high: 2048,
  },
});
```

## Agent 状态

```typescript
interface AgentState {
  model: Model<any>;
  thinkingLevel: ThinkingLevel;
  tools: AgentTool<any>[];
  messages: AgentMessage[];
  readonly isStreaming: boolean;
  readonly streamingMessage?: AgentMessage;
  readonly pendingToolCalls: ReadonlySet<string>;
  readonly errorMessage?: string;
}
```

通过 `agent.state` 访问状态。

对 `agent.state.tools = [...]` 或 `agent.state.messages = [...]` 赋值时，会在存储前复制顶层数组。修改返回的数组会修改当前智能体状态。

对话记录拥有系统提示词和工具声明：开头的系统消息就是提示词，后续系统消息对它打补丁（见 pi-ai 中的 `SystemMessage`）。`agent.state.systemPrompt` 是只读的，并会重放对话记录。`agent.state.tools` 是可执行工具集合；在每次请求之前，循环会将其与对话记录声明的工具进行差异比较，如果不同，就在系统消息中宣布变更（若已有待处理的系统消息，则合并进去）。pi-ai 的 `getCurrentSystemMessage(messages)` 返回重放后的头部（包括声明的工具），适用于任何消息数组，包括带自定义消息角色的智能体对话记录。

要在对话中途更改提示词，请追加一条系统消息，其中包含 `content`（添加的指令）或 `sections`（具名替换）：

```typescript
await agent.prompt([
  { role: "system", content: "", sections: { skills: "<skills>...</skills>" }, timestamp: Date.now() },
  { role: "user", content: "Continue", timestamp: Date.now() },
]);
```

在流式输出期间，`agent.state.streamingMessage` 包含当前部分助手消息。

`agent.state.isStreaming` 会保持为 `true`，直到本次运行完全落定，包括等待中的 `agent_end` 订阅者。

## 方法

### 提示

```typescript
// 文本提示
await agent.prompt("Hello");

// 带图像
await agent.prompt("What's in this image?", [
  { type: "image", data: base64Data, mimeType: "image/jpeg" }
]);

// 直接传入 AgentMessage
await agent.prompt({ role: "user", content: "Hello", timestamp: Date.now() });

// 继续现有的非助手输入；助手结尾可以回退使用排队输入
await agent.continue();
```

### 状态管理

```typescript
agent.state.model = getModel("openai", "gpt-4o");
agent.state.thinkingLevel = "medium";
agent.state.tools = [myTool];
agent.toolExecution = "sequential";
agent.beforeToolCall = async ({ toolCall }) => undefined;
agent.afterToolCall = async ({ toolCall, result }) => undefined;
agent.prepareRequest = async ({ context }) => ({
  context: { ...context, messages: await loadCanonicalMessages() },
});
agent.finishTurn = async () => undefined;
agent.state.messages = newMessages; // 顶层数组会被复制
agent.state.messages.push(message);
const nextQueuedMessages = agent.peekQueuedMessages(); // 遵循队列模式；不消耗队列
agent.reset();
```

### 会话与思考预算

```typescript
agent.sessionId = "session-123";

agent.thinkingBudgets = {
  minimal: 128,
  low: 512,
  medium: 1024,
  high: 2048,
};
```

### 控制

```typescript
agent.abort();           // 取消当前操作
await agent.waitForIdle(); // 等待完成
```

### 事件

```typescript
const unsubscribe = agent.subscribe(async (event, signal) => {
  if (event.type === "agent_end") {
    // 本次运行的最终屏障工作
    await flushSessionState(signal);
  }
});
unsubscribe();
```

## Steering 与 Follow-up

Steering 消息让你可以在工具运行时打断智能体。Follow-up 消息让你可以在智能体本应停止后排队工作。

```typescript
agent.steeringMode = "one-at-a-time";
agent.followUpMode = "one-at-a-time";

// 当智能体正在运行工具时
agent.steer({
  role: "user",
  content: "Stop! Do this instead.",
  timestamp: Date.now(),
});

// 在智能体完成当前工作后
agent.followUp({
  role: "user",
  content: "Also summarize the result.",
  timestamp: Date.now(),
});

const steeringMode = agent.steeringMode;
const followUpMode = agent.followUpMode;

agent.clearSteeringQueue();
agent.clearFollowUpQueue();
agent.clearAllQueues();
```

使用 `clearSteeringQueue`、`clearFollowUpQueue` 或 `clearAllQueues` 丢弃排队的消息。

当回合完成后检测到 steering 消息时：
1. 当前助手消息的所有工具调用均已结束
2. 注入 steering 消息
3. LLM 在下一个回合作出响应

只有在没有更多工具调用且没有 steering 消息时，才会检查 follow-up 消息。如果有排队的 follow-up，则注入它们并再运行一个回合。

## 自定义消息类型

通过声明合并扩展 `AgentMessage`：

```typescript
declare module "@earendil-works/pi-agent-core" {
  interface CustomAgentMessages {
    notification: { role: "notification"; text: string; timestamp: number };
  }
}

// 现在有效
const msg: AgentMessage = { role: "notification", text: "Info", timestamp: Date.now() };
```

在 `convertToLlm` 中处理自定义类型：

```typescript
const agent = new Agent({
  streamFn: models.streamSimple.bind(models),
  convertToLlm: (messages) => messages.flatMap(m => {
    if (m.role === "notification") return []; // 过滤掉
    return [m];
  }),
});
```

## 工具

使用 `AgentTool` 定义工具。`parameters` 可以是任意 JSON Schema 对象；使用 `@earendil-works/pi-schema` 的构建器创建时，它还会为 `params` 提供类型（其他 schema 给出 `unknown`，`AgentTool<any>` 给出 `any`）：

```typescript
import { obj, str } from "@earendil-works/pi-schema";

const readFileParameters = obj({
  path: str({ description: "File path" }),
});

const readFileTool: AgentTool<typeof readFileParameters> = {
  name: "read_file",
  label: "Read File",  // 用于 UI 显示
  description: "Read a file's contents",
  parameters: readFileParameters,
  // 覆盖此工具的执行模式（可选）。
  // "sequential" 强制整个批次逐个运行。
  // "parallel" 允许与其他工具调用并发执行。
  // 省略时，应用全局 toolExecution 配置。
  executionMode: "sequential",
  execute: async (toolCallId, params, signal, onUpdate) => {
    const content = await fs.readFile(params.path, "utf-8");

    // 可选：流式输出进度
    onUpdate?.({ content: [{ type: "text", text: "Reading..." }], details: {} });

    // 可选：在此处添加 `terminate: true`，当批次中每个最终确定的工具结果
    // 都这样做时，跳过自动的后续 LLM 调用。
    return {
      content: [{ type: "text", text: content }],
      details: { path: params.path, size: content.length },
    };
  },
};

agent.state.tools = [readFileTool];
```

### 错误处理

工具失败时**抛出错误**。不要把错误消息作为内容返回。

```typescript
execute: async (toolCallId, params, signal, onUpdate) => {
  if (!fs.existsSync(params.path)) {
    throw new Error(`File not found: ${params.path}`);
  }
  // 仅在成功时返回内容
  return { content: [{ type: "text", text: "..." }] };
}
```

抛出的错误会被智能体捕获，并以 `isError: true` 作为工具错误报告给 LLM。

从 `execute()`、被阻止的 `beforeToolCall` 或 `afterToolCall` 返回 `terminate: true`，以提示智能体应在当前工具批次后停止。只有当批次中每个最终确定的工具结果都终止时，该提示才生效。该提示仅在运行时有效；发出的 `toolResult` 对话记录消息仍是标准 LLM 工具结果。

### MCP 与 Codemode

`@earendil-works/pi-mcp` 连接 MCP 服务器，`@earendil-works/pi-codemode` 运行模型编写、用于调用工具的 JavaScript。[examples/mcp-codemode](examples/mcp-codemode) 将两者包装为 `AgentTool`：每个 MCP 工具对应一个工具，以及一个 `codemode` 工具，其脚本通过 `runToolCall()` 调用智能体的工具，因此 `beforeToolCall` 和 `afterToolCall` 也会应用于这些调用。

## 代理用法

对于通过后端代理的浏览器应用：

```typescript
import { Agent, streamProxy } from "@earendil-works/pi-agent-core";

const agent = new Agent({
  streamFn: (model, context, options) =>
    streamProxy(model, context, {
      ...options,
      authToken: "...",
      proxyUrl: "https://your-server.com",
    }),
});
```

## 底层 API

在不使用 `Agent` 类的情况下直接控制：

```typescript
import { agentLoop, agentLoopContinue } from "@earendil-works/pi-agent-core";

const context: AgentContext = {
  messages: [{ role: "system", content: "You are helpful.", timestamp: Date.now() }],
  tools: [],
};

const config: AgentLoopConfig = {
  model: getModel("openai", "gpt-4o"),
  convertToLlm: (msgs) => msgs.filter(m => ["user", "assistant", "toolResult"].includes(m.role)),
  toolExecution: "parallel",  // 如果设置了单工具 executionMode，则被其覆盖
  beforeToolCall: async ({ toolCall, args, context }) => undefined,
  afterToolCall: async ({ toolCall, result, isError, context }) => undefined,
};

const userMessage = { role: "user", content: "Hello", timestamp: Date.now() };

const streamFn = models.streamSimple.bind(models);
for await (const event of agentLoop([userMessage], context, config, undefined, streamFn)) {
  console.log(event.type);
}

// 从现有上下文继续
for await (const event of agentLoopContinue(context, config, undefined, streamFn)) {
  console.log(event.type);
}
```

这些底层流只用于观察。它们保留事件顺序，但在后续生产者阶段继续之前，不会等待你的异步事件处理落定。如果你需要消息处理在工具预检之前充当屏障，请使用 `Agent` 类，而不是原始的 `agentLoop()` 或 `agentLoopContinue()`。

## 许可证

MIT