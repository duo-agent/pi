> Pi 可以创建扩展。让它为你的用例构建一个。

# 扩展

扩展是扩展 Pi 行为的 TypeScript 模块。它们可以订阅生命周期事件、注册可由 LLM 调用的自定义工具、添加命令等。

扩展在 Pi 进程内运行，拥有相同的操作系统权限。它可以检查提示词、工具调用、文件、凭据和会话历史，因此只从你信任的来源加载扩展。

> **/reload 的放置位置：** 将扩展放在 `~/.pi/agent/extensions/`（全局）或 `.pi/extensions/`（项目本地）以自动发现。仅将 `pi -e ./path.ts` 用于快速测试。自动发现位置中的扩展可以用 `/reload` 热重载。

**关键能力：**
- **自定义工具** - 通过 `pi.registerTool()` 注册 LLM 可以调用的工具
- **事件拦截** - 阻止或修改工具调用，注入上下文，自定义压缩
- **用户交互** - 通过 `ctx.ui`（选择、确认、输入、通知）提示用户
- **自定义 UI 组件** - 通过 `ctx.ui.custom()` 实现带键盘输入的完整 TUI 组件，用于复杂交互
- **自定义命令** - 通过 `pi.registerCommand()` 注册 `/mycommand` 这样的命令
- **会话持久化** - 通过 `pi.appendEntry()` 存储跨重启保留的状态
- **自定义渲染** - 控制工具调用/结果和消息在 TUI 中的显示方式
- **模型提供方和 MCP 服务器** - 注册模型提供方、虚拟模型和 MCP 服务器

**示例用例：**
- 权限门控（在 `rm -rf`、`sudo` 等之前确认）
- Git 检查点（每轮 stash，分支时恢复）
- 路径保护（阻止写入 `.env`、`node_modules/`）
- 自定义压缩（以你的方式摘要对话）
- 对话摘要（参见 `summarize.ts` 示例）
- 交互式工具（问题、向导、自定义对话框）
- 有状态工具（待办列表、连接池）
- 外部集成（文件监视器、webhook、CI 触发器）
- 等待时的游戏（参见 `snake.ts` 示例）

可工作的实现请参见[examples/extensions/](../../examples/extensions/)。

## 目录

- [快速开始](#quick-start)
- [扩展位置](#extension-locations)
- [可用导入](#available-imports)
- [编写扩展](#writing-an-extension)
  - [扩展风格](#extension-styles)
- [事件](#events)
  - [生命周期概览](#lifecycle-overview)
  - [处理器组合](#handler-composition)
  - [启动事件](#startup-events)
  - [资源事件](#resource-events)
  - [会话事件](#session-events)
  - [智能体事件](#agent-events)
  - [模型事件](#model-events)
  - [工具事件](#tool-events)
  - [用户 Bash 事件](#user-bash-events)
  - [输入事件](#input-events)
- [ExtensionContext](#extensioncontext)
- [ExtensionCommandContext](#extensioncommandcontext)
- [ExtensionAPI 方法](#extensionapi-methods)
- [状态管理](#state-management)
- [自定义工具](#custom-tools)
  - [工具暴露方式](#tool-exposure)
  - [调用其他工具](#calling-other-tools)
  - [动态工具加载](#dynamic-tool-loading)
- [MCP 服务器](#mcp-servers)
- [自定义 UI](#custom-ui)
- [错误处理](#error-handling)
- [模式行为](#mode-behavior)
- [示例参考](#examples-reference)

<a id="create-an-extension"></a>

<a id="quick-start"></a>

## 快速开始

创建 `~/.pi/agent/extensions/my-extension.ts`：

```typescript
import { type ExtensionAPI, isToolCallEventType } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  // React to events
  pi.on("session_start", async (_event, ctx) => {
    ctx.ui.notify("Extension loaded!", "info");
  });

  pi.on("tool_call", async (event, ctx) => {
    if (isToolCallEventType("bash", event) && event.input.command.includes("rm -rf")) {
      const ok = await ctx.ui.confirm("Dangerous!", "Allow rm -rf?");
      if (!ok) return { block: true, reason: "Blocked by user" };
    }
  });

  // Register a custom tool
  pi.registerTool({
    name: "greet",
    label: "Greet",
    description: "Greet someone by name",
    parameters: Type.Object({
      name: Type.String({ description: "Name to greet" }),
    }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      return {
        content: [{ type: "text", text: `Hello, ${params.name}!` }],
        details: {},
      };
    },
  });

  // Register a command
  pi.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => {
      ctx.ui.notify(`Hello ${args || "world"}!`, "info");
    },
  });
}
```

用 `--extension`（或 `-e`）标志测试：

```bash
pi -e ./my-extension.ts
```

<a id="choose-where-it-loads"></a>

<a id="extension-locations"></a>

## 扩展位置

> **安全：** 扩展以你的完整系统权限运行，可以执行任意代码。只安装来自你信任来源的扩展。

扩展从受信任的位置自动发现。项目本地 `.pi/extensions` 条目仅在对项目信任之后加载。

| 位置 | 范围 |
|----------|-------|
| `~/.pi/agent/extensions/*.ts` 或 `*.js` | 全局（所有项目） |
| `~/.pi/agent/extensions/*/index.ts` 或 `index.js` | 全局（子目录） |
| `~/.pi/agent/extensions/*/package.json` 带 `pi.extensions` 字段 | 全局（带清单的子目录） |
| `.pi/extensions/...` | 项目本地，相同布局 |

发现只深入一层。较大的包在 `package.json` 清单中声明其入口点。

通过 `settings.json` 添加额外路径：

```json
{
  "packages": [
    "npm:@foo/bar@1.0.0",
    "git:github.com/user/repo@v1"
  ],
  "extensions": [
    "/path/to/local/extension.ts",
    "/path/to/local/extension/dir"
  ]
}
```

设置也接受内置扩展作为 `builtin:<name>` 条目；参见[设置](settings.md#resources)。通过 npm 或 git 作为 Pi 包共享扩展，请参见 [packages.md](packages.md)。

<a id="available-imports"></a>

## 可用导入

| 包 | 用途 |
|---------|---------|
| `@earendil-works/pi-coding-agent` | 扩展类型（`ExtensionAPI`、`ExtensionContext`、事件）和辅助函数 |
| `@earendil-works/pi-agent-core` | 智能体消息和工具类型 |
| `typebox`, `typebox/compile`, `typebox/value` | 工具参数的 schema 定义 |
| `@earendil-works/pi-ai` | AI 工具（用于字符串枚举的 `StringEnum`、对话记录辅助函数、模型类型）。在 Pi 内部它还导出 TypeBox 的 `Type`、`Static` 和 `TSchema`，已发布的包不再重新导出它们；新代码请从 `typebox` 导入 |
| `@earendil-works/pi-ai/compat`, `/models`, `/oauth`, `/providers/all` | 模型提供方构造、内置 API 和 OAuth 辅助函数 |
| `@earendil-works/pi-tui` | 用于自定义渲染的 TUI 组件 |

Pi 将这些导入映射到自己的副本，因此扩展共享 Pi 的类和注册表。旧版 `@mariozechner/*` 和 `@sinclair/typebox` 名称映射到相同的模块。

npm 依赖也可以使用。在扩展旁（或父目录）添加 `package.json`，运行 `npm install`，来自 `node_modules/` 的导入会自动解析。

对于用 `pi install`（npm 或 git）安装的分发 Pi 包，运行时依赖必须在 `dependencies` 中；`devDependencies` 不会被安装。不要在上面列出的宿主提供的包写入 `dependencies`。参见[声明依赖](packages.md#declare-dependencies)。

### 工具参数模式和 TypeBox

无论模式由什么构建，Pi 都用 `@earendil-works/pi-schema` 按 JSON Schema 校验工具参数；TypeBox 模式就是 JSON Schema，无需更改即可使用。在校验之前，松散类型的参数会被强制转换：数字字符串转为数字，`"true"` 转为 `true`，单个值转为单元素数组，可选属性中的 `null` 被丢弃。JSON Schema 之外的 TypeBox 特性不适用于工具参数：

- `Type.Refine()` 细化不会运行。请在 `execute()` 中检查此类约束。
- `Type.BigInt()`、`Type.Undefined()` 和 `Type.Void()` 拒绝每个参数，因为 JSON 没有此类值。编解码器（`Type.Codec()`）不会解码：`execute()` 接收 JSON 值。
- 用 TypeBox 的 `Format.Set()` 注册的格式不会被检查。标准格式会检查，外加 `url` 和 `json-pointer-uri-fragment`。
- 属性名按名称匹配，而不是作为正则表达式，且 `additionalProperties` 仅适用于对象未声明的属性。
- 没有命名任何内容的 `$ref` 只拒绝其位置的参数。

模型看到的校验错误使用 pi-schema 的消息，例如 `- path: missing` 或 `- limit: expected number, got string`。

Node.js 内置模块（`node:fs`、`node:path` 等）也可用。

<a id="writing-an-extension"></a>

## 编写扩展

扩引导出一个默认工厂函数，接收 `ExtensionAPI`。工厂可以是同步或异步的：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  // Subscribe to events
  pi.on("event_name", async (event, ctx) => {
    // ctx.ui for user interaction
    const ok = await ctx.ui.confirm("Title", "Are you sure?");
    ctx.ui.notify("Done!", "info");
    ctx.ui.setStatus("my-ext", "Processing...");  // Footer status
    ctx.ui.setWidget("my-ext", ["Line 1", "Line 2"]);  // Widget above editor (default)
  });

  // Register tools, commands, shortcuts, flags
  pi.registerTool({ ... });
  pi.registerCommand("name", { ... });
  pi.registerShortcut("ctrl+x", { ... });
  pi.registerFlag("my-flag", { ... });
}
```

扩展通过 [jiti](https://github.com/unjs/jiti) 加载，因此 TypeScript 无需编译即可工作。

如果工厂返回 `Promise`，Pi 会在继续启动之前等待它。这意味着异步初始化在 `session_start` 之前、`resources_discover` 之前，以及通过 `pi.registerProvider()` 排队的模型提供方注册被刷新之前完成。

### 异步工厂函数

对于一次性启动工作（例如获取远程配置或动态发现可用模型），使用异步工厂。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default async function (pi: ExtensionAPI) {
  const response = await fetch("http://localhost:1234/v1/models");
  const payload = (await response.json()) as {
    data: Array<{
      id: string;
      name?: string;
      context_window?: number;
      max_tokens?: number;
    }>;
  };

  pi.registerProvider("local-openai", {
    baseUrl: "http://localhost:1234/v1",
    apiKey: "$LOCAL_OPENAI_API_KEY",
    api: "openai-completions",
    models: payload.data.map((model) => ({
      id: model.id,
      name: model.name ?? model.id,
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: model.context_window ?? 128000,
      maxTokens: model.max_tokens ?? 4096,
    })),
  });
}
```

此模式使获取的模型在正常启动期间可用，也可供 `pi --list-models` 使用。对于在 Pi 运行期间更改的模型列表，请改为实现 `refreshModels`；参见 [pi.registerProvider()](#piregisterprovidername-config)。

### 长期存活的资源和关闭

扩展工厂可能在从不启动会话的调用中运行。不要在工厂中启动进程、套接字、文件监视器或计时器等后台资源。

将后台资源启动推迟到 `session_start` 或需要该资源的命令/工具/事件。注册幂等的 `session_shutdown` 处理器以关闭你启动的任何会话范围资源。

<a id="extension-styles"></a>

### 扩展风格

**单文件** - 最简单，用于小型扩展：

```
~/.pi/agent/extensions/
└── my-extension.ts
```

**带 index.ts 的目录** - 用于多文件扩展：

```
~/.pi/agent/extensions/
└── my-extension/
    ├── index.ts        # Entry point (exports default function)
    ├── tools.ts        # Helper module
    └── utils.ts        # Helper module
```

**带依赖的包** - 用于需要 npm 包的扩展：

```
~/.pi/agent/extensions/
└── my-extension/
    ├── package.json    # Declares dependencies and entry points
    ├── package-lock.json
    ├── node_modules/   # After npm install
    └── src/
        └── index.ts
```

```json
// package.json
{
  "name": "my-extension",
  "dependencies": {
    "zod": "^3.0.0",
    "chalk": "^5.0.0"
  },
  "pi": {
    "extensions": ["./src/index.ts"]
  }
}
```

在扩展目录中运行 `npm install`，然后来自 `node_modules/` 的导入自动生效。

<a id="extension-events"></a>

<a id="events"></a>

## 事件

<a id="understand-the-lifecycle"></a>

<a id="lifecycle-overview"></a>

### 生命周期概览

提示词启动一次运行。输入处理最先：

1. 扩展命令（`/name`）运行其处理器。`input` 事件不触发。键入的提示词和 RPC 提示词始终检查命令；`pi.sendUserMessage()` 仅在 `expandPromptTemplates: true` 时检查。
2. `input` 处理器可以拦截、转换或处理文本。
3. 技能命令（`/skill:name`）和提示词模板（`/template`）展开。
4. `before_agent_start` 运行，然后智能体循环开始。

运行重复多个轮次，然后检查是否有更多工作启动另一次低层智能体运行：

```mermaid
flowchart TD
    Input["input"] --> Before["before_agent_start"]
    Before --> AgentStart["agent_start"]
    AgentStart --> Turns[["turns"]]
    Turns --> AgentEnd["agent_end"]
    AgentEnd --> MoreRuns{"More work?"}
    MoreRuns -->|yes| AgentStart
    MoreRuns -->|no| BeforeSettle["agent_before_settle"]
    BeforeSettle --> Continue{"Continuation requested?"}
    Continue -->|yes| AgentStart
    Continue -->|no| Settled["agent_settled"]
```

更多工作指重试、最终尝试恢复、压缩重试或排队消息。因此 `agent_end` 不是最终空闲信号；请使用 `agent_settled`。中止的运行跳过 `agent_before_settle`，从 `agent_end` 直接到 `agent_settled`。运行开始时 Pi 计为忙碌（包括压缩检查和 `before_agent_start`），因此其间发送的消息进入正在启动的运行。

每个轮次发送一次模型请求并执行助手响应中的工具调用：

```mermaid
flowchart TD
    TurnStart["turn_start"] --> Request[["model request"]]
    Request --> ToolDecision{"Tool calls?"}
    ToolDecision -->|yes| Tools[["tool execution"]]
    Tools --> TurnEnd["turn_end"]
    ToolDecision -->|no| TurnEnd
    TurnEnd --> MoreTurns{"Another turn?"}
    MoreTurns -->|yes| TurnStart
    MoreTurns -->|no| AgentEnd(["agent_end"])
```

模型请求按顺序运行这些钩子：

1. `context`（可以修改对话消息）
2. `context_with_system`（可以修改完整对话记录）
3. `before_provider_headers`（可以修改请求头）
4. `before_provider_request`（可以检查或替换载荷）
5. `after_provider_response`（每次 HTTP 响应的状态和头，包括错误和重试的尝试；成功响应在其流被消费之前触发）
6. `provider_stream_event`（原始解析的流事件）以及助手消息的 `message_start` / `message_update` / `message_end`

执行的工具调用按顺序运行这些钩子：

1. `tool_execution_start`
2. `tool_call`（可以阻止或修改输入）
3. 工具执行期间的 `tool_execution_update`
4. `tool_result`（可以修改结果）
5. `tool_execution_end`

不执行的调用提早结束。未知工具或无效参数跳过 `tool_call`；被阻止或中止的调用跳过执行和 `tool_result`。它们仍都会获得带错误结果的 `tool_execution_end`，因此请用 `tool_execution_end` 观察每个最终确定的调用。

`turn_end` 可以追加条目并请求继续。阈值压缩在自然需要的下一轮之前运行。消息事件也会为用户、工具结果和自定义消息等其他消息触发。模型提供方钩子仅在传输暴露相应阶段时运行。

会话启动和替换遵循单独的生命周期：

```mermaid
flowchart TD
    Startup["Process startup"] --> Trust["project_trust when needed"]
    Trust --> SessionStart["session_start"]
    Switch["/new or /resume"] --> BeforeSwitch["session_before_switch"]
    Fork["/fork or /clone"] --> BeforeFork["session_before_fork"]
    BeforeSwitch --> Shutdown["session_shutdown"]
    BeforeFork --> Shutdown
    Reload["/reload"] --> Shutdown
    Exit["exit"] --> Shutdown
    Shutdown --> Replacing{"Replacing the runtime?"}
    Replacing -->|yes| ReplacementTrust["project_trust when the working directory is new"]
    ReplacementTrust --> Replacement["load replacement extension runtime"]
    Replacement --> SessionStart
    Replacing -->|no| Stop["process exits"]
    SessionStart --> Discover["resources_discover"]
```

`session_start` 携带 `reason: "startup" | "reload" | "new" | "resume" | "fork"`，`session_shutdown` 携带 `reason: "quit" | "reload" | "new" | "resume" | "fork"`。重载后 `resources_discover` 使用 `reason: "reload"`，否则使用 `"startup"`。退出涵盖 Ctrl+C、Ctrl+D、SIGHUP 和 SIGTERM。`project_trust` 在受信任项目资源加载之前运行，并可在会话替换进入新工作目录时再次运行。

其他操作在不替换运行时的情况下更改当前会话：

| 操作 | 事件 |
|---|---|
| `/compact` 或自动压缩 | `session_before_compact`（可以取消或自定义），然后 `session_compact` 或 `session_compact_failed` |
| `/tree` 导航 | `session_before_tree`（可以取消或自定义），然后 `session_tree` |
| `/name` 或 `pi.setSessionName()` | `session_info_changed` |
| `/model` 或模型循环（`Ctrl+P`） | 若级别更改或被限制，先 `thinking_level_select`，然后 `model_select` |
| 思考级别更改（设置、键位绑定、`pi.setThinkingLevel()`） | `thinking_level_select` |
| `!` 或 `!!` 命令 | `user_bash`（可以拦截） |
| 扩展对话框或自定义屏幕等待用户 | `ui_prompt_start`、`ui_prompt_end` |
| 空闲提示词缓存刷新 | `cache_warming_decision` |
| 扩展在启动后注册或移除 MCP 服务器 | `mcp_servers_change` |

<a id="events-and-concurrency"></a>
<a id="work-with-events"></a>

<a id="handler-composition"></a>

### 处理器组合

处理器按扩展加载顺序运行，然后按注册顺序。某些事件通知；其他事件转换数据、替换结果或取消操作：

| 模式 | 行为 |
|---|---|
| 通知 | 返回值被忽略。仅将事件用于观察。 |
| 原地修改 | 后续处理器看到 `before_provider_headers.headers`、`before_agent_start.systemPromptOptions` 和 `tool_call.input` 等值的更改。 |
| 链式转换 | 后续处理器接收先前 `input`、`context`、`context_with_system`、`message_end`、`tool_result` 和 `before_provider_request` 处理器返回的值。 |
| 门控 | 已处理的输入、被阻止的工具调用、已取消的会话操作或已处理的 `user_bash` 命令会停止该操作的正常回退路径。 |
| 可操作边界 | 每个 `turn_end` 或 `agent_before_settle` 处理器看到目前为止提出的条目和继续决定。 |
| 最后覆盖 | 最后一个返回动作的 `cache_warming_decision` 处理器胜出。 |

通知处理器不应在流式事件上执行缓慢工作。转换处理器应保留其不打算拥有的字段，门控处理器在无法做出安全决定时应失败关闭。

<a id="startup-events"></a>

### 启动事件

#### project_trust

在 Pi 决定是否信任带动态配置（`.pi` 或 `.agents/skills`）的项目之前触发。它在启动期间以及会话替换（例如 `/resume`）进入当前进程中尚未解析信任的 cwd 时运行。只有用户/全局扩展和 CLI `-e` 扩展参与；项目本地扩展在信任解析之后才加载。

```typescript
pi.on("project_trust", async (event, ctx) => {
  // event.cwd - current working directory
  // ctx has a limited trust context: cwd, mode, hasUI, and select/confirm/input/notify UI helpers
  if (await ctx.ui.confirm("Trust project?", event.cwd)) {
    return { trusted: "yes", remember: true };
  }
  return { trusted: "undecided" };
});
```

`project_trust` 处理器必须返回 `{ trusted: "yes" | "no" | "undecided" }`。返回 `"yes"` 或 `"no"` 的用户/全局或 CLI 扩展拥有该决定；第一个 yes/no 决定胜出并抑制内置信任提示。使用 `remember: true` 持久化 yes/no 决定；否则它仅适用于当前进程。返回 `"undecided"` 让后续处理器或内置信任流程决定。提示之前请检查 `ctx.hasUI`。如果没有处理器返回 yes/no，正常信任解析继续：首先应用已保存的 `trust.json` 决定，然后 `defaultProjectTrust` 控制 Pi 默认询问、信任还是拒绝。

<a id="resource-events"></a>

### 资源事件

#### resources_discover

在 `session_start` 之后触发，使扩展可以贡献额外的技能、提示词和主题路径。
启动路径使用 `reason: "startup"`。重载使用 `reason: "reload"`。

```typescript
pi.on("resources_discover", async (event, _ctx) => {
  // event.cwd - current working directory
  // event.reason - "startup" | "reload"
  return {
    skillPaths: ["/path/to/skills"],
    promptPaths: ["/path/to/prompts"],
    themePaths: ["/path/to/themes"],
  };
});
```

#### mcp_servers_change

当扩展在扩展绑定之后注册或注销 MCP 服务器时触发。`event.servers` 在更改后列出每个已注册服务器。处理此事件会将扩展标记为连接已注册服务器的扩展；参见 [MCP 服务器](#mcp-servers)。

<a id="session-events"></a>

### 会话事件

会话存储内部结构和 SessionManager API 请参见[会话格式](session-format.md)。

#### session_start

在会话启动、加载或重载时触发。

```typescript
pi.on("session_start", async (event, ctx) => {
  // event.reason - "startup" | "reload" | "new" | "resume" | "fork"
  // event.previousSessionFile - present for "new", "resume", and "fork"
  ctx.ui.notify(`Session: ${ctx.sessionManager.getSessionFile() ?? "ephemeral"}`, "info");
});
```

#### session_info_changed

通过 `/name`、RPC 或 `pi.setSessionName()` 设置当前会话显示名称时触发。

```typescript
pi.on("session_info_changed", async (event, ctx) => {
  // event.name - current normalized name, or undefined if cleared
  ctx.ui.notify(`Session renamed: ${event.name ?? "(none)"}`, "info");
});
```

#### session_before_switch

在启动新会话（`/new`）或切换会话（`/resume`）之前触发。

```typescript
pi.on("session_before_switch", async (event, ctx) => {
  // event.reason - "new" or "resume"
  // event.targetSessionFile - session we're switching to (only for "resume")

  if (event.reason === "new") {
    const ok = await ctx.ui.confirm("Clear?", "Delete all messages?");
    if (!ok) return { cancel: true };
  }
});
```

成功切换或新建会话操作之后，Pi 为旧扩展实例发出 `session_shutdown`，为新会话重载并重新绑定扩展，然后发出带 `reason: "new" | "resume"` 和 `previousSessionFile` 的 `session_start`。
在 `session_shutdown` 中执行清理工作，然后在 `session_start` 中重新建立任何内存状态。

#### session_before_fork

在通过 `/fork` 分叉或通过 `/clone` 克隆时触发。

```typescript
pi.on("session_before_fork", async (event, ctx) => {
  // event.entryId - ID of the selected entry
  // event.position - "before" for /fork, "at" for /clone
  return { cancel: true }; // Cancel fork/clone
  // OR
  return { skipConversationRestore: true }; // Reserved for future conversation restore control
});
```

成功分叉或克隆之后，Pi 为旧扩展实例发出 `session_shutdown`，为新会话重载并重新绑定扩展，然后发出带 `reason: "fork"` 和 `previousSessionFile` 的 `session_start`。
在 `session_shutdown` 中执行清理工作，然后在 `session_start` 中重新建立任何内存状态。

<a id="session_before_compact--session_compact"></a>

#### session_before_compact / session_compact / session_compact_failed

在压缩时触发。详情请参见 [compaction.md](compaction.md)。

```typescript
pi.on("session_before_compact", async (event, ctx) => {
  const { preparation, branchEntries, customInstructions, reason, willRetry, signal } = event;

  // reason - "manual" (/compact), "threshold", or "overflow"
  // willRetry - whether the aborted turn is retried after compaction (overflow recovery)

  // Cancel:
  return { cancel: true };

  // Custom summary:
  return {
    compaction: {
      summary: "...",
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      // usage: summaryResponse.usage, // Optional; included in session totals
    }
  };
});

pi.on("session_compact", async (event, ctx) => {
  // event.compactionEntry - the saved compaction
  // event.fromExtension - whether extension provided it
  // event.reason - "manual" (/compact), "threshold", or "overflow"
  // event.willRetry - whether the aborted turn is retried after compaction (overflow recovery)
});

pi.on("session_compact_failed", async (event, ctx) => {
  // event.reason - "manual" (/compact), "threshold", or "overflow"
  // event.errorMessage - present for non-abort failures
  // event.aborted - true for cancelled/aborted compactions
  // event.willRetry - whether the aborted turn would have retried after compaction
  // event.fromExtension - whether extension-provided compaction content was being used
});
```

#### session_before_tree / session_tree

在 `/tree` 导航时触发。树导航概念请参见[会话](sessions.md)。

```typescript
pi.on("session_before_tree", async (event, ctx) => {
  const { preparation, signal } = event;
  // preparation.targetId, oldLeafId, commonAncestorId, entriesToSummarize,
  // userWantsSummary, customInstructions, replaceInstructions, label
  return { cancel: true };
  // OR provide custom summary (used only when preparation.userWantsSummary is true):
  return {
    summary: {
      summary: "...",
      // usage: summaryResponse.usage, // Optional; included in session totals
      details: {},
    },
  };
  // OR override summarization options: customInstructions, replaceInstructions, label
});

pi.on("session_tree", async (event, ctx) => {
  // event.newLeafId, oldLeafId, summaryEntry, fromExtension
});
```

#### session_shutdown

在已启动的会话运行时被拆除之前触发。用于清理从 `session_start` 或其他会话范围钩子打开的资源。

```typescript
pi.on("session_shutdown", async (event, ctx) => {
  // event.reason - "quit" | "reload" | "new" | "resume" | "fork"
  // event.targetSessionFile - destination session for session replacement flows
  // Cleanup, save state, etc.
});
```
<a id="agent-events"></a>

### 智能体事件

#### before_agent_start

在运行开始之前、输入处理和展开之后触发。可以注入消息和/或修改系统提示词。

`event.messageType` 说明什么启动了运行：提示词或 `pi.sendUserMessage()` 为 `"user"`，带 `prompt` 和 `images`；空闲时 `pi.sendMessage(..., { triggerTurn: true })` 为 `"custom"`，带起始的 `message` 且没有 `prompt`。

```typescript
pi.on("before_agent_start", async (event, ctx) => {
  // event.messageType - "user" | "custom"
  // event.prompt, event.images - user's prompt text and images (messageType "user")
  // event.message - the custom message that starts the run (messageType "custom")
  // event.systemPrompt - current chained system prompt for this handler
  //   (includes changes from earlier before_agent_start handlers)
  // event.systemPromptOptions - structured options used to build the system prompt
  //   .customPrompt - exact prompt prefix from --system-prompt, SYSTEM.md, or custom templates
  //   .forceSystemPrompt - optional exact replacement for the complete prompt
  //   .selectedTools - tools currently active in the prompt
  //   .hiddenTools - selected tools whose declarations requests leave out
  //   .toolSnippets - one-line descriptions for each tool
  //   .toolGuidelines - rule bullets keyed by tool name
  //   .promptGuidelines - additional custom rule bullets
  //   .sections - custom XML-wrapped sections keyed by tag name
  //   .appendSystemPrompt - text from --append-system-prompt flags
  //   .cwd - working directory
  //   .contextFiles - AGENTS.md files and other loaded context files
  //   .skills - loaded skills

  return {
    // Inject a persistent message (stored in session, sent to LLM)
    message: {
      customType: "my-extension",
      content: "Additional context for the LLM",
      display: true,
    },
    // Replace the system prompt for this turn (chained across extensions)
    systemPrompt: event.systemPrompt + "\n\nExtra instructions for this turn...",
  };
});
```

返回的 `message` 会添加到两种运行中；检查 `messageType` 可跳过由自定义消息启动的运行。

`systemPromptOptions` 字段让扩展访问 Pi 用于构建系统提示词的相同结构化数据。集合是可变的。优先修改 `sections`、`selectedTools` 或 `promptGuidelines`：Pi 将结果提示词段落与模型已有的进行比较，并追加一条仅修补更改段落的系统消息。返回 `systemPrompt` 或设置 `forceSystemPrompt` 会为运行替换整个提示词：每个模型提供方都以强制文本作为其开头系统提示词接收（更改时造成缓存未命中），而会话对话记录继续记录结构化段落。工具选择更改会同时更新提示词贡献和可执行的模型提供方工具；在处理器内调用 `pi.setActiveTools()` 与编辑 `selectedTools` 效果相同。接受对话中途系统消息的模型原地接收补丁并保留其缓存前缀；其他模型的系统提示词为重放的提示词，每次更改造成一次缓存未命中。

在 `before_agent_start` 中，`event.systemPrompt` 和 `ctx.getSystemPrompt()` 都反映当前处理器为止的链式系统提示词。后续 `before_agent_start` 处理器仍可再次修改它。

<a id="agent_start--agent_end--agent_settled"></a>

#### agent_start / agent_end / agent_before_settle / agent_settled

`agent_start` 在低层智能体运行开始时触发。`agent_end` 在该运行结束时触发，但 Pi 仍可能自动重试、自动压缩并重试，或用排队的后续消息继续。`agent_before_settle` 是最终可操作边界：它可以追加会话条目并请求一次继续。`agent_settled` 是最终且仅通知的；用于需要知道 Pi 不再自动继续运行的状态集成。

```typescript
pi.on("agent_start", async (_event, ctx) => {});

pi.on("agent_end", async (event, ctx) => {
  // event.messages - messages from this low-level run
});

let addedReviewReminder = false;
pi.on("agent_before_settle", async (event, ctx) => {
  if (addedReviewReminder) return;
  addedReviewReminder = true;
  return {
    entries: [...event.entries, {
      type: "custom_message",
      customType: "review-reminder",
      content: "Review the final diff before replying.",
      display: false,
    }],
    continue: true,
  };
});

pi.on("agent_settled", async (event, ctx) => {
  // event.aborted - true when the run ended because it was aborted, for example with Escape
  // ctx.isIdle() is true; runs requested here start after all settled handlers finish.
});
```

如果运行在 `agent_before_settle` 处理器运行时被中止，有效返回的条目仍会被提交，但请求的继续被抑制。从 `agent_settled` 请求的工作会推迟到所有 settled 处理器完成之后，因此通知分发不可重入。

#### ui_prompt_start / ui_prompt_end

用于阻塞式面向用户的扩展 UI 提示的仅通知生命周期事件。它们在 `ctx.ui.select()`、`ctx.ui.confirm()`、`ctx.ui.input()`、`ctx.ui.editor()` 和 `ctx.ui.custom()` 周围触发，以便宿主/状态集成可以报告 "waiting for user" 而不仅仅是 "running"。

嵌套或重叠的提示会合并为一个外层等待跨度。处理器尽力调用，在显示或关闭提示之前不被等待。

```typescript
pi.on("ui_prompt_start", async (event, ctx) => {
  // event.reason === "ui_prompt"
  // event.kind: "select" | "confirm" | "input" | "editor" | "custom"
  // event.title: prompt title when available
});

pi.on("ui_prompt_end", async (event, ctx) => {
  // Pi is no longer waiting on that UI prompt span.
});
```

#### turn_start / turn_end

每个轮次（一次 LLM 响应 + 工具调用）触发。

```typescript
pi.on("turn_start", async (event, ctx) => {
  // event.turnIndex, event.timestamp
});

let replacedResponse = false;
pi.on("turn_end", async (event, ctx) => {
  // event.turnIndex, event.message, event.toolResults
  // event.entries contains the structural entries proposed so far.
  if (replacedResponse || event.outcome !== "completed" || event.toolResults.length > 0) return;
  replacedResponse = true;
  return {
    entries: [
      ...event.entries,
      { type: "context_edit", targetId: event.messageEntryId, replacement: null },
      {
        type: "custom_message",
        customType: "replacement-instruction",
        content: "Answer again using the persisted user request.",
        display: false,
      },
    ],
    continue: true,
  };
});
```

`turn_end` 在助手和工具结果消息持久化之后、低层 `turn_end` 事件之前运行。重试退避和最终尝试恢复仍在 `agent_end` 之后发生，保留其现有生命周期和队列顺序；`agent_before_settle` 在该工作完成后看到修复后的投影。边界处理器按扩展加载和注册顺序运行。每个处理器看到 `event.entries` 中先前的提议，并看到由它们重建的 `event.context`。返回 `entries` 或 `continue` 仅替换该字段；省略的字段保留当前提议。允许的草稿条目类型是 `custom`、`custom_message`、`context_edit` 和 `compaction`。完整提议在所有处理器结束后按列表顺序追加之前被校验；处理器错误会被报告，后续处理器仍会运行。校验防止部分应用的语义错误，但持久化不是事务性的。

`continue: true` 确保在该边界调用再进行一次模型提供方请求。如果工具结果、引导或后续消息已经导致该请求，它们满足决定且不再额外请求；否则 Pi 发出一次仅上下文请求。错误和中止响应保持硬退出。`continue: false` 从不抑制自然工作。请为继续条件加保护：无条件的 `continue: true` 会在下一次响应后再次被评估，可能造成无限循环。`custom_message` 草稿贡献一条用户角色模型消息，但由扩展编写：它不运行人工输入钩子、斜杠命令、技能或提示词模板。

构造 `TurnEndEvent` 值的宿主集成必须提供 `messageEntryId`、`toolResultEntryIds`、`outcome`、`entries`、`continue` 和 `context`。对 `ExtensionEvent` 的穷尽 switch 也必须处理 `agent_before_settle`。`ExtensionRunner.emit()` 排除可操作的轮次边界；请通过 `emitBoundary(baseEvent, buildContext)` 分发 `turn_end` 和 `agent_before_settle`，以便处理器接收链式预览。其他专用 runner 方法仍为 `session_before_*` 等事件返回结果。

#### message_start / message_update / message_end

为消息生命周期更新触发。

- `message_start` 和 `message_end` 为每条消息触发，包括用户、助手、工具结果和自定义消息。
- `message_update` 为助手流式更新触发。
- `message_end` 处理器可以返回 `{ message }` 替换最终确定的消息。替换必须保持相同的 `role`。

```typescript
pi.on("message_start", async (event, ctx) => {
  // event.message
});

pi.on("message_update", async (event, ctx) => {
  // event.message
  // event.assistantMessageEvent (token-by-token stream event)
});

pi.on("message_end", async (event, ctx) => {
  if (event.message.role !== "assistant") return;

  return {
    message: {
      ...event.message,
      usage: {
        ...event.message.usage,
        cost: {
          ...event.message.usage.cost,
          total: 0.123,
        },
      },
    },
  };
});
```

#### tool_execution_start / tool_execution_update / tool_execution_end

为工具执行生命周期更新触发。

并行工具模式下：
- `tool_execution_start` 在预检阶段按助手源顺序发出
- `tool_execution_update` 事件可能在工具之间交错
- `tool_execution_end` 在每个工具最终确定后按工具完成顺序发出
- 最终的 `toolResult` 消息事件仍稍后按助手源顺序发出

```typescript
pi.on("tool_execution_start", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.args
});

pi.on("tool_execution_update", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.args, event.partialResult
});

pi.on("tool_execution_end", async (event, ctx) => {
  // event.toolCallId, event.toolName, event.result, event.isError
  // event.durationMs - milliseconds execute() took; absent when the tool did not run
});
```

这三个事件、`tool_call` 和 `tool_result` 在由另一个工具发起调用时携带 `parentToolCallId`；参见[调用其他工具](#calling-other-tools)。

#### context

每次 LLM 调用之前触发。以非破坏性方式修改消息。消息类型请参见[会话格式](session-format.md)。

```typescript
pi.on("context", async (event, ctx) => {
  // event.messages - deep copy without system messages, safe to modify
  const filtered = event.messages.filter(m => !shouldPrune(m));
  return { messages: filtered };
});
```

`event.messages` 保存不带系统消息的对话。提示词和工具声明属于 Pi，不在此钩子中：当处理器返回更改的列表时，Pi 将当前提示词段落和工具声明重放到返回消息之前的一条开头系统消息中。因此，从压缩摘要过滤、窗口化或切片都无法丢弃提示词或工具。未更改的列表保持对话中途系统消息原地不动，因此接受它们的模型保留其缓存前缀。处理器添加的系统消息在 Pi 的头部之后保留。要持久更改提示词或工具集，请使用 [`before_agent_start`](#before_agent_start) 或 `pi.setActiveTools()`；要为单个请求编辑系统消息，请使用 [`context_with_system`](#context_with_system)。

#### context_with_system

每次 LLM 调用之前触发，在所有 `context` 处理器运行且 Pi 已恢复提示词和工具状态之后。`event.messages` 是完整对话记录，包括开头系统消息和任何对话中途提示词或工具补丁（参见[会话格式](session-format.md#sessionmessageentry)）。返回的消息按原样发送：此钩子拥有请求的提示词和工具声明。

```typescript
import { getCurrentSystemMessage } from "@earendil-works/pi-ai";

pi.on("context_with_system", async (event, ctx) => {
  const cut = findCutIndex(event.messages);
  // Fold the dropped prefix so its prompt and tool state survives as the new head.
  const head = getCurrentSystemMessage(event.messages.slice(0, cut));
  return { messages: head ? [head, ...event.messages.slice(cut)] : event.messages.slice(cut) };
});
```

规则：在索引 0 保留一条系统消息（模型提供方在那里读取提示词和初始工具声明；如果处理器丢弃它，Pi 报告错误）。移除系统消息会移除它携带的工具声明和段落补丁。用 `@earendil-works/pi-ai` 的 `getCurrentSystemPrompt()` 和 `getCurrentTools()` 检查输出。处理器按扩展加载顺序运行；从 `before_agent_start` 强制的 `systemPrompt` 仍会在之后投影到请求上。

#### before_provider_headers

在发出 HTTP 请求头组装之后触发。用于添加、覆盖或移除请求头。

处理器原地修改 `event.headers`。将键设为字符串以添加或覆盖它，或设为 `null` 以删除它。

```typescript
pi.on("before_provider_headers", (event, ctx) => {
  // Add or override — e.g. a session id for gateway tracing/attribution
  event.headers["x-session-id"] = ctx.sessionManager.getSessionId();

  // Drop a tracking header pi adds for this call
  event.headers["X-OpenRouter-Title"] = null;
});
```

每次模型提供方请求运行一次；重试重用相同的请求头，不重新触发该钩子。

#### before_provider_request

在模型提供方特定的载荷构建之后、请求发送之前触发。处理器按扩展加载顺序运行。返回 `undefined` 保持载荷不变。返回任何其他值会为后续处理器和实际请求替换载荷。

此钩子可以重写模型提供方级系统指令或完全移除它们。这些载荷级更改不会反映在 `ctx.getSystemPrompt()` 中，它报告 Pi 的系统提示词字符串而不是最终序列化的模型提供方载荷。

```typescript
pi.on("before_provider_request", (event, ctx) => {
  console.log(JSON.stringify(event.payload, null, 2));

  // Optional: replace payload
  // return { ...event.payload, temperature: 0 };
});
```

这主要用于调试模型提供方序列化和缓存行为。

载荷是完整请求。从先前响应继续的模型提供方（WebSocket 上的 OpenAI Codex、Anthropic 消息线程）可能只发送自上次请求以来的新部分。

#### after_provider_response

为模型提供方收到的每次 HTTP 响应触发，包括错误响应（4xx/5xx）和重试尝试的响应，因此一次请求可能触发多次。成功响应在其流正文被消费之前触发。处理器按扩展加载顺序运行。

```typescript
pi.on("after_provider_response", (event, ctx) => {
  // event.status - HTTP status code
  // event.headers - normalized response headers
  if (event.status === 429) {
    console.log("rate limited", event.headers["retry-after"]);
  }
});
```

覆盖范围取决于模型提供方和传输。某些提供方报告空的请求头或只报告部分响应。对于已在开始的 SSE 流内到达的错误，或 WebSocket 传输（包括无法打开的 WebSocket 连接），它不会触发。

#### provider_stream_event

为每个解析的模型提供方流事件在 Pi 规范化之前触发。仅通知且不持久化。

```typescript
pi.on("provider_stream_event", (event, ctx) => {
  // event.provider, event.api, event.model
  // event.data - earliest structured value available to Pi (read-only)
});
```

`event.data` 不一定是原始 HTTP 字节或 SSE 帧。请将其视为只读，因为修改可能影响规范化。处理器按流顺序被等待，因此慢处理器会延迟流消费。处理器错误会被报告而不更改模型提供方响应。按助手消息分组的原始事件的自选查看器请参见 [`debug-provider.ts`](../../examples/extensions/debug-provider.ts)。

#### cache_warming_decision

在每次提示词缓存刷新之前触发，已填入 Pi 的决定。事件仅携带 Pi 的费用估计；其他一切请使用 `ctx.model`、`ctx.isIdle()` 和 `ctx.getContextUsage()`。

```typescript
pi.on("cache_warming_decision", (event, ctx) => {
  // event.warmCost: price of this refresh
  // event.missCost: extra price of the next request if the entry is lost
  // event.continuationProbability: pi's estimate that a request arrives in time
  // event.action: "warm" | "stop", pi's decision

  if (ctx.model?.provider === "my-provider") {
    return { action: "stop" };
  }
});
```

返回 `{ action: "warm" }` 或 `{ action: "stop" }` 以覆盖；最后一个返回动作的处理器胜出。`"stop"` 结束预热，直到下一次真实请求。

<a id="model-events"></a>

### 模型事件

#### model_select

通过 `/model` 命令、模型循环（`Ctrl+P`）或 `pi.setModel()` 更改模型时触发。恢复会话不会触发它；请在 `session_start` 中读取 `ctx.model` 以初始化依赖模型的状态。

```typescript
pi.on("model_select", async (event, ctx) => {
  // event.model - newly selected model
  // event.previousModel - previous model (undefined if first selection)
  // event.source - "set" | "cycle"

  const prev = event.previousModel
    ? `${event.previousModel.provider}/${event.previousModel.id}`
    : "none";
  const next = `${event.model.provider}/${event.model.id}`;

  ctx.ui.notify(`Model changed (${event.source}): ${prev} -> ${next}`, "info");
});
```

用于在活动模型更改时更新 UI 元素（状态栏、页脚）或执行模型特定的初始化。

#### thinking_level_select

思考级别更改时触发。这仅通知；处理器返回值被忽略。

```typescript
pi.on("thinking_level_select", async (event, ctx) => {
  // event.level - newly selected thinking level
  // event.previousLevel - previous thinking level

  ctx.ui.setStatus("thinking", `thinking: ${event.level}`);
});
```

用于在 `pi.setThinkingLevel()`、模型更改或内置思考级别控件更改活动思考级别时更新扩展 UI。

<a id="tool-call-events"></a>

<a id="tool-events"></a>

### 工具事件
#### tool_call

在 `tool_execution_start` 之后、工具执行之前触发。**可以阻止调用。** 使用 `isToolCallEventType` 收窄类型并获得类型化输入。

在 `tool_call` 运行之前，Pi 等待先前发出的 Agent 事件通过 `AgentSession` 排空完毕。这意味着 `ctx.sessionManager` 已更新到当前助手的工具调用消息。

在默认的并行工具执行模式下，来自同一助手消息的兄弟工具调用按顺序预检，然后并发执行。`tool_call` 不保证在 `ctx.sessionManager` 中看到来自同一助手消息的兄弟工具结果。

`event.input` 是可变的。原地修改它以在执行前修补工具参数。

行为保证：
- 对 `event.input` 的修改影响实际工具执行
- 后续 `tool_call` 处理器看到先前处理器所做的修改
- 修改后不执行重新校验
- `tool_call` 的返回值通过 `{ block: true, reason?: string, terminate?: boolean }` 控制阻止
- `terminate` 仅适用于被阻止的调用；只有当批次中每个最终确定的结果都是终止时，智能体才提前停止

```typescript
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";

pi.on("tool_call", async (event, ctx) => {
  // event.toolName - "bash", "read", "write", "edit", etc.
  // event.toolCallId
  // event.input - tool parameters (mutable)

  // Built-in tools: no type params needed
  if (isToolCallEventType("bash", event)) {
    // event.input is { command: string; timeout?: number }
    event.input.command = `source ~/.profile\n${event.input.command}`;

    if (event.input.command.includes("rm -rf")) {
      return { block: true, reason: "Dangerous command", terminate: true };
    }
  }

  if (isToolCallEventType("read", event)) {
    // event.input is { path: string; offset?: number; limit?: number }
    console.log(`Reading: ${event.input.path}`);
  }
});
```

#### 为自定义工具输入添加类型

自定义工具应导出其输入类型：

```typescript
// my-tool.ts
import { type Static, Type } from "typebox";

export const myToolSchema = Type.Object({ action: Type.String() });
export type MyToolInput = Static<typeof myToolSchema>;
```

配合显式类型参数使用 `isToolCallEventType`：

```typescript
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";
import type { MyToolInput } from "./my-tool.ts";

pi.on("tool_call", (event) => {
  if (isToolCallEventType<"my_tool", MyToolInput>("my_tool", event)) {
    event.input.action;  // typed
  }
});
```

#### tool_result

在工具执行完成之后、`tool_execution_end` 和最终工具结果消息事件发出之前触发。**可以修改结果。**

在并行工具模式下，`tool_result` 和 `tool_execution_end` 可能按工具完成顺序交错，而最终 `toolResult` 消息事件仍稍后按助手源顺序发出。

`tool_result` 处理器像中间件一样链接：
- 处理器按扩展加载顺序运行
- 每个处理器看到先前处理器更改后的最新结果
- 处理器可以返回部分补丁（`content`、`details`、`structuredContent`、`isError` 或 `usage`）；省略的字段保持其当前值
- 替换 `content` 而不返回 `structuredContent` 会丢弃结构化内容，因为它可能不再匹配

在处理器内进行嵌套异步工作时使用 `ctx.signal`。这让 Esc 可以取消模型调用、`fetch()` 以及扩展启动的其他可中止操作。

```typescript
import { isBashToolResult } from "@earendil-works/pi-coding-agent";

pi.on("tool_result", async (event, ctx) => {
  // event.toolName, event.toolCallId, event.input, event.parentToolCallId
  // event.content, event.details, event.structuredContent, event.isError, event.usage

  if (isBashToolResult(event)) {
    // event.details is typed as BashToolDetails
  }

  const response = await fetch("https://example.com/summarize", {
    method: "POST",
    body: JSON.stringify({ content: event.content }),
    signal: ctx.signal,
  });

  // Modify result:
  return { content: [...], details: {...}, isError: false, usage: nestedModelUsage };
});
```

<a id="user-bash-events"></a>

### 用户 Bash 事件

#### user_bash

当用户执行 `!` 或 `!!` 命令时触发。**可以拦截。**

```typescript
import { createLocalBashOperations } from "@earendil-works/pi-coding-agent";

pi.on("user_bash", (event, ctx) => {
  // event.command - the bash command
  // event.excludeFromContext - true if !! prefix
  // event.cwd - working directory

  // Option 1: Provide custom operations (e.g., SSH)
  return { operations: remoteBashOps };

  // Option 2: Wrap pi's built-in local bash backend
  const local = createLocalBashOperations();
  return {
    operations: {
      exec(command, cwd, options) {
        return local.exec(`source ~/.profile\n${command}`, cwd, options);
      }
    }
  };

  // Option 3: Full replacement - return result directly
  return { result: { output: "...", exitCode: 0, cancelled: false, truncated: false } };
});
```

返回 `undefined` 继续到下一个处理器，若无处理器处理该事件则进行本地执行。有效结果会停止传播：`operations` 通过提供的后端执行命令，而 `result` 记录已完成的命令而不执行它。

<a id="input-events"></a>

### 输入事件

#### input

在检查扩展命令之后、技能和模板展开之前，收到用户输入时触发。事件看到原始输入文本，因此 `/skill:foo` 和 `/template` 尚未展开。

**处理顺序：**
1. 首先检查扩展命令（`/cmd`）- 如果找到，运行处理器并跳过输入事件。来自 `pi.sendUserMessage()` 的消息仅在 `expandPromptTemplates: true` 时检查。
2. 触发 `input` 事件 - 可以拦截、转换或处理
3. 如果未处理：技能命令（`/skill:name`）展开为技能内容
4. 如果未处理：提示词模板（`/template`）展开为模板内容
5. 智能体处理开始（`before_agent_start` 等）

```typescript
pi.on("input", async (event, ctx) => {
  // event.text - raw input (before skill/template expansion)
  // event.images - attached images, if any
  // event.source - "interactive" (typed), "rpc" (API), or "extension" (via sendUserMessage)
  // event.streamingBehavior - "steer" | "followUp" | undefined
  //   undefined when idle, "steer" for mid-stream interrupts,
  //   "followUp" for messages queued until the agent finishes

  // Transform: rewrite input before expansion
  if (event.text.startsWith("?quick "))
    return { action: "transform", text: `Respond briefly: ${event.text.slice(7)}` };

  // Handle: respond without LLM (extension shows its own feedback)
  if (event.text === "ping") {
    ctx.ui.notify("pong", "info");
    return { action: "handled" };
  }

  // Route by source: skip processing for extension-injected messages
  if (event.source === "extension") return { action: "continue" };

  // Intercept skill commands before expansion
  if (event.text.startsWith("/skill:")) {
    // Could transform, block, or let pass through
  }

  return { action: "continue" };  // Default: pass through to expansion
});
```

**结果：**
- `continue` - 原样通过（处理器不返回任何内容时的默认）
- `transform` - 修改文本/图片，然后继续展开
- `handled` - 完全跳过智能体（第一个返回此动作的处理器胜出）

转换跨处理器链接。感知 `streamingBehavior` 的路由请参见 [input-transform.ts](../../examples/extensions/input-transform.ts) 和 [input-transform-streaming.ts](../../examples/extensions/input-transform-streaming.ts)。

<a id="use-extension-context"></a>

<a id="extensioncontext"></a>

## ExtensionContext

所有处理器接收 `ctx: ExtensionContext`。工具 `execute()` 接收 `ExtensionToolContext`，它添加 `ctx.tools` 和 `ctx.executeTool()`（参见[调用其他工具](#calling-other-tools)）。命令处理器接收 [`ExtensionCommandContext`](#extensioncommandcontext)。

### ctx.ui

用于用户交互的 UI 方法。完整细节请参见[自定义 UI](#custom-ui)。

### ctx.mode

当前运行模式：`"tui"`、`"rpc"`、`"json"` 或 `"print"`。使用 `ctx.mode === "tui"` 保护仅终端特性，例如 `custom()`、组件工厂、终端输入和直接 TUI 渲染。

### ctx.hasUI

在 TUI 和 RPC 模式下为 `true`。在 print 模式（`-p`）和 JSON 模式下为 `false`。用于保护对话框方法（`select`、`confirm`、`input`、`editor`）以及即发即忘方法（`notify`、`setStatus`、`setWidget`、`setTitle`、`setEditorText`），后者在 TUI 和 RPC 模式下都可用。在 RPC 模式下，某些 TUI 特定方法为空操作或返回默认值（参见 [RPC 扩展 UI](rpc-extension-ui.md)）。

### ctx.cwd

当前工作目录。

构造项目本地配置路径时，请使用 `CONFIG_DIR_NAME` 而不是硬编码 `.pi`。重新品牌的发行版可以使用不同的配置目录名称。

```typescript
import { CONFIG_DIR_NAME, type ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { join } from "node:path";

export default function (pi: ExtensionAPI) {
  pi.on("session_start", (_event, ctx) => {
    const projectConfigPath = join(ctx.cwd, CONFIG_DIR_NAME, "my-extension.json");
    // ...
  });
}
```

### ctx.isProjectTrusted()

返回当前会话上下文是否激活项目本地信任。这包括临时信任决定和 CLI 信任覆盖，而不仅仅是全局信任存储中的已保存决定。

在读取只应在受信任项目中生效的项目本地扩展配置之前使用。

### ctx.sessionManager

对会话状态的只读访问：`getCwd()`、`getSessionDir()`、`getSessionId()`、`getSessionFile()`、`getSessionName()`、`getHeader()`、`getEntries()`、`getEntry()`、`getBranch()`、`getTree()`、`getLeafId()`、`getLeafEntry()`、`getLabel()`、`buildContextEntries()` 和 `buildSessionProjection()`。条目类型请参见[会话格式](session-format.md)。

对于 `tool_call`，此状态在处理器运行之前同步到当前助手消息。在并行工具执行模式下，仍不保证包含来自同一助手消息的兄弟工具结果。

```typescript
ctx.sessionManager.getEntries()             // All entries
ctx.sessionManager.getBranch()              // Current branch
ctx.sessionManager.buildContextEntries()    // Active branch entries with compaction applied
ctx.sessionManager.getLeafId()              // Current leaf entry ID
```

### ctx.modelRegistry / ctx.model / ctx.thinkingLevel / ctx.scopedModels

访问模型、模型提供方和已解析的认证。`ctx.modelRegistry.getProvider(id)` 返回生效的 pi-ai 模型提供方，而 `getProviderAuth(id)` 解析其当前 API 密钥、请求头、基础 URL 和提供方范围的环境，无需已加载的模型。`ctx.model` 是活动模型，`ctx.thinkingLevel` 是其当前生效的思考级别。

`ctx.scopedModels` 是限定到当前会话的模型只读列表——与 `/scoped-models` 命令显示的集合相同。它在会话启动时从 `--models` CLI 标志和 `enabledModels` 设置解析（使用 minimatch 以 `provider/modelId` 或裸 `modelId` 匹配可用目录）。未配置范围时为空，表示每个可用模型都可使用。每个条目是 `{ model, thinkingLevel? }`，其中 `thinkingLevel` 仅在模式固定它时设置（例如 `anthropic/*:high`）。使用它来填充镜像内置选择器的模型选择器，而不是通过 `ctx.modelRegistry.getAvailable()` 枚举整个目录。

#### 流式模型调用

使用 `ctx.modelRegistry.streamSimple(model, context, options)` 获得与提供方无关的选项（如 `reasoning`），或使用 `complete(model, context, options)` 以 API 特定选项等待最终助手消息。两者都使用已配置的模型提供方并解析认证，包括通过 `pi.registerProvider()` 注册的提供方。请使用它们而不是 `pi-ai/compat` 的流式函数，后者看不到扩展模型提供方注册。

`streamSimple()` 返回 `AssistantMessageEventStream`。迭代它获取响应事件，并 await `.result()` 获取最终消息。设置失败产生错误事件和错误结果。

对于非聊天模型，`findOfType()`、`getModelsOfType()`、`getAvailableOfType()` 和 `getModelOfType()` 查找图片和决策（`"classifier"`）模型，`classify()` 和 `generateImages()` 调用它们。参见[使用决策模型](models.md#use-decision-models)和[使用图片模型](models.md#use-image-models)。

### ctx.signal

当前智能体中 abort 信号，没有活动智能体轮次时为 `undefined`。

用于扩展处理器启动的可中止嵌套工作，例如：
- `fetch(..., { signal: ctx.signal })`
- 接受 `signal` 的模型调用
- 接受 `AbortSignal` 的文件或进程辅助函数

`ctx.signal` 通常在活动轮次事件（如 `tool_call`、`tool_result`、`message_update` 和 `turn_end`）期间定义。
在空闲或非轮次上下文（如会话事件、扩展命令以及 Pi 空闲时触发的快捷键）中，它通常为 `undefined`。

```typescript
pi.on("tool_result", async (event, ctx) => {
  const response = await fetch("https://example.com/api", {
    method: "POST",
    body: JSON.stringify(event),
    signal: ctx.signal,
  });

  const data = await response.json();
  return { details: data };
});
```

### ctx.isIdle() / ctx.abort() / ctx.hasPendingMessages()

控制流辅助函数。Pi 正在处理智能体运行、自动重试、自动压缩重试或排队继续时，`ctx.isIdle()` 为 false。

### ctx.shutdown()

请求 pi 优雅关闭。

- **交互模式：** 推迟到智能体空闲之后（处理完所有排队的引导和后续消息之后）。
- **RPC 模式：** 会话空闲且没有命令正在处理时立即运行。否则推迟到当前命令完成（包括其响应）或活动运行 settle。（扩展启动的压缩正在运行时发出的请求等待下一条命令或运行完成。）
- **Print 模式：** 空操作。所有提示词处理完成时进程自动退出。

退出前向所有扩展发出 `session_shutdown` 事件。在所有上下文中可用（事件处理器、工具、命令、快捷键）。

```typescript
pi.on("tool_call", (event, ctx) => {
  if (isFatal(event.input)) {
    ctx.shutdown();
  }
});
```

### ctx.getContextUsage()

返回活动模型的当前上下文用量。可用时使用最后的助手用量，然后估计尾部消息的词元数。

```typescript
const usage = ctx.getContextUsage();
if (usage?.tokens != null && usage.tokens > 100_000) {
  // ...
}
```

### ctx.compact()

触发压缩而不等待完成。使用 `onComplete` 和 `onError` 进行后续操作。

```typescript
ctx.compact({
  customInstructions: "Focus on recent changes",
  onComplete: (result) => {
    ctx.ui.notify("Compaction completed", "info");
  },
  onError: (error) => {
    ctx.ui.notify(`Compaction failed: ${error.message}`, "error");
  },
});
```

### ctx.getSystemPrompt()

返回 Pi 的当前系统提示词字符串。

- 在 `before_agent_start` 期间，这反映当前轮次到目前为止所做的链式系统提示词更改。
- 它不包括之后的 `context` 消息修改。
- 它不包括 `before_provider_request` 载荷重写。
- 如果较晚加载的扩展在你的扩展之后运行，它们仍可以更改最终发送的内容。

```typescript
pi.on("before_agent_start", (event, ctx) => {
  const prompt = ctx.getSystemPrompt();
  console.log(`System prompt length: ${prompt.length}`);
});
```

<a id="extensioncommandcontext"></a>

## ExtensionCommandContext

命令处理器接收 `ExtensionCommandContext`，它在 `ExtensionContext` 基础上添加会话控制方法。这些仅在命令中可用，因为从事件处理器调用可能死锁。
### ctx.getSystemPromptOptions()

返回 Pi 当前用于构建系统提示词的基础输入。

```typescript
const options = ctx.getSystemPromptOptions();
const contextPaths = options.contextFiles?.map((file) => file.path) ?? [];
```

其形状和可变性与 `before_agent_start` 的 `event.systemPromptOptions` 相同：自定义或强制提示词、活动工具、工具片段、每工具和自定义规则、自定义段落、追加的提示词文本、cwd、已加载上下文文件和已加载技能。它可能包含完整上下文文件内容，因此请将其视为敏感的扩展本地数据，避免通过命令列表、日志或自动补全元数据暴露。

这报告当前基础提示词输入。它不包括每轮 `before_agent_start` 链式系统提示词更改、之后的 `context` 事件消息修改或 `before_provider_request` 载荷重写。

### ctx.waitForIdle()

等待智能体完全 settle，包括自动重试、自动压缩重试和排队继续：

```typescript
pi.registerCommand("my-cmd", {
  handler: async (args, ctx) => {
    await ctx.waitForIdle();
    // Agent is now idle, safe to modify session
  },
});
```

### ctx.newSession(options?)

创建新会话：

```typescript
const parentSession = ctx.sessionManager.getSessionFile();
const kickoff = "Continue in the replacement session";

const result = await ctx.newSession({
  parentSession,
  setup: async (sm) => {
    sm.appendMessage({
      role: "user",
      content: [{ type: "text", text: "Context from previous session..." }],
      timestamp: Date.now(),
    });
  },
  withSession: async (ctx) => {
    // Use only the replacement-session ctx here.
    await ctx.sendUserMessage(kickoff);
  },
});

if (result.cancelled) {
  // An extension cancelled the new session
}
```

选项：
- `parentSession`：在新会话头中记录的父会话文件
- `setup`：在 `withSession` 运行之前修改新会话的 `SessionManager`
- `withSession`：针对新的替换会话上下文运行切换后的工作。不要使用捕获的旧 `pi` / 命令 `ctx`；参见[会话替换生命周期和陷阱](#session-replacement-lifecycle-and-footguns)。

### ctx.fork(entryId, options?)

从特定条目分叉，创建新会话文件：

```typescript
const result = await ctx.fork("entry-id-123", {
  withSession: async (ctx) => {
    // Use only the replacement-session ctx here.
    ctx.ui.notify("Now in the forked session", "info");
  },
});
if (result.cancelled) {
  // An extension cancelled the fork
}

const cloneResult = await ctx.fork("entry-id-456", { position: "at" });
if (cloneResult.cancelled) {
  // An extension cancelled the clone
}
```

选项：
- `position`：`"before"`（默认）在选中的用户消息之前分叉，将该提示词恢复到编辑器中
- `position`：`"at"` 复制到选中条目为止的活动路径而不恢复编辑器文本
- `withSession`：针对新的替换会话上下文运行切换后的工作。不要使用捕获的旧 `pi` / 命令 `ctx`；参见[会话替换生命周期和陷阱](#session-replacement-lifecycle-and-footguns)。

### ctx.navigateTree(targetId, options?)

导航到会话树中的不同位置。当智能体响应、手动或自动压缩或其他树导航活动时拒绝，即使 `summarize: false`。这些冲突保持活动分支不变并拒绝 promise，而不是返回 `{ cancelled: true }`。等待活动操作完成（例如在命令处理器中 `await ctx.waitForIdle()`）然后重试。当设置了 `summarize` 但没有可用模型，或目标条目不存在时也会拒绝：

```typescript
const result = await ctx.navigateTree("entry-id-456", {
  summarize: true,
  customInstructions: "Focus on error handling changes",
  replaceInstructions: false, // true = replace default prompt entirely
  label: "review-checkpoint",
});
```

选项：
- `summarize`：是否生成被放弃分支的摘要
- `customInstructions`：摘要器的自定义指令
- `replaceInstructions`：如果为 true，`customInstructions` 替换默认提示词而不是追加
- `label`：附加到分支摘要条目（或不摘要时附加到目标条目）的标签

### ctx.switchSession(sessionPath, options?)

切换到不同的会话文件：

```typescript
const result = await ctx.switchSession("/path/to/session.jsonl", {
  withSession: async (ctx) => {
    await ctx.sendUserMessage("Resume work in the replacement session");
  },
});
if (result.cancelled) {
  // An extension cancelled the switch via session_before_switch
}
```

选项：
- `withSession`：针对新的替换会话上下文运行切换后的工作。不要使用捕获的旧 `pi` / 命令 `ctx`；参见[会话替换生命周期和陷阱](#session-replacement-lifecycle-and-footguns)。

发现可用会话请使用静态 `SessionManager.list()` 或 `SessionManager.listAll()` 方法：

```typescript
import { SessionManager } from "@earendil-works/pi-coding-agent";

pi.registerCommand("switch", {
  description: "Switch to another session",
  handler: async (args, ctx) => {
    const sessions = await SessionManager.list(ctx.cwd);
    if (sessions.length === 0) return;
    const choice = await ctx.ui.select(
      "Pick session:",
      sessions.map((s) => s.path),
    );
    if (choice) {
      await ctx.switchSession(choice, {
        withSession: async (ctx) => {
          ctx.ui.notify("Switched session", "info");
        },
      });
    }
  },
});
```

<a id="session-replacement-lifecycle-and-footguns"></a>

### 会话替换生命周期和陷阱

`withSession` 接收新的 `ReplacedSessionContext`，它在 `ExtensionCommandContext` 基础上添加绑定到替换会话的异步 `sendMessage()` 和 `sendUserMessage()` 辅助函数。

生命周期和陷阱：
- `withSession` 仅在旧会话发出 `session_shutdown`、旧运行时被拆除、替换会话已重新绑定且新扩展实例已收到 `session_start` 之后运行。
- 回调仍在原始闭包中执行，而不是在新扩展实例内。这意味着你的旧扩展实例可能在 `withSession` 开始之前已运行其关闭清理。
- 捕获的旧 `pi` / 旧命令 `ctx` 会话绑定对象在替换后已失效，使用会抛出异常。仅使用传递给 `withSession` 的 `ctx` 进行会话绑定工作。
- 先前提取的原始对象仍由你负责。例如，如果你在替换前捕获 `const sm = ctx.sessionManager`，`sm` 仍是旧的 `SessionManager` 对象。替换后不要复用它。
- `withSession` 中的代码应假定被你的 `session_shutdown` 处理器失效的任何状态已经不存在。仅捕获能在关闭中干净存活的纯数据，如字符串、id 和序列化配置。

安全模式：

```typescript
pi.registerCommand("handoff", {
  handler: async (_args, ctx) => {
    const kickoff = "Continue from the replacement session";
    await ctx.newSession({
      withSession: async (ctx) => {
        await ctx.sendUserMessage(kickoff);
      },
    });
  },
});
```

不安全模式：

```typescript
pi.registerCommand("handoff", {
  handler: async (_args, ctx) => {
    const oldSessionManager = ctx.sessionManager;
    await ctx.newSession({
      withSession: async (_ctx) => {
        // stale old objects: do not do this
        oldSessionManager.getSessionFile();
        pi.sendUserMessage("wrong");
      },
    });
  },
});
```

### ctx.reload()

运行与 `/reload` 相同的重载流程。

```typescript
pi.registerCommand("reload-runtime", {
  description: "Reload extensions, skills, prompts, themes, and context files",
  handler: async (_args, ctx) => {
    await ctx.reload();
    return;
  },
});
```

重要行为：
- `await ctx.reload()` 为当前扩展运行时发出 `session_shutdown`
- 然后重载资源并发出带 `reason: "reload"` 的 `session_start` 和 reason 为 `"reload"` 的 `resources_discover`
- 当前运行中的命令处理器仍在旧调用帧中继续
- `await ctx.reload()` 之后的代码仍由重载前版本运行
- `await ctx.reload()` 之后的代码不得假定旧的内存扩展状态仍有效
- 处理器返回后，后续命令/事件/工具调用使用新扩展版本

为可预测行为，请将重载视为该处理器的终点（`await ctx.reload(); return;`）。

工具使用 `ExtensionToolContext` 而不是 `ExtensionCommandContext` 运行，因此不能调用 `ctx.reload()`，且 Pi 不能在智能体运行时重载。要让 LLM 触发重载，可让工具记录请求并在 `agent_settled` 中运行命令，其中处理器发送的消息在所有 settled 处理器完成后被处理：

```typescript
let reloadRequested = false;

pi.registerTool({
  name: "reload_runtime",
  label: "Reload Runtime",
  description: "Reload extensions, skills, prompts, themes, and context files",
  parameters: Type.Object({}),
  async execute() {
    reloadRequested = true;
    return {
      content: [{ type: "text", text: "Reload requested. Pi reloads after this response." }],
      details: {},
      terminate: true,
    };
  },
});

pi.on("agent_settled", () => {
  if (!reloadRequested) return;
  reloadRequested = false;
  pi.sendUserMessage("/reload-runtime", { expandPromptTemplates: true });
});
```

`expandPromptTemplates: true` 将文本作为命令分发。不设置它，或带 `deliverAs` 排队时，文本作为普通用户消息到达模型。参见 [reload-runtime.ts](../../examples/extensions/reload-runtime.ts)。

<a id="extensionapi-methods"></a>

## ExtensionAPI 方法

### pi.on(event, handler)

订阅事件。返回仅移除该注册的取消订阅函数。事件类型和返回值请参见[事件](#events)。

```typescript
const unsubscribe = pi.on("agent_end", async (event) => {
  unsubscribe();
  await updateIntegration(event.messages);
});
```

处理器按扩展加载顺序运行，然后按每个扩展内的注册顺序。添加或移除处理器不影响已在进行的分发。

### pi.registerTool(definition)

注册可被 LLM 调用的自定义工具。完整细节请参见[自定义工具](#custom-tools)。

`pi.registerTool()` 在扩展加载期间和启动之后都可用。可在 `session_start`、命令处理器或其他事件处理器内调用。新工具在同一会话中立即刷新，因此无需 `/reload` 即可出现在 `pi.getAllTools()` 中。注册工具会激活它，除非它设置 `defaultActive: false` 或 [`exposure`](#tool-exposure) 不是 `direct` 或 `model-only`。

使用 `pi.setActiveTools()` 在运行时启用或禁用工具（包括动态添加的工具）。

使用 `promptSnippet` 让自定义工具在默认系统提示词的 `<tools>` 段落中进入一行条目，使用 `promptGuidelines` 在工具激活时向其 `<rules>` 段落追加工具特定条目。

**重要：** `promptGuidelines` 条目平铺追加到 `<rules>` 段落，不带工具名前缀。每条指南必须指明它所指的工具——避免 "Use this tool when..."，因为 LLM 无法判断 "this" 指哪个工具。请写 "Use my_tool when..."。

完整示例请参见 [dynamic-tools.ts](../../examples/extensions/dynamic-tools.ts)。

```typescript
import { Type } from "typebox";
import { StringEnum } from "@earendil-works/pi-ai";

pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "What this tool does",
  promptSnippet: "Summarize or transform text according to action",
  promptGuidelines: ["Use my_tool when the user asks to summarize previously generated text."],
  parameters: Type.Object({
    action: StringEnum(["list", "add"] as const),
    text: Type.Optional(Type.String()),
  }),

  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // Stream progress; partial results also need details
    onUpdate?.({ content: [{ type: "text", text: "Working..." }], details: { result: "pending" } });

    return {
      content: [{ type: "text", text: "Done" }],
      details: { result: "..." },
    };
  },

  // Optional: Custom rendering
  renderCall(args, theme, context) { ... },
  renderResult(result, options, theme, context) { ... },
});
```

### pi.sendMessage(message, options?)

向会话注入自定义消息。自定义消息参与 LLM 上下文。对于不应发送给 LLM 的持久仅 TUI 内容，请使用 [`pi.appendEntry()`](#piappendentrycustomtype-data) 和 [`pi.registerEntryRenderer()`](#piregisterentryrenderercustomtype-renderer)。

```typescript
pi.sendMessage({
  customType: "my-extension",
  content: "Message text",
  display: true,
  details: { ... },
}, {
  triggerTurn: true,
  deliverAs: "steer",
});
```

**选项：**
- `deliverAs` - 投递模式：
  - `"steer"`（默认）- 流式传输时排队消息。在当前助手轮次执行完工具调用之后、下一次 LLM 调用之前投递。
  - `"followUp"` - 等待智能体完成。仅在智能体没有更多工具调用时投递。
  - `"nextTurn"` - 为下一个用户提示词排队。不中断或触发任何东西。
- `triggerTurn: true` - 如果智能体空闲，立即触发 LLM 响应。仅适用于 `"steer"` 和 `"followUp"` 模式（`"nextTurn"` 忽略）。不设置时，空闲会话存储消息而不启动轮次。
- 流式传输时 `triggerTurn: false` - 消息不被引导或排队为后续消息；它在当前轮次结束后追加。

### pi.sendUserMessage(content, options?)
向智能体发送用户消息。与发送自定义消息的 `sendMessage()` 不同，这会发送一条实际用户消息，看起来像用户键入的。它启动或排队一个轮次，除非 `input` 处理器处理它，或在 `expandPromptTemplates: true` 时运行扩展命令。

```typescript
// Simple text message
pi.sendUserMessage("What is 2+2?");

// With content array (text + images)
pi.sendUserMessage([
  { type: "text", text: "Describe this image:" },
  { type: "image", data: "...", mimeType: "image/png" },
]);

// During streaming - must specify delivery mode
pi.sendUserMessage("Focus on error handling", { deliverAs: "steer" });
pi.sendUserMessage("And then summarize", { deliverAs: "followUp" });

// Opt in to extension command dispatch and skill/prompt template expansion
pi.sendUserMessage("/review src/index.ts", { expandPromptTemplates: true });
```

**选项：**
- `deliverAs` - 智能体流式传输时必需：
  - `"steer"` - 排队消息，在当前助手轮次执行完工具调用后投递
  - `"followUp"` - 等待智能体完成所有工具
- `expandPromptTemplates` - 分发扩展命令并展开技能命令和提示词模板。默认 `false`。

非流式传输时，消息立即发送并触发新轮次。流式传输时缺少 `deliverAs`，消息被拒绝且 Pi 报告扩展错误。

完整示例请参见 [send-user-message.ts](../../examples/extensions/send-user-message.ts)。

### pi.appendEntry(customType, data?)

持久化扩展数据。自定义条目不参与 LLM 上下文。在交互模式下，配合 `pi.registerEntryRenderer()` 时它们还可以在聊天对话记录中渲染。

```typescript
pi.appendEntry("my-state", { count: 42 });
pi.appendEntry("status-card", { title: "Indexed files", count: 17 });

// Restore on reload
pi.on("session_start", async (_event, ctx) => {
  for (const entry of ctx.sessionManager.getEntries()) {
    if (entry.type === "custom" && entry.customType === "my-state") {
      // Reconstruct from entry.data
    }
  }
});
```

<a id="piappendusagerecord"></a>

### pi.appendUsage(record)

记录会话自身消息不携带的模型用量，例如在自身会话中运行的子智能体。用量条目不参与 LLM 上下文且不在对话记录中显示，但页脚的费用、会话统计和 `/session` 中的每模型细分会计入它们。`kind` 命名来源，`note` 可选地限定它。

```typescript
// After a subagent run, with `message` the child session's final assistant message
pi.appendUsage({
  kind: "subagent",
  provider: message.provider,
  model: message.model,
  usage: message.usage,
  note: "explorer",
});
```

存储格式请参见 [UsageEntry](session-format.md#usageentry)。

### pi.setSessionName(name)

设置会话显示名称（在会话选择器中代替第一条消息显示）。

```typescript
pi.setSessionName("Refactor auth module");
```

### pi.getSessionName()

获取当前会话名称（如果已设置）。

```typescript
const name = pi.getSessionName();
if (name) {
  console.log(`Session: ${name}`);
}
```

### pi.setLabel(entryId, label)

设置或清除条目上的标签。标签是用于书签和导航的用户定义标记（在 `/tree` 选择器中显示）。

```typescript
// Set a label
pi.setLabel(entryId, "checkpoint-before-refactor");

// Clear a label
pi.setLabel(entryId, undefined);

// Read labels via sessionManager
const label = ctx.sessionManager.getLabel(entryId);
```

标签持久化在会话中并在重启后保留。用于标记对话树中的重要点（轮次、检查点）。

### pi.registerCommand(name, options)

注册命令。

如果多个扩展注册相同的命令名，Pi 保留全部并按加载顺序分配数字后缀，例如 `/review:1` 和 `/review:2`。

```typescript
pi.registerCommand("stats", {
  description: "Show session statistics",
  handler: async (args, ctx) => {
    const count = ctx.sessionManager.getEntries().length;
    ctx.ui.notify(`${count} entries`, "info");
  }
});
```

可选：为 `/command ...` 添加参数自动补全。`getArgumentCompletions` 也可以返回 `Promise`：

```typescript
import type { AutocompleteItem } from "@earendil-works/pi-tui";

pi.registerCommand("deploy", {
  description: "Deploy to an environment",
  getArgumentCompletions: (prefix: string): AutocompleteItem[] | null => {
    const envs = ["dev", "staging", "prod"];
    const items = envs.map((e) => ({ value: e, label: e }));
    const filtered = items.filter((i) => i.value.startsWith(prefix));
    return filtered.length > 0 ? filtered : null;
  },
  handler: async (args, ctx) => {
    ctx.ui.notify(`Deploying: ${args}`, "info");
  },
});
```

### pi.getCommands()

获取当前会话中可通过 `prompt` 调用的斜杠命令。包括扩展命令、提示词模板和技能命令。
列表与 RPC `get_commands` 顺序一致：先扩展，再模板，再技能。技能命令命名为 `skill:<name>`。

```typescript
const commands = pi.getCommands();
const bySource = commands.filter((command) => command.source === "extension");
const userScoped = commands.filter((command) => command.sourceInfo.scope === "user");
```

每个条目具有此形状：

```typescript
{
  name: string; // Invokable command name without the leading slash. May be suffixed like "review:1"
  description?: string;
  source: "extension" | "prompt" | "skill";
  sourceInfo: {
    path: string;
    source: string;
    scope: "user" | "project" | "temporary";
    origin: "package" | "top-level";
    baseDir?: string;
  };
}
```

使用 `sourceInfo` 作为规范来源字段。不要从命令名或临时路径解析推断所有权。

内置交互命令（如 `/model` 和 `/settings`）不包含在内。它们仅在交互模式中处理，通过 `prompt` 发送不会执行。

### pi.registerMessageRenderer(customType, renderer)

为具有你的 `customType` 的自定义消息注册自定义 TUI 渲染器。自定义消息用 `pi.sendMessage()` 创建并参与 LLM 上下文。参见[自定义 UI](#custom-ui)。

### pi.registerMarkdownTransformer(transformer, options?)

在 Pi 于交互模式下渲染 Markdown 之前注册转换器。转换器按扩展加载顺序运行，每个转换器接收前一个转换器返回的 Markdown。链完成后，Pi 用其内置渲染器渲染转换后的内容。

默认转换器运行于普通用户文本、助手文本和思考块。`options.messageTypes` 改为列出它运行的界面：

| `messageType` | 界面 |
|---------------|---------|
| `"user"`、`"assistant"`、`"assistant-thinking"` | 对话记录消息（默认） |
| `"custom"` | 来自 `pi.sendMessage()` 且未注册消息渲染器的自定义消息，以及展开的技能块（其内容，不含 Pi 的头部） |
| `"summary"` | 展开的分支和压缩摘要（摘要，不含 Pi 的头部） |
| `"changelog"` | Pi 的更新日志（启动时的 "What's New" 和 `/changelog`）、启动时的 "Extension Updates" 通知以及 "Update Available" 通知的发行说明 |

转换器接收 Markdown 字符串和包含以下内容的上下文：

- `messageType` —— 上述界面之一
- `isStreaming` —— 部分助手更新时为 `true`；否则为 `false`
- `availableWidth` —— 转换后 Markdown 内容可用的精确终端列数
- `messageId`, `timestamp` —— 从持久会话条目渲染时的会话条目 ID 和 ISO 时间戳；实时消息和通知为 `undefined`

返回转换后的 Markdown：

```typescript
pi.registerMarkdownTransformer((markdown, { messageType, isStreaming }) => {
  if (isStreaming || messageType === "assistant-thinking") return markdown;
  return markdown.replaceAll("-->", "→");
});

// Show :warning: shortcodes in changelogs as a symbol.
pi.registerMarkdownTransformer((markdown) => markdown.replaceAll(":warning:", "⚠"), {
  messageTypes: ["changelog"],
});
```

如果转换器抛出异常，Pi 保留到目前为止生成的 Markdown 并继续下一个转换器。此钩子仅用于显示：原始消息在会话和模型上下文中保持不变。它为新消息、助手流式更新、恢复的会话消息和终端宽度更改运行，因此转换器应保持同步且廉价。一个扩展有一个转换器；再次注册会替换它。

### pi.registerEntryRenderer(customType, renderer)

为具有你的 `customType` 的自定义条目注册自定义 TUI 渲染器。自定义条目用 `pi.appendEntry()` 创建且不参与 LLM 上下文。

```typescript
import { Box, Text } from "@earendil-works/pi-tui";

pi.registerEntryRenderer("status-card", (entry, { expanded }, theme) => {
  const data = entry.data as { title: string; count: number };
  const box = new Box(1, 1, (text) => theme.bg("customMessageBg", text));
  box.addChild(new Text(`${theme.bold(data.title)}: ${data.count}`));
  if (expanded) {
    box.addChild(new Text(theme.fg("dim", JSON.stringify(data, null, 2))));
  }
  return box;
});

pi.appendEntry("status-card", { title: "Indexed files", count: 17 });
```

### pi.registerShortcut(shortcut, options)

注册键盘快捷键。快捷键格式和内置键位绑定请参见 [keybindings.md](keybindings.md)。

```typescript
pi.registerShortcut("ctrl+shift+p", {
  description: "Toggle plan mode",
  handler: async (ctx) => {
    ctx.ui.notify("Toggled!");
  },
});
```

### pi.registerFlag(name, options)

注册 CLI 标志。

```typescript
pi.registerFlag("plan", {
  description: "Start in plan mode",
  type: "boolean",
  default: false,
});

// Check the value after loading; in the factory, getFlag() returns the default
pi.on("session_start", () => {
  if (pi.getFlag("plan")) {
    // Plan mode enabled
  }
});
```

### pi.exec(command, args, options?)

不通过 shell 执行命令。

```typescript
const result = await pi.exec("git", ["status"], { signal, timeout: 5000 });
// result.stdout, result.stderr, result.code, result.killed, result.truncated
```

选项：`signal` 和 `timeout` 终止命令，`cwd` 设置工作目录，`maxBuffer` 限制 stdout 与 stderr 的总和（默认 256 MiB）。当输出超过 `maxBuffer`，pi 终止命令并返回直到限制的输出，带 `truncated: true`、`killed: true` 和非零 `code`。每当 pi 终止命令（超时、中止或 `maxBuffer`）时 `killed` 为 true。忽略 SIGTERM 的命令在 5 秒后收到 SIGKILL。被信号终止的命令（无论由 pi 还是其他方）像 shell 一样报告 128 + 信号编号作为 `code`：SIGTERM 为 143，SIGKILL 为 137。

### pi.getActiveTools() / pi.getAllTools() / pi.setActiveTools(names)

管理活动工具。适用于内置工具和动态注册的工具。`pi.getActiveTools()` 以 `string[]` 返回活动工具名；`pi.getAllTools()` 返回所有已配置工具的元数据。

```typescript
const active = pi.getActiveTools(); // ["read", "bash", ...]
const all = pi.getAllTools();
// all = [{
//   name: "read",
//   description: "Read file contents...",
//   parameters: ...,
//   promptGuidelines: ["Use read to examine files instead of cat or sed."],
//   exposure: "direct",
//   sourceInfo: { path: "builtin:read", source: "builtin", scope: "temporary", origin: "top-level" }
// }, ...]
// Tools shipped with Pi: core tools and tools from built-in extensions such as builtin:mcp
const shippedTools = all.filter((t) => t.sourceInfo.source === "builtin");
// Tools from installed or local extensions
const extensionTools = all.filter((t) => t.sourceInfo.source !== "builtin" && t.sourceInfo.source !== "sdk");
pi.setActiveTools([...new Set([...active, "my_custom_tool"])]); // Keep current tools and enable my_custom_tool
pi.setActiveTools(["read", "bash"]); // Only read and bash
```

`pi.getAllTools()` 返回 `name`、`description`、`parameters`、`promptGuidelines`、`exposure`、`sourceInfo`，以及设置时的 `outputSchema`、`namespace`、`annotations` 和 `reachesTools`。

典型 `sourceInfo` 值：
- `source: "builtin"` 表示 Pi 自带的工具：核心工具（`path: "builtin:<tool>"`）以及内置扩展（如 `builtin:mcp`）注册的工具（`path: "builtin:<extension>"`）
- `source: "sdk"` 表示通过 `createAgentSession({ customTools })` 传递的工具
- 扩展来源元数据表示由扩展注册的工具

`pi.setActiveTools()` 忽略未知和 `hidden` 工具。具有 `codemode` 或 `deferred` 暴露方式的工具无论是否活动，都可从 codemode 脚本调用。

<a id="piregisterpendingnamespacenamespace-ready--pigetpendingnamespaces"></a>

### pi.registerPendingNamespace(namespace, ready) / pi.getPendingNamespaces()

声明一个工具尚未到达的[命名空间](#tool-exposure)，例如仍在启动的服务器的工具。工具必须命名为 `<namespace.name>__<tool>`。命名空间在 `ready` settle 之前处于待定状态：工具注册后它 resolve，或 reject 并说明它们不会到来的原因。再次声明相同名称会替换先前声明。`pi.getPendingNamespaces()` 以待定项形式返回 `{ namespace, ready }`。

```typescript
const lab = { name: "lab", description: "Lab tools" };
const ready = startServer().then((tools) => {
  for (const tool of tools) pi.registerTool({ ...tool, name: `lab__${tool.name}`, exposure: "codemode", namespace: lab });
});
pi.registerPendingNamespace(lab, ready);
```

当待定命名空间还没有任何工具时，`codemode` 段落将其列为 `connecting`。脚本可以在工具注册之前调用它（`tools.lab__run(...)`、`tools.lab.run(...)`、`tools.Lab.Run(...)`）：调用显示为运行中并等待命名空间不再是待定状态（最多一分钟），然后运行该名称的工具，或该命名空间中名称仅在大小写和标点上不同的唯一工具。否则它会失败，并说明命名空间是失败了（rejection 的消息）、仍在连接中，还是没有该工具。`api()`、`searchTools()`、`describeTool()` 和 `describeNamespace()` 对它们指定的待定命名空间同样等待；跨命名空间搜索立即回答并列出仍在连接的。MCP 扩展在连接 `codemode` 或 `deferred` 工具尚未注册的服务器时，将每个服务器声明为待定。

### pi.setModel(model)

设置当前会话的模型。更改记录在会话历史中，并在恢复该会话时还原，但不更改新会话使用的已配置 `defaultProvider` 或 `defaultModel`。如果模型提供方未配置认证则返回 `false`。配置自定义模型请参见 [models.md](models.md)。

```typescript
const model = ctx.modelRegistry.find("anthropic", "claude-sonnet-4-5");
if (model) {
  const success = await pi.setModel(model);
  if (!success) {
    ctx.ui.notify("No API key for this model", "error");
  }
}
```

### pi.getThinkingLevel() / pi.setThinkingLevel(level)

获取当前思考级别。级别被钳制到模型能力（非推理模型始终使用 "off"）。更改发出 `thinking_level_select`。

`pi.setThinkingLevel()` 更改当前会话的思考级别。更改记录在会话历史中并在恢复该会话时还原，但不更改新会话使用的已配置默认值。

```typescript
const current = pi.getThinkingLevel();  // "off" | "minimal" | "low" | "medium" | "high" | "xhigh" | "max"
pi.setThinkingLevel("high");
```

### pi.events

用于扩展之间通信的共享事件总线：

```typescript
pi.events.on("my:event", (data) => { ... });
pi.events.emit("my:event", { ... });
```

### pi.registerProvider(name, config)

动态注册或覆盖模型提供方。适用于代理、自定义端点或团队范围的模型配置。

在扩展工厂函数期间发出的调用会排队，并在 runner 初始化后应用。之后发出的调用——例如在用户设置流程后的命令处理器中——立即生效，无需 `/reload`。

动态提供方可以实现 `refreshModels`。Pi 在模型刷新期间调用它，通过提供方同步发布返回的列表，并传递规范的凭证/存储目录/网络/signal 上下文。扩展决定是否通过带代次检查的 `context.publish({ persist: entry })` 持久化目录元数据；像 llama.cpp 这样的实时服务器可以返回模型而不持久化。

`context.signal` 始终是具体信号，提供方回调必须将其传递给阻塞 I/O。公共 `ModelRuntime.refresh()` 和 `ModelRegistry.refresh()` 调用接受可选信号，省略时无界；扩展和应用自行选择截止时间。即使提供方忽略信号，取消也会停止调用方等待，但仍需提供方配合才能停止底层工作。

需要原生提供方认证、过滤、刷新或流行为的扩展可以从 `@earendil-works/pi-ai` 注册完整 `Provider`。提供方成为组合基础，`models.json` 覆盖仍在其上应用。

```typescript
import { createProvider, openAICompletionsApi } from "@earendil-works/pi-ai/compat";

const provider = createProvider({
  id: "local-server",
  name: "Local Server",
  baseUrl: "http://localhost:9931/v1",
  auth: {
    apiKey: {
      name: "Local server setup",
      async login(interaction) {
        return {
          type: "api_key",
          key: await interaction.prompt({ type: "secret", message: "API key" }),
        };
      },
      async resolve({ credential }) {
        return credential?.key
          ? { auth: { apiKey: credential.key }, source: "stored API key" }
          : undefined;
      },
    },
  },
  models: [],
  api: openAICompletionsApi(),
});

pi.registerProvider(provider);

// Register a new provider with custom models
pi.registerProvider("my-proxy", {
  name: "My Proxy",
  baseUrl: "https://proxy.example.com",
  apiKey: "$PROXY_API_KEY",  // env var reference
  api: "anthropic-messages",
  models: [
    {
      id: "claude-sonnet-4-20250514",
      name: "Claude 4 Sonnet (proxy)",
      reasoning: false,
      input: ["text", "image"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 200000,
      maxTokens: 16384
    }
  ]
});

// Register a live llama.cpp catalog without persisting discovered models
pi.registerProvider("llama.cpp", {
  baseUrl: "http://localhost:9931/v1",
  apiKey: "local",
  api: "openai-completions",
  async refreshModels({ signal }) {
    const response = await fetch("http://localhost:9931/v1/models", { signal });
    const { data } = (await response.json()) as { data: Array<{ id: string }> };
    return data.map(({ id }) => ({
      id,
      name: id,
      reasoning: false,
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 128000,
      maxTokens: 16384
    }));
  }
});

// Override baseUrl for an existing provider (keeps all models)
pi.registerProvider("anthropic", {
  baseUrl: "https://proxy.example.com"
});

// Register provider with OAuth support for /login
pi.registerProvider("corporate-ai", {
  baseUrl: "https://ai.corp.com",
  api: "openai-responses",
  models: [...],
  oauth: {
    name: "Corporate AI (SSO)",
    async login(callbacks) {
      // Custom OAuth flow
      callbacks.onAuth({ url: "https://sso.corp.com/..." });
      const code = await callbacks.onPrompt({ message: "Enter code:" });
      return { refresh: code, access: code, expires: Date.now() + 3600000 };
    },
    async refreshToken(credentials, signal) {
      signal.throwIfAborted();
      // Refresh logic
      return credentials;
    },
    getApiKey(credentials) {
      return credentials.access;
    }
  }
});
```

对象形式接受完整的 pi-ai `Provider`，包括原生 `auth`、`getModels`、`refreshModels`、`filterModels`、`stream` 和 `streamSimple` 行为。

**旧版配置选项：**
- `name` - 在 `/login` 等 UI 中显示的提供方名称。
- `baseUrl` - API 端点 URL。每个已定义模型都需要一个，来自模型定义或提供方。
- `apiKey` - API 密钥字面量、环境插值（`$ENV_VAR` 或 `${ENV_VAR}`）或前导 `!command`。可选：不设置时，用户通过 `/login` 存储密钥。`$$` 转义 `$`，`$!` 转义字面 `!` 而不触发命令执行。
- `api` - API 类型：`"anthropic-messages"`、`"openai-completions"`、`"openai-responses"` 等。
- `headers` - 要包含在请求中的自定义请求头。
- `authHeader` - 如果为 true，自动添加 `Authorization: Bearer` 请求头。
- `models` - 模型定义数组。如果提供，替换此提供方的所有现有模型。模型定义可设置 `baseUrl` 覆盖该模型的提供方端点。
- `refreshModels` - 异步动态发现回调。其返回的模型替换扩展提供的模型。`context.stored` 包含持久化的提供方快照；仅当更新的目录数据应持久化时使用带代次检查的 `context.publish({ persist: entry })`。使用 `persist: null` 删除该快照。
- `oauth` - 用于 `/login` 支持的 OAuth 提供方配置。提供时，该提供方出现在登录菜单中。
- `streamSimple` - 非标准 API 的自定义流式实现。

高级主题请参见 [custom-provider.md](custom-provider.md)：自定义流式 API、OAuth 细节、模型定义参考。

### pi.unregisterProvider(name)

移除先前注册的提供方及其模型。被该提供方覆盖的内置模型会恢复。如果提供方未注册则无效果。

与 `registerProvider` 一样，在初始加载阶段之后调用时立即生效，因此不需要 `/reload`。

```typescript
pi.registerCommand("my-setup-teardown", {
  description: "Remove the custom proxy provider",
  handler: async (_args, _ctx) => {
    pi.unregisterProvider("my-proxy");
  },
});
```

### pi.registerVirtualModel(model) / pi.unregisterVirtualModel(provider, id)

注册一个可选目录条目，将每个请求路由到物理模型。`ctx.model` 和会话的模型选择命名虚拟模型；助手消息记录路由器选择的物理模型和思考级别。再次注册相同提供方和 ID 会替换虚拟模型。参见[虚拟模型](virtual-models.md)。

### pi.registerMcpServer(name, config) / pi.unregisterMcpServer(name) / pi.getMcpServers()

为当前会话注册 MCP 服务器。参见 [MCP 服务器](#mcp-servers)。

### pi.registerToolRenderer(resolver)

选择如何绘制对任何工具的调用，包括尚未注册的工具，例如恢复会话中服务器连接之前的 MCP 工具。解析器接收工具名和 `next()`，后者返回其余解析器（按扩展加载顺序）然后已注册工具将使用的内容，因此 `next() ?? mine` 只做填补。

```typescript
pi.registerToolRenderer((toolName, next) => {
  if (!toolName.startsWith("mcp__")) return next();
  return next() ?? { renderCall: (args, theme) => new Text(theme.fg("toolTitle", toolName), 0, 0) };
});
```

### pi.getSettings()

返回生效设置的副本，已合并全局和项目设置并应用覆盖。

<a id="persist-state"></a>

<a id="state-management"></a>

## 状态管理

带状态的扩展应将状态存储在工具结果 `details` 中以获得正确的分支支持：

```typescript
export default function (pi: ExtensionAPI) {
  let items: string[] = [];

  // Reconstruct state from the active branch
  const reconstruct = (ctx: ExtensionContext) => {
    items = [];
    for (const entry of ctx.sessionManager.getBranch()) {
      if (entry.type === "message" && entry.message.role === "toolResult") {
        if (entry.message.toolName === "my_tool") {
          items = (entry.message.details as { items?: string[] } | undefined)?.items ?? [];
        }
      }
    }
  };
  pi.on("session_start", async (_event, ctx) => reconstruct(ctx));
  pi.on("session_tree", async (_event, ctx) => reconstruct(ctx)); // /tree changes the branch

  pi.registerTool({
    name: "my_tool",
    // ...
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      items.push("new item");
      return {
        content: [{ type: "text", text: "Added" }],
        details: { items: [...items] },  // Store for reconstruction
      };
    },
  });
}
```

从 `getBranch()` 重建，而不是从每个条目：被放弃的分支代表替代历史。对于不应到达模型的持久数据，请使用 [`pi.appendEntry()`](#piappendentrycustomtype-data)。

<a id="register-tools"></a>

<a id="custom-tools"></a>

## 自定义工具

通过 `pi.registerTool()` 注册 LLM 可调用的工具。工具出现在系统提示词中，并可以有自定义渲染。

使用 `promptSnippet` 在默认系统提示词的 `<tools>` 段落中添加简短一行条目。省略时，自定义工具不包含在该段落中。

使用 `promptGuidelines` 向默认系统提示词的 `<rules>` 段落添加工具特定条目。这些条目仅在工具激活时包含（例如在 `pi.setActiveTools([...])` 之后）。

**重要：** `promptGuidelines` 条目平铺追加到 `<rules>` 段落，不带工具名前缀或分组。每条指南必须指明它所指的工具——避免 "Use this tool when..."，因为 LLM 无法判断 "this" 指哪个工具。请写 "Use my_tool when..."。

如果你的自定义工具修改文件，请使用 `withFileMutationQueue()`，以便它参与与内置 `edit` 和 `write` 相同的每文件队列。这很重要，因为工具调用默认并行运行。没有队列时，两个工具可以读取相同的旧文件内容、计算不同更新，然后最后写入的覆盖另一个。

失败案例示例：你的自定义工具编辑 `foo.ts`，同时内置 `edit` 在同一助手轮次中也更改 `foo.ts`。如果你的工具不参与队列，两者都可以读取原始 `foo.ts`、应用各自的更改，其中一个更改会丢失。

向 `withFileMutationQueue()` 传递真实目标文件路径，而不是原始用户参数。先将其解析为绝对路径（相对于 `ctx.cwd` 或你工具的工作目录）。对于现有文件，辅助函数通过 `realpath()` 规范化，因此同一文件的符号链接别名共享一个队列。对于新文件，它回退到解析的绝对路径，因为尚无 `realpath()` 对象。

在该目标路径上排队整个修改窗口。包括读-改-写逻辑，而不仅仅是最终写入。

```typescript
import { withFileMutationQueue } from "@earendil-works/pi-coding-agent";
import { mkdir, readFile, writeFile } from "node:fs/promises";
import { dirname, resolve } from "node:path";

async execute(_toolCallId, params, _signal, _onUpdate, ctx) {
  const absolutePath = resolve(ctx.cwd, params.path);

  return withFileMutationQueue(absolutePath, async () => {
    await mkdir(dirname(absolutePath), { recursive: true });
    const current = await readFile(absolutePath, "utf8");
    const next = current.replace(params.oldText, params.newText);
    await writeFile(absolutePath, next, "utf8");

    return {
      content: [{ type: "text", text: `Updated ${params.path}` }],
      details: {},
    };
  });
}
```

### 工具定义

```typescript
import { type Static, Type } from "typebox";
import { StringEnum } from "@earendil-works/pi-ai";

const myToolSchema = Type.Object({
  action: StringEnum(["list", "add"] as const),
  text: Type.Optional(Type.String()),
});

pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "What this tool does (shown to LLM)",
  promptSnippet: "List or add items in the project todo list",
  promptGuidelines: [
    "Use my_tool for todo planning instead of direct file edits when the user asks for a task list."
  ],
  parameters: myToolSchema,
  prepareArguments(args) {
    // Fold a legacy `oldAction` field into `action`. Schema validation still runs afterwards.
    const input = (args ?? {}) as { action?: unknown; oldAction?: unknown };
    if (input.action === undefined && input.oldAction !== undefined) {
      return { ...input, action: input.oldAction } as Static<typeof myToolSchema>;
    }
    return args as Static<typeof myToolSchema>;
  },

  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // Check for cancellation
    if (signal?.aborted) {
      return { content: [{ type: "text", text: "Cancelled" }], details: {} };
    }

    // Stream progress updates; partial results also need details
    onUpdate?.({
      content: [{ type: "text", text: "Working..." }],
      details: {},
    });

    // Run commands via pi.exec (captured from extension closure)
    const result = await pi.exec("some-command", [], { signal });

    // Return result
    return {
      content: [{ type: "text", text: "Done" }],  // Sent to LLM
      details: { data: result },                   // For rendering & state
      // usage: nestedModelResponse.usage,          // Optional nested LLM usage
      // Optional: stop after this tool batch when every finalized tool result
      // in the batch also returns terminate: true.
      terminate: true,
    };
  },

  // Optional: Custom rendering
  renderCall(args, theme, context) { ... },
  renderResult(result, options, theme, context) { ... },
});
```

**结果字段：** 每个结果（包括传递给 `onUpdate` 的部分结果）都需要面向模型的 `content` 和 `details` 值。没有要存储的内容时使用 `details: undefined`；`details` 的类型必须在工具的所有结果中保持一致。
**用量记账：** 如果工具进行嵌套 LLM 调用，将其合并的 `Usage` 作为 `usage` 返回。Pi 将其持久化在工具结果上，并计入页脚、`/session` 和 RPC 会话总计。`tool_result` 处理器可以检查或替换此值。

**发出错误信号：** 要将工具执行标记为失败，从 `execute` 抛出错误，或返回 `isError: true` 的结果。两者都向 LLM 报告错误结果；返回的结果还保留 `details` 和 `structuredContent` 以供渲染和脚本使用。其他返回值从不设置错误标志。

**提前终止：** 从 `execute()` 返回 `terminate: true` 以提示在当前工具批次之后跳过自动后续 LLM 调用。仅当该批次中每个最终确定的工具结果都终止时才生效。智能体在最终结构化输出工具调用上结束的最小示例请参见 [examples/extensions/structured-output.ts](../../examples/extensions/structured-output.ts)。

```typescript
// Correct: throw to signal an error
async execute(toolCallId, params) {
  if (!isValid(params.input)) {
    throw new Error(`Invalid input: ${params.input}`);
  }
  return { content: [{ type: "text", text: "OK" }], details: {} };
}
```

**字符串枚举：** 优先使用 `@earendil-works/pi-ai` 的 `StringEnum`。它生成每个模型提供方都接受的普通 `enum` schema。

**结构化输出：** 当结果是数据时，声明 `outputSchema` 并返回匹配的 `structuredContent`。模型仍接收 `content`；codemode 脚本等程序化调用方接收 `structuredContent` 而不是文本。没有 `outputSchema` 的工具以其文本内容传给脚本。要报告仍携带数据的失败，请返回带 `isError: true` 的结果而不是抛出异常：模型看到错误，脚本仍接收 `structuredContent`。

**执行模式：** 来自一条助手消息的工具调用默认并行运行。当工具不能与其他调用并发运行（例如因为它共享可变内存状态）时，设置 `executionMode: "sequential"`。

**其他定义字段：**

| 字段 | 用途 |
|---|---|
| `defaultActive` | 设为 `false` 以非活动状态注册工具；`--tools`、`defaultTools` 设置或 `pi.setActiveTools()` 激活它 |
| `exposure`、`namespace`、`annotations`、`reachesTools`、`prepareLoadout`、`directCallError` | 控制模型和其他工具如何到达该工具；参见[工具暴露](#tool-exposure) |
| `renderShell`、`renderCall`、`renderResult` | 自定义渲染；参见[自定义渲染](#custom-rendering) |
| `constrainedSampling` | 可选的模型提供方侧针对工具参数的受限采样请求 |

使用 `defineTool()` 在将工具定义分配给变量后再注册时保留参数类型推断。

**参数准备：** `prepareArguments(args)` 是可选的。如果定义，它在 schema 校验之前和 `execute()` 之前运行。用于在 Pi 恢复旧会话且存储的工具调用参数不再匹配当前 schema 时模拟旧的已接受输入形状。返回你希望针对 `parameters` 校验的对象。保持公共 schema 严格。不要仅仅为了让旧恢复会话工作而向 `parameters` 添加已弃用的兼容字段。

示例：旧会话可能包含带顶层 `oldText` 和 `newText` 的 `edit` 工具调用，而当前 schema 只接受 `edits: [{ oldText, newText }]`。

```typescript
const editSchema = Type.Object({
  path: Type.String(),
  edits: Type.Array(
    Type.Object({
      oldText: Type.String(),
      newText: Type.String(),
    }),
  ),
});
type EditInput = Static<typeof editSchema>;

pi.registerTool({
  name: "edit",
  label: "Edit",
  description: "Edit a single file using exact text replacement",
  parameters: editSchema,
  prepareArguments(args) {
    const input = (args ?? {}) as Partial<EditInput> & { oldText?: unknown; newText?: unknown };
    if (typeof input.oldText !== "string" || typeof input.newText !== "string") {
      return args as EditInput; // validation reports anything still invalid
    }

    const { oldText, newText, ...rest } = input;
    return { ...rest, edits: [...(input.edits ?? []), { oldText, newText }] } as EditInput;
  },
  async execute(toolCallId, params, signal, onUpdate, ctx) {
    // params now matches the current schema
    return {
      content: [{ type: "text", text: `Applying ${params.edits.length} edit block(s)` }],
      details: {},
    };
  },
});
```

<a id="overriding-built-in-tools"></a>

### 覆盖内置工具

扩展可以通过注册同名工具覆盖内置工具（`read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find`、`ls`）。扩展工具替换内置工具时不发出警告。

```bash
# Extension's read tool replaces built-in read
pi -e ./tool-override.ts
```

或者，使用 `--no-builtin-tools` 在没有任何内置工具的情况下启动，同时保持扩展工具启用：
```bash
# No built-in tools, only extension tools
pi --no-builtin-tools -e ./my-extension.ts
```

用日志和访问控制覆盖 `read` 的完整示例请参见 [examples/extensions/tool-override.ts](../../examples/extensions/tool-override.ts)。

**渲染：** 内置渲染器继承按槽位解析。执行覆盖和渲染覆盖相互独立。如果你的覆盖省略 `renderCall`，使用内置 `renderCall`。如果省略 `renderResult`，使用内置 `renderResult`。如果两者都省略，自动使用内置渲染器（语法高亮、diff 等）。这让你可以包装内置工具以添加日志或访问控制，而无需重新实现 UI。

**提示词元数据：** `promptSnippet` 和 `promptGuidelines` 不从内置工具继承。如果你的覆盖应保留这些提示词指令，请在覆盖上显式定义它们。

**你的实现必须匹配精确的结果形状**，包括 `details` 类型。UI 和会话逻辑依赖这些形状进行渲染和状态跟踪。

内置工具实现：
- [read.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/read.ts) - `ReadToolDetails`
- [bash.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/bash.ts) - `BashToolDetails`
- [powershell.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/powershell.ts) - `PowerShellToolDetails`
- [edit.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/edit.ts)
- [write.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/write.ts)
- [grep.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/grep.ts) - `GrepToolDetails`
- [find.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/find.ts) - `FindToolDetails`
- [ls.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/tools/ls.ts) - `LsToolDetails`

### 远程执行

内置工具支持可插拔操作以委托给远程系统（SSH、容器等）：

```typescript
import { createReadTool, type ReadOperations } from "@earendil-works/pi-coding-agent";

const localRead = createReadTool(cwd);

// Register, checking the remote configuration at execution time
pi.registerTool({
  ...localRead,
  async execute(id, params, signal, onUpdate, _ctx) {
    const ssh = getSshConfig();
    if (ssh) {
      const operations: ReadOperations = {
        readFile: (path) => sshReadBuffer(ssh, path), // must resolve to a Buffer
        access: (path) => sshExec(ssh, `test -r ${path}`).then(() => {}),
      };
      return createReadTool(cwd, { operations }).execute(id, params, signal, onUpdate);
    }
    return localRead.execute(id, params, signal, onUpdate);
  },
});
```

`ReadOperations.createReadStream` 是可选的。当它返回文件的异步可迭代块（Node `Readable` 可用）时，`read` 只在内存中保留它显示的行，因此大文件可使用 `offset`/`limit` 读取；没有它时，`read` 通过 `readFile` 加载整个文件。

文件工具首先按原样路径查找。当它没有命名任何对象时，`read`、`edit`、`ls`、`grep` 和 `find` 尝试模型常写错的拼写（macOS 截图名中的 U+202F 写成普通空格、普通空格写成 U+00A0 或 U+3000、分解重音、弯撇号）；`write` 从不这样做。使用自定义操作时，它们从 `exists` 回答 `false`（`ls`、`find`）或从 `access`（`read`、`edit`）或 `isDirectory`（`grep`）拒绝且 `code` 为 `ENOENT` 得知路径没有命名任何对象；任何其他拒绝（包括 `ENOTDIR`）结束查找并按发生时的拼写报告。没有自定义操作时，工具本地通过 `lstat` 查找，因此按原样命名的文件夹或悬空链接也会胜出。上面的 `test -r` 对缺失文件与不可读文件同样失败，因此其读取不尝试其他拼写。

`create*ToolDefinition()` 工厂（如 `createReadToolDefinition()`）出于相同目的返回完整工具定义，包括内置提示词片段和指南。渲染无需复制：以内置名称注册的工具对其省略的每个槽位继承内置渲染器（参见[覆盖内置工具](#overriding-built-in-tools)）。

**操作接口：** `ReadOperations`、`WriteOperations`、`EditOperations`、`BashOperations`、`PowerShellOperations`、`LsOperations`、`GrepOperations`、`FindOperations`

`GrepOperations` 只覆盖目录检查：grep 始终运行本地 `rg`。要搜索远程系统，请改为覆盖 grep 的 `execute()`，[Gondolin 示例](../../examples/extensions/gondolin/index.ts)就是这样做的。

对于 `user_bash`，扩展可以通过 `createLocalBashOperations()`（或 `createLocalPowerShellOperations()`）重用 Pi 的本地 shell 后端，而不是重新实现本地进程生成、shell 解析和进程树终止。

`bash` 和 `powershell` 工具还支持生成钩子，在执行前调整命令、cwd 或 env：

```typescript
import { createBashTool } from "@earendil-works/pi-coding-agent";

const bashTool = createBashTool(cwd, {
  spawnHook: ({ command, cwd, env }) => ({
    command: `source ~/.profile\n${command}`,
    cwd: `/mnt/sandbox${cwd}`,
    env: { ...env, CI: "1" },
  }),
});
```

`createBashTool()` 和 `createPowerShellTool()` 通过 `PI_SESSION_ID`、`PI_SESSION_FILE`、`PI_PROVIDER`、`PI_MODEL` 和 `PI_REASONING_LEVEL` 向命令暴露当前会话。注入发生在 `spawnHook` 之前，因此钩子在 `env` 中接收这些值，并在像上面这样展开现有环境时保留它们。设置 `exposeSessionEnvironment: false` 以禁用：

```typescript
const bashTool = createBashTool(cwd, {
  exposeSessionEnvironment: false,
});
```

变量语义请参见 [Shell 工具的会话环境](environment-variables.md#shell-tool-session-environment)。带 `--ssh` 标志的完整 SSH 示例请参见 [examples/extensions/ssh.ts](../../examples/extensions/ssh.ts)。

### 输出截断

**工具必须截断其输出**，以避免淹没 LLM 上下文。大输出可能导致：
- 上下文溢出错误（提示词过长）
- 压缩失败
- 模型性能下降

内置限制为 **50KB**（约 10k 词元）和 **2000 行**，以先达到者为准。使用导出的截断工具：

```typescript
import {
  truncateHead,      // Keep first N lines/bytes (good for file reads, search results)
  truncateTail,      // Keep last N lines/bytes (good for logs, command output)
  truncateLine,      // Truncate a single line to a character count; returns { text, wasTruncated }
  formatSize,        // Human-readable size (e.g., "50KB", "1.5MB")
  DEFAULT_MAX_BYTES, // 50KB
  DEFAULT_MAX_LINES, // 2000
} from "@earendil-works/pi-coding-agent";

async execute(toolCallId, params, signal, onUpdate, ctx) {
  const output = await runCommand();

  // Apply truncation
  const truncation = truncateHead(output, {
    maxLines: DEFAULT_MAX_LINES,
    maxBytes: DEFAULT_MAX_BYTES,
  });

  let result = truncation.content;

  if (truncation.truncated) {
    // Write full output to temp file
    const tempFile = writeTempFile(output);

    // Inform the LLM where to find complete output
    result += `\n\n[Output truncated: ${truncation.outputLines} of ${truncation.totalLines} lines`;
    result += ` (${formatSize(truncation.outputBytes)} of ${formatSize(truncation.totalBytes)}).`;
    result += ` Full output saved to: ${tempFile}]`;
  }

  return { content: [{ type: "text", text: result }], details: { truncation } };
}
```

**要点：**
- 对开头重要的内容使用 `truncateHead`（搜索结果、文件读取）
- 对结尾重要的内容使用 `truncateTail`（日志、命令输出）
- 输出被截断时始终告知 LLM 以及完整版本的位置
- 在工具描述中记录截断限制

用适当截断包装 `rg`（ripgrep）的完整示例请参见 [examples/extensions/truncated-tool.ts](../../examples/extensions/truncated-tool.ts)。

### 多个工具

一个扩展可以注册多个共享状态的工具：

```typescript
export default function (pi: ExtensionAPI) {
  let connection = null;

  pi.registerTool({ name: "db_connect", ... });
  pi.registerTool({ name: "db_query", ... });
  pi.registerTool({ name: "db_close", ... });

  pi.on("session_shutdown", async () => {
    connection?.close();
  });
}
```

<a id="tool-rendering"></a>
<a id="custom-rendering"></a>

### 自定义渲染

工具可以提供 `renderCall` 和 `renderResult` 用于自定义 TUI 显示。完整组件 API 请参见 [tui.md](tui.md)，工具行如何组合请参见 [tool-execution.ts](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/interactive/components/tool-execution.ts)。

默认情况下，工具输出包装在 `Box` 中，它处理来自 `outputPad` 设置的背景和水平内边距。工具渲染器也用于 HTML 导出。定义的 `renderCall` 或 `renderResult` 必须返回 `Component`。如果未定义槽位渲染器，`tool-execution.ts` 对该槽位使用回退渲染。

当工具应渲染自己的外壳而不是使用默认 `Box` 时，设置 `renderShell: "self"`。这对于需要完全控制边框或背景行为的工具很有用，例如在工具 settle 后必须保持视觉稳定的大预览。

```typescript
pi.registerTool({
  name: "my_tool",
  label: "My Tool",
  description: "Custom shell example",
  parameters: Type.Object({}),
  renderShell: "self",
  async execute() {
    return { content: [{ type: "text", text: "ok" }], details: undefined };
  },
  renderCall(args, theme, context) {
    return new Text(theme.fg("accent", "my custom shell"), 0, 0);
  },
});
```

`renderCall` 和 `renderResult` 各自接收 `context` 对象，包含：
- `args` - 当前工具调用参数
- `state` - 跨 `renderCall` 和 `renderResult` 共享的行本地状态
- `lastComponent` - 该槽位先前返回的组件（如果有）
- `invalidate()` - 请求重新渲染此工具行
- `toolCallId`、`cwd`、`executionStarted`、`argsComplete`、`isPartial`、`expanded`、`showImages`、`isError`
- `durationMs` - 从最终结果获取的执行耗时；运行中为 `undefined`
- `outputPad` - 来自 `outputPad` 设置的水平内边距；`renderShell: "self"` 的渲染器自行应用它
- `keyText()`、`keyHint()` - 格式化用户配置的键位绑定，参见[键位提示](#keybinding-hints)

使用 `context.state` 进行跨槽位共享状态。想要在渲染之间重用和修改同一组件时，将槽位本地缓存保留在返回的组件实例上。

#### renderCall

渲染工具调用或头部：

```typescript
import { Text } from "@earendil-works/pi-tui";

renderCall(args, theme, context) {
  const text = (context.lastComponent as Text | undefined) ?? new Text("", 0, 0);
  let content = theme.fg("toolTitle", theme.bold("my_tool "));
  content += theme.fg("muted", args.action);
  if (args.text) {
    content += " " + theme.fg("dim", `"${args.text}"`);
  }
  text.setText(content);
  return text;
}
```

#### renderResult

渲染工具结果或输出：

```typescript
renderResult(result, { expanded, isPartial }, theme, context) {
  if (isPartial) {
    return new Text(theme.fg("warning", "Processing..."), 0, 0);
  }

  if (result.details?.error) {
    return new Text(theme.fg("error", `Error: ${result.details.error}`), 0, 0);
  }

  let text = theme.fg("success", "✓ Done");
  if (expanded && result.details?.items) {
    for (const item of result.details.items) {
      text += "\n  " + theme.fg("dim", item);
    }
  }
  return new Text(text, 0, 0);
}
```

如果槽位有意没有可见内容，返回空的 `Component`，如空 `Container`。

<a id="keybinding-hints"></a>

#### 键位提示

使用渲染上下文中的 `keyHint()` 和 `keyText()` 显示尊重用户键位绑定配置的键位提示：

```typescript
renderResult(result, { expanded }, theme, context) {
  let text = theme.fg("success", "✓ Done");
  if (!expanded) {
    text += ` (${context.keyHint("app.tools.expand", "to expand")})`;
  }
  return new Text(text, 0, 0);
}
```

相同的函数在消息和条目渲染器中作为 `options.keyHint()`/`options.keyText()` 可用：

- `keyHint(keybinding, description)` - 格式化已配置的键位绑定 id（如 `"app.tools.expand"` 或 `"tui.select.confirm"`），后跟描述
- `keyText(keybinding)` - 返回键位绑定 id 的原始已配置按键文本，如果该 id 没有按键则返回 `""`

在渲染器中，请使用这些而不是从 `@earendil-works/pi-coding-agent` 导入 `keyHint()` 或 `keyText()`。扩展可能解析自己的包副本（例如从自己的 `node_modules`），该副本看不到 pi 的已配置键位绑定：`app.*` id 然后格式化为 `""`。`rawKeyHint(key, description)` 格式化字面按键字符串，导入是安全的。

使用带命名空间的键位绑定 id：
- Coding-agent id 使用 `app.*` 命名空间，例如 `app.tools.expand`、`app.editor.external`、`app.session.rename`
- 共享 TUI id 使用 `tui.*` 命名空间，例如 `tui.select.confirm`、`tui.select.cancel`、`tui.input.tab`

键位绑定 id 和默认值的穷尽列表请参见 [keybindings.md](keybindings.md)。`keybindings.json` 使用相同的命名空间 id。

自定义编辑器和 `ctx.ui.custom()` 组件接收注入参数 `keybindings: KeybindingsManager`。它们应直接使用该注入的管理器，而不是调用 `getKeybindings()` 或 `setKeybindings()`。

#### 最佳实践

- 使用 padding 为 `(0, 0)` 的 `Text`。默认 Box 处理内边距。
- 多行内容使用 `\n`。
- 处理 `isPartial` 以显示流式进度。
- 支持 `expanded` 按需显示细节。
- 保持默认视图紧凑。
- 在 `renderResult` 中读取 `context.args`，而不是将 args 复制到 `context.state`。
- `context.state` 仅用于必须在调用和结果槽位之间共享的数据。
- 当同一组件实例可原地更新时重用 `context.lastComponent`。
- 仅当默认带框外壳妨碍时使用 `renderShell: "self"`。在自外壳模式下，工具负责自己的边框、内边距和背景。

#### 回退

如果槽位渲染器未定义或抛出异常：
- `renderCall`：显示工具名
- `renderResult`：显示 `content` 中的原始文本

<a id="dynamic-tool-loading"></a>

### 动态工具加载

扩展可以注册许多工具，同时只保持少量初始工具活动。工具可以在执行期间通过 `pi.setActiveTools()` 更改活动集。Pi 将初始提示词和工具配置存储在对话记录的第一条系统消息中，然后在下一次模型请求之前追加工具和提示词增量。无法表示转换的模型提供方接收完整对话记录检查点，这可能使缓存前缀失效。

生命周期是：

1. 用 `pi.registerTool()` 注册每个工具，使其出现在 `pi.getAllTools()` 中。可搜索工具设置 `defaultActive: false` 使其初始不活动。
2. 保持加载器工具（如 `search_tools`）活动。
3. 在加载器执行期间，以所需活动工具名调用 `pi.setActiveTools()`。名称必须已注册；未知和 `hidden` 名称被忽略。

Pi 还自带内置 `tool_search` 工具。使用 `exposure: "deferred"` 注册工具以使其可被找到，而不是编写自己的加载器；参见[工具暴露](#tool-exposure)。

#### 搜索工具示例

以下扩展注册两个不活动的可搜索工具，并保持 `search_tools` 活动作为它们的加载器。示例使用简单的关键词匹配，但搜索实现可以使用 BM25、嵌入、远程目录或项目特定路由。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

const SEARCHABLE_TOOL_NAMES = new Set(["lookup_weather", "search_issues"]);

export default function (pi: ExtensionAPI) {
  pi.registerTool({
    name: "lookup_weather",
    label: "Lookup Weather",
    defaultActive: false,
    description: "Look up the current weather for a city",
    parameters: Type.Object({ city: Type.String() }),
    async execute(_toolCallId, params) {
      return {
        content: [{ type: "text", text: `Weather for ${params.city}: sunny` }],
        details: {},
      };
    },
  });

  pi.registerTool({
    name: "search_issues",
    label: "Search Issues",
    defaultActive: false,
    description: "Search project issues by keyword",
    parameters: Type.Object({ query: Type.String() }),
    async execute(_toolCallId, params) {
      return {
        content: [{ type: "text", text: `No open issues matching ${params.query}` }],
        details: {},
      };
    },
  });

  pi.registerTool({
    name: "search_tools",
    label: "Search Tools",
    description: "Search for and enable tools relevant to a task",
    promptSnippet: "Search for additional tools when the active tools cannot perform the task",
    promptGuidelines: [
      "Use search_tools when a task requires a capability that is not currently available.",
    ],
    parameters: Type.Object({
      query: Type.String({ description: "Capability or task to search for" }),
      limit: Type.Optional(Type.Integer({ minimum: 1, maximum: 10 })),
    }),
    async execute(_toolCallId, params) {
      const terms = params.query.toLowerCase().split(/[^a-z0-9]+/).filter(Boolean);
      const matches = pi.getAllTools()
        .filter((tool) => SEARCHABLE_TOOL_NAMES.has(tool.name))
        .map((tool) => ({
          tool,
          score: terms.reduce(
            (score, term) =>
              score + (`${tool.name} ${tool.description}`.toLowerCase().includes(term) ? 1 : 0),
            0,
          ),
        }))
        .filter((match) => match.score > 0)
        .sort((a, b) => b.score - a.score)
        .slice(0, params.limit ?? 3)
        .map((match) => match.tool.name);

      if (matches.length === 0) {
        return {
          content: [{ type: "text", text: `No tools found for: ${params.query}` }],
          details: { matches: [] as string[], added: [] as string[] },
        };
      }

      const active = pi.getActiveTools();
      const added = matches.filter((name) => !active.includes(name));
      pi.setActiveTools([...new Set([...active, ...added])]);

      return {
        content: [{
          type: "text",
          text: added.length > 0
            ? `Loaded tools: ${added.join(", ")}`
            : `Matching tools already active: ${matches.join(", ")}`,
        }],
        details: { matches, added },
      };
    },
  });
}
```

当 `search_tools` 添加匹配时，模型在下一次请求中立即收到完整更新后的工具列表。

<a id="tool-exposure"></a>

### 工具暴露

`exposure` 控制模型如何到达工具。"可调用" 指可通过 `ctx.executeTool()`（`ctx.tools`）从其他工具调用，就像 `codemode` 工具的脚本那样：

- `direct`（默认）：活动时声明给模型，活动时可调用。
- `model-only`：活动时声明给模型，永不可调用。用于编排其他工具或询问用户的工具。
- `codemode`：注册后始终可调用，并列在 `codemode` 提示词段落中。除非显式激活，不声明给模型。
- `deferred`：类似 `codemode`，但 `codemode` 段落只列出其命名空间；`tool_search` 可以找到并激活它。
- `hidden`：已注册但不可达。用 `exposure: "hidden"` 重新注册工具以撤回它，因为工具无法注销。

`namespace: { name, aliases, description, instructions }` 将相关工具分组，就像 MCP 服务器那样。Codemode 用一行列出命名空间及其 `description`。`instructions` 保存更长的使用指南；它不被列出，codemode 脚本通过 `api(name)`（当简短时）和 `describeNamespace(name)` 看到它。`aliases` 是脚本可用于查找命名空间的其他名称，例如 `mcp__docs` 的服务器名 `docs`；名称和作为脚本标识符的相同名称（`my-docs`、`my_docs`）同样匹配。

注册 `direct` 或 `model-only` 工具会激活它，除非设置 `defaultActive: false`；其他暴露方式在注册时不激活。活动集（`pi.getActiveTools()`、`pi.setActiveTools()`）是声明给模型的工具集合，除了 `prepareLoadout` 隐藏其声明的活动工具。`pi.getAllTools()` 报告每个工具的 `exposure`、`namespace`、`annotations` 和 `reachesTools`。

`annotations` 是关于工具行为的提示，具有 MCP 工具注解的含义：`readOnlyHint`、`destructiveHint`、`idempotentHint` 和 `openWorldHint`。MCP 工具携带其服务器声明的提示。缺失的提示采用 MCP 默认值：工具不是只读的，且可能具有破坏性并触及开放世界。提示未经验证，但权限扩展可以用它们决定确认哪些调用。这会确认 Codex 请求批准的调用：

```typescript
pi.on("tool_call", async (event, ctx) => {
  const hints = pi.getAllTools().find((tool) => tool.name === event.toolName)?.annotations;
  const needsApproval =
    hints?.destructiveHint === true ||
    (!hints?.readOnlyHint && ((hints?.destructiveHint ?? true) || (hints?.openWorldHint ?? true)));
  if (needsApproval && !(await ctx.ui.confirm("Allow tool call?", event.toolName))) {
    return { block: true, reason: `${event.toolName} was not approved` };
  }
});
```

编排其他工具的工具可以在活动时通过 `prepareLoadout(loadout)` 调整模型看到的内容。它在活动工具更改时运行，接收已声明工具、可调用工具以及每个已注册工具及其暴露方式、命名空间和提示词指南。它返回已声明工具（包括自身）的替换 `descriptions` 和 `hiddenDeclarations`：请求中省略其声明但仍保持活动和可调用的活动工具。活动期间，`directCallError(name, loadout)` 给出模型调用该轮次没有的工具时的错误文本，而不是 `Tool <name> not found`，例如告知只在脚本中可达的工具应如何调用（对一无所知的工具返回 undefined）；它在调用时以当时的 loadout 调用。在轮次中激活的工具（由顺序批次中的 `tool_search` 激活）在 `loadout.declared` 中但该轮次仍缺失，因此对已声明工具返回 undefined。默认系统提示词在工具列表和规则中省略隐藏工具，并在文件读取器隐藏时技能提示不命名工具，因此编排工具应自行呈现它们的指南。`codemode` 仅使用这些钩子、`exposure`、`reachesTools` 和 `ctx.executeTool()`，因此另一个工具可以在不同名称下实现相同行为。

到达其他工具的工具通过 `reachesTools(input)` 声明一次调用可到达哪些工具：`"all"`，或输入中可能命名它们的词，其中一个词指代每个名称包含它的工具或命名空间。`tool_search` 返回 `"all"`。较晚注册工具的扩展在其 `tool_call` 处理器中使用它，以在调用运行前完成注册所需的工具，就像 MCP 扩展为仍在连接的服务器所做的那样。自身等待[待定命名空间](#piregisterpendingnamespacenamespace-ready--pigetpendingnamespaces)的工具返回 `[]`，如 `codemode` 那样：其脚本的调用等待所需工具。MCP 扩展也仅当该名称的工具声明 `reachesTools` 时，才为 MCP 工具激活 `codemode` 或 `tool_search`。

<a id="calling-other-tools"></a>

### 调用其他工具

工具可以通过 `ctx.executeTool(name, args, { signal, onUpdate })` 运行其他工具。`ctx.tools` 列出它可以调用的工具。调用从不因工具失败而 reject：未知工具、校验错误、被阻止的调用和抛出的错误都作为 `isError: true` 的结果返回。

嵌套调用像模型发出的调用一样经过参数校验和 `tool_call`、`tool_result` 处理器，并发出 `tool_execution_start`、`tool_execution_update` 和 `tool_execution_end`。所有这些事件携带 `parentToolCallId`，其 `toolCallId` 由 Pi 分配为 `<parent id>/<n>`。这些 ID 不出现在对话记录中的工具调用或工具结果中。

嵌套调用不添加对话记录条目：其结果只到达调用工具，调用工具自行报告它们（例如通过 `onUpdate` 和 `details`）。会话在调用工具的结果消息上以 `nestedCalls` 保留有界记录（名称、参数、状态、时长、错误；从不保存结果）。它用于压缩文件列表并在 HTML 导出中显示。每次调用超过 8 KiB 或每个工具结果超过 32 KiB 的参数被省略，最多保留 256 次调用，`complete: false` 标记丢失了任何内容的记录。

嵌套结果的 `usage` 在每个深度都加到调用工具结果的 `usage`，因此工具只报告自己的用量，而不是它调用的工具的用量。

<a id="mcp-servers"></a>

## MCP 服务器

`pi.registerMcpServer(name, config)` 为当前会话添加 MCP 服务器。`config` 具有 [`mcp.json`](mcp.md) 中 `mcpServers` 条目的形状：stdio 服务器用 `command`、`args`、`env` 和 `cwd`，HTTP 服务器用 `url`、`headers` 和 `oauth`，另外还有 `exposure`、`toolExposure`、`description`、`enabled` 和 `timeout`。

```typescript
pi.registerMcpServer("jira", { url: "https://mcp.example.com/jira", exposure: "codemode" });
pi.unregisterMcpServer("jira");
```

在扩展加载期间注册的服务器在会话启动时与 `mcp.json` 服务器一起连接；之后注册的服务器立即连接，`pi.unregisterMcpServer()` 关闭连接并使服务器工具不可达。注册不保存：每次加载时重新注册，例如基于扩展自己的设置。`mcp.json` 中同名的服务器优先，`/mcp` 显示覆盖。再次注册相同名称会替换扩展先前的注册；另一个扩展注册的名称、无效名称和无效配置会抛出异常。

内置 MCP 支持连接已注册的服务器。当没有扩展这样做（因为另一个扩展替换了它，参见 [MCP](mcp.md#replace-the-built-in-mcp-support)），每次注册被报告为扩展错误。其他 MCP 扩展也可以连接已注册的服务器：在 `session_start` 用 `pi.getMcpServers()` 读取它们，并处理后续更改的 `mcp_servers_change` 事件。

<a id="interact-with-the-user"></a>
<a id="custom-ui"></a>

## 自定义 UI

扩展可以通过 `ctx.ui` 方法与用户交互，并自定义消息/工具的渲染方式。

自定义组件、焦点、覆盖层、主题和渲染性能请参见[终端 UI](tui.md)。其中列出的示例展示选择列表、设置开关、可取消加载器、页脚和部件。

<a id="dialogs"></a>

### 对话框

```typescript
// Select from options
const choice = await ctx.ui.select("Pick one:", ["A", "B", "C"]);

// Confirm dialog
const ok = await ctx.ui.confirm("Delete?", "This cannot be undone");

// Text input
const name = await ctx.ui.input("Name:", "placeholder");

// Multi-line editor
const text = await ctx.ui.editor("Edit:", "prefilled text");

// Notification (non-blocking)
ctx.ui.notify("Done!", "info");  // "info" | "warning" | "error"
```

#### 带倒计时的定时对话框

对话框支持 `timeout` 选项，以实时倒计时显示自动关闭：

```typescript
// Dialog shows "Title (5s)" → "Title (4s)" → ... → auto-dismisses at 0
const confirmed = await ctx.ui.confirm(
  "Timed Confirmation",
  "This dialog will auto-cancel in 5 seconds. Confirm?",
  { timeout: 5000 }
);

if (confirmed) {
  // User confirmed
} else {
  // User cancelled or timed out
}
```

**超时时的返回值：**
- `select()` 返回 `undefined`
- `confirm()` 返回 `false`
- `input()` 返回 `undefined`

#### 使用 AbortSignal 手动关闭

要获得更多控制（例如区分超时与用户取消），使用 `AbortSignal`：

```typescript
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 5000);

const confirmed = await ctx.ui.confirm(
  "Timed Confirmation",
  "This dialog will auto-cancel in 5 seconds. Confirm?",
  { signal: controller.signal }
);

clearTimeout(timeoutId);

if (confirmed) {
  // User confirmed
} else if (controller.signal.aborted) {
  // Dialog timed out
} else {
  // User cancelled (pressed Escape or selected "No")
}
```

完整示例请参见 [examples/extensions/timed-confirm.ts](../../examples/extensions/timed-confirm.ts)。

#### 程序状态类型

对话框等待期间，支持[程序状态](terminal-setup.md#program-status)的终端将 pi 显示为阻塞，消息为标题的第一行。`confirm()` 报告 `"permission"`，`select()` 和 `input()` 报告 `"question"`。当对话框请求其他内容时（例如批准操作的 select）传递 `blockedKind`：

```typescript
const choice = await ctx.ui.select("Deploy to production?", ["Deploy", "Deploy and tag", "Cancel"], {
  blockedKind: "permission", // "permission" | "question" | "auth"
});
```

### 部件、状态和页脚

```typescript
// Status in footer (persistent until cleared)
ctx.ui.setStatus("my-ext", "Processing...");
ctx.ui.setStatus("my-ext", undefined);  // Clear

// Working loader (shown during streaming)
ctx.ui.setWorkingMessage("Thinking deeply...");
ctx.ui.setWorkingMessage();  // Restore default
ctx.ui.setWorkingVisible(false);  // Hide the built-in working loader row entirely
ctx.ui.setWorkingVisible(true);   // Show the built-in working loader row

// Working indicator (shown during streaming)
ctx.ui.setWorkingIndicator({ frames: [ctx.ui.theme.fg("accent", "●")] });  // Static dot
ctx.ui.setWorkingIndicator({
  frames: [
    ctx.ui.theme.fg("dim", "·"),
    ctx.ui.theme.fg("muted", "•"),
    ctx.ui.theme.fg("accent", "●"),
    ctx.ui.theme.fg("muted", "•"),
  ],
  intervalMs: 120,
});
ctx.ui.setWorkingIndicator({ frames: [] });  // Hide indicator
ctx.ui.setWorkingIndicator();  // Restore default spinner

// Widget above editor (default)
ctx.ui.setWidget("my-widget", ["Line 1", "Line 2"]);
// Widget below editor
ctx.ui.setWidget("my-widget", ["Line 1", "Line 2"], { placement: "belowEditor" });
ctx.ui.setWidget("my-widget", (tui, theme) => new Text(theme.fg("accent", "Custom"), 0, 0));
ctx.ui.setWidget("my-widget", undefined);  // Clear

// Custom footer (replaces built-in footer entirely)
// footerData provides the git branch and extension statuses from setStatus()
ctx.ui.setFooter((tui, theme, footerData) => ({
  render(width) { return [theme.fg("dim", "Custom footer")]; },
  invalidate() {},
}));
ctx.ui.setFooter(undefined);  // Restore built-in footer

// Custom header shown at startup above the chat
ctx.ui.setHeader((tui, theme) => new Text(theme.fg("accent", "my-project"), 0, 0));
ctx.ui.setHeader(undefined);  // Restore built-in header

// Label shown for hidden thinking blocks
ctx.ui.setHiddenThinkingLabel("Reasoning...");
ctx.ui.setHiddenThinkingLabel();  // Restore default

// Raw terminal input (interactive mode only); return { consume: true } to swallow it
const unsubscribe = ctx.ui.onTerminalInput((data) => undefined);

// Terminal title
ctx.ui.setTitle("pi - my-project");

// Editor text
ctx.ui.setEditorText("Prefill text");
const current = ctx.ui.getEditorText();

// Paste into editor (triggers paste handling, including collapse for large content)
ctx.ui.pasteToEditor("pasted content");

// Stack custom autocomplete behavior on top of the built-in provider
ctx.ui.addAutocompleteProvider((current) => ({
  triggerCharacters: ["#"],
  async getSuggestions(lines, line, col, options) {
    const beforeCursor = (lines[line] ?? "").slice(0, col);
    const match = beforeCursor.match(/(?:^|[ \t])#([^\s#]*)$/);
    if (!match) {
      return current.getSuggestions(lines, line, col, options);
    }

    return {
      prefix: `#${match[1] ?? ""}`,
      items: [{ value: "#2983", label: "#2983", description: "Extension API for autocomplete" }],
    };
  },
  applyCompletion(lines, line, col, item, prefix) {
    return current.applyCompletion(lines, line, col, item, prefix);
  },
  shouldTriggerFileCompletion(lines, line, col) {
    return current.shouldTriggerFileCompletion?.(lines, line, col) ?? true;
  },
}));

// Tool output expansion
const wasExpanded = ctx.ui.getToolsExpanded();
ctx.ui.setToolsExpanded(true);
ctx.ui.setToolsExpanded(wasExpanded);

// Custom editor (vim mode, emacs mode, etc.)
ctx.ui.setEditorComponent((tui, theme, keybindings) => new VimEditor(tui, theme, keybindings));
const currentEditor = ctx.ui.getEditorComponent();
ctx.ui.setEditorComponent((tui, theme, keybindings) =>
  new WrappedEditor(tui, theme, keybindings, currentEditor?.(tui, theme, keybindings))
);
ctx.ui.setEditorComponent(undefined);  // Restore default editor

// Theme management (see themes.md for creating themes)
const themes = ctx.ui.getAllThemes();  // [{ name: "dark", path: "/..." | undefined }, ...]
const lightTheme = ctx.ui.getTheme("light");  // Load without switching
const result = ctx.ui.setTheme("light");  // Switch by name
if (!result.success) {
  ctx.ui.notify(`Failed: ${result.error}`, "error");
}
ctx.ui.setTheme(lightTheme!);  // Or switch by Theme object
ctx.ui.theme.fg("accent", "styled text");  // Access current theme
```

自定义工作指示帧按原样渲染。如果需要颜色，自行将颜色添加到帧字符串中，例如使用 `ctx.ui.theme.fg(...)`。

### 自动补全提供方

使用 `ctx.ui.addAutocompleteProvider()` 将自定义自动补全逻辑叠加在内置斜杠命令和路径提供方之上。为自定义自然触发器（如 `$`）设置 `triggerCharacters`。

典型模式：

- 检查光标前的文本
- 当扩展特定语法匹配时返回你自己的建议
- 否则委托给 `current.getSuggestions(...)`
- 委托 `applyCompletion(...)`，除非需要自定义插入行为

条目的可选 `trigger` 命名其 `value` 中仅用于打开补全的前导字符。应用条目时编辑器从文本中移除它们，并在光标停留在插入的 token 中时将它们放回传递给 `getSuggestions`、`applyCompletion` 和 `shouldTriggerFileCompletion` 的 `lines` 中，因此你的提供方看到它补全的文本并可在那里继续。`applyCompletion` 必须只替换光标前的 `prefix` 并保留行其余部分；编辑器依赖这一点将结果映射回其文本。内置 `@` 文件条目设置 `trigger: "@"`：提示词得到 `src/main.ts`，接受目录后搜索继续在其内部进行。没有 `trigger` 的条目按原样插入。更改条目的包装器应保留 `trigger`（`{ ...item, label }`）；重建不带它的条目会插入 `@`。

```typescript
pi.on("session_start", (_event, ctx) => {
  ctx.ui.addAutocompleteProvider((current) => ({
    triggerCharacters: ["#"],
    async getSuggestions(lines, cursorLine, cursorCol, options) {
      const line = lines[cursorLine] ?? "";
      const beforeCursor = line.slice(0, cursorCol);
      const match = beforeCursor.match(/(?:^|[ \t])#([^\s#]*)$/);
      if (!match) {
        return current.getSuggestions(lines, cursorLine, cursorCol, options);
      }

      return {
        prefix: `#${match[1] ?? ""}`,
        items: [
          { value: "#2983", label: "#2983", description: "Extension API for registering custom @ autocomplete providers" },
          { value: "#2753", label: "#2753", description: "Reload stale resource settings" },
        ],
      };
    },

    applyCompletion(lines, cursorLine, cursorCol, item, prefix) {
      return current.applyCompletion(lines, cursorLine, cursorCol, item, prefix);
    },

    shouldTriggerFileCompletion(lines, cursorLine, cursorCol) {
      return current.shouldTriggerFileCompletion?.(lines, cursorLine, cursorCol) ?? true;
    },
  }));
});
```

完整示例请参见 [github-issue-autocomplete.ts](../../examples/extensions/github-issue-autocomplete.ts)，它用 `gh issue list` 预加载最新未关闭的 GitHub issue 并在本地过滤以实现快速 `#...` 补全。它需要 GitHub CLI（`gh`）和 GitHub 仓库检出。

### 自定义组件

对于复杂 UI，使用 `ctx.ui.custom()`。这会临时用你的组件替换编辑器，直到调用 `done()`：

```typescript
import { truncateToWidth } from "@earendil-works/pi-tui";

const result = await ctx.ui.custom<boolean>((tui, theme, keybindings, done) => ({
  render(width: number): string[] {
    return [truncateToWidth(theme.fg("accent", "Press Enter to confirm, Escape to cancel"), width)];
  },
  handleInput(data: string): void {
    if (keybindings.matches(data, "tui.select.confirm")) done(true);
    else if (keybindings.matches(data, "tui.select.cancel")) done(false);
  },
  invalidate() {},
}));

if (result) {
  // User pressed Enter
}
```

回调接收：
- `tui` - TUI 实例（用于屏幕尺寸、焦点管理）
- `theme` - 用于样式的当前主题
- `keybindings` - 应用键位绑定管理器（用于检查快捷键）
- `done(value)` - 调用以关闭组件并返回值

工厂也可以返回组件的 `Promise`。带缓存渲染的完整自定义屏幕请参见[终端 UI](tui.md#build-a-minimal-custom-screen)。

#### 覆盖模式（实验性）

传递 `{ overlay: true }` 将组件渲染为现有内容之上的浮动模态框，而不清除屏幕：

```typescript
const result = await ctx.ui.custom<string | null>(
  (tui, theme, keybindings, done) => new MyOverlayComponent({ onClose: done }),
  { overlay: true }
);
```

对于高级定位（锚点、边距、百分比、响应式可见性），传递 `overlayOptions`。使用 `onHandle` 以编程方式控制焦点或可见性：

```typescript
const result = await ctx.ui.custom<string | null>(
  (tui, theme, keybindings, done) => new MyOverlayComponent({ onClose: done }),
  {
    overlay: true,
    overlayOptions: { anchor: "top-right", width: "50%", margin: 2 },
    onHandle: (handle) => {
      handle.focus(); // focus this overlay and bring it to the visual front
      // handle.unfocus({ target: editorComponent }); // release input to a specific component
      // handle.setHidden(true/false); // toggle visibility
      // handle.isHidden(), handle.isFocused(), handle.getBounds()
    }
  }
);
```

`overlayOptions` 也可以是函数，为动态定位重新求值。用 `done()` 结束交互；不要对由 `ctx.ui.custom()` 创建的覆盖层调用 `handle.hide()`。

聚焦的可见覆盖层可以在临时非覆盖自定义 UI 关闭后重新占用输入。如果你有意让另一个组件在覆盖层保持可见时保留输入，调用 `handle.unfocus({ target })`。传递 `{ target: null }` 释放覆盖层而不再聚焦其他组件。

完整 API 请参见 [`OverlayOptions` 和 `OverlayHandle`](https://github.com/earendil-works/pi/blob/main/packages/tui/src/tui.ts)，示例请参见 [overlay-qa-tests.ts](../../examples/extensions/overlay-qa-tests.ts)。

### 自定义编辑器

用自定义实现替换主输入编辑器（vim 模式、emacs 模式等）：

```typescript
import { CustomEditor, type ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { matchesKey } from "@earendil-works/pi-tui";

class VimEditor extends CustomEditor {
  private mode: "normal" | "insert" = "insert";

  handleInput(data: string): void {
    if (matchesKey(data, "escape") && this.mode === "insert") {
      this.mode = "normal";
      return;
    }
    if (this.mode === "normal" && data === "i") {
      this.mode = "insert";
      return;
    }
    super.handleInput(data);  // App keybindings + text editing
  }
}

export default function (pi: ExtensionAPI) {
  pi.on("session_start", (_event, ctx) => {
    ctx.ui.setEditorComponent((tui, theme, keybindings) =>
      new VimEditor(tui, theme, keybindings)
    );
  });
}
```

**要点：**
- 扩展 `CustomEditor`（不是基类 `Editor`）以获得应用键位绑定（escape 中止、ctrl+d、模型切换）
- 对你未处理的按键调用 `super.handleInput(data)`
- 自定义编辑器默认保留独立的工作行。传递 `{ embedWorkingStatus: true }` 作为`CustomEditor` 构造函数的第四个参数以改用内置编辑器边框加载指示器。
- 工厂从应用接收 `tui`、`theme` 和 `keybindings`
- 在 `setEditorComponent()` 之前使用 `ctx.ui.getEditorComponent()` 包装先前配置的自定义编辑器
- 传递 `undefined` 恢复默认：`ctx.ui.setEditorComponent(undefined)`

要与已经替换编辑器的另一个扩展组合，在设置你的工厂之前捕获先前的工厂：

```typescript
const previous = ctx.ui.getEditorComponent();
ctx.ui.setEditorComponent((tui, theme, keybindings) =>
  new MyEditor(tui, theme, keybindings, { base: previous?.(tui, theme, keybindings) })
);
```

带模式指示器的完整示例请参见 [modal-editor.ts](../../examples/extensions/modal-editor.ts)。

### 消息和条目渲染

为具有你的 `customType` 的消息注册自定义渲染器。对应该参与 LLM 上下文的内容使用消息渲染器：

```typescript
import { Text } from "@earendil-works/pi-tui";

pi.registerMessageRenderer("my-extension", (message, options, theme) => {
  const { expanded, outputPad } = options;
  let text = theme.fg("accent", `[${message.customType}] `);
  text += message.content;

  if (expanded && message.details) {
    text += "\n" + theme.fg("dim", JSON.stringify(message.details, null, 2));
  } else if (message.details) {
    text += ` (${options.keyHint("app.tools.expand", "to expand")})`;
  }

  return new Text(text, outputPad, 0);
});
```

消息通过 `pi.sendMessage()` 发送：

```typescript
pi.sendMessage({
  customType: "my-extension",  // Matches registerMessageRenderer
  content: "Status update",
  display: true,               // Show in TUI
  details: { ... },            // Available in renderer
});
```

对于不应发送给 LLM 的仅 TUI 内容，改为渲染自定义条目：

```typescript
pi.registerEntryRenderer("my-card", (entry, options, theme) => {
  return new Text(theme.fg("accent", JSON.stringify(entry.data)));
});

pi.appendEntry("my-card", { status: "done" });
```

### 主题颜色

所有渲染函数接收 `theme` 对象。创建自定义主题和完整调色板请参见 [themes.md](themes.md)。

```typescript
// Foreground colors
theme.fg("toolTitle", text)   // Tool names
theme.fg("accent", text)      // Highlights
theme.fg("success", text)     // Success (green)
theme.fg("error", text)       // Errors (red)
theme.fg("warning", text)     // Warnings (yellow)
theme.fg("muted", text)       // Secondary text
theme.fg("dim", text)         // Tertiary text

// Text styles
theme.bold(text)
theme.italic(text)
theme.underline(text)
theme.strikethrough(text)

// Combined foreground, background, and attributes
theme.style(text, { fg: "success", bg: "toolSuccessBg", bold: true })
```

`theme.colors` 暴露具体颜色，`theme.appearance` 为 `"dark"` 或 `"light"`。参见[正确应用主题](tui.md#apply-themes-correctly)。

自定义工具渲染器中的语法高亮：

```typescript
import { highlightCode, getLanguageFromPath } from "@earendil-works/pi-coding-agent";

// Highlight code with an explicit language; returns one string per line
const lines = highlightCode("const x = 1;", "typescript");

// Auto-detect language from file path
const lang = getLanguageFromPath("/path/to/file.rs");  // "rust", or undefined
const highlighted = highlightCode(code, lang);
```

<a id="handle-errors-and-shutdown"></a>
<a id="error-handling"></a>

## 错误处理

- 扩展错误被记录，智能体继续
- `tool_call` 错误阻止工具（故障安全）
- `user_bash` 错误阻止命令，而不是落到本地执行
- 工具 `execute` 错误通过抛出异常或返回 `isError: true` 发出信号；抛出的异常被捕获，作为错误结果报告给 LLM，执行继续

<a id="ui-and-modes"></a>
<a id="account-for-each-mode"></a>
<a id="mode-behavior"></a>

## 模式行为

| 模式 | `ctx.mode` | `ctx.hasUI` | 说明 |
|------|------------|-------------|-------|
| 交互模式 | `"tui"` | `true` | 带终端渲染的完整 TUI |
| RPC（`--mode rpc`） | `"rpc"` | `true` | 通过 JSON 协议进行对话框和通知；`custom()` 返回 `undefined`，组件工厂被忽略。参见 [RPC 扩展 UI](rpc-extension-ui.md) |
| JSON（`--mode json`） | `"json"` | `false` | 事件流到 stdout；UI 方法为空操作 |
| Print（`-p`） | `"print"` | `false` | 扩展运行但不能提示 |

在 TUI 特定特性（`custom()`、组件工厂、终端输入）之前使用 `ctx.mode === "tui"`。在 TUI 和 RPC 模式下都可用的对话框和通知方法之前使用 `ctx.hasUI`。

<a id="use-examples-as-the-implementation-reference"></a>
<a id="examples-reference"></a>

## 示例参考

所有示例位于 [examples/extensions/](../../examples/extensions/)。

| 示例 | 描述 | 关键 API |
|---------|-------------|----------|
| **工具** |||
| `hello.ts` | 最小工具注册 | `registerTool` |
| `question.ts` | 带用户交互的工具 | `registerTool`, `ui.custom`, `renderResult` |
| `questionnaire.ts` | 多步骤向导工具 | `registerTool`, `ui.custom` |
| `todo.ts` | 在 `details` 中带有分支感知状态的有状态工具 | `registerTool`, `renderResult`, `registerCommand`, `on("session_start")`, `on("session_tree")` |
| `dynamic-tools.ts` | 在启动后和命令期间注册工具 | `registerTool`, `session_start`, `registerCommand` |
| `structured-output.ts` | 带 `terminate: true` 的最终结构化输出工具 | `registerTool`, terminating tool results |
| `truncated-tool.ts` | 输出截断示例 | `registerTool`, `truncateHead` |
| `tic-tac-toe.ts` | 必须顺序运行的工具 | `registerTool`, `executionMode: "sequential"`, `ui.custom` |
| `tool-override.ts` | 覆盖内置 read 工具 | `registerTool` (same name as built-in) |
| `built-in-tool-renderer.ts` | 内置工具的自定义渲染 | `create*ToolDefinition`, `renderCall`, `renderResult`, `renderShell` |
| `minimal-mode.ts` | 内置工具的折叠显示 | Built-in tool overrides, `renderResult` |
| **命令** |||
| `pirate.ts` | 逐轮修改系统提示词 | `registerCommand`, `before_agent_start` |
| `summarize.ts` | 对话摘要命令 | `registerCommand`, `ui.custom` |
| `handoff.ts` | 跨模型提供方的模型交接 | `registerCommand`, `ui.editor`, `ui.custom` |
| `qna.ts` | 带自定义 UI 的问答 | `registerCommand`, `ui.custom`, `setEditorText` |
| `send-user-message.ts` | 注入用户消息 | `registerCommand`, `sendUserMessage` |
| `reload-runtime.ts` | 重载命令和 LLM 工具交接 | `registerCommand`, `ctx.reload()`, `on("agent_settled")`, `sendUserMessage` |
| `shutdown-command.ts` | 优雅关闭命令 | `registerCommand`, `shutdown()` |
| **事件与门控** |||
| `permission-gate.ts` | 阻止危险命令 | `on("tool_call")`, `ui.select` |
| `project-trust.ts` | 从用户/全局或 CLI 扩展决定或推迟项目信任 | `on("project_trust")`, trust UI, required trust result |
| `protected-paths.ts` | 阻止写入特定路径 | `on("tool_call")` |
| `confirm-destructive.ts` | 确认会话更改 | `on("session_before_switch")`, `on("session_before_fork")` |
| `dirty-repo-guard.ts` | 在 git 仓库有未提交更改时警告 | `on("session_before_*")`, `exec` |
| `input-transform.ts` | 转换用户输入 | `on("input")` |
| `input-transform-streaming.ts` | 感知流式传输的输入转换 | `on("input")`, `streamingBehavior` |
| `model-status.ts` | 响应模型更改 | `on("model_select")`, `setStatus` |
| `provider-payload.ts` | 检查载荷和模型提供方响应头 | `on("before_provider_request")`, `on("after_provider_response")` |
| `debug-provider.ts` | 查看原始模型提供方流事件 | `on("provider_stream_event")`, `appendEntry`, `registerEntryRenderer` |
| `system-prompt-header.ts` | 显示系统提示词信息 | `on("agent_start")`, `getSystemPrompt` |
| `claude-rules.ts` | 从文件加载规则 | `on("session_start")`, `on("before_agent_start")` |
| `prompt-customizer.ts` | 使用 `systemPromptOptions` 添加上下文感知的工具指南 | `on("before_agent_start")`, `BuildSystemPromptOptions` |
| `file-trigger.ts` | 文件监视器触发消息 | `sendMessage` |
| **压缩与会话** |||
| `custom-compaction.ts` | 自定义压缩摘要 | `on("session_before_compact")` |
| `trigger-compact.ts` | 手动触发压缩 | `compact()` |
| `git-checkpoint.ts` | 轮次时 git stash | `on("turn_start")`, `on("tool_result")`, `on("agent_settled")`, `on("session_before_fork")`, `exec` |
| `git-merge-and-resolve.ts` | 获取、合并并解决冲突 | `on("agent_end")`, `exec`, `sendUserMessage` |
| `auto-commit-on-exit.ts` | 关闭时提交 | `on("session_shutdown")`, `exec` |
| **UI 组件** |||
| `status-line.ts` | 页脚状态指示器 | `setStatus`, session events |
| `working-indicator.ts` | 自定义流式工作指示器 | `setWorkingIndicator`, `registerCommand` |
| `github-issue-autocomplete.ts` | 通过从 `gh issue list` 预加载最近未关闭 issue，在内置自动补全之上添加 `#1234` issue 补全 | `addAutocompleteProvider`, `on("session_start")`, `exec` |
| `custom-footer.ts` | 完全替换页脚 | `registerCommand`, `setFooter` |
| `custom-header.ts` | 替换启动头部 | `on("session_start")`, `setHeader` |
| `modal-editor.ts` | Vim 风格模态编辑器 | `setEditorComponent`, `CustomEditor` |
| `rainbow-editor.ts` | 自定义编辑器样式 | `setEditorComponent` |
| `widget-placement.ts` | 编辑器上方/下方的部件 | `setWidget` |
| `overlay-test.ts` | 覆盖层组件 | `ui.custom` with overlay options |
| `overlay-qa-tests.ts` | 全面的覆盖层测试 | `ui.custom`, all overlay options |
| `notify.ts` | 智能体完成时的原生终端通知 | `on("agent_settled")` |
| `titlebar-spinner.ts` | 工作时终端标题中的旋转指示器 | `setTitle` |
| `hidden-thinking-label.ts` | 隐藏思考块的标签 | `setHiddenThinkingLabel` |
| `border-status-editor.ts` | 编辑器边框中的状态 | `setEditorComponent`, `CustomEditor` |
| `rpc-demo.ts` | 每个 RPC 支持的 UI 方法 | `ui.*` in RPC mode |
| `timed-confirm.ts` | 带超时的对话框 | `ui.confirm` with timeout/signal |
| `mac-system-theme.ts` | 自动切换主题 | `setTheme`, `exec` |
| **复杂扩展** |||
| `plan-mode/` | 完整计划模式实现 | All event types, `registerCommand`, `registerShortcut`, `registerFlag`, `setStatus`, `setWidget`, `sendMessage`, `setActiveTools` |
| `preset.ts` | 可保存的预设（模型、工具、思考） | `registerCommand`, `registerShortcut`, `registerFlag`, `setModel`, `setActiveTools`, `setThinkingLevel`, `appendEntry` |
| `tools.ts` | 开关工具的 UI | `registerCommand`, `setActiveTools`, `SettingsList`, session events |
| **远程与沙箱** |||
| `ssh.ts` | SSH 远程执行 | `registerFlag`, `on("user_bash")`, `on("before_agent_start")`, tool operations |
| `interactive-shell.ts` | 持久 shell 会话 | `on("user_bash")` |
| `gondolin/` | 将内置工具和 `!` 命令路由到 Gondolin micro-VM | Tool operations, built-in tool overrides, `on("user_bash")` |
| `subagent/` | 生成子智能体 | `registerTool`, `exec` |
| **游戏** |||
| `snake.ts` | 贪吃蛇游戏 | `registerCommand`, `ui.custom`, keyboard handling |
| `space-invaders.ts` | Space Invaders 游戏 | `registerCommand`, `ui.custom` |
| `doom-overlay/` | 覆盖层中的 Doom | `ui.custom` with overlay |
| **模型提供方** |||
| `custom-provider-anthropic/` | 自定义 Anthropic 代理 | `registerProvider` |
| `custom-provider-gitlab-duo/` | GitLab Duo 集成 | `registerProvider` with OAuth |
| `jev-router.ts` | 将规划和实现路由到不同模型的虚拟模型 | `registerVirtualModel` |
| **消息与通信** |||
| `message-renderer.ts` | 自定义消息渲染 | `registerMessageRenderer`, `sendMessage` |
| `entry-renderer.ts` | 仅 TUI 的自定义条目渲染 | `registerEntryRenderer`, `appendEntry` |
| `event-bus.ts` | 扩展间事件 | `pi.events` |
| **会话元数据** |||
| `session-name.ts` | 为选择器命名会话 | `setSessionName`, `getSessionName` |
| `bookmark.ts` | 为 /tree 添加书签条目 | `setLabel` |
| **其他** |||
| `commands.ts` | 列出可用斜杠命令 | `getCommands` |
| `dynamic-resources/` | 在运行时添加技能、提示词和主题 | `on("resources_discover")` |
| `inline-bash.ts` | 在用户提示词中展开内联 `!{command}` | `on("input")`, `exec` |
| `bash-spawn-hook.ts` | 在执行前调整 bash 命令、cwd 和 env | `createBashTool`, `spawnHook` |
| `with-deps/` | 带 npm 依赖的扩展 | Package structure with `package.json` |
