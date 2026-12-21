# 自定义模型提供方

模型提供方扩展把 Pi 连接到需要自定义认证、模型发现、请求处理或流式传输的模型服务。如果该服务已经使用受支持的 API，请改在 `models.json` 中配置。

模型提供方扩展运行在 Pi 内部，可以检查凭据、提示词、工具定义、模型响应和用量。请将其视为受信任的代码，避免记录机密或模型提供方载荷。

## 选择最小的集成方式

| 需求 | 使用 |
|---|---|
| 添加受支持 API 背后的模型 | [`models.json`](models.md#configure-a-compatible-endpoint) |
| 更改现有模型提供方的端点或请求头 | `models.json` 或小型模型提供方扩展 |
| 动态发现模型 | 带 `refreshModels` 的模型提供方 |
| 添加 `/login` 流程 | 带原生或旧版 OAuth 配置的模型提供方 |
| 实现不受支持的线路协议 | 带 `stream` 或 `streamSimple` 的模型提供方 |

模型提供方扩展是一种[扩展](extensions.md)，因此遵循相同的加载、信任、重载和错误行为。

## 注册模型提供方

从扩展工厂调用 `pi.registerProvider()`。Pi 会在启动继续之前等待异步工厂，因此在那里注册的模型提供方可供启动时的模型选择和 `pi --list-models` 使用。

有两种注册形式：

- 注册来自 `@earendil-works/pi-ai` 的完整 `Provider`，用于原生认证、过滤、发现、刷新和流式传输行为。
- 注册名称和 `ProviderConfig`，用于现有扩展使用的旧版配置形式。

对于不仅拥有静态端点和模型元数据的新集成，优先使用完整模型提供方。Pi 会把 `models.json` 覆盖层组合在已注册的原生模型提供方之上。

只为现有模型提供方注册 `baseUrl` 或 `headers` 时，会保留其内置模型。在旧版形式中提供 `models` 会替换该模型提供方在聊天、图片和分类器操作中的模型。省略的 `type` 表示 `"chat"`；图片和分类器模型需要显式的判别字段。它们的实现来自按 `api` 键控的 `images` 和 `classifiers` 字段；使用内置图片或分类器 API（如 `typesafe-system-one`）的模型不需要提供实现。使用其他类型内置 API 的模型会被拒绝。

### 重定向现有模型提供方

只注册应当更改的字段。这会保留模型提供方的内置目录、认证、API 实现和兼容性设置：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerProvider("anthropic", {
    baseUrl: "https://gateway.example.com/anthropic",
    headers: {
      "X-Gateway-Key": "$GATEWAY_API_KEY",
    },
  });
}
```

此形式用于保持上游协议的代理或网关。不要把内置模型列表复制到扩展中，因为那样会把小范围的端点覆盖变成可能发生偏移的目录替换。

### 注册兼容端点

当服务实现受支持的协议但拥有自己的模型目录时，注册该端点以及服务实际暴露的模型：

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerProvider("acme", {
    name: "Acme AI",
    baseUrl: "https://api.acme.example/v1",
    apiKey: "$ACME_API_KEY",
    api: "openai-completions",
    models: [
      {
        type: "chat",
        id: "acme-chat",
        name: "Acme Chat",
        reasoning: false,
        input: ["text"],
        cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
        contextWindow: 128000,
        maxTokens: 8192,
      },
    ],
  });
}
```

不需要可执行的扩展行为时，这种情况优先使用 `models.json`。当注册依赖运行时发现、自定义认证或与其他扩展功能共享的代码时，才使用扩展。

### 注册混合操作的模型

混合操作的模型提供方可以一起注册非聊天模型及其实现：

```typescript
pi.registerProvider("media-tools", {
  apiKey: "$MEDIA_TOOLS_API_KEY",
  models: [
    {
      type: "image",
      id: "image-v1",
      name: "Image V1",
      api: "media-images",
      baseUrl: "https://media.example.com/v1",
      input: ["text"],
      output: ["image"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
    },
    {
      type: "classifier",
      id: "classifier-v1",
      name: "Classifier V1",
      api: "media-classifier",
      baseUrl: "https://media.example.com/v1",
      input: ["text"],
      cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 64000,
    },
  ],
  images: {
    "media-images": { generateImages: async (model, context, options) => result },
  },
  classifiers: {
    "media-classifier": { classify: async (model, context, options) => result },
  },
});
```

模型级 `baseUrl` 优先于提供方端点。如果未提供 `models` 列表，所有操作的内置模型都保持注册。不同操作中的相同模型 ID 保持独立，包括其模型专属请求头。

初始扩展加载之后发起的调用立即生效。使用 `pi.unregisterProvider()` 移除动态模型提供方，并恢复其所替换的内置行为。

经过检查的 [GitLab Duo 模型提供方](../../examples/extensions/custom-provider-gitlab-duo/)展示了将流式传输委托给内置 API 实现的完整注册。

## 提供认证

静态模型提供方可以从字面量、环境变量插值或命令解析 API 密钥。这些值使用与 `models.json` 相同的语法：

- `$NAME` 和 `${NAME}` 读取环境变量。
- 前导 `!command` 使用命令输出。
- `$$` 输出字面量 `$`。
- `$!` 输出字面量前导 `!`。

当集成需要存储凭据、自定义解析、提供方范围的环境或多登录方式时，使用原生模型提供方认证。

OAuth 模型提供方提供显示名称、登录流程、令牌刷新和访问令牌解析。注册后它出现在 `/login` 中，Pi 将返回的凭据存储在 `~/.pi/agent/auth.json` 中。

OAuth 回调与 UI 无关。它们可以打开授权 URL、显示设备代码、报告进度、请求输入，或要求用户选择登录方式。在网络请求期间请遵守取消和提供的 abort 信号。

按 Enter（`tui.select.confirm`）可打开设备登录 URL 并复制代码，或手动登录。模型提供方可以在 `onDeviceCode` 或原生 `AuthEvent` 通知中通过 `openBrowserOnConfirm: false` 或 `copyCodeOnConfirm: false` 禁用其中任一动作。

绝不把访问令牌、刷新令牌、授权头或完整的模型提供方响应写入普通日志。

## 提供和刷新模型

每个模型需要 ID、显示名称、输入能力和成本元数据。聊天和分类器模型还需要上下文窗口；聊天模型需要输出限制和推理支持；图片模型声明其输出模态。除非某个模型需要覆盖，否则在模型提供方级别选择 API 实现。

当 Pi 需要让空闲提示词缓存保持热状态时，把 `promptCache.short` 或 `promptCache.long` 设为模型提供方尽力维持的缓存生命周期（秒）。保持未设置则对该保留层级禁用缓存预热。

当目录多次列出同一个模型，或列出用户很少想要的条目时，设置 `rank` 和 `label`。`/model` 和 `/scoped-models` 在模型 ID 旁显示 `label`，模型搜索也会匹配它。较高的 `rank`（默认 0）会把模型排在相似搜索匹配之后，而明显更好的匹配仍然胜出。`--list-models` 在每个提供方内按 rank 排序，匹配多个模型的模糊 `--model` 模式优先选择最低 rank。例如 Pi 的 llama.cpp 提供方把其条目标注为 `preset` 和 `hf cache`，并把预设模型文件的缓存副本排在预设之后。

`rank` 是跨所有提供方的同一尺度，而不是你提供方内部的顺序：搜索和 `--model` 在不同提供方的模型之间比较它。rank 为 1 的模型会排在每个未设置 `rank` 的提供方的相似匹配之后，不带提供方前缀的模糊 `--model` 模式只有在没有更低 rank 的模型匹配时才选择它。只给对所有人都是第二选择的条目设置 rank，例如重复项和辅助模型。

兼容性标志描述其他方面受支持的 API 中已经验证的差异。不要仅凭端点声称兼容就启用它们。

请针对实际服务器确认请求字段和响应行为。

当可用目录来自实时服务时，使用 `refreshModels`。把 `context.signal` 传给阻塞 I/O，以便调用方取消刷新。

两种注册形式有不同的刷新约定：

- 完整 `Provider` 不返回任何内容。它调用 `context.publish({ update })` 安装由提供方拥有的模型状态，之后其同步的 `getModels()` 暴露最新列表。
- 旧版 `ProviderConfig.refreshModels` 返回混合操作的模型定义。Pi 用返回的列表替换该注册的实时模型，并应用所请求的持久化。

只有当目录数据应跨运行保留时才发布持久化的目录数据。llama.cpp 等实时服务可以更新其内存列表而不持久化；远程目录可以保留快照以供离线启动。

## 复用受支持的流式 API

只要模型提供方协议与之匹配，就使用 Pi AI 的某个 API 实现。

受支持的实现涵盖 Anthropic Messages、OpenAI Chat Completions 和 Responses、Google Generative AI 和 Vertex、Azure OpenAI Responses、Mistral Conversations 以及 Bedrock Converse。

模型提供方仍可以自定义认证、基础 URL、请求头、模型过滤和发现，同时将请求转换和流式传输委托给现有 API 实现。

这比复制流式实现更安全，因为它保留了 Pi 的消息转换、工具处理、用量统计、取消和兼容性行为。

## 实现自定义流式传输

只有在没有现有 API 实现能够表示该服务时才实现 `streamSimple`。请先研究 [`packages/ai/src/api`](https://github.com/earendil-works/pi/tree/main/packages/ai/src/api) 下的实现。

流接收规范化的 `TranscriptContext`。系统提示词和工具声明位于对话记录的系统消息中，因此请使用 `getCurrentSystemPrompt(context.messages)` 和 `getCurrentTools(context.messages)` 读取它们，而不要期望 `context.systemPrompt` 或 `context.tools`。支持对话中途系统消息的模型可以原地接收它们；否则调用 `collapseSystemMessages(context)` 把后续系统消息折叠进开头那条。

自定义流必须：

1. 创建一条助手消息，包含 provider、model、timestamp、pending 停止原因、内容和清零的用量。
2. 在请求设置成功后，在内容事件之前发出一个 `start` 事件。
3. 在发出配对的 text、thinking 和 tool-call 事件时更新消息。
4. 最终确定用量、费用、内容和停止原因。
5. 恰好发出一个终态 `done` 或 `error` 事件并关闭流。
6. 将取消转换为中止结果。

请求设置可能在 `start` 之前失败；此时流可以直接以 `error` 终止。缺少请求认证也可能在返回流之前同步抛出异常。

内容索引指向助手消息中的块。在发出其 `partial` 字段暴露该状态的事件之前更新每个块。工具调用参数在 `toolcall_end` 时必须包含有效的已解析输入。

流还必须遵守通过 `SimpleStreamOptions` 提供的请求插桩：

- 在发送模型提供方请求之前调用 `options.onPayload`，并使用其返回的任何替换载荷。
- 在收到响应之后、消费其正文之前调用 `options.onResponse`。
- 对每个已解析的模型提供方事件，在规范化之前等待 `options.onProviderStreamEvent?.(providerEvent, model)`。
- 透传 abort 信号和提供方范围的环境。

这些钩子支撑扩展请求检查、响应头事件和提供方流观察。省略它们会使模型提供方的行为与 Pi 的内置提供方不同。

## 报告失败和用量

设置具体的终态停止原因。错误和中止的消息需要 `errorMessage`；成功的消息需要准确的输入、输出、缓存、总词元数和费用值。

Pi 可以在识别到上下文溢出错误后压缩并重试。如果服务使用未知消息，请在带保护的 `message_end` 处理器中仅将该模型提供方的溢出响应规范化为 `context_length_exceeded`。

不要把速率限制或临时模型提供方失败重写为上下文溢出。那些失败应使用 Pi 的正常重试行为。

## 测试集成

至少测试：

- 普通文本响应和空文本响应
- 工具调用和工具结果
- 受支持时的图片输入和图片工具结果
- 用量和费用统计
- 中止行为
- 上下文溢出
- 格式错误或不完整的流
- Unicode 边界
- 跨模型提供方的会话交接
- 认证刷新和取消

[`packages/ai/test`](https://github.com/earendil-works/pi/tree/main/packages/ai/test) 下的模型提供方测试定义了内置提供方预期的行为。请改编相关测试套件，而不是仅依赖手动提示词。

开发时直接运行该扩展，然后将其移到可发现的扩展位置，或通过 [Pi 包](packages.md)分发。在活动会话中更改已发现的模型提供方扩展后，请使用 `/reload`。