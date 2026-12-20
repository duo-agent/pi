---
title: 等待世界：pi-durable 中的可挂起工作
cover: 等待 / 世界
kicker: 一本设计书 · 草稿，第五版 · pi-durable · 2026-11-09
subtitle: 一个任务、工具或门如何花数小时等待 webhook、一个人或它的子任务，期间什么也不运行，进程可以休眠
stats:
  - 0 | 新的任务状态
  - 1 | 新的投递操作 signal()
  - 0 | SQLite schema 更改
  - 4 | 停泊工作唤醒的原因：time、expired、signal、tasks
note: |
  待评审草稿，尚未构建。紧随同目录的 `spec.md`（引用为 §n），它记录所有者 2026-11-09 的决定、gpt-6-astra、gpt-6.1-sol 和 claude-opus-5-5 的评审，并扩展
  `packages/durable/docs/spec.md`（引用为 spec §n）。Schema 使用 `@earendil-works/pi-schema`。插件如何将钩子组合成策略（批准、配额、顺序）是宿主的设计，不是 Durable 的；最后一章说明这条界线在哪里。
colophon: 等待世界 · 第五版 · 2026-11-09 · 基于 suspendable/spec.md 和 pi-durable spec.md
---

# 开始之前 {.preface}

Ana 让团队的智能体修复一个不稳定的测试并验证它。智能体编辑文件并调用 `run_ci`，后者启动 CI 构建。构建需要二十分钟，并通过调用 webhook 报告结果。智能体运行在 Cloudflare Durable Object 中，或 p2 的每会话 worker 中：一个存在时消耗金钱或内存、随时可能被驱逐的进程。

Ana 团队想要的很简单。构建运行时，什么都不应运行：没有为二十分钟保持打开的进程，除了截止时间外没有警报。webhook 到达时，调用从离开处继续，模型得到结果。如果进程在此期间死亡，等待不会丢失，构建不会启动两次。

pi-durable 今天做不到。工具是一个内存函数，因此 `run_ci` 获取 webhook 的唯一方式是在该函数内 await 它。本书说明为什么失败，然后一次一个概念构建解决方案：信号、等待信号的 sleep、停泊的工具、等待子任务、等待子智能体，以及工具运行前的门。

## 需要知道的八件事

:::findings
1. **没有新任务状态。** `sleeping` 任务可以等待时间、信号或两者。`waiting` 任务可以在其任务中第一个完成时唤醒，而不是全部。
2. **信号是投递给活跃任务的有类型值。** `harness.signal(taskId, token, key, value)` 将其存储在任务上，对照令牌的 schema 检查；键的第一个值胜出。
3. **提前信号被保留。** 任务睡眠前到达的值被存储，sleep 立即唤醒。
4. **停泊代码被告知为什么唤醒。** 任务读取 `task.state.wake`，工具读取 `api.wake`：time、expired、信号或 tasks。
5. **工具通过返回而不是结果来停泊。** `execute()` 返回 `{ sleep }` 或 `{ wait }`；唤醒时它以 `api.wake` 和 `api.checkpoint` 再次运行。
6. **唤醒先提交 intent。** 被唤醒的工具调用在其代码运行前记录 wake，因此重放不安全的工具从不运行两次。
7. **门是睡眠的 `beforeTool` 钩子。** intent 之前的每次唤醒重跑整个调用阶段，因此每个门都被再次询问。
8. **中止立即结束停泊，** 宿主根据 `wake()` 而非任务图决定活性。
:::

## 全书使用的术语

**任务**是带每步**检查点**的持久状态机（spec §5.1）；**调用**是其代码在内存中的一次运行；**阶段**是一个命名步骤。任务在提交 `waiting`（直到其他任务结束）或 `sleeping`（直到时间或信号）且其调用结束时**停泊**。**信号**是从外部投递的 JSON 值，位于命名一次等待的**键**下；其**令牌**给出名称、版本和 schema。**唤醒**说明停泊工作为何再次运行。**Intent** 是在工具代码运行前记录工具调用的提交。**门**是可能停止或延迟调用的 `beforeTool` 钩子。**Memo** 是存储在活跃任务上的小型先写者胜出值。

# 为什么今天会失败 {#today lede="持久任务现在能等待什么，以及等待 webhook 的工具会发生什么。"}

今天持久任务可以以两种方式停泊。它可以等待其他任务，也可以睡到某个时间：

```ts
type TaskState<S, R> =
  | { readonly status: "pending"; readonly checkpoint: S }
  | { readonly status: "running"; readonly checkpoint: S }
  | { readonly status: "waiting"; readonly checkpoint: S; readonly on: readonly TaskId[]; readonly policy: "failFast" | "allSettled" }
  | { readonly status: "sleeping"; readonly checkpoint: S; readonly until: number }
  | { readonly status: "completing"; readonly outcome: TaskOutcome<R> }
  | { readonly status: "terminal"; readonly outcome: TaskOutcome<R> };
```

停泊任务不持有调用。其状态在记录中，调度器在任务结束或时间到达时从存储的检查点启动新调用。这就是等待廉价的原因：`harness.wake()` 报告 `{ active: false, at: until }`，Durable Object 将警报设为 `until` 并休眠。

两种状态都不适合 webhook：Session 内没有东西结束，也没有已知时间。而且工具根本无法停泊。其整个生命是一个函数：

```ts
type ToolRegistration<TParameters extends object = object, TDetails extends JsonValue = JsonValue> = Tool<TParameters> & {
  readonly replay?: "safe" | "unsafe";
  execute(args: ToolArgs<TParameters>, api: ToolExecutionApi<TDetails>, context: Context): Promise<ToolExecutionResult<TDetails>>;
};
```

因此 `run_ci` 必须在 `execute()` 内 await webhook：

```ts
import { obj, str } from "@earendil-works/pi-schema";

// The CI service's client, and a host helper that resolves when the webhook for a build arrives.
declare const ci: { trigger(input: { ref: string }, context: Context): Promise<{ id: string }> };
declare function webhookFor(buildId: string, context: Context): Promise<{ status: "passed" | "failed"; logUrl: string }>;

const runCi = defineTool({
  name: "run_ci",
  description: "Run CI on a git ref and report the result",
  parameters: obj({ ref: str() }),
  replay: "safe",
  async execute({ ref }, api, context) {
    const build = await ci.trigger({ ref }, context);
    const result = await webhookFor(build.id, context); // twenty minutes, in memory
    return { output: [{ type: "text", text: `CI ${result.status}: ${result.logUrl}` }], isError: result.status !== "passed" };
  },
});
```

:::sequence animate | 今天的 run_ci。调用在整个构建期间被持有；崩溃丢失等待。
actor tool "run_ci" "tool task, running"
actor harness "Harness" accent
actor ci "CI service" muted
tool -> ci: trigger(ref) -> build 7
note tool..ci: execute() awaits the webhook; wake().active = true; the object cannot hibernate
divider "the process is evicted after 8 minutes"
harness -> tool: recovery: replay-safe, execute() again
tool -> ci: trigger(ref) -> build 8, a second build
ci -> harness: webhook for build 7: nobody listens
:::

三件事出错。Session 保持活跃二十分钟，因此进程无法休眠。崩溃丢失等待：重放安全的工具启动第二个构建，重放不安全的向模型返回 `interrupted`。webhook 需要内存中的东西接收它，而这正是休眠进程没有的。

对外部世界的每种等待都是如此：工具运行前的批准、对人的问题、自身等待人的子智能体。每一个都是内存中的 promise。

# 信号 {#signals lede="投递给活跃任务的有类型值，无论何时到达都存储在其记录上。"}

缺失的一环是外部世界将值交给未运行任务的方式。该值是**信号**。信号有**令牌**来命名它、版本化它并给出 schema，就像文档种类：

```ts
function defineSignal<S extends object>(definition: {
  readonly name: string; // unique like a task kind; no "/"
  readonly version: number;
  readonly schema: S; // a pi-schema schema of a JSON value (no bigint(), no bytes()); the value type is Static<S>
  readonly migrate?: (value: JsonValue, fromVersion: number) => Static<S>;
}): SignalToken<Static<S>>;

interface SignalToken<T> {
  readonly name: string;
  readonly version: number;
  /** The key of one wait, as JSON: { signal: this name, key }. */
  key(key: string): SignalKey<T>;
}

type SignalKey<T> = { readonly signal: string; readonly key: string; readonly "~value"?: T };
```

```ts
import { obj, oneOf, str } from "@earendil-works/pi-schema";

const CiResult = defineSignal({
  name: "app.ci-result",
  version: 1,
  schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }),
});
// CiResult: SignalToken<{ status: "passed" | "failed"; logUrl: string }>

CiResult.key("done"); // { signal: "app.ci-result", key: "done" }: one wait, "the CI result for this call"
```

## 投递

```ts
type SignalResult = "delivered" | "duplicate" | "invalid" | "closed" | "not_found";

interface Harness {
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T, context: Context): Promise<SignalResult>;
}
interface Tx {
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T): Promise<SignalResult>;
}
```

`signal()` 是 Session 线上的一个提交。它按顺序检查：

| 检查 | 结果 |
|---|---|
| 没有该任务 | `not_found` |
| 任务为终端、持有其结果，或被标记中止 | `closed` |
| 值不匹配令牌 schema | `invalid` |
| 键已持有值 | `duplicate`；保留第一个值 |
| 键已过期（第 IV 章） | `closed` |
| 其他 | 存储：`delivered` |

`Harness.signal()` 供宿主使用：webhook 路由、UI 按钮。`tx.signal()` 让一个任务在自己的提交内投递给另一个任务。两者都不检查调用者；宿主认证发送者。

## 提前信号被保留

只要任务活跃，无论其状态如何，值都存储在任务上。这在破坏大多数设计的情况中很重要：webhook 可能在任务停泊前到达。

:::sequence animate | 提前的 webhook。工具仍在运行时值被存储；其 sleep 立即唤醒。
actor tool "run_ci" "tool task, running"
actor harness "Harness" "the line" accent
actor ci "CI service" muted
tool -> ci: trigger build for task 41
ci -> harness: signal(41, CiResult, "done", { passed })
harness => harness: commit: value stored (task still running)
tool -> harness: return { sleep: { signals: [CiResult.key("done")] } }
harness => harness: commit: sleeping on "done"
harness -> tool: the key holds a value: wake at once
:::

存储位置：任务的 memos，在 Harness 保留的前缀下（`pi.signal.app.ci-result/done`）。Memos 已经恰好存活所需时长（spec §5.2）：通过检查点、重启、交接和迁移，任务结束时消失。代码从不直接读取该 memo。

## 大小

没有大小限制，每个任务的键也没有限制。规则是：大内容不进入任务记录，因为调度器在内存中保留活跃记录并在每次写入时重写它们。携带整个日志的 webhook 携带 CI 运行的 ID，任务通过它获取日志。

# 在信号上睡眠 {#sleep lede="等待时间、信号或两者的 sleep，以及被唤醒阶段读取什么。"}

信号存储在任务上后，sleep 可以等待它们。`sleeping` 状态增加键列表，`until` 变为可选：

```ts
type TaskState<S, R> =
  | { readonly status: "pending"; readonly checkpoint: S; readonly wake?: WakeReason }
  | { readonly status: "running"; readonly checkpoint: S; readonly wake?: WakeReason }
  | { readonly status: "waiting"; readonly checkpoint: S; readonly on: readonly TaskId[]; readonly policy: "failFast" | "allSettled" | "any" }
  | { readonly status: "sleeping"; readonly checkpoint: S; readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] }
  | { readonly status: "completing"; readonly outcome: TaskOutcome<R> }
  | { readonly status: "terminal"; readonly outcome: TaskOutcome<R> };
```

sleep 需要 `until`、非空 `signals` 或两者。两者都有时，以先到者结束。

## 为什么唤醒

被唤醒阶段需要知道是信号到达还是截止时间已过。唤醒任务的保留提交将其写入运行状态：

```ts
type WakeReason =
  | { readonly reason: "time" } // until reached, no signals listed
  | { readonly reason: "expired" } // until reached before any listed signal
  | { readonly reason: "signal"; readonly signal: string; readonly key: string } // the key whose value woke it
  | { readonly reason: "tasks"; readonly ended: readonly TaskId[] }; // chapter VI
```

wake 保留在任务上直到它提交不同检查点、停泊或结束。重启、关闭或交接将任务放回 `pending` 并带其 wake，因此崩溃后再次运行的阶段读取相同的 wake。

wake 命名键，而不是其值。值用一个方法读取，由令牌类型化并在需要时从旧版本迁移。它读取调度器保存在内存中的活跃任务记录，因此不消耗存储访问：

```ts
type SignalState<T> = { readonly value: T } | { readonly expired: true };

interface TaskRuntime {
  /** The key's state: its value, expired at the deadline, or undefined while nothing came. */
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
}
```

```ts
import { obj, str } from "@earendil-works/pi-schema";

const HOUR = 60 * 60 * 1000;
const Answer = defineSignal({ name: "app.answer", version: 1, schema: obj({ text: str() }) });

const AskPerson = defineTask<{ question: string }, { phase: "ask" } | { phase: "answered" }, { text?: string }>({
  name: "app.ask-person",
  version: 1,
  initial: () => ({ phase: "ask" }),
  phases: {
    ask: (_task, runtime, context) =>
      runtime.commit(
        () => ({ status: "sleeping", signals: [Answer.key("answer")], until: runtime.now() + 4 * HOUR, checkpoint: { phase: "answered" } }),
        context,
      ),
    answered: async (_task, runtime, context) => {
      const state = await runtime.readSignal(Answer, "answer", context); // { value: { text } } when answered, { expired } after four hours
      const text = state !== undefined && "value" in state ? state.value.text : undefined;
      return runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: { text } } }), context);
    },
  },
  abort: (_task, runtime, context) => runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});
```

睡眠的阶段提交状态并结束；它不返回任何东西。检查点命名唤醒时运行的阶段，`answered`。显示问题的 UI 保留自己的记录，并用回复调用 `harness.signal(taskId, Answer, "answer", { text })`。

# 截止时间与键 {#deadlines lede="信号和截止时间同时到达时谁胜出，以及为什么一个键服务一次等待。"}

## 截止时间竞争

假设截止时间已过，调度器以 `expired` 唤醒任务，一秒后信号到达。如果该信号得到 `delivered`，其发送者会认为它被接受，而任务报告超时。因此为截止时间唤醒任务的提交将每个没有值的列出键标记为过期，之后的投递得到 `closed`。`signal()` 本身在对该键的 sleep 的截止时间已过后就关闭键，甚至在调度器唤醒任务之前（例如 Durable Object 睡过其警报时）。

| 到达 | 结果 | 任务以什么唤醒 |
|---|---|---|
| 截止时间之前 | `delivered` | `signal` |
| 截止时间之后 | `closed` | `expired` |
| 已投递值的第二份副本 | `duplicate` | （不变） |

## 一个键服务一次等待

值保持可读直到任务结束。如果阶段再次睡在刚唤醒它的键上，它会立即唤醒，再次，永远；每次唤醒都算进度，因此重启上限永远无法阻止它。所以在键上唤醒任务的保留将该键标记为**已消费**，在已消费或已过期键上的 sleep 被拒绝：对任务提交抛出异常，工具调用以 `invalid_park` 错误结束。在任何 wake 使用之前提前到达的键值不是已消费，sleep 立即唤醒。对同一种信号的第二次等待使用新键：

```ts
CiResult.key("ci-1"); // the first build of this call
CiResult.key("ci-2"); // a second build in the same call
```

在多个键上睡眠时，按列出顺序在第一个持有值的键上唤醒。其他键保持开放：之后投递给它们值保留给之后的 sleep。

## 不等待地读取

`readSignal()` 不依赖唤醒：无论什么唤醒了任务或没有，它都读取键。`HookApi` 和 `ToolExecutionApi` 获得相同方法，因此钩子和工具可以读取键而不睡在它上面。门（第 VIII 章）正需要这个：在另一个门的唤醒后再次询问的门仍能找到自己的答案。

## 停泊工作何时计为活跃

`harness.wake()` 为 `active` 增加两种情况：符合条件的睡眠任务（列出的键持有未使用的值，或其 `until` 已过），以及带终端成员的 `"any"` 等待任务。`at` 仍是最早的 `until`。仅等待信号的 sleep 两者都不计，因此工作全部停泊在信号上的 Session 没有警报，可以休眠数天。

# 停泊的工具 {#tools lede="工具返回停泊而不是结果，并在唤醒时再次运行。"}

工具不能提交状态；其任务可以。因此工具通过返回它想要的而不是结果来停泊，工具任务提交它：

```ts
type ToolPark<C extends JsonValue = JsonValue> =
  | { readonly sleep: { readonly checkpoint?: C; readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] }; readonly wait?: never }
  | { readonly wait: { readonly checkpoint?: C; readonly on: readonly TaskId[]; readonly policy: "failFast" | "allSettled" | "any" }; readonly sleep?: never };

type ToolRegistration<TParameters extends object = object, TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue> =
  Tool<TParameters> & {
    readonly replay?: "safe" | "unsafe";
    execute(args: ToolArgs<TParameters>, api: ToolExecutionApi<TDetails, C>, context: Context): Promise<ToolExecutionResult<TDetails> | ToolPark<C>>;
    /** Clean up the external work of a call that parked; runs when no code of the tool runs. */
    cancel?(args: ToolArgs<TParameters>, api: ToolExecutionApi<TDetails, C>, context: Context): Promise<void>;
  };

interface ToolExecutionApi<TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue> {
  // ... as today, and:
  readonly wake: WakeReason | undefined; // undefined on a fresh call
  readonly checkpoint: C | undefined; // what the call last parked with
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
}

function defineTool<TParameters extends object, TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue>(
  tool: ToolRegistration<TParameters, TDetails, C>,
): ToolRegistration<TParameters, TDetails, C>;
```

用词是任务的：`sleep` 和 `wait` 对应停泊状态，`checkpoint` 是工具保留的内容，`wake` 是它运行的原因。调用唤醒时，相同的 `execute()` 以相同参数和设置的 `api.wake` 再次运行。

## run_ci，已停泊

```ts
import { obj, oneOf, str } from "@earendil-works/pi-schema";

const HOUR = 60 * 60 * 1000;
const CiResult = defineSignal({ name: "app.ci-result", version: 1, schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }) });
const CiParameters = obj({ ref: str() });

// The host's webhook registry ("when the webhook for `match` arrives, signal this key to this task"; durable and
// idempotent), and the CI service's client.
declare const webhooks: { expect<T>(match: string, taskId: TaskId, token: SignalToken<T>, key: string, context: Context): Promise<void> };
declare const ci: {
  trigger(input: { ref: string; correlationId: string; idempotencyKey: string }, context: Context): Promise<{ id: string }>;
  cancel(buildId: string, context: Context): Promise<void>;
  cancelByKey(idempotencyKey: string, context: Context): Promise<void>;
};

const runCi = defineTool<typeof CiParameters, JsonValue, { buildId: string }>({
  name: "run_ci",
  description: "Run CI on a git ref and report the result",
  parameters: CiParameters,
  replay: "safe",
  async execute({ ref }, api, context) {
    // The webhook's result, the deadline's expiry, or nothing yet (a fresh call). Read from the live record in memory.
    const state = await api.readSignal(CiResult, "done", context);
    if (state !== undefined && "value" in state) {
      const { status, logUrl } = state.value;
      return { output: [{ type: "text", text: `CI ${status}: ${logUrl}` }], isError: status !== "passed" };
    }
    if (state !== undefined) {
      return { output: [{ type: "text", text: `CI build ${api.checkpoint?.buildId} never reported` }], isError: true };
    }
    // A fresh call. The tool's own idempotency key with CI: memos are first-writer-wins, so a rerun gets the same one.
    const runId = await api.memo("ci.run", crypto.randomUUID(), context);
    // Register before triggering, so a fast webhook already finds this task.
    await webhooks.expect(runId, api.taskId, CiResult, "done", context);
    const build = await ci.trigger({ ref, correlationId: runId, idempotencyKey: runId }, context);
    return { sleep: { checkpoint: { buildId: build.id }, signals: [CiResult.key("done")], until: api.now() + 2 * HOUR } };
  },
  async cancel(_args, api, context) {
    if (api.checkpoint !== undefined) await ci.cancel(api.checkpoint.buildId, context);
    else await ci.cancelByKey((await api.memo<string>("ci.run", context))!, context);
  },
});
```

工具拥有其幂等键且对 URL 一无所知。宿主拥有 webhook 路由：其路由检查服务签名，查找哪个任务等待 `runId`，并调用 `harness.signal()`。

## 工具任务提交什么

工具任务获得第三个检查点：

```ts
type ToolTaskCheckpoint =
  | { phase: "call" } // resolve, validate, beforeTool
  | { phase: "execute"; arguments: JsonObject; replay: "safe" | "unsafe"; wake?: WakeReason; checkpoint?: JsonValue } // intent
  | { phase: "parked"; arguments: JsonObject; replay: "safe" | "unsafe"; checkpoint?: JsonValue }; // sleeping or waiting
```

:::flow wide animate | 工具任务的阶段。新增项为强调色：停泊提交 `parked`；其处理器在代码再次运行前提交 intent。
row "Today" muted
box call "call" "resolve, validate, beforeTool"
box exec "execute" "intent committed; execute() runs"
box result "result commit" "afterTool, entry, slot done"
row "New" accent
gap
box park "parked" "sleeping or waiting" accent
box wake "parked handler" "resolve, commit intent with the wake" accent
arrow call -> exec "intent"
arrow exec -> result "a result"
arrow exec -> park "a park"
arrow park -> wake "signal, time, tasks"
arrow wake -> exec "execute() again"
:::

唤醒经过 `parked` 阶段自己的处理器，而不是直接进入 `execute`，因为 `execute` 是只有恢复才能到达的阶段。处理器解析工具（期间被移除的工具结算 `tool_unavailable` 且任务失败，因此调用拥有的工作被中止），提交带 wake 的 `execute`，然后在同一处理器中调用 `execute()`。该 intent 提交是保持重放诚实的原因：关闭将运行中的任务写回 `pending` 而不计重启，因此没有它，首次唤醒与关闭后的重跑看起来相同。有了它，恢复找到 `execute` 并应用今天的规则：当存储和当前策略都说 `safe` 时重跑，否则 `interrupted`。wake 随之存储，因此重跑看到相同的 wake。

:::sequence animate | 二十分钟后 webhook 到达。在停泊与唤醒之间什么也不运行。
actor gen "generation" "waiting on its tools" muted
actor tool "run_ci" "tool task"
actor harness "Harness" accent
actor host "host route" blue
actor ci "CI service" muted
tool -> harness: return { sleep: ... }
harness => harness: commit: checkpoint parked, sleeping on "done", until +2h
note gen..ci: no invocation; wake().at = the deadline; the object hibernates
ci -> host: POST webhook (signed)
host -> harness: arm recovery wakeup; signal(41, CiResult, "done", body)
harness => harness: commit: value stored
harness => harness: reserve: running at parked, wake = signal
harness => harness: parked handler: commit intent (execute, wake)
harness -> tool: execute(args) with api.wake
tool -> harness: result
harness => harness: commit: result entry, slot done
harness -> gen: all tools terminal: next request
:::

## 清理

`cancel` 覆盖调用的外部工作可能活跃而工具代码不运行的情况：

- 调用在停泊时被中止；
- 唤醒运行被中止，包括在进入 `execute()` 之前（检查点为带 wake 的 `execute`）；
- 重放不安全工具的唤醒运行被崩溃或关闭截断，恢复将其结算为 `interrupted`（重放安全的只是再次运行）；
- `execute()` 返回了停泊但调用在停泊存储前被标记中止；此 `cancel` 获得中止不取消的上下文。

它不在首次运行停泊前被截断时运行：该运行的工作只能通过工具自己的幂等键找到，这就是 `run_ci` 在调用 CI 前 memo 化 `runId` 的原因。`execute()` 运行时，中止通过其上下文到达工具，工具自行清理；`cancel` 随后仍可能运行，因此必须幂等。

## 输出与计时

每次运行以空输出开始；details 和 diagnostics 在调用的槽位中结转。工具结果上的 `durationMs` 变为从任务开始到结果的跨度，对每个结果都是如此：包括门等待、停泊和重跑。今天它只测量最后一次 `execute()` 尝试；`startedAt` 存在之前的记录保留该行为。

# 等待子任务 {#children lede="工具启动嵌套调用而不在内存中等待它们，并停泊直到其中一个结束。"}

今天调用其他工具的工具会 await `executeTool()`，它在嵌套调用持续期间持有其调用。有了停泊，它可以启动调用、获得句柄，并停泊直到调用结束：

```ts
interface ToolExecutionApi {
  /** As today: start or find the nested call, wait, return its result. */
  executeTool(name: string, args: JsonObject, context: Context, options?: { key?: string; progress?: boolean; wait?: true }): Promise<NestedToolExecutionResult>;
  /** wait: false: start or find it, return a handle at once. */
  executeTool(name: string, args: JsonObject, context: Context, options: { key?: string; progress?: boolean; wait: false }): Promise<NestedToolCall>;
  /** As today; with a key, a later call with the same key returns the existing task. */
  createTask<I, S extends { phase: string }, R, H extends object>(
    task: Task<I, S, R, H>,
    input: I,
    options: Omit<TaskOptions, "conversationId"> & { readonly key?: string },
    context: Context,
  ): Promise<TaskId<R>>;
}

type NestedToolCall = {
  readonly taskId: TaskId;
  /** The stored result once the call is terminal; otherwise waits for it. */
  result(context: Context): Promise<NestedToolExecutionResult>;
};
```

键是使其跨运行安全的原因。调用的键映射（spec §7.3）在创建子任务的提交中按每个键记录子任务，因此之后每个带相同键的运行得到相同子任务；在已使用的键下使用另一个工具、其他参数或另一种任务种类会抛出异常。默认键是运行中的位置，唤醒后意味着不同调用，因此唤醒后每个 `executeTool()` 需要显式键，无键的 `createTask()` 抛出异常。

`policy: "any"` 的 `wait` 在第一个子任务结束时唤醒；wake 列出已变为终端的子任务：

```ts
import { obj, str } from "@earendil-works/pi-schema";

const ResearchParameters = obj({ x: str(), y: str() });

const researchBoth = defineTool<typeof ResearchParameters, JsonValue, { done: TaskId[] }>({
  name: "research_both",
  description: "Research two topics in parallel",
  parameters: ResearchParameters,
  replay: "safe",
  async execute({ x, y }, api, context) {
    const a = await api.executeTool("research", { topic: x }, context, { key: "a", wait: false });
    const b = await api.executeTool("research", { topic: y }, context, { key: "b", wait: false });
    const done = new Set(api.checkpoint?.done ?? []);
    if (api.wake?.reason === "tasks") for (const id of api.wake.ended) done.add(id);
    const open = [a, b].filter((call) => !done.has(call.taskId));
    if (open.length > 0) return { wait: { checkpoint: { done: [...done] }, on: open.map((call) => call.taskId), policy: "any" } };
    const [ra, rb] = await Promise.all([a.result(context), b.result(context)]);
    return { output: [{ type: "text", text: `${String(ra.structuredOutput)}\n${String(rb.structuredOutput)}` }] };
  },
});
```

两条规则保持子任务存活。停泊不是 settle：工具任务停泊时不中止活跃嵌套调用，而调用 settle 时会。重放不安全工具的子任务通常在下次重启时被放弃，因为其调用方不再运行，但在调用方停泊时被保留：规则看调用方的检查点 `call` 或 `parked`，因此调用方在其唤醒与 intent 之间崩溃时也成立。

# 等待子智能体 {#subagent lede="子智能体工具停泊直到子智能体的回答结算。"}

子智能体工具创建对话、提交任务并等待回答。子智能体的工作作为该对话拥有的生成任务运行，而不是工具的子任务，因此 `wait.on` 无法命名它们。工具能命名的是提交记录。提交记录可以请求在其结算时发送信号：

```ts
type SubmissionDraft = /* as today */ & {
  readonly notify?: { readonly taskId: TaskId; readonly key: string };
};

/** Built in: its value is what Submission.wait() resolves to. */
const SubmissionSettled: SignalToken<SettledSubmissionRecord>;
```

结算提交记录的提交也投递信号，作为同一提交的一部分，因此投递与结算原子。它在提交自身写入之后运行，如同提交记录结算本身，且从不让提交失败：

```ts
// The answer entry's text, read from the settled record.
declare function answerText(api: ToolExecutionApi, settled: SettledSubmissionRecord, context: Context): Promise<string>;

export const Subagent = defineExtension({
  name: "subagent",
  tools: [
    defineTool({
      name: "subagent",
      description: "Delegate a task to a subagent and get its answer back",
      parameters: obj({ task: str() }),
      replay: "safe",
      async execute({ task }, api, context) {
        const state = await api.readSignal(SubmissionSettled, "answered", context);
        if (state !== undefined && "value" in state) {
          const settled = state.value;
          if (settled.status !== "done") return { output: [{ type: "text", text: `Subagent ended: ${settled.status}` }], isError: true };
          return { output: [{ type: "text", text: await answerText(api, settled, context) }] };
        }
        // The parent's own selection without this extension, computed before the commit (spec §7.3).
        const extensions = (await api.agent(context)).extensions.filter((name) => name !== Subagent.name);
        const child = await api.commit(async (tx) => {
          const existing = (await tx.scanConversations({ ownerTaskId: api.taskId }, 1)).items[0];
          if (existing !== undefined) return existing.id;
          const created = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
          await configure(tx, created.id, { extensions });
          return created.id;
        }, context);
        const handle = (await api.conversation(child, context))!;
        // The request ID makes a rerun find the same submission.
        await handle.submit(
          { type: "input", content: task, requestId: `subagent:${api.taskId}`, notify: { taskId: api.taskId, key: "answered" } },
          context,
        );
        return { sleep: { signals: [SubmissionSettled.key("answered")] } };
      },
    }),
  ],
});
```

子智能体工作时，Session 本来就活跃。一旦子智能体也停泊（询问人或等待 CI），Session 中每个任务都停泊，进程可以休眠。在工具停泊前回答的子智能体是提前信号，工具立即唤醒。

# 工具运行前的门 {#gates lede="让调用等待批准、时间窗口或配额的 beforeTool 钩子。"}

有些等待发生在工具运行之前：人批准危险命令、发送等待工作时间、付费工具等待配额。Durable 已经有 "此调用能否运行" 的位置：`beforeTool`，它可以阻止调用或更改其参数。它获得另一个回答，钩子获得 `readSignal`：

```ts
interface ToolHooks {
  beforeTool(
    call: ToolHookCall,
    api: HookApi,
    context: Context,
  ): HookResult<{
    readonly arguments?: JsonObject;
    readonly block?: string;
    readonly sleep?: { readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] };
  }>;
}

interface HookApi {
  // ... as today, and:
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
  now(): number; // the Harness clock
}
```

链与今天相同：按扩展顺序替换参数，第一个 `block` 或 `sleep` 停止它。`sleep` 将工具任务停泊在其 `call` 检查点。intent 之前的每次唤醒，整个 `call` 阶段从头再次运行：解析、校验、按顺序的每个 `beforeTool`、再次校验。等待过的门用 `readSignal()` 读取其键（值、过期或尚无内容），并通过、阻止或在新键上睡眠。仅当整轮以没有 block 或 sleep 结束时调用才运行；intent 提交后，`beforeTool` 永不再运行。

```ts
import { bool, obj } from "@earendil-works/pi-schema";

const DAY = 24 * 60 * 60 * 1000;
const Approval = defineSignal({ name: "approvals.decision", version: 1, schema: obj({ allow: bool() }) });

// The extension's own judgment of a command, and a hash of JSON with sorted keys.
declare function isRisky(args: JsonObject): boolean;
declare function canonicalDigest(value: JsonValue): string;

export const Approvals = defineExtension({
  name: "approvals",
  hooks: [
    hook(ToolTask, {
      beforeTool: async (call, api, context) => {
        if (call.name !== "bash" || !isRisky(call.arguments)) return undefined;
        const key = canonicalDigest(call.arguments); // other arguments, another question
        const state = await api.readSignal(Approval, key, context);
        // One deadline per question, fixed at the first pass: later passes keep it.
        const until = await api.memo(`approvals.until.${key}`, api.now() + DAY, context);
        if (state === undefined) return { sleep: { signals: [Approval.key(key)], until } };
        if ("expired" in state) return { block: "No approval within a day" };
        return state.value.allow ? undefined : { block: "Not approved" };
      },
    }),
  ],
});
```

:::steps | 一条危险命令，一小时后被批准
+++ 第一轮
调用阶段运行；批准门尚未找到任何东西并返回 sleep。工具任务在 `call` 提交 `sleeping`。什么也不运行；进程可以休眠。
+++ 回答
人按下允许。宿主调用 `harness.signal(taskId, Approval, key, { allow: true })`；任务唤醒。
+++ 第二轮
调用阶段从头再次运行。每个门都被再次询问；批准门读取已存储的回答并通过。
+++ Intent
没有门阻止或睡眠，因此提交 intent 并运行命令。此调用永不再询问门。
:::

每次唤醒都再次询问每个门，是多个门一起保持正确的原因。在 20:00 通过的安静时段门会在 23:30 批准到达时再次被询问，并让调用等待到早上。

批准绑定到它看到的参数。链中之后的 `beforeTool` 仍可能替换它们，因此让参数更改排在批准之前是宿主的组合（第 XII 章），不是 Durable 的保证。

## 移除和添加门

调用阶段重跑，因此每当停泊调用下注册表可能已更改时，当前安装的门决定：注册表发布唤醒每个停泊在 `call` 的调用；在其阶段开始以来注册表已更改时提交的 `beforeTool` sleep 立即被唤醒；打开后的第一轮唤醒停泊在 `call` 的调用。最后一个是重启在工作停泊时运行的唯一事情。当 sleep 的截止时间已过时，此类唤醒走截止时间路径，因此键如预期过期；且因为每轮都重跑门，门像 `Approvals` 那样在 memo 中固定其截止时间一次。已提交 intent 的调用不受影响。

## 钩子不提交

钩子没有 `commit`。钩子回答；提问的任务在自己的提交中使决定持久。写入其他地方的钩子（插件自己的存储或服务）执行外部效果：它与任务提交不原子，并在每轮重跑，因此通过从任务派生的键幂等。它保留的任何东西从调用结果中释放：`afterTool` 在工具任务写入的每个结果上运行，包括被阻止和中止的，但超过重启上限以及调度器出错或孤立的工具任务除外，那里由插件对照任务图对账。

# 启动任务的钩子 {#hooktasks lede="afterTools 和 onYield 可以返回生成等待的任务，而不是自己停泊。"}

上一章的门停泊工具调用，这是安全的，原因只有一个：`beforeTool` 在工具任务的 `call` 阶段、intent 之前运行，且整个阶段在每次唤醒时重跑。生成的钩子位于其阶段中间：`onYield` 在接收回答与分类之间运行，`afterTools` 在轮次与下一个请求之间。在那里停泊意味着在阶段中途恢复生成，或重跑模型请求，本设计避免这一点。因此这些钩子从不停泊生成。需要等待的钩子改为返回任务，生成作为其子任务等待它们，如同对 `afterRun` 已经做的那样（spec §8.3）：

```ts
interface GenerationHooks {
  afterTools(assistant: EntryId, results: readonly EntryId[], api: HookApi, context: Context): HookResult<{ readonly tasks: readonly HookTask[] }>;
  onYield(answer: AssistantMessage, api: HookApi, context: Context): HookResult<{ readonly continue: UserInput } | { readonly tasks: readonly HookTask[] }>;
}

/** Built by hookTask(task, input), which types input by the task. */
type HookTask = { readonly task: AnyTask; readonly input: JsonValue };
/** What an onYield task completes with to continue the run. */
type YieldDecision = { readonly continue?: UserInput };
```

**工具轮次之后，** 返回的任务作为生成的子任务创建，轮次的通常结束等待它们。任务以两种方式之一回应：以 `{ terminate: true }` 完成，运行以 `terminate` 轮次结束的方式结束，带工具调用回答；或提交 steer，下一个边界在下一个请求前放置它。Ana 的 Stop 通过生成到达任务。

**模型回答时，** `onYield` 可以返回任务，用于需要模型调用或人的评审。回答被追加，运行保持开放。所有任务结束后，按创建顺序第一个以 `{ continue: input }` 完成的任务将智能体送回工作；没有时，运行像今天一样结束。

```ts
// A review the extension runs with a model of its choice; a rerun after a crash pays again.
declare function reviewWithModel(runtime: TaskRuntime<{}, { phase: "review" }, YieldDecision, {}>, context: Context): Promise<{ ok: boolean; notes: string }>;

const Review = defineTask<{}, { phase: "review" }, YieldDecision>({
  name: "app.review",
  version: 1,
  initial: () => ({ phase: "review" }),
  phases: {
    review: async (_task, runtime, context) => {
      const verdict = await reviewWithModel(runtime, context);
      const result: YieldDecision = verdict.ok ? {} : { continue: `A reviewer found problems:\n${verdict.notes}` };
      await runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result } }), context);
    },
  },
  abort: (_task, runtime, context) => runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});

export const Reviewer = defineExtension({
  name: "reviewer",
  tasks: [Review],
  hooks: [hook(GenerationTask, { onYield: () => ({ tasks: [hookTask(Review, {})] }) })],
});
```

无论哪种任务都可以自身睡在信号上，例如 `AskPerson`；生成只是等待其子任务结束。

`onYield` 任务和 `afterRun` 任务是运行的两个不同时刻。`onYield` 任务在运行的输入仍开放时决定回答是否成立：等待运行的任何人（父级的子智能体工具、聊天桥接）只得到通过它们的回答，其中一个可以 send the agent back to work。`afterRun` 任务对已成立的回答采取行动，在输入结算后：将回答投递到聊天、通知、子智能体向其父级的报告。`afterRun` 中的评审会太晚，因为调用方已经有回答。

# 中止与崩溃 {#abort lede="Stop 对停泊工作做什么，以及崩溃或关闭后什么再次运行。"}

中止是持久标记，不是给运行代码的信号，这就是它到达没有运行代码的工作的原因。带中止标记的停泊任务立即停止等待：它无需等待信号、截止时间或任务即可为其中止处理器运行。其子任务首先被中止，与往常一样（spec §5.5）。

:::sequence animate | Ana 在 run_ci 等待 webhook 时按下 Stop。
actor ana "Ana" "Stop" blue
actor harness "Harness" accent
actor tool "run_ci" "parked"
actor ci "CI service" muted
ana -> harness: Conversation.abort()
harness => harness: commit abort marks: generation, run_ci
harness -> tool: abort invocation: cancel(args) with api.checkpoint
tool -> ci: cancel(build 7)
tool => harness: commit aborted result
ci -> harness: signal(41, ...)
harness --> ci: closed
:::

:::steps | run_ci 的崩溃点
+++ 停泊存储之前
`execute()` 触发了构建，进程死亡。任务仍在 `execute`，没有 wake。重放安全：`execute()` 再次运行，memo 化的幂等键让 CI 返回相同构建。重放不安全：`interrupted`；之后只有工具自己的键能找到构建。
+++ 停泊期间
什么也不运行。打开保持任务睡眠且不计重启。webhook 可能在重启之前、期间或之后到达：无论哪种方式都被存储。
+++ 唤醒与 intent 提交之间
任务作为 `pending` 在 `parked` 带其 wake 回来；下一次保留再次运行 `parked` 处理器。工具什么都没运行。
+++ 唤醒运行运行时
Intent 已带 wake 提交。重放安全：运行以相同 wake 重复。重放不安全：`cancel` 以最后一次停泊的检查点运行，然后 `interrupted`。
+++ 结果之后
结果提交与条目和槽位原子。什么都不重跑。
:::

# 看到等待什么 {#visibility lede="宿主和 UI 能看到停泊工作的什么，以及宿主如何决定是否保持唤醒。"}

任务图显示带 `until` 和键的睡眠节点，以及带策略的等待节点。停泊工具调用在 `pi.live` 中的槽位显示 `status: "sleeping"` 或 `"waiting"`。Durable 不存储等待内容的描述：问题的文本或批准的参数保存在提问者自己的记录中，以任务 ID 和键为键。

宿主根据 `wake()` 而非任务图决定其进程是否必须保持运行：工作全部停泊的 Session 不活跃。它在调用 `signal()` 之前设置恢复唤醒，如同 `submit()` 之前。空闲时进程退出的宿主（如 p2 的 worker）在退出前将其下一个 `at` 交给持久的东西，因为 `onWake` 在提交后运行且没有东西等待它。p2 今天将每个图节点计为工作（`apps/p2/plugins/status/worker.ts`），必须切换到 `wake()`；其对话记录和活动视图必须学会新槽位状态。

# Durable 停在哪里 {#hosts lede="本设计留给宿主 harness 的内容，以及包装器的一条规则。"}

Durable 提供原语：在信号上睡眠、`policy: "any"`、停泊的工具、睡眠的 `beforeTool`、`readSignal()`、唤醒和注册表更改时调用阶段的重跑、每个结果上的 `afterTool`、钩子返回的任务。宿主如何在其上组合插件钩子（哪个先运行、不可修改的观察者、多个门合并为一个回答、批准之前的参数更改、仅在所有批准通过后才取配额）是宿主的 harness 设计。p2 和 p3 从扩展顺序和这些原语构建它。想要自己有门的第三方任务声明其结果可能请求阻止或睡眠的钩子，并自行提交 sleep。

包装器继续装饰工具的运行方式：命令前缀、超时。它们从不停泊。Harness 给每个包装器一个基础，其 `execute()` 记录它返回的停泊，因此组合返回但其基础未返回的停泊被识别并成为错误结果。

# 未决问题 {.epilogue lede="评审结束时决定了什么。"}

无。已决定：`afterTools` 任务可以用 `{ terminate: true }` 结束运行，如同 `terminate` 轮次结束；`RunEndTask` 和 `runEndTask`（1.5.0 发布）更名为 `HookTask` 和 `hookTask`，由钩子生成的任务；`run.yield` 保留在 `pi.live`；模型请求尚不能睡眠（推迟）；代码模式停泊其 VM 是单独工作（earendil-works/pi#11981）。（之后已构建：代码模式在其脚本的停泊调用上停泊，spec §7.6 "Parking"。）

# 要构建的示例 {.appendix}

实现在 `packages/durable/test/examples/` 中为每个概念添加一个可运行示例，使用现有格式（伪模型提供方、内存存储、打印结果），位于 `37-harness-registry.ts` 之后：

| 示例 | 展示 |
|---|---|
| `38-signals.ts` | 令牌、每个 `signal()` 结果、提前信号立即唤醒 sleep |
| `39-ask-a-person.ts` | 带截止时间在信号上睡眠的任务：回答一次、过期一次；睡眠时的 `wake()` |
| `40-tool-waits-for-webhook.ts` | `run_ci` 在信号上停泊；停泊前崩溃、停泊期间 Stop（`cancel`） |
| `41-tool-polls.ts` | 按时间停泊并带退避轮询的工具 |
| `42-parallel-children.ts` | `executeTool(..., { wait: false })` 和带 `policy: "any"` 的 `wait` |
| `43-subagent-waits.ts` | 在 `SubmissionSettled` 上停泊的子智能体工具，同时其子级等待人 |
| `44-approval-gate.ts` | 带 memo 化截止时间的批准门，以及每次唤醒再次询问的安静时段门 |
| `45-review-on-yield.ts` | 用 `{ continue }` 将智能体送回工作的评审任务；用户消息胜过它 |
| `46-after-tools-terminate.ts` | 在 "go on" 时 steer、在 "stop" 时以 `{ terminate: true }` 结束运行的 `afterTools` 任务 |

# API 参考 {.appendix}

| 表面 | 更改 |
|---|---|
| `TaskState` | `sleeping`：`until?`、`signals?`；`waiting`：`policy: "any"`；`pending`/`running`：`wake?` |
| `WakeReason` | `time` \| `expired` \| `signal`（名称、键）\| `tasks`（ended）；现有 `Wake` 未变 |
| 信号 | `defineSignal({ name, version, schema, migrate? })` 基于 pi-schema schema；`token.key(key)` |
| 投递 | `harness.signal(taskId, token, key, value, context)`、`tx.signal(taskId, token, key, value)`：`delivered` \| `duplicate` \| `invalid` \| `closed` \| `not_found` |
| 读取 | `TaskRuntime`、`HookApi`、`ToolExecutionApi` 上的 `readSignal(token, key, context)`：`{ value }` \| `{ expired: true }` \| undefined |
| 工具 | `execute()` 可返回 `{ sleep }` 或 `{ wait }`；`api.wake`、`api.checkpoint`；`cancel?(args, api, context)`；`defineTool<TParameters, TDetails, C>` |
| 嵌套 | `executeTool(..., { wait: false })` 返回 `{ taskId, result(context) }`；`createTask(..., { key })`；唤醒后显式键 |
| 提交记录 | `notify: { taskId, key }`；内置 `SubmissionSettled` |
| 钩子 | `beforeTool` 可返回 `{ sleep }`；`afterTools` 和 `onYield` 可返回 `{ tasks }`；`afterTools` 任务可以 `{ terminate: true }` 结束；`RunEndTask`/`runEndTask` 更名为 `HookTask`/`hookTask` |
| `HookApi` | `readSignal()`、`now()` |
| 工具任务 | `pi.tool` 4：检查点 `parked`；intent 存储 `wake` 和 `checkpoint`；`durationMs` 是完整跨度 |
| 文档 | `pi.live`：槽位状态 `sleeping`/`waiting`、`run.yield`（不升版本）；`pi.generation` 3：阶段 `afterTools`、`yield` |
| 错误代码 | `invalid_park` |
| 存储 | 无 schema 更改 |

# 术语表 {.appendix}

**检查点：** 任务保存的步骤；对停泊工具，是它在停泊中返回的内容。**已消费：** 已唤醒其任务的键；它不服务第二次等待。**已过期：** 被 sleep 截止时间关闭的键。**门：** 可能阻止或睡眠的 `beforeTool` 钩子。**Intent：** 在工具代码运行前记录工具调用的提交。**调用：** 任务代码在内存中的一次运行。**键：** 命名对信号的一次等待。**Memo：** 活跃任务上的小型先写者胜出值。**停泊：** 提交 `waiting` 或 `sleeping` 并结束调用。**信号：** 投递给活跃任务的有类型 JSON 值。**令牌：** 信号的名称、版本和 schema。**唤醒：** 停泊工作再次运行的原因。