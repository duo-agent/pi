# Pi 架构

本文说明 Pi 是如何组织的：这个 monorepo 中的各个包、一次请求如何从接口经过智能体循环到达模型提供方并返回、会话和上下文如何存储，以及扩展、工具、持久化执行和远程环境分别位于什么位置。

本文基于撰写时的仓库文档和源代码。请把它当作当前实现的地图；精确的 API 和命令行参数仍以文中链接的源文件与包文档为准。英文版见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 1. Pi 是什么

Pi 是一个最小化、可扩展的智能体 harness（运行框架）。它的中心职责是协调四件事：

- 通过不依赖具体提供方的接口层完成**模型请求**；
- 在本地进程或通过集成工具来源完成**工具执行**；
- 从会话的活动分支、指令、工具和资源**组装上下文**；
- 把消息和事件组织为树，进行**会话存储**。

主要产品是 Pi coding-agent CLI（`@earendil-works/pi-coding-agent`），但本仓库是一个平台。同一套智能体和会话机制通过交互式终端界面、打印模式、JSON 事件流、RPC 子进程协议和 TypeScript SDK 暴露出来。围绕它还有可复用的包：模型访问、终端渲染、MCP、沙箱化代码执行、持久化智能体状态、跨进程对象和远程执行。

![Pi 架构总览](architecture/overview.svg)

*图 1. 主要层次：接口、coding-agent、agent-core、能力包，以及可选的持久化平台。`pi-schema` 和 `pi-telemetry` 是贯穿各层的基础设施。*

### 代码中体现的设计原则

1. **最小核心，通过资源定制。** 扩展、技能、提示词模板、主题和 Pi 包负责增加行为。Pi 有意不内置子智能体和 plan mode；这些由扩展或包提供。
2. **所有接口共用一条智能体路径。** 交互、打印、JSON、RPC 和 SDK 模式的区别在于如何接收输入和呈现事件，而不是底层的会话与智能体循环。
3. **会话是树，上下文是一种投影。** 切换分支时旧分支不会被删除；压缩只改变下一次请求看到的内容，不删除原始条目。
4. **提供方被隔离在 `pi-ai` 之后。** 智能体使用 `AgentMessage`，只在调用 LLM 的边界把它转换为提供方兼容的消息。
5. **执行在本地进行，权限关系透明。** Pi 没有内置权限系统。工具以 Pi 进程的 OS 权限运行，扩展也在同一进程中运行。边界由信任决策和外部沙箱提供。
6. **持久化是独立的一层。** CLI 可以使用本地 JSONL 会话；需要崩溃安全任务、多进程状态和远程执行的应用则构建在 Durable、Chord 和 `pi-env` 之上。

## 2. 工作区包与依赖关系

依赖图遵循根目录 `package.json` 的构建顺序：`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`。

![工作区包与依赖关系](architecture/package-map.svg)

*图 2. 根据各包 `package.json` 得出的运行时工作区依赖关系。`pi-tui` 在根构建顺序中排在 `chord` 之后，但它不依赖任何内部包。仅用于测试的 `devDependencies`（例如 `pi-evals` 对 `pi-ai` 和 `pi-coding-agent` 的依赖）未在图中列出。*

| 包 | 职责 | 关键源码 | 工作区依赖（运行时） |
|---|---|---|---|
| `@earendil-works/pi-schema` | 不使用 `eval` 的 JSON Schema 校验（draft 2020-12 和 7，编译为纯闭包）以及 schema 构建器 | `packages/schema/src` | 无 |
| `@earendil-works/pi-telemetry` | 厂商无关的 span、指标、no-op 与内存适配器、一致性测试工具 | `packages/telemetry/src` | 无 |
| `@earendil-works/pi-ai` | 统一的多提供方 LLM API：提供方工厂、模型目录、认证、流式响应、工具调用、推理、图像、分类器、成本/用量遥测 | `packages/ai/src`（`api/`、`auth/`、`providers/`、`compat/`） | schema、telemetry |
| `@earendil-works/pi-agent-core` | 有状态智能体运行时：智能体循环、事件流、传输抽象、附件、上下文转换 | `packages/agent/src`（`agent.ts`、`agent-loop.ts`、`stream-fn.ts`、`proxy.ts`、`types.ts`） | ai、schema |
| `@earendil-works/pi-tui` | 带差分渲染的终端 UI 库：组件、编辑器、按键绑定、终端图像、备用/主屏幕、颜色 | `packages/tui/src` | 无 |
| `@earendil-works/pi-mcp` | 独立的 Model Context Protocol 客户端：传输、协议、OAuth、配置 schema、结果限制 | `packages/mcp/src` | schema |
| `@earendil-works/pi-codemode` | 沙箱化 JavaScript 执行（QuickJS-WASI），唯一能力是调用注入的工具 | `packages/codemode/src` | 无（外部依赖 `quickjs-wasi`） |
| `@earendil-works/pi-coding-agent` | Pi CLI 和 SDK：会话、工具、模式、扩展、资源、包管理器 | `packages/coding-agent/src` | agent-core、ai、codemode、mcp、schema、tui |
| `@earendil-works/chord` | 跨进程对象运行时：契约、facet/host、引用、文档、存储、链接、任务、HTTP/worker、Web 和终端界面、热重载 | `packages/chord/src` | schema、telemetry |
| `@earendil-works/pi-durable` | 面向智能体的持久化对话、任务和文档运行时，构建在 Chord 文档状态与 `pi-ai` 之上 | `packages/durable/src`（`harness/`、`session/`、`storage/`、`tools/`、`env/`、`codemode/`） | chord、ai、codemode、schema、telemetry |
| `@earendil-works/pi-env` | 通过 SSH 部署的守护进程与 `ExecutionEnv` 客户端，用于远程文件、进程、终端和监视 | `packages/env/src` | chord、durable |
| `@earendil-works/pi-evals` | 评测运行器：成对比较、隔离、协议规划、报告 | `packages/evals/src` | 运行时无（仅开发依赖：ai、coding-agent） |

上表只列出对 `packages/` 下工作区包的依赖。部分包声明还依赖 `@earendil-works/pi-images`，它不在本检出的 `packages/` 目录中。

`apps/` 目录包含更高层的产品：`apps/p2`（较早的 Pi 应用）和 `apps/p4`（Pi Roam：每人一个 Pi，包含服务器、每个会话一个 worker 进程以及页面），另有桌面壳 `apps/p2-mac`、`apps/p4-mac`、`apps/p4-windows`。p2 和 p4 都依赖 Chord、Durable 和能力包，而不是重新实现运行时。

## 3. 接口与 coding-agent 运行时

### 3.1 入口

`packages/coding-agent/src` 以 `cli.ts`、`main.ts`、`rpc-entry.ts` 为入口，运行时位于 `core/`，面向用户的模式位于 `modes/`，内置的集成扩展位于 `extensions/`，工具代码位于 `utils/`。SDK 入口是 `core/sdk.ts`（`createAgentSession()`）。

| 接口 | 选择方式 | 进程模型 | 输出 |
|---|---|---|---|
| 交互式 TUI | 当 stdin/stdout 为终端时默认进入 | 进程内 | 在 `pi-tui` 中渲染会话与智能体事件 |
| 打印模式 | `--print`（或重定向流且未选 JSON/RPC） | 进程内 | 最终响应文本 |
| JSON 模式 | `--mode json` | 进程内 | 以 JSONL 写出智能体事件 |
| RPC 模式 | `--mode rpc` | 长期运行的子进程 | stdin 接收 JSONL 命令；stdout 写出响应、事件和扩展 UI 记录 |
| TypeScript SDK | 在 Node.js 或 Bun 中调用 `createAgentSession()` | 使用方进程内 | 直接方法调用与事件订阅 |

`modes/interactive/` 存放 TUI 渲染器、视口、组件、主题和会话分享；`modes/rpc/` 存放 RPC 服务端、客户端和 JSONL 帧格式；`modes/json-event.ts` 和 `modes/print-mode.ts` 负责其他输出。

### 3.2 AgentSession 与 SessionManager

`AgentSession`（`core/agent-session.ts`）拥有一次对话。它持有当前模型与思考等级、活动工具、排队消息、压缩状态和扩展运行时。它提供提交提示词、切换模型、调整工具、导航或分叉会话、订阅事件以及释放资源的方法。

`SessionManager`（`core/session-manager.ts`）拥有持久化或内存中的条目树以及当前叶子。它负责加载和保存 JSONL 会话、创建分支、分叉或克隆，以及把活动分支投影成消息。每个会话记录自己的工作目录；工具、`@path` 引用、项目配置和上下文文件都从该目录解析。

### 3.3 内置工具

内置编码工具位于 `core/tools/`：`read`、`bash` 和 `powershell`、`edit`、`write`、`ls`、`find` 和 `grep`。工具定义、参数 schema、结果渲染、截断以及文件修改串行化都在旁边实现。工具可以由扩展添加或替换，通过 MCP 服务器暴露，也可以由沙箱化代码模式调用。启用的工具以 Pi 进程的 OS 权限执行。

### 3.4 上下文组装

每次模型请求之前，`AgentSession` 会组装：

- **系统提示词**：来自 `core/system-prompt.ts` 的基础指令，加上发现的上下文文件（例如 `AGENTS.md`）和扩展追加内容。
- **对话历史**：活动分支上的会话条目转换为模型兼容的用户、助手和工具结果消息，并应用压缩结果。
- **工具**：当前可用工具的定义，包括扩展工具和 MCP 工具。
- **技能描述**：可用技能的名称和描述；完整技能指令只在任务需要时加载。
- **消息内容**：展开提示词模板后的用户输入、选中的文件、图像、粘贴文本，以及命令或 shell 输出。

扩展可以在这个阶段观察和转换上下文。底层 agent core 暴露的最终边界是 `transformContext()`（可选地裁剪或注入 `AgentMessage`），随后是 `convertToLlm()`（必需过滤并转换为 LLM 消息）。

![一次请求经过 Pi 的过程](architecture/request-flow.svg)

*图 3. 请求从接口到提供方再返回。工具在本地（或通过 MCP/代码模式）执行，结果记录在活动分支上，会话/智能体事件流回发起运行的接口。*

## 4. 智能体循环

与提供方无关的循环位于 `packages/agent/src/agent-loop.ts`，由 `packages/agent/src/agent.ts` 中有状态的 `Agent` 类包装。循环全程使用 `AgentMessage`，只在调用 LLM 的边界转换为提供方的 `Message[]`。

一次运行的过程如下：

1. 提交的消息（或排队的 steering / follow-up 消息）被加入活动分支。工具变更会在下一次请求前向模型声明。
2. Pi 根据系统提示词、活动分支、可用工具和模型设置构建模型请求，然后通过所选提供方发送。
3. 提供方流式返回助手响应，其中包含文本、思考内容，可能还有工具调用。Pi 记录响应；`message_update` 事件在内容到达时把部分内容流式发送给界面。
4. Pi 执行每个工具调用（包括调用前后钩子和扩展处理器），并把每个工具结果记录为工具结果消息。这就完成了一**轮**（turn）。
5. 如果工具结果或排队消息需要再次请求模型，Pi 开始下一轮；否则本次**运行**（run）结束。

队列行为在循环中被显式定义：

- **Steering 消息**在当前助手轮次之后进入。
- **Follow-up 消息**在智能体完成待处理工作后进入。
- **中止（abort）** 停止当前运行，并把排队消息返回编辑器。

![智能体循环：轮次与运行](architecture/agent-loop.svg)

*图 4. 一次运行由若干轮组成。每一轮是一次助手响应，以及（如果有）它请求的工具调用和结果。当工具结果或排队工作需要再次请求模型时，就开始下一轮。*

循环发出稳定的事件集合，供所有接口消费：`agent_start` / `agent_end`、`turn_start` / `turn_end`、`message_start` / `message_update` / `message_end`，以及 `tool_execution_start` / `tool_execution_update` / `tool_execution_end`。传输被抽象到 `StreamFn` 之后；`stream-fn.ts` 提供默认实现；`proxy.ts` 为通过服务器代理 LLM 调用（由服务器管理认证和提供方访问）的应用提供代理流函数。

## 5. 会话、分支与压缩

持久会话是 JSONL 文件。每个条目是一个 JSON 对象，包含 `id`、父条目引用、类型和负载。消息、工具调用与结果、模型变更、压缩以及其他事件都成为树条目。**当前条目**（叶子）标识活动分支；以它结尾的分支为下一次模型请求提供历史。

关键操作：

- **从较早条目继续**会在同一文件中创建另一个分支；被放弃的分支仍留在树中。
- **分叉（fork）/ 克隆（clone）** 会把选中的历史复制到带新 ID 的新会话文件。
- **模型上下文重建**沿活动分支遍历条目并转换为模型消息。它是对树的投影，不会修改树本身。
- **压缩（compaction）** 插入一个摘要条目。在后续请求中，摘要取代较早的消息；原始条目仍保留在会话树中。自动压缩在 `contextTokens > contextWindow - reserveTokens` 时触发（默认预留 16384 token，可在设置中配置），`/compact` 可以手动触发。
- **分支摘要**在 `/tree` 导航切换分支时运行，用于保留上下文。
- **会话持久化**默认开启；`--no-session` 关闭保存，`--continue` 继续当前目录最近的会话，`--resume` 打开选择器。

![会话：存储中的树与模型中的分支](architecture/session-tree.svg)

*图 5. 存储保留完整的条目树。模型看到的是应用压缩后的活动分支投影；较老的条目仍可用于导航和分支。*

压缩与会话细节位于 `core/compaction/`（`compaction.ts`、`branch-summarization.ts`、`utils.ts`）和 `core/session-manager.ts`。持久化记录格式见 `packages/coding-agent/docs/session-format.md`，压缩行为见 `packages/coding-agent/docs/compaction.md`。

## 6. 扩展、技能、模板、主题与包

Pi 的扩展模型基于资源。这些资源可以从用户级或项目级位置自动发现，可以通过命令行传入，也可以作为 Pi 包一起分发。

| 资源 | 形式 | 如何参与 |
|---|---|---|
| **扩展（Extensions）** | 加载进 Pi 进程的 TypeScript 模块 | 注册工具、命令、快捷键、提供方、MCP 服务器、事件处理器、渲染器和终端 UI；订阅生命周期事件；拦截或修改工具调用、注入上下文、自定义压缩；通过 `appendEntry()` 持久化扩展状态 |
| **技能（Skills）** | 包含 `SKILL.md`（Agent Skills 规范）以及可选脚本、参考资料、资源的目录 | Pi 公布每个技能的名称和描述；模型按需加载完整指令。适合需要比提示词模板更多上下文、但不需要新可执行集成点的工作流 |
| **提示词模板** | 可复用的消息文本 | 在编辑器输入变成用户消息之前展开 |
| **主题（Themes）** | 终端颜色定义 | 为交互式 TUI 设置样式 |
| **Pi 包（Packages）** | npm 包、git 仓库或本地目录 | 通过 `pi install` 把一个或多个扩展、技能、模板、主题作为整体分发；资源路径可以是约定目录，也可以在 `package.json` 的 `pi` 键中声明 |

扩展的能力很强，因为它们在进程内运行：可以检查提示词、工具调用、文件、凭据和会话历史。位于 `~/.pi/agent/extensions/` 或 `.pi/extensions/` 的自动发现扩展可以通过 `/reload` 热重载；`pi -e ./path.ts` 用于快速测试。项目包和项目扩展只有在项目信任通过后才会加载。

扩展运行时与钩子类型位于 `core/extensions/`；资源发现与加载位于 `core/resource-loader.ts`、`core/skills.ts`、`core/prompt-templates.ts` 和 `core/package-manager.ts`。

## 7. 模型与提供方层：`pi-ai`

`packages/ai` 隔离了所有与具体提供方相关的细节。其公开能力包括：

- **提供方工厂与内置提供方**：OpenAI、Anthropic、Google、Amazon Bedrock 等，兼容层位于 `src/compat/`，提供方实现位于 `src/providers/`。
- **模型目录与发现**：静态生成的模型数据、提供方模型查询、模型存储，以及动态/远程目录提供方。
- **认证**：认证解析顺序、OAuth 流程、环境变量 API 密钥、凭据存储，以及客户端身份和归属请求头。
- **流式响应与工具调用**：统一的 `stream` / `complete` API，文本、思考和工具调用增量的流事件，部分 JSON 累积，参数校验以及中止处理。
- **推理与多模态支持**：思考/推理等级与预算、图像输入、图像生成和分类器目录。
- **用量与遥测**：token 计数、成本追踪、缓存统计，以及通过 `pi-telemetry` 接入的追踪钩子。

智能体循环不了解提供方的线协议。它把模型设置、工具声明和转换后的消息传入 `StreamFn`；`pi-ai` 负责提供方特定的调用，并把流式响应规范化为 Pi 的消息和事件类型。

## 8. 工具生态：MCP 与代码模式

**MCP（`pi-mcp`）。** 独立的 Model Context Protocol 客户端，可被 Pi 及其他应用使用。它实现协议类型、传输、OAuth 和认证提供方、配置及输入/输出 schema、结果内容映射、命名和输出限制。在 Pi 中，MCP 服务器扩展了工具/资源面，而无需把提供方特定逻辑嵌入核心；MCP 服务器可以作为外部进程启动，也可以连接远程端点。

**代码模式（`pi-codemode`）。** 基于 QuickJS-WASI 的沙箱化 JavaScript 运行时。脚本唯一的能力是调用宿主注入的工具，不会获得宿主进程的隐式文件系统或网络访问权限。这个包包含可用工具的发现与排序、运行时与可移植适配层、声明/源码处理以及 Cloudflare 适配器。`coding-agent` 和 `durable` 都使用它让模型从生成的 JavaScript 中调用工具。该沙箱限制的是脚本的能力，不能替代对整个 Pi 进程的 OS 级隔离。

## 9. 持久化执行、Chord 与远程环境

### 9.1 `pi-durable`

Durable 是一个可选的智能体运行时，面向需要对话和工作在崩溃、重启后继续存在的应用。它被标记为实验性：API 会随版本变化。其核心模型（来自包 README 与 `src/`）：

- **Harness**：一个已打开的存储，加上在其上运行智能体的机制。所有变更都经过原子提交，内容在提交落盘之前不会展示。
- **Conversation**：对话记录（transcript）；`root()` 返回根会话，也可以创建更多会话或分叉。
- **Entry**：一条不可变的对话记录，例如 `pi.user`、`pi.assistant`、`pi.tool-result`、`pi.system`、`pi.reset` 或应用自定义类型。模型看到的是最新一次 reset 之后的条目。
- **Commit**：一次原子写入，可以同时追加条目、修改文档并创建任务。
- **Document**：存放在对话记录旁边的类型化 JSON 状态（例如 `pi.agent` 保存模型/工具选择、`pi.provider` 保存提供方会话身份、`pi.live` 保存正在运行的工作、`pi.inbox` 保存排队提交、`pi.usage` 保存花费）。
- **Task**：持久化状态机，每一步都保存检查点，因此重启后的进程可以从上一个检查点继续。内置任务包括 `pi.generation`（调用模型；拥有工具调用对应的 `pi.tool` 任务；等待它们；然后交给下一次 generation）。任务可以休眠到某个时间或信号，等待期间不持有调用；应用可以定义子任务、任务图、钩子和扩展。
- **Submission**：交给会话的用户输入或条目，可以等待其完成；`requestId` 让重试具备幂等性。
- **Storage**：JSONL 和 SQLite 后端（以及 `src/storage/` 下的内存及其他适配器）。重新打开存储并调用 `resume()`（或提交、等待）会恢复未完成的工作；以 `readOnly` 打开供查看，不执行恢复或写入。

一个被回答的输入大致对应以下条目和任务：

```text
submit(input) → pi.user
  pi.generation → pi.system (if prompt/tools changed), pi.assistant (tool calls)
    pi.tool × n → pi.tool-result × n   (owned by the generation)
  pi.generation → pi.assistant (final answer) → submission done
```

Durable 使用 `pi-ai` 访问模型，使用 Chord 保存文档状态，使用 `pi-codemode` 提供代码模式，并通过 `pi-telemetry` 记录 span 和指标。

### 9.2 `chord`

Chord 是 Durable 和应用之下的对象运行时。它把应用建模为跨进程（服务器、worker、浏览器标签页）存在的**对象**，这些对象在其插件重载时仍能继续运行：

- **契约（Contracts）** 定义对象类型的名称、选择参数、所在 host、成员和版本，使用 `pi-schema` 构建器描述。
- **Facet 与 host**：facet 声明插件服务的类型及其对注册表的贡献；host 激活对象并管理其生命周期。工厂只做声明。
- **引用（References）** 是调用方持有的句柄：`get` 后完成水合，本地和跨链接行为一致。
- **文档、派生和任务（Documents、derives、jobs）** 分别保存命名 JSON 状态、计算值和比发起调用更长寿的工作。
- **Store** 提供类型化表、事务、实时查询、迁移以及导入/导出。
- **链接与远程对象** 在 host 之间传递调用和状态；每次调用都携带 principal，对象可以按 principal 键控。
- **重载（Reload）** 按 host 替换插件代码，同时尽可能保留数据、连接和运行中的工作。
- **界面层（Surfaces）** 提供 HTTP 处理器、worker、浏览器/Web 与 React 绑定，以及终端界面。

### 9.3 `pi-env`

`pi-env` 为 Durable 提供远程执行环境。一个小型守护进程通过 SSH 部署，并配有 `ExecutionEnv` 客户端。其模块覆盖连接、守护进程命令、HTTP、本地/远程路径、文件搜索与列表、进程、终端、监视和 SSH 建立。`packages/env/docs/` 定义了面向智能体的行为、HTTP 接口、路径约定、线协议以及与 Durable 兼容的语义。

### 9.4 Pi Roam 与应用

`apps/p4` 是 Pi Roam：“每人一个 Pi”，包含运行在个人机器上的服务器、每个会话一个 worker 进程，以及面向桌面和手机的 React 页面。插件以 facet 形式运行在三个 host 上：服务器（`server.ts`）、会话的 worker（`worker.ts`）和页面（`web.tsx`）。Pi Roam 构建在 Chord、Durable、`pi-env` 和能力包之上；共享的 “things” 模型、工作区、授权和会话则位于它们上层。`apps/p2` 是较早的 Pi 应用，遵循同样的 Chord + Durable 栈。桌面壳在 macOS 和 Windows 上包装这些应用。

![持久化平台：Durable 构建在 Chord 之上，并配有远程环境](architecture/durable-stack.svg)

*图 6. Durable 负责对话、提交、持久任务和存储；Chord 在其下提供跨进程对象运行时和存储；`pi-env` 增加远程执行环境。CLI 直接使用本地 JSONL 会话，而 p2 和 Pi Roam 构建在持久化栈之上。*

## 10. 信任、权限与隔离

Pi 的安全模型有意保持小而明确：

1. **项目信任优先。** Pi 在加载项目设置和项目资源（扩展、技能、包等）之前先解析项目信任。在信任决策和项目资源加载之后，才加载 `AGENTS.md` 等上下文文件（`AGENTS.override.md`、`CLAUDE.md` 等相关名称也会被识别）。
2. **工具以 OS 用户权限运行。** Pi 没有内置权限系统来限制文件系统、进程、网络或凭据访问。`bash`/`powershell`、文件编辑及其他启用的工具以调用 Pi 的 OS 用户权限运行；权限门可以由扩展添加，而不是由核心提供。
3. **扩展在 Pi 进程内执行。** 它们拥有相同的 OS 权限，可以检查提示词、工具调用、文件、凭据和会话历史。只加载来自可信来源的扩展和包。
4. **MCP 服务器和包会引入新的代码路径。** MCP 服务器可能是启动的进程或远程服务；包可能包含扩展代码，以及指示模型运行程序的技能。
5. **隔离来自外部或受限环境。** 如果需要更强的边界，可以把整个 Pi 进程放进容器或 OS 沙箱（例如普通 Docker、Docker Sandboxes 或 OpenShell），也可以把内置工具和 `!` 命令交给沙箱，例如使用 Gondolin 扩展的本地 Linux micro-VM，同时让 Pi 和提供方认证留在宿主机。代码模式的 QuickJS-WASI 运行时把生成的脚本限制为调用注入工具，但 Pi 进程的其他部分仍拥有用户的 OS 权限。
6. **模型数据会离开进程。** 提供方会收到上下文组装发送的内容（系统提示词、选中的分支消息、工具定义、附件），并受所选提供方的数据处理策略约束。

![Pi 的信任与权限边界](architecture/trust-boundaries.svg)

*图 7. 信任决策发生在项目资源加载之前。启用的工具和扩展随后共享 Pi 进程的 OS 权限；沙箱和代码模式用于收窄代码能做的事情。*

详细指南见 `packages/coding-agent/docs/security.md` 和 `packages/coding-agent/docs/containerization.md`。

## 11. 修改指南

| 如果你想… | 从这里开始 |
|---|---|
| 添加或修改模型提供方、认证流程或流式格式 | `packages/ai/src/providers/`、`packages/ai/src/auth/`、`packages/ai/src/api/` |
| 修改智能体循环、事件类型或传输抽象 | `packages/agent/src/agent-loop.ts`、`agent.ts`、`types.ts`、`stream-fn.ts` |
| 添加或修改内置编码工具 | `packages/coding-agent/src/core/tools/` |
| 修改接口、输出格式或协议 | `packages/coding-agent/src/modes/`（`interactive/`、`rpc/`、`json-event.ts`、`print-mode.ts`） |
| 修改会话持久化、分支或压缩 | `packages/coding-agent/src/core/session-manager.ts`、`core/compaction/` |
| 修改上下文文件、系统提示词构建或技能加载 | `packages/coding-agent/src/core/system-prompt.ts`、`resource-loader.ts`、`skills.ts`、`prompt-templates.ts` |
| 添加扩展钩子、工具、命令或 UI API | `packages/coding-agent/src/core/extensions/`、`extensions.md` |
| 修改终端渲染或组件 | `packages/tui/src/` |
| 修改 MCP 客户端行为 | `packages/mcp/src/` |
| 修改沙箱化 JavaScript 工具调用 | `packages/codemode/src/` |
| 修改持久化对话、任务或存储 | `packages/durable/src/harness/`、`session/`、`storage/`、`tasks.ts` |
| 修改跨进程对象、存储、链接或插件 | `packages/chord/src/` 和 `packages/chord/docs/design.md` |
| 修改远程执行或 SSH 行为 | `packages/env/src/` 和 `packages/env/docs/` |
| 修改评测 harness 与报告 | `packages/evals/src/` |
| 修改 Pi Roam 或 p2 的行为 | `apps/p4/docs/README.md`、`apps/p2/README.md` |

修改代码后，提交前请在仓库根目录运行 `npm run check`。仅修改文档不需要运行代码检查，但请确保链接和图表路径相对于仓库根目录仍然有效。

## 12. 延伸阅读

- [Pi 如何工作](../packages/coding-agent/docs/zh-CN/how-pi-works.md)：关于会话、智能体循环、上下文、接口、扩展和信任的简明官方说明。
- [会话与上下文](../packages/coding-agent/docs/sessions.md)、[会话格式](../packages/coding-agent/docs/session-format.md)、[压缩参考](../packages/coding-agent/docs/compaction.md)
- [扩展](../packages/coding-agent/docs/extensions.md)、[技能](../packages/coding-agent/docs/skills.md)、[提示词模板](../packages/coding-agent/docs/prompt-templates.md)、[Pi 包](../packages/coding-agent/docs/packages.md)
- [命令行](../packages/coding-agent/docs/cli.md)、[RPC](../packages/coding-agent/docs/rpc.md)、[SDK](../packages/coding-agent/docs/sdk.md)、[JSON 事件流](../packages/coding-agent/docs/json.md)
- [安全](../packages/coding-agent/docs/security.md)、[容器化](../packages/coding-agent/docs/containerization.md)
- 包 README：[pi-ai](../packages/ai/README.md)、[pi-agent-core](../packages/agent/README.md)、[pi-durable](../packages/durable/README.md)、[chord](../packages/chord/README.md)、[pi-tui](../packages/tui/README.md)
- [Chord 设计](../packages/chord/docs/design.md)、[Durable 规范](../packages/durable/docs/spec.md)、[`pi-env` 文档](../packages/env/docs/protocol.md)
- [Pi Roam：从这里开始](../apps/p4/docs/README.md)
- [README](../README.md)
- 英文版：[ARCHITECTURE.md](ARCHITECTURE.md)