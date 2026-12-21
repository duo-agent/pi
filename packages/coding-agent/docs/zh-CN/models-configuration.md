# 模型配置

<!-- 此文件由 TypeScript 源码生成。请勿手动编辑；运行 npm run generate:references。 -->

本参考列出 `models.json` 的字段。示例请参见[配置兼容端点](models.md#configure-a-compatible-endpoint)，文件位置请参见[配置](configuration.md#agent-directory)。

在 `models.json` 中添加 `"$schema": "https://pi.dev/schemas/models.schema.json"` 以启用编辑器校验和补全。

<a id="providers"></a>

## 模型提供方

`providers` 下的每个键是模型提供方 ID。内置模型提供方 ID 更改该模型提供方。任何其他 ID 添加模型提供方，需要在模型提供方或模型级别提供 `baseUrl` 和 `api`。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `name` | string |  | 显示名称。 |
| `baseUrl` | string |  | API 基础 URL。也适用于模型提供方的内置模型。 |
| `apiKey` | string |  | 字面量密钥、"$NAME" 环境插值，或 "!command" 输出。 |
| `api` | string |  | 模型提供方聊天模型的 API，例如 "openai-completions"、"openai-responses"、"anthropic-messages" 或 "google-generative-ai"。 |
| `oauth` | `"radius"` |  | OAuth 登录流程。需要 baseUrl。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `compat` | [object](#compatibility) |  | 模型提供方和模型兼容性覆盖。 |
| `authHeader` | boolean | `false` | 是否将解析出的 API 密钥作为 Authorization: Bearer 发送。 |
| `models` | [`object[]`](#models) |  |  |
| `modelOverrides` | [object](#model-overrides) |  |  |
| `imageModelOverrides` | [object](#image-model-overrides) |  |  |
| `classifierModelOverrides` | [object](#classifier-model-overrides) |  |  |

<a id="models"></a>

## 模型

每个 `models` 条目向模型提供方添加模型。`type` 说明模型用途：`"chat"`（默认）用于对话，`"image"` 用于图片生成，`"classifier"` 用于决策模型。`type` 和 `id` 与现有模型匹配的条目替换它；聊天模型和决策模型可以共享 `id`。

模型提供方 `api` 适用于聊天模型。图片和决策模型自行设置 `api`，除非它们替换模型提供方同类型同 `id` 的模型（此时保留其 `api`）。使用其他模型类型内置 API 的条目会被拒绝。

### 聊天模型

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `type` | `"chat"` | `"chat"` | 聊天模型。 |
| `id` | string |  | 必需。发送给 API 的模型 ID。 |
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `api` | string |  | 覆盖模型提供方 api。 |
| `baseUrl` | string |  | 覆盖模型提供方 baseUrl。 |
| `input` | `("text" \| "image")[]` | `["text"]` |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `reasoning` | boolean | `false` | 模型是否支持思考。 |
| `thinkingLevelMap` | object |  | 每个思考级别发送的提供方值。字符串发送给提供方；null 隐藏该级别。省略的级别使用提供方对 off 到 high 的默认值；xhigh 和 max 需要主动启用，且仅在映射为字符串时提供。 |
| `promptCache` | object |  | short 和 long 保留层级的尽力维持的提示词缓存生命周期（秒）。Pi 仅预热具有已知生命周期的层级。 |
| `contextWindow` | number | `128000` | 上下文窗口，单位为词元。 |
| `maxTokens` | number | `16384` | 最大输出词元数。 |
| `samplingParams` | object |  | 合并到每个请求体的字段。仅适用于 OpenAI 兼容 API。 |
| `samplingParamsByThinkingLevel` | object |  | 每个思考级别的 samplingParams，合并覆盖 samplingParams。 |
| `compat` | [object](#compatibility) |  | 模型提供方和模型兼容性覆盖。 |

### 图片模型

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `type` | `"image"` |  | 必需。图片生成模型。 |
| `id` | string |  | 必需。发送给 API 的模型 ID。 |
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `api` | string |  | 此模型的 API。除非条目替换模型提供方同类型同 ID 的模型（此时保留其 api），否则必需；模型提供方 api 仅适用于聊天模型。 |
| `baseUrl` | string |  | 覆盖模型提供方 baseUrl。 |
| `input` | `("text" \| "image")[]` | `["text"]` |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `output` | `("text" \| "image")[]` | `["image"]` | 输出模态。必须包含 "image"；"text" 表示模型也可以返回文本。 |

### 分类器模型

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `type` | `"classifier"` |  | 必需。决策模型。 |
| `id` | string |  | 必需。发送给 API 的模型 ID。 |
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `api` | string |  | 此模型的 API。除非条目替换模型提供方同类型同 ID 的模型（此时保留其 api），否则必需；模型提供方 api 仅适用于聊天模型。 |
| `baseUrl` | string |  | 覆盖模型提供方 baseUrl。 |
| `input` | `("text" \| "image")[]` | `["text"]` |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `contextWindow` | number |  | 必需。上下文窗口，单位为词元。 |
| `compat` | [object](#typesafe-system-one) |  | System One 分类器 API 的兼容性设置。 |

<a id="model-overrides"></a>

## 模型覆盖

每个 `modelOverrides` 键是内置或扩展聊天模型的 ID。未知 ID 被忽略。对象字段（例如 `cost`）与模型的值逐字段合并；其他字段替换它。`imageModelOverrides` 和 `classifierModelOverrides` 对图片和决策模型做同样的事情，因此相同 ID 的聊天模型和图片模型可以分别更改。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `reasoning` | boolean |  | 模型是否支持思考。 |
| `thinkingLevelMap` | object |  | 每个思考级别发送的提供方值。字符串发送给提供方；null 隐藏该级别。省略的级别使用提供方对 off 到 high 的默认值；xhigh 和 max 需要主动启用，且仅在映射为字符串时提供。 |
| `input` | `("text" \| "image")[]` |  |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 输入成本，美元/百万词元。 |
| `cost.output` | number |  | 输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `promptCache` | object |  | short 和 long 保留层级的尽力维持的提示词缓存生命周期（秒）。Pi 仅预热具有已知生命周期的层级。 |
| `contextWindow` | number |  | 上下文窗口，单位为词元。 |
| `maxTokens` | number |  | 最大输出词元数。 |
| `samplingParams` | object |  | 合并到每个请求体的字段。仅适用于 OpenAI 兼容 API。 |
| `samplingParamsByThinkingLevel` | object |  | 每个思考级别的 samplingParams，合并覆盖 samplingParams。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `compat` | [object](#compatibility) |  | 模型提供方和模型兼容性覆盖。 |

<a id="image-model-overrides"></a>

### 图片模型覆盖

每个 `imageModelOverrides` 键是图片模型的 ID。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `input` | `("text" \| "image")[]` |  |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 输入成本，美元/百万词元。 |
| `cost.output` | number |  | 输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `output` | `("text" \| "image")[]` |  | 输出模态。必须包含 "image"；"text" 表示模型也可以返回文本。 |

<a id="classifier-model-overrides"></a>

### 分类器模型覆盖

每个 `classifierModelOverrides` 键是决策模型的 ID。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `name` | string |  | 显示名称，也会被 --model 模式匹配。 |
| `input` | `("text" \| "image")[]` |  |  |
| `inputLimits` | [object](#input-limits) |  |  |
| `cost` | object |  |  |
| `cost.input` | number |  | 输入成本，美元/百万词元。 |
| `cost.output` | number |  | 输出成本，美元/百万词元。 |
| `cost.cacheRead` | number |  | 缓存读取成本，美元/百万词元。 |
| `cost.cacheWrite` | number |  | 缓存写入成本，美元/百万词元。 |
| `cost.imageOutput` | number |  | 图片输出成本，美元/百万词元，用于生成图片的模型。图片输出词元使用此费率，其余输出（文本和推理）使用 `output`。未设置表示图片词元按 `output` 计费。 |
| `cost.tiers` | `object[]` |  | 请求范围的价格层级。匹配的最高输入阈值适用于整个请求。 |
| `cost.tiers[].inputTokensAbove` | number |  | 必需。当请求总输入超过此词元数时使用此层级。 |
| `cost.tiers[].input` | number |  | 必需。输入成本，美元/百万词元。 |
| `cost.tiers[].output` | number |  | 必需。输出成本，美元/百万词元。 |
| `cost.tiers[].cacheRead` | number |  | 必需。缓存读取成本，美元/百万词元。 |
| `cost.tiers[].cacheWrite` | number |  | 必需。缓存写入成本，美元/百万词元。 |
| `headers` | object |  | 请求头。值像 apiKey 一样解析。 |
| `contextWindow` | number |  | 上下文窗口，单位为词元。 |
| `compat` | [object](#typesafe-system-one) |  | System One 分类器 API 的兼容性设置。 |

<a id="input-limits"></a>

## 输入限制

参见[描述模型输入和缓存](models.md#describe-model-input-and-caching)。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `maxRequestBytes` | integer |  | 最大序列化提供方请求大小，单位为字节。 |
| `images` | object |  |  |
| `images.resize` | object |  | 在将新图片放入对话历史之前应用的缓存安全调整大小配置。 |
| `images.resize.maxWidth` | integer |  |  |
| `images.resize.maxHeight` | integer |  |  |
| `images.resize.maxBytes` | integer |  | 最大 base64 编码载荷大小，单位为字节。 |
| `images.resize.jpegQuality` | integer |  |  |
| `images.maxPerMessage` | integer |  | 单个提供方消息中接受的最大图片数。 |
| `images.maxPerRequest` | integer |  | 单个提供方请求中接受的最大图片数。 |

<a id="compatibility"></a>

## 兼容性

`compat` 描述与 API 标准请求和响应行为中已经验证的差异。模型值逐字段覆盖模型提供方值。适用的字段取决于模型的 `api`。

### `openai-completions`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsStore` | boolean |  | 模型提供方是否支持 store 字段。默认：从 URL 自动检测。 |
| `supportsDeveloperRole` | boolean |  | 是否用 developer 角色而不是 system 发送推理模型的系统消息（系统提示词和对话中途系统消息）。默认：仅对 api.openai.com 为 true。 |
| `supportsReasoningEffort` | boolean |  | 模型提供方是否支持 reasoning_effort。默认：从 URL 自动检测。 |
| `supportsUsageInStreaming` | boolean | `true` | 模型提供方是否支持 stream_options.include_usage 以获取流式响应中的词元用量。 |
| `supportsFinishReason` | boolean | `true` | 流式响应是否包含 finish_reason。为 false 时，pi 在流结束时推断 stop 或 toolUse。 |
| `maxTokensField` | `"max_completion_tokens" \| "max_tokens"` |  | 用于最大词元数的字段。默认：从 URL 自动检测。 |
| `requiresToolResultName` | boolean |  | 工具结果是否需要 name 字段。默认：从 URL 自动检测。 |
| `requiresAssistantAfterToolResult` | boolean |  | 工具结果之后的用户消息是否需要中间的助手消息。默认：从 URL 自动检测。 |
| `requiresNonNullAssistantContent` | boolean |  | 没有文本的重放助手消息（例如仅工具调用消息）是否必须发送 "" 而不是 null 内容。默认：false。 |
| `requiresToolsWithToolHistory` | boolean |  | 当对话包含工具调用或工具结果时，不带工具的请求是否必须发送 "tools": []。Anthropic 前面的某些代理需要这一点，例如较旧的 LiteLLM 版本。默认：false，省略该字段。 |
| `requiresThinkingAsText` | boolean |  | 思考块是否必须转换为带 &lt;thinking> 分隔符的文本块。默认：从 URL 自动检测。 |
| `requiresReasoningContentOnAssistantMessages` | boolean |  | 启用推理时，所有重放的助手消息是否必须包含空的 reasoning_content 字段。默认：从 URL 自动检测。 |
| `thinkingFormat` | `"openai" \| "openrouter" \| "deepseek" \| "ant-ling" \| "together" \| "baseten" \| "zai" \| "qwen" \| "chat-template" \| "qwen-chat-template" \| "string-thinking"` |  | 推理或思考参数的格式。省略时，Pi 从提供方 URL 自动检测格式。"openai" 使用 reasoning_effort，"openrouter" 使用 reasoning.effort，"deepseek"（已弃用的别名："ant-ling"）使用 thinking.type 加上受支持时的 reasoning_effort，"together" 使用 reasoning.enabled 加上受支持时的 reasoning_effort，"baseten" 使用可配置的 chat_template_args 加上受支持时的 reasoning_effort，"zai" 使用 thinking.type，"qwen" 使用顶层 enable_thinking，"qwen-chat-template" 使用 chat_template_kwargs.enable_thinking 和 preserve_thinking，"chat-template" 使用可配置的 chat_template_kwargs，"string-thinking" 使用顶层 thinking。 |
| `chatTemplateKwargs` | object |  | 当 thinkingFormat 为 "chat-template" 时作为 chat_template_kwargs 发送的 Kwargs。对 pi 控制的值使用 $var 配合 "thinking.enabled"、"thinking.effort" 或 "thinking.budget"。 |
| `chatTemplateArgs` | object |  | 当 thinkingFormat 为 "baseten" 时作为 chat_template_args 发送的参数。对 pi 控制的值使用 $var 配合 "thinking.enabled"、"thinking.effort" 或 "thinking.budget"。 |
| `openRouterRouting` | object |  | OpenRouter 提供方路由偏好。控制 OpenRouter 将请求路由到哪些上游提供方。作为 OpenRouter API 请求体中的 provider 字段发送。参见 https://openrouter.ai/docs/guides/routing/provider-selection。 |
| `vercelGatewayRouting` | object |  | Vercel AI Gateway 路由偏好。控制网关将请求路由到哪些上游提供方。参见 https://vercel.com/docs/ai-gateway/models-and-providers/provider-options。 |
| `zaiToolStream` | boolean | `false` | z.ai 是否支持用于流式工具调用增量的顶层 tool_stream。 |
| `thinkingTokenBudgetField` | `"thinking_token_budget" \| "thinking_budget" \| "thinking_budget_tokens"` |  | 用于从 thinkingBudgets 限制推理词元的顶层请求字段。在这些端点上推理和答案共享 max_tokens。"thinking_token_budget" 是 vLLM，"thinking_budget" 是 Qwen、DashScope 或 SGLang，"thinking_budget_tokens" 是 llama.cpp。默认关闭，且不在生成的目录中设置。 |
| `supportsThinkingTokenBudget` | boolean | `false` | thinkingTokenBudgetField 的别名："thinking_token_budget"（vLLM）。优先使用 thinkingTokenBudgetField。 |
| `supportsOpenAIGrammarTools` | boolean | `false` | 模型提供方是否支持具有 Lark 或 regex 语法格式的 OpenAI 自定义工具。为 false 时，语法约束的工具回退为普通函数工具。生成的目录为有能力的模型启用它。 |
| `supportsMidConvoSystemMessages` | boolean | `false` | 确切的模型是否接受对话开始之后的 system 或 developer 消息。为 false 时，后续系统消息被折叠进开头的系统消息。生成的目录为已验证的模型启用它。 |
| `supportsMidConvoToolAdditions` | boolean | `false` | 系统消息是否可以在对话中途引入额外工具。需要 supportsMidConvoSystemMessages。生成的目录为有能力的模型启用它。 |
| `supportsStrictMode` | boolean | `false` | 模型提供方是否支持工具定义中的 strict 字段。生成的有能力的模型显式启用它。 |
| `cacheControlFormat` | `"anthropic"` |  | 提示词缓存的缓存控制约定。Anthropic 将 cache_control 标记应用于系统提示词、最后一个工具定义以及最后一条用户、助手或工具结果文本内容。 |
| `sendSessionAffinityHeaders` | boolean |  | 是否发送来自 options.sessionId 的会话亲和性数据。默认：OpenRouter 端点为 true，否则为 false。 |
| `sessionAffinityFormat` | `"openai" \| "openai-nosession" \| "openrouter"` |  | 会话亲和性头格式。openai 发送 session_id、x-client-request-id 和 x-session-affinity；openai-nosession 发送 x-client-request-id 和 x-session-affinity；openrouter 发送 x-session-id。不影响 prompt_cache_key。默认：自动检测。 |
| `promptCacheKeyMode` | `"auto" \| "enabled" \| "disabled"` |  | 控制 prompt_cache_key 请求字段。auto 在发往 api.openai.com，或在 supportsLongCacheRetention 为 true 且具有长缓存保留时发送；enabled 在缓存激活时始终发送（适用于兼容代理）；disabled 从不发送。默认：auto。 |
| `supportsLongCacheRetention` | boolean |  | 模型提供方是否支持长提示词缓存保留（根据格式为 prompt_cache_retention: "24h" 或 Anthropic 风格的 cache_control.ttl: "1h"）。默认：从模型提供方和 URL 自动检测。 |
| `vllmPriority` | number |  | 作为顶层 priority 请求字段发送的 vLLM 调度器优先级。较小的值更早处理，服务器默认值为 0。仅在 --scheduling-policy priority 时有意义。默认关闭，且不在生成的目录中设置。 |

### `openai-responses`

也适用于 `azure-openai-responses` 和 `openai-codex-responses`。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsDeveloperRole` | boolean | `true` | 模型提供方是否支持使用 developer 角色而不是 system。 |
| `supportsMidConvoSystemMessages` | boolean | `false` | 确切的模型是否接受对话开始之后的 developer 或 system 消息。为 false 时，后续系统消息被折叠进开头的系统消息。生成的目录为已验证的模型启用它。 |
| `sessionAffinityFormat` | `"openai" \| "openai-nosession" \| "openrouter"` |  | 会话亲和性头格式。openai 发送 session-id 和 x-client-request-id；openai-nosession 发送 x-client-request-id；openrouter 发送 x-session-id。不影响 prompt_cache_key。默认：自动检测。 |
| `promptCacheKeyMode` | `"auto" \| "enabled" \| "disabled"` |  | 控制 prompt_cache_key 请求字段。auto 和 enabled 在缓存激活时始终发送；disabled 从不发送，用于拒绝它的兼容代理。默认：auto。 |
| `supportsLongCacheRetention` | boolean | `true` | 模型提供方是否支持长提示词缓存保留。这在 GPT-5.6+ 上使用 prompt_cache_options.ttl: "30m"，在较早模型上使用 prompt_cache_retention: "24h"。 |
| `supportsStrictMode` | boolean |  | 模型提供方是否支持严格 JSON schema 函数工具。默认值因 API 而异；生成的 OpenAI 模型显式启用它。 |
| `supportsOpenAIGrammarTools` | boolean | `false` | 是否发出具有 Lark 或 regex 语法格式的 OpenAI 自定义工具。为 false 时，语法约束的工具回退为普通函数工具。生成的目录为有能力的模型启用它。 |
| `supportsAdditionalTools` | boolean | `false` | 模型是否支持消息锚定的 additional_tools 输入项。 |
| `supportsToolSearch` | boolean | `false` | 模型是否支持对话记录锚定添加的客户端执行工具搜索。 |
| `supportsExplicitPromptCacheMode` | boolean | `false` | 模型是否接受 prompt_cache_options。较旧的 OpenAI 模型拒绝该参数。 |
| `supportsMidConvoEffort` | boolean | `false` | 思考级别更改是否作为 configuration_update 输入项发送，而不是更改 reasoning.effort，以便更改时保留提示词缓存。由 openai-responses 和 openai-codex-responses API 使用，在 openai 提供方上使用 Sign in with ChatGPT 时被忽略。 |
| `supportsMaxOutputTokens` | boolean | `true` | 模型提供方是否接受 max_output_tokens。某些 Codex 协议网关拒绝它。 |

### `anthropic-messages`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsEagerToolInputStreaming` | boolean | `true` | 模型提供方是否接受每工具的 eager_input_streaming。为 false 时，Anthropic 提供方省略 tools[].eager_input_streaming，并为支持工具的请求发送旧版 fine-grained-tool-streaming-2025-05-14 beta 头。 |
| `supportsLongCacheRetention` | boolean | `true` | 模型提供方是否支持通过 cache_control.ttl 的 Anthropic 长缓存保留。 |
| `sendSessionAffinityHeaders` | boolean |  | 在启用缓存时是否从 options.sessionId 发送 x-session-affinity。使用会话亲和性进行提示词缓存路由的提供方（如 Fireworks）需要它；发往同一副本的请求可最大化缓存命中。默认：OpenRouter 端点为 true，否则为 false。 |
| `sessionAffinityFormat` | `"openrouter"` |  | 会话亲和性格式。openrouter 发送 x-session-id；未设置时发送 x-session-affinity。 |
| `supportsCacheControlOnTools` | boolean | `true` | 模型提供方是否支持工具定义上的 Anthropic 风格 cache_control 标记。为 false 时，从工具参数中省略 cache_control。某些 Anthropic 兼容提供方（如 Fireworks）不支持工具上的此字段，可能拒绝或忽略它。 |
| `supportsTemperature` | boolean | `true` | 模型是否接受 Anthropic temperature 请求字段。Claude Opus 4.7+ 拒绝非默认值。 |
| `forceAdaptiveThinking` | boolean | `false` | 是否无论模型 ID 如何都强制自适应思考（thinking.type: adaptive 加 output_config.effort）。需要自适应思考的内置模型在生成的元数据中设置它。自定义 Anthropic 兼容提供方可以对上游需要自适应格式的任何模型设为 true。在覆盖的内置模型上设为 false 以退出。 |
| `allowEmptySignature` | boolean | `false` | 是否重放空思考签名，而不是将思考转换为文本。 |
| `supportsStrictTools` | boolean | `false` | 模型提供方是否支持 Anthropic 严格工具模式。生成的 Anthropic 模型显式启用它。 |
| `supportsMidConvoEffort` | boolean | `false` | 确切的模型传输是否支持仅 effort 的系统消息和思考绑定控制。 |
| `supportsMidConvoSystemMessages` | boolean | `false` | 确切的模型是否接受对话内的 system 角色消息。为 false 时，后续系统消息被折叠进顶层系统提示词。 |
| `supportsMidConvoToolChanges` | boolean | `false` | 确切的模型是否接受对话中途的 tool_addition 和 tool_removal 块。需要 supportsMidConvoSystemMessages。 |
| `supportsMessageThreads` | boolean |  | 端点是否支持 Anthropic 消息线程，它让带会话 ID 的请求只发送新消息并从上一个回复继续。默认：baseUrl 在 api.anthropic.com 上为 true，否则为 false。对转发线程请求字段的网关设为 true。 |
| `allowedFallbackModels` | `object[]` |  | Anthropic 接受用于服务器端拒绝回退的模型，以及返回的回退响应的本地定价元数据。省略或为空时，调用方必须省略 fallbacks；Anthropic 对没有允许回退目标的模型拒绝该字段。 |

### `bedrock-converse-stream`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsStrictMode` | boolean | `false` | 模型是否支持 Bedrock 严格工具模式。 |
| `supportsReasoningReplay` | boolean | `true` | 模型是否接受较早助手消息的推理块。为 false 时，不发送较早的推理。生成的目录对 Kimi K3 模型禁用此字段，因为发送时它们在 Converse 上失败。 |

### `mistral-conversations`

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsMidConvoSystemMessages` | boolean | `false` | 确切的模型是否接受对话开始之后的系统消息。为 false 时，后续系统消息被折叠进开头的系统消息。 |
| `supportsStrictMode` | boolean | `false` | 模型是否支持严格（模式约束）函数工具。 |

### `google-generative-ai`

也适用于 `google-vertex`。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `supportsStrictMode` | boolean |  | 模型是否通过 Gemini 的 VALIDATED 函数调用模式强制执行严格工具。内置目录为 Gemini 3 及更高版本设置它。省略时：模型 ID 包含 gemini-3 或更高版本（例如 gemini-3-pro 或 vendor-gemini-4-argon）为 true，否则为 false。为以不含版本号的 ID 提供的 Gemini 3+ 模型（例如 gemini-helium）设为 true。 |
| `thinkingConfig` | `"level" \| "budget"` |  | 模型如何接受其思考设置。"level" 发送 thinkingConfig.thinkingLevel（Gemini 3 及更高版本、Gemma 4），"budget" 发送以词元计的 thinkingConfig.thinkingBudget（Gemini 2.5）。内置目录设置它。省略时：Gemini 3 Pro 或 Flash、Gemini 4 或更高版本、gemini-flash-latest、gemini-flash-lite-latest 和 Gemma 4 的模型 ID 为 "level"，否则为 "budget"。为以不含版本号的 ID 提供的 Gemini 3+ 模型（例如 gemini-helium）设为 "level"。 |
| `requiresToolCallId` | boolean |  | 函数调用和响应是否必须携带工具调用 ID。内置目录为 Gemini 3 及更高版本设置它。省略时：模型 ID 包含 gemini-3 或更高版本以及 claude-* 和 gpt-oss-* 模型为 true，否则为 false。为以不含版本号的 ID 提供的 Gemini 3+ 模型（例如 gemini-helium）设为 true。 |

<a id="typesafe-system-one"></a>

### `typesafe-system-one`

也适用于 `cloudflare-workers-ai-system-one`。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `imageInput` | `"assets" \| "images" \| "state-image-urls"` |  | 服务如何接收分类器图片。"assets" 发送 TypeSafe 的 assets 映射（PNG 和 JPEG）并从状态引用图片，TypeSafe 和 Workers AI 上的 Jev 期望这种方式。"images" 发送 Clef 的 data URL 图片列表（PNG、JPEG 和 WebP；模型的 inputLimits.images.maxPerRequest 限制数量），Workers AI 上的 Clef 期望这种方式。"state-image-urls" 将 image_url 部分放在状态之前，OpenRouter 期望这种方式；OpenRouter 会静默丢弃 assets。从模型提供方、baseUrl 和模型 ID 自动检测。分类器模型从模型提供方级 compat、其 models 条目和其 classifierModelOverrides 条目读取它。 |
| `sendImageOptInHeader` | boolean |  | 带图片的请求是否发送 TypeSafe-Danger-Zone-Images: true 头，TypeSafe 自己的 API 对其实验性图片输入要求该头。对于 typesafe-system-one API 默认为 true，除非模型被检测为 OpenRouter。 |