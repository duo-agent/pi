# RPC 命令

本参考列出 [RPC 模式](rpc.md)下 stdin 接受的命令。每个命令和响应都是一个 JSON 对象。共享消息值使用[消息类型](message-types.md)。

<a id="prompting"></a>

## 提示

<a id="prompt"></a>

### prompt

向智能体发送用户提示词。命令响应在提示词被接受、排队或处理后发出。接受后事件继续异步流式传输。

```json
{"id": "req-1", "type": "prompt", "message": "Hello, world!"}
```

带图片：
```json
{"type": "prompt", "message": "What's in this image?", "images": [{"type": "image", "data": "base64-encoded-data", "mimeType": "image/png"}]}
```

**流式传输期间**：如果智能体已经在流式传输，必须指定 `streamingBehavior` 来排队消息：

```json
{"type": "prompt", "message": "New instruction", "streamingBehavior": "steer"}
```

- `"steer"`：智能体运行时排队消息。它在当前助手轮次执行完工具调用后、下一次 LLM 调用之前交付。
- `"followUp"`：等到智能体结束。仅当智能体停止时才交付消息。

如果智能体正在流式传输且未指定 `streamingBehavior`，命令返回错误。

**扩展命令**：如果消息是扩展命令（例如 `/mycommand`），即使正在流式传输也会立即执行。扩展命令通过 `pi.sendMessage()` 管理自己的 LLM 交互。

**输入展开**：技能命令（`/skill:name`）和提示词模板（`/template`）在发送/排队之前展开。

响应：
```json
{"id": "req-1", "type": "response", "command": "prompt", "success": true, "data": {"disposition": "started"}}
```

如果扩展命令或输入处理器消费了提示词，`data.disposition` 为 `"handled"`；如果 Pi 在运行期间将其排队，为 `"queued"`；如果 Pi 接受它以开始运行，为 `"started"`。这描述提交的提示词，而不是扩展启动的独立工作，也不保证完成。

`success: true` 表示提示词已被接受、排队或立即处理。`success: false` 表示提示词在接受之前被拒绝。接受后的失败通过正常事件和消息流报告，而不是作为同一请求 id 的第二个 `response`。

`images` 字段可选。每张图片使用 `ImageContent` 格式：`{"type": "image", "data": "base64-encoded-data", "mimeType": "image/png"}`。

<a id="steer"></a>

### steer

在智能体运行时排队一条引导消息。它在当前助手轮次执行完工具调用后、下一次 LLM 调用之前交付。技能命令和提示词模板会展开。不允许扩展命令（请改用 `prompt`）。

```json
{"type": "steer", "message": "Stop and do this instead"}
```

带图片：
```json
{"type": "steer", "message": "Look at this instead", "images": [{"type": "image", "data": "base64-encoded-data", "mimeType": "image/png"}]}
```

`images` 字段可选。每张图片使用 `ImageContent` 格式（与 `prompt` 相同）。

响应：
```json
{"type": "response", "command": "steer", "success": true, "data": {"disposition": "queued"}}
```

如果输入处理器消费了此 steer，`data.disposition` 为 `"handled"`；如果 Pi 将其排队（包括处理器转换之后），为 `"queued"`。它不保证此消息保持排队。

控制引导消息处理方式请参见 [set_steering_mode](#set_steering_mode)。

<a id="follow_up"></a>

### follow_up

排队一条后续消息，在智能体结束后处理。仅当智能体不再有工具调用或引导消息时交付。技能命令和提示词模板会展开。不允许扩展命令（请改用 `prompt`）。

```json
{"type": "follow_up", "message": "After you're done, also do this"}
```

带图片：
```json
{"type": "follow_up", "message": "Also check this image", "images": [{"type": "image", "data": "base64-encoded-data", "mimeType": "image/png"}]}
```

`images` 字段可选。每张图片使用 `ImageContent` 格式（与 `prompt` 相同）。

响应：
```json
{"type": "response", "command": "follow_up", "success": true, "data": {"disposition": "queued"}}
```

`data.disposition` 的 `"handled"` 或 `"queued"` 含义与 `steer` 相同，应用于此后续消息。

控制后续消息处理方式请参见 [set_follow_up_mode](#set_follow_up_mode)。

<a id="abort"></a>

### abort

中止当前操作，并等待会话空闲后再响应。

```json
{"type": "abort"}
```

响应：
```json
{"type": "response", "command": "abort", "success": true}
```

<a id="clear_queue"></a>

### clear_queue

移除排队的引导和后续消息并返回其文本。

```json
{"type": "clear_queue"}
```

响应：
```json
{
  "type": "response",
  "command": "clear_queue",
  "success": true,
  "data": {
    "steering": ["Change direction"],
    "followUp": ["Summarize when finished"]
  }
}
```

要实现交互式 Esc 行为，请在 `abort` 之前发送 `clear_queue`，然后在客户端编辑器中恢复返回的文本。当排队的消息仍在会话中时，`abort` 会继续处理它们。

<a id="new_session"></a>

### new_session

启动全新会话。可被 `session_before_switch` 扩展事件处理器取消。

```json
{"type": "new_session"}
```

带可选的父会话跟踪：
```json
{"type": "new_session", "parentSession": "/path/to/parent-session.jsonl"}
```

响应：
```json
{"type": "response", "command": "new_session", "success": true, "data": {"cancelled": false}}
```

如果扩展取消：
```json
{"type": "response", "command": "new_session", "success": true, "data": {"cancelled": true}}
```

<a id="state"></a>

## 状态

<a id="get_state"></a>

### get_state

获取当前会话状态。

```json
{"type": "get_state"}
```

响应：
```json
{
  "type": "response",
  "command": "get_state",
  "success": true,
  "data": {
    "model": {...},
    "thinkingLevel": "medium",
    "isStreaming": false,
    "isCompacting": false,
    "steeringMode": "all",
    "followUpMode": "one-at-a-time",
    "sessionFile": "/path/to/session.jsonl",
    "sessionId": "abc123",
    "sessionName": "my-feature-work",
    "autoCompactionEnabled": true,
    "messageCount": 5,
    "pendingMessageCount": 0
  }
}
```

`model` 字段是完整的 [Model](#model-object) 对象，未选择模型时省略。`sessionName` 字段是通过 `set_session_name` 设置的显示名称，未设置时省略。

<a id="get_messages"></a>

### get_messages

获取对话中的所有消息。

```json
{"type": "get_messages"}
```

响应：
```json
{
  "type": "response",
  "command": "get_messages",
  "success": true,
  "data": {"messages": [...]}
}
```

消息是 `AgentMessage` 对象（参见[消息类型](message-types.md)）。

<a id="model"></a>

## 模型

<a id="set_model"></a>

### set_model

切换到特定模型。

```json
{"type": "set_model", "provider": "anthropic", "modelId": "claude-sonnet-4-20250514"}
```

响应包含完整的 [Model](#model-object) 对象：
```json
{
  "type": "response",
  "command": "set_model",
  "success": true,
  "data": {...}
}
```

<a id="cycle_model"></a>

### cycle_model

循环到下一个可用模型。只有一个可用模型时返回 `null` 数据。

```json
{"type": "cycle_model"}
```

响应：
```json
{
  "type": "response",
  "command": "cycle_model",
  "success": true,
  "data": {
    "model": {...},
    "thinkingLevel": "medium",
    "isScoped": false
  }
}
```

`model` 字段是完整的 [Model](#model-object) 对象。

<a id="get_available_models"></a>

### get_available_models

列出所有已配置的模型。

```json
{"type": "get_available_models"}
```

响应包含完整的 [Model](#model-object) 对象数组：
```json
{
  "type": "response",
  "command": "get_available_models",
  "success": true,
  "data": {
    "models": [...]
  }
}
```

<a id="thinking"></a>

## 思考

<a id="set_thinking_level"></a>

### set_thinking_level

为支持推理/思考的模型设置级别。

```json
{"type": "set_thinking_level", "level": "high"}
```

级别：`"off"`、`"minimal"`、`"low"`、`"medium"`、`"high"`、`"xhigh"`、`"max"`

`"xhigh"` 和 `"max"` 仅在所选模型支持时暴露。某些模型（包括 GPT-5.6）同时暴露两者。

响应：
```json
{"type": "response", "command": "set_thinking_level", "success": true}
```

<a id="cycle_thinking_level"></a>

### cycle_thinking_level

循环切换可用思考级别。模型不支持思考时返回 `null` 数据。

```json
{"type": "cycle_thinking_level"}
```

响应：
```json
{
  "type": "response",
  "command": "cycle_thinking_level",
  "success": true,
  "data": {"level": "high"}
}
```

<a id="get_available_thinking_levels"></a>

### get_available_thinking_levels

列出当前模型支持的思考级别。对不支持推理的模型返回 `["off"]`。

```json
{"type": "get_available_thinking_levels"}
```

响应：
```json
{
  "type": "response",
  "command": "get_available_thinking_levels",
  "success": true,
  "data": {
    "levels": ["off", "minimal", "low", "medium", "high"]
  }
}
```

<a id="queue-modes"></a>

## 队列模式

<a id="set_steering_mode"></a>

### set_steering_mode

控制引导消息（来自 `steer`）如何交付。

```json
{"type": "set_steering_mode", "mode": "one-at-a-time"}
```

模式：
- `"all"`：在当前助手轮次执行完工具调用后交付所有引导消息
- `"one-at-a-time"`：每个完成的助手轮次交付一条引导消息（默认）

响应：
```json
{"type": "response", "command": "set_steering_mode", "success": true}
```

<a id="set_follow_up_mode"></a>

### set_follow_up_mode

控制后续消息（来自 `follow_up`）如何交付。

```json
{"type": "set_follow_up_mode", "mode": "one-at-a-time"}
```

模式：
- `"all"`：智能体结束时交付所有后续消息
- `"one-at-a-time"`：每次智能体完成交付一条后续消息（默认）

响应：
```json
{"type": "response", "command": "set_follow_up_mode", "success": true}
```

<a id="compaction"></a>

## 压缩

<a id="compact"></a>

### compact

手动压缩对话上下文以减少令牌用量。

```json
{"type": "compact"}
```

带自定义指令：
```json
{"type": "compact", "customInstructions": "Focus on code changes"}
```

响应：
```json
{
  "type": "response",
  "command": "compact",
  "success": true,
  "data": {
    "summary": "Summary of conversation...",
    "firstKeptEntryId": "abc123",
    "tokensBefore": 150000,
    "estimatedTokensAfter": 32000,
    "usage": {
      "input": 32000,
      "output": 1200,
      "cacheRead": 0,
      "cacheWrite": 0,
      "totalTokens": 33200,
      "cost": {"input": 0.01, "output": 0.02, "cacheRead": 0, "cacheWrite": 0, "total": 0.03}
    },
    "details": {}
  }
}
```

`estimatedTokensAfter` 是对压缩后立即重建的消息上下文的启发式估计，而不是模型提供方精确的令牌数。`usage` 报告生成摘要的一次或多次 LLM 调用，自定义压缩处理器可能省略它。

<a id="set_auto_compaction"></a>

### set_auto_compaction

启用或禁用上下文接近满时的自动压缩。

```json
{"type": "set_auto_compaction", "enabled": true}
```

响应：
```json
{"type": "response", "command": "set_auto_compaction", "success": true}
```

<a id="retry"></a>

## 重试

<a id="set_auto_retry"></a>

### set_auto_retry

启用或禁用对临时错误（过载、速率限制、5xx）的自动重试。

```json
{"type": "set_auto_retry", "enabled": true}
```

响应：
```json
{"type": "response", "command": "set_auto_retry", "success": true}
```

<a id="abort_retry"></a>

### abort_retry

中止进行中的重试（取消延迟并停止重试）。

```json
{"type": "abort_retry"}
```

响应：
```json
{"type": "response", "command": "abort_retry", "success": true}
```

<a id="bash"></a>

## Bash

<a id="bash-1"></a>

### bash

执行 shell 命令并将输出添加到对话上下文。命令运行时输出作为 `bash_execution_update` 事件流式传输；响应包含最终结果。

```json
{"id": "req-1", "type": "bash", "command": "ls -la"}
```

当命令输出应存储在会话中但在下一条提示词中从模型上下文省略时，将 `excludeFromContext` 设为 `true`。

包含 `id` 以将流式 `bash_execution_update` 事件与此命令关联。

响应：
```json
{
  "id": "req-1",
  "type": "response",
  "command": "bash",
  "success": true,
  "data": {
    "output": "total 48\ndrwxr-xr-x ...",
    "exitCode": 0,
    "cancelled": false,
    "truncated": false
  }
}
```

如果输出被截断，包含 `fullOutputPath`，或在完整输出无法保存时（例如临时目录已满）包含带原因的 `fullOutputError`：
```json
{
  "type": "response",
  "command": "bash",
  "success": true,
  "data": {
    "output": "truncated output...",
    "exitCode": 0,
    "cancelled": false,
    "truncated": true,
    "fullOutputPath": "/tmp/pi-bash-abc123.log"
  }
}
```

**bash 结果如何到达 LLM：**

`bash` 命令立即执行并返回 `BashResult`。在内部，会创建一个 `BashExecutionMessage` 并存储在智能体的消息状态中。

发送下一条 `prompt` 命令时，Pi 在将上下文消息发送给模型之前转换它们。除非 `excludeFromContext` 为 true，`BashExecutionMessage` 变为以下格式的 `UserMessage`：

````
Ran `ls -la`
```
total 48
drwxr-xr-x ...
```
````

这意味着：
1. 包含的 bash 输出在**下一条提示词**时到达模型，而不是立即。
2. 提示词之前可以运行多条 bash 命令；Pi 包含每个未设置 `excludeFromContext` 的输出。

<a id="abort_bash"></a>

### abort_bash

中止正在运行的 bash 命令。

```json
{"type": "abort_bash"}
```

响应：
```json
{"type": "response", "command": "abort_bash", "success": true}
```

<a id="session"></a>

## 会话

<a id="get_session_stats"></a>

### get_session_stats

获取令牌用量、费用统计和当前上下文窗口用量。

```json
{"type": "get_session_stats"}
```

响应：
```json
{
  "type": "response",
  "command": "get_session_stats",
  "success": true,
  "data": {
    "sessionFile": "/path/to/session.jsonl",
    "sessionId": "abc123",
    "userMessages": 5,
    "assistantMessages": 5,
    "toolCalls": 12,
    "toolResults": 12,
    "totalMessages": 22,
    "tokens": {
      "input": 50000,
      "output": 10000,
      "cacheRead": 40000,
      "cacheWrite": 5000,
      "total": 105000
    },
    "cost": 0.45,
    "contextUsage": {
      "tokens": 60000,
      "contextWindow": 200000,
      "percent": 30
    }
  }
}
```

`tokens` 和 `cost` 包括助手消息、工具报告的用量，以及整个会话中压缩/分支摘要生成。`contextUsage` 包含用于压缩和页脚显示的实际当前上下文窗口估计。

没有模型或上下文窗口可用时省略 `contextUsage`。压缩后立即，`contextUsage.tokens` 和 `contextUsage.percent` 为 `null`，直到压缩后的新助手响应提供有效用量数据。

<a id="export_html"></a>

### export_html

将会话导出为 HTML 文件。

```json
{"type": "export_html"}
```

带自定义路径：
```json
{"type": "export_html", "outputPath": "/tmp/session.html"}
```

响应：
```json
{
  "type": "response",
  "command": "export_html",
  "success": true,
  "data": {"path": "/tmp/session.html"}
}
```

<a id="switch_session"></a>

### switch_session

加载不同的会话文件。可被 `session_before_switch` 扩展事件处理器取消。

```json
{"type": "switch_session", "sessionPath": "/path/to/session.jsonl"}
```

响应：
```json
{"type": "response", "command": "switch_session", "success": true, "data": {"cancelled": false}}
```

如果扩展取消了切换：
```json
{"type": "response", "command": "switch_session", "success": true, "data": {"cancelled": true}}
```

<a id="fork"></a>

### fork

从活动分支上之前的用户消息创建新分叉。可被 `session_before_fork` 扩展事件处理器取消。返回要分叉的消息的文本。

```json
{"type": "fork", "entryId": "abc123"}
```

响应：
```json
{
  "type": "response",
  "command": "fork",
  "success": true,
  "data": {"text": "The original prompt text...", "cancelled": false}
}
```

如果扩展取消了分叉：
```json
{
  "type": "response",
  "command": "fork",
  "success": true,
  "data": {"cancelled": true}
}
```

<a id="clone"></a>

### clone

将当前活动分支复制到当前位置的新会话中。可被 `session_before_fork` 扩展事件处理器取消。

```json
{"type": "clone"}
```

响应：
```json
{
  "type": "response",
  "command": "clone",
  "success": true,
  "data": {"cancelled": false}
}
```

如果扩展取消了克隆：
```json
{
  "type": "response",
  "command": "clone",
  "success": true,
  "data": {"cancelled": true}
}
```

<a id="get_fork_messages"></a>

### get_fork_messages

获取可用于分叉的用户消息。

```json
{"type": "get_fork_messages"}
```

响应：
```json
{
  "type": "response",
  "command": "get_fork_messages",
  "success": true,
  "data": {
    "messages": [
      {"entryId": "abc123", "text": "First prompt..."},
      {"entryId": "def456", "text": "Second prompt..."}
    ]
  }
}
```

<a id="get_entries"></a>

### get_entries

按追加顺序获取所有会话条目（不包括会话头部）。会话是带稳定 id 的仅追加条目树，因此条目 id 可作为持久游标：把你见过的最后一个条目 id 作为 `since` 传入，即可只获取严格在它之后的条目，即使跨客户端重启也是如此。与 `get_messages` 不同，这包括压缩前的历史和被放弃的分支。

```json
{"type": "get_entries"}
```

带游标：
```json
{"type": "get_entries", "since": "abc123"}
```

响应：
```json
{
  "type": "response",
  "command": "get_entries",
  "success": true,
  "data": {
    "entries": [
      {"type": "message", "id": "def456", "parentId": "abc123", "timestamp": "...", "message": {"role": "user", "...": "..."}}
    ],
    "leafId": "def456"
  }
}
```

`leafId` 是当前叶子条目的 id（空会话为 `null`），因此客户端可以在一次往返中判断活动分支是否移动。如果 `since` 不匹配任何条目 id，响应为 `success: false`。

<a id="get_tree"></a>

### get_tree

将会话作为条目树获取。每个节点是 `{entry, children, label?, labelTimestamp?}`。结果是数组，因为导航 API 可以创建多个根；父链断裂的孤立条目也会作为根出现。

```json
{"type": "get_tree"}
```

响应：
```json
{
  "type": "response",
  "command": "get_tree",
  "success": true,
  "data": {
    "tree": [
      {
        "entry": {"type": "message", "id": "abc123", "parentId": null, "...": "..."},
        "children": [
          {"entry": {"type": "message", "id": "def456", "parentId": "abc123", "...": "..."}, "children": []}
        ]
      }
    ],
    "leafId": "def456"
  }
}
```

<a id="get_last_assistant_text"></a>

### get_last_assistant_text

获取最后一条助手消息的文本内容。来自中止或失败轮次且没有文本的消息，或仅调用工具的消息会被跳过。

```json
{"type": "get_last_assistant_text"}
```

响应：
```json
{
  "type": "response",
  "command": "get_last_assistant_text",
  "success": true,
  "data": {"text": "The assistant's response..."}
}
```

没有助手文本时，`text` 值为 `null`。

<a id="set_session_name"></a>

### set_session_name

为当前会话设置显示名称。名称出现在会话列表中，有助于识别会话。

```json
{"type": "set_session_name", "name": "my-feature-work"}
```

响应：
```json
{
  "type": "response",
  "command": "set_session_name",
  "success": true
}
```

当前会话名称可通过 `get_state` 的 `sessionName` 字段获取。启动 RPC 模式时设置初始名称，请向 `pi --mode rpc` 进程传递 `--name <name>` 或 `-n <name>`。

<a id="discoverable-commands"></a>

## 可发现的命令

<a id="get_commands"></a>

### get_commands

获取可用命令（扩展命令、提示词模板和技能）。通过在其名称前加 `/`，经由 `prompt` 命令运行一个。

```json
{"type": "get_commands"}
```

响应：
```json
{
  "type": "response",
  "command": "get_commands",
  "success": true,
  "data": {
    "commands": [
      {
        "name": "fix-tests",
        "description": "Fix failing tests",
        "source": "prompt",
        "sourceInfo": {
          "path": "/home/user/myproject/.pi/agent/prompts/fix-tests.md",
          "source": "local",
          "scope": "project",
          "origin": "top-level"
        }
      }
    ]
  }
}
```

每个命令有：
- `name`：命令名称（使用 `/name`）
- `description`：人类可读的描述（扩展命令可省略）
- `source`：命令种类：
  - `"extension"`：在扩展中通过 `pi.registerCommand()` 注册
  - `"prompt"`：从提示词模板 `.md` 文件加载
  - `"skill"`：从技能目录加载（名称以 `skill:` 为前缀）
- `sourceInfo`：注册该命令的资源的元数据：
  - `path`：资源的绝对路径
  - `source`：Pi 如何发现它，例如 `"local"`、`"auto"` 或 `"cli"`
  - `scope`：`"user"`、`"project"` 或 `"temporary"`
  - `origin`：直接加载的资源为 `"top-level"`，包资源为 `"package"`
  - `baseDir`：包基础目录（如果适用）

**注意**：不包含内置 TUI 命令（`/settings`、`/hotkeys` 等）。它们只在交互模式下处理，通过 `prompt` 发送不会执行。

<a id="model-object"></a>

## Model 对象

模型命令返回完整的已配置模型定义。费用以美元/百万令牌计。

```json
{
  "id": "claude-sonnet-4-20250514",
  "name": "Claude Sonnet 4",
  "api": "anthropic-messages",
  "provider": "anthropic",
  "baseUrl": "https://api.anthropic.com",
  "reasoning": true,
  "input": ["text", "image"],
  "contextWindow": 200000,
  "maxTokens": 16384,
  "cost": {
    "input": 3.0,
    "output": 15.0,
    "cacheRead": 0.3,
    "cacheWrite": 3.75
  }
}
```

模型配置请参见[配置兼容端点](models.md#configure-a-compatible-endpoint)。TypeScript 请使用 `@earendil-works/pi-ai` 导出的 `Model` 类型。