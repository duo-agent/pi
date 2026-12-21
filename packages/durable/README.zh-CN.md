> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-durable

> **实验性。** API 可能在版本之间随时变化，恕不另行通知。

一个持久的智能体运行框架。对话、模型回合、工具调用和你自己的状态都会先提交到存储，然后才会显示任何内容。如果进程在回合中途退出，重新打开存储后会从停止处继续工作；进程退出时正在进行的一次模型请求会被视为失败尝试并重试，因此会反复杀死进程的请求最终会结束（见[持久化与恢复](#persist-and-resume)）。

模型访问构建于 [`@earendil-works/pi-ai`](../ai/README.md)，文档状态构建于 `@earendil-works/chord`。

## 目录

- [安装](#installation)
- [快速开始](#quick-start)
- [概念](#concepts)
- [持久化与恢复](#persist-and-resume)
- [扩展](#extensions)
- [工具](#tools)
- [代码模式](#code-mode)
- [系统提示词](#system-prompt)
- [按对话配置智能体](#per-conversation-agent)
- [设置](#settings)
- [环境](#environment)
- [重载](#reload)
- [观察对话](#watching-a-conversation)
- [忙碌的对话](#busy-conversations)
- [重置与交接](#reset-and-handoff)
- [压缩](#compaction)
- [智能体事件（实验性）](#agent-events-experimental)
- [钩子](#hooks)
- [更多对话与分叉](#more-conversations-and-forks)
- [中止与子智能体](#abort-and-subagents)
- [子任务](#child-tasks)
- [任务图](#task-graph)
- [你自己的状态](#your-own-state)
- [用量与成本](#usage-and-cost)
- [存储](#storage)
- [错误](#errors)
- [示例](#examples)
- [设计文档](#design-documents)

## 安装 <a id="installation"></a>

```bash
npm install @earendil-works/pi-durable @earendil-works/pi-ai @earendil-works/chord
```

## 快速开始 <a id="quick-start"></a>

```typescript
import { BACKGROUND_CONTEXT } from "@earendil-works/chord/context";
import { createModels } from "@earendil-works/pi-ai/models";
import { openaiProvider } from "@earendil-works/pi-ai/providers/openai";
import { AssistantEntry, createRegistry, Harness, MemoryStorage } from "@earendil-works/pi-durable";

const context = BACKGROUND_CONTEXT;

const models = createModels();
models.setProvider(openaiProvider()); // reads OPENAI_API_KEY

const harness = await Harness.open(new MemoryStorage(), { models, registry: createRegistry() }, context);
const root = await harness.root(context, { agent: { model: { provider: "openai", modelId: "gpt-6-sol" } } });

const submission = await root.submit({ type: "input", content: "What is the capital of France?" }, context);
const settled = await submission.wait(context);
if (settled.status === "done" && settled.type === "input") {
	const answer = await root.commit((tx) => tx.entry(AssistantEntry, settled.answer), context);
	console.log(answer?.model?.[0]);
}
await harness.close(context);
```

发生了什么：

- `Harness.open()` 在存储后端上打开一个 Session。`MemoryStorage` 将所有内容保存在内存中。
- `root()` 返回根对话，首次使用时按给定的智能体选项创建它。对话是由不可变条目组成的对话记录。
- `submit()` 持久地接纳你的输入并返回一个 `Submission`。内置生成任务会调用模型并追加答案。
- `wait()` 在输入得到回答（`done`）或失败（`unanswered`，附带原因）后解析。

每个异步调用都接受一个 Chord `Context`，它携带取消信息及其当前 `TelemetrySpan`。`BACKGROUND_CONTEXT` 永不取消，并使用 NOOP span。Harness 拥有根适配器；适配器绝不会存储在 `Context` 中。取消等待只会取消该等待，绝不会取消工作本身。

`HarnessOptions.identity` 设置模型请求向提供方标识应用的方式（一个 pi-ai `ClientIdentity`），并合并到 `DEFAULT_HARNESS_IDENTITY` 之上（`{ attribution: PI_ATTRIBUTION, client: "pi-durable" }`：OpenRouter、NVIDIA NIM 和 OpenCode 的归属标头标明 pi）。它适用于生成、压缩、钩子和工具，并覆盖宿主的 `Models` 创建时使用的身份。传入应用的归属信息，例如 `{ attribution: { name: "my-app", url: "https://my-app.example" } }`，或传入 `{ attribution: null }` 不发送任何归属信息。

`HarnessOptions.telemetry` 接受由宿主拥有的 `@earendil-works/pi-telemetry` `TelemetryContext`，可带有可选的 `propagation` 和 `metrics` 能力；省略时为空操作。从包根导出的 `DURABLE_TELEMETRY_SCHEMA` 记录了其类型化 span、事件和指标。属性包含 ID 和控制元数据，绝不包含消息、参数或结果；ID 指向对话记录。

- `pi.durable.submit` 覆盖公开的 submit 调用及其提交；对于 `admit(tx, draft)`，它只覆盖接纳，其 `result` 在你的提交被存储前是临时的，而提交的事件进入你的提交的上下文。每个输入都会以链接到调用方当前 span 的方式启动新的根 trace；写入是其调用方的子 span。重复的 `requestId` 会保留原始提交项和 carrier。内部接纳（例如压缩写入）会在其阶段 span 上发出事件，而不产生 submit span。
- `pi.durable.phase` 覆盖每个任务的一次运行或中止阶段，包括其决定提交，绝不覆盖下一个阶段、持久等待或重启。其属性标识任务、阶段、尝试（存在时）、`resumed` 和结果。工具阶段还标识工具和调用。嵌套任务和后台压缩继承创建它的阶段；模型请求接收该阶段的上下文。钩子不添加 span。
- 失败的阶段结果会将状态设为错误，并带有固定分类（`task_faulted`、`task_failed` 或 `task_orphaned`）以及结果的诊断消息，截断为 500 个字符（孤立任务的原因）。诊断可能包含调用方内容；不记录错误详情或异常名称。`aborted` 结果保持状态 `ok`，包括因关闭或取消而中断。
- 每次 `onReport` 报告还会在其当前 span 上发出 `pi.durable.report` 事件。没有 span 时，NOOP span 会丢弃该事件；不会创建根报告 span。只记录 `type`（报告的 `kind`）、可选的固定 `reason`、`extension` 和 `task.id`；不包含错误负载。`pi.durable.reports` 只按 `type` 统计所有报告，包括没有 span 的报告。时钟失败会在没有阶段上下文的情况下报告。`onReport` 回调保持不变。
- 已提交的条目和已落定的提交项会发出 `pi.durable.entry` 和 `pi.durable.submission`。已提交的运行中阶段变更会发出 `pi.durable.checkpoint`；通过存储的结果应答的嵌套调用会发出 `pi.durable.replay`。
- 传播会在提交项和任务 JSON 中存储可选的不透明 `trace` carrier，无需存储迁移。阶段 span 会提取其任务存储的 carrier，缺失或未知时从适配器根开始。`TaskOptions.trace` 缺失时继承创建者的 carrier，接受显式的 carrier 覆盖，或使用 `"root"` 从适配器根开始且不存储 carrier。为多个排队输入启动的一次运行采用第一个输入的 trace；其首次调用的阶段 span 通过不可变的 `links` 链接到其他输入。steering 留在正在运行的 trace 中，其 submit span 链接到该运行存储的 carrier。重新打开的任务的首次调用在同一 trace 中带有 `resumed: true`。
- 指标记录 `pi.durable.phase.duration`（毫秒；任务、阶段、结果）和 `pi.durable.tasks.active`（活动任务；任务名称），不包含记录 ID。关闭 Harness 会释放其活动计数。

## 概念 <a id="concepts"></a>

- **Harness**：一份打开的存储，加上在其上运行智能体的机制。所有变更都通过单一的原子提交链完成，提交被存储前不会显示任何内容。
- **对话（Conversation）**：一份对话记录。`root()` 在首次使用时创建根对话；你可以创建更多对话并分叉它们。`Conversation` 句柄不保存状态；通过 `id` 比较句柄。
- **条目（Entry）**：一条不可变的对话记录，例如用户消息（`pi.user`）、模型响应（`pi.assistant`）、工具结果（`pi.tool-result`）、系统提示词变更（`pi.system`）、重置（`pi.reset`）或你自己的类型。模型只看到最新一次重置之后的条目。
- **提交（Commit）**：一次原子写入。`conversation.commit((tx) => ...)` 可以同时追加条目、编辑文档并创建任务；要么全部存储，要么全部不存。
- **文档（Document）**：与对话记录一起存储、在提交中变更的类型化 JSON 状态。内置文档保存每个对话的智能体选项（`pi.agent`）、面向提供方的会话身份（`pi.provider`）、正在运行的生成和工具（`pi.live`）、排队提交项（`pi.inbox`）以及开销（`pi.usage`）。
- **任务（Task）**：一个持久的状态机，在每个步骤保存检查点，因此重启后的进程会从上一个检查点继续。每个任务都有所有者：其对话，或另一个任务。Harness 将回答作为内置任务运行：`pi.generation` 调用模型并拥有其工具调用的 `pi.tool` 任务，等待它们，然后将运行交给下一次生成。
- **提交项（Submission）**：你交给对话的东西，可以是用户输入或要写入的条目，你可以等待它。
- **回合与运行**：回合是一次模型响应及其工具调用；运行是从输入到最终答案之间的各个回合。运行进行期间，对话处于忙碌状态。
- **扩展（Extension）**：工具、系统提示词节（section）、钩子、包装器和任务的具名组合。
- **注册表（Registry）**：本进程安装的扩展。它可以在 Harness 运行期间变化；新工作使用新状态。
- **智能体（Agent）**：对话运行所用的配置：模型、思考级别、选中的扩展、工具、指令和工作目录。按对话以名称存储在 `pi.agent` 中，每次使用时根据注册表解析。

一个得到回答的输入，以条目和任务表示：

```text
submit(input) → pi.user
  pi.generation → pi.system (only if the prompt or tools changed), pi.assistant (tool calls)
    pi.tool × n → pi.tool-result × n   (owned by the generation, which waits for them)
  pi.generation → pi.assistant (answer) → submission done
```

## 持久化与恢复 <a id="persist-and-resume"></a>

使用 SQLite 或 JSONL 存储，使对话在重启后仍然保留：

```typescript
import { openNodeSqliteStorage } from "@earendil-works/pi-durable/storage/sqlite/node";

const harness = await Harness.open(await openNodeSqliteStorage("./session.sqlite"), { models, registry }, context);
const root = await harness.root(context); // the same root as last time
harness.resume(); // continue any run the last process left unfinished
```

因崩溃或关闭而中断的工作会保持待处理。`resume()` 启动任务调度器；提交或等待也会启动它。只展示另一个进程所驱动 Session 的进程应以 `readOnly: true` 打开它：打开时不恢复任何内容，每次写入、`resume()` 以及每个会运行任务的调用都会以 `ReadOnlySession` 拒绝。该选项只覆盖 Harness，不覆盖之前打开的存储：JSONL 存储也要用 `openNodeJsonlStorage(directory, context, { readOnly: true })` 打开，因为可写的 JSONL 打开会修复写入方可能正在追加的文件（见[存储](#storage)）。SQLite 存储照常打开：SQLite 的文件锁可保证它与写入方共存时的安全。每个对话在 `pi.provider` 中拥有自己持久化的 UUIDv7，并作为 `sessionId` 转发给 pi-ai，用于提供方提示词缓存和会话亲和性。它会在重新打开、重试、重置、压缩和更换模型后继续存在；子对话或分叉会收到新身份。旧版对话会在其首次生成或压缩请求之前获得并持久化一个身份。

使用相同 `requestId` 重试的提交项会返回现有提交项，而不是提交两次：

```typescript
const submission = await root.submit({ type: "input", content: "Hello", requestId: "greeting-1" }, context);
// After a restart: the same request ID finds the same submission.
const again = await root.submit({ type: "input", content: "Hello", requestId: "greeting-1" }, context);
// again.id === submission.id
```

`harness.submission(id)` 按 ID 重新获取提交项，例如在重启后等待它。

### 休眠与唤醒

任务通过让阶段休眠来等待时间。休眠会被存储，因此任务在此期间不占用调用，能在重启后存活，并在 Harness 时钟到达 `until` 时从检查点恢复：

```typescript
const Reminder = defineTask<{ text: string; at: number }, { phase: "wait" } | { phase: "deliver" }, null>({
	name: "app.reminder",
	version: 1,
	initial: () => ({ phase: "wait" }),
	phases: {
		// 休眠存储完成后解析；阶段在此结束。
		wait: (task, runtime, context) => runtime.sleepUntil(task.input.at, { phase: "deliver" }, context),
		deliver: async (task, runtime, context) => {
			await notify(task.input.text);
			await runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: null } }), context);
		},
	},
	abort: (_task, runtime, context) =>
		runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});
```

阶段中途不能休眠：阶段在重启后会从头重新运行，因此等待之后的工作要放进下一个阶段，所需内容要放进检查点。从 `runtime.commit()` 返回的 `{ status: "sleeping", until, checkpoint }` 是同一种休眠，并与其他写入一起提交；带 `signals` 时它还会在收到信号时唤醒（见[信号](#signals)），且 `until` 变为可选。内置任务的重试退避和延迟响应轮询也以相同方式休眠。

Session、调度器及其任务的定时器通过 `setTimer`（默认 `setTimeout`），时间通过 `now`（默认 `Date.now`）；将两者都传入即可在假时钟上运行 Harness。Node.js 环境、文件监视器、图像 worker 以及 pi-images 处理器的实例保留自己的定时器。休眠截止时间按 `now` 存储，因此每个打开同一存储的进程必须使用相同的时钟。调度运行期间，定时器会在休眠任务到期时恢复它们，并在此期间保持 Node.js 进程存活。

进程可能被驱逐的宿主（例如 Cloudflare Durable Object）会自行唤醒。使用 `onWake` 时，Harness 不会为休眠设置定时器；每当 `harness.wake()` 的内容变化时，它会告知宿主：`active` 表示有任务可以立即运行或正在运行，`at` 是最早的休眠时间。宿主保持其 alarm 处于设置状态，并在触发时调用 `resume()`：

```typescript
export class Session extends DurableObject<Env> {
	#harness!: Harness;

	constructor(ctx: DurableObjectState, env: Env) {
		super(ctx, env);
		void ctx.blockConcurrencyWhile(async () => {
			// 在任何可能抛出异常的代码之前的回退：打开或恢复失败的对象会重新启动。
			const fallback = Date.now() + 60_000;
			const current = await ctx.storage.getAlarm();
			if (current === null || current > fallback) await ctx.storage.setAlarm(fallback);
			const storage = await openDurableObjectSqliteStorage(ctx.storage);
			const onWake = (wake: Wake) =>
				// alarm 写入失败会重置对象；下次启动时会再次设置。
				void this.#arm(wake).catch(() => ctx.abort("Alarm write failed"));
			this.#harness = await Harness.open(storage, { models, registry, onWake }, context);
			// 在 `resume()` 运行任何工作之前设置 alarm，任何可启动工作的调用都应如此。
			await this.#arm(this.#harness.wake());
			this.#harness.resume(); // work a lost instance left, and due sleeps
		});
	}

	override async alarm(): Promise<void> {
		await this.#arm({ ...this.#harness.wake(), active: true });
		this.#harness.resume(); // due sleeps and work a lost instance left
	}

	// 在任何可以启动工作的调用（submit、signal、compact、abortTask、abort、注册表变更）之前设置 alarm：`onWake`
	// 在提交之后运行。过早的 alarm 无害，缺少 alarm 会让工作搁浅。
	async submit(conversation: Conversation, input: string, requestId: string): Promise<void> {
		await this.#arm({ ...this.#harness.wake(), active: true });
		await conversation.submit({ type: "input", content: input, requestId }, context);
	}

	async #arm(wake: Wake): Promise<void> {
		// 工作运行期间的恢复心跳，绝不晚于最早的休眠。
		const heartbeat = wake.active ? Date.now() + 60_000 : undefined;
		const at = heartbeat === undefined || wake.at === undefined ? (heartbeat ?? wake.at) : Math.min(heartbeat, wake.at);
		if (at === undefined) await this.ctx.storage.deleteAlarm();
		else await this.ctx.storage.setAlarm(at);
	}
}
```

默认的 `setTimer` 会拒绝那些在 Workers 中仅用于释放内存的定时器，因此没有待处理定时器会阻止对象休眠或被驱逐；内存会在之后的提交时释放。

### 信号 <a id="signals"></a>

信号是从外部投递给活动任务、有类型的 JSON 值：webhook 的结果、人的回答。任务在某个键上休眠，期间不占用进程；此时 `harness.wake()` 不处于 `active`，而 `at` 是其截止时间（如果有）。使用 pi-schema 定义信号类型，在它的某个键上休眠，并在唤醒后读取值：

```typescript
import { obj, str } from "@earendil-works/pi-schema";
import { defineSignal, defineTask } from "@earendil-works/pi-durable";

const HOUR = 60 * 60 * 1000;
const Answer = defineSignal({ name: "app.answer", version: 1, schema: obj({ text: str() }) });

const AskPerson = defineTask<{ question: string }, { phase: "ask" } | { phase: "answered" }, string | null>({
	name: "app.ask-person",
	version: 1,
	initial: () => ({ phase: "ask" }),
	phases: {
		// 收到回答时唤醒，或四小时后唤醒，以先到者为准。
		ask: (_task, runtime, context) =>
			runtime.commit(
				() => ({
					status: "sleeping",
					signals: [Answer.key("answer")],
					until: runtime.now() + 4 * HOUR,
					checkpoint: { phase: "answered" },
				}),
				context,
			),
		answered: async (task, runtime, context) => {
			// task.state.wake 说明原因：{ reason: "signal", signal, key } 或 { reason: "expired" }。
			const state = await runtime.readSignal(Answer, "answer", context); // { kind: "value", value }, { kind: "expired" }, or undefined
			const text = state?.kind === "value" ? state.value.text : null;
			await runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: text } }), context);
		},
	},
	abort: (_task, runtime, context) =>
		runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});

// 展示问题的任何东西（收件箱、聊天桥）保留任务 ID 并投递回答：
const result = await harness.signal(taskId, Answer, "answer", { text: "Yes" }, context);
```

- **结果：**`delivered`（持久保存）、`duplicate`（键已有值，例如 webhook 重试）、`invalid`（不符合 schema）、`closed`（任务已结束或被中止，或截止时间先到）、`not_found`。宿主向发送方将 `duplicate` 和 `closed` 作为最终结果返回。`tx.signal()` 在你自己的提交内、在其第一次表写入之前投递。没有任何东西检查谁发送信号：请在你的宿主中认证发送方。
- **提前信号：** 在任务于其键上休眠之前到达的值会被保留，休眠会立即唤醒。
- **每个键一次等待：** 使用某个键的唤醒会消耗该键，第二次在其上休眠会被拒绝。对同种信号的第二次等待使用新键（`ci-1`、`ci-2`）。
- **小值：** 值保存在任务记录中。对于任何较大的内容，请发送引用（文档 ID、CI 运行 ID）。
- **在任务上唤醒：** 带 `policy: "any"` 的 `waiting` 状态会在 `on` 中一个任务结束时恢复；此时 `task.state.wake` 为 `{ reason: "tasks", ended }`。
- **提交项：** 带 `notify: { taskId, key }` 的提交项在落定时，将内置的 `SubmissionSettled` 信号（即 `wait()` 解析到的记录）投递给该任务；工具正是通过这种方式等待子智能体而不占用进程（见[会挂起的工具](#tools-that-park)）。

### 失败与恢复

**崩溃循环。** 在下一个检查点之前确定性地导致进程崩溃（耗尽内存或 CPU）的工作，否则会不断恢复并永远崩溃。宿主在请求期间死亡的一次模型请求在 `settings.retry` 下算作一次失败尝试：其中间答案作为已中止条目保留，下一次尝试等待退避（显示在 `docs["pi.live"].generation.retry` 中），没有剩余重试时，运行以 `docs["pi.live"].runFailure` 原因 `interrupted` 结束。正在获取的延迟响应会作为下一次尝试再次轮询，而不会重新请求，并在运行结束时取消。关闭不是崩溃：被关闭停止的请求会再次发送。其他工作会被计数：打开存储时，每个因崩溃、驱逐或重置而被截断的任务都计一次，任务提交的新状态会重新开始计数。一旦计数达到 `settings.restartLimit`（默认 5；`Infinity` 永不因此结束任务），任务会结束而不是再次运行：工具调用得到错误结果（诊断代码 `restart_limit`），压缩失败进入 `compactionFailure`，运行以 `runFailure` 原因 `restart_limit` 结束（即使为一次被中断的请求计数本身也持续导致崩溃，同样如此），你自己的任务变为 `faulted`，报告为 `task_faulted`、原因 `restart_limit`。内置任务报告为 `task_interrupted`，以 `interrupted` 结束的运行也是如此，因此崩溃循环总能到达 `onReport`。进程死亡时正在运行的每个任务都会被计数，不仅仅是导致死亡的那个任务。被截断这么多次的中止处理器也会让其任务以 `faulted` 结束；被某人中止的运行仍以 `aborted` 结束，截断情况记录在 `detail` 中。

**报告。** `onReport(report)` 收到一个 `Report`：`error` 以及 `report.kind` 中的情况：`storage_failed` 表示使 Harness 失败的存储错误（通常是平台重置）；`task_faulted`、`task_interrupted`（崩溃结束了它，带 `report.reason` 和 `report.restarts`）、`migration_failed`、`task_outdated`（`reason` 为 `missing_task`、`task_too_old` 或 `migration_failed`，即被阻止任务显示的文字），或任务的 `task_error`，带 `report.task`（其 `id`、`kind` 和 `conversationId`）以及安装它的扩展 `report.extension`；`extension_error` 用于钩子、提示词节、包装器和工具，带扩展名称；`host_error` 用于宿主回调，名称在 `report.callback` 中；以及 `listener_error`。宿主可以将某一类型的 `task_faulted` 报告送入自己的断路器。

**运行失败后的排队输入。** 因模型错误、缺少模型、没有可回答内容、回合上限或崩溃（`interrupted`、`restart_limit`）而失败的运行，会让排在其后的输入一直等待，直到下一个输入到达。`settings.afterFailedRun` 可改变这一点：`continue` 会在下一次运行时带上它们，如同回答之后一样；`withdraw` 会以原因 `run_failed` 将其落定为 `unanswered`。

**被阻止的任务。** 因定义缺失或无法迁移而被阻止的任务也会在任务图中显示原因，使其解除阻止的注册表变更会让 `onWake` 将 Session 报告为活动，因此宿主无需轮询它们。

## 扩展 <a id="extensions"></a>

除内置任务之外，Harness 运行的代码以具名扩展的形式安装在进程自己的注册表中：

```typescript
import { createRegistry, defineExtension, defineTool, hook, section, ToolTask } from "@earendil-works/pi-durable";
import { CodingTools } from "@earendil-works/pi-durable/tools";

const Coding = defineExtension({
	name: "coding",
	sections: [section("preamble", () => "You are a concise coding assistant.", { tag: false })],
	hooks: [hook(ToolTask, { beforeTool: (call) => (isDangerous(call) ? { block: "Needs approval" } : undefined) })],
});

const registry = createRegistry();
registry.install(CodingTools);
registry.install(Coding);
```

扩展可以带来 `tools`、`sections`、`hooks`、`wraps`（按名称装饰工具或提示词节）和 `tasks`。默认情况下，每个对话按安装顺序选择所有已安装的扩展。注册表中的任何内容都不会被存储；对话存储扩展名称。

## 工具 <a id="tools"></a>

`@earendil-works/pi-durable/tools` 提供 `read`、`write`、`edit` 和 `bash`，以及包含全部四者的 `CodingTools` 扩展。它们仅通过调用所在的环境接触文件和进程（见[环境](#environment)）。

路径按原样采纳，包括 Unicode 空格和开头的 `@`：`write` 会精确创建 `会議　メモ.md`（含 U+3000），绝不改写名称。`read` 和 `edit` 先尝试原样路径，然后尝试模型常写错的拼写：macOS 截图名称中 AM/PM 前的窄不换行空格（U+202F）、分解重音、弯撇号，以及将路径中的 Unicode 空格视作普通空格，因此用普通空格输入的 `Screenshot 2024-01-01 at 10.00.00 AM.png` 仍可读取该截图。只会变化给定路径的拼写（`file://` URL 解码后的路径），绝不会改变工作文件夹，并且按原样命名的条目（包括文件夹或悬空链接）始终优先。消息和 `edit` 的补丁会说明找到的拼写；没有匹配任何内容的路径按原样失败。

`read` 将图像文件返回为一个图像块，调用它的程序会收到 `ImageContent`。限制来自模型的 `inputLimits.images.resize`，默认 2000x2000 像素和 4.5 MB base64。没有图像处理器时，它会将限制内的 PNG、JPEG、GIF 和 WebP 文件（从文件头读取尺寸）原样发送而不解码，并拒绝更大的图像和其他格式。有处理器时，它会解码每张图像：若图像已经正向、在限制内，且属于其声明（从字节读取）的内联类型，则原样返回；否则按 EXIF 方向转正，将 BMP 转为 PNG，并缩小和重新编码以适应限制。包内附带两个处理器，均基于 WebAssembly 且仅在导入时加载，并以相同方式准备图像（同一策略，`src/images/encode.ts`）：

- **pi-images**（`/images/pi-images`，位于 `@earendil-works/pi-images`）流式处理 PNG 行，并将 JPEG 以缩小后的尺寸解码到面积滤波器中，因此从不完整保留大型源图：一张 1200 万像素照片约 0.2 秒内适配 2000x2000，峰值 18 MiB。其内存随实例存在；实例会为一串图像保留，并在最后一张后 `idleMs`（默认 1 秒；在 worker 线程中则在线程存活期间一直保留）后丢弃；被丢弃实例的内存在引擎下次垃圾回收时释放，空闲进程可能很久才运行，因此希望立即回收的宿主可传入 `onDropped`，每个被丢弃实例调用一次（在带 `--expose-gc` 的 Node 中：`onDropped: () => gc()`，每串图像一次几毫秒的完整回收）；作业的内存占用按最大图像的峰值结算。解压炸弹超过其 512 MiB 上限时，会像无法解码的图像一样被跳过。1200 万像素 JPEG 完全落在 Cloudflare isolate 的 128 MB 内；1200 万像素无 alpha 的无损 WebP 峰值达 92 MiB，留给其余内容的空间很少。
- **Photon**（`/images`）解码整张图像并使用 Lanczos3 调整尺寸，略更锐利：同一张照片约需 1.4 秒和 229 MiB WebAssembly 内存，且 Photon 加载期间该内存从不收缩。

```typescript
import { createNodePiImages } from "@earendil-works/pi-durable/images/pi-images/node"; // or /images/pi-images/cloudflare, or createPiImages(module) from /images/pi-images
import { createCodingTools } from "@earendil-works/pi-durable/tools";

registry.install(createCodingTools({ images: await createNodePiImages({ worker: false }) }));
```

图像也会通过其他工具的结果（MCP 工具、代码模式的 `image()`）以及宿主的输入到达模型。`@earendil-works/pi-durable/images/fit` 会在存储之前，使用任意处理器将这些内容适配到对话模型的限制，因此对话记录以及提供方的提示词缓存之后永不改变。`createFitImagesExtension(images)` 是应用于模型收到的每个结果的 `afterTool` 钩子，并在 `info` 诊断中说明变更；`fitImage(bytes, mimeType, imageLimits(model), images)` 在宿主提交附件之前适配它，并返回给模型的说明。每张图像都会像编码智能体那样被解码，因此损坏图像绝不会进入对话记录；无法准备的内容会在附带说明的情况下被排除。

```typescript
import { createFitImagesExtension } from "@earendil-works/pi-durable/images/fit";

const images = await createNodePiImages({ worker: false });
registry.install(createCodingTools({ images }));
registry.install(createFitImagesExtension(images));
```

不支持图像输入的模型会看到占位符而不是图像，这一决定按请求作出，因此在这样的模型下读取的图像，仍会在对话切换到视觉模型时到达该模型；`read` 会在 `details.imageUnsupportedByModel` 中为 UI 指出此类模型。两个 Node 入口（`/images/node`、`/images/pi-images/node`）默认在 worker 线程中准备图像，因此大型照片不会阻塞事件循环；worker 在 30 秒没有图像后退出，释放其持有的内容（`{ worker: false, idleMs }` 在调用线程上准备）。在调用线程上，pi-images 会阻塞 0.2 至 0.8 秒，并在图像串结束后归还内存；Photon 会阻塞一两秒并保留其内存。`/images/cloudflare` 和 `/images/pi-images/cloudflare` 将 WebAssembly 作为 Workers 模块导入并在调用线程上准备；在内存受限的宿主（如 Cloudflare Workers）上，请使用 pi-images，或除图像保持很小外不要使用 Photon。

使用 JSON Schema（此处用 `@earendil-works/pi-schema` 构建）定义自己的工具。`defineTool()` 从 `parameters` 为 `args` 提供类型（通过 pi-schema 的 `Static`；其他 JSON Schema 给出 `unknown`），Harness 会在 `execute()` 之前转换并验证它。`api.output()` 流式输出运行中的内容，当 `execute()` 不返回 `output` 时，它成为结果：

```typescript
import { num, obj, str } from "@earendil-works/pi-schema";

const count = defineTool({
	name: "count",
	description: "Count from 1 to n",
	parameters: obj({ n: num() }),
	execute: async (args, api) => {
		for (let i = 1; i <= args.n; i++) api.output(`${i}\n`);
		return {};
	},
});
registry.install(defineExtension({ name: "count", tools: [count] }));
```

每次调用都作为自己的持久任务运行。其意图在 `execute()` 运行之前提交。如果进程在调用中途退出，只有声明了 `replay: "safe"` 时，工具才会在重新打开后重新运行；否则模型会收到 `interrupted` 错误结果，其中包含已提交的输出。可安全重放的调用连续被截断 `settings.restartLimit` 次后，会以 `restart_limit` 错误结果结束，而不是再次运行。`execute()` 抛出异常会给模型错误结果。结果还可以返回 `usage`，它会计入对话的[用量](#usage-and-cost)。还可以返回 `control: { terminate: true }`：当该轮所有结果都要求终止时，运行会在不发出另一次模型请求的情况下结束。

结果有三个通道：供模型使用的 `output`、供调用该工具的程序使用的 `structuredOutput`（见[从工具调用工具](#calling-tools-from-tools)），以及供 UI 使用的 `details`。声明了 `structuredOutputSchema` 的工具会返回匹配的 `structuredOutput`，并由 Harness 验证。调用未声明该字段的工具的程序会得到其有界输出：单个文本项作为字符串，单张图像作为其 `ImageContent`，无内容为 `""`，其他任何内容作为内容列表，错误结果也是如此。`structuredOutput` 始终是工具自身的值：有 schema 的工具的错误结果保留其返回的值，而无 schema 的工具的错误文本位于 `tool_error` 诊断中，抛出错误的消息也是如此。对话记录只存储 `output` 和 `details`：

```typescript
const lines = defineTool({
	name: "lines",
	description: "Count the lines of a file",
	parameters: obj({ path: str() }),
	structuredOutputSchema: obj({ lines: num() }),
	execute: async (args, api, context) => {
		const text = await readText(api, args.path, context);
		const count = text.split("\n").length;
		return { output: [{ type: "text", text: `${count} lines` }], structuredOutput: { lines: count } };
	},
});
```

缺失、未声明或无效的 `structuredOutput` 会使嵌套调用的结果变为带有 `invalid_structured_output` 诊断的错误结果；对于模型发起的调用（模型永远看不到它），它会被丢弃并通过 `onReport` 报告。错误结果可以省略它，程序随后可在 `tool_error` 诊断中找到其文本；Harness 自己写入的错误结果（被阻止、无效、中断、中止）不携带它，即使 `afterTool` 钩子返回了 `structuredOutput`，其 `diagnostics` 会说明出了什么问题；钩子将结果转为成功时，无 schema 工具的程序会得到其输出。如果 `afterTool` 钩子对带 schema 工具的 `output` 做脱敏，也必须对 `structuredOutput` 做脱敏。内置 `bash` 返回 `{ output, truncated, fullOutputPath?, exitCode }`，其中 `output` 是模型看到的保留尾部，通过 `api.retainedOutput()` 读取；对于非零退出，它以仍携带该输出的错误结果应答。内置 `read` 将文本文件的文本作为字符串返回，将图像作为其 `ImageContent` 返回，代码模式的 `image()` 会显示它。

后安装的扩展中同名工具会在两者都被选中时替换较早的工具，而 `wrapTool()` 装饰最终胜出的那个工具：

```typescript
const Venv = defineExtension({ name: "venv", tools: [createBashTool({ commandPrefix: "source .venv/bin/activate" })] });
const Timing = defineExtension({
	name: "timing",
	wraps: [wrapTool(createBashTool(), (bash) => ({ ...bash, execute: (args, api, ctx) => timed(() => bash.execute(args, api, ctx)) }))],
});
```

### 从工具调用工具 <a id="calling-tools-from-tools"></a>

工具通过 `api.executeTool()` 调用另一个工具，就像代码模式脚本或 MCP 桥接器那样。嵌套调用是自己的工具任务，由调用它的任务拥有：它会被验证、运行 `ToolTask` 钩子、保留自己的输出限制和重放策略，并将结果返回给调用方而不是对话记录：

```typescript
const testsPass = defineTool({
	name: "tests_pass",
	description: "Run the test suite and say whether it passed",
	parameters: obj({}),
	execute: async (_args, api, context) => {
		const run = await api.executeTool("bash", { command: "npm test" }, context, { progress: false });
		// bash 未完成时（例如超时）为 undefined。
		const exitCode = (run.structuredOutput as { exitCode: number } | undefined)?.exitCode;
		return { output: [{ type: "text", text: exitCode === 0 ? "passed" : "failed" }] };
	},
});
```

- 调用方获得嵌套调用的 `taskId`、`structuredOutput`、`details`、`diagnostics`、`usage`、`isError` 和 `subject`（见下文），而不是面向模型的 `output`。被阻止、无效、失败或被中止的嵌套调用会返回 `isError` 结果。一旦 `execute()` 返回、调用方被中止或 Harness 关闭，`executeTool()` 本身就会拒绝；取消其 `context` 只会停止等待。
- 钩子能看到嵌套调用的 `call.parent`，因此守卫可以区别对待来自脚本的调用。
- 在调用方运行期间，其嵌套调用显示在 `docs["pi.live"].nestedTools` 中，包含调用方的 `parentCallId` 和 `parentTaskId`、运行参数，以及完成后的 `summary`（错误、时长、用量）；嵌套调用的完整结果在调用方运行期间保存在其 `NestedCallDoc` 中。`progress: false` 会阻止嵌套调用的运行中输出进入 `pi.live`。调用方落定之前，它遗留运行中的嵌套调用会被中止，包括更早尝试创建的调用。调用方的结果消息不会列出其嵌套调用；它们的任务记录会保留它们。
- 每个嵌套调用都有一个键，除非调用方传入 `{ key }`，否则就是它在调用方嵌套调用中的位置。可安全重放的调用方在崩溃后重新运行并以相同顺序调用，或传入相同键，会取回已经发起的嵌套调用（已完成或仍在运行），而不是重新启动它们。崩溃在结果提交前中断的嵌套调用遵循自己的 `replay` 策略，因此具有外部影响的可安全重放工具仍需要自己的幂等性。不可安全重放的调用方永远不会重新运行，因此重启后其未完成的嵌套调用及其拥有的一切会在再次运行前被放弃。
- 嵌套调用的 `usage` 计入其自己的工具；在调用方结果中再次传递会导致重复计数。
- 嵌套结果不会被保留：它们只存在于调用方的任务文档中（`NestedCallDoc`，每个嵌套调用一个，按键索引，保存 `{ taskId, result? }`），直到调用方落定。嵌套调用的任务记录只保留一份小回执。存储的结果与 `executeTool()` 返回的完全一致，不包含模型的 `output`，因此图像或 `bash` 尾部只存储一次。
- 列出其嵌套调用的调用方（代码模式的 `details.calls`）只保留为显示而截断的参数，因此内容在路径之前的 `write` 会丢失文件；而列出的参数是请求，可能已被钩子改变。工具通过 `subject(args, outcome?)` 声明此类列表保留什么：一个小对象，来自调用记录下来的最终参数（经过 `prepareArguments`、验证和 `beforeTool` 之后），对于无错误完成的调用还包含其 `outcome`（`{ structuredOutput, details }`：它产生了什么，例如调用打开的终端，没有参数能命名它）；`write` 和 `edit` 声明 `{ path }`。对于每个到达意图阶段的调用，嵌套结果都将其作为 `subject` 携带，无论其如何结束（不可用、无效或被阻止的调用以及模型发起的调用没有）。保持 `subject()` 纯净且快速：每次落定尝试都会调用一次，因此当中止在结果提交前胜出，或崩溃截断尝试时，会再次调用；只有已提交的结果会保留值，而存储的结果绝不会再次计算。最多 1,024 个 JSON 字符：更长的 subject、非严格 JSON 或抛出异常都会整体丢弃，并发出 `subject_dropped` 警告，同时通过 `onReport` 报告。
- 没有任何东西限制调用嵌套的深度；使用默认 `callers` 的工具甚至可以调用自身。在重要的地方限制 `callers`（见下文）。

### 会挂起的工具 <a id="tools-that-park"></a>

等待外部世界（CI webhook、某个人、慢作业）的工具返回一个挂起请求而不是结果：对调用拥有的任务，返回 `{ kind: "sleep", signals?, until?, checkpoint? }` 或 `{ kind: "wait", on, policy, checkpoint? }`。调用随后不占用进程。被唤醒后，`execute()` 以相同参数再次运行，`api.wake` 说明原因，`api.checkpoint` 保存它挂起时的内容；全新调用中二者都是 `undefined`。`cancel` 在调用处于挂起状态而被停止时清理外部工作：

```typescript
const HOUR = 60 * 60 * 1000;
const CiResult = defineSignal({ name: "app.ci-result", version: 1, schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }) });
const CiParameters = obj({ ref: str() });

const runCi = defineTool<typeof CiParameters, JsonValue, { buildId: string }>({
	name: "run_ci",
	description: "Run CI on a git ref and report the result",
	parameters: CiParameters,
	replay: "safe",
	async execute({ ref }, api, context) {
		const state = await api.readSignal(CiResult, "done", context);
		if (state?.kind === "value") {
			return { output: [{ type: "text", text: `CI ${state.value.status}: ${state.value.logUrl}` }], isError: state.value.status !== "passed" };
		}
		if (state !== undefined) return { output: [{ type: "text", text: "CI never reported" }], isError: true };
		// 全新调用。工具自己的幂等键，在外部调用之前通过 memo 记录，因此重跑会找到同一次构建。
		const runId = await api.memo("ci.run", crypto.randomUUID(), context);
		await webhooks.expect(runId, api.taskId, CiResult, "done", context); // 你的注册表：webhook 向此任务发信号
		const build = await ci.trigger({ ref, idempotencyKey: runId }, context);
		return { kind: "sleep", checkpoint: { buildId: build.id }, signals: [CiResult.key("done")], until: api.now() + 2 * HOUR };
	},
	// 调用在挂起状态被停止时运行；可能运行多次。
	async cancel(_args, api, context) {
		if (api.checkpoint !== undefined) await ci.cancel(api.checkpoint.buildId, context);
		else await ci.cancelByKey((await api.memo<string>("ci.run", context))!, context);
	},
});
```

- **崩溃：** 在 park 被存储之前的崩溃会重新运行可安全重放的 `execute()`，这就是幂等键要先通过 memo 记录的原因。调用挂起期间的重启不会运行任何工具代码，即使工具不可安全重放，并保留其嵌套调用和子任务。
- **`cancel`：** 当挂起的调用，或在再次挂起前被截断的已唤醒调用被中止时，以及在已唤醒的不可安全重放运行以 `interrupted` 结束之前运行。当中止标记拒绝其挂起请求时，它也会在运行本身中运行，携带该挂起请求的检查点（该检查点从未被存储）。在其中，`api.wake` 为 `undefined`，`api.checkpoint` 是上一次挂起的检查点，并且它不能启动嵌套调用或任务。对于首次运行在挂起前被截断的情况，它不会运行：请通过幂等键找到该工作。
- **并行子调用：** `api.executeTool(name, args, context, { key, wait: false })` 启动嵌套调用并立即返回 `{ taskId, result(context) }`；使用 `{ wait: { on: [taskId, ...], policy: "any" } }` 挂起并读取 `api.wake.ended`。`api.createTask(task, input, { ownership, key })` 按键再次找到同一任务。唤醒之后，嵌套调用和子任务需要显式键，因为位置可能指向其他调用。正常等待 `executeTool()` 时，即使嵌套调用挂起，调用方仍保持进程；代码模式会自行在其脚本的挂起调用上挂起（见[代码模式](#code-mode)）。
- **子智能体：** 使用 `notify: { taskId: api.taskId, key: "answered" }` 向子对话提交，并在 `SubmissionSettled.key("answered")` 上挂起；子对话落定的记录就是信号的值。
- **槽位与结果：** 挂起调用在 `pi.live` 中的槽位为 `sleeping` 或 `waiting`，没有输出；details 和 diagnostics 会延续到下一次运行。`durationMs` 是从调用开始到结束的整个跨度，包括挂起期间。违反规则的挂起请求（同时有 `sleep` 和 `wait`、已使用的键、调用不拥有的任务）会以 `invalid_park` 错误结果结束调用。包装器永不挂起：它们原样返回其基础工具的挂起请求。

示例 [40](test/examples/40-tool-waits-for-webhook.ts) 到 [43](test/examples/43-subagent-waits.ts) 通过崩溃或 Stop 运行每种模式。

### 谁可以调用工具 <a id="who-may-call-a-tool"></a>

工具上的 `callers` 说明谁可以调用它：模型、其他工具通过 `executeTool()`，或两者（默认）。对话的 `modelTools` 收窄向模型提供哪些工具，但不从工具调用中移除它们：

```typescript
const codemode = defineTool({ name: "codemode", callers: ["model"], ... }); // 脚本不能启动脚本
const search = defineTool({ name: "mcp__github__search", callers: ["tools"], ... }); // 从不提供给模型

// 模型只会获得 codemode；其脚本调用 read、bash 和 MCP 工具。
await root.configure({ modelTools: [codemode] }, context);
// 模型获得除 bash 之外的所有工具，但脚本仍可调用 bash。
await root.configure({ modelTools: { remove: [bash] } }, context);
```

`conversation.agent()` 解析两个列表：提供给模型的 `tools`，以及嵌套调用在其间解析的 `callable`。`tools` 仍决定哪些工具启用；`modelTools` 不能增加工具。

`deferred: true` 的工具在加载之前不会提供给模型，但其他工具可以随时调用它。`@earendil-works/pi-durable/tool-search` 的 `tool_search` 工具（`createToolSearchExtension()`）让模型搜索延迟工具，并通过 `control.addTools` 加载匹配项，将其记录在 `modelTools` 中；已加载的工具在该分支上保持提供，压缩之后也是如此，而 `codemode` 节不列出延迟工具。用于大型工具集，例如 MCP 服务器的工具。

### 重启时被放弃的任务 <a id="tasks-a-restart-abandons"></a>

如果任务仅由创建者以内存方式等待，而创建者在重启后永不恢复它，则可以用 `abandonOnRestart: true` 创建。后来的 Harness 开始调度并发现它仍然活动时，会在其任何部分再次运行之前，将其连同它拥有的一切以 `abortReason: "restart"` 中止。不可安全重放工具的嵌套调用会自动获得此行为，此类工具通过 `api.createTask()` 创建的子任务也是如此。这样被放弃且定义缺失的任务会等待其扩展安装，以便其 abort 处理器仍能清理。其调用方和对话会与它一起等待；`harness.inspect()` 会将其显示为被阻止。之后中止它会使它成为孤立任务，任何中止都会如此。

## 代码模式 <a id="code-mode"></a>

`@earendil-works/pi-durable/codemode` 添加一个 `codemode` 工具：模型编写 JavaScript，在 QuickJS 沙箱（`@earendil-works/pi-codemode`）中通过 `await tools.<name>(args)` 调用对话的工具。每个调用都是嵌套工具调用，只有脚本的输出到达模型。脚本在重启后仍然存活：它从原处恢复，不会再次运行已完成的调用。

```typescript
import { CodemodeSandbox } from "@earendil-works/pi-codemode";
import { createCodemodeExtension } from "@earendil-works/pi-durable/codemode";

registry.install(createCodemodeExtension({ sandbox: new CodemodeSandbox({ memoryLimitBytes: 256 * 1024 * 1024 }) }));
```

该扩展还添加一个 `codemode` 提示词节（section），列出脚本可以调用的工具命名空间（每行一个），以及模型未被提供的其他工具名称。对于提供给模型的工具，它只说明脚本从那些不会解析为其文本的工具得到什么（`` `tools.bash()` to `{ output, exitCode, ... }` ``），这些是工具声明没有说明的。脚本通过 `api(...)`（pi-codemode 的 `discover()`）查找 API：命名空间的签名，或在命名空间较大时显示其工具名称索引；按名称查询工具及其完整描述；或执行搜索 `{ query, namespace? }`。回答会像任何全局函数的回答一样写入日志，因此恢复后的脚本看到的与第一次运行相同。`searchTools()`、`describeTool()` 和 `describeNamespace()` 仍为针对它们编写的脚本作答。`inlineBudget`（估计词元数，默认 0）会在允许范围内向该节添加工具声明。通过为携带工具的扩展声明 `namespace: { name, description, instructions? }`，将工具分组到命名空间，例如每个 MCP 服务器一个扩展：该节会列出每个选中扩展的命名空间及其单行描述（即使它还没有工具），`api()` 会显示其说明和工具。工具也可以声明自己的 `namespace`，使一个扩展可以将其工具分组到多个命名空间（每个 MCP 服务器一个）；此类命名空间仅在其某个工具存在时列出，因此该节会随其工具出现和消失而变化。编写工具描述时，让第一句话能独立成立（索引和搜索结果只显示它），将契约（格式、ID、单位、分页）放在参数和输出字段描述中（每个签名都会显示这些描述），并让错误说明修复方法。结果读起来像编码智能体的结果：标题、脚本输出，失败时还有已经发起的调用；超过 `max_output_tokens` 的文本会被截断，完整文本保存在临时文件中。其 `details.calls` 按顺序列出脚本的工具调用（名称、为显示而截断的参数、状态、时长、错误），在工具声明 `subject()` 的地方完整保留其 `subject`（脚本的 `write` 保留它写入的 `{ path }`），因此 UI 可以在运行结束后显示脚本做了什么。脚本还可以使用 `models.*`：模型目录、`models.classify()` 和 `models.generateImages()`，它们作为内部工具的嵌套调用运行（`models: false` 可关闭）。在 Cloudflare 上，请传入 `RemoteCodemodeSandbox`。脚本运行时关闭沙箱（例如关闭进程时）不算结果：脚本会随下一个进程的沙箱恢复。失败的嵌套调用会在脚本中以错误文本拒绝，除非工具声明了 schema 并随错误返回自己的值：`tools.bash` 在非零退出时也会解析为 `{ output, exitCode, ... }`，因此脚本应检查 `exitCode`。`store(key, value)` 和 `load(key)` 按对话保存 JSON 值；分叉看到的是其入口处的值。模型有时会直接调用该节中命名的工具：此类调用若指向只有脚本能访问的工具，会失败并提示从脚本中调用，形式为 `` `await tools.<name>(args)` ``，而裸的 "Tool X is not available" 会让模型摸不着头脑。

脚本运行期间到达的工具（例如仍在连接的 MCP 服务器的工具）：在它还没有工具时，在其扩展上将该命名空间声明为 `pending: true`（`namespace`，或多个则用 `namespaces`）。其工具命名为 `<namespace>__<tool>`。在它们都尚未到达时，该节会将该命名空间列为正在连接。脚本已经可以调用 `tools.<namespace>__<tool>`（或任意大小写的 `tools.<namespace>.<tool>`）：嵌套调用（带 `namespace` 的 `executeTool()`）会在该命名空间的工具中解析名称，最多等待一分钟直到工具安装，然后以该工具的名称运行；每次注册表变更都会再次查找。一旦没有声明再将该命名空间标记为 pending，对未带来的工具的调用会失败并报告不可用，同时说明该命名空间有哪些工具；一分钟后仍 pending 的调用会失败并说明仍在连接。因此，扩展应在服务器的工具列出或连接失败时移除 `pending`。`api()` 按脚本启动时的工具作答，并说明如何访问正在连接命名空间的工具。

如何跨重启存活：沙箱以确定性方式运行脚本（虚拟时钟、带种子的随机性、UTC），工具会在把脚本得到的每个结果交给脚本之前将其写入日志。重启后，工具再次运行脚本，并按相同顺序把日志中的结果交给它，因此它会以相同参数发起相同的调用；这些调用按键重新附加到其嵌套调用，然后脚本继续。如果脚本走了与之前不同的路径，沙箱指纹或代码模式版本发生变化，或其间 `timeout_ms` 已超过，重新运行会改为以错误结束调用。重启时正在运行的嵌套调用遵循自己的重放策略。

等待某个人：如果脚本唯一未完成的调用都处于挂起状态（它们在 `docs["pi.live"].nestedTools` 中的槽位为 `sleeping` 或 `waiting`，已唤醒的门禁再次询问时也是如此），例如等待审批[门禁](#gates-before-a-tool-runs)，脚本也会挂起。其 VM 停止，不做任何决定，代码模式调用等待那些调用的任务，因此 `harness.wake()` 不处于 `active`，空闲时退出的进程可以退出。当其中一个结束时，调用唤醒并按重启后的相同方式重放脚本，投递结果并继续；如果再次等待挂起的调用，它会再次挂起。使用 `Promise.race` 时，最先结束的调用胜出，多个调用在无运行时结束也是如此。带 `timeout_ms` 的脚本在挂起期间保留截止时间：其调用旁边的定时器任务会在原始截止时间结束它（期间设置 `wake().at`），已发起的调用会像失败脚本那样列出。该定时器随 `createCodemodeExtension()` 提供；只安装代码模式工具（`createCodemodeTool()`）时，带时限的脚本不会挂起。等待全局函数、模型调用或仍在运行的嵌套调用的脚本会继续运行。

## 系统提示词 <a id="system-prompt"></a>

系统提示词由所选扩展的节（section）构建，并在每次请求前按顺序渲染。节可以看到解析后的智能体、为请求构建的环境以及已提交的文档：

```typescript
section("cwd", (input) => input.env?.cwd); // 渲染为 <cwd>\n...\n</cwd>；返回 undefined 则省略
```

对话的 `instructions` 最后渲染，作为 `instructions` 节。节和工具变更作为按位置生效的系统条目存储在对话记录中。压缩或重置之后，准备阶段会写入完整基线。否则，只有当某个节的文本或工具的声明发生变化时（相同的节顺序不同不发送任何内容），请求才会追加条目，并且只携带变化的内容。节变更会在接受按位置生效的系统更新的模型上保留前面的消息；在其他模型上会更改开头的提示词。工具变更可能更新请求的顶层工具列表，即使在带按位置生效的系统消息的模型上也会破坏前缀。每次返回不同内容的节（例如当前时间）会在每次请求时发送更新。发生变更的节保持其位置；新增的节、移除后重新加入的节，以及新增或变更的工具会排在其余内容之后，直到压缩的基线再次按顺序列出它们。

## 按对话配置智能体 <a id="per-conversation-agent"></a>

每个对话将其运行配置存储在 `pi.agent` 文档中。`configure()` 在一次提交中更改它；未设置的字段遵循宿主配置：

```typescript
await root.configure(
	{
		model: { provider: "openai", modelId: "gpt-6-sol" },
		thinkingLevel: "high",
		extensions: { remove: [Coding] }, // 编辑宿主默认值；数组则精确选择这些扩展，按顺序
		tools: [readTool, bashTool], // 数组则精确启用这些工具；{ remove: [...] } 移除部分工具
		modelTools: [readTool], // 在这些工具中，只向模型提供 read；工具仍可调用 bash
		instructions: "Only read; never edit files.",
		cwd: "/work/repo",
		maxTurns: 50, // 一次运行最多进行的工具回合数；未设置：无限制
	},
	context,
);
await root.configure({ tools: null }, context); // null 将字段清除回宿主默认值
const agent = await root.agent(context); // 已解析：模型、扩展、工具、节、cwd
```

扩展和工具作为对象传入，按名称存储，因此存储的名称比其代码更长久：卸载扩展后，选择它的对话会在它重新安装之前不再获得它。`createConversation()`、`fork()` 和 `root()` 接受与 `agent` 相同的变更。由任务拥有的对话（例如子智能体的对话）初始化为其所有者对话的智能体副本。分叉以其父对话在分叉入口处的智能体开始。请求的模型、提示词和提供的工具在准备请求时确定；变更从下一次请求生效。工具调用和钩子使用任务阶段解析时的智能体，环境在每次使用时根据当前 `cwd` 构建，因此 `cwd` 或扩展变更可以影响模型已经发起的调用。

**回合上限。** `maxTurns` 限制一次运行所进行的工具回合数：达到上限的那个回合仍会运行其工具，然后运行以 `unanswered`、原因 `turn_limit` 结束，类似失败的运行（`runFailure`，`settings.afterFailedRun` 决定排在其后的输入如何处理）。答案总会结束运行，因此绝不会被截断。计数保存在 `docs["pi.live"].run.turns` 中；它跨重启保留，每次运行都从 0 开始，由 continue 启动的运行也是如此（见[忙碌的对话](#busy-conversations)），因此自动继续的宿主或工具每次都会获得新预算，必须自行设限。`onYield` 继续也会重新开始计数：保持运行继续的扩展应通过 `api.snapshot` 读取 `pi.live.run.turns` 和 `pi.agent.maxTurns` 来限制自己的循环。除大于等于 1 的整数（或 `null`）之外，`configure()` 对任何值抛出 `RangeError`；变更在当前回合结束时生效，子对话和分叉会像智能体的其余配置一样继承它。

## 设置 <a id="settings"></a>

所有对话共享的运行策略通过 `settings` 传入。它在每次使用时读取，从不存储，因此 getter 可以使其保持实时，例如由设置文件支持：

```typescript
const harness = await Harness.open(storage, {
	models,
	registry,
	settings: {
		extensions: [CodingTools, Coding], // 默认选择；缺省：所有已安装扩展
		stream: { timeoutMs: 120_000 },
		retry: { maxRetries: 3 },
		compaction: { reserveTokens: 16384 },
		progress: { partialIntervalMs: 100, outputIntervalMs: 100, persistWithinMs: 1_000 },
		toolExecution: "parallel",
		contextRetentionMs: 600_000, // 非活动对话（空闲，或所有活动工作都已挂起）在内存中保留上下文这么久（在拒绝后台定时器的地方延迟检查，例如 Workers）
		documentRetentionMs: 600_000, // 已加载但无人观察的文档在最后一次使用后保留在内存中这么久；有人观察的始终保留
		get followUpMode() {
			return userSettings.followUpMode;
		},
	},
}, context);
```

## 环境 <a id="environment"></a>

`env` 为每次工具调用、节渲染和 `runtime.env()` 构建执行环境。它接收对话的 ID、其智能体的 `cwd` 和基于已提交状态的读取函数，因此一个函数可以服务每个对话一个目录或每个对话一个容器：

```typescript
import { NodeExecutionEnv } from "@earendil-works/pi-durable/env/node";

const harness = await Harness.open(storage, {
	models,
	registry,
	env: ({ cwd }) => new NodeExecutionEnv({ cwd: cwd ?? process.cwd() }),
}, context);
```

`env` 抛出异常会成为调用的错误结果。没有环境时，内置工具会以错误结果失败。每次调用创建全新的环境对象是可以的：`edit` 和 `write` 通过环境的 `id` 与路径串行化对同一文件的变更。自定义 `ExecutionEnv` 应设置 `id`，使相等的 ID 在相同路径看到相同的文件，例如每个容器一个 ID。

宿主也可以直接使用环境，例如显示项目的文件。`openBinaryReader()` 读取一个已打开文件的字节范围，`openDirReader()` 分页读取目录，带 argv 数组的 `exec()` 在不经过 shell 的情况下运行程序，并报告每个输出块来自哪个流：

```typescript
const status = { stdout: "", stderr: "" };
await env.exec(["git", "status", "--porcelain=v2", "-z"], {
	onOutput: (text, _context, { stream }) => {
		status[stream] += text;
	},
}, context);
```

中止上下文以停止一次调用；`cleanup()` 用于关闭环境。自定义环境可以使用 `@earendil-works/pi-durable/testing` 的 `registerEnvConformance()` 进行检查，与下文存储相同。

某些环境还实现可选的 `listFiles()`：列出目录下任意深度的文件和目录，类似 `fd`，跳过 git 忽略的内容，并在达到边界时带上 `truncated` 停止。`NodeExecutionEnv` 不实现；pi-env 的 `RemoteExecutionEnv` 和 `LocalExecutionEnv` 实现。当方法缺失或以 `not_supported` 失败时，调用方回退到自己的遍历：

```typescript
const listing = await env.listFiles?.(".", { exclude: ["node_modules"], maxEntries: 50_000 }, context);
```

## 重载 <a id="reload"></a>

安装一个与已安装扩展同名的扩展，会在一步中原地替换它：

```typescript
registry.install(await loadCodingExtension()); // 同名 "coding"：替换已安装的扩展
```

`registry.uninstall(extension)` 移除该名称的已安装扩展，无论它是哪个对象。

已经开始的工作会继续使用它取得的代码：正在运行的工具调用会在旧实现下完成，每个任务阶段在阶段开始时从注册表解析一次钩子和智能体。下一个阶段、请求或调用使用新代码。重启后，请再次安装相同扩展；扩展 `tasks` 中待处理的任务会在安装后恢复。

## 观察对话 <a id="watching-a-conversation"></a>

UI 所需的一切都是已提交状态。`watch()` 返回对话结构视图的监视：附加时的值，然后是触碰它的每次提交及其 Chord 操作，一次一个回调：

```typescript
const watch = await root.watch(context);
render(watch.value); // 附加时的状态
watch.start(async (call) => {
	if (call.kind !== "value") return; // Durable 的监视在失败时结束；它们绝不发送 failed 调用
	const { value, ops } = call;
	// value.entries：对话记录上的窗口，最新在后；value.before：紧邻其前的条目
	// value.docs["pi.live"]：运行、正在运行的生成（流式中间内容、重试、延迟响应）、工具调用（输出、
	//   details）、压缩，以及上一次运行没有答案而结束的原因（runFailure）
	// value.docs["pi.inbox"], value.docs["pi.usage"], value.docs["pi.agent"], value.docs["pi.provider"]
	render(value);
	await send(ops); // 例如发送给应用这些操作的远程客户端
});
// later: await watch.stop();
```

视图的 `entries` 是一个窗口，因此第一个值或重连都不必传输整个对话记录。监视从最新的 50 个条目开始；新条目会追加，当窗口将容纳超过 100 个条目时，最旧的条目会在一次拼接中移出，留下最新的 50 个。`watch(context, { min, max })` 更改边界。`from` 选择第一个值的起点（如同断开后 `transcript.resume` 所做）；附加监视之后提交的每个条目都会追加，因此超过最新条目的 `from` 从空开始，并接收之后到达的内容。压缩摘要和重置像任何其他条目一样原地存在；摘要的 `head` 说明它所摘要的条目结束于何处。`conversation.context()` 给出模型看到的当前对话记录。

`ConversationTranscript` 保留客户端在窗口之外已经看到的内容：对视图的每个值调用 `merge()`，并渲染它返回的 `items`，即客户端的完整对话记录，顶部有“加载更早”标记，在停顿或重连后客户端遗漏条目的位置有“加载更多”缺口：

```typescript
import { ConversationTranscript } from "@earendil-works/pi-durable";

const transcript = new ConversationTranscript((query, limit, ctx) => root.entries(query, limit, undefined, ctx));
const watch = await root.watch(context);
render(transcript.merge(watch.value));
watch.start(async (call) => {
	if (call.kind === "value") render(transcript.merge(call.value));
});

// 当标记滚动进入视图时：
render(await transcript.loadEarlier(context)); // 最旧条目之前的一页
render(await transcript.fillGap(gap, context)); // gap 项的下一页

// 断开后重连：只获取遗漏的内容（若能放入窗口），否则获取最新条目和一个缺口。
const resumed = await root.watch(context, transcript.resume);
```

条目一旦提交就永不改变，因此合并只会添加；没有添加任何内容时会返回相同的 `items` 数组，保持不变的项（条目、`earlier` 标记、边界不变的缺口）会保留其对象，因此 UI 可以用该项作为缺口状态的键。位于 `newest` 或其之前的空窗口（例如较旧的值）不会改变任何内容。见 `test/examples/31-transcript.ts`。

监视是 Chord 的 `WatchHandle`（由 `@earendil-works/chord/watch` 导出；Durable 重新导出它）。监听器每次调用收到一个按 `kind` 标记的 `WatchCall` 以及最新提交的上下文：`{ kind: "value", value, ops, retired }`。Chord 的监视还有针对源可恢复失败的 `{ kind: "failed", error }` 调用；Durable 的失败是最终的，因此 Durable 监视从不发送此类调用，而是直接结束。监视只结束一次，`closed`（或 `stop()`）给出按 `kind` 标记的 `WatchEnd`：`stopped`、`aborted`（其获取上下文被中止）、`ended`（Harness 关闭，或任务文档的任务结束）、`listener_error` 或 `failed`（Harness 失败）。已结束的监视保留其最后一个值，且不再引用 Harness。

必须与 Durable 内存在同一步变化的适配器（例如建立在视图之上的 Chord 源）会附加同步观察者而不是监视：`harness.observeConversation(id, observer, context)`、`harness.observeTaskGraph(observer, context)` 和 `harness.observeDoc(token, ...scope, observer, context)` 返回当前 `value` 和 `detach()`，并在每次后续变更时以未折叠的 `WatchCall`（始终是 `value` 调用）调用 `observer.advance(call, context)`，与内存接纳同步：对已存储提交而言在存储提交内部，对延迟提交而言立即调用（在其被存储之前）。文档观察者在其地址每次变更时收到一次调用，因此退休并重新创建文档的提交会给出两次调用；当注册表变更改变任务的 `blocked` 原因时，任务图也会在没有提交的情况下推进。变更可能在 `observeXXX()` promise 解析前到达；其 ops 从观察的 `value` 开始应用。`observer.end(end)` 会以 `WatchEnd` 到达一次：Harness 关闭时为 `ended`，对任务文档则是在结束其任务的提交退休后立即到达；Harness 失败时为 `failed`。`advance` 只记录变更：没有 await、没有 Harness 调用、不抛出异常，并且要快，因为每次提交都会等待它。抛出异常（或返回被拒绝 promise）的观察者会被报告、分离，并以 `listener_error` 结束。监视建立在这些观察者之上。

回调运行期间落地的提交会在下一次回调中一起投递：最新的视图和所有这些提交的操作，经过折叠（对同一字符串的追加会拼接，对同一字段的多次设置保留最后一次）。待处理操作超过 10,000 个时，回调会改为收到一次根替换 `[["r", view]]`，携带完整最新视图，包括其窗口。晚加入或重连的客户端从当前视图开始；不会重放任何内容。

默认情况下，部分答案和工具输出最多每 100 ms 提交一次，监视会立即看到每次提交。存储会稍后成批获取它们，作为延迟提交（见[你自己的状态](#your-own-state)）：在下一次读取 `pi.live` 的提交时，例如答案或工具结束时，最迟在 `settings.progress.persistWithinMs`（默认 1,000 ms）之后。崩溃最多丢失大约该窗口内的答案或工具输出；在第一秒内崩溃的流可能不留下中止条目，且该次尝试的用量不会被记录。`settings.progress` 更改这些间隔；存储位于远程的宿主可以降低提交频率，例如 `{ partialIntervalMs: 500, outputIntervalMs: 500 }`。

## 忙碌的对话 <a id="busy-conversations"></a>

运行正在处理某个输入时，对话处于忙碌状态。向忙碌对话提交会在对话的收件箱（视图中的 `docs["pi.inbox"]`）中排队该提交项：

```typescript
await root.submit({ type: "input", content: "Also run the tests" }, context); // follow-up（默认）
await root.submit({ type: "input", content: "Use pnpm, not npm", whenBusy: "steer" }, context);
await root.submit({ type: "input", content: "Only if idle", whenBusy: "reject" }, context); // 抛出 ConversationBusy
await root.submit({ type: "input", content: "Only if busy", whenBusy: "steer", whenIdle: "reject" }, context); // 空闲时抛出 ConversationIdle
await root.submit({ type: "write", entry: { kind: "app.note", data: "user opened a file" } }, context);
```

- **Steering 消息**放在当前工具回合之后，并加入正在运行的工作。
- **Follow-up 消息**在运行给出答案时放置，并启动下一次运行。
- **`whenIdle: "reject"`** 在没有运行工作时拒绝输入，因此它从不自行启动运行。与 `whenBusy: "steer"` 搭配时，它会引导当前运行或抛出 `ConversationIdle`。已回答并在等待其[运行结束后的任务](#work-at-the-end-of-a-run)的运行仍在工作，因此此类输入会排队并启动下一次运行。
- **`admit(tx, draft)`** 按相同规则在你自己的提交内接纳输入，并返回提交项的 ID。你的检查、接纳和写入要么一起存储，要么都不存储：

  ```typescript
  const id = await harness.commit(async (tx) => {
    const chat = await tx.doc(MyChat, root.id); // 你自己的对话文档
    if (chat.muted.includes(userId)) throw new Error("Muted");
    const id = await root.admit(tx, { type: "input", content: text, whenBusy: "steer", whenIdle: "reject" });
    chat.sent.push({ id, userId }); // 你自己的状态，同一次提交
    return id;
  }, context);
  ```

  请在提交自身的表写入（`appendEntry()`、`createTask()`、另一次接纳）之前调用它，每次提交一次：否则它在每条路径上都会抛出 `ReadAfterWrite`。文档可以在它之前和之后读写。拒绝（`ConversationBusy`、`ConversationIdle`）会在任何写入之前抛出，因此你可以捕获它。在你的提交被存储之前，接纳是临时的：如果你的回调之后抛出，提交项不存在。任务和工具通过 `api.conversation(id)` 在各自的提交中做同样的事；接纳放置的条目带有任务的 `byTaskId`。
- **写入**会追加条目而不向模型询问任何内容。只含 `kind` 和 `data` 的写入不会改变模型看到的任何内容，因此即使运行中途也会立即追加，并且从不排队：聊天消息一经发送就会显示在对话记录中。因此它可能排在此前提交但仍排队的项之前，但排在排队的重置之后，在那里它会等待，以免重置将其隐藏。带 `model`、`head` 或 `edits` 的写入会像 steering 一样等待下一个边界。
- `await submission.abort(context)` 撤回排队的提交项。
- [设置](#settings)中的 `steeringMode: "all"` 和 `followUpMode: "all"` 会一次放置所有排队项，而不是每个回合放置一个。

如果运行失败，排队项会留在收件箱中，直到下一个输入、排队写入或 continue 按最旧优先放置它们。

运行在没有答案的情况下结束时，`docs["pi.live"].runFailure` 会在下一次运行开始前说明原因：`model_error` 和 `no_model`（错误文本或缺少的模型在 `detail` 中）、`aborted`、`reset`、`interrupted`（模型回答时宿主停止，且没有剩余重试）、`faulted`、`orphaned` 和 `restart_limit`（运行的任务无法继续）、`turn_limit`（工具回合达到对话的 `maxTurns`），或 `nothing_to_answer`（下文中的 continue 发现没有可回答内容）。运行的输入也在其中，并落定为 `unanswered`；落定原因相同，只是孤立运行的输入携带其成为孤立任务的原因（`missing_task`、`task_too_old`、`migration_failed`），并且 `no_model` 在那里没有 `detail`（规范 §8.2）。

要不输入消息就恢复这样的运行，请提交一个 continue。它会按当前上下文启动一次运行，因此模型会回答停止的运行遗留的用户消息或工具结果：

```typescript
const live = await harness.snapshot(LiveDoc, root.id, context);
if (live?.run === undefined && live?.runFailure !== undefined) {
	const resumed = await root.submit({ type: "continue" }, context); // 忙碌时抛出 ConversationBusy
	await resumed.wait(context); // 与任何运行一样，以答案完成，或落定为 unanswered
}
```

continue 从不排队：运行正在工作时它会抛出 `ConversationBusy`，因为是否有内容可继续取决于该运行如何结束。失败运行留下的排队项会先被放置并加入本次运行。没有可回答内容的上下文（空上下文，或以答案结尾——包括因输出限制被截断的文本答案）会在不发出请求的情况下以 `unanswered`、原因 `nothing_to_answer` 结束运行。带工具调用的截断答案可以继续：其调用从未运行，因此上下文以它们的错误结果结尾。工具可以通过 `api.conversation(id)` 继续它们拥有的对话，如同向它们提交一样。

输入会作为 `pi.user` 条目放置。要将其显示为其他内容，请给它一个带你的 `kind` 和数据的 `entry`；模型仍将 `content` 视为用户消息：

```typescript
await root.submit(
	{
		type: "input",
		content: "ann: can you check the build?",
		entry: { kind: "chat.mention", data: { author: "ann", text: "can you check the build?" } },
	},
	context,
);
// 放置为 { kind: "chat.mention", data: { author: "ann", ... }, model: [{ role: "user", content: "ann: can you check the build?" }] }
```

它的行为与任何其他输入相同：启动运行、steering、follow-up 或被拒绝，并得到回答。排队期间，其收件箱项携带该条目。按约定，以 `pi.` 开头的类型保留给 pi 核心（Durable 及基于它构建的 pi 应用）；请用你自己的前缀命名。

## 重置与交接 <a id="reset-and-handoff"></a>

`reset()` 启动新上下文。模型不再看到较早的条目，但它们仍保留在存储中：

```typescript
await root.reset(undefined, context);                                  // 从零开始
await root.reset("We were fixing the flaky login test. Continue.", context); // 从交接说明开始
```

忙碌时，重置会像写入一样排队。在工具回合期间放置时，当前运行会结束：其输入以原因 `reset` 落定为 `unanswered`，排队的输入在新上下文中运行。

工具可以返回 `control: { handoff: "..." }`，以相同文本写入同样的重置，但运行会继续：下一次模型请求在新上下文中开始，提交项以最终答案落定。排队的写入和 steering 落在交接文本之后，follow-up 等待运行结束，而排队的 `reset()` 仍会结束运行。当该回合的每个调用还返回 `terminate: true` 时，运行会在交接之后结束。

## 压缩 <a id="compaction"></a>

压缩缩减模型看到的内容：它摘要较早的条目，并追加一个 `pi.compaction` 条目，该条目保存摘要，并标明它保留的第一个条目。较早的条目仍保留在存储中。

```typescript
const id = await root.compact("Keep the failing test names", context); // 手动，带可选指令
const { outcome } = (await harness.waitForTask(id, context)).state;
if (outcome.status === "completed" && outcome.result.submissionId !== undefined) {
	const placed = await (await harness.submission(outcome.result.submissionId, context))!.wait(context);
	console.log(placed.status); // "done"，或原因 "stale" 的 "unanswered"
}
```

摘要生成期间，对话继续工作。对话空闲时摘要立即放置，否则在下一个回合边界放置。Esc（`abort()`）会取消手动压缩。

生成过程也会自行压缩，由[设置](#settings)控制：

```typescript
settings: {
	compaction: {
		enabled: true, // 自动压缩；手动 compact() 始终有效
		reserveTokens: 16384, // 超过 contextWindow - reserveTokens 时，下一次请求等待压缩
		keepRecentTokens: 20000, // 大致保留多少近期上下文为原文
		backgroundTokens: 32768, // 低于该值这么多时，在后台启动压缩；0 禁用
		modelOverrides: {
			// 精确的 "provider/modelId"；此处设置的每个字段会替换该模型的上述值
			"local/small-32k": { reserveTokens: 4096, keepRecentTokens: 8000, backgroundTokens: 4096 },
		},
	},
}
```

固定的词元数很少能同时适合 32k 和 1M 的上下文窗口；`modelOverrides` 让一个 harness 同时服务两者。压缩在阈值检查时、上下文溢出后，以及压缩选择要摘要的内容时，由对话的当前模型选择条目。

一个对话可以拥有自己的压缩设置，形状相同，像 `maxTurns` 一样存储在其智能体中：

```typescript
await root.configure({ compaction: { enabled: false } }, context); // 此对话在任何模型上都不自动压缩
await research.configure(
	{ compaction: { keepRecentTokens: 60000, modelOverrides: { "local/small-32k": { keepRecentTokens: 12000 } } } },
	context,
);
await root.configure({ compaction: null }, context); // 回到设置中的值
```

每个字段来自第一个设置它的层：对话的 `modelOverrides` 条目、设置的 `modelOverrides` 条目、对话自己的字段，然后是设置。因此模型特定的值优先于通用值，在相同层级上对话优先于 harness：上例中，`research` 在没有覆盖的模型上保留 60000 个词元，在 `local/small-32k` 上保留 12000 个；如果没有自己的条目，它在后者上会得到设置中的 8000。例外是对话上的 `enabled: false`，它也优先于设置的模型覆盖。变更会整体替换存储的设置；对于不是大于等于 0 的整数的词元数，`configure()` 会抛出 `RangeError`。子对话和分叉会像智能体的其余配置一样继承它。

当提供方因上下文过长而拒绝请求时，生成会压缩并重试一次。若摘要的截断位置早于当前上下文的起点，它在放置时会落定为 `stale`，因此当多个摘要同时进行时，最靠后的截断生效。摘要开销计入 `pi.usage`。`CompactionTask` 上的 `beforeCompact` 钩子可以拒绝或提供自己的摘要。

当生成在阻塞阈值处等待的压缩失败时，生成也会失败且不发出请求：其输入以 `unanswered`、`model_error` 落定，详情为 `Compaction failed: <error>`。若压缩发现没有可压缩内容或被拒绝，请求会继续进行。

正在运行的压缩列在 `docs["pi.live"].compactions` 中，包含其 `trigger`（`manual`、`threshold` 或 `overflow`）、尝试次数和重试退避。最新的失败保留在 `docs["pi.live"].compactionFailure`（任务、触发器、错误）中，直到某次压缩生成摘要。

## 钩子 <a id="hooks"></a>

钩子让扩展在选择了它们的对话中观察或调整内置任务：

```typescript
import { GenerationTask, hook, ToolTask } from "@earendil-works/pi-durable";

const Guard = defineExtension({
	name: "guard",
	hooks: [
		hook(ToolTask, { beforeTool: (call) => (call.name === "bash" ? { block: "bash is disabled here" } : undefined) }),
		hook(GenerationTask, { onYield: (answer) => (needsMoreWork(answer) ? { kind: "continue", continue: "Keep going." } : undefined) }),
	],
});
```

- **生成：** `beforeRequest`（替换一次请求的消息）、`beforeProviderRequest`（替换一次请求的提供方请求体，例如设置提供方特有的字段）、`afterResponse`、`onYield`（用另一条用户消息继续运行，或由任务决定答案是否成立）、`afterTools`（在一轮工具完成后运行；可返回要在回合结束前运行的任务）、`afterRun`（在运行结束前运行的任务），以及 `onRunEnd`（观察每次运行的结束，见[下文](#seeing-every-run-end)）。任务用 `hookTask()` 构建（见下文）。
- **工具：** `beforeTool`（阻止、重写参数，或让调用等待，见下文）和 `afterTool`（替换结果）。`afterTool` 会看到工具任务写入的每个结果，包括 Harness 自己写入的错误结果（不可用、无效、被阻止、中断、达到重启上限、已中止），并通过其诊断代码区分；超过 `settings.restartLimit` 后它不再运行。中止时它在中止处理器内部运行，因此慢钩子会延迟 `abort()`。

要将钩子限制在某些对话，仅在那里选择其扩展，例如使用 `configure({ extensions: { add: [Guard] } })`。

钩子读取已提交文档（`api.snapshot()`）和对话的原始历史（`api.entry()`、`api.entries()`），压缩从不改变这些历史。

### 工具运行前的门禁 <a id="gates-before-a-tool-runs"></a>

`beforeTool` 钩子可以返回 `{ sleep: { signals?, until? } }`，在调用运行前将其挂起，例如等待某人批准。每次唤醒都会从头再次运行调用的检查，包括每个 `beforeTool` 钩子，因此门禁使用 `api.readSignal()` 读取其键，并通过、阻止，或在一个新键上再次休眠：

```typescript
const Approval = defineSignal({ name: "approvals.decision", version: 1, schema: obj({ allow: bool() }) });
const DAY = 24 * 60 * 60 * 1000;

const Approvals = defineExtension({
	name: "approvals",
	hooks: [
		hook(ToolTask, {
			beforeTool: async (call, api, context) => {
				if (call.name !== "bash" || !isRisky(call.arguments)) return undefined;
				const key = digest(call.arguments); // other arguments, another question
				const state = await api.readSignal(Approval, key, context);
				// 每个问题一个截止时间：后续检查复用通过 memo 记录的那个。
				const until = await api.memo(`approvals.until.${key}`, api.now() + DAY, context);
				if (state === undefined) return { sleep: { signals: [Approval.key(key)], until } };
				if (state.kind === "expired") return { block: "No approval within a day" };
				return state.value.allow ? undefined : { block: "Not approved" };
			},
		}),
	],
});
```

- 第一个 `block` 或 `sleep` 停止链。只有当整次检查结束时两者都没有出现，调用才会执行；此后，`beforeTool` 不会再次为它运行。
- 期间调用的槽位为 `sleeping`；展示问题的任何东西使用 `harness.signal()` 和槽位对应的任务 ID 投递回答。
- 安装或移除扩展，以及重新打开 Harness，都会唤醒挂起的门禁，因此当前安装的门禁会作出决定。像上例一样用 memo 记录截止时间，并保持门禁的副作用幂等：它在每次唤醒时都会再次运行。
- 批准绑定到它看到的参数；之后重写参数的钩子可能以无人批准的参数运行调用。请相应安排此类扩展的顺序。
- 违反规则的休眠（既没有 `until` 也没有信号，或键已用于等待）会以 `invalid_park` 错误结果结束调用。

### 运行结束后的工作 <a id="work-at-the-end-of-a-run"></a>

`afterRun` 钩子在运行给出答案后启动持久工作，无需工具调用：例如在编辑文件的运行之后运行项目测试。它返回用 `hookTask()` 构建的任务，生成过程将其作为子任务创建，并在运行结束前等待它们：

```typescript
import { defineExtension, GenerationTask, hook, hookTask, ToolResultEntry } from "@earendil-works/pi-durable";

const TestsAfterEdits = defineExtension({
	name: "tests-after-edits",
	tasks: [RunTests], // 你自己的任务，defineTask()：运行测试，然后提交结果
	hooks: [
		hook(GenerationTask, {
			afterRun: async (run, api, context) => {
				// 运行自己的条目，也包括被压缩摘要的条目。
				const range = { minEntryId: run.first, maxEntryId: run.last, order: "ascending" } as const;
				const { items } = await api.entries(range, 1000, undefined, context); // 更长的运行通过 `next` 分页
				const edited = items.some((entry) => {
					const message = entry.model?.[0];
					return ToolResultEntry.is(entry) && message?.role === "toolResult" && message.toolName === "edit";
				});
				return edited ? { tasks: [hookTask(RunTests, { command: "npm test" })] } : undefined;
			},
		}),
	],
});
```

- **何时：** 在最终答案或 `terminate` 回合之后，不在 `onYield` 继续让运行进行时，绝不在失败或中止之后。
- **答案优先：** 在询问钩子之前，答案已提交且运行的输入已落定为 `done`，因此 `Submission.wait()` 在答案处解析。
- **完成前保持忙碌：** `pi.live.run` 仍然存在，`run.afterRun` 列出这些任务，因此对话处于忙碌状态，`waitForIdle()` 包含它们；Stop 会中止它们；崩溃会恢复它们。若在它们存在之前崩溃，会再次询问钩子，一旦它们存在就绝不会询问两次。
- **期间的输入：** steering 和 follow-up 会排队，并在任务完成后启动下一次运行；`whenBusy: "reject"` 和 continue 会抛出 `ConversationBusy`。
- **给模型的结果：** 任务在其提交前获得所在对话的句柄：`const handle = (await runtime.conversation(runtime.conversationId, context))!`，并在提交自己的表写入之前，在其中通过 `handle.admit(tx, draft)` 接纳写入或 follow-up（例如“测试失败：...”）。两者都在运行结束时放置：写入在任何排队用户输入之前，follow-up 按队列顺序与其他内容一起。follow-up 会启动修复运行，它会在新的回合预算下再次询问 `afterRun`，因此请在扩展中限制此类循环。
- **损坏的请求**（未安装或内置任务、非 JSON 输入、抛出异常的 `initial()`）会针对钩子的扩展通过 `onReport` 报告并跳过；运行仍会结束。

### 答案生效前及回合后的工作 <a id="work-before-an-answer-stands-and-after-a-round"></a>

`onYield` 和 `afterTools` 钩子以相同方式返回用 `hookTask()` 构建的任务，作为生成过程的子任务：

```typescript
const Reviewer = defineExtension({
	name: "reviewer",
	tasks: [Review, AskToGoOn], // 你自己的任务
	hooks: [
		hook(GenerationTask, {
			// Review 以 YieldDecision 完成：{ continue: "Explain your reasoning." } 会让智能体继续工作。
			onYield: async () => ({ tasks: [hookTask(Review, null)] }),
			// AskToGoOn 以 AfterToolsDecision 完成：{ terminate: true } 在本回合后结束运行。
			afterTools: async () => ({ tasks: [hookTask(AskToGoOn, null)] }),
		}),
	],
});
```

- **`onYield` 任务决定答案是否成立。** 答案已在对话记录中，但运行的输入仍保持开放，因此 `Submission.wait()` 和每个调用方只会看到任务允许成立的答案。任务从 `docs["pi.live"].run.yield.answer` 读取答案条目。按创建顺序，第一个以携带有效用户输入的 `{ continue }` 完成的任务会让智能体在同一运行中继续工作，除非期间有用户消息或重置排队；无效的会传给下一个任务。用于审查；对于已经成立的答案要做的后续工作（例如投递），请使用 `afterRun`。
- **`afterTools` 任务在回合结束前运行。** 以 `{ terminate: true }` 完成的任务会结束运行，如同调用都要求终止的回合；希望智能体改变方向的任务在其终止提交中提交一个 steering。除 `null` 或 `AfterToolsDecision` 之外的任何结果都会被报告并忽略。
- **挂起：** 这些任务可以在信号上休眠，例如等待某人的回答，因此 Session 等待时不占用进程。

### 观察每次运行的结束 <a id="seeing-every-run-end"></a>

`onRunEnd` 钩子观察每次运行的结束，无论它如何结束：给出答案、由 `terminate` 回合结束、以任何 `runFailure` 原因失败、中止或重置。它适用于宿主按运行保存在内存中的状态，例如状态行或应在运行结束时停止的定时器：

```typescript
const Status = defineExtension({
	name: "status",
	hooks: [
		hook(GenerationTask, {
			onRunEnd: (end, api) => {
				// end.kind："answered"（reason 为 "answer" 或 "terminate"，`answer`，当其答案后任务被停止时为 `cut`）
				// 或 "unanswered"（reason 和 detail 与 `pi.live.runFailure` 中相同）
				statusLine.set(api.conversationId, end.kind === "answered" ? "done" : `stopped: ${end.reason}`);
			},
		}),
	],
});
```

- **在结束提交之后仅一次：** 只有结束运行的提交会报告它。钩子在该提交发布后一个微任务被调用，在解析该提交的等待继续之前，也在对话的下一次运行询问任何钩子之前，因此一次运行的结束总在下一次运行的开始之前，即使下一次运行在同一次提交中开始也是如此。当 `afterRun` 保持运行未结束时，`Submission.wait()` 已在答案处解析，早于运行的结束。
- **它得到什么：** `end.taskId`（结束它的生成任务，每次结束唯一），以及 `end.first` 和 `end.last`，它们界定 `api.entries({ minEntryId: first, maxEntryId: last })` 的运行历史。`api` 只读取已提交状态；钩子没有任务、没有 memo，也不能改变任何内容。
- **从不等待：** 慢钩子不会延迟任何东西，其上下文在 Harness 关闭时中止。抛出异常或被拒绝会针对钩子的扩展通过 `onReport` 报告，但该中止之后的拒绝除外。
- **不用于继续：** `onYield` 继续、工具回合后的下一次请求以及交接都属于同一次运行；空闲时的重置或写入不会结束任何运行。
- **不重投递：** 提交结束的进程调用钩子，否则无人调用：结束之后立即崩溃会丢失该调用，重新打开的 Harness 绝不会补调。被崩溃或关闭截断的运行会在下一个进程中结束，届时调用钩子。不能丢失的工作应放入任务（`afterRun`），而 `pi.live.runFailure` 保留最新运行失败的原因。

## 更多对话与分叉 <a id="more-conversations-and-forks"></a>

```typescript
const other = await harness.createConversation({ ownership: { kind: "ownerless" } }, context);
const fork = await root.fork(entryId, { ownership: { kind: "ownerless" } }, context);
```

分叉可以看到其父对话截止到 `entryId` 的条目，并独立继续。它保留父对话在该条目时的智能体，但会收到新的提供方会话身份。两者都接受 `agent` 和 `init`，并在创建提交中应用。

## 中止与子智能体 <a id="abort-and-subagents"></a>

`await root.abort(context)` 停止对话：排队的输入被撤回（排队的写入保留，使用 `onAbort: "keep"` 提交的输入也保留），当前工作的每个任务被中止，调用在对话空闲后解析，并带回它撤回的输入（`ConversationAbortResult`，`{ withdrawn }`，每项是各自的 `pi.inbox` 项及其对话）。它们在标记运行的提交中决定，因此宿主可以将每个输入交还给发送方，而不会漏掉在准备中止期间到达的输入。

对话可以**由任务拥有**。子智能体工具在 `api.commit()` 内以 `ownership: { kind: "task", taskId: api.taskId }` 创建其子对话，然后通过 `api.conversation(id)` 驱动它：

```typescript
const Subagent: Extension = defineExtension({
	name: "subagent",
	tools: [
		defineTool({
			name: "subagent",
			description: "Delegate a self-contained task to a subagent and get its answer back.",
			parameters: obj({ task: str() }),
			replay: "safe", // 崩溃后重跑会找到同一个子对话和提交项
			execute: async (args, api, context) => {
				const child = await api.commit(async (tx) => {
					// 所有权索引记住子对话，因此重跑会复用它。
					const existing = (await tx.scanConversations({ ownerTaskId: api.taskId }, 1)).items[0];
					if (existing !== undefined) return existing.id;
					// 初始化为本对话的智能体副本：模型、扩展、工具、cwd。
					const created = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
					// 更便宜的模型，且没有自己的子智能体。
					await configure(tx, created.id, { model: haiku, extensions: { remove: [Subagent] } });
					return created.id;
				}, context);
				await api.details({ conversationId: child }, context); // 让 UI 可以附加到子对话
				const request = { type: "input", content: args.task, requestId: `subagent:${api.taskId}` } as const;
				const settled = await (await (await api.conversation(child, context))!.submit(request, context)).wait(context);
				return { output: [{ type: "text", text: settled.status }] };
			},
		}),
	],
});
```

被拥有的工作属于其所有者：

- 中止调用会中止子对话。调用失败也会如此：`execute()` 抛出异常，或崩溃中断了不可安全重放的调用。
- 只有当子对话空闲时，父对话才空闲。
- 用 `{ background: true }` 创建的任务是一个边界：它拥有的工作在父对话中止后仍然存活，也不会保持父对话忙碌。`root.abort(context, { background: true })` 也会中止它。

示例以产品代码形式展示了这两种模式：

- [`21-subagent-foreground.ts`](test/examples/21-subagent-foreground.ts)：上面的工具，返回子对话的答案。UI 通过调用的 `details` 找到子对话，并在调用下缩进打印子对话的事件。
- [`22-subagent-background.ts`](test/examples/22-subagent-background.ts)：持久的子智能体，位于一个 `subagent` 工具之后，支持创建、发消息（steer 或 follow-up）、等待、停止和列出它们。每个子对话由一个后台锚点任务拥有，因此父对话的 Esc 和空闲等待永远触及不到它。每条消息由一个后台报告任务投递，该任务在答案到达后将其作为 follow-up 输入发回父对话；request ID 防止重启导致消息或报告发送两次。

## 子任务 <a id="child-tasks"></a>

任务可以使用 `ownership: { kind: "task", taskId }` 创建子任务并拥有它们，并通过提交 `waiting` 状态等待它们：

```typescript
pay: async (task, runtime, context) => {
	await runtime.commit(async (tx) => {
		const payments = [];
		for (const card of task.input.cards) {
			payments.push(await tx.createTask(Payment, { card }, { ownership: { kind: "task", taskId: task.id } }));
		}
		// 所有支付完成后在 `decide` 中恢复；第一个失败会中止其余的。
		return { status: "waiting", checkpoint: { phase: "decide", payments }, on: payments, policy: "failFast" };
	}, context);
},
decide: async (task, runtime, context) => {
	const outcomes = await runtime.outcomes(task.state.checkpoint.payments, context);
	// ...提交结账自身的结果
},
```

- **等待：** 任务等待时不运行任何代码。使用 `allSettled` 时，它在 `on` 中每个任务完成后恢复；使用 `failFast` 时，第一个失败的子任务还会中止其他任务；使用 `any` 时，一个任务完成后即恢复，`task.state.wake`（`{ reason: "tasks", ended }`）列出已结束的任务。`on` 也可以命名其他任务，配合 `allSettled` 或 `any`。
- **完成：** 任务在拥有的工作仍在运行时处于 `completing`：其结果已决定，但只有当该工作完成后才会变为终态且 `waitForTask()` 返回。失败或中止的结果会先中止该工作。
- **中止：** 中止自底向上运行。中止任务会先中止它拥有的工作，其自身的 abort 处理器只有在这些工作完成后才启动，因此每个任务撤销自己的影响。

[`23-child-tasks.ts`](test/examples/23-child-tasks.ts) 运行一个包含四次支付的结账：被拒绝的卡、取消的结账，以及支付运行期间的重启。

## 任务图 <a id="task-graph"></a>

`harness.watchTaskGraph(context)` 将 Session 的所有活动任务作为单个值监视，用于任务面板或调试，类似对话的 `watch()`。每个节点包含其所有者边（`owner` 任务；若任务归对话所有则为无）、其状态、是否为 `background` 或被标记中止，以及它拥有的对话。

```typescript
const graph = await harness.watchTaskGraph(context);
graph.start(async (call) => {
	if (call.kind !== "value") return;
	for (const node of Object.values(call.value.tasks)) {
		const status = node.state.status === "waiting" ? `waiting on ${node.state.on.join(", ")}` : node.state.status;
		console.log(`${node.id} ${node.kind} ${status}`, node.owner ?? `conversation ${node.conversationId}`);
	}
});
```

任务在创建它的提交中出现，在使其进入终态的提交中离开。状态是已提交的状态：`pending`、`running`、`waiting`（含 `on` 和 `policy`）、`sleeping`（设置时含 `until` 及其等待的 `signals` 键）和 `completing`（附带所保留结果的状态）。重启后，曾经 `running` 的任务在再次运行前显示为 `pending`。待处理任务是否因定义缺失而被阻止不属于任务图；`harness.inspect()` 会报告这一点。任务图只列出活动任务：一旦子智能体的所有者任务进入终态，其对话中后续的任务就是顶层节点，对话的 `ConversationRecord.owner`（也在其视图的 `conversation` 中）将其链接到父级。[`23-child-tasks.ts`](test/examples/23-child-tasks.ts) 在支付运行期间打印结账的树。

## 你自己的状态 <a id="your-own-state"></a>

文档是与条目一起提交的类型化 JSON 对象。定义一个文档，并在提交中编辑它：

```typescript
import { defineDoc } from "@earendil-works/pi-durable";

const Todos = defineDoc<{ items: string[] }>({
	kind: "app.todos",
	version: 1,
	scope: "conversation",
	history: "latest", // 或 "rewindable"，以使用 snapshotAsOf() 读取旧值
	fork: "initial", // 分叉开始时使用的内容："initial"、"current" 或 "asOf"
	initial: () => ({ items: [] }),
	checkpointWhen: () => false, // 必需：true 会把此变更存储为完整基线，限制重放范围
});

await root.commit(async (tx) => {
	(await tx.doc(Todos, root.id)).items.push("write docs");
}, context);
console.log(await harness.snapshot(Todos, root.id, context));
```

变更丢失代价很小的提交（例如你自己的流式进度）可以立即显示，稍后再存储：

```typescript
await root.commit(
	async (tx) => {
		(await tx.doc(Todos, root.id)).items.push("draft"); // 像 Todos 这样的文档：latest，fork "initial"
	},
	context,
	{ persistence: { kind: "deferred", withinMs: 1_000 } }, // 没有 withinMs：settings.progress.persistWithinMs
);
```

监视和视图会立即看到它。存储会在下一次读取或写入该文档的提交时、文档离开内存之前、关闭时，以及最迟约 `withinMs` 之后获得它；`observeCommits()` 届时会看到它，且内容正是实际存储的内容（提交退休的文档只显示其退休）。崩溃会丢失尚未存储的内容，因此不要在这样的值上派生任何持久内容，除非位于读取它的提交内。只有仅变更现有文档（`history: "latest"` 且 `fork: "initial"`）而不含其他内容的提交才会延迟；提交中的其他内容（例如条目、新文档或任务状态）会使其立即存储。

`harness.watchDoc()` 像上面的视图一样观察单个文档。文档监视跟随其地址：退休是一次带 `retired: true` 的调用，携带监视收到的最后一个值（在退休提交中自身所做的变更不显示），且不带 ops，之后在该地址创建的文档会在同一个监视上以 `[["r", value]]` 到达。任务文档的监视随其任务以 `ended` 结束：在结束任务的提交的退休调用返回之后，或在该调用从未投递（监视从未启动）时于 Harness 关闭时结束；其观察者在退休后立即收到 `end({ kind: "ended" })`。`HarnessOptions.conversationCreated(tx, conversation)` 会在每个创建或分叉对话的提交中运行，包括工具的原始 `tx.createConversation()`，因此每个对话都会获得你的文档；`createConversation()`、`fork()` 和 `root()` 中的 `init` 在同一次提交中写入按调用提供的数据。扩展的工具、节和钩子通过 `api` 或 `input.read` 读取自己的文档，并将不存在的文档视为其默认值（[`10-extension-state.ts`](test/examples/10-extension-state.ts)）。

## 用量与成本 <a id="usage-and-cost"></a>

每个对话在 `docs["pi.usage"]` 中保留词元与成本汇总：模型响应按 `provider/model` 统计，报告用量的工具结果按工具名称统计。失败和中止的尝试也计入。整个 Session 的用量：

```typescript
const usage = await harness.usage(context); // { models: { "openai/gpt-6-sol": Usage }, tools: {...} }
```

宿主可通过在自己的提交中调用 `recordUsage(tx, conversationId, bucket, key, usage)` 添加不是条目的开销，例如它自己发送的提示词缓存刷新：相同的汇总，相同的键。

```typescript
await harness.commit((tx) => recordUsage(tx, conversationId, "models", `${provider}/${model}`, usage), context);
```

## 存储 <a id="storage"></a>

| 后端 | 导入 | 说明 |
|---|---|---|
| Memory | 包根导出的 `MemoryStorage` | 不持久化任何内容。 |
| IndexedDB | `@earendil-works/pi-durable/storage/indexeddb` 的 `IndexedDbStorage.open(name)` | 单个 IndexedDB 数据库中的仅浏览器存储。 |
| SQLite | `@earendil-works/pi-durable/storage/sqlite/node` 的 `openNodeSqliteStorage(file)` | 单个数据库文件。WAL 模式加 `synchronous = NORMAL`：提交能承受进程崩溃；最新提交可能在断电或宿主故障时丢失。 |
| JSONL | `@earendil-works/pi-durable/storage/jsonl/node` 的 `openNodeJsonlStorage(directory, context)` | 单个目录中的只追加文件。传入 `{ fsync: true }` 可在写入标记之前刷新提交写入的文件（以及提交创建目录时的目录），传入 `{ readOnly: true }` 可查看另一个进程正在写入的目录。同时将完整历史保留在内存中，因此内存随历史增长；长时间运行的智能体请使用 SQLite。 |
| Cloudflare Durable Object | `@earendil-works/pi-durable/storage/sqlite/cloudflare` 的 `openDurableObjectSqliteStorage(ctx.storage)` | 一个基于 SQLite 的 Durable Object 的 SQLite 存储；提交就是其存储事务。 |

在浏览器中，使用 `await IndexedDbStorage.open(name)` 打开 IndexedDB 存储。同一时间只能有一个所有者持有数据库；在其生命周期周围使用 [Web Lock](https://developer.mozilla.org/docs/Web/API/Web_Locks_API)，而不是在竞争的标签页或 worker 中打开它。持久保留很重要时，调用 `await navigator.storage.persist()`。

SQLite 存储在共享数据库时可以为表和索引设置命名空间：向 `SqliteStorage.open(database, options)`、`openNodeSqliteStorage(path, options)` 或 `openDurableObjectSqliteStorage(ctx.storage, options)` 传入 `{ prefix: "pi_" }`。存储会将带前缀的名称渲染进其 SQL，因此适配器无需支持。前缀必须是 SQLite 标识符，且不能以 `sqlite_` 开头；宿主可能保留更多前缀，例如 Durable Objects 中的 `_cf_`。更改前缀不会迁移现有数据。

通过 Cloudflare 适配器打开的多个 Pi 存储，如果使用相同的 storage 对象，会自动共享一个操作队列。要与宿主表共享数据库，请创建一个适配器并同时用于 Pi 和所有宿主查询；直接调用 storage 会绕过队列，并可能随 Pi 事务一起回滚：

```typescript
const database = new DurableObjectSqliteDatabase(ctx.storage);
const piStorage = await SqliteStorage.open(database, { prefix: "pi_" });
await database.exec("CREATE TABLE IF NOT EXISTS host_notes (text TEXT)");
await database.run("INSERT INTO host_notes (text) VALUES (?)", text);
```

同一时间只有一个进程写入存储；没有跨进程锁。打开 JSONL 存储也会写入：它会截断残缺的行和未确认的 sidecar 记录，并移除后续提交已不再需要的 sidecar 记录。因此，查看另一个进程正在写入的目录的查看器应以 `{ readOnly: true }` 打开：这种打开不写入任何内容，在内存中跳过相同的记录，保留打开时已提交的状态，其 `commit()` 会以 `JsonlStorageReadOnlyError` 拒绝。与提交竞争的只读打开会重试。可移植的 SQLite 和 JSONL 核心（`/storage/sqlite`、`/storage/jsonl`）不依赖 Node API，例如在 Bun 或 Cloudflare Durable Objects 中，只要提供异步的 `SqliteDatabase` 门面或来自 `@earendil-works/pi-durable/env` 的 `FileSystem`。

SQLite 适配器实现基于 promise 的 `exec`、`run`、`get`、`all`、`transaction` 和 `close`。`run`、`get` 和 `all` 接受 SQL 文本和位置绑定参数；适配器可以按 SQL 文本缓存预编译语句。事务回调接收事务句柄；事务中的所有工作都必须使用它，且该句柄在回调落定后过期。适配器必须将无关操作和其他事务排队，直到事务完成，因此在回调内直接调用 `database` 本身永远不会落定：

```typescript
await database.transaction(async (transaction) => {
	await transaction.exec("CREATE TABLE example (value TEXT)");
	await transaction.run("INSERT INTO example (value) VALUES (?)", "stored atomically");
});
```

自定义后端的 `commit(batches, receive, context)` 按顺序存储 `batches`，每个批次作为一次原子提交并拥有自己的 seq，依据先前批次留下的状态检查，并尽可能减少往返次数。它会在其自身检查拒绝的第一个批次处停止（全局 ID、文档动作、副本解析）：之前的批次保持存储，该批次及其后的不存。一旦它们持久化，它会按顺序同步地为每个已存储批次调用 `receive(index, seq)`，然后以 `{ stored, refused? }` 解析；对于未知结果（连接丢失、语句失败或 `COMMIT` 失败）则拒绝。`receive` 是持久化回执：Session 稍后逐个发布每个批次，因此内存和每个视图绝不会显示部分日志。`receive` 不调用任何 Storage 方法，也绝不抛出异常。自定义后端可以使用任何兼容 Vitest 或 Jest 的运行器运行共享一致性测试套件，该套件也会检查这一点：

```typescript
import { registerStorageConformance } from "@earendil-works/pi-durable/testing";
import { describe, expect, it } from "vitest";

registerStorageConformance({ describe, expect, it }, "My Storage", async (use) => {
	const storage = await openMyStorage();
	try {
		await use(storage);
	} finally {
		await closeMyStorage(storage);
	}
});
```

包根会加载 pi-schema，因为工具任务使用 pi-ai 的 `validateToolArguments()` 验证参数。

## 错误 <a id="errors"></a>

三条规则决定错误的影响：

1. **存储错误会结束 Harness。** 遇到它的调用以该错误拒绝。其后的所有内容及每个待处理等待都以 `SessionFailed` 拒绝（其 `cause` 是该错误）；监视以 `failed` 结束；运行中的任务收到中止信号；`onReport` 收到一次该错误。随后 Harness 自行关闭。不重试任何内容；自定义存储自行重试其瞬时失败。重新打开以恢复：提交是原子的，因此存储保持一致，使用相同 `requestId` 重新提交会找到已接纳的提交项。
2. **无效读取只会使该调用失败：** 对于错误的游标、未知对话或文档不保留的历史，存储读取会抛出 `StorageRequestError`。你取消的读取也只会使自身失败。该豁免只覆盖读取：来自 `commit()` 或 `mintId()` 的任何错误（包括 `StorageRequestError`）都会如规则 1 那样结束 Harness。
3. **你的代码只使自己的单元失败：** 抛出异常的任务阶段会使该任务故障，抛出异常的工具会得到错误结果，抛出异常的钩子会被报告并跳过（`beforeTool` 会阻止调用），抛出异常的提交回调会回滚该提交。抛出异常或返回被拒绝 promise 的监听器会被报告，其他监听器仍会运行。例外是 `snapshot()` 抛出异常的宿主 `RegistryReader`：没有它 Harness 无法调度，因此会像存储错误一样使 Harness 失败。

`harness.closed` 在 Harness 关闭后落定，无论是通过 `close()` 还是存储错误之后，因此宿主可以像下面这样在失败时重启：

```typescript
harness.closed.then((end) => {
	if (end.kind === "failed") reopen(end.error);
});
```

失败会让 Harness 自行关闭；`closed` 在该关闭完成后落定，即使存储无法干净地关闭。关闭会等待运行中的任务代码返回，因此忽略其中止信号的代码会延迟 `closed`。

## 示例 <a id="examples"></a>

可运行示例位于 [`test/examples`](test/examples)。在此包目录下用以下命令运行：

```bash
node --conditions=source --experimental-strip-types test/examples/13-chat.ts
```

| 示例 | 展示内容 |
|---|---|
| [13-chat](test/examples/13-chat.ts) | 一个问题和一个答案 |
| [15-real-model](test/examples/15-real-model.ts) | 从 OpenAI 流式输出答案 |
| [16-coding-tools](test/examples/16-coding-tools.ts) | 在 JSONL 存储上进行一次使用工具的回合 |
| [17-print](test/examples/17-print.ts) | 打印模式：提交提示词，打印答案 |
| [18-json](test/examples/18-json.ts) | JSON 模式：原始视图操作，或以 SQLite、JSONL 或内存为后端的每次变更追加条目和 `pi.live` |
| [19-inbox](test/examples/19-inbox.ts) | 忙碌时的 steering、follow-up、写入和撤回 |
| [20-late-join](test/examples/20-late-join.ts) | 运行中途附加视图：运行中工具的输出，然后是流式答案 |
| [21-subagent-foreground](test/examples/21-subagent-foreground.ts) | 由调用拥有的子对话的可安全重放子智能体工具，子对话的对话记录缩进显示在调用下 |
| [22-subagent-background](test/examples/22-subagent-background.ts) | 持久子智能体：创建、steer、停止、列出，答案回报，重启安全 |
| [23-child-tasks](test/examples/23-child-tasks.ts) | 拥有并等待四次支付的结账：failFast、中止、重启 |
| [24-compaction](test/examples/24-compaction.ts) | 长聊天在后台、手动以及上下文溢出后的压缩 |
| [25-coding-agent](test/examples/25-coding-agent.ts) | CodingTools、来自设置对象的实时设置、跟随对话目录的环境 |
| [26-plan-mode](test/examples/26-plan-mode.ts) | 带自己文档的只读计划模式扩展，用 `configure()` 切换 |
| [27-reviewer](test/examples/27-reviewer.ts) | 带自己模型、扩展、工具、目录和审查循环的审查对话 |
| [28-sandbox-per-conversation](test/examples/28-sandbox-per-conversation.ts) | 每个对话一个环境，从应用文档中查找 |
| [29-tool-override](test/examples/29-tool-override.ts) | 为某些对话提供同名 bash，以及装饰最终胜出 bash 的包装器 |
| [30-reload-and-restart](test/examples/30-reload-and-restart.ts) | 调用中途重载扩展，以及存储的选择在重启后保留 |
| [31-transcript](test/examples/31-transcript.ts) | 基于窗口视图的客户端对话记录：实时追加、带缺口的停顿、加载缺口和更早页，以及用 `from` 恢复 |
| [32-tests-after-edits](test/examples/32-tests-after-edits.ts) | 在每次编辑文件的运行后运行测试的 `afterRun` 钩子，测试失败时的修复运行，以及等待它们的输入 |
| [33-turn-limit-and-continue](test/examples/33-turn-limit-and-continue.ts) | 按对话的回合上限、`runFailure`，以及无需用户消息的继续 |
| [34-submit-in-commit](test/examples/34-submit-in-commit.ts) | 用 `admit(tx, draft)` 和 `whenIdle: "reject"` 在宿主自己的提交中接纳访客的 steering |
| [35-durable-on-the-store](test/examples/35-durable-on-the-store.ts) | Chord 宿主存储中基于 `StoreStorage` 的 Harness，位于 Chord 对象自己的表旁：一个提交队列、一个 ID 分配器、一次导出 |
| [36-durable-views](test/examples/36-durable-views.ts) | 使用 `self.follow` 跟随 Durable 视图的 Chord 对象：其帧和读取所跟随值的成员 |
| [37-harness-registry](test/examples/37-harness-registry.ts) | Chord 对象中的 Harness：通过 Chord 注册表贡献扩展，以及在一个 Harness 关闭时移到下一个的跟随者 |
| [38-signals](test/examples/38-signals.ts) | `defineSignal()`、每种 `harness.signal()` 结果，以及提前信号立即唤醒休眠 |
| [39-ask-a-person](test/examples/39-ask-a-person.ts) | 带截止时间休眠等待某人回答的任务：先得到回答，然后过期并拒绝迟到的回答；休眠期间的 `wake()` |
| [40-tool-waits-for-webhook](test/examples/40-tool-waits-for-webhook.ts) | 在其 webhook 信号上挂起的 CI 工具：挂起前崩溃（幂等 memo）和挂起期间 Stop（`cancel`） |
| [41-tool-polls](test/examples/41-tool-polls.ts) | 按时间挂起以退避轮询慢作业的工具 |
| [42-parallel-children](test/examples/42-parallel-children.ts) | `executeTool(..., { wait: false })` 和 `policy: "any"` 的挂起，跨唤醒按键收集结果 |
| [43-subagent-waits](test/examples/43-subagent-waits.ts) | 在 `SubmissionSettled`（`notify`）上挂起的子智能体工具，其子对话挂起等待某人 |
| [44-approval-gate](test/examples/44-approval-gate.ts) | 按参数索引的 `beforeTool` 审批门禁，带 memo 的截止时间、每次唤醒都会询问的第二道门禁、拒绝和过期 |
| [45-review-on-yield](test/examples/45-review-on-yield.ts) | `onYield` 审查任务，其 `{ continue }` 让智能体继续工作，以及排队用户消息胜过它 |
| [46-after-tools-terminate](test/examples/46-after-tools-terminate.ts) | `afterTools` 任务询问某人是否继续：一个 steering，然后是 `{ terminate: true }` |
| [47-fit-images](test/examples/47-fit-images.ts) | 在存储前将图像适配到模型限制：使用 `fitImage` 的附件照片，使用 `fit-images` 扩展的工具截图 |
| [48-run-ends](test/examples/48-run-ends.ts) | 观察每次运行结束的 `onRunEnd` 钩子：答案、模型错误、中止，以及第一次运行后排队 follow-up 的运行 |
| [00](test/examples/00-conversation.ts)–[12](test/examples/12-recovery.ts) | 底层各层：Session、文档、分叉、监视、Harness、智能体配置、重载、扩展状态、任务、恢复 |

调用 OpenAI 的示例需要 `OPENAI_API_KEY`；大多数其他示例使用 faux 提供方。

## 设计文档 <a id="design-documents"></a>

- [`docs/spec.md`](https://github.com/earendil-works/pi/blob/main/packages/durable/docs/spec.md)：规范性规范

基准测试：`npm run bench:storage`、`npm run bench:storage:memory`、`npm run bench:tool-output` 和 `npm run bench:nested-tools`。

## 许可证

MIT