# pi-durable 中的可挂起工作

状态：草稿，第五版，2026-11-09。此处尚未构建任何内容。它扩展 `packages/durable/docs/spec.md`（引用为 "spec §n"），并记录拥有者于 2026-11-09 评审时做出的决定。第三版和第四版由 gpt-6-astra、gpt-6.1-sol 和 claude-opus-5-5 对照 spec.md 和代码进行了对抗性评审；本版纳入了他们确认的发现（第 14 节）。说明文档 `book.md`（构建为 `index.html`）紧随本文件。插件如何组合钩子、排序它们，并在这些原语上构建批准、配额和类似策略，是宿主（p2、p3）的设计，而不是 Durable 的（第 9 节）。

## 1. 问题

今天 Durable 工作可以不持有调用而等待两件事：其他任务（`waiting`，spec §5.5）和时间（`sleeping`，spec §5.6）。它无法等待外部世界。一个启动 CI 构建并等待其 webhook 的工具、一个答案来自人的工具、工具运行前的批准，以及自身等待人的子智能体，都在内存中 await 一个 promise。这会持有一个运行中的调用：`wake()` 报告 Session 活跃，Durable Object 无法休眠，p2 的 worker 保持存活，崩溃会丢失等待（重放安全的工具重新开始其外部工作，任何其他工具返回 `interrupted`）。

本草案添加信号（从外部投递到活跃任务的有类型 JSON 值），让 sleep 等待信号和时间，让 wait 在第一个任务而不是全部任务完成时唤醒，让工具挂起并再次运行，并让 `beforeTool` 钩子使调用在运行前等待。没有新的任务状态。

目标：

1. 挂起的工作不持有调用，在 `wake()` 中不活跃；只有其截止时间计数，与 `at` 相同。
2. 任务挂起前到达的信号被保留，挂起立即唤醒。
3. 中止立即结束挂起工作的等待（第 2.6 节）。
4. 重放规则仅适用于正在运行的代码；挂起期间重启不运行任何工具或任务代码。唯一例外是在门处挂起的调用（第 5.2 节）：打开后再次询问其门，因为注册表可能已更改。
5. 现有任务、工具和钩子在运行时保持原样工作。

## 2. 任务

### 2.1 状态

```ts
type TaskState<S, R> =
  | { readonly status: "pending"; readonly checkpoint: S; readonly wake?: WakeReason }
  | { readonly status: "running"; readonly checkpoint: S; readonly wake?: WakeReason }
  | {
      readonly status: "waiting";
      readonly checkpoint: S;
      readonly on: readonly TaskId[];
      /** New member "any": resumes once a task in `on` is terminal. */
      readonly policy: JoinPolicy;
    }
  | {
      readonly status: "sleeping";
      readonly checkpoint: S;
      /** Optional now. */
      readonly until?: number;
      /** New: resumes once one of these keys holds a value. */
      readonly signals?: readonly SignalKey<unknown>[];
    }
  | { readonly status: "completing"; readonly outcome: TaskOutcome<R> }
  | { readonly status: "terminal"; readonly outcome: TaskOutcome<R> };

type JoinPolicy = "failFast" | "allSettled" | "any";

/** What a task commits: as today, but it never writes its own wake. */
type NextTaskState<S, R> =
  | { readonly status: "running"; readonly checkpoint: S; readonly wake?: never }
  | Extract<TaskState<S, R>, { status: "waiting" | "sleeping" | "terminal" }>;
```

sleep 需要 `until` 或非空 `signals`，或两者都有；其他情况拒绝，与今天的无效 `until` 相同。两者都有时，以先到者结束。

`policy: "any"` 在 `on` 中至少一个任务变为终端时恢复等待任务，可能同时有多个。它遵循 `allSettled` 的规则：允许等待任务不拥有的任务，不为它标记中止，空的 `on` 在下一次调度遍历时恢复，spec §5.5 的等待循环检查不变地适用（对 `"any"` 保守）。

spec §5 中每个挂起状态列表已经命名了 `waiting` 和 `sleeping`。`TaskInspection` 的 `sleeping` 类型获得可选 `until`，任务图的 `sleeping` 节点显示 `until?` 和 `signals`。读取睡眠任务的 `until` 的代码必须处理其缺失。

### 2.2 为什么唤醒

```ts
/** Why parked work runs again. Read by tasks as task.state.wake and by tools as api.wake. */
type WakeReason =
  | { readonly reason: "time" } // until reached, no signals listed
  | { readonly reason: "expired" } // until reached before any listed signal
  | { readonly reason: "signal"; readonly signal: string; readonly key: string } // the key whose value woke it
  | { readonly reason: "tasks"; readonly ended: readonly TaskId[] }; // terminal tasks of `on` at reservation
```

`WakeReason` 是新的；现有 `Wake`（`{ active, at? }`，`Harness.wake()` 和 `onWake` 的类型）未变。

将挂起任务改为 `running` 的预留提交写入 `wake`。打开、关闭和交接时的对账将任务写回 `pending`，带其检查点和 `wake`；下一次预留保留它。wake 保持到任务提交不同检查点、挂起或结束：提交相同检查点（spec §5.1 的 intent 模式）保留它。因此崩溃或关闭后重跑的阶段读取相同的 wake。重启计数（spec §5.4）的进度比较整个状态但省略 `wake`：sleep 或 wait 即使检查点相同也算进度，与今天相同，wake 出现或消失不算。

`wake` 是小的纯 JSON：对信号，它仅命名键，被唤醒的代码用 `readSignal(token, wake.key)` 读取值（第 3.3 节），这是读取信号的唯一方式。

### 2.3 示例

示例使用 `@earendil-works/pi-schema`（`obj`、`str`、`bool`、`oneOf`）构建 schema，与 Durable 的工具相同。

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
        () => ({
          status: "sleeping",
          signals: [Answer.key("answer")],
          until: runtime.now() + 4 * HOUR,
          checkpoint: { phase: "answered" },
        }),
        context,
      ),
    answered: async (_task, runtime, context) => {
      const state = await runtime.readSignal(Answer, "answer", context); // { value } when answered, { expired } after the deadline
      const text = state?.kind === "value" ? state.value.text : undefined;
      return runtime.commit(() => ({ status: "terminal", outcome: { status: "completed", result: { text } } }), context);
    },
  },
  abort: (_task, runtime, context) => runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});
```

向人显示问题的任何组件（收件箱、卡片、聊天桥接）保留自己的记录，并用答案调用 `harness.signal()`。Durable 不存储 sleep 等待内容的描述。

### 2.4 预留与唤醒

睡眠任务在以下情况符合条件：

- 其 `signals` 中有一个持有尚未唤醒过任务的值：wake 为 `signal`，取 `signals` 顺序中第一个这样的键。预留标记该键已消费（第 3.4 节）。其他列出的键保持开放：之后投递给它们的值保留给以后的 sleep；
- 否则 `until` 已设置且 Harness 时钟到达它：设置了 `signals` 时 wake 为 `expired`，否则为 `time`。同一提交将每个没有值的列出键标记为过期，因此之后向它投递返回 `closed`；
- 它携带中止标记（第 2.6 节）。

带 `"any"` 的等待任务在 `on` 中一个任务变为终端后符合条件；其 wake 为 `tasks`，包含 `on` 中每个终端任务。`allSettled` 和 `failFast` 等待的 `tasks` 包含 `on` 的全部。

`Harness.wake()`（spec §5.6）：未被阻塞时，`active` 添加符合条件的睡眠任务和带终端成员的 `"any"` 等待任务。`at` 是尚未到期的睡眠任务中最早的 `until`；没有 `until` 的 sleep 两者都不计。没有 `onWake` 时，Harness 为最早的 `until` 设置睡眠定时器，与今天相同。

打开保持挂起任务挂起（门处挂起的调用除外，第 5.2 节），关闭不触碰它们，挂起任务不累积重启。

### 2.5 重启和被放弃的子任务

今天每个以 `abandonOnRestart` 创建的活跃任务在重启后的第一次调度遍历被标记中止（spec §5.4）。重放不安全工具的嵌套调用和子任务获得该标志，因为该工具在崩溃后不再运行。挂起的工具会再次运行。因此规则看拥有者的检查点，且拥有者规则优先于子任务自己的标志：

- 拥有者为检查点 `call` 或 `parked` 的工具任务的子任务不标记：拥有者运行期间未被截断。无论拥有者状态（`sleeping`、`waiting`，或唤醒预留与 intent 提交之间崩溃后的 `pending`）以及子任务自身状态如何，都成立；
- 拥有者为检查点 `execute` 的工具任务的子任务标记：拥有者运行中被截断；
- 每个其他 `abandonOnRestart` 任务按今天标记。

### 2.6 中止

中止标记立即结束 sleep 或 wait：任务符合其中止调用条件，而不等待信号、截止时间或 `on` 中的任务。与今天相同，中止调用仅在任务的普通拥有工作不再活跃后开始（spec §5.5），因此清理自底向上运行。

### 2.7 存储

没有新状态和 schema 更改：存储没有 `until` 列；任务记录是 JSON，唯一的任务索引按状态。没有 `until` 的睡眠记录合法；调度器的内存截止时间跟踪跳过它。一致性测试增加往返：没有 `until` 的睡眠记录、带 `signals` 的、带 `"any"` 的等待记录，以及带 `wake` 的 `pending` 和 `running` 记录。本版本写入的数据库不打算被旧版本打开（回滚不是目标；旧 Harness 会把没有 `until` 的 sleep 视为立即到期）。

## 3. 信号

### 3.1 token

```ts
function defineSignal<S extends object>(definition: {
  /** Unique like a task or document kind; must not contain "/". */
  readonly name: string;
  readonly version: number;
  /** A pi-schema schema of a JSON value; the value type is Static<S>. */
  readonly schema: S;
  /** A value stored by an older version, to the current shape. */
  readonly migrate?: (value: JsonValue, fromVersion: number) => Static<S>;
}): SignalToken<Static<S>>;

interface SignalToken<T> {
  readonly name: string;
  readonly version: number;
  /** The key of one wait; JSON, used in sleeps and parks. */
  key(key: string): SignalKey<T>;
}

/** JSON: the token's name and the wait's key. `T` is a phantom type. */
type SignalKey<T> = { readonly signal: string; readonly key: string; readonly "~value"?: T };
```

键是非空字符串。信号值是 JSON：接受非 JSON 值的 schema（pi-schema 的 `bigint()`、`bytes()`）被 `defineSignal` 拒绝，非 JSON 的投递返回 `invalid`。值通过 `readSignal()` 读取（第 3.3 节），它用 `migrate` 迁移旧版本存储的值并对照 schema 检查；缺少 `migrate`、它抛出异常、无效结果，或存储版本比 token 版本新时抛出异常。抛出发生在该代码任何抛出发生之处：任务阶段出错（spec §5.1 规则 4），`execute()` 以 `tool_error` 结果结束，`beforeTool` 钩子以错误文本阻止调用（spec §7.2）。

### 3.2 投递

```ts
type SignalResult = "delivered" | "duplicate" | "invalid" | "closed" | "not_found";

interface Harness {
  /** tx.signal() in a commit of its own. */
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T, context: Context): Promise<SignalResult>;
}
interface Tx {
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T): Promise<SignalResult>;
}
```

`tx.signal()` 读取任务记录，并按顺序：

1. 没有任务时 `not_found`；终端、`completing` 或中止标记任务时 `closed`；
2. 值不匹配 token schema 时 `invalid`；
3. 键持有值（消费与否）时 `duplicate`，过期时 `closed`；
4. 任务正睡眠在该键且其 `until` 已过时 `closed`；该键在同一提交中标记过期；
5. 否则以 token 的版本存储值并返回 `delivered`。

任务无需正睡眠在该键：在它仍运行时或睡眠在其他键时投递的值被保留，之后对该键的 sleep 立即唤醒。`delivered` 表示已持久接受，不是已消费：任务可以在不等待该键的情况下结束。

`tx.signal()` 读取表：如 `admit(tx)` 一样，它在提交的第一次表写入之前进行，之后调用抛出 `ReadAfterWrite`（spec §12）。其结果在提交存储前是暂定的。
`Harness.signal()` 像 `submit()` 一样启用调度，并加入宿主在其之前设置恢复唤醒的调用（spec §5.6）。两者都不检查调用者：认证发送者是宿主的职责。

### 3.3 存储与读取

键的状态位于任务 memos 中预留前缀 `pi.signal.` 下：`pi.signal.<signal name>/<key>`（信号名不含 `/`），持有 `{ version, value }`、`{ expired: true }`，以及一旦 wake 使用它后的 `consumed: true`。Memos 已具有所需生命周期（spec §5.2）：通过检查点、对账、交接和迁移保留，随终端或 `completing` 状态丢弃。`pi.` memo 前缀保留给 pi 核心；钩子已经为其 memo 名称加前缀（spec §7.2）。

在一个事务内，对任务记录的每次写入（信号、过期和已消费标记、状态更改）都与该事务的最新候选记录组合，因此没有写入会擦除另一个；终端或 `completing` 替换像今天一样丢弃 memos。

代码无需等待读取键：

```ts
type SignalState<T> = { readonly kind: "value"; readonly value: T } | { readonly kind: "expired" };

interface TaskRuntime {
  /** The key's state, the value migrated to the token's version; undefined while nothing came. */
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
}
```

`HookApi` 和 `ToolExecutionApi` 获得相同方法。值保持可读直到任务结束。

### 3.4 每个键一次等待

一个键服务一次等待。在键上唤醒任务的预留将其标记为已消费；在已消费或已过期键上 sleep 拒绝（对任务，提交抛出异常；对工具或 `beforeTool` 钩子，调用以 `tool_error` 结果结束，代码 `invalid_park`，第 4.2 节）。否则再次睡在刚唤醒它的键上的阶段会立即唤醒，永远循环，重启上限也无法阻止。在任何 wake 使用之前提前投递的键值不是已消费：sleep 立即唤醒。对同一种信号的第二次等待使用新键（`ci-1`、`ci-2`）；第一次的 webhook 重试得到 `duplicate`。

### 3.5 大小

值没有大小限制，每个任务的键也没有。规则：大内容不进入任何落入任务记录的内容（信号值、检查点、wake），因为调度器在内存中镜像活跃记录并在每次写入时重写它们。大载荷进入宿主先写入的文档，或留在原处；信号携带引用（文档 ID、用于获取日志的 CI 运行 ID）。
## 4. 工具

### 4.1 API

```ts
type ToolPark<C extends JsonValue = JsonValue> =
  | { readonly kind: "sleep"; readonly checkpoint?: C; readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] }
  | { readonly kind: "wait"; readonly checkpoint?: C; readonly on: readonly TaskId[]; readonly policy: JoinPolicy };

type ToolRegistration<TParameters extends object = object, TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue> =
  Tool<TParameters> & {
    // ... as today, and:
    execute(
      args: ToolArgs<TParameters>,
      api: ToolExecutionApi<TDetails, C>,
      context: Context,
    ): Promise<ToolExecutionResult<TDetails> | ToolPark<C>>;
    /** Clean up the external work of a call that parked (section 4.2, "Cleanup"). A throw is reported. */
    cancel?(args: ToolArgs<TParameters>, api: ToolExecutionApi<TDetails, C>, context: Context): Promise<void>;
  };

interface ToolExecutionApi<TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue> {
  // ... as today, and:
  /** Why this run started; undefined on a fresh call. */
  readonly wake: WakeReason | undefined;
  /** What the call last parked with; undefined on a fresh call or a park without one. */
  readonly checkpoint: C | undefined;
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
}

function defineTool<TParameters extends object, TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue>(
  tool: ToolRegistration<TParameters, TDetails, C>,
): ToolRegistration<TParameters, TDetails, C>;
```

工具通过返回 `ToolPark` 而不是结果来挂起：`sleep` 等待时间、信号或两者；`wait` 等待调用的任务拥有的任务（第 4.4 节）。调用通过以相同参数和设置的 `api.wake` 再次调用 `execute()` 来再次运行。新调用的 `api.wake === undefined`。同时具有 `sleep` 和 `wait` 的对象，或具有任一者同时还带结果字段（`output`、`structuredOutput`、`isError`、`details`、`diagnostics`、`usage`、`control`）的对象无效（代码 `invalid_park`）。

```ts
import { obj, oneOf, str } from "@earendil-works/pi-schema";

const HOUR = 60 * 60 * 1000;

const CiResult = defineSignal({
  name: "app.ci-result",
  version: 1,
  schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }),
});

// The host's webhook registry ("when the webhook for `match` arrives, signal this key to this task"; durable,
// idempotent) and the CI service's client, as this example assumes them.
declare const webhooks: { expect<T>(match: string, taskId: TaskId, token: SignalToken<T>, key: string, context: Context): Promise<void> };
declare const ci: {
  trigger(input: { ref: string; correlationId: string; idempotencyKey: string }, context: Context): Promise<{ id: string }>;
  cancel(buildId: string, context: Context): Promise<void>;
  cancelByKey(idempotencyKey: string, context: Context): Promise<void>;
};

const CiParameters = obj({ ref: str() });

const runCi = defineTool<typeof CiParameters, JsonValue, { buildId: string }>({
  name: "run_ci",
  description: "Run CI on a git ref and report the result",
  parameters: CiParameters,
  replay: "safe",
  async execute({ ref }, api, context) {
    // Read from the live record in memory: the result, the deadline's expiry, or nothing yet (a fresh call).
    const state = await api.readSignal(CiResult, "done", context);
    if (state?.kind === "value") {
      const { status, logUrl } = state.value;
      return { output: [{ type: "text", text: `CI ${status}: ${logUrl}` }], isError: status !== "passed" };
    }
    if (state !== undefined) {
      return { output: [{ type: "text", text: `CI build ${api.checkpoint?.buildId} never reported` }], isError: true };
    }
    // A fresh call. The tool's own idempotency key with CI, stable across reruns (memos are first-writer-wins).
    const runId = await api.memo("ci.run", crypto.randomUUID(), context);
    // Register before triggering, so a fast webhook already finds this task.
    await webhooks.expect(runId, api.taskId, CiResult, "done", context);
    const build = await ci.trigger({ ref, correlationId: runId, idempotencyKey: runId }, context);
    return { kind: "sleep", checkpoint: { buildId: build.id }, signals: [CiResult.key("done")], until: api.now() + 2 * HOUR };
  },
  async cancel(_args, api, context) {
    if (api.checkpoint !== undefined) await ci.cancel(api.checkpoint.buildId, context);
    else await ci.cancelByKey((await api.memo<string>("ci.run", context))!, context);
  },
});
```

### 4.2 工具任务

`pi.tool` 变为版本 4：

```ts
type ToolTaskCheckpoint =
  | { phase: "call" }
  /** Intent: `execute()` runs in this phase; reached again only by recovery. */
  | { phase: "execute"; arguments: JsonObject; replay: "safe" | "unsafe"; wake?: WakeReason; checkpoint?: JsonValue }
  /** The call is parked; `sleeping` or `waiting` holds this checkpoint. */
  | { phase: "parked"; arguments: JsonObject; replay: "safe" | "unsafe"; checkpoint?: JsonValue };
```

**挂起。** 当 `execute()` 返回 `ToolPark` 时，处理器关闭调用的嵌套调用准入并让已准入提交落地，如同调用方 settle 之前（spec §7.3），但不中止调用的活跃嵌套调用：挂起不是 settle。它停止进度节流并 await 进行中的提交。然后一个提交持久化最新缓冲的 details 和 diagnostics（结算待处理的 `details()` promise，与今天结果提交相同），将槽位状态设为 `"sleeping"` 或 `"waiting"` 并清除其输出（details 和 diagnostics 保留在槽位中），写入检查点 `parked`，并提交挂起中的 `sleeping` 或 `waiting` 状态。违反规则的挂起（没有 `until` 且没有非空 `signals`、已消费或过期键、`on` 命名调用任务不拥有的任务、混合对象）变为 `tool_error` 结果，代码 `invalid_park`，经过 `afterTool` 链，任务以 `failed` 结束，如同 `execute()` 抛出异常。

**唤醒。** 从 `parked` 的预留将任务改为 `running`，检查点 `parked` 及其 `wake`。然后 `parked` 处理器：

1. 像 `call` 一样解析工具（spec §7.3）。不再解析的工具结算 `tool_unavailable` 结果，不调用 `cancel`（其代码已消失），任务以 `failed` 结束，因此调用拥有的、已无人监督的工作被中止（spec §8.4）；报告该失败；
2. 提交 intent：`execute` 带参数、当前重放策略、wake 和检查点，槽位 `running` 通过延迟提交；
3. 在同一处理器中以设置的 `api.wake` 和 `api.checkpoint` 运行 `execute()`，并像 `call` 一样处理其返回：结果结算调用，挂起再次挂起。

`execute` 的**恢复**是今天的规则：当存储和当前策略都为 `safe` 时，`execute()` 以存储的参数、wake 和检查点再次运行；否则调用结算为 `interrupted`。关闭和崩溃都留下 `execute`，因此重放不安全的运行从不重复。

**清理。** `cancel` 清理外部工作可能仍活跃而工具代码不运行的调用：

- 中止处理器在检查点为 `parked` 时，或对带 `wake` 的 `execute`（被截断的唤醒运行、在进入 `execute()` 前中止，或重启后被标记中止）运行 `cancel`；
- 当检查点为带 `wake` 的 `execute` 时，恢复在 `interrupted` 结果之前运行 `cancel`；
- 当挂起的提交因调用在此期间被标记中止而被拒绝时，运行调用在结束前运行 `cancel`，`api.checkpoint` 设为挂起的检查点，清理上下文不被中止取消（只有 Harness 的关闭会取消）。挂起的检查点不被存储；在此 `cancel` 完成前的崩溃使调用留在 `execute`，中止处理器运行不带它的 `cancel`，因此 `cancel` 回退到工具自己的幂等键，与首次运行相同。

`cancel` 不在以下情况运行：挂起在 `call` 的调用（第 5 节：没有工具代码运行）、挂起前被截断的首次运行（工具自己的幂等键是找到其工作的唯一方式，第 11 节）、超过重启上限，或工具不再解析：此类挂起调用的中止结算为 `aborted` 而不调用 `cancel`，并报告。`execute()` 运行时，中止通过其上下文到达工具，工具自行清理；中止处理器的 `cancel` 随后也可能运行，因此 `cancel` 是幂等的。在 `cancel` 中，`api.wake` 为 undefined，`api.checkpoint` 是最后一次挂起的检查点；`cancel` 不启动嵌套调用或任务。挂起的 `cancel` 持有 Stop，如缓慢的 `afterTool`。抛出异常被报告，调用仍然结束。

**输出与计时。** 每次运行以空输出开始；details 和 diagnostics 跨运行保留在槽位中，运行向它们添加，因此省略 `details` 的结果得到最新值，结果的 diagnostics 是槽位的。唤醒运行的安全重跑只清除槽位输出，不清除其 details 和 diagnostics（今天的安全重跑清除全部三项）；被中断运行记录的 diagnostics 保留。`progress: false` 的嵌套调用不向其槽位写入 details 或 diagnostics，因此其运行之间没有结转。
工具任务写入的每个结果的 `durationMs` 是 Harness 时钟上从任务的 `startedAt` 到结果提交的时间跨度：包括门等待、挂起、崩溃停机和重跑（今天它只测量最后一次 `execute()` 尝试，从未执行的结果没有该值）；没有 `startedAt` 的记录保留今天的测量。`NestedToolExecutionResult.durationMs` 和槽位摘要同样适用。

**钩子。** `beforeTool` 在 intent 之前运行，intent 提交后永不再运行；`afterTool` 在最终结果上运行。两者都看不到 `execute()` 的挂起。

**中止消息。** 中止处理器对重启标记调用的消息命名它所在阶段，包括 `parked`（"was not started" 仅对 `call` 正确）。

### 4.3 重放不安全的工具

重放不安全的工具可以挂起。其挂起期间重启不中断任何东西，其子任务被保留（第 2.5 节）。

### 4.4 嵌套调用和子任务

```ts
interface ToolExecutionApi {
  /** As today: start or find the nested call, wait, return its result. */
  executeTool(name: string, args: JsonObject, context: Context, options?: { key?: string; progress?: boolean; wait?: true }): Promise<NestedToolExecutionResult>;
  /** wait: false: start or find it, return a handle at once. */
  executeTool(name: string, args: JsonObject, context: Context, options: { key?: string; progress?: boolean; wait: false }): Promise<NestedToolCall>;
  /** As today; with a key, a later call with the same key returns the existing task instead of creating one. */
  createTask<I, S extends { phase: string }, R, H extends object>(
    task: Task<I, S, R, H>,
    input: I,
    options: Omit<TaskOptions, "conversationId"> & { readonly key?: string },
    context: Context,
  ): Promise<TaskId<R>>;
}

type NestedToolCall = {
  readonly taskId: TaskId;
  /** The stored result once the nested call is terminal; otherwise waits for it. */
  result(context: Context): Promise<NestedToolExecutionResult>;
};
```

带 `wait: false` 的 `executeTool()` 使用调用的现有键映射（`NestedCallDoc`，spec §7.3）及其重用规则：带键的首次调用创建嵌套调用并在同一提交中记录；之后带该键的调用（同一次运行、重跑或之后的唤醒中）返回它；另一个工具名或其他参数抛出异常。

带键的 `createTask()` 在同一映射中以其键记录任务，作为其自身的种类（`{ kind: "task"; taskId }` 位于嵌套调用的 `{ kind: "nested"; taskId }` 旁；没有 `kind` 的已存储成员，写于本版本之前，是嵌套调用），具有相同的键校验。之后带该键的调用返回任务；另一个任务种类或其他输入抛出异常。一种种类使用的键对另一种抛出异常。无键的 `createTask()` 像今天一样创建任务。

默认嵌套调用键是运行中的位置（`1`、`2`、...），与今天相同。唤醒后同一位置可能意味着不同调用，因此当 `api.wake` 设置时，没有显式键的 `executeTool()` 和无键的 `createTask()` 抛出异常。

```ts
import { obj, str } from "@earendil-works/pi-schema";

type ResearchCheckpoint = { done: TaskId[] };
const ResearchParameters = obj({ x: str(), y: str() });

const research = defineTool<typeof ResearchParameters, JsonValue, ResearchCheckpoint>({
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
    if (open.length > 0) return { kind: "wait", checkpoint: { done: [...done] }, on: open.map((call) => call.taskId), policy: "any" };
    const [ra, rb] = await Promise.all([a.result(context), b.result(context)]);
    return { output: [{ type: "text", text: `${String(ra.structuredOutput)}\n${String(rb.structuredOutput)}` }] };
  },
});
```

以 `wait: true` await `executeTool()` 的工具仍会在嵌套调用持续期间持有其调用，即使嵌套调用挂起；只有在其句柄上挂起的工具才让 Session 空闲。spec §5.4 的 "嵌套调用仅在其重放安全调用方运行时运行" 对在其句柄上挂起的调用方不再成立。代码模式以这种方式挂起其 VM 是单独工作（第 12 节）。（之后已构建：代码模式在其脚本的挂起调用上挂起，spec §7.6 "Parking"。）

### 4.5 等待子智能体

提交记录可以请求在其结算时发送信号：

```ts
type SubmissionDraft = /* as today */ & {
  /** When the submission settles, deliver SubmissionSettled to `taskId` under `key`, in the settling commit. */
  readonly notify?: { readonly taskId: TaskId; readonly key: string };
};

/** Built in. Its value is what Submission.wait() resolves to. */
const SubmissionSettled: SignalToken<SettledSubmissionRecord>;
```

投递是结算提交的组装工作，如同 `tx.settleSubmission()` 的解析（spec §8.2）：它在提交的表写入之后对事务的候选记录运行，针对提交结算的每个提交记录（通过 `settleSubmission()`、结算写入的放置，或创建即已结算的记录），每次提交任意数量。它对候选任务记录遵循 `tx.signal()` 的规则；`closed` 或 `not_found` 结果不会使结算提交失败。在工具 sleep 之前结算的提交记录是提前信号，sleep 立即唤醒。

```ts
import { obj, str } from "@earendil-works/pi-schema";

// The answer entry's text, read from the settled record's answer entry.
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
        if (state?.kind === "value") {
          const settled = state.value;
          if (settled.status !== "done") return { output: [{ type: "text", text: `Subagent ended: ${settled.status}` }], isError: true };
          return { output: [{ type: "text", text: await answerText(api, settled, context) }] };
        }
        // The parent's own selection without this extension (spec §7.3), computed before the commit.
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
        return { kind: "sleep", signals: [SubmissionSettled.key("answered")] };
      },
    }),
  ],
});
```

子智能体工作时，Session 本来就活跃；一旦它也挂起（询问人、等待 CI），每个任务都挂起，Session 空闲。
## 5. 工具运行前的门

### 5.1 `beforeTool` 可以睡眠

```ts
interface ToolHooks {
  beforeTool(
    call: ToolHookCall,
    api: HookApi,
    context: Context,
  ): HookResult<{
    readonly arguments?: JsonObject;
    readonly block?: string;
    /** New: park the call before it runs. */
    readonly sleep?: { readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] };
  }>;
}

interface HookApi {
  // ... as today, and:
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
  /** The Harness clock. */
  now(): number;
}
```

链与今天相同：按扩展顺序替换参数；第一个 `block` 或 `sleep` 停止它。`sleep` 将工具任务提交为 `sleeping`，检查点仍为 `{ phase: "call" }`，槽位 `status: "sleeping"`。intent 之前的每次唤醒都从头再次运行整个 `call` 阶段：解析、修复、校验、按扩展顺序的每个 `beforeTool`、再次校验。等待过的钩子用 `api.readSignal()` 读取其键（值、过期或尚无内容），并通过、阻止或在新键上睡眠。仅当整轮以没有 block 或 sleep 结束时调用才执行；intent 提交后 `beforeTool` 永不再运行。第 2.1 和 3.4 节的规则适用于 sleep；违反以 `invalid_park` 结束调用。

```ts
import { bool, obj } from "@earendil-works/pi-schema";

const Approval = defineSignal({ name: "approvals.decision", version: 1, schema: obj({ allow: bool() }) });
const DAY = 24 * 60 * 60 * 1000;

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
        // One deadline per question, fixed at the first pass: later passes (wakes, registry changes) keep it.
        const until = await api.memo(`approvals.until.${key}`, api.now() + DAY, context);
        if (state === undefined) return { sleep: { signals: [Approval.key(key)], until } };
        if (state.kind === "expired") return { block: "No approval within a day" };
        return state.value.allow ? undefined : { block: "Not approved" };
      },
    }),
  ],
});
```

显示问题的组件保留自己的记录，并用调用槽位中的任务 ID 调用 `harness.signal()`。批准绑定到它看到的参数：之后替换参数的 `beforeTool` 可能让调用以无人批准过的参数运行。将参数更改排在批准之前是宿主的组合（第 9 节），不是 Durable 的保证。

### 5.2 注册表更改

`call` 阶段重跑，因此已安装的门在以下情况决定：

- 工具任务挂起在 `call` 时发生注册表发布：它被唤醒；
- 阶段快照以来注册表已更改时 `beforeTool` sleep 提交：sleep 被存储，调度器立即唤醒它，如同发布（处理器不能自行获取新快照）；
- 打开后的第一次调度遍历发现挂起在 `call` 的工具任务：它被唤醒，因为注册表可能与其挂起时不同。

此类唤醒不携带 `wake`。当 sleep 的 `until` 已经过去时，它改走截止时间路径：wake 为 `expired`，没有值的列出键标记为过期，因此迟到的投递返回 `closed`。带截止时间睡眠的门将其固定一次（例如在 memo 中），以便后续轮次不移动它。

挂起在 `execute()` 的调用不受影响（第 4.2 节）。

### 5.3 钩子与持久写入

钩子没有 `commit`：钩子回答问题；提问的任务提交决定。写入其他地方的钩子（插件自己的存储，即使在同一数据库中）执行外部效果：它与任务提交不原子，随阶段重跑（intent 之前的每次唤醒以及崩溃后），因此通过从任务派生的键保持幂等，它保留的任何东西从调用结果中释放。`afterTool` 在工具任务写入的每个结果上运行，包括被阻止、中止和不可用的（spec §8.4），但超过重启上限以及调度器出错或孤立的工具任务除外；那里由插件对照任务图对账。

## 6. 启动任务的钩子

只有 `beforeTool` 挂起其任务，且仅因为它所在的 `call` 阶段在 intent 之前，并在每次唤醒时整体重跑（第 5 节）。生成的钩子位于其阶段中间，重跑会重复模型请求或分类，因此它们从不挂起生成。其中两个可以改为返回任务，生成将其创建为子任务并用 `allSettled` 等待，如同对 `afterRun` 那样（spec §8.3）。生成的子任务是其普通拥有工作：Stop 和空闲等待包括它们，中止首先级联到它们。请求的任务通过 `finish` 应用的检查（spec §8.3：已安装的非内置任务、JSON 输入、有效的 `initial()`）；未通过的请求报告为钩子的 `extension_error` 并跳过。

```ts
interface GenerationHooks {
  /** All observers today; may now request tasks, concatenated in extension order. */
  afterTools(assistant: EntryId, results: readonly EntryId[], api: HookApi, context: Context): HookResult<{ readonly tasks: readonly HookTask[] }>;
  /** The first result wins: a continuation now, or tasks whose result may carry one. */
  onYield(answer: AssistantMessage, api: HookApi, context: Context): HookResult<{ readonly kind: "continue"; readonly continue: UserInput } | { readonly kind: "tasks"; readonly tasks: readonly HookTask[] }>;
}

/** What an onYield task completes with to continue the run. */
type YieldDecision = { readonly continue?: UserInput };
/** What an afterTools task completes with to end the run after this round. */
type AfterToolsDecision = { readonly terminate?: true };
```

`pi.generation` 变为版本 3，具有两个阶段。

**`afterTools`。** 在 `tools` 阶段，轮次完成后询问钩子。当它们请求任务时，一个提交创建它们并等待在 `{ phase: "afterTools"; assistant; tools; tasks }`。它们变为终端后，该阶段执行 `tools` 阶段今天在其观察者之后执行的操作（控制、交接、终止、`maxTurns`、`postTools` 边界、下一次生成）。当任何任务以 `{ terminate: true }` 完成时，轮次以所有调用都请求 `terminate` 的轮次结束方式结束（spec §8.5）：输入以工具调用回答结算 `done`（与今天的 `terminate` 一样，回答可能不含文本），并应用最终边界，或 `afterRun` 的 `finish`。否则任务在其终端提交中通过提交 steer（`whenBusy: "steer"`）回答运行；边界像任何 steer 一样放置它（在终止轮次中最终边界将其作为用户项；在 `maxTurns` 时由 `afterFailedRun` 决定）。既不是缺失也不是 `AfterToolsDecision` 的结果报告为钩子的 `extension_error` 并忽略。任务存在之前的崩溃再次询问钩子；之后恢复等待。中止、重启上限和调度器的清理像在 `tools` 中一样结束运行。

**`yield`。** 当第一个 `onYield` 结果为 `{ tasks }` 时，对 `stop` 或 `length` 回答进行分类的提交追加回答，保持 `run` 及其输入开放，在 `pi.live` 中记录 `run.yield = { answer, tasks }`，不应用边界，创建任务，并等待在 `{ phase: "yield"; answer; tasks }`。任务从 `run.yield.answer` 读取回答的条目（钩子在条目存在之前运行）。它们全部变为终端后，按创建顺序第一个以持有有效 `UserInput` 的 `{ continue }` 完成的任务提供继续，其应用方式与今天的钩子 `{ continue }` 相同（仅在没有排队 steer、后续消息或重置时）。没有时，运行以今天 `stop` 回答结束的方式结束（`afterRun` 的 `finish`，或最终边界）。其他每个退出（中止、重启上限、调度器故障或孤立）以 `run.yield.answer` 将输入结算为 `done` 并不记录 `runFailure`；调度器的清理为此读取 `run.yield`。

**`onYield` 任务和 `afterRun` 任务是不同时刻**（拥有者保留两者；p3 的说明）：`onYield` 任务决定回答是否成立，此时输入仍开放，因此 `Submission.wait()`、`notify` 和每个等待运行的调用方只看到通过它们的回答；一个决定者胜出，它可以在同一次运行中让智能体回去工作。`afterRun` 任务对已成立的回答采取行动：它们在输入结算为 `done` 后运行，仅当没有应用继续时，每个钩子的任务被连接，且它们只能启动新工作（提交成为新运行）。因此评审是 `onYield` 任务（`afterRun` 评审太晚，其调用方已得到回答），将回答投递到聊天、通知或子智能体报告是 `afterRun` 工作，它只看到经过评审的回答。

## 7. 可见性

- **任务图**（spec §9.4）：`sleeping` 节点显示 `until?` 和 `signals`；`waiting` 节点显示 `policy`。
- **工具槽位**（spec §8.2）：工具和嵌套槽位的 `status` 增加 `"sleeping"` 和 `"waiting"`；`run` 增加 `yield?`。挂起的槽位不持有输出，因此 `pi.live` 基础保持小。`pi.live` 不升版本：新值是添加，回滚不是目标。
- 挂起任务等待的内容，除键和截止时间外（问题的文本、批准的参数），由启动等待的组件保存在自己的状态中，以任务 ID 和键为键。

## 8. 宿主与活性

- 宿主根据 `wake()` 而非任务图或空闲决定其进程是否必须保持运行：活跃工作全部挂起的 Session 不活跃。公共空闲等待仍包括挂起工作；spec §5.1 的保留上下文使用单独的不活动检查，将活跃工作全部挂起的对话计为不活跃。
- 宿主在 `signal()` 之前设置恢复唤醒，如同 `submit()` 之前。
- 空闲时进程退出的宿主（p2 的 worker）仅在其下一个 `at` 已持久交给比它更长寿的东西之后退出，因为 `onWake` 在提交后运行且不被等待。进程已消失的 Session 的信号通过先启动它并打开 Harness 来投递。

## 9. Durable 留给宿主的内容

插件钩子如何组合进 Durable 的注册表（哪个按什么顺序运行、只读观察者、合并多个门的回答、批准之前的参数更改、仅在其他每个门通过后才取资源）是宿主的 harness 设计。它建立在：扩展顺序、带 `block` 和 `sleep` 的 `beforeTool`、每次唤醒和注册表更改时 `call` 阶段的重跑、`readSignal()`、每个结果上的 `afterTool`，以及从 `afterTools` 和 `onYield` 返回的任务。想要自己有门的第三方任务声明其结果可能请求阻止或睡眠的钩子，并自行提交 sleep。

包装器（`wrapTool`）装饰执行且从不挂起。当 Harness 组合工具时，它给每个包装器一个基础，其 `execute()` 记录它返回的每个挂起；组合返回但其基础未返回的挂起变为 `tool_error` 结果，代码 `invalid_park`。映射结果的包装器原样传递挂起。

## 10. 兼容性

- **现有数据和工具：** 运行时不变。版本 3 工具调用按原样迁移；任务和普通 sleep 行为如前。
- **源码更改：** `execute()` 的返回类型拓宽以包括 `ToolPark`（读取工具结果的代码处理挂起）；`until` 在睡眠状态上可选；`JoinPolicy` 和槽位 `status` 增加成员；`executeTool()` 增加重载；`defineTool`、`ToolRegistration` 和 `ToolExecutionApi` 增加带默认值的检查点类型参数；`HookApi` 增加 `readSignal` 和 `now()`；`RunEndTask`/`runEndTask`（1.5.0）更名为 `HookTask`/`hookTask`（`afterRun` 钩子的调用方重命名一个导入）。在 p2 中：`apps/p2/src/runtime/tool-access.ts` 标注 `Promise<ToolExecutionResult>`；`web/transcript.ts` 将 `slot.status` 传入其 `ToolStatus`；`activity/model.ts` 和 `web/transcript.ts` 只测试 `pending` 和 `running`，因此挂起调用在处理 `sleeping` 和 `waiting` 之前会被读为非忙碌。
- **行为：** `durationMs` 报告整个跨度；注册表发布和打开唤醒挂起在 `call` 的调用。
- **版本：** `pi.tool` 4，`pi.generation` 3。无 SQLite schema 更改。不支持回滚到旧 Harness。
- **错误代码：** spec §7.3 的列表增加 `invalid_park`。
- **变更日志：** 实现在 `packages/durable/CHANGELOG.md` 的 `[Unreleased]` 下添加 `### Breaking Changes` 条目，针对 `RunEndTask`/`runEndTask` 更名、`execute()` 拓宽的返回类型、`until` 变为可选、`durationMs` 含义更改；其余进入 `### Added`。

## 11. 陷阱

1. **`execute()` 可能在其挂起存储前运行两次。** 外部调用后的崩溃会重跑重放安全的 `execute()`。使用工具拥有的幂等键，在调用前 memo 化。
2. **挂起前被截断的首次运行不运行 `cancel`。** 其外部工作只能通过工具自己的幂等键找到。
3. **`cancel` 可能运行多次**（工具自己的中止处理后、崩溃后）：使其幂等。
4. **Webhook 重试**得到 `duplicate`；中止后或截止时间后的信号得到 `closed`。宿主将两者都作为最终结果回应。
5. **一个键服务一次等待**（第 3.4 节）。多键 sleep 的其他键在一个键唤醒它后保持开放：之后的值保留给之后的 sleep。
6. **信号值来自外部。** schema 在投递时检查其形状；它们的含义由接收方检查。
7. **`beforeTool` 在 intent 之前的每次唤醒以及注册表更改时重跑**：其副作用幂等，批准绑定到它看到的参数（第 5.1 节）。
8. **await 挂起嵌套调用的调用方**（`wait: true` 的 `executeTool()`，今天的代码模式）保持其调用。（之后已构建：代码模式在其脚本的挂起调用上挂起，spec §7.6 "Parking"。）
9. **挂起调用保持其运行忙碌**：新消息排队并在轮次后放置；Stop 是出路。
10. **空闲的宿主**在退出前将其下一个 `at` 交给持久的东西（第 8 节）。

## 12. 未决问题

无。

已决定（拥有者，2026-11-09）：`afterTools` 任务可以用 `{ terminate: true }` 结束运行（第 6 节），如同所有调用都请求 `terminate` 的轮次结束；`RunEndTask`/`runEndTask`（1.5.0 发布）更名为 `HookTask`/`hookTask`，由钩子生成的任务；`run.yield` 保留在 `pi.live` 中；对模型请求设门（`beforeRequest` 睡眠）推迟；代码模式挂起其 VM 是单独工作，earendil-works/pi#11981。（之后已构建：代码模式在其脚本的挂起调用上挂起，spec §7.6 "Parking"。）

## 13. 示例

构建在 `packages/durable/test/examples/` 中添加可运行示例，使用现有格式（头部说明它展示什么及如何运行、注释步骤、打印结果；伪模型提供方、内存存储），编号在 `37-harness-registry.ts` 之后。每个展示一个概念及其崩溃或中止情况：

| 示例 | 展示 |
| --- | --- |
| `38-signals.ts` | `defineSignal`、`harness.signal()` 结果（`delivered`、`duplicate`、`invalid`、`closed`、`not_found`）、保留提前信号并立即唤醒 sleep |
| `39-ask-a-person.ts` | 带截止时间在信号上睡眠的插件任务：先回答，然后第二次运行过期；`wake.reason` 和 `readSignal()`；睡眠时 `wake()` 不活跃 |
| `40-tool-waits-for-webhook.ts` | 在信号上挂起的工具（`run_ci` 带伪 CI 客户端和 webhook 注册表）：挂起、投递、唤醒、结果；挂起前崩溃（幂等 memo）和挂起期间 Stop（`cancel`） |
| `41-tool-polls.ts` | 按时间挂起并带退避轮询伪作业直到完成的工具 |
| `42-parallel-children.ts` | `executeTool(..., { wait: false })`、`{ wait: { on, policy: "any" } }`，跨唤醒按键收集结果 |
| `43-subagent-waits.ts` | 在 `SubmissionSettled`（`notify`）上挂起的子智能体工具，同时其子对话在一个人上挂起 |
| `44-approval-gate.ts` | 在按参数摘要键控的批准上睡眠的 `beforeTool` 门，带 memo 化截止时间；第二个门（安静时段）在每次唤醒时再次询问；拒绝和过期作为阻止 |
| `45-review-on-yield.ts` | `onYield` 钩子返回评审任务，其 `{ continue }` 将智能体送回；期间排队的用户消息胜过继续 |
| `46-after-tools-terminate.ts` | `afterTools` 任务询问人是否继续："go on" 时 steer，"stop" 时 `{ terminate: true }` |

每个示例还在工作挂起时打印 `harness.wake()`，以便宿主作者看到什么让进程保持存活。

## 14. 评审记录

第三版由 gpt-6-astra、gpt-6.1-sol 和 claude-opus-5-5 对照 spec.md 和代码评审。此处修复：

- 已填充键拒绝破坏了提前投递（三者）：唤醒预留将其键标记为已消费，只有已消费或过期键拒绝。
- 提交通知在结算提交的表写入后无法调用 `tx.signal()`（三者）：投递是组装工作，每次提交任意数量，从不让提交失败。
- 同一事务中的整记录替换可能擦除信号写入（三者）：写入对最新候选组合。
- 唤醒步骤直接分派到 `execute`，只有恢复可以到达它（astra）：预留保持检查点 `parked`，其处理器提交 intent 并运行工具。
- 唤醒 intent 与进入 `execute()` 之间、被拒绝的挂起提交后，或重启标记的唤醒运行没有路径负责清理（三者）：第 4.2 节的清理规则。
- `abandonOnRestart` 规则相互矛盾并遗漏唤醒预留与 intent 之间的崩溃（三者）：基于拥有者检查点的一条规则，其优先。
- 注册表唤醒与运行中的 `beforeTool` 竞争，并因重启丢失（三者）：在 sleep 提交时检查快照，在发布和打开时唤醒。
- `Wake` 已命名 `Harness.wake()` 的类型（三者）：改为 `WakeReason`。
- 第 4 版的增量评审（三者）发现：进度只比较检查点（现为省略 `wake` 的整个状态）；注册表和打开唤醒移动门截止时间并跳过过期（截止时间路径；截止时间 memo 化）；"rerun instead of sleeping" 无法实现（提交，然后立即唤醒）；`HookApi` 没有 `now()`；被拒绝挂起的 `cancel` 在中止上下文中运行；恢复丢弃携带的 details；旧键映射成员缺少 `kind`；pi-schema 接受非 JSON 值；自信号抛出与 `notify` 冲突（已移除，写入组合）；子智能体示例用宿主默认值替换了父级选择；被移除工具的唤醒留下无人监督的拥有工作（现为 `failed`）；`read()` 失败；中止工具已移除的挂起调用。astra 的迟到回答补充：在挂起时刷新缓冲元数据，`{ sleep, wait }` 同时无效，`durationMs` 覆盖每个结果。
- `defineSignal` 无法推断其值类型，sleep 用记录类型而示例传 token，`is()` 无法迁移不可变 wake（三者）：`defineSignal<S extends object>` 基于 pi-schema schema，`SignalKey` 是 JSON 记录，`readSignal()` 是读取值的唯一方式（拥有者在评审后：wake 仅命名键，无 `token.read()`）。
- `HookApi` 缺少 `readSignal`，门无法区分过期与尚未回答（opus、astra）：在 `HookApi` 上添加 `readSignal()`，返回 `{ kind: "value", value } | { kind: "expired" } | undefined`。
- 任务的 wake 被 intent 重新提交丢弃并计为进度（opus）：wake 保持到检查点更改；进度比较检查点。
- 包装器的挂起无法与基础的区分，混合对象未定义（opus）：插桩基础；混合对象无效。
- `defineTool` 检查点的类型、带键 `createTask` 身份、跨运行槽位内容、空挂起、唤醒但已移除的工具、`durationMs` 范围、钩子任务校验、memo 名称歧义、`wake()` 和检查中的 `"any"`、投递顺序（现为 `signals` 顺序而非时钟）、单独的不活动检查、槽位状态的 p2 消费者、错误代码以及措辞（书和 spec）。
- 作为不需要而移除（opus）：`cancel` 的检查点参数（它读取 `api.checkpoint`）和 `pi.live` 版本提升。Opus 还提议将 `expired` wake 原因合并进 `time`；拥有者保留两者。
- 评审后，拥有者：wake 仅命名键；`readSignal()` 是读取值的唯一方式，`token.read()` 已移除。