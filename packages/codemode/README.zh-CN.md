> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-codemode

在 QuickJS VM（编译为 WebAssembly）中运行模型编写的 JavaScript，其唯一能力是调用注入的工具。嵌套工具调用绝不会进入 LLM 上下文；只有脚本的输出和返回值会进入。

脚本使用 `tools`、`ALL_TOOLS`、`text`、`image`、`exit`、`store` 和 `load`，并且可以以 `// @options:` 行开头。编码智能体将其用于内置的 `codemode` 工具。它不依赖 pi，也可以单独使用，将任意函数（远程 API、MCP 服务器、应用服务）暴露给模型编写的脚本。

该包在两类环境中运行。每类环境有自己的沙箱类，但它们共享同一套 API、脚本环境和结果格式：

| 环境 | 沙箱 | 导入自 | 脚本运行位置 |
| --- | --- | --- | --- |
| Node 和 Bun | `CodemodeSandbox` | `@earendil-works/pi-codemode` | 每次执行一个 worker 线程 |
| Cloudflare Workers 和 Durable Objects | `RemoteCodemodeSandbox` | `@earendil-works/pi-codemode/portable` | 单独部署的 Worker 中的 Durable Object |

参见 [在 Node 和 Bun 上使用](#usage-on-node-and-bun) 与 [在 Cloudflare Workers 上使用](#usage-on-cloudflare-workers)。第三种沙箱 `InlineCodemodeSandbox` 为其他运行时在调用线程上运行脚本，或在阻塞调用方可以接受的 Cloudflare 场景中使用。

## 在 Node 和 Bun 上使用

```ts
import { CodemodeSandbox } from "@earendil-works/pi-codemode";

const sandbox = new CodemodeSandbox({
	timeoutMs: 60_000,
	tools: [
		{
			name: "read",
			execute: async (args, { signal }) => {
				const { path } = args as { path: string };
				return await readFile(path, "utf8");
			},
		},
	],
});

const result = await sandbox.execute(`
	const source = await tools.read({ path: "package.json" });
	text("bytes " + source.length);
	return JSON.parse(source).name;
`);

console.log(result.output); // [{ type: "text", text: "bytes 1234" }]
if (result.ok) console.log(result.value); // "@earendil-works/pi-codemode"
else console.error(result.error.kind, result.error.message);

await sandbox.close();
```

`code` 是异步函数的函数体：`return` 和顶层 `await` 都可以使用。脚本内部（对所有沙箱均如此）：

- `tools.<name>(args)` 返回一个 promise。参数和结果会经过一次 JSON 往返。抛出异常的工具会以携带相同消息的 `Error` 拒绝。工具名称也会作为标识符暴露：在标识符中无效的字符会变为 `_`（`toCodemodeIdentifier`），因此 `my-tool` 既是 `tools.my_tool`，也是 `tools["my-tool"]`。
- `ALL_TOOLS` 列出每个工具的 `{ name, description }`，其中 `name` 为标识符。
- `text(value)` 向 `result.output` 追加文本项；非字符串值会经过 JSON 字符串化。`console.log/info/warn/error/debug` 追加带 `console: true` 的文本项。
- `image(urlOrItem)` 追加图像项。它接受 base64 `data:` URL、`{ image_url }` 或图像块（`{ type: "image", data, mimeType }`，与 MCP 工具和 `@earendil-works/pi-ai` 生成的格式一致）。远程 URL 会被拒绝。
- `exit()` 立即成功结束脚本，并保留其输出和 store 写入。
- 传给沙箱的 `globals` 以顶层函数形式调用，例如宿主辅助函数 `image(ref)`。它们的行为类似工具，但不会记录在 `result.calls` 中。像 `models.classify` 这样的名称会把函数放到冻结的 `models` 对象上。使用 `spread: true` 时，`execute` 接收参数数组而不是第一个参数，而 `signature` 会替换根据 schema 生成的声明。
- `store(key, value)` 和 `load(key)` 同步读写 JSON 值。见 [Store](#store)。
- 除此之外什么都没有：没有定时器、`fetch`、`process`、`require`、模块或 `WebAssembly`。`eval` 和 `Function` 可用，但只会在同一个 VM 内生成更多代码。

`timeoutMs: Infinity` 禁用截止时间；脚本随后会运行直到自行结束或被 `signal` 中止。如果脚本等待一个永远无法完成的 promise（没有待处理的工具调用，且 VM 没有定时器或 I/O），它会立即失败而不是挂起。

`memoryLimitBytes` 限制 VM 的堆。超过限制的分配会在脚本内以 `InternalError: out of memory` 失败。

中止、超时和 `close()` 会请求终止 worker，但不等待 worker 退出。在 Bun 上，像很长的 `String.prototype.indexOf` 这样的内置函数可能不会轮询 QuickJS 的中断处理器，因此其 worker 可能会继续计算直到该内置函数返回。停止操作在请求终止后会对 worker 执行 unref，因为 `terminate()` 在内部会增加其引用计数。这并不能保证计算已经停止。在 Bun 1.4.0 上，待处理的 `terminate()` 尽管有 `unref()`，仍可能延迟宿主进程退出；取消结果和 `close()` 不会等待它。

限制并发的宿主可以通过 `onWorkerStarted(exited)` 跟踪 worker 的实际生命周期，每由 `execute()` 或 `start()` 启动一个 worker 就会调用一次。其 promise 在该 worker 退出时解析，而不是在脚本结果落定时解析：

```ts
const workers = new Set<Promise<void>>();
const sandbox = new CodemodeSandbox({
	onWorkerStarted(exited) {
		workers.add(exited);
		void exited.then(() => workers.delete(exited));
	},
});
```

保持并发槽位占用，直到 `exited` 解析。`close()` 不会等待这些 promise。

要实施准入限制，传入 `acquireWorker()`。它在 WASM 加载之后、每个 worker 创建之前立即同步运行。抛出异常可拒绝执行而不启动 worker；否则返回一个释放回调。沙箱会在 worker 实际退出时或 worker 构造函数失败时调用一次该释放回调。请在多个沙箱实例之间共享预留状态，不要在脚本结果落定时释放它。

## 存储（Store） <a id="store"></a>

`store`/`load` 让脚本在多次执行之间保留值。沙箱自身不持久化任何内容：将当前值作为 `options.store` 传入，成功的结果会通过 `result.storeWrites`（`{ set, delete }`）报告脚本所做的更改。失败的执行不报告写入。

```ts
const result = await sandbox.execute(`store("runs", (load("runs") ?? 0) + 1)`, { store: saved });
if (result.ok) {
	for (const key of result.storeWrites.delete) delete saved[key];
	Object.assign(saved, result.storeWrites.set);
}
```

`load` 返回一个副本，因此修改它不会改变 store。存储 `undefined` 会删除该键。单个值最多为 `MAX_STORE_VALUE_CHARS`（256 Ki）个 JSON 字符，所有值合计最多为 `MAX_STORE_TOTAL_CHARS`（1 Mi）；更大的写入会在脚本内抛出 `RangeError`。

## 源码格式

`parseCodemodeSource()` 接受首行可能是选项行的脚本：

```js
// @options: {"max_output_tokens": 2000, "timeout_ms": 30000}
const source = await tools.read({ path: "package.json" });
text(JSON.parse(source).name);
```

支持的字段有 `max_output_tokens`（输出的词元预算）和 `timeout_ms`（硬性截止时间）。沙箱不会对它们采取行动；由调用方决定。选项行会被替换为空行，因此堆栈跟踪中的行号仍与输入一致。空输入、无效 JSON、未知字段、只有选项行而没有代码，或选项行不在第一行，都会抛出 `CodemodeSourceError`。`CODEMODE_SOURCE_GRAMMAR` 是供支持语法约束工具输入的提供方使用的 Lark 语法。两者也可以从轻量级入口 `@earendil-works/pi-codemode/source` 获取。

## 打包后的 Node 和 Bun 宿主

默认情况下，`CodemodeSandbox` 从已安装的包中加载 `quickjs-wasi/quickjs.wasm`，并启动与此包模块相邻的 worker 文件。宿主被打包后，这两个文件都不存在于磁盘上，因此需要同时传入二者：

```ts
import { CodemodeSandbox, loadQuickJSWasm } from "@earendil-works/pi-codemode";

const sandbox = new CodemodeSandbox({
	tools,
	// 每个路径编译一次并缓存。
	wasm: loadQuickJSWasm(pathToQuickJSWasm),
	// 构建产物中的一个文件，包含 `import "@earendil-works/pi-codemode/worker";`
	workerUrl: new URL("./codemode-worker.js", import.meta.url),
});
```

`workerUrl` 接受 URL 或字符串。对于 Bun 编译的可执行文件，请将 worker 作为额外的构建入口，并将其相对源码路径作为字符串传入，例如 `"./src/codemode-worker.ts"`；Bun 会从其嵌入的模块图中解析这种形式。

## 在 Cloudflare Workers 上使用

`CodemodeSandbox` 需要 Node 或 Bun。它在 worker 线程中运行每个脚本，并从磁盘读取 QuickJS 二进制文件。Cloudflare Workers 既没有 Node/Bun，也没有磁盘，而且无法在运行时编译 WebAssembly。另外两种沙箱拥有相同的 API、相同的脚本环境和相同的 `CodemodeResult`。区别只在于 VM 在哪里运行：

| 沙箱 | VM 运行位置 | 适用场景 |
| --- | --- | --- |
| `CodemodeSandbox` | worker 线程 | Node 和 Bun |
| `RemoteCodemodeSandbox` | 另一个 isolate，通常是单独 Worker 中的 Durable Object | 运行智能体会话的 Durable Object |
| `InlineCodemodeSandbox` | 调用线程 | 其他任何支持 WebAssembly、且阻塞调用方可接受的场景 |

从 `@earendil-works/pi-codemode/portable` 导入后两者，它不包含 Node 导入。在 Cloudflare 上，`@earendil-works/pi-codemode/cloudflare` 添加了可部署的 Durable Object 以及由 Wrangler 编译的 QuickJS 模块。

### 为什么使用单独的 Worker

QuickJS 同步运行，因此正在计算的脚本会占用其线程，直到它等待工具调用。在 Cloudflare 上测得（2026 年 10 月），一个计算十秒的脚本会在以下两种部署位置中使对该会话对象的其他每个请求都延迟整整十秒：

- 会话的 Durable Object 内部
- 由该对象加载的 Dynamic Worker 中

在单独部署的 Worker 的 Durable Object 中，延迟约为 50 ms。因此 `RemoteCodemodeSandbox` 将工具和调用记录保留在会话中，只把 VM 发送到沙箱 Worker。每次工具调用都通过 Workers RPC 返回会话。

### 部署沙箱 Worker

完整设置见 [`examples/cloudflare`](https://github.com/earendil-works/pi/tree/main/packages/codemode/examples/cloudflare)。沙箱 Worker 只有一个文件：

```ts
// sandbox/src/index.ts
export { CodemodeSandboxDurableObject as CodemodeSandbox } from "@earendil-works/pi-codemode/cloudflare";

export default {
	fetch: () => new Response("Not found", { status: 404 }),
};
```

```jsonc
// sandbox/wrangler.jsonc
{
	"name": "pi-codemode-sandbox",
	"main": "src/index.ts",
	"compatibility_date": "2026-04-22",
	"workers_dev": false,
	"preview_urls": false,
	"migrations": [{ "tag": "v1", "new_sqlite_classes": ["CodemodeSandbox"] }],
	"limits": { "cpu_ms": 60000 }
}
```

在沙箱 Worker 的项目中安装 `@earendil-works/pi-codemode` 并运行 `npx wrangler deploy`。Wrangler 会将 QuickJS（约 640 KB）打包为编译后的 WebAssembly 模块。该对象没有路由，不保留状态，也从不使用其存储。

### 从智能体的 Worker 使用

使用 `script_name` 绑定该类。绑定一个从智能体自身 Worker 导出的类会重新引入上述阻塞问题。

```jsonc
// agent/wrangler.jsonc
"durable_objects": {
	"bindings": [
		{ "name": "CODEMODE_SANDBOX", "class_name": "CodemodeSandbox", "script_name": "pi-codemode-sandbox" }
	]
}
```

然后替换沙箱。工具、除 worker 专用的 `wasm`、`workerUrl`、`acquireWorker` 和 `onWorkerStarted` 之外的选项，以及结果均保持不变：

```ts
import type { CodemodeSandboxDurableObject } from "@earendil-works/pi-codemode/cloudflare";
import { RemoteCodemodeSandbox } from "@earendil-works/pi-codemode/portable";

interface Env {
	CODEMODE_SANDBOX: DurableObjectNamespace<CodemodeSandboxDurableObject>;
}

// 之前：new CodemodeSandbox({ tools, timeoutMs: 60_000 })
const sandbox = new RemoteCodemodeSandbox({
	tools,
	timeoutMs: 60_000,
	remote: () => env.CODEMODE_SANDBOX.getByName(sessionId),
});
const result = await sandbox.execute(code, { signal, store });
```

在智能体的 Worker 中从 `/portable` 导入沙箱。从 `/cloudflare` 导入还会在那里打包 QuickJS。每次执行调用一次 `remote`，它选择运行该次执行的 Durable Object。

- **每个会话一个对象**，`getByName(sessionId)`，让同一会话的脚本集中在一起。同一会话的两个脚本在同一线程上轮流运行。
- **每次执行一个对象**，`getByName(crypto.randomUUID())`，让每个脚本各自独立运行。

使用 `wrangler dev -c agent/wrangler.jsonc -c sandbox/wrangler.jsonc` 在本地运行两个 Worker。

### Cloudflare 上的限制

- **中断预算。** 当脚本在不调用工具的情况下计算时，不会有定时器运行，`Date.now()` 也不会前进。从不主动让出的脚本只受中断预算限制，而不受 `timeoutMs` 限制。QuickJS 在运行时会轮询中断处理器，沙箱会统计轮询次数。超过预算后，执行失败并返回 `kind: "timeout"`。
   - 默认的 `DEFAULT_INTERRUPT_BUDGET` 为 100,000 次轮询，在 Apple M 系列笔记本上约相当于 2 秒的紧密循环，在 Cloudflare 上约为 10 秒。
   - 请将预算保持在 Worker 的 `cpu_ms` 限制（默认 30 秒）以下。达到该限制会重置对象，而不是让单个脚本失败。
- **内存。** 每个 VM 默认最多可使用 32 MiB。一个 isolate 中的所有 VM 共享其 128 MB。
- **修改限制。** Durable Object 会按自身的限制为每个请求设上限，无论客户端请求多少。要修改限制，在沙箱 Worker 中子类化它：

```ts
import { CodemodeSandboxDurableObject } from "@earendil-works/pi-codemode/cloudflare";

export class CodemodeSandbox extends CodemodeSandboxDurableObject {
	protected maxInterruptBudget = 200_000;
	protected maxMemoryLimitBytes = 64 * 1024 * 1024;
}
```

- **中止与超时。** `timeoutMs` 和 `signal` 会立即在调用方结束执行，类型为 `kind: "timeout"` 或 `kind: "aborted"`。远程 VM 会在下一次工具调用时停止。此刻正在计算的远程 VM 会继续运行，直到调用工具或用尽预算。
- **计费。** 每次执行是一个 Durable Object 请求。执行运行期间，沙箱对象按墙钟时长计费，包括等待工具的时间。

### 在调用线程上运行

当阻塞调用方可以接受时，例如在只服务一个请求的无状态 Worker 中，可改为在调用方线程上运行 VM。无需部署其他内容：

```ts
import { createInlineCodemodeSandbox } from "@earendil-works/pi-codemode/cloudflare";

const sandbox = createInlineCodemodeSandbox({ tools, timeoutMs: 60_000, interruptBudget: 50_000 });
const result = await sandbox.execute(code);
```

`createInlineCodemodeSandbox()` 将 Wrangler 编译的 QuickJS 模块传给 `InlineCodemodeSandbox`。使用其他打包器时，从 `/portable` 导入 `InlineCodemodeSandbox`，并将自己编译的模块作为 `wasm` 传入。

- **阻塞。** 正在计算的脚本会阻塞调用方，直到它等待工具或用尽 `interruptBudget`。
- **栈。** QuickJS 的栈保护被缩减为 `INLINE_MAX_STACK_SIZE`，使其在调用方较小的栈耗尽之前触发。

## 面向模型的声明

工具和全局函数可以携带 `description`、`inputSchema` 和 `outputSchema`（JSON Schema）。`renderDeclarations()` 将它们转换为面向模型的工具描述中的 TypeScript 声明：

```ts
renderDeclarations({ tools: sandbox.tools, globals: sandbox.globals });
// declare const tools: {
//   /** Read a file */
//   read(args: {
//     path: string;
//   }): Promise<string>;
// };
```

属性描述会变成 `//` 注释。类型无法表达的约束会作为标签跟在后面，例如 `// @integer @minimum 1 @default 20`；当类型超过大小限制时，会优先丢弃它们。schema 只用于塑造声明；不会根据它们验证值。本地引用（`#/$defs/...`、`#/definitions/...`）会展开；递归引用和远程引用会渲染为 `unknown`。

## 发现

工具很多时，在提示词中列出命名空间，让脚本自行查询其余内容。`@earendil-works/pi-codemode/discovery` 基于工具和命名空间目录提供发现相关的全局函数；将它们注册为 spread 全局函数：

```ts
import { DISCOVERY_GLOBALS, discover } from "@earendil-works/pi-codemode/discovery";

const catalog = {
  namespaces: [{ name: "mcp__github", instructions: "Repositories are owner/name." }],
  tools: [{ ...tool, namespace: "mcp__github" }],
};
const globals = DISCOVERY_GLOBALS.map((name) => ({
  name,
  spread: true,
  execute: (args) => discover(catalog, name, args as unknown[]),
}));
```

`api(...args)` 在单次调用中接受命名空间、按名称指定的工具和搜索请求（`{ query, namespace?, limit? }`），并以紧凑的 TypeScript 作答。名称可以按任意拼写书写：`github`、`GitHub` 和 `mcp__github` 指向同一个命名空间；`get_me`、`github.get_me` 和 `mcp__github__get_me` 指向同一个工具；`notes.list` 和 `list` 都会找到命名空间 `notes` 中的 `notes__list`，也就是 `tools.notes.list()` 调用的工具（`_` 不是分隔符）。同时匹配多个工具的拼写会显示所有匹配项。签名总长超过约 6,000 个字符的命名空间会以工具名称索引的形式显示。前两条之后的搜索结果各占一行，前两条完整显示最长 600 个字符的描述；如果命名空间小到可以完整显示，则搜索会完整显示它们，因为仅凭第一句话可能漏掉调用必须正确处理的内容。带 `title` 的嵌套对象 schema 在每次回答中作为命名类型声明一次。`searchTools()`、`describeTool()` 和 `describeNamespace()` 的返回与之前相同。`searchCatalog(catalog, query, limit)` 是它们背后的 BM25 搜索，供拥有自己的工具搜索的宿主使用。

要让模型了解这些内容，可将 `CODEMODE_DESCRIPTION` 用作代码模式工具的描述（可追加宿主额外内容，例如文档路径），并将 `codemodeSection(catalog, budget, inline?)` 放入名为 `codemode` 的系统提示词部分，工具描述会引用该部分：不隶属于命名空间的工具名称、每个命名空间一行及其描述，以及在 `budget`（估计词元数）允许范围内尽量给出工具声明，并始终包含 `inline` 中的工具名称。传入模型应当知道的工具和命名空间，例如不包含延迟加载的工具。

## 与 pi-agent-core 配合使用

要为 `Agent` 提供 codemode 工具，将其它工具暴露给沙箱，并将 `execute()` 包装为 `AgentTool`：

```ts
import type { AgentTool } from "@earendil-works/pi-agent-core";
import {
	type CodemodeJsonSchema,
	CodemodeSandbox,
	type CodemodeTool,
	renderDeclarations,
} from "@earendil-works/pi-codemode";
import { obj, str } from "@earendil-works/pi-schema";

const sandboxTools: CodemodeTool[] = agentTools.map((tool) => ({
	name: tool.name,
	description: tool.description,
	inputSchema: tool.parameters as CodemodeJsonSchema,
	outputSchema: (tool.outputSchema as CodemodeJsonSchema | undefined) ?? { type: "string" },
	execute: async (args, { signal }) => {
		const result = await tool.execute("nested", args as never, signal);
		if (tool.outputSchema && result.structuredContent !== undefined) return result.structuredContent;
		return result.content.map((block) => (block.type === "text" ? block.text : "")).join("\n");
	},
}));

const codemodeTool: AgentTool = {
	name: "codemode",
	label: "Codemode",
	description: `Run JavaScript that calls tools as \`await tools.<name>(args)\`. Output with text() or return.\n\n${renderDeclarations({ tools: sandboxTools })}`,
	parameters: obj({ code: str() }),
	execute: async (_toolCallId, { code }, signal) => {
		const sandbox = new CodemodeSandbox({ tools: sandboxTools });
		try {
			const result = await sandbox.execute(code, { signal });
			const content = [...result.output];
			if (result.ok && result.value !== undefined) content.push({ type: "text", text: JSON.stringify(result.value) });
			if (!result.ok) content.push({ type: "text", text: result.error.stack ?? result.error.message });
			return { content, details: undefined, isError: !result.ok };
		} finally {
			await sandbox.close();
		}
	},
};
```

`result.output` 的项已经符合 `@earendil-works/pi-ai` 的 `TextContent` 和 `ImageContent` 形状。直接调用 `tool.execute()` 会跳过智能体的 `beforeToolCall` 和 `afterToolCall` 钩子。要让嵌套调用也应用这些钩子，请通过 `@earendil-works/pi-agent-core` 的 `runToolCall()` 运行每次调用，[mcp-codemode 示例](https://github.com/earendil-works/pi/tree/main/packages/agent/examples/mcp-codemode)就是这样做的。该示例还会在脚本内拒绝失败的嵌套调用，并将 codemode 与 MCP 工具结合。

## 确定性运行

`sandbox.start(code, options)` 运行脚本，使宿主能够在重启后再次运行它并得到相同行为，例如根据调用结果组成的持久日志恢复运行。`execute()` 不受影响。

VM 只在宿主给它内容时运行，并且没有定时器或 I/O，因此除了从环境中读取的内容外，它是确定性的。`start()` 解决了这一点：

- **时间：** `Date.now()` 读取 `startedAt`，然后读取正在处理的结果的 `now`，绝不会倒退。`performance.now()` 从 `startedAt` 开始计数。
- **随机性：** `Math.random()` 和 VM 的其他随机性来自 `seed`。
- **时区：** UTC，无论宿主时区如何。
- **垃圾回收：** `WeakRef` 和 `FinalizationRegistry` 不存在。
- **结果顺序：** 宿主为每次调用返回一个结果编号（1、2、...），VM 严格按该顺序应用结果，无论传输以何种顺序投递它们。

一次运行会声明自己的工具和全局函数，宿主自行应答每个调用：

```ts
const run = sandbox.start(code, {
	startedAt: Date.now(),
	seed: 7,
	tools: [{ name: "read", description: "Read a file" }],
	onStarted: (fingerprint) => {}, // VM 的身份：引擎版本、prelude（预置脚本）哈希、限制
	onCall: (call) => {
		// call.id 是 VM 为此次调用分配的编号，按脚本发起调用的顺序排列。
		void readFile(call.args).then((text) => run.deliver(nextResult++, Date.now(), call.id, { ok: true, value: text }));
	},
	onIdle: (seq, issued) => {}, // 结果 `seq`（0：首次运行）之后，共发出 `issued` 个调用
});
const result = await run.result;
```

除非提供 `timeoutMs`，否则运行没有截止时间。结果编号必须从 1、2、... 连续无缺口。相同的脚本、`startedAt`、`seed`、工具（含其 `jsName`）、全局函数和 store，在按相同顺序收到相同结果时，会在任何具有相同 fingerprint 的 VM 上以相同参数发起相同调用并产生相同输出。要以脚本无法捕获的错误结束运行，请中止其 `signal`。

## 结果

脚本失败时 `execute()` 不会拒绝。`result.error.kind` 为以下之一：

| kind      | 含义                                                                     |
| --------- | --------------------------------------------------------------------------- |
| `script`  | 脚本抛出异常或解析失败；`stack` 指向 `codemode.js:<line>` |
| `timeout` | 截止时间已过或中断预算已用尽；已请求关闭 VM |
| `aborted` | `options.signal` 触发或调用了 `close()`；已请求关闭 VM |
| `sandbox` | VM 或其传输失败，例如 wasm trap、缺少 worker 文件或远程失败 |

`result.output` 按脚本产生它们的顺序保存文本和图像项，失败的执行也是如此。宿主会保留全部内容直到脚本结束，因此输出限制为 `MAX_OUTPUT_CHARS`（16 Mi）个文本和 base64 图像数据字符，以及 `MAX_OUTPUT_ITEMS`（100000）项。超过任一限制时，脚本会以 `RangeError` 失败，即使它捕获该错误也是如此。`result.calls` 列出每次工具调用，带有 `status: "ok" | "error" | "cancelled"`。脚本返回时仍在运行（未被等待）的调用会通过工具的 `signal` 中止，并报告为 `cancelled`。

## 工作原理

本节描述 `CodemodeSandbox`。其他沙箱共享相同的宿主侧、prelude 和 VM，只替换 worker 线程。见 [在 Cloudflare Workers 上使用](#usage-on-cloudflare-workers)。

每次 `execute()` 都会启动一个 worker 线程（包括 VM 创建约 20 ms），从编译后的 wasm 模块实例化全新的 QuickJS VM。VM 是一个独立的 wasm 实例，拥有自己的线性内存。它唯一的导入是一个 WASI 兼容层（shim）（时钟、随机数以及 stdout/stderr 写入，worker 会丢弃这些写入）和一个宿主调用入口，因此脚本除了通过 worker 注册的函数外无法触及宿主。

worker 在 VM 内求值一个 prelude，该 prelude 将唯一的宿主桥接保存在闭包中，并在其上构建 `tools`、`console` 和全局函数。脚本作为异步函数体编译。

工具调用以消息形式转发到宿主线程；宿主运行工具，并将 JSON 结果回传。宿主拥有截止时间和中止信号。当任一生效时，它会设置一个由 VM 轮询的共享中断标志，然后调用 `worker.terminate()`。在 Bun 上需要该标志，因为 `terminate()` 无法停止在 wasm 中空转的线程（`while (true) {}` 或 `while (true) await null`）。

worker 将脚本执行与宿主线程隔离：QuickJS 同步运行，因此如果空转脚本运行在宿主线程上，就会阻塞其事件循环。

## 运行时说明

- Node 和 Bun 支持内存限制、中断，以及针对深度递归的可捕获 `RangeError`（已启用 QuickJS 的栈保护；否则 wasm 栈会溢出并触发 trap）。Bun 在不可中断的内置函数执行期间可能延迟 worker 退出；结果不会等待退出。
- 堆栈跟踪使用 QuickJS 的栈帧（`at f (codemode.js:2:31)`），并像 V8 一样加上 `Name: message` 前缀。包装前缀与脚本共享第 1 行，因此行号是准确的；第 1 行的列号会偏移。
- QuickJS 是解释器。胶水代码和过滤工具结果足够快；重度计算比 V8 慢。