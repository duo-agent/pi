# RPC 模式

RPC 模式把 Pi 作为长期运行的子进程运行，通过标准输入和标准输出上的 JSON 记录进行控制。适用于与语言无关的集成、进程隔离、IDE 和自定义用户界面。

对于进程内的 Node.js 或 Bun 集成，优先使用 [SDK](sdk.md)。对于基于子进程的 TypeScript 集成，优先使用导出的 `RpcClient`，它会启动 Pi、关联响应、提供带类型的命令方法，并把事件传递给监听器。

| 接口 | 进程边界 | 控制模型 | 最适合 |
|---|---|---|---|
| [SDK](sdk.md) | 进程内 | 直接的 TypeScript 方法和事件 | 需要完整 API 访问的 Node.js 或 Bun 宿主 |
| RPC | 子进程 | JSONL 命令、响应和事件 | 其他语言、隔离进程、IDE 或自定义客户端 |

## 启动 RPC 模式

```bash
pi --mode rpc --no-session
```

普通 CLI 选项仍然选择工作文件夹、模型、工具、资源和会话行为。常用选项包括 `--provider`、`--model`、`--name`、`--no-session` 和 `--session-dir`。完整的、特定版本的接口请参见[命令行](cli.md)；对于已安装的版本，`pi --help` 是权威依据。

RPC 模式不接受 `@file` 提示词参数。请改用 [`prompt`](rpc-commands.md#prompt) 命令发送提示词。

## 协议记录

协议有四类记录：

| 方向 | 记录 | 用途 |
|---|---|---|
| stdin | 命令 | 要求 Pi 发送提示词、检查状态、更改配置或管理会话 |
| stdout | `response` | 报告单个命令是否成功并返回命令数据 |
| stdout | 会话事件 | 流式输出运行、消息、工具、队列、压缩和重试活动 |
| 双向 | 扩展界面记录 | 在 Pi 和客户端之间转发受支持的扩展交互 |

规范记录定义请参见 [RPC 命令](rpc-commands.md)、[JSON 事件流](json.md)和 [RPC 扩展界面](rpc-extension-ui.md)。

### 关联命令和响应

每条命令接受可选的字符串 `id`，匹配的响应会重复它：

```json
{"id":"req-1","type":"get_state"}
{"id":"req-1","type":"response","command":"get_state","success":true,"data":{"...":"..."}}
```

当可能同时有多条命令未完成时，请使用唯一 ID。命令处理是异步的，因此客户端应按 ID 关联，而不是按响应顺序。

会话事件通常没有命令 ID，因为它们描述的是会话活动。`bash_execution_update` 是例外：当发起它的 [`bash`](rpc-commands.md#bash) 命令带有 ID 时，其输出事件会重复该 ID。

`extension_ui_response` 使用其 `extension_ui_request` 提供的 ID，不会产生普通的命令响应。

## 分帧

RPC 使用严格的 JSONL 分帧。每条记录写一个完整的 JSON 对象，并以 LF（`\n`）结尾。把标准输出当作字节流或 UTF-8 流读取，只在 LF 处切分记录。接受 CRLF 输入时，去掉可选的先行回车符。

不要使用把 Unicode 行分隔符或段落分隔符当作记录边界的通用行读取器。特别是 Node.js 的 `readline` 也会在 `U+2028` 和 `U+2029` 处切分，而这些字符在 JSON 字符串中是合法的。

持续读取标准输出。Pi 会遵守标准输出背压，但停止读取的客户端会阻塞进程。写入命令时也要遵守标准输入背压。标准输出保留给协议记录；诊断信息和应用日志写到标准错误。

## 运行生命周期

成功的 `prompt` 响应只表示提示词已被接受、排队或处理，不表示模型工作已完成：

```json
{"id":"req-2","type":"prompt","message":"Review this repository"}
{"id":"req-2","type":"response","command":"prompt","success":true,"data":{"disposition":"started"}}
```

`data.disposition` 报告提示词的处理结果。如果为 `"handled"`，则没有为这个提示词启动运行，因此不要等待 `agent_settled`。所有取值请参见 [RPC 命令](rpc-commands.md#prompt)。

收到该响应后继续消费[事件](json.md)。`agent_end` 标记一次底层智能体运行的结束，但重试、溢出恢复、压缩、引导或后续工作仍可能接踵而至。当客户端需要知道 Pi 不会自动继续时，请等待 `agent_settled`。

在发送提示词之前先订阅，以免错过快速完成。`RpcClient.promptAndWait()` 在内部会这样做。如果分开调用 `RpcClient`，请在 `prompt()` 之前安装事件监听器，并仅在运行进行中调用 `waitForIdle()`。

## 错误

失败的命令返回一个 `success: false` 的响应：

```json
{"id":"req-3","type":"response","command":"set_model","success":false,"error":"Model not found: invalid/model"}
```

格式错误的 JSON 会产出一个不带请求 ID 的解析响应：

```json
{"type":"response","command":"parse","success":false,"error":"Failed to parse command: Unexpected token..."}
```

成功响应只覆盖命令处理。提示词被接受后的模型提供方失败和中止会出现在消息与事件流中。

客户端还必须处理子进程启动失败、意外退出、标准错误诊断、取消以及自身的超时。不要把标准错误解析为协议数据。

## 关闭

关闭子进程的标准输入以请求有序关闭。Pi 会释放活动运行时并等待待办工作完成后退出，因此请在强制终止之前给它时间退出。客户端仍应处理进程信号和意外退出。

SIGTERM 和 SIGHUP 也会启动有序关闭。一旦关闭开始（无论来自标准输入 EOF 还是信号），单独的标准输入 EOF 或单个信号不会打断它；第二个信号会立即退出。同时关闭标准输入并发送 SIGTERM 是安全的。

扩展也可以通过 `ctx.shutdown()` 请求关闭。如果会话空闲且没有命令正在处理，Pi 会立即关闭。否则，它会在当前命令完成（对于 `prompt`，是提示词稳定）或活动运行发出 `agent_settled` 后关闭。（在扩展启动的压缩运行期间发出的请求会等待下一个命令或运行完成。）

## 最小客户端

下面的 Python 示例使用二进制管道读取器，只在 LF 处切分，不把 Unicode 分隔符当作协议边界：

```python
import json
import subprocess

process = subprocess.Popen(
    ["pi", "--mode", "rpc", "--no-session"],
    stdin=subprocess.PIPE,
    stdout=subprocess.PIPE,
)

assert process.stdin is not None
assert process.stdout is not None

command = {"id": "prompt-1", "type": "prompt", "message": "Hello"}
process.stdin.write(json.dumps(command).encode("utf-8") + b"\n")
process.stdin.flush()

while line := process.stdout.readline():
    record = json.loads(line)
    if record.get("type") == "message_update":
        update = record["assistantMessageEvent"]
        if update["type"] == "text_delta":
            print(update["delta"], end="", flush=True)
    elif record.get("type") == "agent_settled":
        print()
        break

process.stdin.close()
process.wait()
```

持续维护的 TypeScript 客户端请使用经检查的 [RPC 客户端示例](../../examples/rpc-client.ts)。它需要已构建的 Pi CLI，因为仓库示例指向 `dist/cli.js`。

## 参考

- [RPC 命令](rpc-commands.md)：每条 stdin 命令和响应
- [JSON 事件流](json.md)：共享的 stdout 会话事件和流式重建
- [RPC 扩展界面](rpc-extension-ui.md)：对话框、通知、响应和限制
- [消息类型](message-types.md)：响应和事件使用的消息与内容块
- [会话文件格式](session-format.md)：会话命令返回的条目
- [`rpc-types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-types.ts)：导出的 TypeScript 协议定义
- [`RpcClient`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/modes/rpc/rpc-client.ts)：子进程客户端实现

## 已迁移的参考锚点

本页原有的详细参考现在有了专门的页面。以下锚点保留现有链接。

<a id="prompt"></a>
<a id="steer"></a>
<a id="follow_up"></a>
<a id="abort"></a>
<a id="clear_queue"></a>
<a id="new_session"></a>
<a id="get_state"></a>
<a id="get_messages"></a>
<a id="set_model"></a>
<a id="cycle_model"></a>
<a id="get_available_models"></a>
<a id="set_thinking_level"></a>
<a id="cycle_thinking_level"></a>
<a id="get_available_thinking_levels"></a>
<a id="set_steering_mode"></a>
<a id="set_follow_up_mode"></a>
<a id="compact"></a>
<a id="set_auto_compaction"></a>
<a id="set_auto_retry"></a>
<a id="abort_retry"></a>
<a id="bash"></a>
<a id="abort_bash"></a>
<a id="get_session_stats"></a>
<a id="export_html"></a>
<a id="switch_session"></a>
<a id="fork"></a>
<a id="clone"></a>
<a id="get_fork_messages"></a>
<a id="get_entries"></a>
<a id="get_tree"></a>
<a id="get_last_assistant_text"></a>
<a id="set_session_name"></a>
<a id="get_commands"></a>

命令详情已迁移到 [RPC 命令](rpc-commands.md)。

<a id="message_update-streaming"></a>
<a id="bash_execution_update"></a>
<a id="compaction_start--compaction_end"></a>
<a id="summarization_retry_scheduled--summarization_retry_attempt_start--summarization_retry_finished"></a>

事件详情已迁移到 [JSON 事件流](json.md)。

<a id="extension-ui-protocol"></a>

扩展交互详情已迁移到 [RPC 扩展界面](rpc-extension-ui.md)。