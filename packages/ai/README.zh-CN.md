> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-ai

统一的 LLM API，提供提供方集合、自动认证解析、词元与成本跟踪，以及简单的上下文持久化和会话中途向其他模型交接。

**注意**：聊天目录只包含支持工具调用（函数调用）的模型，因为这对于智能体工作流至关重要。图像和分类器目录使用各自操作特有的能力。

## 目录

- [支持的提供方](#supported-providers)
- [安装](#installation)
- [快速开始](#quick-start)
- [提供方与模型](#providers-and-models)
  - [提供方工厂](#provider-factories)
  - [所有内置提供方](#all-built-in-providers)
  - [查询模型](#querying-models)
  - [静态目录读取](#static-catalog-reads)
  - [动态提供方](#dynamic-providers)
- [认证](#auth)
  - [认证如何解析](#how-auth-resolves)
  - [转换请求头](#transforming-request-headers)
  - [客户端身份](#client-identity)
  - [凭据存储](#credential-store)
  - [环境变量](#environment-variables)
- [工具](#tools)
  - [定义工具](#defining-tools)
  - [处理工具调用](#handling-tool-calls)
  - [使用部分 JSON 流式传输工具调用](#streaming-tool-calls-with-partial-json)
  - [校验工具参数](#validating-tool-arguments)
  - [完整事件参考](#complete-event-reference)
- [图像输入](#image-input)
- [图像生成](#image-generation)
- [分类](#classification)
- [思考/推理](#thinkingreasoning)
  - [统一接口](#unified-interface-streamsimplecompletesimple)
  - [提供方特定选项](#provider-specific-options-streamcomplete)
  - [流式传输思考内容](#streaming-thinking-content)
- [停止原因](#stop-reasons)
- [遥测](#telemetry)
- [错误处理](#error-handling)
  - [中止请求](#aborting-requests)
  - [中止后继续](#continuing-after-abort)
  - [调试提供方载荷](#debugging-provider-payloads)
  - [观察提供方流事件](#observing-provider-stream-events)
- [自定义提供方](#custom-providers)
  - [createProvider()](#createprovider)
  - [直接调用 API 实现](#calling-api-implementations-directly)
  - [OpenAI 兼容性设置](#openai-compatibility-settings)
- [用于测试的 Faux 提供方](#faux-provider-for-tests)
- [跨提供方交接](#cross-provider-handoffs)
- [系统消息](#system-messages)
- [上下文序列化](#context-serialization)
- [浏览器用法](#browser-usage)
- [打包与 Tree Shaking](#bundling-and-tree-shaking)
- [OAuth 提供方](#oauth-providers)
  - [Vertex AI](#vertex-ai)
  - [CLI 登录](#cli-login)
  - [编程式 OAuth](#programmatic-oauth)
- [从旧全局 API 迁移](#migrating-from-the-old-global-api)
- [开发](#development)
- [许可证](#license)

## 支持的提供方 <a id="supported-providers"></a>

- **OpenAI**（包括 Decisions 分类器 API）
- **Ant Ling**
- **Azure OpenAI (Responses)**
- **OpenAI Codex**（ChatGPT Plus/Pro 订阅，需要 OAuth，见下文）
- **Radius**（API 密钥或 OAuth，带动态刷新的网关目录）
- **TypeSafe**（System One 分类器 API）
- **DeepSeek**
- **NVIDIA NIM**
- **Anthropic**
- **Google**
- **Vertex AI**（通过 Vertex AI 使用 Gemini）
- **Mistral**
- **Groq**
- **Cerebras**
- **Cloudflare AI Gateway**
- **Cloudflare Workers AI**
- **xAI**
- **OpenRouter**
- **Vercel AI Gateway**
- **ZAI Coding Plan（全球）**（另有中国提供方）
- **MiniMax**（另有中国提供方）
- **Together AI**
- **Baseten**
- **Hugging Face**
- **Moonshot AI**（另有中国提供方）
- **GitHub Copilot**（需要 OAuth，见下文）
- **Amazon Bedrock**
- **OpenCode Zen**
- **OpenCode Go**
- **Fireworks**（使用 OpenAI 和 Anthropic 兼容 API）
- **Kimi For Coding**（Moonshot AI 订阅端点，使用 Anthropic 兼容 API）
- **Meta**（Model API，使用 OpenAI Responses 兼容 API）
- **Qwen Token Plan**（独立的团队版和个人版提供方，各自有一个中国提供方）
- **Xiaomi MiMo**（默认使用 API 计费端点，另有面向 `cn`/`ams`/`sgp` 区域的独立 Token Plan 提供方）
- **任何 OpenAI 兼容 API**：Ollama、vLLM、LM Studio 等。

## 安装 <a id="installation"></a>

```bash
npm install @earendil-works/pi-ai
```

工具参数是 JSON Schema。示例使用 `@earendil-works/pi-schema` 构建它们，该库也为参数提供类型（`npm install @earendil-works/pi-schema`）；TypeBox schema 和纯 JSON Schema 对象同样可用。

## 快速开始 <a id="quick-start"></a>

你构建一个由提供方组成的 `Models` 集合，并通过它进行流式传输。最快的开始方式是注册所有内置提供方；关心打包体积的应用则注册单独的提供方（见[提供方工厂](#provider-factories)和[打包与 Tree Shaking](#bundling-and-tree-shaking)）。

```typescript
import { type Context, type Tool } from '@earendil-works/pi-ai';
import { builtinModels } from '@earendil-works/pi-ai/providers/all';
import { obj, opt, str } from '@earendil-works/pi-schema';

// 注册了所有内置提供方的 Models 集合
const models = builtinModels();

// 针对该集合的同步查找
const model = models.getModel('openai', 'gpt-4o-mini')!;

// 使用 JSON Schema 定义工具；pi-schema 的构建器也为参数提供类型
const tools: Tool[] = [{
  name: 'get_time',
  description: 'Get the current time',
  parameters: obj({
    timezone: opt(str({ description: 'Optional timezone (e.g., America/New_York)' }))
  })
}];

// 构建对话上下文（易于序列化，并可在模型之间传递）
const context: Context = {
  systemPrompt: 'You are a helpful assistant.',
  messages: [{ role: 'user', content: 'What time is it?', timestamp: Date.now() }],
  tools
};

// 选项 1：使用所有事件类型进行流式传输。
// 认证通过提供方解析（这里从环境变量读取 OPENAI_API_KEY）。
const s = models.stream(model, context);

for await (const event of s) {
  switch (event.type) {
    case 'start':
      console.log(`Starting with ${event.partial.model}`);
      break;
    case 'text_start':
      console.log('\n[Text started]');
      break;
    case 'text_delta':
      process.stdout.write(event.delta);
      break;
    case 'text_end':
      console.log('\n[Text ended]');
      break;
    case 'thinking_start':
      console.log('[Model is thinking...]');
      break;
    case 'thinking_delta':
      process.stdout.write(event.delta);
      break;
    case 'thinking_end':
      console.log('[Thinking complete]');
      break;
    case 'toolcall_start':
      console.log(`\n[Tool call started: index ${event.contentIndex}]`);
      break;
    case 'toolcall_delta':
      // 部分工具参数正在流式传输
      const partialCall = event.partial.content[event.contentIndex];
      if (partialCall.type === 'toolCall') {
        console.log(`[Streaming args for ${partialCall.name}]`);
      }
      break;
    case 'toolcall_end':
      console.log(`\nTool called: ${event.toolCall.name}`);
      console.log(`Arguments: ${JSON.stringify(event.toolCall.arguments)}`);
      break;
    case 'done':
      console.log(`\nFinished: ${event.reason}`);
      break;
    case 'error':
      console.error(`Error: ${event.error.errorMessage}`);
      break;
  }
}

// 流式传输后获取最终消息，并将其加入上下文
const finalMessage = await s.result();
context.messages.push(finalMessage);

// 如果有工具调用则处理它们
const toolCalls = finalMessage.content.filter(b => b.type === 'toolCall');
for (const call of toolCalls) {
  const result = call.name === 'get_time'
    ? new Date().toLocaleString('en-US', {
        timeZone: call.arguments.timezone || 'UTC',
        dateStyle: 'full',
        timeStyle: 'long'
      })
    : 'Unknown tool';

  // 将工具结果加入上下文（支持文本和图像）
  context.messages.push({
    role: 'toolResult',
    toolCallId: call.id,
    toolName: call.name,
    content: [{ type: 'text', text: result }],
    isError: false,
    timestamp: Date.now()
  });
}

// 如果有工具调用则继续
if (toolCalls.length > 0) {
  const continuation = await models.complete(model, context);
  context.messages.push(continuation);
  console.log('After tool execution:', continuation.content);
}

console.log(`Total tokens: ${finalMessage.usage.input} in, ${finalMessage.usage.output} out`);
console.log(`Cost: $${finalMessage.usage.cost.total.toFixed(4)}`);

// 选项 2：不流式传输，直接获取完整响应
const response = await models.complete(model, context);

for (const block of response.content) {
  if (block.type === 'text') {
    console.log(block.text);
  } else if (block.type === 'toolCall') {
    console.log(`Tool: ${block.name}(${JSON.stringify(block.arguments)})`);
  }
}
```

当 `usage.cost.total` 是提供方报告的计费成本时，`usage.cost.totalFromProvider` 为 `true`；当它根据模型目录费率估算时，为 `false`。缺少该值（例如在此字段出现之前记录的会话）同样意味着 `false`。

本 README 其余代码片段假设已按此方式设置 `models` 集合（并注册了相关提供方）。

`usage.cost.total` 是最佳可用总成本。对于 OpenRouter 聊天响应，它使用 OpenRouter 报告的成本，包括 OpenRouter 费用和 BYOK 请求的上游推理成本。当提供方计费数据不可用或无效时，它会回退到模型目录费率。`input`、`output`、`cacheRead` 和 `cacheWrite` 成本组成部分仍为目录估算值，其总和可能不等于提供方报告的总计。

## 提供方与模型 <a id="providers-and-models"></a>

**提供方**是运行时单元：它拥有自己的模型目录、认证（API 密钥解析、OAuth 流程）和流式传输行为。`Models` 集合持有提供方，并将每个请求路由到拥有该模型的提供方。

提供方内部共享 **API 实现**（线协议）：Anthropic 模型使用 `anthropic-messages`，OpenAI 使用 `openai-responses`，而 xAI、Groq、Cerebras、OpenRouter 及大多数其他提供方共享 `openai-completions`。混合 API 提供方（GitHub Copilot、OpenCode Zen）按模型分发。

### 提供方工厂 <a id="provider-factories"></a>

对于只需要特定提供方的应用，每个内置提供方都有一个工厂，每个都是仅拉取该提供方目录的子路径导入：

```typescript
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';
import { openrouterProvider } from '@earendil-works/pi-ai/providers/openrouter';
import { amazonBedrockProvider } from '@earendil-works/pi-ai/providers/amazon-bedrock';
// ...支持的提供方列表中每个提供方一个模块

const models = createModels();
models.setProvider(anthropicProvider());
models.setProvider(openrouterProvider());
```

提供方工厂导入其模型目录和一个懒加载的 API 包装器。它们不导入其他提供方。通过打包器代码拆分，SDK 实现（`@anthropic-ai/sdk`、`openai`、`@google/genai` 等）保留在懒加载分块中，在首次请求该 API 的模型时加载。

### 所有内置提供方 <a id="all-built-in-providers"></a>

对于想要全部功能的应用（如快速开始）：

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels(); // 注册了所有内置提供方的 Models 集合
```

这会导入所有目录和每个内置提供方工厂。它是重量级的显式入口。`builtinModels()` 接受与 `createModels()` 相同的选项（`credentials`、`authContext`）；`builtinProviders()` 返回提供方数组，如果你想在自己的集合中注册它们。

### 查询模型 <a id="querying-models"></a>

读取是同步的，并返回最近已知的列表：

```typescript
const providers = models.getProviders();           // 已注册的 Provider 对象
const provider = models.getProvider('anthropic');  // 一个提供方

const all = models.getModels();                    // 各提供方的所有聊天模型
const anthropicModels = models.getModels('anthropic');
const model = models.getModel('anthropic', 'claude-sonnet-4-5');

for (const m of anthropicModels) {
  console.log(`${m.id}: ${m.name}`);
  console.log(`  API: ${m.api}`);
  console.log(`  Context: ${m.contextWindow} tokens`);
  console.log(`  Vision: ${m.input.includes('image')}`);
  console.log(`  Reasoning: ${m.reasoning}`);
}
```

不带类型限定的读取 `getModels()`/`getModel()`/`getAvailable()` 返回可与 `stream()` 一起使用的聊天模型（`Model<Api>`）。`*OfType` 读取返回单一模型类型，`getAllModels()`/`getAllAvailable()` 以 `AnyModel` 返回所有类型：

```typescript
const images = models.getModelsOfType('image', 'openrouter');           // ImageModel[]
const flux = models.getModelOfType('image', 'openrouter', 'black-forest-labs/flux.2-pro');
const jev = models.getModelOfType('classifier', 'typesafe', 'jev-latest');
const availableImages = await models.getAvailableOfType('image');
const everything = models.getAllModels();                               // AnyModel[]
```

模型的 `type` 决定哪种操作接受它：聊天模型进行流式传输，`type: "image"` 模型生成图像，`type: "classifier"` 模型对结构化状态进行分类。`type` 在聊天模型上是可选的，因此没有 `type` 的模型就是聊天模型。不要直接比较 `type`；使用 `isModelType()` 缩小混合列表，或使用 `getModelType()` 读取有效类型：

```typescript
import { isModelType } from '@earendil-works/pi-ai';

for (const model of models.getAllModels()) {
  if (isModelType(model, 'image')) {
    // model: ImageModel<ImageApi>
  }
}
```

ID 在每个提供方和每种类型内唯一；一个上游模型可能为不同操作设有独立条目。在提供方上，`getModels()` 返回聊天模型，可选的 `getAllModels()` 返回每种类型；只有聊天模型的提供方可以省略它。

动态列出的聊天模型类型为 `Model<Api>`。当你需要特定 API 的选项类型时，使用 `hasApi()` 守卫缩小类型：

```typescript
import { hasApi } from '@earendil-works/pi-ai';

const m = models.getModel('anthropic', 'claude-sonnet-4-5');
if (m && hasApi(m, 'anthropic-messages')) {
  // m: Model<'anthropic-messages'> — 流选项完全类型化
  models.stream(m, context, { thinkingEnabled: true, thinkingBudgetTokens: 2048 });
}
```

### 静态目录读取 <a id="static-catalog-reads"></a>

对于想要生成的内置目录并具有完整字面量类型（提供方和模型 ID 可自动补全）、且独立于任何集合的工具：

```typescript
import {
  getAllBuiltinModels,
  getBuiltinClassifierModel,
  getBuiltinClassifierModels,
  getBuiltinImageModel,
  getBuiltinImageModels,
  getBuiltinModel,
  getBuiltinModels,
  getBuiltinProviders,
} from '@earendil-works/pi-ai/providers/all';

const model = getBuiltinModel('openai', 'gpt-4o-mini'); // 类型为 Model<'openai-responses'>
const radius = getBuiltinModel('radius', 'deepseek-v4.1-flash');   // 类型为 Model<'pi-messages'>
const flux = getBuiltinImageModel('openrouter', 'black-forest-labs/flux.2-pro');
const jev = getBuiltinClassifierModel('typesafe', 'jev-latest');
const providers = getBuiltinProviders();
const openrouterChat = getBuiltinModels('openrouter');        // Model[]
const openrouterImages = getBuiltinImageModels('openrouter'); // ImageModel[]
const typesafeClassifiers = getBuiltinClassifierModels('typesafe'); // ClassifierModel[]
const openrouterAll = getAllBuiltinModels('openrouter');      // AnyModel[]
```

### 动态提供方 <a id="dynamic-providers"></a>

提供方可以拥有动态模型列表（llama.cpp 服务器、实时 OpenRouter 列表）。读取保持同步；获取是显式的异步动词：

```typescript
// getModels() 返回最近已知的列表（首次刷新前为空）
await models.refresh({ providers: ['llamacpp'] }); // 刷新一个提供方
await models.refresh();                            // 并发刷新所有提供方，尽力而为
const fresh = models.getModel('llamacpp', 'qwen3-30b');
```

静态内置提供方的 `refresh()` 是空操作。Radius 既是静态的也是动态的：它随包提供公共 `radius.pi.dev` 目录以支持同步 API 查找，然后在使用已配置认证刷新时覆盖已缓存和新获取的 `/v1/config` 模型。关于构建动态提供方，见 [createProvider()](#createprovider)。

## 认证 <a id="auth"></a>

每个提供方拥有自己的认证：API 密钥如何解析（存储的凭据、环境变量、AWS 配置文件或 gcloud ADC 等环境来源），以及在支持的情况下，OAuth 登录/刷新流程。

### 认证如何解析 <a id="how-auth-resolves"></a>

当你调用 `models.stream()` 时，集合通过拥有该模型的提供方解析认证，并将其合并到请求中。显式的每请求值始终优先：

```typescript
// 通过提供方解析（环境变量、存储的凭据、OAuth 令牌）：
await models.complete(model, context);

// 显式密钥优先于提供方会解析的任何内容：
await models.complete(model, context, { apiKey: 'sk-explicit' });
```

你可以在不发请求的情况下检查解析结果。传入提供方 ID 以获取提供方范围的认证，或传入模型以包含其静态的 `model.headers`：

```typescript
const providerAuth = await models.getAuth(model.provider);
const modelAuth = await models.getAuth(model);

if (modelAuth) {
  console.log(`configured via ${modelAuth.source}`); // 例如 "ANTHROPIC_API_KEY"、"OAuth"、"stored credential"
  console.log(modelAuth.auth.headers);              // 提供方认证头 + model.headers
} else {
  console.log('not configured');
}
```

两个重载都会解析凭据，必要时刷新过期的 OAuth，并可能返回从认证派生的 `apiKey`、`headers` 或 `baseUrl`。对于未配置的提供方，`getAuth()` 解析为 `undefined`；当内容确实损坏时，它会以 `ModelsError` 拒绝（`"oauth"`：令牌刷新失败，凭据保留以便重新登录；`"auth"`：密钥解析或凭据存储失败）。请求路径会将相同的失败作为流错误呈现。

`getAuth()`、`checkAuth()`、`getAvailable()`、login 和 logout 通过其现有选项或交互对象接受可选的调用方取消操作；未提供信号时保持无超时。提供方的 `login`、`ApiKeyAuth.check`、`ApiKeyAuth.resolve` 和 `OAuthAuth.refresh` 实现始终接收具体信号，并必须对阻塞工作遵守该信号。

### 转换请求头 <a id="transforming-request-headers"></a>

`Models.stream()`、`complete()`、`streamSimple()` 和 `completeSimple()` 接受仅属于 Models 的 `transformHeaders` 选项。它在提供方认证、`model.headers` 和显式 `options.headers` 合并之后，但在提供方分发之前运行一次：

```typescript
const response = await models.completeSimple(model, context, {
  headers: { "X-Client": "my-app" },
  transformHeaders: async (headers) => ({
    ...headers,
    "X-Request-ID": crypto.randomUUID(),
  }),
});
```

顺序如下：

```text
提供方认证头 -> model.headers -> 显式 options.headers -> transformHeaders -> Provider.stream*()
```

头名称按不区分大小写的方式合并。显式头覆盖认证/模型头，而转换函数拥有最终控制权；为某个头返回 `null` 会抑制支持删除的底层默认值。

`transformHeaders` 属于 `Models`，而不属于 `Provider`。`Models` 实现必须使用它，并在调用 `Provider.stream*()` 之前将其移除。提供方实现继续接收普通的 `ApiStreamOptions` 或 `SimpleStreamOptions`，从不自行处理该转换。使用此选项，而不是在 `stream*()` 之前调用 `getAuth(model)`，后者会解析两次请求认证。

### 客户端身份 <a id="client-identity"></a>

`identity` 控制请求如何向提供方标识调用应用。在 `createModels()` 上将其设置为默认值，或按请求设置；请求的字段会逐字段覆盖 `Models` 默认值：

```typescript
const models = createModels({
  identity: {
    userAgent: 'detailed',
    version: '2.1.0',
    attribution: { name: 'my-app', url: 'https://my-app.example', categories: ['cloud-agent'] },
  },
});

await models.completeSimple(model, context, { identity: { attribution: null } });
```

- `userAgent`：`"detailed"`（默认）发送 `pi/<version> (<platform>; <runtime>; <arch>) <client>`，`"short"` 发送 `pi <client>`，`{ custom: "..." }` 发送给定值。在 Bedrock 上，该值会追加到 AWS SDK 的用户代理。
- `version`：详细 `User-Agent` 中的版本。默认：pi-ai 的版本。
- `client`：追加到 `"detailed"` 和 `"short"` `User-Agent` 值末尾的产品词元：一个不带空格的词元，可选带版本（`my-app`、`my-app/1.2`）。空字符串不追加任何内容。默认：`"pi-ai"`。
- `attribution`：提供方归因头。缺失（默认）或 `null` 不发送任何内容；`null` 还会关闭合并身份中的归因。`{ name, url, categories? }` 映射到各提供方的头：
  - OpenRouter：`HTTP-Referer: <url>`（应用在 OpenRouter 排名中的身份，按来源分组）、`X-OpenRouter-Title: <name>` 和 `X-OpenRouter-Categories`（逗号分隔）。
  - NVIDIA NIM：`X-BILLING-INVOKE-ORIGIN: <name>`，首字母大写。
  - OpenCode：`x-opencode-client: <name>`。

  `PI_ATTRIBUTION` 是 pi 的归因：`{ name: "pi", url: "https://pi.dev", categories: ["cli-agent"] }`。

身份头是低于提供方、模型和请求头的默认值，因此已配置的头优先，而请求头中的 `null` 会移除某个头。发送固定客户端身份的提供方（例如 GitHub Copilot 和 Anthropic OAuth）保持不变。`withClientIdentity(models, identity)` 返回一个 `Models`（或 `MutableModels`）的包装器，其请求使用 `identity` 覆盖创建 `Models` 时的身份，适用于从宿主接收 `Models` 的库。`identity` 是纯 JSON，因此可以与其他请求选项一起持久化。

### 凭据存储 <a id="credential-store"></a>

存储的凭据（交互输入的 API 密钥、OAuth 令牌）位于 `CredentialStore` 中——每个提供方一个带类型标签的凭据。pi-ai 提供内存默认实现；应用可以注入持久存储：

```typescript
import { createModels, type CredentialStore } from '@earendil-works/pi-ai';

const models = createModels({ credentials: myFileBackedStore });
// builtinModels() 接受相同选项：
// const models = builtinModels({ credentials: myFileBackedStore });
```

契约很小：`read(providerId)`、`list()` 返回非秘密的 `{ providerId, type }` 元数据、`modify(providerId, fn)`（唯一的写入路径——序列化的读-改-写）以及 `delete(providerId)`。每个操作都接受可选的取消选项。枚举不得解析秘密或执行已配置的密钥命令。OAuth 令牌刷新在 `modify` 内运行，因此并发请求和进程不会重复刷新已轮换的令牌。存储的凭据*拥有*其提供方：只有在未存储任何内容时才查询环境变量，刷新失败绝不会静默回退到环境变量密钥。

API 密钥凭据使用与 pi 的 `auth.json` 相同的判别字段，并可携带提供方范围的 env/config 值：

```typescript
const credential = {
  type: 'api_key',
  key: '...',
  env: {
    CLOUDFLARE_ACCOUNT_ID: 'account-id',
    CLOUDFLARE_GATEWAY_ID: 'gateway-id'
  }
} as const;
```

### 环境变量 <a id="environment-variables"></a>

内置提供方解析这些环境变量（Node.js；在浏览器中请显式传入 `apiKey`）：

| 提供方 | 环境变量 |
|----------|------------------------|
| OpenAI | `OPENAI_API_KEY` |
| Ant Ling | `ANT_LING_API_KEY` |
| Azure OpenAI | `AZURE_OPENAI_API_KEY` + `AZURE_OPENAI_BASE_URL`（例如 `https://{resource}.ai.azure.com`）或 `AZURE_OPENAI_RESOURCE_NAME`。支持 `*.openai.azure.com`、`*.cognitiveservices.azure.com` 和 `*.ai.azure.com`；根端点会自动规范化到 `/openai/v1`。可选：`AZURE_OPENAI_API_VERSION`（默认 `v1`）、`AZURE_OPENAI_DEPLOYMENT_NAME_MAP`。 |
| Anthropic | `ANTHROPIC_API_KEY` 或 `ANTHROPIC_OAUTH_TOKEN` |
| Radius | `RADIUS_API_KEY` |
| TypeSafe | `TYPESAFE_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY` |
| Google | `GEMINI_API_KEY` |
| Vertex AI | `GOOGLE_CLOUD_API_KEY` 或 `GOOGLE_CLOUD_PROJECT`（或 `GCLOUD_PROJECT`）+ `GOOGLE_CLOUD_LOCATION` + ADC |
| Mistral | `MISTRAL_API_KEY` |
| Groq | `GROQ_API_KEY` |
| Cerebras | `CEREBRAS_API_KEY` |
| Cloudflare AI Gateway | `CLOUDFLARE_API_KEY` + `CLOUDFLARE_ACCOUNT_ID` + `CLOUDFLARE_GATEWAY_ID` |
| Cloudflare Workers AI | `CLOUDFLARE_API_KEY` + `CLOUDFLARE_ACCOUNT_ID` |
| xAI | `XAI_API_KEY` |
| Fireworks | `FIREWORKS_API_KEY` |
| Together AI | `TOGETHER_API_KEY` |
| Baseten | `BASETEN_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Vercel AI Gateway | `AI_GATEWAY_API_KEY` |
| ZAI Coding Plan（全球） | `ZAI_API_KEY` |
| ZAI Coding Plan（中国） | `ZAI_CODING_CN_API_KEY` |
| MiniMax（全球） | `MINIMAX_API_KEY` |
| MiniMax（中国） | `MINIMAX_CN_API_KEY` |
| Moonshot AI / Moonshot AI（中国） | `MOONSHOT_API_KEY` |
| Hugging Face | `HF_TOKEN` |
| OpenCode Zen / OpenCode Go | `OPENCODE_API_KEY` |
| Kimi For Coding | `KIMI_API_KEY` |
| Meta | `META_API_KEY` |
| Qwen Token Plan（团队） | `QWEN_TOKEN_PLAN_TEAM_API_KEY` |
| Qwen Token Plan（个人） | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY` |
| Qwen Token Plan（团队，中国） | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY` |
| Qwen Token Plan（个人，中国） | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |
| Xiaomi MiMo（API 计费） | `XIAOMI_API_KEY` |
| Xiaomi MiMo Token Plan（中国） | `XIAOMI_TOKEN_PLAN_CN_API_KEY` |
| Xiaomi MiMo Token Plan（阿姆斯特丹） | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` |
| Xiaomi MiMo Token Plan（新加坡） | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |
| GitHub Copilot | `COPILOT_GITHUB_TOKEN` |

Qwen Token Plan 在每个区域都有一个团队和一个个人（Personal）提供方；每个仅暴露其订阅所记录的模型。请设置你的方案对应的密钥变量。
存储的凭据仍保持提供方范围，因此请将密钥保存在你注册的提供方 ID 下。

Amazon Bedrock 解析环境中的 AWS 凭据（`AWS_PROFILE`、访问密钥对、`AWS_BEARER_TOKEN_BEDROCK`、ECS 任务角色、Web 身份令牌）；其由提供方拥有的登录流程支持 bearer 令牌、AWS 配置文件和现有凭据链。Vertex AI 解析显式密钥，或 gcloud Application Default Credentials 加项目/位置，并提供用于 API 密钥、ADC 和服务账号文件的提供方自有登录流程。

## 工具 <a id="tools"></a>

工具让 LLM 能够与外部系统交互。工具的 `parameters` 是一个 JSON Schema 对象：可用 `@earendil-works/pi-schema` 的构建器构建（它还可通过 `Static` 为参数提供类型）、使用 TypeBox，或手写。`validateToolCall()` 和 `validateToolArguments()` 使用 pi-schema 进行校验，先强制转换宽松类型的参数（数字字符串、`"true"`、数组的单个值、省略的可选属性用 `null`）。Schema 是纯 JSON，因此可与上下文的其余部分一起序列化。

### 定义工具 <a id="defining-tools"></a>

```typescript
import { type Tool, StringEnum } from '@earendil-works/pi-ai';
import { arr, obj, str } from '@earendil-works/pi-schema';

// 使用 pi-schema 的构建器定义工具参数
const weatherTool: Tool = {
  name: 'get_weather',
  description: 'Get current weather for a location',
  parameters: obj({
    location: str({ description: 'City name or coordinates' }),
    units: StringEnum(['celsius', 'fahrenheit'], { default: 'celsius' })
  })
};

// 注意：StringEnum 生成 { type: "string", enum: [...] }，每个提供方都接受，
// 包括拒绝 anyOf/const 模式的 Google

const bookMeetingTool: Tool = {
  name: 'book_meeting',
  description: 'Schedule a meeting',
  parameters: obj({
    title: str({ minLength: 1 }),
    startTime: str({ format: 'date-time' }),
    endTime: str({ format: 'date-time' }),
    attendees: arr(str({ format: 'email' }), { minItems: 1 })
  })
};
```

### 工具的受约束采样 <a id="constrained-sampling-for-tools"></a>

工具可以选择启用提供方侧受约束采样。对于 JSON schema 工具，`strict: 'prefer'` 在支持时使用提供方侧严格 schema 约束，否则回退到普通工具调用。`strict: 'require'` 在活动提供方/模型无法遵守时使请求失败。设置 `constrainedSampling: false` 可显式退出；其行为与省略该字段相同。

```typescript
const strictTool: Tool = {
  name: 'edit_file',
  description: 'Edit a file',
  parameters: obj({ path: str(), content: str() }), // obj() 是封闭的：additionalProperties: false
  constrainedSampling: { type: 'json_schema', strict: 'prefer' }
};
```

严格 JSON-schema 受约束采样支持 OpenAI、Anthropic、受支持的 Amazon Bedrock Converse 模型、Mistral，以及通过 Google Generative AI 和 Vertex 适配器的 Gemini 3 工具调用。Google 使用 `VALIDATED` 函数调用模式（显式请求时为 `ANY`）；较早的 Gemini 版本对 `strict: 'prefer'` 回退，并拒绝 `strict: 'require'`，因为它们不强制必需参数。Gemini 3+ 通过模型 ID 中任意位置的 `gemini-3` 或更高版本检测；以不带该版本的 ID 提供的自定义 Google 模型可以设置 `compat.supportsStrictMode`。Bedrock 严格工具能力从模型结构化输出元数据生成；自定义 Bedrock 模型可覆盖 `compat.supportsStrictMode`。OpenAI Responses 和 Chat Completions 还可以发出受语法约束的自定义工具，支持 OpenAI Lark 或 regex 语法变体。如果提供多个 OpenAI 变体，Lark 优先于 regex。仅当活动模型支持语法工具时才会强制语法约束；否则工具回退到普通函数/JSON-schema 处理。语法工具能力是模型元数据：生成的目录为通过 OpenAI 自定义工具的端点上的 GPT-5+ 模型设置 `compat.supportsOpenAIGrammarTools`（OpenAI、OpenAI Codex、Azure OpenAI Responses、GitHub Copilot、opencode 和 Cloudflare AI Gateway）。OpenAI 对 GPT-5 之前的模型拒绝 `type: "custom"` 工具，而规范化工具 schema 的网关（例如 OpenRouter）会将其破坏，因此该标志在其他地方保持关闭。自定义模型定义可以通过 `compat` 选择启用。支持语法的模型会拒绝没有非空受支持变体的语法配置。原生语法工具必须具有恰好一个必需字符串属性的对象参数 schema：

```typescript
const patchTool: Tool = {
  name: 'apply_patch',
  description: 'Apply a patch',
  parameters: obj({ input: str() }),
  constrainedSampling: {
    type: 'grammar',
    variants: {
      openai_lark: 'start: /.+/s'
    }
  }
};
```

### 处理工具调用 <a id="handling-tool-calls"></a>

工具结果使用内容块，可以同时包含文本和图像：

```typescript
import { readFileSync } from 'fs';

const context: Context = {
  messages: [{ role: 'user', content: 'What is the weather in London?', timestamp: Date.now() }],
  tools: [weatherTool]
};

const response = await models.complete(model, context);

// 检查响应中的工具调用
for (const block of response.content) {
  if (block.type === 'toolCall') {
    // 使用参数执行你的工具
    // 校验方式见“校验工具参数”一节
    const result = await executeWeatherApi(block.arguments);

    // 添加带文本内容的工具结果
    context.messages.push({
      role: 'toolResult',
      toolCallId: block.id,
      toolName: block.name,
      content: [{ type: 'text', text: JSON.stringify(result) }],
      isError: false,
      timestamp: Date.now()
    });
  }
}

// 工具结果也可以包含图像（用于具备视觉能力的模型）
const imageBuffer = readFileSync('chart.png');
context.messages.push({
  role: 'toolResult',
  toolCallId: 'tool_xyz',
  toolName: 'generate_chart',
  content: [
    { type: 'text', text: 'Generated chart showing temperature trends' },
    { type: 'image', data: imageBuffer.toString('base64'), mimeType: 'image/png' }
  ],
  isError: false,
  timestamp: Date.now()
});
```

### 使用部分 JSON 流式传输工具调用 <a id="streaming-tool-calls-with-partial-json"></a>

流式传输期间，工具调用参数会在到达时逐步解析。这使 UI 能在完整参数可用之前实时更新：

```typescript
const s = models.stream(model, context);

for await (const event of s) {
  if (event.type === 'toolcall_delta') {
    const toolCall = event.partial.content[event.contentIndex];

    // 流式传输期间，toolCall.arguments 包含部分解析的 JSON
    // 这允许渐进式 UI 更新
    if (toolCall.type === 'toolCall' && toolCall.arguments) {
      // 保持防御：arguments 可能不完整
      // 示例：在内容完成之前就显示正在写入的文件路径
      if (toolCall.name === 'write_file' && toolCall.arguments.path) {
        console.log(`Writing to: ${toolCall.arguments.path}`);

        // 内容可能不完整或缺失
        if (toolCall.arguments.content) {
          console.log(`Content preview: ${toolCall.arguments.content.substring(0, 100)}...`);
        }
      }
    }
  }

  if (event.type === 'toolcall_end') {
    // 此时 toolCall.arguments 已完整（但尚未校验）
    const toolCall = event.toolCall;
    console.log(`Tool completed: ${toolCall.name}`, toolCall.arguments);
  }
}
```

**关于部分工具参数的重要说明：**
- 在 `toolcall_delta` 事件期间，`arguments` 包含对部分 JSON 的尽力解析
- 字段可能缺失或不完整——使用前始终检查是否存在
- 字符串值可能被截断在单词中间
- 数组可能不完整
- 嵌套对象可能只填充了一部分
- 至少 `arguments` 为空对象 `{}`，绝不会是 `undefined`
- Google 提供方不支持函数调用流式传输。相反，你会收到一个包含完整参数的单个 `toolcall_delta` 事件。

### 校验工具参数 <a id="validating-tool-arguments"></a>

实现自己的工具执行循环时，在将参数传给工具之前使用 `validateToolCall` 校验参数。它使用 pi-schema（`compile(schema, { coerce: true }).parse()`）强制转换宽松类型的参数，返回转换后的参数，并抛出一个错误，其中先列出 pi-schema 的错误（`path: message`），再列出它收到的参数：

```typescript
import { validateToolCall, type Tool } from '@earendil-works/pi-ai';

const tools: Tool[] = [weatherTool, calculatorTool];
const s = models.stream(model, { messages, tools });

for await (const event of s) {
  if (event.type === 'toolcall_end') {
    const toolCall = event.toolCall;

    try {
      // 根据工具的 schema 校验参数（无效参数会抛出）
      const validatedArgs = validateToolCall(tools, toolCall);
      const result = await executeMyTool(toolCall.name, validatedArgs);
      // ... 将工具结果加入上下文
    } catch (error) {
      // 校验失败——将错误作为工具结果返回，以便模型重试
      context.messages.push({
        role: 'toolResult',
        toolCallId: toolCall.id,
        toolName: toolCall.name,
        content: [{ type: 'text', text: error.message }],
        isError: true,
        timestamp: Date.now()
      });
    }
  }
}
```

### 完整事件参考 <a id="complete-event-reference"></a>

成功生成遵循 `start → updates* → done`。生成开始后的失败遵循 `start → updates* → error`。请求设置可能在生成开始前失败，此时流只包含 `error`；在 `start` 之前，`done` 和更新事件无效。直接调用 API 的 `streamSimple()` 在缺少请求认证时会同步抛出异常。

每个非终止事件的 `partial` 是共享的当前实时响应辅助对象。它有意不是事件时刻的快照：随着生成推进，提供方可能修改同一个消息和内容块，包括在较早事件仍在流队列中等待时。请在处理事件时检查它，而不要将其保留为历史状态。文本和普通思考块在发出 `*_start` 事件时为空，且仅通过匹配的 `*_delta` 事件增长，直到作为权威结果的 `*_end`；脱敏思考块在开始时可能已完整且不发出增量。`toolcall_start` 时的工具调用参数因提供方而异；`toolcall_delta` 携带后续 JSON 更新。

助手消息生成期间发出的所有流式事件：

| 事件类型 | 说明 | 关键属性 |
|------------|-------------|----------------|
| `start` | 流开始 | `partial`：初始助手消息结构 |
| `text_start` | 文本块开始 | `contentIndex`：内容数组中的位置 |
| `text_delta` | 收到文本分块 | `delta`：新文本，`contentIndex`：位置 |
| `text_end` | 文本块完成 | `content`：完整文本，`contentIndex`：位置 |
| `thinking_start` | 思考块开始 | `contentIndex`：内容数组中的位置 |
| `thinking_delta` | 收到思考分块 | `delta`：新文本，`contentIndex`：位置 |
| `thinking_end` | 思考块完成 | `content`：完整思考内容，`contentIndex`：位置 |
| `toolcall_start` | 工具调用开始 | `contentIndex`：内容数组中的位置 |
| `toolcall_delta` | 工具参数流式传输 | `delta`：JSON 分块，`partial.content[contentIndex].arguments`：部分解析的参数 |
| `toolcall_end` | 工具调用完成 | `toolCall`：完整但未经过 schema 校验的工具调用，含 `id`、`name`、`arguments` |
| `done` | 流完成 | `reason`：停止原因（"stop"、"length"、"toolUse"），`message`：最终助手消息 |
| `error` | 发生错误 | `reason`：错误类型（"error" 或 "aborted"），`error`：含部分内容的 AssistantMessage |

不同内容块的流式事件不保证连续。提供方可能在同一个上游分块中发出文本、思考内容和工具调用的增量，pi 可能交错呈现对应事件，例如 `text_start`、`text_delta`、`toolcall_start`、`text_delta`、`toolcall_delta`。消费者必须使用 `contentIndex` 将每个增量/结束事件与其内容块关联，且不得假设某内容块的 `*_start`/`*_delta`/`*_end` 序列不会被其他内容块的事件中断。

## 图像输入 <a id="image-input"></a>

具备视觉能力的模型可以处理图像。你可以通过 `input` 属性检查模型是否支持图像。如果向非视觉模型传入图像，它们会被静默忽略。

```typescript
import { readFileSync } from 'fs';

const model = models.getModel('openai', 'gpt-4o-mini')!;

// 检查模型是否支持图像
if (model.input.includes('image')) {
  console.log('Model supports vision');
}

const imageBuffer = readFileSync('image.png');
const base64Image = imageBuffer.toString('base64');

const response = await models.complete(model, {
  messages: [{
    role: 'user',
    content: [
      { type: 'text', text: 'What is in this image?' },
      { type: 'image', data: base64Image, mimeType: 'image/png' }
    ],
    timestamp: Date.now()
  }]
});

// 访问响应
for (const block of response.content) {
  if (block.type === 'text') {
    console.log(block.text);
  }
}
```

## 图像生成 <a id="image-generation"></a>

图像模型与聊天模型位于同一个 `Models` 集合和同一个 `Provider` 上，因此每个提供方的一个凭据即可覆盖两者。它们类型为 `ImageModel`，带 `type: "image"`，通过 `generateImages()` 使用——这是一个一次性 API，等待提供方响应并返回最终的 `AssistantImages` 结果。不要对它们使用聊天/流式 API；`stream()` 会拒绝图像模型。

### 基本图像生成 <a id="basic-image-generation"></a>

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels();

const model = models.getModelOfType('image', 'openrouter', 'google/gemini-2.5-flash-image')!;

// 认证通过提供方解析（这里为 OPENROUTER_API_KEY）；显式 apiKey 优先
const result = await models.generateImages(model, {
  input: [{ type: 'text', text: 'Generate a red circle on a plain white background.' }]
});

for (const block of result.output) {
  if (block.type === 'text') {
    console.log(block.text);
  } else if (block.type === 'image') {
    console.log(block.mimeType);
    console.log(block.data.substring(0, 32));
  }
}
```

第三个参数接受通常的请求选项，外加 `aspectRatio`（例如 `'16:9'`）和 `size`（例如 `'1K'`、`'2K'`、`'4K'`）。`openrouter-chat-images` 将它们放在 OpenRouter 的 `image_config` 中发送，而 `openrouter-images` 将它们作为顶层 `aspect_ratio` 和 `resolution` 发送。哪些值有效取决于模型，OpenRouter 可能拒绝模型不支持的值：

```typescript
const wide = await models.generateImages(
  model,
  { input: [{ type: 'text', text: 'A mountain lake at dawn.' }] },
  { aspectRatio: '16:9', size: '2K' }
);
```

`generateImages()` 只接受 `ImageModel` 值。如果上游模型同时支持聊天和图像生成，目录会包含具有相同提供方和 ID 的独立条目：`getModel()` 返回其聊天操作，`getModelOfType('image', ...)` 返回其图像操作。失败从不拒绝 promise；它们返回 `stopReason: "error"` 的 `AssistantImages`，包括未知提供方、未配置认证以及没有图像实现的提供方。

提供方通过 [`createProvider()`](#createprovider) 的 `images` 选项声明图像支持：从 `model.api` 到具有 `generateImages()` 的实现的映射。图像模型进入与聊天模型相同的 `models` 列表。存在 `images` 时 `api` 变为可选，因此仅图像的提供方就是一个没有聊天模型的提供方：

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';

const pixels = createProvider({
  id: 'pixels',
  auth: { apiKey: envApiKeyAuth('Pixels API key', ['PIXELS_API_KEY']) },
  models: [{
    type: 'image',
    id: 'flux-pro',
    name: 'FLUX Pro',
    api: 'pixels-images',
    provider: 'pixels',
    baseUrl: 'https://api.pixels.test/v1',
    input: ['text'],
    output: ['image'],
    cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  }],
  images: {
    'pixels-images': { generateImages: async (model, context, options) => { /* ... */ } },
  },
});
models.setProvider(pixels);
```

旧的全局 API（`getImageModel()` / `getImageModels()` / `getImageProviders()` / `generateImages()`）仍可在[兼容入口](#migrating-from-the-old-global-api)使用：

```typescript
import { getImageModel, generateImages } from '@earendil-works/pi-ai/compat';

const model = getImageModel('openrouter', 'google/gemini-2.5-flash-image');
const result = await generateImages(model, {
  input: [{ type: 'text', text: 'Generate a red circle on a plain white background.' }]
}, {
  apiKey: process.env.OPENROUTER_API_KEY
});
```

一些模型还支持图像输入：

```typescript
import { readFileSync } from 'fs';

const imageBuffer = readFileSync('input.png');
const result = await models.generateImages(model, {
  input: [
    { type: 'text', text: 'Create a variation of this image with a blue background.' },
    { type: 'image', data: imageBuffer.toString('base64'), mimeType: 'image/png' }
  ]
});
```

检查模型元数据上的能力：

```typescript
console.log(model.input);  // ['text'] 或 ['text', 'image']
console.log(model.output); // ['image'] 或 ['image', 'text']
```

### Pi Image

`pi-image` API 将 pi 的图像生成类型直接发送到后端，不经过提供方转换，类似于 `pi-messages` 和 `pi-decision`。每次调用向 `<baseUrl>/image` 发送单个 `POST`，使用 bearer 认证（`Authorization: Bearer <apiKey>`），请求体为 `{ model, context: { input }, options? }`（`PiImageRequest`），其中 `options` 可携带 `aspectRatio`、`size`、`sessionId` 和 `metadata`。

`200 OK` 响应返回 `{ output, usage?, responseId? }`（`PiImageResponse`），其中 `output` 是 `TextContent` 和 base64 `ImageContent` 块组成的数组。当 `usage.cost.total` 存在时（包括不含词元数的仅成本响应），pi 将其视为权威值；否则 pi 根据模型目录计算成本。非 2xx 响应使用 `{ error: { message, code?, details? } }` 错误响应结构。请求携带输入图像时，如果 `model.input` 不包含 `"image"`，会在客户端侧被拒绝。

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';
import { piImageApi } from '@earendil-works/pi-ai/api/pi-image.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  name: 'My Gateway',
  auth: { apiKey: envApiKeyAuth('My Gateway API key', ['MY_GATEWAY_API_KEY']) },
  models: [
    {
      type: 'image',
      id: 'gemini-2.5-flash-image',
      name: 'Gemini 2.5 Flash Image',
      api: 'pi-image',
      provider: 'my-gateway',
      baseUrl: 'https://gateway.example/v1',
      input: ['text', 'image'],
      output: ['image', 'text'],
      cost: { input: 0.3, output: 2.5, cacheRead: 0.03, cacheWrite: 0.083333 },
    },
  ],
  images: { 'pi-image': piImageApi() },
});
```

### 说明与限制

- 图像模型和聊天模型共享 `Models` 和 `Provider`；使用 `getModelsOfType('image')` 列出它们，使用 `generateImages()` 运行它们，绝不使用聊天/流式 API。
- 图像生成模型不参与工具调用。
- 输出在 `AssistantImages.output` 中返回，可同时包含 base64 编码的 `ImageContent` 块和 `TextContent` 块。
- 一些模型只返回图像，其他模型返回图像加文本。检查 `model.output`。
- 一些模型接受图像输入，其他模型仅支持文本到图像。检查 `model.input`。
- 与流式 API 一样，图像生成支持 `apiKey`、`signal`、`headers`、`onPayload` 和 `onResponse` 等选项，结果可能包含 `stopReason`、`responseId` 和 `usage`。
- 如果你希望模型分析对话中的图像或调用工具，请使用支持图像输入的模型和常规聊天 API。
- 内置图像生成可通过 OpenRouter 使用，也可通过 Radius 动态使用（经由 `pi-image`）；自定义提供方还可以注册 `pi-image` 或自定义图像 API。

## 分类 <a id="classification"></a>

决策模型（模型类型 `"classifier"`）接收结构化 JSON 状态以及可选的图像，并回答一个或多个带类型的问题。它们不使用聊天或图像生成 API。TypeSafe 的 Jev 模型、Cloudflare 的 Clef 模型、OpenAI 的 GPT-6 Luna、GPT-6 Luna Decisions、Microsoft-Decision-1、Gemini Decision 1、GPT-6 Luna Decision，以及 Baseten 的 bison-1、groundhog-1、elephant-1、mammoth-1 和 joey-1 可从这些内置提供方获得：

| 提供方 | 模型 ID | 认证 |
| --- | --- | --- |
| `typesafe` | `jev-latest` | `TYPESAFE_API_KEY` |
| `openrouter` | `typesafe/jev-1.13`, `typesafe/jev-1.14`, `~typesafe/jev-latest`, `cloudflare/clef`, `cloudflare/clef-flash`, `cloudflare/clef-omni` | `OPENROUTER_API_KEY` 或 OpenRouter OAuth |
| `cloudflare-workers-ai` | `typesafe/jev`, `typesafe/jev-1.14.0`, `@cf/cloudflare/clef-2`, `@cf/cloudflare/clef`, `@cf/cloudflare/clef-flash`, `@cf/cloudflare/clef-omni` | `CLOUDFLARE_API_KEY` 和 `CLOUDFLARE_ACCOUNT_ID` |
| `vercel-ai-gateway` | `typesafe-ai/jev` | `AI_GATEWAY_API_KEY` |
| `opencode` | `jev-1.13`, `jev-1.13-free`, `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `opencode-go` | `jev-1.14`, `gemini-decision-1`, `gpt-6-luna-decision` | `OPENCODE_API_KEY` |
| `openai` | `gpt-6-luna` | `OPENAI_API_KEY` |
| `baseten` | `decision-models/baseten-bison-latest`, `decision-models/baseten-groundhog-latest`, `decision-models/baseten-elephant-9b-latest`, `decision-models/baseten-mammoth-27b-latest`, `decision-models/baseten-joey-2b-latest` | `BASETEN_API_KEY` |
| `github-copilot` | `gpt-6-luna-decisions`, `microsoft-decision-1` | `COPILOT_GITHUB_TOKEN` 或 GitHub Copilot OAuth |

GitHub Copilot OAuth 凭据在账号的 Copilot 模型目录中记录决策模型，`getAvailableOfType('classifier')` 仅列出这些模型。Microsoft-Decision-1 仅限 Business 和 Enterprise 方案。`gpt-6-luna-decisions` 在账号的 `/v1/decisions` 端点使用 `openai-decisions` API。`radius` 提供方还通过 `pi-decision` API 从 `/v1/config` 动态加载决策模型。

```typescript
import { builtinModels } from '@earendil-works/pi-ai/providers/all';

const models = builtinModels();
const model = models.getModelOfType('classifier', 'typesafe', 'jev-latest')!;
const result = await models.classify(model, {
  state: { message: 'The change works perfectly, thanks.' },
  questions: {
    category: {
      type: 'choice',
      instructions: 'Classify the message.',
      criteria: {
        approval: 'The user approves of the result',
        correction: 'The user requests a correction'
      }
    },
    satisfaction: {
      type: 'score',
      instructions: 'Score user satisfaction.',
      criteria: ['dissatisfied', 'neutral', 'satisfied']
    },
    approved: {
      type: 'bool',
      instructions: 'Does the user approve?',
      criteria: { true: 'Approval', false: 'No approval' }
    }
  }
});

console.log(result.answers);
```

公共契约使用 `bool` 问题和 `{ type: "bool", probability }` 答案。TypeSafe 适配器会将其与自身的 `noul` 线格式相互转换。与图像生成一样，对于提供方、认证或响应错误，`classify()` 解析为带 `stopReason: "error"` 的结果，而不是拒绝 promise。

当服务报告词元数时，`result.usage` 携带这些数量以及按模型目录价格计算的成本，形状与聊天消息的 `Usage` 相同。所有 System One 服务都报告词元数；以格式错误的答案回应的请求仍会保留其用量。`llama-cpp-classify` 等本地分类器不报告用量。

在 OpenRouter 上，System One 结果还会将生成 ID 作为 `result.responseId` 携带。当 OpenRouter 报告其计费金额时，`result.usage.cost.total` 就是该金额，且 `cost.totalFromProvider` 为 `true`，与聊天消息相同。

`ClassifierOptions.temperature` 会在归一化之前将答案 logits 除以给定值；大于 1 的值会软化分布。无法应用它的 API（例如 System One 和 OpenAI Decisions）会忽略它。

`ClassifierContext.images` 保存与状态一起判定的图像块（`{ type: "image", data, mimeType }`）。只有 `input` 包含 `"image"` 的模型接受它们；对于其他模型，`classify()` 返回错误结果。

### System One 图像

System One 服务以三种形式接收图像。模型的 `compat.imageInput` 选择形式（`"assets"`、`"images"` 或 `"state-image-urls"`），`compat.sendImageOptInHeader` 控制 TypeSafe 的启用头：

- **TypeSafe**（`typesafe`，以及 Workers AI 上的 Jev）将 PNG 和 JPEG 图像作为 `assets` 接收，格式为 `{ "<image-1>": { type: "image", format: "png", data_base64 } }`。每个资源都必须从请求中引用，因此状态以 `["<image-1>", ..., state]` 发送。图像在 TypeSafe 自己的 API 上属于实验性功能，需要 `TypeSafe-Danger-Zone-Images: true` 头，API 会在携带图像的请求中发送该头。
- **Workers AI 上的 Clef** 将 PNG、JPEG 或 WebP 图像作为 data URL 组成的 `images` 列表接收，与未改变的状态并列：Clef 2 最多 32 张，其他 Clef 模型最多四张。限制是模型的 `inputLimits.images.maxPerRequest`；更多图像会在请求发送前失败。
- **OpenRouter** 将图像作为 `{ type: "image_url", image_url: { url } }` 部分放在状态之前：`[part, ..., state]`。它会对带 `assets` 的请求作出回应，但会丢弃图像，且不报错。

内置目录条目显式设置 `compat`，因此当 `baseUrl` 指向代理时它们保持其形式。对于没有设置它的模型，API 会检测形式：OpenRouter 通过提供方 `openrouter` 或包含 `openrouter.ai` 的 `baseUrl`，Clef 通过以 `@cf/cloudflare/clef` 开头的模型 ID，否则为 TypeSafe 形式并带启用头。通过代理访问 OpenRouter 的自定义提供方不匹配任何检查，必须设置 `compat.imageInput: "state-image-urls"` 和 `compat.sendImageOptInHeader: false`；否则 OpenRouter 会丢弃其图像。

Vercel AI Gateway 和 OpenCode 仅以文本输入列出其 Jev 模型。

### OpenAI Decisions

`openai-decisions` API 调用 OpenAI 的 [Decisions API](https://developers.openai.com/api/docs/guides/decisions)（`POST /v1/decisions`）。GPT-6 Luna 是其唯一模型。状态作为 JSON 文本发送；带图像时，输入是一条用户消息，先是状态，然后是作为 data URL 的图像（最多 128 张）。`choice` 和 `score` 问题映射到同名的 Decisions 类型。`bool` 问题变为 `predicate` 问题；谓词没有 criteria 字段，因此 true 和 false 的含义会附加到 instructions 中。如果 OpenAI 拒绝回答某个问题，整个结果都会是错误。用量只报告输入词元，按目录输入费率乘以 OpenAI 的长上下文乘数计价。

该端点需要 OpenAI API 密钥；Sign in with ChatGPT 凭据会被拒绝，因此当 `openai` 提供方使用 OAuth 时，`getAvailableOfType('classifier')` 会隐藏 `gpt-6-luna`。该 API 拒绝超过 922K 词元的输入，但运行超过约五秒的请求（当前约为超过 600K 输入词元）会因网关超时（504）而失败。

### Pi Decision

`pi-decision` API 将 pi 的决策类型直接发送到后端，不经过提供方转换，类似于 `pi-messages`。每次调用向 `<baseUrl>/decision` 发送单个 `POST`，使用 bearer 认证（`Authorization: Bearer <apiKey>`），请求体为 `{ model, context: { state, images?, questions }, options? }`（`PiDecisionRequest`），其中 `options` 可携带 `sessionId`。

`200 OK` 响应返回 `{ answers, usage?, responseId? }`（`PiDecisionResponse`），其中 `answers` 将每个问题 ID 映射到带类型的 `ClassifierAnswer`（`choice`、`score` 或 `bool`），并根据所请求的 criteria 和概率边界校验。当 `usage.cost.total` 存在时，pi 将其视为权威值；否则 pi 根据模型目录计算成本。非 2xx 响应使用 `{ error: { message, code?, details? } }` 错误响应结构。请求携带 `context.images` 时，如果 `model.input` 不包含 `"image"`，会在客户端侧被拒绝。

```typescript
import { createProvider, envApiKeyAuth } from '@earendil-works/pi-ai';
import { piDecisionApi } from '@earendil-works/pi-ai/api/pi-decision.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  name: 'My Gateway',
  auth: { apiKey: envApiKeyAuth('My Gateway API key', ['MY_GATEWAY_API_KEY']) },
  models: [
    {
      type: 'classifier',
      id: 'jev',
      name: 'TypeSafe: Jev',
      api: 'pi-decision',
      provider: 'my-gateway',
      baseUrl: 'https://gateway.example/v1',
      input: ['text', 'image'],
      cost: { input: 0.042, output: 0, cacheRead: 0, cacheWrite: 0 },
      contextWindow: 262144,
    },
  ],
  classifiers: { 'pi-decision': piDecisionApi() },
});
```

### llama.cpp 上的聊天模型

llama.cpp 还通过 `/v1/systemone` 原生提供 Julia-1 或 Kev 等决策模型。自 llama.cpp 0.6.0 起，对于这些模型，`GET /models` 会在模型的 `architecture.output_modalities` 中列出 `decisions`。它们使用 `typesafe-system-one` API，以服务器的 `/v1` URL 作为 `baseUrl`（例如 `http://127.0.0.1:9931/v1`）；它需要一个 `apiKey`，除非 llama.cpp 以 `--api-key` 启动，否则会忽略它。`llama-cpp-classify` API 是聊天模型的回退方案。

`llama-cpp-classify` API 将 llama.cpp 的 `llama-server` 提供的聊天模型转换为分类器。每个问题变成一条聊天提示词：状态、请求中的每个问题、再次的状态，以及该问题及其在单个词元标签下的答案（choice 用字母，bool 用 `Yes`/`No`，score 用数字）。直到最后一个问题之前的提示词由请求中的所有问题共享，因此服务器的提示词缓存每个请求只评估一次状态。服务器返回下一个词元的对数概率，答案是对标签词元做 softmax。Choice 最多支持 62 个选项，score 最多支持 10 个等级。模型的 `baseUrl` 是服务器 URL；末尾的 `/v1` 会被忽略。在路由模式下，模型 ID 选择模型。

```typescript
import { createProvider } from '@earendil-works/pi-ai';
import { llamaCppClassifyApi } from '@earendil-works/pi-ai/api/llama-cpp-classify.lazy';

const provider = createProvider({
  id: 'local-llama',
  auth: { apiKey: { name: 'llama.cpp', resolve: async () => ({ auth: {} }) } },
  models: [{
    type: 'classifier',
    id: 'qwen3-4b',
    name: 'Qwen3 4B',
    api: 'llama-cpp-classify',
    provider: 'local-llama',
    baseUrl: 'http://127.0.0.1:9931',
    input: ['text'],
    cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
    contextWindow: 32768
  }],
  classifiers: { 'llama-cpp-classify': llamaCppClassifyApi() }
});
```

原始标签概率通常过于自信；传入大于 1 的 `temperature` 可使其软化。

自定义提供方按 API ID 注册分类器模型和实现：

```typescript
createProvider({
  id: 'classifier-service',
  auth,
  models: [model],
  classifiers: {
    'classifier-api': { classify: async (model, context, options) => result }
  }
});
```

## 思考/推理 <a id="thinkingreasoning"></a>

许多模型支持思考/推理能力，可以展示其内部思考过程。你可以通过 `reasoning` 属性检查模型是否支持推理。如果向非推理模型传入推理选项，它们会被静默忽略。

### 统一接口（streamSimple/completeSimple） <a id="unified-interface-streamsimplecompletesimple"></a>

```typescript
// 各提供方的许多模型支持思考/推理
const model = models.getModel('anthropic', 'claude-sonnet-4-5')!;
// 或 models.getModel('openai', 'gpt-5-mini');
// 或 models.getModel('google', 'gemini-2.5-flash');
// 或 models.getModel('xai', 'grok-4.7');

// 检查模型是否支持推理
if (model.reasoning) {
  console.log('Model supports reasoning/thinking');
}

// 使用简化的推理选项
const response = await models.completeSimple(model, {
  messages: [{ role: 'user', content: 'Solve: 2x + 5 = 13', timestamp: Date.now() }]
}, {
  reasoning: 'medium'  // 'minimal' | 'low' | 'medium' | 'high' | 'xhigh' | 'max'
});

// 访问思考块和文本块
for (const block of response.content) {
  if (block.type === 'thinking') {
    console.log('Thinking:', block.thinking);
  } else if (block.type === 'text') {
    console.log('Response:', block.text);
  }
}
```

`xhigh` 和 `max` 是特定于模型的可选启用等级。使用 `getSupportedThinkingLevels(model)` 判断具体模型是否暴露其中任一等级；GPT-5.6 等模型可以同时暴露两者。

### 提供方特定选项（stream/complete） <a id="provider-specific-options-streamcomplete"></a>

`models.stream()`/`complete()` 接受所属 API 的完整选项集。使用 `hasApi()` 将动态查找的模型缩小到其 API，以获得完整的选项类型：

```typescript
import { hasApi } from '@earendil-works/pi-ai';

// OpenAI 推理（o1、o3、gpt-5）
const openaiModel = models.getModel('openai', 'gpt-5-mini')!;
if (hasApi(openaiModel, 'openai-responses')) {
  await models.complete(openaiModel, context, {
    reasoningEffort: 'medium',
    reasoningSummary: 'detailed'  // 仅 OpenAI Responses API
  });
}

// Anthropic 思考
const anthropicModel = models.getModel('anthropic', 'claude-sonnet-4-5')!;
if (hasApi(anthropicModel, 'anthropic-messages')) {
  await models.complete(anthropicModel, context, {
    thinkingEnabled: true,
    thinkingBudgetTokens: 8192  // 可选的词元上限
  });
}

// Google Gemini 思考
const googleModel = models.getModel('google', 'gemini-2.5-flash')!;
if (hasApi(googleModel, 'google-generative-ai')) {
  await models.complete(googleModel, context, {
    thinking: {
      enabled: true,
      budgetTokens: 8192  // -1 表示动态，0 表示禁用
    }
  });
}
```

### 流式传输思考内容 <a id="streaming-thinking-content"></a>

流式传输时，思考内容通过特定事件传递：

```typescript
const s = models.streamSimple(model, context, { reasoning: 'high' });

for await (const event of s) {
  switch (event.type) {
    case 'thinking_start':
      console.log('[Model started thinking]');
      break;
    case 'thinking_delta':
      process.stdout.write(event.delta);  // 流式传输思考内容
      break;
    case 'thinking_end':
      console.log('\n[Thinking complete]');
      break;
  }
}
```

## 停止原因 <a id="stop-reasons"></a>

每个 `AssistantMessage` 都包含 `stopReason` 字段，指示生成如何结束：

- `"pending"` - 仅出现在部分消息中，此时还不知道停止原因会是什么
- `"stop"` - 这是模型本回合将产生的最终消息
- `"length"` - 输出达到最大词元限制
- `"toolUse"` - 模型正在调用工具，并期待工具结果
- `"error"` - 生成期间发生错误
- `"aborted"` - 请求通过中止信号被取消

`AssistantMessage` 还可能包含 `responseId`，即底层 API 暴露时提供方特定的上游响应或消息标识符。不要假设它在所有提供方中都存在。

## 遥测 <a id="telemetry"></a>

通过 `telemetry` 传入显式父跨度（`TelemetrySpan`，而不是适配器）；省略时使用空操作跨度：

```typescript
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();
await telemetry.startSpan({ name: 'application.turn' }, async (span) => {
  await models.completeSimple(model, context, { telemetry: span });
});
```

`Models.stream()` 和 `streamSimple()` 创建 `pi.ai.request`；`streamDeferred()` 每次轮询创建一个 `pi.ai.poll`。它们的完成辅助函数使用相同的跨度。这些跨度包括认证/设置，在终止结果处结束，并且不要求调用方消费事件。直接提供方/API 调用不会被插桩。

从根入口和 `@earendil-works/pi-ai/models` 导出的 `AI_TELEMETRY_SCHEMA` 定义了有类型的 Pi 自有词汇：

- 起始属性：`provider`、`api`、`model`，仅当 `options.reasoning` 是字符串时的 `reasoning`。提供方原生推理对象被忽略。
- 结束属性：`stop`、`usage.input`、`usage.output`、`usage.cache_read`、`usage.cache_write`、`cost.total`，以及可选的 `response.id`。`stop: "error"` 设置错误状态，固定类别为 `provider_error`，且 `AssistantMessage.errorMessage` 截断到 500 个字符（缺失时为空）。取消保持状态 `ok` 和 `stop: "aborted"`。
- `pi.ai.first_chunk` 标记第一个规范化事件，包括设置错误。每个完成的文本、思考或工具调用块发出 `pi.ai.block`，包含 `type`、`index` 和 `chars`；只有工具调用包含 `tool`。字符数使用 JavaScript 字符串长度；工具计数累加参数增量长度，而不序列化参数。

当 `options.telemetry.metrics` 可用时，相同请求会记录指标：

| 指标 | 单位 | 属性 |
| --- | --- | --- |
| `pi.ai.request.duration` | `ms` | `provider`、`model`、`stop` |
| `pi.ai.first_chunk.duration` | `ms` | `provider`、`model` |
| `pi.ai.tokens` | `token` | `provider`、`model`、`kind`（`input`、`output`、`cache_read`、`cache_write`） |
| `pi.ai.cost` | `USD` | `provider`、`model` |

持续时间使用 `performance.now()`。待处理/延迟轮询不增加词元或成本；最终完成/错误轮询会增加。没有指标能力的父跨度仍然有效，只是不记录任何指标。适配器创建的跨度携带与其根相同的可选指标和传播能力。

遥测不会在属性/事件中记录提示词、生成文本、推理内容或参数。错误状态最多包含 500 个字符的提供方错误文本，其中可能包含敏感数据；请相应应用你的导出策略。遥测观察现有转发路径，不会增加另一个流消费者或逐增量事件。响应标识符和错误消息绝不会成为指标属性。

## 错误处理 <a id="error-handling"></a>

流返回后的请求失败从不抛出异常：当请求以错误结束（包括中止和工具调用校验错误）时，流式 API 发出错误事件，最终消息携带详细信息。设置失败可能在不带 `start` 的情况下发出 `error`；生成开始后的失败会发出 `start`、任何已观察到的更新，然后发出 `error`。直接调用 API 的 `streamSimple()` 在缺少请求认证时会同步抛出异常：

```typescript
// 流式传输中
for await (const event of s) {
  if (event.type === 'error') {
    // event.reason 是 "error" 或 "aborted"
    // event.error 是带部分内容的 AssistantMessage
    console.error(`Error (${event.reason}):`, event.error.errorMessage);
    console.log('Partial content:', event.error.content);
  }
}

// 最终消息将包含错误详情
const message = await s.result();
if (message.stopReason === 'error' || message.stopReason === 'aborted') {
  console.error('Request failed:', message.errorMessage);
  // message.content 包含错误前收到的任何部分内容
  // message.usage 包含部分词元数和成本
}
```

使用提供方集合时，认证失败（OAuth 刷新失败、未知提供方）会作为 `stopReason: "error"` 的流错误呈现。直接 API `streamSimple()` 调用则在缺少其所需认证时同步抛出异常。

### 中止请求 <a id="aborting-requests"></a>

中止信号允许你取消进行中的请求。已中止请求的 `stopReason === 'aborted'`：

```typescript
const controller = new AbortController();

// 2 秒后中止
setTimeout(() => controller.abort(), 2000);

const s = models.stream(model, {
  messages: [{ role: 'user', content: 'Write a long story', timestamp: Date.now() }]
}, {
  signal: controller.signal
});

for await (const event of s) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta);
  } else if (event.type === 'error') {
    // event.reason 告诉你它是 "error" 还是 "aborted"
    console.log(`${event.reason === 'aborted' ? 'Aborted' : 'Error'}:`, event.error.errorMessage);
  }
}

// 获取结果（如果已中止，结果可能不完整）
const response = await s.result();
if (response.stopReason === 'aborted') {
  console.log('Request was aborted:', response.errorMessage);
  console.log('Partial content received:', response.content);
  console.log('Tokens used:', response.usage);
}
```

### 中止后继续 <a id="continuing-after-abort"></a>

已中止的消息可以加入对话上下文，并在后续请求中继续：

```typescript
const context = {
  messages: [
    { role: 'user', content: 'Explain quantum computing in detail', timestamp: Date.now() }
  ]
};

// 第一次请求在 2 秒后中止
const controller1 = new AbortController();
setTimeout(() => controller1.abort(), 2000);

const partial = await models.complete(model, context, { signal: controller1.signal });

// 将部分响应加入上下文
context.messages.push(partial);
context.messages.push({ role: 'user', content: 'Please continue', timestamp: Date.now() });

// 继续对话
const continuation = await models.complete(model, context);
```

### 调试提供方载荷 <a id="debugging-provider-payloads"></a>

使用 `onPayload` 回调检查发送给提供方的请求载荷。对于调试请求格式问题或提供方校验错误很有用。

```typescript
const response = await models.complete(model, context, {
  onPayload: (payload) => {
    console.log('Provider payload:', JSON.stringify(payload, null, 2));
  }
});
```

该回调由 `stream`、`complete`、`streamSimple` 和 `completeSimple` 支持。

### 观察提供方流事件 <a id="observing-provider-stream-events"></a>

使用 `onProviderStreamEvent` 检查 Pi 不包含在 `AssistantMessage` 中的提供方特定字段。回调接收适配器在 Pi 规范化之前可用的已解析事件。将该事件视为只读，因为修改可能影响规范化。这不保证是原始 HTTP 字节或 SSE 帧。

```typescript
const openRouterModel = models.getModel('openrouter', 'openrouter/auto')!;
const response = await models.complete(openRouterModel, context, {
  headers: { "X-OpenRouter-Metadata": "enabled" },
  onProviderStreamEvent: (data) => {
    const chunk = data as Record<string, unknown>;
    if (chunk.openrouter_metadata) {
      console.log(chunk.openrouter_metadata);
    }
  },
});
```

回调按流顺序等待，因此慢回调会延迟流消费，抛出的错误会使请求失败。基于 SDK 的适配器只能暴露其 SDK 保留的字段。

## 自定义提供方 <a id="custom-providers"></a>

### createProvider() <a id="createprovider"></a>

`createProvider()` 由若干部分构建提供方：身份、认证、模型列表和 API 实现（聊天模型用 `api`，图像生成用 `images`，分类用 `classifiers`；至少需要一个，见[图像生成](#image-generation)）。用于本地推理服务器、代理或任何 OpenAI/Anthropic 兼容端点：

```typescript
import { createModels, createProvider, envApiKeyAuth, type Model } from '@earendil-works/pi-ai';
import { openAICompletionsApi } from '@earendil-works/pi-ai/api/openai-completions.lazy';

const ollamaModel: Model<'openai-completions'> = {
  id: 'llama-3.1-8b',
  name: 'Llama 3.1 8B (Ollama)',
  api: 'openai-completions',
  provider: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
  reasoning: false,
  input: ['text'],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 128000,
  maxTokens: 32000
};

const ollama = createProvider({
  id: 'ollama',
  name: 'Ollama',
  baseUrl: 'http://localhost:11434/v1',
  // 每个提供方都声明认证；无密钥本地服务器解析为已配置且无密钥。
  auth: { apiKey: { name: 'Ollama', resolve: async () => ({ auth: {} }) } },
  models: [ollamaModel],
  api: openAICompletionsApi(),
});

const models = createModels();
models.setProvider(ollama);

await models.complete(models.getModel('ollama', 'llama-3.1-8b')!, context);
```

对于使用真实密钥的提供方，`envApiKeyAuth(displayName, envVars)` 提供标准行为（存储的凭据优先，然后是第一个已设置的环境变量）：

```typescript
const proxy = createProvider({
  id: 'my-proxy',
  auth: { apiKey: envApiKeyAuth('My proxy API key', ['MY_PROXY_API_KEY']) },
  models: [/* ... */],
  api: openAICompletionsApi(),
});
```

混合 API 提供方传入以 `model.api` 为键的映射；每个模型分发到其 API 的实现：

```typescript
import { anthropicMessagesApi } from '@earendil-works/pi-ai/api/anthropic-messages.lazy';
import { openAIResponsesApi } from '@earendil-works/pi-ai/api/openai-responses.lazy';

const gateway = createProvider({
  id: 'my-gateway',
  auth: { apiKey: envApiKeyAuth('Gateway key', ['GATEWAY_API_KEY']) },
  models: [/* api 为 'anthropic-messages' 或 'openai-responses' 的模型 */],
  api: {
    'anthropic-messages': anthropicMessagesApi(),
    'openai-responses': openAIResponsesApi(),
  },
});
```

提供方范围的端点或请求转换应放在提供方的 API 实现中：包装你作为 `api` 传入的 `ProviderStreams`，使每个请求在分发前经过转换。Cloudflare 提供方这样做，以将账号/网关端点占位符实例化为实际值：

```typescript
function tenantStreams(streams: ProviderStreams): ProviderStreams {
  const withTenant = (model: Model<Api>) => ({ ...model, baseUrl: model.baseUrl.replace('{tenant}', tenantId) });
  return {
    stream: (model, context, options) => streams.stream(withTenant(model), context, options),
    streamSimple: (model, context, options) => streams.streamSimple(withTenant(model), context, options),
  };
}

const tenantGateway = createProvider({
  id: 'tenant-gateway',
  auth: { apiKey: envApiKeyAuth('Gateway key', ['GATEWAY_API_KEY']) },
  models: [/* ... */],
  api: tenantStreams(openAICompletionsApi()),
});
```

动态模型列表使用 `fetchModels`，它可以返回每种类型的模型。`Models.refresh()` 刷新每个已配置的动态提供方，传入其有效 API 密钥或刷新后的 OAuth 凭据。`ModelsStore` 持久化动态目录；两个存储都默认使用内存实现。其 `read`、`write` 和 `delete` 操作接受可选的取消，`Models` 将这些等待绑定到提供方刷新信号。

```typescript
const models = createModels({ credentials, modelsStore });
const llamacpp = createProvider({
  id: 'llamacpp',
  auth: { apiKey: { name: 'llama.cpp', resolve: async () => ({ auth: {} }) } },
  models: [],
  fetchModels: async ({ signal }) => fetchModelsFromServer('http://localhost:9931', signal),
  api: openAICompletionsApi(),
});

models.setProvider(llamacpp);
const result = await models.refresh({ signal });
if (result.aborted) console.log('refresh cancelled');
for (const [provider, error] of result.errors) console.error(provider, error);
```

省略可选信号时，`Models.refresh()` 无超时。提供方始终接收具体的 `RefreshModelsContext.signal`，并必须在网络请求和其他阻塞工作中遵守它。当调用方提供信号时，即使自定义提供方不配合，`Models.refresh()` 也会在取消后立即返回并带 `aborted: true`；提供方仍必须遵守信号以停止其底层工作。

使用 `models.refresh({ providers: ['openrouter'] })` 将工作限制为选定的提供方，使用 `models.refresh({ allowNetwork: false })` 在没有网络访问的情况下恢复持久化目录，或使用 `models.refresh({ force: true })` 绕过提供方的新鲜度检查。模型读取保持同步，并返回最近恢复或刷新的列表。

`createProvider()` 自动处理动态发布和持久化。手写的 `Provider.refreshModels()` 实现接收只读的 `context.stored` 快照，并通过 `context.publish({ persist?, update? })` 发布。省略 `persist` 以保持存储不变，传入 `ModelsStoreEntry` 以写入它，或传入 `persist: null` 以删除它。`ModelsStoreEntry.models` 包含每种类型的模型。发布时会校验代际（generation）；请将同步的内存目录变更放在 `update` 中，而不是在发布前修改状态。

自定义模型可以携带 `headers`（例如位于机器人检测之后的代理）和 `compat` 标志。`Models.getAuth(model)` 包含这些模型头，流方法会在显式请求头和 `transformHeaders` 之前合并它们。见 [OpenAI 兼容性设置](#openai-compatibility-settings)。

`developer` 角色是 OpenAI 在推理模型上对 `system` 的替代，而许多其他 OpenAI 兼容服务器会拒绝它。因此，除非端点是 `api.openai.com`，`openai-completions` 会将系统消息（系统提示词和对话中途的系统消息）作为 `system` 发送。设置 `compat.supportsDeveloperRole` 可覆盖此行为。如果服务器不支持 `reasoning_effort`，请将 `compat.supportsReasoningEffort` 设为 `false`。这通常适用于 Ollama、vLLM、SGLang 及类似的 OpenAI 兼容服务器。

使用模型级 `thinkingLevelMap` 描述模型特定的思考控制。键是 pi 思考等级（`off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`）。到 `high` 为止缺失的标准等级使用提供方默认值；`xhigh` 和 `max` 需要显式启用，且需要非空映射条目。字符串值发送给提供方，`null` 标记该等级不受支持，映射可以跳过等级。

```typescript
const ollamaReasoningModel: Model<'openai-completions'> = {
  id: 'gpt-oss:20b',
  name: 'GPT-OSS 20B (Ollama)',
  api: 'openai-completions',
  provider: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
  reasoning: true,
  input: ['text'],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 131072,
  maxTokens: 32000,
  thinkingLevelMap: {
    minimal: null,
    low: null,
    medium: null,
    high: 'high',
    xhigh: null,
  },
  compat: {
    supportsDeveloperRole: false,
    supportsReasoningEffort: false,
  }
};
```

### 直接调用 API 实现 <a id="calling-api-implementations-directly"></a>

API 实现可以单独导入。每个模块恰好导出 `stream` 和 `streamSimple`，并具有该 API 的完整选项类型。直接调用绕过提供方认证和上下文规范化——请显式传入 `apiKey`，并用 `normalizeContext()` 包装上下文：

```typescript
import { normalizeContext } from '@earendil-works/pi-ai';
import { stream } from '@earendil-works/pi-ai/api/anthropic-messages';

const s = stream(claudeModel, normalizeContext(context), {
  apiKey: process.env.ANTHROPIC_API_KEY,
  thinkingEnabled: true,
  thinkingBudgetTokens: 2048,
});
```

内置 API 实现位于 `./api/<api-id>`：

| API id | 选项类型 |
|--------|--------------|
| `anthropic-messages` | `AnthropicOptions` |
| `openai-completions` | `OpenAICompletionsOptions` |
| `openai-responses` | `OpenAIResponsesOptions` |
| `openai-codex-responses` | `OpenAICodexResponsesOptions` |
| `azure-openai-responses` | `AzureOpenAIResponsesOptions` |
| `google-generative-ai` | `GoogleOptions` |
| `google-vertex` | `GoogleVertexOptions` |
| `mistral-conversations` | `MistralOptions` |
| `bedrock-converse-stream` | `BedrockOptions` |

导入实现模块会加载其 SDK。`./api/<id>.lazy` 包装器（由提供方工厂使用）在运行时或打包器支持动态导入分块时，将加载推迟到首次请求。较旧版本中的遗留原始 API 子路径（`./anthropic`、`./google`、`./mistral`、`./openai-completions` 等）已移除；请使用 `@earendil-works/pi-ai/api/<api-id>`。

**Anthropic 消息线程：** 当设置了 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，Anthropic 请求会在服务器上从先前的回复继续（`message-threads-2026-08-12` beta），并仅发送新消息。当请求中较早的任何内容发生变化，或服务器无法继续时，会发送完整请求。词元数和提示词缓存保持不变。默认仅对 `api.anthropic.com` 上的 `anthropic` 提供方开启；设置 `compat.supportsMessageThreads` 可更改此行为，例如用于转发 `thread` 字段的网关。对于重复较早请求的请求（例如缓存预热），设置 `disableContinuation: true`。会话结束时调用 `cleanupSessionResources(sessionId)`。

### OpenAI 兼容性设置 <a id="openai-compatibility-settings"></a>

`openai-completions` API 被许多提供方实现，存在细微差异。默认情况下，库根据 `baseUrl` 为少量已知 OpenAI 兼容提供方（Cerebras、xAI、Chutes、DeepSeek、NVIDIA NIM、Together AI、zAi、OpenCode、Cloudflare Workers AI 等）自动检测兼容性设置。对于自定义代理或未知端点，可以通过 `compat` 字段覆盖这些设置。对于 `openai-responses` 模型，compat 字段支持 Responses 特定的标志。

```typescript
interface OpenAICompletionsCompat {
  supportsStore?: boolean;           // 提供方是否支持 `store` 字段（默认：true）
  supportsDeveloperRole?: boolean;   // 将推理模型的系统消息作为 `developer` 而不是 `system` 发送（默认：仅对 `api.openai.com` 为 true）
  supportsReasoningEffort?: boolean; // 提供方是否支持 `reasoning_effort`（默认：true）
  supportsUsageInStreaming?: boolean; // 提供方是否支持 `stream_options: { include_usage: true }`（默认：true）
  supportsStrictMode?: boolean;      // 提供方是否支持工具定义中的 `strict`（默认：false；在支持的内置模型的元数据中启用）
  supportsOpenAIGrammarTools?: boolean; // 是否发出 OpenAI 自定义 Lark/regex 语法工具；false 回退到普通函数工具（默认：false；生成的目录为支持的模型启用）
  supportsMidConvoSystemMessages?: boolean; // 模型是否接受对话开始后的系统消息；false 将其折叠到开头的提示词中（默认：false；生成的目录为已验证的模型启用）
  supportsMidConvoToolAdditions?: boolean; // 系统消息是否可以通过 Kimi 风格的 `tools` 系统消息在对话中途添加工具；需要 supportsMidConvoSystemMessages（默认：false）
  sendSessionAffinityHeaders?: boolean; // 从 `sessionId` 发送会话亲和性数据（默认：OpenRouter 为 true，其他为 false）
  sessionAffinityFormat?: 'openai' | 'openai-nosession' | 'openrouter'; // 会话亲和性格式：'openai' 使用 `prompt_cache_key`、`session_id`、`x-client-request-id` 和 `x-session-affinity`；'openai-nosession' 使用 `prompt_cache_key`、`x-client-request-id` 和 `x-session-affinity`；'openrouter' 使用 `x-session-id`（默认：自动检测）
  maxTokensField?: 'max_completion_tokens' | 'max_tokens';  // 使用哪个字段名（默认：max_completion_tokens）
  requiresToolResultName?: boolean;  // 工具结果是否要求 `name` 字段（默认：false）
  requiresAssistantAfterToolResult?: boolean; // 工具结果之后是否必须跟一条助手消息（默认：false）
  requiresNonNullAssistantContent?: boolean; // 回放的无文本助手消息是否必须发送 "" 而不是 null 内容（默认：false）
  requiresThinkingAsText?: boolean;  // 思考块是否必须转换为文本（默认：false）
  requiresReasoningContentOnAssistantMessages?: boolean; // 启用推理时，所有回放的助手消息是否都必须包含空 reasoning_content（默认：对 DeepSeek 自动检测）
  thinkingFormat?: 'openai' | 'openrouter' | 'deepseek' | 'together' | 'baseten' | 'zai' | 'qwen' | 'chat-template' | 'qwen-chat-template' | 'string-thinking'; // 推理参数格式：'openai' 使用 reasoning_effort，'openrouter' 使用 reasoning: { effort }，'deepseek' 使用 thinking: { type } 加受支持时的 reasoning_effort，'together' 使用 reasoning: { enabled } 加受支持时的 reasoning_effort，'baseten' 使用可配置的 chat_template_args 加受支持时的 reasoning_effort，'zai' 使用 thinking: { type }，'qwen' 使用 enable_thinking，'chat-template' 使用可配置的 chat_template_kwargs，'qwen-chat-template' 使用 chat_template_kwargs.enable_thinking 和 preserve_thinking，'string-thinking' 使用顶层 thinking（默认：openai）
  chatTemplateKwargs?: Record<string, string | number | boolean | null | { '$var': 'thinking.enabled' | 'thinking.effort' | 'thinking.budget'; omitWhenOff?: boolean }>; // chat_template_kwargs 值；使用 $var 表示 pi 控制的思考值
  chatTemplateArgs?: Record<string, string | number | boolean | null | { '$var': 'thinking.enabled' | 'thinking.effort' | 'thinking.budget'; omitWhenOff?: boolean }>; // thinkingFormat: 'baseten' 的 chat_template_args 值；使用 $var 表示 pi 控制的思考值
  thinkingTokenBudgetField?: 'thinking_token_budget' | 'thinking_budget' | 'thinking_budget_tokens'; // 顶层字段，用于根据 thinkingBudgets 限制推理词元数（vLLM / Qwen / llama.cpp）。默认关闭。
  supportsThinkingTokenBudget?: boolean; // thinkingTokenBudgetField: 'thinking_token_budget'（vLLM）的别名。优先使用 thinkingTokenBudgetField。默认：false。
  cacheControlFormat?: 'anthropic';  // 在系统提示词、最后一个工具和最后一条用户/助手文本内容上使用 Anthropic 风格的 cache_control
  openRouterRouting?: OpenRouterRouting; // OpenRouter 路由偏好（默认：{}）
  vercelGatewayRouting?: VercelGatewayRouting; // Vercel AI Gateway 路由偏好（默认：{}）
}

interface OpenAIResponsesCompat {
  supportsDeveloperRole?: boolean;   // 提供方支持 `developer` 角色还是 `system`（默认：true）
  sessionAffinityFormat?: 'openai' | 'openai-nosession' | 'openrouter'; // 会话亲和性头格式：'openai' 发送 `session_id` 和 `x-client-request-id`；'openai-nosession' 发送 `x-client-request-id`；'openrouter' 发送 `x-session-id`。不影响 `prompt_cache_key` 请求体参数（默认：自动检测）
  supportsLongCacheRetention?: boolean; // 提供方是否支持 `prompt_cache_retention: "24h"`（默认：true）
  supportsStrictMode?: boolean;      // 提供方是否支持严格 JSON-schema 函数工具（默认：false；在内置 OpenAI 模型的元数据中启用）
  supportsOpenAIGrammarTools?: boolean; // 是否发出 OpenAI 自定义 Lark/regex 语法工具；false 回退到普通函数工具（默认：false；生成的目录为支持的模型启用）
}
```

启用提示词缓存时，OpenRouter 请求从 `sessionId` 发送 `x-session-id`。除非 `sendSessionAffinityHeaders` 显式为 false，Chat Completions 和 Anthropic Messages 都会自动检测 OpenRouter 端点。在 Anthropic 兼容模型上，`sessionAffinityFormat: "openrouter"` 选择 `x-session-id`；未设置时使用现有的 `x-session-affinity` 格式。显式请求头优先于生成的请求头。

如果未设置 `compat`，库会回退到基于 URL 的检测。如果 `compat` 部分设置，未指定的字段使用检测到的默认值。这对于以下情况很有用：

- **LiteLLM 代理**：可能不支持 `store` 字段
- **自定义推理服务器**：可能使用非标准字段名
- **自托管端点**：功能支持可能不同

## 用于测试的 Faux 提供方 <a id="faux-provider-for-tests"></a>

`fauxProvider()` 构建一个内存提供方，带有用于测试和演示的脚本化响应：

```typescript
import {
  createModels,
  fauxAssistantMessage,
  fauxProvider,
  fauxText,
  fauxThinking,
  fauxToolCall,
} from '@earendil-works/pi-ai';

const faux = fauxProvider({
  tokensPerSecond: 50 // 可选
});

const models = createModels();
models.setProvider(faux.provider);

const model = faux.getModel();
const context = {
  messages: [{ role: 'user', content: 'Summarize package.json and then call echo', timestamp: Date.now() }]
};

faux.setResponses([
  fauxAssistantMessage([
    fauxThinking('Need to inspect package metadata first.'),
    fauxToolCall('echo', { text: 'package.json' })
  ], { stopReason: 'toolUse' })
]);

const first = await models.complete(model, context, {
  sessionId: 'session-1',
  cacheRetention: 'short'
});
context.messages.push(first);

context.messages.push({
  role: 'toolResult',
  toolCallId: first.content.find((block) => block.type === 'toolCall')!.id,
  toolName: 'echo',
  content: [{ type: 'text', text: 'package.json contents here' }],
  isError: false,
  timestamp: Date.now()
});

faux.setResponses([
  fauxAssistantMessage([
    fauxThinking('Now I can summarize the tool output.'),
    fauxText('Here is the summary.')
  ])
]);

const s = models.stream(model, context);
for await (const event of s) {
  console.log(event.type);
}

// 可选：多个 faux 模型用于模型切换测试
const multiModel = fauxProvider({
  provider: 'faux-multi',
  models: [
    { id: 'faux-fast', reasoning: false },
    { id: 'faux-thinker', reasoning: true }
  ]
});
models.setProvider(multiModel.provider);
const thinker = multiModel.getModel('faux-thinker');

console.log(thinker?.reasoning);
console.log(faux.getPendingResponseCount());
console.log(faux.state.callCount);
```

说明：
- 响应按请求开始顺序从队列中消费。
- 如果队列为空，faux 提供方返回带 `errorMessage: "No more faux responses queued"` 的助手错误消息。
- 使用 `faux.setResponses([...])` 替换剩余队列，使用 `faux.appendResponses([...])` 添加更多响应。
- `faux.models` 暴露所有 faux 模型。`faux.getModel()` 返回第一个，`faux.getModel(id)` 返回指定模型。
- 使用 `fauxAssistantMessage(...)` 构建脚本化的助手回复。使用 `fauxText(...)`、`fauxThinking(...)` 和 `fauxToolCall(...)` 构建内容块，无需手动填写底层字段。
- 用量按大约每 4 个字符 1 个词元估算。当存在 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，会自动模拟提示词缓存读取和写入。
- 工具调用参数通过 `toolcall_delta` 分块增量流式传输。
- 默认情况下，每个流式分块在其自己的微任务上发出。设置 `tokensPerSecond` 以按实时节奏交付分块。
- 预期用途是每个句柄一个确定性的脚本化流程。如果需要独立的并发流程，请创建具有不同 `provider` ID 的独立 faux 提供方。

## 跨提供方交接 <a id="cross-provider-handoffs"></a>

该库支持在同一对话内不同 LLM 提供方之间的无缝交接。这允许你在会话中途切换模型，同时保留上下文，包括文本、工具调用和工具结果。

当来自一个提供方的消息被发送到不同提供方时，库会自动转换它们以保持兼容：

- **用户和工具结果消息**原样传递
- **来自同一提供方、API 和模型的助手消息**原样保留，包括思考块
- **来自不同模型的助手消息**会丢弃其思考块。签名和加密推理只对产生它们的模型有效，而作为纯文本发送的可读思考会让新模型将其视为回复的一部分
- **工具调用和常规文本**原样保留

```typescript
import { createModels, type Context } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';
import { googleProvider } from '@earendil-works/pi-ai/providers/google';

const models = createModels();
models.setProvider(anthropicProvider());
models.setProvider(openaiProvider());
models.setProvider(googleProvider());

const context: Context = { messages: [] };

// 从 Claude 开始
const claude = models.getModel('anthropic', 'claude-sonnet-4-5')!;
context.messages.push({ role: 'user', content: 'What is 25 * 18?', timestamp: Date.now() });
context.messages.push(await models.completeSimple(claude, context, { reasoning: 'medium' }));

// 切换到 GPT-5——它能看到 Claude 的答案，但看不到 Claude 的思考
const gpt5 = models.getModel('openai', 'gpt-5-mini')!;
context.messages.push({ role: 'user', content: 'Is that calculation correct?', timestamp: Date.now() });
context.messages.push(await models.complete(gpt5, context));

// 切换到 Gemini
const gemini = models.getModel('google', 'gemini-2.5-flash')!;
context.messages.push({ role: 'user', content: 'What was the original question?', timestamp: Date.now() });
const geminiResponse = await models.complete(gemini, context);
```

所有提供方都能处理来自其他提供方的消息——文本、工具调用和结果（包括图像）、思考块（模型变化时丢弃），以及带部分内容的中止消息。这支持灵活的工作流：从快速模型开始，切换到能力更强的模型处理复杂推理，或在提供方中断期间保持连续性。

## 系统消息 <a id="system-messages"></a>

`Context.systemPrompt` 和 `Context.tools` 是开头系统消息的简写。公共入口（`Models.stream()`、`streamSimple()`、`complete()`、`completeSimple()`）接受 `Context` 并调用一次 `normalizeContext()`；其下所有内容（包括 `Provider.stream()`、`ProviderStreams` 和 API 实现模块）接收得到的 `TranscriptContext`，它只包含 `messages`。对话记录还可以在对话更靠后的位置携带系统消息，以更改提示词或工具集而不重写历史：

```typescript
interface SystemMessage {
  role: "system";
  content: string | TextContent[];             // 开头：基础提示词；后续：附加指令
  sections?: Record<string, string | null>;    // 命名提示词区段；后续消息按名称修补，null 移除
  toolsAdded?: Tool[];                         // 在此处变为可用的工具
  toolsRemoved?: ToolReference[];              // 在此处停止可用的工具
  timestamp: number;
}
```

区段是在 `content` 之后逐字渲染的不透明文本，以空行连接。保持每个区段自定界（标签、标题），以便模型能将更新与原始内容关联。按顺序回放每条系统消息即可得到当前提示词和工具；回放辅助函数接受消息列表：

```typescript
import { getCurrentSystemPrompt, getCurrentTools } from "@earendil-works/pi-ai";

const messages: Message[] = [
  { role: "system", content: "You are helpful.", sections: { rules: "<rules>Be brief.</rules>" }, toolsAdded: [readTool], timestamp: 1 },
  { role: "user", content: "hi", timestamp: 2 },
  { role: "system", content: "", sections: { rules: "<rules>Be thorough.</rules>" }, toolsRemoved: [{ name: "read" }], timestamp: 3 },
];
getCurrentSystemPrompt(messages); // "You are helpful.\n\n<rules>Be thorough.</rules>"
getCurrentTools(messages);        // []
```

自定义 `Provider` 或 `ProviderStreams` 实现从 `context.messages` 以相同方式读取提示词和工具；在该层不存在 `context.systemPrompt` 和 `context.tools`。

接受对话中途系统消息的模型（模型 compat 设置中的 `supportsMidConvoSystemMessages`，由生成的目录为已验证模型设置）会原地接收每条后续系统消息，因此缓存前缀保持不变；区段变化会按名称向模型标明。其他所有模型接收 `collapseSystemMessages(transcript)`：将回放的提示词和当前工具作为开头的系统消息，后续系统消息被丢弃。还设置了 `supportsMidConvoToolChanges` 的 Anthropic 模型会将工具变化作为原生块发送（`inline-tools-2026-09-15` beta）：顶层工具列表保存初始工具加一个稳定的延迟占位符，且从不改变；后续工具通过值定义在 `tool_addition` 块中（现有名称下的新定义替换旧定义），移除则是 `tool_removal` 引用，因此工具变化不会使提示词缓存失效。这需要至少一个初始工具；否则当前工具列表会与系统文本一起在顶层发送。设置了 `supportsAdditionalTools` 的 OpenAI Responses 模型会在 `additional_tools` 项中声明每个工具，类似 Codex：初始工具集中放在输入开头的一项中，后续添加和重新定义放在其消息处，没有顶层工具列表。后续项替换较早项的同名定义，但不能替换顶层工具或移除任何工具，因此移除以文本宣布，后续更新重述仍不可用的工具，对已移除工具的调用在执行时失败。仅设置了 `supportsToolSearch` 的 OpenAI Responses 模型，以及设置了 `supportsMidConvoToolAdditions` 的 Kimi 模型，会将新工具锚定在其消息处；移除或重新声明名称会将截至该点的工具状态一次性移入顶层列表。其他所有情况都在顶层发送当前工具列表。

## 上下文序列化 <a id="context-serialization"></a>

`Context` 对象可以使用标准 JSON 方法轻松序列化和反序列化，从而可以简单地持久化对话、实现聊天历史，或在服务之间传输上下文：

```typescript
const context: Context = {
  systemPrompt: 'You are a helpful assistant.',
  messages: [
    { role: 'user', content: 'What is TypeScript?', timestamp: Date.now() }
  ]
};

const model = models.getModel('openai', 'gpt-4o-mini')!;
const response = await models.complete(model, context);
context.messages.push(response);

// 序列化整个上下文
const serialized = JSON.stringify(context);

// 保存到数据库、localStorage、文件等
localStorage.setItem('conversation', serialized);

// 稍后：反序列化并继续对话
const restored: Context = JSON.parse(localStorage.getItem('conversation')!);
restored.messages.push({ role: 'user', content: 'Tell me more about its type system', timestamp: Date.now() });

// 使用任何模型继续
const newModel = models.getModel('anthropic', 'claude-3-5-haiku-20241022')!;
const continuation = await models.complete(newModel, restored);
```

模型也是普通可序列化数据——不附带函数或实现——因此持久化“此对话使用的是哪个模型”只需一次 `JSON.stringify`。

> **注意**：如果上下文包含图像（如图像输入一节所示以 base64 编码），它们也会被序列化。

## 浏览器用法 <a id="browser-usage"></a>

该库支持浏览器环境。核心入口和提供方工厂无副作用，可干净打包。浏览器中不提供环境变量，因此请显式传入 API 密钥——或注入 `CredentialStore`（例如基于 localStorage），让提供方认证从存储的凭据解析：

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';

const models = createModels();
models.setProvider(anthropicProvider());

const model = models.getModel('anthropic', 'claude-3-5-haiku-20241022')!;
const response = await models.complete(model, {
  messages: [{ role: 'user', content: 'Hello!', timestamp: Date.now() }]
}, {
  apiKey: 'your-api-key'
});
```

> **安全警告**：在前端代码中暴露 API 密钥很危险。任何人都可以提取和滥用你的密钥。仅将此方法用于内部工具或演示。对于生产应用，请使用后端代理来保护你的 API 密钥。

浏览器兼容性说明：

- 浏览器环境不支持 Amazon Bedrock（`bedrock-converse-stream`）。它仍可能出现在模型列表中；调用会在运行时失败。
- OAuth 登录流程仅限 Node。它们通过打包器不可见的导入进行懒加载，因此注册支持 OAuth 的提供方不会将仅 Node 代码拉入浏览器包——只有实际登录才会。
- 如果 Web 应用需要 Bedrock 或基于 OAuth 的认证，请使用服务器端代理或后端服务。

## 打包与 Tree Shaking <a id="bundling-and-tree-shaking"></a>

为了获得小体积包和低开销的非打包脚本，请导入模型运行时以及你需要的提供方：

```typescript
import { createModels } from '@earendil-works/pi-ai/models';
import { openaiProvider } from '@earendil-works/pi-ai/providers/openai';

const models = createModels();
models.setProvider(openaiProvider());
```

规则：

- `@earendil-works/pi-ai/models` 导出模型运行时（`createModels`、`createProvider`、模型辅助函数及其类型），不含 schema 校验、内置目录或 SDK 实现。其他类型仍可从根入口使用 `import type`。
- `@earendil-works/pi-ai` 是核心入口，不导入内置目录、真实提供方工厂或 SDK 实现，但会立即导入 schema 校验（pi-schema）。非打包的 Node 脚本不会对未使用的导出进行 tree-shake；当只需要这些子路径时，优先使用 `./models`、`./providers/faux` 和特定的 `./utils/*`。
- `@earendil-works/pi-ai/providers/<provider>` 仅导入该提供方的目录和懒加载 API 包装器。
- `@earendil-works/pi-ai/providers/all` 导入每个内置提供方工厂和所有目录。仅在你想要完整内置集合时使用。
- 使用代码拆分时，提供方 SDK 保留在懒加载分块中，并在首次请求时加载。
- 不使用代码拆分时，打包器会将可达的懒加载 API 实现合并到单个包中。单提供方包随后包含该提供方的 SDK；`providers/all` 包含所有静态可见的 SDK。Bedrock 是例外：其 AWS SDK 实现通过对打包器不透明的仅 Node 导入加载。
- 直接导入 `@earendil-works/pi-ai/api/<api-id>` 会立即加载该 API 实现及其 SDK。

在新的打包应用中避免使用 `@earendil-works/pi-ai/compat`；它保留旧全局 API，并导入完整的内置提供方目录。

对于单文件 Node ESM 包，一些 SDK 依赖在内部可能仍使用动态 CommonJS `require()`。如果你看到 `Dynamic require of "child_process" is not supported` 之类的错误，请在包中添加 Node `require` 兼容层。使用 esbuild：

```bash
esbuild app.js --bundle --platform=node --format=esm \
  --banner:js='import { createRequire } from "module";const require = createRequire(import.meta.url);' \
  --outfile=app.bundle.js
```

这仅适用于 Node 包；它不是浏览器或 Cloudflare Workers 的变通方案。

Bedrock 仅限 Node。像其他提供方一样添加它：

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { amazonBedrockProvider } from '@earendil-works/pi-ai/providers/amazon-bedrock';

const models = createModels();
models.setProvider(amazonBedrockProvider());
```

在普通 Node 包用法和代码拆分包中，Bedrock 会懒加载其 AWS SDK 实现。对于必须包含 Bedrock 支持的独立单文件包，请显式注册实现模块：

```typescript
import { setBedrockProviderModule } from '@earendil-works/pi-ai/api/bedrock-converse-stream.lazy';
import { bedrockProviderModule } from '@earendil-works/pi-ai/bedrock-provider';

setBedrockProviderModule(bedrockProviderModule);
```

该显式覆盖会将 AWS SDK 打包进来。没有它，Bedrock 的不透明运行时导入会期望包的 Bedrock 实现文件在运行时可用。

在动态导入处拆分的 Node 包（esbuild `splitting: true`）可以将 Bedrock 和 OAuth 登录流程保留在包内但保持懒加载：用字面量动态导入注册加载器，打包器会将其转换为首次使用时加载的分块：

```typescript
import { registerLazyBedrockProvider } from '@earendil-works/pi-ai/lazy-bedrock-provider';
import { registerLazyOAuthFlows } from '@earendil-works/pi-ai/lazy-oauth';

registerLazyBedrockProvider();
registerLazyOAuthFlows();
```

两个模块都仅限 Node；绝不要将它们导入浏览器包。

### 提供方范围的环境覆盖

在流选项中传入 `env`，将提供方配置限定到某个请求。在提供方认证和配置（例如 Cloudflare 账号 ID、Azure OpenAI 设置、Vertex 项目/位置、Bedrock 设置、`PI_CACHE_RETENTION` 以及 `HTTP_PROXY`/`HTTPS_PROXY`）中，`env` 中的值会优先于进程环境变量使用。

```typescript
const models = builtinModels();
const model = models.getModel('cloudflare-ai-gateway', 'workers-ai/@cf/zai-org/glm-5.3')!;

const response = await models.complete(model, context, {
  env: {
    CLOUDFLARE_API_KEY: '...',
    CLOUDFLARE_ACCOUNT_ID: 'account-id',
    CLOUDFLARE_GATEWAY_ID: 'gateway-id'
  }
});
```

当一个进程需要按请求使用不同的提供方设置，或环境变量不应泄漏到提供方调用中时，使用此选项。

## OAuth 提供方 <a id="oauth-providers"></a>

若干提供方支持 OAuth 认证，而不是静态 API 密钥：

- **Anthropic**（Claude Pro/Max 订阅）
- **OpenAI**（Sign in with ChatGPT：将 ChatGPT 订阅用于 OpenAI API）
- **OpenAI Codex**（ChatGPT Plus/Pro 订阅，可访问 GPT-5.x Codex 模型）
- **GitHub Copilot**（Copilot 订阅）
- **OpenRouter**（生成用户控制的 API 密钥的 OAuth PKCE）
- **Google AI Ultra 方案**（需要你自己的 Google 客户端，见下文）

这些提供方都在 `provider.auth.oauth` 上携带 `OAuthAuth`，包含三个操作：`login(interaction)` 使用提供方中立的 `AuthInteraction.prompt()`/`notify()` 协议并返回凭据，`refresh(credential, signal)` 在适用时刷新即将过期的凭据，`toAuth(credential)` 派生请求认证（GitHub Copilot 的按账号基础 URL 来自这里）。提供方登录交互和刷新调用始终携带具体的中止信号。刷新是自动的：`models.getAuth(providerId)` 和请求路径会在凭据存储锁下刷新过期令牌，因此并发请求和进程不会重复刷新。OpenRouter 的 OAuth 流程返回永久 API 密钥，因此其刷新操作是空操作。

```typescript
import { createModels } from '@earendil-works/pi-ai';
import { anthropicProvider } from '@earendil-works/pi-ai/providers/anthropic';

const models = createModels({ credentials: myStore }); // 持久化 CredentialStore
models.setProvider(anthropicProvider());

// 登录：Models 驱动流程并持久化凭据
await models.login('anthropic', 'oauth', {
  prompt: async (p) => {
    // p.type: 'text' | 'secret' | 'select' | 'manual_code'
    // manual_code 提示与本地回调服务器竞速；服务器胜出时 p.signal 中止提示
    // select 可以指定默认选项（p.default），应用无需询问即可选择
    return await askUser(p.message);
  },
  notify: (event) => {
    // event.type: 'info' | 'auth_url' | 'device_code' | 'progress'
    if (event.type === 'info') {
      console.log(event.message);
      for (const link of event.links ?? []) console.log(`${link.label ?? 'More information'}: ${link.url}`);
    }
    if (event.type === 'auth_url') console.log(`Open: ${event.url}`);
    if (event.type === 'device_code') console.log(`Code: ${event.userCode} at ${event.verificationUri}`);
    if (event.type === 'progress') console.log(event.message);
  },
});

// 从此以后，请求会自动解析和刷新令牌
const model = models.getModel('anthropic', 'claude-sonnet-4-5')!;
await models.complete(model, context);

// 登出
await models.logout('anthropic');
```

浏览器登录会将浏览器送回流程在这台机器上启动的回环回调服务器。如果应用的浏览器无法访问它（例如运行在远程机器上的 Web 应用），可以通过交互对象可选的 `catchRedirect` 成员自行捕获重定向。流程会以提供方接受的地址（`accepts`：`exact`、`loopback` 或 `any`）、重定向将携带的 `state`，以及流程不再等待时中止的 `signal` 调用它。应用返回浏览器应被送回的目标地址，以及一个 `wait()`，它解析为浏览器到达的完整地址；当无法捕获此请求时解析为 `undefined`，流程随后自行监听。将重定向 URL 粘贴到 `manual_code` 提示中在两种情况下都有效。目前 Radius 使用它；其他流程自行监听。

```typescript
await models.login('radius', 'oauth', {
  prompt, notify,
  catchRedirect: async ({ accepts, state, signal }) => {
    if (accepts.type === 'exact' || !state) return undefined; // 此应用无法服务该地址
    const uri = `${myAppOrigin}/oauth/callback`;           // 例如 http://127.0.0.1:8080/oauth/callback
    return { uri, wait: () => myCallbackRoute.next(state, signal) }; // 解析为完整回调 URL
  },
});
```

Google AI Ultra 方案提供方不属于 `builtinProviders()`。Google 分别批准每个应用的 OAuth 客户端，不允许应用共享，因此 pi-ai 不自带。请在你自己的 Google Cloud 项目中注册 `Desktop app` 客户端，让 Google 批准它，并用它添加提供方。Google 还通过 `User-Agent`（`<app>/<version>`）识别应用，因此请设置应用的客户端身份（见[客户端身份](#client-identity)）：

```typescript
import { googleAiUltraProvider } from '@earendil-works/pi-ai/providers/google-ai-ultra';

models.setProvider(googleAiUltraProvider({ clientId: '<your client id>', clientSecret: '<your client secret>' }));
```

### Vertex AI <a id="vertex-ai"></a>

Vertex AI 模型支持 Google Cloud API 密钥或 Application Default Credentials（ADC）。其提供方自有的 API 密钥登录流程可以配置任一方法：

- **API 密钥**：设置 `GOOGLE_CLOUD_API_KEY` 或在调用选项中传入 `apiKey`。
- **本地开发（ADC）**：运行 `gcloud auth application-default login`
- **CI/生产（ADC）**：将 `GOOGLE_APPLICATION_CREDENTIALS` 设置为指向服务账号 JSON 密钥文件

使用 ADC 时，还需设置 `GOOGLE_CLOUD_PROJECT`（或 `GCLOUD_PROJECT`）和 `GOOGLE_CLOUD_LOCATION`。你也可以在调用选项中传入 `project`/`location`。使用 `GOOGLE_CLOUD_API_KEY` 时，`project` 和 `location` 不是必需的。

```bash
# 本地（使用你的用户凭据）
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT="my-project"
export GOOGLE_CLOUD_LOCATION="us-central1"

# CI/生产（服务账号密钥文件）
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/service-account.json"
```

官方文档：[Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials)

### CLI 登录 <a id="cli-login"></a>

最快的认证方式：

```bash
npx @earendil-works/pi-ai login              # 交互式选择提供方
npx @earendil-works/pi-ai login anthropic    # 登录到特定提供方
npx @earendil-works/pi-ai list               # 列出可用提供方
```

凭据保存在当前目录的 `auth.json` 中。

### 编程式 OAuth <a id="programmatic-oauth"></a>

内置登录和刷新流程是私有的提供方实现。请使用提供方自有的 `OAuthAuth`，它与 `CredentialStore` 组合，并通过 `Models` 获得带锁自动刷新。`@earendil-works/pi-ai/oauth` 入口仅保留 coding-agent 扩展 OAuth 兼容性所需的类型声明。

提供方说明：

**OpenAI Codex**：已被 OpenAI 提供方上的 Sign in with ChatGPT 取代。需要 ChatGPT Plus 或 Pro 订阅。提供对具有扩展上下文窗口和推理能力的 GPT-5.x Codex 模型的访问。当流选项中提供 `sessionId` 且 `cacheRetention` 不为 `"none"` 时，库会自动处理基于会话的提示词缓存。你可以在流选项中设置 `transport` 为 `"sse"`、`"websocket"` 或 `"auto"`，以选择 Codex Responses 传输方式。当使用 WebSocket 且具有 `sessionId` 并启用缓存保留时，连接按会话复用，并在 5 分钟不活动后过期。完成后调用 `cleanupSessionResources(sessionId)`，以免池化连接使进程保持存活。

**Azure OpenAI (Responses)**：仅使用 Responses API。设置 `AZURE_OPENAI_API_KEY` 以及 `AZURE_OPENAI_BASE_URL` 或 `AZURE_OPENAI_RESOURCE_NAME`。`AZURE_OPENAI_BASE_URL` 同时支持 `https://<resource>.openai.azure.com` 和 `https://<resource>.cognitiveservices.azure.com`；根端点会自动规范化到 `.../openai/v1`。如有需要，使用 `AZURE_OPENAI_API_VERSION`（默认为 `v1`）覆盖 API 版本。部署名称默认被视为模型 ID；使用 `azureDeploymentName` 或 `AZURE_OPENAI_DEPLOYMENT_NAME_MAP`（逗号分隔的 `model-id=deployment` 对，例如 `gpt-4o-mini=my-deployment,gpt-4o=prod`）覆盖。基于部署的旧 URL 有意不受支持。

**GitHub Copilot**：如果你遇到 "The requested model is not supported" 错误，请在 VS Code 中手动启用该模型：打开 Copilot Chat，点击模型选择器，选择该模型（带警告图标），然后点击 "Enable"。

## 从旧全局 API 迁移 <a id="migrating-from-the-old-global-api"></a>

较早版本暴露全局 API：`stream()`/`complete()` 通过全局注册表按 `model.api` 分发，同步 `getModel()`/`getModels()`/`getProviders()` 目录读取，`registerApiProvider()`、`getEnvApiKey()`，以及各 API 的懒加载流函数。该套 API 在**兼容入口**上保持不变：

```typescript
// 之前
import { getModel, complete } from '@earendil-works/pi-ai';

// 之后（行为完全相同，只改一条导入路径）
import { getModel, complete } from '@earendil-works/pi-ai/compat';
```

Compat 是根入口的严格超集，因此文件可以整体切换其导入路径。它将在未来版本中移除；请迁移到 `createModels()` + 提供方工厂：

| 旧 | 新 |
|-----|-----|
| `getModel('openai', 'gpt-4o-mini')` | `models.getModel('openai', 'gpt-4o-mini')` 或来自 `providers/all` 的 `getBuiltinModel()` |
| `getModels('anthropic')` / `getProviders()` | `models.getModels('anthropic')` / `models.getProviders()` 或 `getBuiltin*` |
| `stream(model, ctx, opts)`（环境变量密钥注入） | `models.stream(model, ctx, opts)`（提供方认证解析） |
| `registerApiProvider({ api, stream, streamSimple })` | `createProvider({ id, auth, models, api })` + `models.setProvider()` |
| `getEnvApiKey('openai')` | `await models.getAuth(model.provider)` |
| `streamAnthropic(model, ctx, opts)` | 来自 `@earendil-works/pi-ai/api/anthropic-messages` 的 `stream`，或集合中的提供方 |
| `registerFauxProvider()` | `fauxProvider()` + `models.setProvider()` |
| `getImageModel('openrouter', id)` / `generateImages(model, ctx, { apiKey })` | `models.getModelOfType('image', 'openrouter', id)` / `models.generateImages(model, ctx)` |

曾短暂存在的独立 `ImagesModels`/`ImagesProvider` 集合（`createImagesModels()`、`createImagesProvider()`、`openrouterImagesProvider()`、`builtinImagesModels()`）已移除：图像模型现在位于常规提供方上。将 `builtinImagesModels()` 替换为 `builtinModels()`，`imagesModels.getModel()` 替换为 `models.getModelOfType('image', ...)`，`createImagesProvider({ models, api })` 替换为 `createProvider({ models, images })`。旧的复数图像类型名称已移除；请使用 `ImageModel` 和 `ImageApi`，并在图像模型字面量中添加 `type: "image"`。

## 开发 <a id="development"></a>

### 添加新提供方

添加新的 LLM 提供方需要跨多个文件进行修改。分层布局：API 实现位于 `src/api/`，提供方工厂位于 `src/providers/`，稳定的生成目录包装器位于 `src/providers/<id>.models.ts`，而 `src/models.generated.ts` 注册它们。本清单涵盖所有必要步骤：

#### 1. 核心类型（`src/types.ts`）

- 如果是新 API，将 API 标识符添加到 `KnownApi`（例如 `"bedrock-converse-stream"`）
- 将提供方名称添加到 `KnownProvider`（例如 `"amazon-bedrock"`）
- 将选项类型添加到 `ApiOptionsMap`

#### 2. API 实现（`src/api/<api-id>.ts`，仅新 API）

创建新的 API 实现文件（例如 `bedrock-converse-stream.ts`），恰好导出 `stream` 和 `streamSimple`，外加：

- 扩展 `StreamOptions` 的选项接口（例如 `BedrockOptions`）
- 消息转换函数，将 `TranscriptContext` 消息转换为提供方格式；使用 `getInitialSystemMessage()`、`getCurrentTools()` 和 `resolveTranscript()` 从记录中读取提示词和工具
- 如果提供方支持工具，则进行工具转换
- 响应解析，以发出标准化事件（`text`、`tool_call`、`thinking`、`usage`、`stop`）

添加懒加载包装器 `src/api/<api-id>.lazy.ts`（通过 `lazyApi()` 提供 `<name>Api()`），使提供方可以引用实现而不导入其 SDK。在 `src/index.ts` 中添加任何应继续可从 `@earendil-works/pi-ai` 使用的根级 `export type` 重导出。

#### 3. 模型目录（`catalog/providers/<id>.ts`）

- 添加提供方定义并在 `catalog/providers/index.ts` 中注册；构建顺序和辅助函数见 `catalog/README.md`
- 将支持聊天/工具的提供方数据映射到 `Model`，图像生成数据映射到 `ImageModel`，models.dev 的 `type: "decision"` 条目映射到 `ClassifierModel`；水合（hydration）会按 API 将 git 忽略的 `src/providers/data/<id>.json` 值分组，而稳定的 `src/providers/<id>.models.ts` 包装器直接从这些 JSON 键派生精确的模型/API 类型
- 保持模型 ID 在每个提供方和模型类型内唯一；当上游模型支持多种操作时发出独立条目
- 在提供方定义中处理提供方特定的特殊情况（定价格式、能力标志、模型 ID 转换）

#### 4. 提供方工厂（`src/providers/<id>.ts`）

- 用 `createProvider()` 连接目录 + 认证 + 懒加载 API 包装器
- 认证：标准密钥提供方使用 `envApiKeyAuth`，环境认证（AWS 配置文件、ADC）使用自定义 `ApiKeyAuth`，存在 OAuth 流程时使用 `lazyOAuth`
- 在 `src/providers/all.ts` 中注册工厂
- 如果是新 API：在 `src/compat.ts` 的内置列表中注册它；`package.json` 中的 `./api/*` 子路径导出已覆盖新模块

#### 5. 测试（`test/`）

创建或更新测试文件以覆盖新提供方：

- `stream.test.ts` - 基本流式传输和工具使用
- `tokens.test.ts` - 词元用量报告
- `abort.test.ts` - 请求取消
- `empty.test.ts` - 空消息处理
- `context-overflow.test.ts` - 上下文限制错误
- `unicode-surrogate.test.ts` - Unicode 处理
- `tool-call-without-result.test.ts` - 孤立工具调用
- `image-tool-result.test.ts` - 工具结果中的图像
- `total-tokens.test.ts` - 词元计数准确性
- `cross-provider-handoff.test.ts` - 跨提供方上下文回放
- `providers.test.ts` - 提供方列表和认证解析

对于 `cross-provider-handoff.test.ts`，至少添加一个提供方/模型对。如果提供方暴露多个模型系列（例如 GPT 和 Claude），每个系列至少添加一个对。

对于具有非标准认证的提供方（AWS、Google Vertex），创建类似 `bedrock-utils.ts` 的实用工具，带凭据检测辅助函数。

#### 6. Coding Agent 集成（`../coding-agent/`）

更新 `src/core/model-resolver.ts`：

- 在 `defaultModelPerProvider` 中添加该提供方的默认模型 ID

更新 `src/cli/args.ts`：

- 在帮助文本中添加环境变量文档

更新 `docs/providers.md`：

- 添加设置说明、环境变量和 `auth.json` 键

#### 7. 文档

更新 `packages/ai/README.md`：

- 添加到支持的提供方表格
- 记录任何提供方特定选项或认证要求
- 将环境变量添加到环境变量一节

#### 8. 变更日志

在 `packages/ai/CHANGELOG.md` 的 `## [Unreleased]` 下添加条目：

```markdown
### Added
- Added support for [Provider Name] provider ([#PR](link) by [@author](link))
```

## 许可证 <a id="license"></a>

MIT