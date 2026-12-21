# 设置参考

本参考列出用户可配置的设置及其类型、默认值和用途。项目设置覆盖 agent 目录设置。资源列表会合并。文件位置和信任行为请参见[配置](configuration.md)。

在 `settings.json` 中添加 `"$schema": "https://pi.dev/schemas/settings.schema.json"` 以启用编辑器校验和补全。

<a id="model-and-thinking"></a>

## 模型与思考

<a id="model-cycling"></a>

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `defaultProvider` | string | 自动 | 启动时的 AI 模型提供方。 |
| `defaultModel` | string | 自动 | 启动时的模型 ID。 |
| `defaultThinkingLevel` | `"off" \| "minimal" \| "low" \| "medium" \| "high" \| "xhigh" \| "max"` | `"medium"` | 启动时的思考级别。 |
| `modelThinkingLevels` | object | 无 | 按键为精确 `provider/modelId` 的每模型启动思考级别。 |
| `thinkingBudgets` | object | 内置预算 | `minimal`、`low`、`medium` 和 `high` 思考级别的词元预算。 |
| `enabledModels` | `string[]` | 所有可用模型 | 用于启动选择和模型循环的模型模式。格式与 `--models` 相同。 |
| `hideThinkingBlock` | boolean | `false` | 在对话记录中隐藏思考块。 |
| `notices.cacheMisses` | boolean | `false` | 当响应重新计费提示词缓存的相当大一部分时显示通知，例如模型切换或空闲间隔之后。 |
| `notices.cacheWarming` | boolean | `false` | 显示缓存预热请求的费用。 |
| `notices.compactionCosts` | boolean | `false` | 显示压缩和分支摘要的费用。 |
| `notices.reasoningDrops` | boolean | `false` | 当模型提供方从请求中丢弃推理项时显示通知，例如 OpenAI 推理项在前缀不匹配后或 Anthropic 思考块在恢复期间。 |
| `cacheWarming` | `"off" \| "streaming" \| "idle"` | `"idle"` | 在活动运行期间保持符合条件的提供方提示词缓存处于热状态；为 `"idle"` 时，还在运行之间最多保持 30 分钟。`"streaming"` 仅在活动运行期间预热。仅限全局设置。 |

只有在模型声明了缓存生命周期且 Pi 估计可避免的缓存未命中费用至少为 $0.05 时才运行缓存预热。刷新用量计入会话总计，但不进入模型上下文。`/session` 显示下一次决定；扩展可以通过 `cache_warming_decision` 覆盖它。参见[提示词缓存生命周期](models.md#prompt-cache-lifetimes)。

模型选择和思考控制请参见[选择模型](models.md)。

## 交互

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `steeringMode` | `"all" \| "one-at-a-time"` | `"one-at-a-time"` | 排队的引导消息如何交付。 |
| `followUpMode` | `"all" \| "one-at-a-time"` | `"one-at-a-time"` | 排队的后续消息如何交付。 |
| `externalEditor` | string | `$VISUAL`、`$EDITOR`，然后平台默认值 | 外部编辑器键位绑定所打开的命令。 |
| `doubleEscapeAction` | `"tree" \| "fork" \| "none"` | `"tree"` | 编辑器为空时双击 Escape 的动作。 |
| `treeFilterMode` | `"default" \| "no-tools" \| "user-only" \| "labeled-only" \| "all"` | `"default"` | `/tree` 使用的初始过滤器。 |
| `defaultProjectTrust` | `"ask" \| "always" \| "never"` | `"ask"` | 回退的项目信任行为。**只能在 agent 目录设置中设置。** |

<a id="tools"></a>

## 工具

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `defaultTools` | `string[]` | `read`、`bash`、`edit`、`write` | 启动时启用的工具。普通名称替换默认值；`+name` 添加工具，`-name` 移除工具。空数组禁用所有内置工具，但不禁用扩展或 SDK 工具。 |
| `codemode.mode` | `"on"` \| `"only"` | `"on"` | `codemode` 工具激活时如何呈现工具。`on`：已声明的工具在描述后附加从脚本调用它们的说明，且 `codemode` 提示词段落只列出未声明的工具。`only`：该段落还列出活动的内置和扩展工具及其声明，且它们对模型隐藏，因此模型通过 `codemode` 访问它们。 |
| `codemode.inlineBudget` | number | `0` | `codemode` 提示词段落可用于工具声明的估计词元数（字符数 / 4）。放不下的工具只给出名称，或只列出其命名空间，脚本用 `api()` 查找它们的 API。 |

可用的内置工具为 `read`、`bash`、`powershell`、`edit`、`write`、`grep`、`find` 和 `ls`。`defaultTools` 也可以指定 `codemode` 和 `tool_search`（由内置扩展以未激活状态注册），以及其他以未激活状态注册的扩展工具。

只包含 `+name` 和 `-name` 条目的列表会更改继承的选择，而不是替换它。例如，这会在默认工具旁启用 `codemode`：

```json
{
  "defaultTools": ["+codemode"]
}
```

这会用 `powershell` 替换 `bash` 并启用 `grep`：`["-bash", "+powershell", "+grep"]`。项目设置叠加在用户设置之上：只含 `+name` 和 `-name` 条目的项目列表更改用户的选择，含普通名称的项目列表替换它。在一个列表中，普通名称构成选择，然后 `+name` 和 `-name` 依次应用。

`/reload` 会启用新添加到 `defaultTools` 的工具，但不会禁用从中移除的工具，也不会重新启用未更改但被你关闭的工具。使用普通名称的 `--tools`、`--no-tools` 和 `--no-builtin-tools` 会覆盖 `defaultTools`，重载时也是如此。

CLI 工具选项为单次调用覆盖此设置。只含 `+name` 和 `-name` 条目的 `--tools` 反而更改解析后的 `defaultTools` 选择，例如 `pi --tools +codemode`。在 `/reload` 时，这些条目也应用于重载后的设置，因此用 `-name` 移除的工具保持移除。参见[命令行](cli.md#tools)。

<a id="sessions-and-context"></a>

## 会话与上下文

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `sessionDir` | string | 代理会话目录 | 会话存储目录。相对路径从工作目录解析。`PI_CODING_AGENT_SESSION_DIR` 和 `--session-dir` 覆盖此设置。 |
| `sessionShareDestination` | `"auto" \| "gist" \| "radius"` | `"auto"` | `/share` 使用的目标。`auto` 在已认证时使用 Radius，否则创建 GitHub gist。`gist` 始终使用 gist。`radius` 需要 Radius 认证且从不回退到 gist。 |

<a id="compaction"></a>

### 压缩

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `compaction.enabled` | boolean | `true` | 启用自动压缩。 |
| `compaction.reserveTokens` | number | `16384` | 剩余上下文词元数低于此值时开始自动压缩。 |
| `compaction.keepRecentTokens` | number | `20000` | 不做摘要而保留的近期词元数。 |
| `compaction.modelOverrides` | object | 无 | 按键为精确 `provider/modelId` 的每模型词元设置。 |

<a id="per-model-compaction-overrides"></a>

压缩词元值必须是非负安全整数。每个值独立地从匹配的模型覆盖解析，然后是普通压缩设置，最后是内置默认值。项目对象和用户对象在模型查找之前合并。

触发、摘要和校验行为请参见[压缩参考](compaction.md)。

### 分支摘要

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `branchSummary.reserveTokens` | number | `16384` | 总结分支历史时预留的词元数。 |
| `branchSummary.skipPrompt` | boolean | `false` | 跳过分支摘要提示词，默认为不生成摘要。 |

<a id="terminal-and-display"></a>

## 终端与显示

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `theme` | string | `"system"` | 内置或自定义主题名称。`system` 从终端主题派生颜色。 |
| `quietStartup` | boolean \| `"header"` | `false` | `true` 隐藏启动头部和已加载资源列表。`"header"` 保留头部（版本和按键提示）但隐藏模型范围行和已加载资源列表。 |
| `tuiMode` | `"regular" \| "fullscreen"` | `"fullscreen"` | 交互式终端界面模式。 |
| `fullscreenExitOutput` | `"transcript" \| "resume-hint"` | `"transcript"` | 全屏模式退出时打印的输出。 |
| `fullscreenScrollbar` | `"auto" \| "always" \| "hidden"` | `"auto"` | 全屏对话记录滚动条行为。 |
| `fullscreenCopyOnSelect` | boolean | `true` | 在全屏模式下自动复制选中文本。 |
| `fullscreenWheelScrollLines` | `"auto"` \| number | `"auto"` | 全屏模式下每个鼠标滚轮事件的行数，从 1 到 100。`"auto"` 在本地 macOS 终端中每个事件移动一行（这些终端已加速滚轮和触控板输入）；在其他地方以及 SSH 下，它会把快速滚动加速到每个事件最多 6 行。Alt+滚轮移动距离为五倍。 |
| `editorPaddingX` | number | `0` | 从 0 到 3 个单元格的水平编辑器内边距。 |
| `outputPad` | `0 \| 1` | `1` | 消息、工具输出、`!` 命令输出和摘要块的水平对话记录内边距。 |
| `autocompleteMaxVisible` | number | `5` | 可见的自动补全条目数，从 3 到 20。 |
| `showHardwareCursor` | boolean | `false` | 使用终端光标而不是 Pi 绘制的光标。Pi 仍会为输入法定位它。 |
| `terminal.showImages` | boolean | `true` | 在受支持时显示内联图片。 |
| `terminal.imageWidthCells` | number | `60` | 首选内联图片宽度（终端单元格）。 |
| `terminal.clearOnShrink` | boolean | `false` | 渲染内容变少时清除空行。未设置时，`PI_CLEAR_ON_SHRINK=1` 启用它。 |
| `terminal.showTerminalProgress` | boolean | `false` | 在终端标签页中显示 OSC 9;4 进度。 |
| `terminal.hyperlinks` | `boolean \| "auto"` | `"auto"` | 覆盖 OSC 8 超链接检测。 |
| `terminal.images` | `"kitty" \| "iterm2" \| "auto" \| false` | `"auto"` | 覆盖内联图片协议检测。 |
| `terminal.trueColor` | `boolean \| "auto"` | `"auto"` | 覆盖真彩色检测。 |
| `images.autoResize` | boolean | `true` | 发送给模型之前将图片调整到最大 2000 × 2000 像素。 |
| `images.blockImages` | boolean | `false` | 阻止向模型发送图片。 |
| `markdown.codeBlockIndent` | string | `"  "` | 用于缩进渲染代码块的前缀。 |
| `markdown.mermaid` | `"off" \| "final" \| "streaming"` | `"streaming"` | Mermaid 渲染模式。 |
| `markdown.showLinkUrls` | boolean | `false` | 在链接文本之后打印链接目标，即使终端使链接可点击也是如此。 |

格式和平台细节请参见[主题](themes.md)和[终端设置](terminal-setup.md)。

## 网络与重试

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `transport` | `"auto" \| "sse" \| "websocket" \| "websocket-cached"` | `"auto"` | 对支持多种传输的 AI 模型提供方的首选传输方式。 |
| `httpProxy` | string | 无 | 作为 `HTTP_PROXY` 和 `HTTPS_PROXY` 应用于 Pi 管理的 HTTP 客户端的代理 URL。**只能在 agent 目录设置中设置。** |
| `httpIdleTimeoutMs` | number \| `"disabled"` | `300000` | HTTP 头和正文空闲超时，单位为毫秒。设为 `0` 或 `"disabled"` 以禁用。 |
| `websocketConnectTimeoutMs` | number \| `"disabled"` | `15000` | WebSocket 连接超时，单位为毫秒。设为 `0` 或 `"disabled"` 以禁用。 |
| `retry.enabled` | boolean | `true` | 为临时失败启用智能体级自动重试。 |
| `retry.maxRetries` | number | `3` | 智能体级最大重试次数。 |
| `retry.baseDelayMs` | number | `2000` | 初始指数退避延迟，单位为毫秒。 |
| `retry.maxAgentDelayMs` | number | `60000` | 智能体级最大重试延迟，单位为毫秒。 |
| `retry.provider.timeoutMs` | number | `httpIdleTimeoutMs` | 模型提供方请求超时，单位为毫秒。 |
| `retry.provider.maxRetries` | number | `0` | 模型提供方级重试次数。 |
| `retry.provider.maxRetryDelayMs` | number | `60000` | 服务器请求的最大延迟，单位为毫秒。设为 `0` 以禁用该限制。 |

除非需要模型提供方级重试，否则将 `retry.provider.maxRetries` 保持为 `0`。模型提供方重试可能延迟 Pi 自行处理配额和用量限制错误。

<a id="shell"></a>

## Shell

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `shellPath` | string | 平台默认值 | 自定义 shell 可执行文件路径。支持前导 `~`。 |
| `shellCommandPrefix` | string | 无 | 前置到每条 shell 命令的前缀。 |
| `npmCommand` | `string[]` | `npm` | 用于 npm 包查找和安装的命令及参数。 |
| `selfUpdateCommand` | `string[]` | 无 | `pi update` 用于更新 Pi 本身的命令及参数，支持 `{packageName}`、`{version}` 和 `{installSpec}` 占位符。`PI_SELF_UPDATE_COMMAND` 优先。**只能在 agent 目录设置中设置。** 参见[自定义更新命令](cli.md#custom-update-command)。 |

shell 设置请参见 [Shell 别名](shell-aliases.md)，包管理器行为请参见 [Pi 包](packages.md)。

<a id="resources"></a>

## 资源

用户设置中的资源路径从 agent 目录解析。项目设置中的路径从项目的 `.pi` 目录解析。支持绝对路径和 `~`。

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `packages` | array | `[]` | npm、git 或本地 Pi 包来源。参见 [Pi 包](packages.md)。 |
| `extensions` | `string[]` | `[]` | 扩展文件或目录。 |
| `skills` | `string[]` | `[]` | 技能文件或目录。 |
| `prompts` | `string[]` | `[]` | 提示词模板文件或目录。 |
| `themes` | `string[]` | `[]` | 主题文件或目录。 |
| `enableSkillCommands` | boolean | `true` | 将技能注册为 `/skill:name` 命令。 |

资源数组支持用 `!pattern` 进行 glob 排除，用 `+path` 精确包含，用 `-path` 精确排除。Pi 加载用户级和项目设置中列出的资源。

内置扩展在 `extensions` 中命名为 `builtin:mcp`、`builtin:llama.cpp`、`builtin:codemode` 和 `builtin:tool-search`。它们默认加载；`-builtin:mcp` 禁用一个。项目设置中的 `+builtin:<name>` 或 `-builtin:<name>` 条目覆盖用户设置。`pi config` 在 Built-in 下列出它们。`--no-extensions` 也会禁用它们，`-e builtin:<name>` 显式加载一个。

## 更新与警告

| 设置 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `collapseChangelog` | boolean | `false` | 更新后显示精简的更新日志。也会把扩展包的更新日志压缩为每个包一行。 |
| `enableAnalytics` | boolean | `false` | 选择启用分析数据共享。目前仅由实验性的首次运行设置使用。 |
| `warnings.anthropicExtraUsage` | boolean | `true` | 当 Anthropic 订阅认证可能使用付费额外用量时发出警告。 |