# 环境变量

Pi 以三种方式使用环境变量：

- `PI_OFFLINE` 之类的变量用于配置 Pi 进程。
- Pi 设置进程标记，让子进程能识别 Pi 为启动它的智能体。
- 由 LLM 可调用的 shell 工具运行的命令会收到描述当前会话的 `PI_*` 变量。

模型提供方的 API 密钥变量在[模型提供方](providers.md#use-an-api-key-from-the-environment)中单独说明。

## 进程标记

CLI 和 RPC 入口设置两个进程标记：

- `AI_AGENT=pi` 是通用标记，让工具识别 Pi 是启动该进程的智能体。
- `PI_CODING_AGENT=true` 是 Pi 专属标记，让子进程检测到自己运行在 Pi 内部。

子进程继承这两个标记。它们不针对具体会话，通过 SDK 嵌入 Pi 时也不会自动设置。

<a id="shell-tool-session-environment"></a>

## Shell 工具会话环境

由 `bash` 和 `powershell` 工具运行的命令会收到当前 Pi 会话状态：

| 变量 | 说明 |
|----------|-------------|
| `PI_SESSION_ID` | 当前会话 ID |
| `PI_SESSION_FILE` | 当前会话 JSONL 文件的绝对路径；临时会话不设置 |
| `PI_PROVIDER` | 当前选中的模型提供方 |
| `PI_MODEL` | 当前选中的模型 ID |
| `PI_REASONING_LEVEL` | 当前生效的推理级别：`off`、`minimal`、`low`、`medium`、`high`、`xhigh` 或 `max` |

这些值在每条命令启动时解析。因此切换模型或更改推理级别会影响下一条 shell 命令，无需重启 Pi。`PI_PROVIDER` 和 `PI_MODEL` 标识所选中的 Pi 模型，而非路由器可能在内部选择的其他上游模型。

当被问及正在运行哪个模型或提供方时，请检查这些变量，而不要从系统提示词推断：

```bash
printf '%s/%s\n' "$PI_PROVIDER" "$PI_MODEL"
printf 'reasoning=%s session=%s\n' "$PI_REASONING_LEVEL" "$PI_SESSION_ID"
```

会话是持久会话时，可以直接检查会话文件：

```bash
if [ -n "$PI_SESSION_FILE" ]; then
  tail -n 1 "$PI_SESSION_FILE"
fi
```

这些变量会注入到 LLM 可调用的 `bash` 和 `powershell` 工具中，不会注入到用户输入的 `!` 或 `!!` 命令中。

### 自定义 shell 工具

使用 `createBashTool()` 或 `createPowerShellTool()` 创建的工具在注册到 Pi 时默认暴露会话环境。注入发生在 `spawnHook` 之前，因此钩子会在 `ctx.env` 中收到这些变量：

```typescript
const bashTool = createBashTool(cwd, {
  spawnHook: (ctx) => ({
    ...ctx,
    env: { ...ctx.env, CI: "1" },
  }),
});
```

可独立于 spawn 钩子禁用会话元数据：

```typescript
const powershellTool = createPowerShellTool(cwd, {
  exposeSessionEnvironment: false,
  spawnHook: (ctx) => ctx,
});
```

禁用后，Pi 会移除这些变量的继承值，避免嵌套的 Pi 进程暴露过时的父会话元数据。

<a id="pi-process-configuration"></a>

## Pi 进程配置

以下变量由 Pi 本身读取：

| 变量 | 说明 |
|----------|-------------|
| `PI_CODING_AGENT_DIR` | 覆盖配置目录；默认是 `~/.pi/agent`；被 `--agent-dir` 覆盖 |
| `PI_CODING_AGENT_SESSION_DIR` | 覆盖会话存储位置；被 `--session-dir` 覆盖 |
| `PI_PACKAGE_DIR` | 覆盖包目录，适用于 Nix/Guix 存储路径 |
| `PI_OFFLINE` | 禁用启动时对 `pi.dev` 的自动网络请求，包括最新版本检查和模型目录刷新 |
| `PI_SKIP_VERSION_CHECK` | 禁用交互式启动时对 `pi.dev` 的最新版本检查（不会停止模型目录刷新） |
| `PI_SELF_UPDATE_COMMAND` | `pi update` 用于更新 Pi 本身的命令，按空白拆分，支持 `{packageName}`、`{version}` 和 `{installSpec}` 占位符。优先于 `selfUpdateCommand` 设置。参见[自定义更新命令](cli.md#custom-update-command) |
| `PI_CODEMODE_MAX_WORKERS` | 进程内所有会话同时存活的 codemode 工作进程上限；默认 `2`。每个工作进程的脚本最多可使用 256 MB。当单个进程运行多个会话（例如进程内子智能体）时调高此值。更多脚本会等待空闲工作进程。参见 [Codemode](codemode.md) |
| `PI_CACHE_RETENTION` | 设为 `long` 以在支持时启用模型提供方扩展提示词缓存 |
| `PI_SHARE_VIEWER_URL` | 覆盖 `/share` 使用的基础 URL |
| `PI_RADIUS_GATEWAY` | 覆盖 `/bug` 上传使用的 Radius 网关源 |
| `PI_CLEAR_ON_SHRINK` | 设为 `1` 时在渲染内容变少时清除空行；`terminal.clearOnShrink` 设置优先。参见[设置](settings.md) |
| `PI_HARDWARE_CURSOR` | 设为 `1` 显示硬件光标；参见[终端设置](terminal-setup.md) |
| `PI_CLIPBOARD_OSC52` | 设为 `1` 时在写入本地剪贴板后也通过 OSC 52 把复制的文本发送给终端，就像 Pi 在 SSH 下所做的那样。适用于不使用 SSH 变量却连接到 Pi 的远程客户端，例如从另一台机器附加的多路复用器或远程 IDE 守护进程 |
| `PI_HYPERLINKS` | 用 `1`、`0` 或 `auto` 覆盖 OSC 8 超链接检测 |
| `PI_PROGRAM_STATUS` | 覆盖 OSC 7501 程序状态检测：`1` 始终报告，`0` 从不报告；否则 Pi 仅在终端确认支持后报告。参见[终端设置](terminal-setup.md#program-status) |
| `OSC7577_TOKEN` | 由支持 OSC 7577 程序恢复的终端设置，而不是由你设置。Pi 报告如何恢复会话，并从其启动的每个进程环境中移除该变量。参见[终端设置](terminal-setup.md#program-resume) |
| `PI_IMAGE_PROTOCOL` | 用 `kitty`、`iterm2`、`none` 或 `auto` 覆盖内联图片检测 |
| `PI_TRUE_COLOR` | 用 `1`、`0` 或 `auto` 覆盖真彩色检测 |
| `PI_TUI_ESC_TIMEOUT` | 在单独的 ESC 之后等待多久才将其视为 Escape 键，单位为毫秒；SSH 下默认为 `100`，其他情况为 `10`。如果 Alt 键输入被误读为 Escape，请增大此值 |
| `VISUAL`、`EDITOR` | `externalEditor` 未设置时的外部编辑器回退 |
| `HTTP_PROXY`、`HTTPS_PROXY` | 代理出站 HTTP 请求 |

`ANTHROPIC_API_KEY`、`OPENAI_API_KEY` 等模型提供方凭据及提供方专属配置列在[模型提供方](providers.md#use-an-api-key-from-the-environment)中。