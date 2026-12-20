# 选择模型

对于内置模型提供方，从 `/login` 开始，然后用 `/model` 选择模型。只有当 Pi 尚未包含你需要的模型提供方或端点时，才使用自定义模型配置。

## 选择连接方式

| 你拥有 | 推荐设置 |
|---|---|
| 受支持的[订阅](subscriptions.md) | 通过 `/login` 登录 |
| 模型提供方的 API 密钥 | 通过 `/login` 存储或设置其环境变量 |
| 本地 GGUF 模型 | 将 Pi 连接到 llama.cpp 路由器 |
| OpenAI、Anthropic 或 Google 兼容端点 | 将其添加到 `models.json` |
| 具有自定义协议或认证流程的模型提供方 | 构建或安装模型提供方扩展 |

浏览[模型目录](https://pi.dev/models)了解当前的模型提供方、模型 ID、能力、上下文限制和价格。Pi 从捆绑的目录开始，并可以叠加来自 pi.dev 的较新目录数据。缓存的目录数据在离线时仍可用；运行 `pi update --models` 强制刷新。

<a id="authenticate"></a>

## 认证

运行 `/login` 并选择模型提供方。Pi 将凭据存储在 [`auth.json`](configuration.md#agent-directory) 中。运行 `/logout` 移除某个模型提供方的已存凭据。

你也可以通过模型提供方的环境变量提供 API 密钥。这在 CI 以及 Pi 不应写入凭据的其他环境中很有用。[模型提供方](providers.md)列出了变量和特定于提供方的设置。

配置了多个凭据来源时，Pi 优先使用运行时 `--api-key`，然后是已存的 `auth.json` 凭据、`models.json` 中的 `apiKey`，最后是该模型提供方的环境变量或环境中的云凭据。模型提供方扩展可以定义自己的认证行为。

请将 `auth.json` 和任何凭据命令保持私密。在你信任项目之后，项目设置和扩展可以在 Pi 进程内执行。从不受信任的目录加载配置之前，请审阅[安全](security.md)。

<a id="select-a-model"></a>

## 选择模型

运行 `/model` 搜索可用模型。选择器显示其模型提供方具有可用认证的模型。在某个模型上按 `Ctrl+S` 可将其保存为新会话的默认值。

运行 `/thinking` 选择当前模型的思考级别。在那里按 `Ctrl+S` 保存启动级别。Pi 将选项限制为所选模型支持的级别。

`Ctrl+P` 在可用模型之间循环。使用 `/scoped-models` 控制该循环并保存选择，或通过[设置](settings.md#model-cycling)配置模型模式。

会话会记录模型和思考级别的更改。恢复会话时会恢复它们，而不会更改新会话的默认值。

## 连接本地模型

Pi 直接与 llama.cpp 路由器集成。路由器发现 GGUF 文件并按需加载模型。Pi 的 `/llama` 命令管理路由器，`/model` 选择其已加载的模型之一。

服务器启动、模型布局、下载和连接排查请遵循[使用 llama.cpp 的本地模型](llama-cpp.md)。

对于 Ollama、LM Studio、vLLM、SGLang 和其他兼容服务器，请在 `models.json` 中[配置兼容端点](#configure-a-compatible-endpoint)。

<a id="configure-a-compatible-endpoint"></a>

## 配置兼容端点

当端点使用 Pi 已支持的 API 时，使用 [`models.json`](configuration.md#agent-directory)。这涵盖大多数 Ollama、LM Studio、vLLM、SGLang 和代理部署。

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        { "id": "qwen2.5-coder:7b" }
      ]
    }
  }
}
```

占位密钥使模型对 Pi 可用；Ollama 忽略它。对于需要认证的端点，`apiKey` 和请求头值可以使用 `$NAME` 或 `${NAME}` 环境插值、字面量值，或前导 `!command`。`$$` 和 `$!` 产生字面量 `$` 和 `!`。`models.json` 中的命令在请求时运行，Pi 不会缓存它们。

打开 `/model` 会重载该文件。`models` 条目会添加或替换该提供方上相同类型和 ID 的模型；除非设置了 `type`（参见[声明决策模型和图片模型](#declare-decision-and-image-models)），条目为聊天模型。使用 `modelOverrides` 更改现有内置或扩展提供的聊天模型的元数据，而不替换模型提供方的模型列表；图片和决策模型分别使用 `imageModelOverrides` 或 `classifierModelOverrides`。未知的覆盖 ID 会被忽略。

要让内置模型提供方经过代理，只需设置其 `baseUrl`。其模型和认证保持不变：

```json
{
  "providers": {
    "anthropic": { "baseUrl": "https://proxy.example.com/v1" }
  }
}
```

[模型配置](models-configuration.md)列出了每个字段。

<a id="describe-model-input-and-caching"></a>

### 描述模型输入和缓存

使用 `inputLimits.images.resize` 控制 Pi 在将新的图片附件、`read` 结果和工具结果图片存入对话历史之前如何编码它们：

```json
{
  "id": "vision-model",
  "input": ["text", "image"],
  "inputLimits": {
    "images": {
      "resize": {
        "maxWidth": 1568,
        "maxHeight": 1568,
        "maxBytes": 524288,
        "jpegQuality": 75
      }
    }
  }
}
```

`maxBytes` 限制 base64 编码后的载荷。省略的调整大小字段使用保守默认值：2000 × 2000 像素、编码后 4.5 MiB、JPEG 质量 80。图片只编码一次；更改模型不会重写历史图片。目录还可以用 `inputLimits.maxRequestBytes`、`images.maxPerMessage` 和 `images.maxPerRequest` 描述硬性请求限制，但 Pi 目前尚未据此重写或拒绝历史记录。

<a id="prompt-cache-lifetimes"></a>

使用 `promptCache` 声明模型提供方在 `short` 或 `long` 保留层级上尽力而为的缓存生命周期（秒）：

```json
{ "id": "claude-sonnet-5", "promptCache": { "short": 300, "long": 3600 } }
```

选择任何已发布范围中保守的一端。在活动层级没有生命周期的模型不符合缓存预热条件。`modelOverrides` 条目可以为内置或扩展模型（包括通过经过验证的代理访问的模型）设置 `inputLimits` 或 `promptCache`。参见 [`cacheWarming`](settings.md#model-and-thinking)。

### 映射思考级别

使用 `thinkingLevelMap` 选择 `/thinking` 提供哪些思考级别，以及 Pi 为每个级别发送什么提供方值：

```json
{
  "id": "reasoning-model",
  "reasoning": true,
  "thinkingLevelMap": { "minimal": null, "xhigh": "xhigh", "max": "max" }
}
```

字符串作为 effort 值发送给模型提供方，`null` 隐藏该级别。省略的级别使用模型提供方对 `off` 到 `high` 的默认值。`xhigh` 和 `max` 需要主动启用：只有当映射给它们一个字符串（且必须是模型提供方接受的值）时 Pi 才提供它们。请在 `models.json` 中、自定义模型上或内置模型的 `modelOverrides` 条目中设置该映射，而不是在 `settings.json` 中。

### 按思考级别配置采样

OpenAI 兼容 API 支持自由形式的 `samplingParams` 模型默认值和 `samplingParamsByThinkingLevel` 覆盖。后者使用 Pi 思考级别键（`off`、`minimal`、`low`、`medium`、`high`、`xhigh` 和 `max`），而不是 `thinkingLevelMap` 中的提供方值：

```json
{
  "id": "qwen-thinking-model",
  "reasoning": true,
  "samplingParams": {
    "temperature": 1.0,
    "top_p": 0.95
  },
  "samplingParamsByThinkingLevel": {
    "off": {
      "temperature": 0.7,
      "top_p": 0.8
    },
    "high": {
      "top_k": 20
    }
  }
}
```

Pi 先限制不受支持的思考级别，然后依次合并模型 `samplingParams`、生效级别的覆盖和请求级 `samplingParams`。后面的值按键胜出。缺少的级别继承模型默认值。`modelOverrides` 按键将每级别条目与基础模型合并。这些字段仅适用于 `openai-completions`、`openai-responses` 和 `azure-openai-responses`；其他 API 忽略它们。

兼容性设置应描述端点请求或响应行为中已经验证的差异。不要仅凭端点宣称兼容 OpenAI 或 Anthropic 就启用它们。

<a id="use-classifier-models"></a>

<a id="use-decision-models"></a>

## 使用决策模型

决策模型（在 Pi 的 API 中以 `classifier` 模型类型列出）不聊天。它们回答关于 JSON 状态的有类型问题：从几个选项中选择一个、回答是或否，或给出分数，每个都带有概率。Pi 包含来自这些提供方的 TypeSafe 的 Jev 模型、来自 Workers AI 和 OpenRouter 的 Cloudflare 的 Clef、Clef Flash 和 Clef Omni 模型、来自 Workers AI 的 Clef 2、通过 [Decisions API](https://developers.openai.com/api/docs/guides/decisions) 的 OpenAI GPT-6 Luna、通过 GitHub Copilot 的 GPT-6 Luna Decisions 和 Microsoft-Decision-1、通过 OpenCode Zen 和 Go 的 Gemini Decision 1 和 GPT-6 Luna Decision，以及 Baseten 的 bison-1、groundhog-1、elephant-1、mammoth-1 和 joey-1：

| 模型提供方 | 模型 ID | 认证 |
|---|---|---|
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` |
| `openrouter` | `typesafe/jev-1.13`, `typesafe/jev-1.14`, `~typesafe/jev-latest`, `cloudflare/clef`, `cloudflare/clef-flash`, `cloudflare/clef-omni` | `OPENROUTER_API_KEY` 或 `/login` |
| `cloudflare-workers-ai` | `typesafe/jev`, `typesafe/jev-1.14.0`, `@cf/cloudflare/clef-2`, `@cf/cloudflare/clef`, `@cf/cloudflare/clef-flash`, `@cf/cloudflare/clef-omni` | `CLOUDFLARE_API_KEY` 和 `CLOUDFLARE_ACCOUNT_ID` |
| `vercel-ai-gateway` | `typesafe-ai/jev` | `AI_GATEWAY_API_KEY` |
| `opencode` | `jev-1.13`, `jev-1.13-free`, `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `opencode-go` | `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` |
| `baseten` | `decision-models/baseten-bison-latest`, `decision-models/baseten-groundhog-latest`, `decision-models/baseten-elephant-9b-latest`, `decision-models/baseten-mammoth-27b-latest`, `decision-models/baseten-joey-2b-latest` | `BASETEN_API_KEY` |
| `github-copilot` | `gpt-6-luna-decisions`, `microsoft-decision-1` | `COPILOT_GITHUB_TOKEN` 或 `/login` |

[llama.cpp 路由器](llama-cpp.md#classification)上的聊天模型也会列在 `classifier` 模型类型下。

OpenAI 的 Decisions API 需要 API 密钥。使用 ChatGPT 凭据登录无法用于它，因此当 `openai` 通过 `/login` 登录时，即使设置了 `OPENAI_API_KEY`，`gpt-6-luna` 也不会列为可用；请退出 `openai` 以使用密钥。该 API 拒绝超过 922K 令牌的输入，但运行超过约五秒的请求（目前约为超过 600K 输入令牌）会因网关超时而失败。

账户可以使用哪些 GitHub Copilot 决策模型取决于其计划：Microsoft-Decision-1 仅限 Business 和 Enterprise，并且组织可以关闭模型。通过 `/login` 时，pi 只列出账户 Copilot 模型目录中的决策模型。通过 `COPILOT_GITHUB_TOKEN` 时，两者都会列出。

决策模型不出现在 `/model` 中。模型通过 [`codemode`](cli.md#enable-codemode) 工具访问它们，除非 MCP 服务器将其开启，否则该工具处于关闭状态。在[设置](settings.md#tools)中用 `"defaultTools": ["+codemode"]` 启用它。随后脚本用 `models.getAvailableOfType("classifier")` 列出决策模型，并调用 `models.classify(model, { state, questions })`：

```js
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const result = await models.classify(jev, {
  state: { message: "The change works, thanks." },
  questions: {
    approved: {
      type: "bool",
      instructions: "Does the user approve of the result?",
      criteria: { true: "Approval", false: "No approval" },
    },
  },
});
return result.answers;
```

[Codemode](codemode.md#classify)描述了问题和回答类型。

其 `input` 包含 `"image"` 的决策模型还会评判通过 `images` 传入的图片；其他决策模型对它们返回错误。图片输入适用于 GPT-6 Luna、`typesafe` 和 `cloudflare-workers-ai` 的 Jev、`cloudflare-workers-ai` 的 Clef、Baseten 模型，以及目录中列出图片输入的 OpenRouter 模型。Jev 接受 PNG 和 JPEG 图片，图片输入在 TypeSafe 自己的 API 上是实验性的。Clef 接受 PNG、JPEG 和 WebP 图片，Clef 2 每次请求最多 32 张，其他 Clef 模型为四张。`vercel-ai-gateway` 和 `opencode` 的 Jev 仅接受文本。

每个 System One 服务以其自身的请求格式接收图片，由模型的 `compat.imageInput` 设置。内置模型已设置它，因此覆盖提供方的 `baseUrl` 会保留它。代理其他服务决策模型的自定义提供方需在 `models.json` 的提供方级 `compat` 中设置它（参见 [System One 兼容性](models-configuration.md#typesafe-system-one)）。尤其是 OpenRouter 会以 TypeSafe 的格式应答而不报错，但会丢弃图片。

当服务报告令牌数时（所有 System One 服务都会），`result.usage` 携带它们及其费用。Pi 将脚本的 `classify()` 调用用量添加到 `codemode` 工具结果，因此它计入页脚和 `/session` 中的会话费用。费用使用模型的目录价格；没有目录价格的模型（例如 TypeSafe 直接的 `jev-latest`）报告令牌但不计费用。

扩展通过 `ctx.modelRegistry.classify()` 调用决策模型，无需 codemode。[虚拟模型](virtual-models.md#route-requests)可以使用它们来路由请求；参见 `jev-router.ts` 示例。

<a id="declare-decision-and-image-models"></a>

### 声明决策模型和图片模型

带 `"type": "classifier"` 的 `models.json` 条目声明决策模型，带 `"type": "image"` 的条目声明图片模型。它们需要自己的 `api`（提供方级 `api` 适用于聊天模型）以及来自条目或提供方的 base URL，除非它们替换提供方同类型同 ID 的模型（此时保留其 `api` 和 base URL）。聊天模型和决策模型可以共享 ID，例如一台服务器为两者提供相同权重时：

```json
{
  "providers": {
    "home": {
      "baseUrl": "http://localhost:4000/v1",
      "api": "openai-completions",
      "apiKey": "home",
      "models": [
        { "id": "gemma4" },
        { "type": "classifier", "id": "gemma4", "api": "typesafe-system-one", "contextWindow": 32768 }
      ]
    }
  }
}
```

早于决策和图片条目的 Pi 版本会忽略 `type`：它们把第二个条目读作聊天模型，从而替换第一个。

每个内置决策和图片 API 都适用于任何提供方：决策模型有 `typesafe-system-one`、`cloudflare-workers-ai-system-one`、`openai-decisions`、`llama-cpp-classify` 和 `pi-decision`，图片模型有 `openrouter-images`、`openrouter-chat-images` 和 `pi-image`。提供方自己对 API 的实现优先，例如 Cloudflare 的实现会填入账户 ID。使用其他模型类型内置 API 的条目会被拒绝，例如没有 `type` 的条目使用 `typesafe-system-one`。

`modelOverrides` 更改聊天模型。`imageModelOverrides` 和 `classifierModelOverrides` 更改图片和决策模型，因此相同 ID 的聊天模型和图片模型（例如 OpenRouter 的 `google/gemini-3-pro-image`）可以分别更改：

```json
{
  "providers": {
    "typesafe": {
      "classifierModelOverrides": { "jev-latest": { "name": "Jev", "inputLimits": { "images": { "maxPerRequest": 2 } } } }
    }
  }
}
```

<a id="use-image-models"></a>

## 使用图片模型

图片模型根据提示词和可选输入图片生成图片。Pi 列出 OpenRouter（例如 `google/gemini-2.5-flash-image` 和 `black-forest-labs/flux.2-pro`）和 Radius（为组织启用时）的图片模型；每个模型使用与其聊天模型相同的 API 密钥或 `/login` 凭据。

与决策模型一样，图片模型不出现在 `/model` 中；模型通过 [`codemode`](cli.md#enable-codemode) 工具访问它们。脚本用 `models.getAvailableOfType("image")` 列出它们，并调用 `models.generateImages(model, { input }, options?)`。结果的 `output` 包含 base64 图片块，`image()` 将其附加到 `codemode` 结果中，以便模型看到它们：

```js
const painter = await models.getModelOfType("image", "openrouter", "google/gemini-2.5-flash-image");
const result = await models.generateImages(
  painter,
  { input: [{ type: "text", text: "A red fox in the snow, watercolor" }] },
  { aspectRatio: "16:9", size: "2K" },
);
if (result.stopReason !== "stop") return result.errorMessage;
for (const block of result.output) if (block.type === "image") image(block);
```

`input` 也可以包含 `{ type: "image", data, mimeType }` 块，用于编辑或作为参考。与分类器调用一样，Pi 将脚本的图片调用用量添加到 `codemode` 工具结果。生成的图片不会保存到磁盘。[Codemode](codemode.md#generate-images) 描述了完整的 API。

扩展通过 `ctx.modelRegistry.generateImages()` 生成图片，无需 codemode。

## 添加自定义模型提供方

当模型提供方需要自定义流式传输、模型发现或认证行为时，使用扩展。扩展工作流程请参见[自定义模型提供方](custom-provider.md)。

## 故障排查

### 模型未出现

确认其模型提供方具有可用认证。自定义模型可以从 `models.json` 加载，但在 Pi 能解析凭据之前仍在 `/model` 中不可用。对于 llama.cpp，只有路由器当前已加载的模型会出现。

### 认证仅在一个 shell 中有效

检查密钥是否来自环境变量而不是 `auth.json`。环境变量必须存在于启动 Pi 的进程中。

### 登录在远程机器上打开浏览器

可用时完成模型提供方的无头认证流程。某些模型提供方允许你将最终重定向 URL 或授权代码粘贴回 Pi。参见[交互式认证](providers.md#authenticate-interactively)。

### 兼容端点拒绝请求

检查其在 `models.json` 中的 API 类型和兼容性设置。上游服务器必须支持相应的请求字段和行为。
