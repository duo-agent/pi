# Codemode

`codemode` 工具让模型编写 JavaScript 脚本，调用 pi 的其他工具并运行非 LLM 模型，例如决策模型和图片模型。只有脚本的输出会到达模型，因此脚本可以并行运行调用，并在模型看到之前过滤大型结果。启用方法请参见[启用 codemode](cli.md#enable-codemode)。

<a id="scripts"></a>

## 脚本

工具输入是原始 JavaScript 源代码，不是 JSON，也不是 Markdown 代码围栏。它在 QuickJS 沙箱中作为 async 函数体运行，因此顶层 `await` 和 `return` 有效。沙箱没有 Node API、文件系统、网络或计时器；脚本只能通过工具和 `models` 接触外部世界。

脚本可以以选项行开头。它必须是第一行；选项行出现在其他任何位置都会在脚本运行之前使调用失败：

```js
// @options: {"max_output_tokens": 2000, "timeout_ms": 60000}
```

- `max_output_tokens`（默认 10000）限制输出。更长的输出保留开头和结尾，完整文本写入临时文件，其路径包含在结果中。当脚本输出的文本和 base64 图片数据超过 16777216 个字符，或 `text()`、`image()` 和 `console` 调用达到 100000 次时，脚本失败；请改用工具将大数据写入文件。
- `timeout_ms` 是整个脚本的硬性截止时间，包括等待空闲工作进程。默认未设置。图片生成可能需要几分钟，因此不要为生成图片的脚本设置很短的截止时间。

结果以 `Script completed` 或 `Script failed` 开头，随后是墙钟时间和输出。文本和图片项按顺序出现，每项占一行。当输出有多个文本项（来自 `text()` 或 `return`）时，每个都以 `==> text N/M <==` 行开头。`console` 调用随后出现在一个 `<console_output>` 块中，每次调用一行。失败的脚本保留其部分输出，随后是 `Script error:` 和错误。工具调用是真实的：失败之前的调用不会被撤销。脚本结束时仍在运行的调用会被取消，未 await 的 promise 会被丢弃。

<a id="globals"></a>

## 全局对象

| 全局对象 | 用途 |
|---|---|
| `tools.<name>(args)` | 调用工具。参见[调用工具](#call-tools)。 |
| `text(value)` | 向输出添加文本项。字符串按原样添加，其他值作为 JSON 添加。 |
| `image(value)` | 向输出添加图片：base64 `data:` URL、`{ image_url }` 对象，或图片块 `{ type: "image", data, mimeType }`（例如 MCP 工具和 `models.generateImages()` 返回的）。不支持远程 URL。接受 PNG、JPEG、GIF 和 WebP。每张图片也会保存到临时文件，结果在图片之前给出路径。 |
| `console.log(...)` | 在其他输出之后向 `<console_output>` 块添加一行。参数用空格连接；`info`、`warn`、`error` 和 `debug` 作用相同。 |
| `return value` | 顶层 `return` 像 `text()` 一样添加值。 |
| `exit()` | 成功结束脚本。 |
| `store(key, value)` / `load(key)` | 在 `codemode` 调用之间保存小型 JSON 值。参见[存储值](#store-values)。 |
| `api(...args)` | 查找工具 API。参见[查找工具](#find-tools)。 |
| `ALL_TOOLS` | 每个可调用工具的 `{ name, description }`，包括提示词中未列出的工具。 |
| `searchTools(query, { limit?, namespace? })` | 按相关性对可调用工具排序（BM25，默认限制 8）。解析为 `{ name, description }[]`。 |
| `describeTool(name)` | 解析为工具的描述和 TypeScript 声明，或 `undefined`。 |
| `describeNamespace(name)` | 解析为命名空间（例如 MCP 服务器）的 `{ name, description?, instructions?, tools }`，或 `undefined`。 |
| `models` | 列出并运行非 LLM 模型。参见[模型](#models)。 |

<a id="call-tools"></a>

## 调用工具

会话可以调用的每个工具都是 `tools` 的方法，以其标识符命名：JavaScript 标识符中无效的字符变为 `_`，因此 MCP 工具 `mcp__dev-radius__search` 是 `tools.mcp__dev_radius__search`。仅大小写和标点与某个工具名称不同的名称会调用该工具（`tools.Bash` 即 `tools.bash`），因为在其他 harness 上训练的模型会写出这类名称。每个方法接收一个包含工具参数的对象。

调用解析的结果取决于工具：

- 具有输出模式的工具解析为结构化值。`bash` 解析为 `{ output, truncated, full_output_path?, full_output_error?, exit_code, wall_time_seconds }`，非零退出码也是如此。其 `output` 不限于模型看到的 2000 行或 50KB：它最多容纳 1 MiB，更长的输出保留首尾各 512 KiB，中间为省略标记，`truncated` 置位，完整输出位于 `full_output_path`。当完整输出无法保存时（例如临时目录已满），`full_output_error` 说明原因，`output` 只包含保留的尾部。
- MCP 工具解析为其 `CallToolResult`，包括 `isError` 和 `structuredContent`。
- `read` 解析为文件文本，或对于图片解析为图片块 `{ type: "image", data, mimeType, note }`，由 `image()` 显示。`data` 是模型将看到的 base64 图片，`note` 是随之而来的文本，例如调整大小提示。
- 其他工具（例如 `edit` 和 `write`）解析为其文本输出。

失败、被阻止或参数无效的调用以携带工具错误文本的 `Error` 拒绝。使用 `Promise.allSettled()` 保留成功调用的结果。

<a id="find-tools"></a>

## 查找工具

`codemode` 工具的描述保持不变。当工具激活时，系统提示词的 `codemode` 段落会列出脚本可以调用的工具，并每行一个地列出其命名空间（例如一个 MCP 服务器）。具有 `deferred` 暴露方式的工具（包括默认 `codemode` 暴露方式的 MCP 工具）不会被列出名称，但其命名空间会列出。工具尚未到达的命名空间（例如仍在连接的 MCP 服务器）在其没有任何工具时列为 `connecting`：脚本可以以任意拼写调用其工具（`tools.mcp__blender__render(...)`、`tools.MCP.Blender.Render(...)`），调用最多等待服务器一分钟。指出此类命名空间的查找（`api("blender")`、`describeNamespace("blender")`）以同样方式等待；跨命名空间的搜索会立即应答，并给出尚无法搜索的命名空间。Pi 在提示词开始时更新该段落，并在其更改时将其追加到对话中。只有在[设置](settings.md#tools)中的 `codemode.inlineBudget`（估计词元数，默认 0）范围内才列出声明，`only` 模式对模型隐藏的工具除外。

脚本用 `await api(...)` 查找 API，它以紧凑的 TypeScript 应答。每个参数是以下之一：

- 一个命名空间，任意拼写（`mcp__github`、`github`、`GitHub`）：其工具的签名；如果超过约 6,000 个字符，则只给出工具名称；
- 按名称指定工具（`mcp__github__get_me`、`github.get_me`，或对于最多五个同名工具使用 `get_me`）：其完整描述和签名；
- `{ query, namespace?, limit? }`：最佳匹配（默认 6），前两个作为签名，其余每个一行；在足够小可以完整显示的命名空间内，返回该命名空间；
- `{ namespace }`：该命名空间；
- 任何其他字符串：对其进行搜索。

签名显示描述的第一句话（还有更多时以 `…` 标记，搜索命中完整显示最多 600 个字符），参数说明最多 120 个字符；列表中的输出显示两级深度。一次请求全部：`return await api("github", { query: "latest release" })`。`searchTools()`、`describeTool()`、`describeNamespace()` 和 `ALL_TOOLS` 与之前一样应答。

当 `codemode` 激活时，[设置](settings.md#tools)中的 `codemode.mode` 决定其他工具的呈现方式。为 `on`（默认）时，已声明的工具保持声明，解析为值的工具会在描述中说明脚本如何调用它们以及调用解析为什么；解析为其文本的工具不作说明，因为文本是默认方式。为 `only` 时，它们对模型隐藏并改在 `codemode` 段落中列出，因此模型通过脚本调用它们。`codemode` 段落、`api()`、`describeTool()` 和 `ALL_TOOLS` 中的工具声明携带工具的提示词指南，因为系统提示词规则只涵盖已声明的工具。

<a id="store-values"></a>

## 存储值

`store(key, value)` 在字符串键下保存 JSON 值供后续 `codemode` 调用使用；存储 `undefined` 会删除该键。`load(key)` 返回该值或 `undefined`。只有脚本成功时才保留写入：每个存储值的成功脚本都会向会话追加一个 `codemode-store` 自定义条目，因此恢复的会话保留这些值，每个分支只看到其路径上写入的值。

存储用于小型状态，例如 ID、游标或摘要。单个值最多可有 262144 个 JSON 字符，所有值合计最多 1048576。不要存储图片数据；用 `image()` 显示图片，它也会将其保存到临时文件。

<a id="models"></a>

## 模型

`models` 使用会话的凭据访问模型目录并运行非 LLM 模型：决策模型（类型 `"classifier"`）回答关于 JSON 状态的有类型问题，某些模型还可回答关于图片的问题；图片模型生成图片。聊天模型会被列出，但不能从脚本运行。存在哪些决策模型和图片模型请参见[使用决策模型](models.md#use-decision-models)和[使用图片模型](models.md#use-image-models)。

```ts
type ModelType = "chat" | "image" | "classifier";

/** A catalog entry. `provider` and `id` identify it; other fields depend on the type. */
interface ModelInfo {
  type?: ModelType;
  provider: string;
  id: string;
  name: string;
  api: string;
  input: ("text" | "image")[];
  contextWindow?: number;
  [key: string]: unknown;
}

declare const models: {
  /** Every known model of a type, optionally for one provider. */
  getModelsOfType(type: ModelType, provider?: string): Promise<ModelInfo[]>;
  /** Models of a type whose provider has working credentials. */
  getAvailableOfType(type: ModelType, provider?: string): Promise<ModelInfo[]>;
  /** One catalog entry, or undefined. */
  getModelOfType(type: ModelType, provider: string, id: string): Promise<ModelInfo | undefined>;
  /** Answer `context.questions` about `context.state`; answers are in `result.answers` by question ID. */
  classify(model: ModelInfo, context: ClassifierContext): Promise<ClassifierResult>;
  /** Generate images from `context.input` text and image blocks; show `result.output` blocks with image(). Can take minutes. */
  generateImages(model: ModelInfo, context: ImagesContext, options?: ImagesOptions): Promise<ImagesResult>;
};
```

`classify()` 和 `generateImages()` 只使用 `model` 的 `provider` 和 `id`，因此 `{ provider, id }` 也可以。它们不会因模型提供方错误而抛出：请检查 `stopReason` 和 `errorMessage`。每个脚本最多同时运行四个此类调用；更多调用等待空闲槽位，因此对许多项使用 `Promise.all()` 没问题。它们的用量会被添加到 `codemode` 工具结果并计入会话费用。

各模型提供方的模型 ID 不同，例如 `typesafe/jev-latest` 和 `openrouter/typesafe/jev-1.13`。使用 `models.getAvailableOfType(type)` 查找与当前凭据配合使用的 ID。

<a id="classify"></a>

### 分类

```ts
interface ClassifierContext {
  /** The data to classify. */
  state: Record<string, unknown>;
  /** Images judged together with `state`. Only models whose `input` includes "image" accept them. */
  images?: { type: "image"; data: string; mimeType: string }[];
  /** Questions by ID. One call answers all of them. */
  questions: Record<string, ClassifierQuestion>;
}

type ClassifierQuestion =
  /** Pick one label. `criteria` maps each label to what it means. */
  | { type: "choice"; instructions: string; criteria: Record<string, string> }
  /** Score on an ordered scale. `criteria` describes each level, lowest first. */
  | { type: "score"; instructions: string; criteria: string[] }
  /** Yes or no. */
  | { type: "bool"; instructions: string; criteria: { true: string; false: string } };

interface ClassifierResult {
  provider: string;
  model: string;
  /** Answers by question ID. */
  answers: Record<string, ClassifierAnswer>;
  usage?: ModelUsage;
  /** Provider-specific response ID when reported, such as OpenRouter's generation ID. */
  responseId?: string;
  stopReason: "stop" | "error" | "aborted";
  errorMessage?: string;
}

type ClassifierAnswer =
  | { type: "choice"; choice: string; probabilities: Record<string, number>; confidence: number }
  /** `score` is the expected level index, from 0 to `criteria.length - 1`. */
  | { type: "score"; score: number; confidence: number }
  /** Probability of `true`. */
  | { type: "bool"; probability: number };

/** Token counts and cost in USD, when the service reports them. */
type ModelUsage = { input: number; output: number; totalTokens: number; cost: { total: number } };
```

对多个条目分类时，每个条目调用一次 `classify()`。此脚本对反馈消息排序，例如脚本早些时候由工具返回的消息：

```js
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const results = await Promise.all(
  messages.map((message) =>
    models.classify(jev, {
      state: { message },
      questions: {
        sentiment: {
          type: "choice",
          instructions: "How does the user feel about the product?",
          criteria: { positive: "Satisfied or happy", negative: "Unhappy or frustrated", neutral: "Neither" },
        },
        urgency: {
          type: "score",
          instructions: "How urgently does this need a reply?",
          criteria: ["no reply needed", "reply this week", "reply today"],
        },
      },
    }),
  ),
);
return results.map((result, i) =>
  result.stopReason === "stop"
    ? { message: messages[i], sentiment: result.answers.sentiment.choice, urgency: result.answers.urgency.score }
    : { message: messages[i], error: result.errorMessage },
);
```

其 `input` 包含 `"image"` 的决策模型还会评判图片。`tools.read()` 将图片文件返回为 `images` 接受的图片块。其他决策模型在 `images` 非空时返回错误结果。

```js
const luna = await models.getModelOfType("classifier", "openai", "gpt-6-luna");
const photo = await tools.read({ path: "screenshot.png" });
const result = await models.classify(luna, {
  state: { task: "Settings page redesign" },
  images: [photo],
  questions: {
    broken: {
      type: "bool",
      instructions: "Does the screenshot show a broken layout?",
      criteria: { true: "Overlapping, cut-off, or misaligned elements", false: "Clean layout" },
    },
  },
});
```

<a id="generate-images"></a>

### 生成图片

```ts
interface ImagesContext {
  /** The prompt as text blocks, plus image blocks to edit or use as references. */
  input: (TextBlock | ImageBlock)[];
}

interface ImagesOptions {
  /** Desired aspect ratio, e.g. `"1:1"`, `"16:9"`, `"4:3"`, `"9:16"`. */
  aspectRatio?: string;
  /** Desired resolution: `"1K"`, `"2K"` or `"4K"`. Pixel dimensions such as `"1024x1536"` are not supported. */
  size?: string;
}

interface ImagesResult {
  provider: string;
  model: string;
  /** Generated images, and text blocks for models that also return text. */
  output: (TextBlock | ImageBlock)[];
  usage?: ModelUsage;
  stopReason: "stop" | "error" | "aborted";
  errorMessage?: string;
}

type TextBlock = { type: "text"; text: string };
/** `data` is base64. */
type ImageBlock = { type: "image"; data: string; mimeType: string };
```

选项原样传递给模型提供方。哪些值有效取决于模型；模型提供方可能以错误结果应答不支持的值。其他选项键会抛出异常。

用 `image(block)` 显示生成的图片。不要用 `text()`、`console` 或 `return` 打印 `data`：它很大，模型无法将其作为文本读取。`image()` 还会将每张图片保存到临时文件并将路径放入结果，以便后续轮次复制或移动文件。

```js
// @options: {"timeout_ms": 300000}
const painter = await models.getModelOfType("image", "openrouter", "google/gemini-2.5-flash-image");
const result = await models.generateImages(painter, {
  input: [{ type: "text", text: "A red fox in the snow, watercolor" }],
});
if (result.stopReason !== "stop") return result.errorMessage;
for (const block of result.output) {
  if (block.type === "image") image(block);
  else text(block.text);
}
```

<a id="limits"></a>

## 限制

- 脚本的 VM 有 256 MB 内存。耗尽会抛出 `InternalError: out of memory`；请改为过滤或聚合大数据，而不是累积它。
- 在 Bun 上，停止脚本或达到截止时间会迅速结束调用，但不轮询 QuickJS 中断处理器的内置函数可能会在其工作进程中继续计算直到返回。
- 一个 pi 进程的所有会话中最多可有两个存活的 codemode 工作进程；`PI_CODEMODE_MAX_WORKERS` 更改该限制。被取消的工作进程在退出之前占用其槽位。达到容量时，新脚本按到达顺序等待空闲工作进程。在 60 秒内或在其 `timeout_ms` 之前未获得工作进程的脚本会失败而不运行。
- 等待永远无法 settle 的 promise 的脚本（没有待处理的工具调用）会立即失败，因为不存在计时器。
- 脚本不能启动其他 `codemode` 脚本。