# Durable 规范

`@earendil-works/pi-durable` 是一个持久、可扩展的智能体 harness。本文档是规范性文档。它按如下方式使用现有包类型：

```ts
import type { Context } from "@earendil-works/chord/context";
import type { Draft, Op } from "@earendil-works/chord/delta";
import type { JsonRepresentation, JsonValue } from "@earendil-works/chord/json";
import type { WatchCall, WatchEnd, WatchHandle } from "@earendil-works/chord/watch";
import type {
  AssistantMessage,
  CacheRetention,
  DeferredHandle,
  Message,
  Models,
  ModelThinkingLevel,
  TextContent,
  Tool,
  ToolCall,
  ToolReference,
  ToolResultMessage,
  Transport,
  UserMessage,
} from "@earendil-works/pi-ai";
import type { ExecutionEnv } from "@earendil-works/pi-durable/env";

type JsonObject = { [key: string]: JsonValue };
type TaskOutcomeError = { message: string; detail?: JsonValue };
```

Durable 以 pi-ai PR [#9548](https://github.com/earendil-works/pi/pull/9548) 中的对话记录 `SystemMessage` 契约为目标。该 PR 落地后，`Message` 会包含该类型。

核心规则是：

> 一个 Session 原子地提交不可变条目、完整任务记录以及 Chord 跟踪的文档。只有已提交的状态才可观察。标记为 deferred 的提交可以在存储前被观察（第 4.1 节）。

## 1. 术语与不变量

- 一个 **Session** 拥有唯一一条变更线、对话、条目、任务、提交记录和文档。
- 一个**对话**是一个对话记录作用域。它可以 fork 另一个对话。
- 一个**条目**是一条不可变对话记录。
- 一个**任务**是附加到一个对话上的持久状态机。
- 一个**文档**是由 Chord 操作以及偶尔的完整 base 表示的可变 JSON 状态。
- 一个**定义**是描述一个文档或文档族的类型化 token。
- 一个**source** 向 Chord 暴露已提交的文档变更，而不暴露可变对象。
- 一个**轮次**（turn）是一次助手回答及其发起的工具调用。一次**运行**（run）是从被接纳的输入到最终回答的轮次序列；轮次边界（第 6 节）位于其轮次之间。运行活跃时，对话处于忙碌状态。

必须满足的不变量：

1. 一次 Session 提交在所有记录和文档写入上是原子的。
2. 已存储的提交在 Storage 使其持久后发布一次：在其存储调用结算后、按变更线顺序发布（第 4 节），即使该调用随后拒绝也是如此；在持久之前失败的提交不发布任何内容。一旦 Session 已失败，不再发布任何内容：如果某次提交的调用在另一次错误导致 Session 失败后才结算，或其发布轮次排在其后，则它是持久的但未发布，重新打开会恢复它（第 10.1 节）。延迟提交（第 4.1 节）在内存采纳它时、且其之前的提交已发布后，发布给 watch 和对话视图；在被存储后，发布给 `observeCommits()`。
3. 所有可见进度都是持久的，延迟提交所持有者除外：watch 看到的内容可能领先 Storage 最多该提交的窗口（`withinMs`），崩溃会丢失它。只有当调用方如此标记，并且它仅更改现有 latest 或 initial-fork 对话文档时，提交才是延迟的（第 4.1 节）。每个已存储文档都是内存曾经拥有的某个状态。
4. 外部效果不在 Session 变更事务内运行。
5. 条目和 ID 不可变，在已提交写入后永不复用。
6. 文档草案在其事务回调结算时被完全撤销：Session 在该点同步准备或中止每个打开中的变更。赋入草案的值按值复制，且必须是严格 JSON。
7. 变更线一次运行一个提交回调；它们的存储过程可以重叠（组提交，第 4 节）。回调从不观察未发布提交写入的内容：在它首次读写此类键时，它会等到该提交被存储并发布。提交按变更线顺序发布，每个结果也按变更线顺序交付。Commit/close 观察者同步运行，仅用于捕获不可变状态；文档状态和 watch 用户回调稍后作为微任务运行，变更线从不等待它们。
8. 存储错误对打开的 Session 是致命的（第 10.1 节），必须重新打开。使其失败的提交不发布任何内容，除非 Storage 已使其持久（持久性回执）。准备和检查点失败发生在存储接纳之前，正常回滚。

## 2. 核心记录

具体的 JSON 表示可以添加簿记字段，但必须保留这些约定。

```ts
declare const idBrand: unique symbol;
type Id<Kind extends string, Type = unknown> = number & {
  readonly [idBrand]: {
    readonly kind: Kind;
    readonly type: Type;
  };
};
type ConversationId = Id<"conversation">;
type EntryId = Id<"entry">;
type TaskId<Result = unknown> = Id<"task", Result>;
type SubmissionId = Id<"submission">;
type DocumentId = Id<"document">;

declare const seqBrand: unique symbol;
/** Strictly increases between commits; gaps are permitted. */
type Seq = number & { readonly [seqBrand]: "sequence" };
const ROOT_CONVERSATION_ID = 1 as ConversationId;

type ConversationOwnership =
  | { readonly kind: "ownerless" }
  | { readonly kind: "task"; readonly taskId: TaskId };

type ConversationRecord = {
  readonly id: ConversationId;
  readonly parent?: {
    readonly conversationId: ConversationId;
    readonly at: EntryId;
  };
  readonly owner?: {
    readonly conversationId: ConversationId;
    readonly taskId: TaskId;
  };
};
```

所引用的 pi-ai 成员是：

```ts
interface SystemMessage {
  role: "system";
  content: string | TextContent[];
  sections?: Record<string, string | null>;
  toolsAdded?: Tool[];
  toolsRemoved?: ToolReference[];
  timestamp: number;
}
```

在 pi-ai 中，`content` 在首条消息上是基础提示词，在后续消息上是附加指令文本。`sections` 是有序的命名补丁：字符串添加或替换一个 section，`null` 移除它。在单条消息内，`toolsRemoved` 在 `toolsAdded` 之前应用。按对话记录顺序重放每条系统消息，可得到生效的提示词和工具集。

Durable 始终写入 `content: ""`。每个提示词部分，包括前言，都是从对话的 agent 解析出的命名 section（第 7.4 节）。

```ts
type ContextEdit = {
  readonly target: EntryId;
} & (
  | { readonly action: "omit"; readonly messages?: never }
  | { readonly action: "replace"; readonly messages: readonly Message[] }
);

type EntryRecord = {
  readonly id: EntryId;
  readonly conversationId: ConversationId;
  readonly kind: string;
  readonly model?: readonly Message[];
  readonly data?: JsonValue;
  readonly head?: EntryId;
  readonly edits?: readonly ContextEdit[];
  readonly byTaskId?: TaskId;
};

type EntryDraft = Omit<EntryRecord, "id" | "conversationId" | "byTaskId" | "head"> & {
  readonly head?: EntryId | "self";
};

type SubmissionRecordBase = {
  readonly id: SubmissionId;
  readonly conversationId: ConversationId;
  readonly requestId?: string;
  /** Where its settlement is delivered as a signal (section 5.7). */
  readonly notify?: SubmissionNotify;
};

/** A task, and the key under which it gets `SubmissionSettled`. */
type SubmissionNotify = { readonly taskId: TaskId; readonly key: string };

type SubmissionRecord =
  | (SubmissionRecordBase & {
      readonly type: "input";
    } & (
      | {
          readonly status: "queued";
          readonly entry?: never;
          readonly answer?: never;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "placed";
          readonly entry: EntryId;
          readonly answer?: never;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "done";
          readonly entry: EntryId;
          readonly answer: EntryId;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "unanswered";
          readonly entry?: EntryId;
          readonly answer?: never;
          readonly reason: string;
          readonly detail?: JsonValue;
        }
    ))
  | (SubmissionRecordBase & {
      readonly type: "write";
    } & (
      | {
          readonly status: "queued";
          readonly entry?: never;
          readonly answer?: never;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "done";
          readonly entry: EntryId;
          readonly answer?: never;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "unanswered";
          readonly entry?: never;
          readonly answer?: never;
          readonly reason: string;
          readonly detail?: JsonValue;
        }
    ))
  /** A run without a user message (section 6): no entry, never queued. */
  | (SubmissionRecordBase & {
      readonly type: "continue";
    } & (
      | {
          readonly status: "placed";
          readonly entry?: never;
          readonly answer?: never;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "done";
          readonly entry?: never;
          readonly answer: EntryId;
          readonly reason?: never;
          readonly detail?: never;
        }
      | {
          readonly status: "unanswered";
          readonly entry?: never;
          readonly answer?: never;
          readonly reason: string;
          readonly detail?: JsonValue;
        }
    ));

type SubmissionSettlement =
  | { readonly status: "done"; readonly answer: EntryId }
  | { readonly status: "unanswered"; readonly reason: string; readonly detail?: JsonValue };

type SubmissionCreate = SubmissionRecord extends infer Record
  ? Record extends SubmissionRecord
    ? Omit<Record, "id">
    : never
  : never;
```

ID brand 仅在编译期存在。ID 和序列在内存、JSON、JSONL 和 SQLite 中仍然是普通数字。代码仅在可信的创建或解码边界应用 brand。独立的序列 brand 防止实体 ID 被用作文档提交点。

对话历史的父子关系和任务所有权是分开的：

- `parent` 控制继承的条目和历史文档。
- `owner` 记录任务归属，并连接各作用域以进行子树中止和空闲遍历。它并不是访问控制能力。
- 创建时始终显式提供 `ConversationOwnership`。Session 从指定任务推导持久化 owner 的对话；调用方从不构造持久化的 owner 对。

拥有任务变为终端后，对话的 owner 仍保留记录。

### 2.1 条目与上下文

条目 ID 在 Session 内全局且有序。`parent.at` 是父历史中子级可见的一个条目。

活跃对话记录是从最新的适用 `head` 到末尾的原始条目范围。条目上的 head 会改变后续上下文；它不会从存储中移除较旧条目。Fork 遍历先走子级条目，再沿每个 `parent.at` 上限走父级条目。

上下文推导：

1. 找到截止点之前或之上最新的、带有 `head` 的可见条目 `H`。
2. 令 `from = H.head`；若 `H` 不存在，则为对话记录起点。
3. 从 `from` 扫描可见条目直到截止点。
4. 对每个目标，该范围内最新的 edit 胜出。`omit` 不贡献模型消息；`replace` 用其 `messages` 替代目标的。
5. 若 `H` 存在，上下文条目为 `H` 后跟范围内非 head 条目；否则就是该范围。
6. 保留每条位置性系统消息及其工具/section 变更。
7. 将每个助手消息的工具结果（位于下一条助手消息之前）移到该助手消息之后，按工具调用顺序排列，置于任何插入其中的用户或系统消息之前。模型提供方协议要求结果紧随其调用。
8. 为没有结果的每个调用合成错误结果，例如 fork 截断之后或被中断的尾部。丢弃没有前置调用的工具结果。
9. 从未来的模型提供方请求中排除无模型条目，以及停止原因为 `aborted`、`error` 或 `deferred` 的助手消息。
10. 若首个系统消息之前只有用户消息，或它是基线，则将其移到最前面：基线是 `H` 之后第一条 `pi.system` 条目，除非有 edit 以它为目标。生成会在一次压缩或重置后的首个请求之前，把它写入当时生效的所有 section 和工具，并省略保留的 `pi.system` 条目。没有 `H` 时，第一条 `pi.system` 条目是基线，除非更早的条目在其消息或某条 edit 的替换中带有系统消息，即使之后被某条 edit 省略：只有那种情况下，生成才会在首个请求之前写入它当时生效的全部 section 和工具，或在没有这些内容的 agent 首次获得它们时写入。一次运行的输入会在生成渲染系统提示词之前提交，因此上下文否则会以输入开头，或以保留的历史（包括助手消息）开头。模型提供方只把开头的系统消息视为初始提示词和工具集；没有它时，之后的工具变更会重写请求的工具列表并使整个提示词缓存失效。只有第一条系统消息会移动，因此重放会得到相同的 section 和工具。任何前面已有助手消息的其他系统消息都留在原处，因为移动它会改变其含义；因此若基线之前存在另一种保留的系统消息，基线就不会位于开头。存储的条目和 `contributions` 保持已提交的顺序。

对话视图（第 9.3 节）携带一个按 ID 顺序覆盖可见条目的窗口，head 标记保留在原位；`Conversation.context()` 推导活跃对话记录。UI 归约和模型上下文归约是不同的消费者。窗口外的条目可通过拥有它的 `Conversation` 对象的基于游标的 `entries()` 扫描获取。

### 2.2 公共 Harness 接口

这是 v1 面向宿主的 API。

```ts
type ModelRef = {
  readonly provider: string;
  readonly modelId: string;
};

type UserInput = UserMessage["content"];

type SubmissionDraft = {
  readonly requestId?: string;
  /** Deliver `SubmissionSettled` to this task under this key in the commit that settles the submission (section 5.7). */
  readonly notify?: SubmissionNotify;
} & (
  | {
      readonly type: "input";
      readonly content: UserInput;
      readonly whenBusy?: "steer" | "followUp" | "reject";
      /** `reject`: an idle conversation rejects the input with `ConversationIdle` (section 6). */
      readonly whenIdle?: "reject";
      /** `keep`: a conversation abort or abort cascade leaves the input queued (section 6). */
      readonly onAbort?: "withdraw" | "keep";
      /** Place the input as this entry (`{ kind, data? }`); default `pi.user` without data; `pi.` kinds are reserved for pi core. */
      readonly entry?: InputEntry;
    }
  | {
      readonly type: "write";
      readonly entry: EntryDraft;
      readonly content?: never;
      readonly whenBusy?: never;
      readonly whenIdle?: never;
    }
  /** Start a run on the context as it is, without a user message; idle only (section 6). */
  | {
      readonly type: "continue";
      readonly content?: never;
      readonly entry?: never;
      readonly whenBusy?: never;
      readonly whenIdle?: never;
    }
);

type InputSubmissionDraft = Extract<SubmissionDraft, { readonly type: "input" }>;

/** Runs inside the creating commit, after the creation hook and the `agent` change. */
type ConversationInit = (tx: Tx, conversationId: ConversationId) => void | Promise<void>;

type ConversationCreateOptions = {
  readonly ownership: ConversationOwnership;
  /** Applied in the creating commit after the creation hook's copy, before `init`. */
  readonly agent?: AgentChange;
  readonly init?: ConversationInit;
};

type AnyTask = {
  readonly definition: {
    readonly name: string;
    readonly version: number;
    readonly initial: unknown;
    readonly phases: Readonly<Record<string, unknown>>;
    readonly abort: unknown;
    readonly migrate?: unknown;
    readonly hooks?: object;
  };
};

type HarnessOptions<Tool extends ToolRegistration = ToolRegistration> = {
  /** The pi-ai Models interface, or a function returning the current one, called at each use. */
  readonly models: Models | (() => Models);
  readonly registry: RegistryReader<Tool>; // section 7.1
  /** Run settings, or a function returning the current ones; read at each use either way. */
  readonly settings?: HarnessSettings | (() => HarnessSettings | undefined);
  /** Builds a conversation's environment. Never called on the Session line; may be async. */
  readonly env?: (
    target: { readonly conversationId: ConversationId; readonly cwd?: string; readonly read: DocumentReader },
    context: Context,
  ) => ExecutionEnv | undefined | Promise<ExecutionEnv | undefined>;
  /** Runs in every commit that creates or forks a conversation, after the built-in creation hook (below). */
  readonly conversationCreated?: (tx: Tx, conversation: ConversationRecord) => void | Promise<void>;
  /**
   * Wall clock for sleeps, retries, message timestamps, and task lifecycle times, epoch milliseconds. Default
   * `Date.now`. Sleeping tasks store deadlines on it, so every process that opens one storage uses one clock.
   */
  readonly now?: () => number;
  /**
   * Arms every timer of the Session and Harness (section 5.6). `background` timers only free memory and may be
   * declined by returning `undefined`; the others pace or resume work. Default `setTimeout`, background timers
   * unreferenced, or declined in Cloudflare Workers and where they cannot be unreferenced.
   */
  readonly setTimer?: (
    callback: () => void,
    delayMs: number,
    options: { readonly background: boolean },
  ) => (() => void) | undefined;
  /**
   * Replaces the timer for sleeping tasks (section 5.6): called with `Harness.wake()` after open and whenever it
   * changes, in a microtask after the commit that changed it was adopted; the host arms its own wakeup and calls
   * `resume()` when it fires.
   */
  readonly onWake?: (wake: Wake) => void;
  /**
   * Failures that do not fail the calling operation, and the Session's failure, once; `report.kind` says where each
   * came from (section 10.1).
   */
  readonly onReport?: (report: Report) => void;
};

/** Curated pi-ai request options; absent fields use pi-ai defaults. */
type ConversationStreamOptions = {
  transport?: Transport;
  timeoutMs?: number;
  /** Provider/SDK retries inside one request attempt. */
  maxRetries?: number;
  maxRetryDelayMs?: number;
  headers?: Record<string, string>;
  metadata?: JsonObject;
  cacheRetention?: CacheRetention;
  deferred?: boolean | { window?: "15m" | "1h" | "24h" };
};

/** Durable generation attempt retries; the JSON shape of pi-ai `RetryPolicy`. */
type ConversationRetryPolicy = {
  enabled: boolean;
  maxRetries: number;
  baseDelayMs: number;
  maxAgentDelayMs?: number;
};

/** Automatic compaction thresholds (section 8.7); manual compaction ignores `enabled`. */
type CompactionPolicy = {
  /** Threshold and overflow compaction. */
  enabled: boolean;
  /** Room kept free for the answer: generation blocks to compact above `contextWindow - reserveTokens`. */
  reserveTokens: number;
  /** Approximate size of the recent context a summary keeps verbatim. */
  keepRecentTokens: number;
  /** Background compaction starts `backgroundTokens` below the blocking threshold; `0` disables it. */
  backgroundTokens: number;
};

/**
 * Of the harness (`HarnessSettings.compaction`) or of one conversation (`AgentState.compaction`). `modelOverrides` is
 * keyed by exact `"provider/modelId"`; each field it sets replaces the general one for that model. Readers resolve the
 * policy for the conversation and model they act for (section 8.7; see the reader table below).
 */
type CompactionSettings = Partial<CompactionPolicy> & {
  readonly modelOverrides?: Readonly<Record<string, Partial<CompactionPolicy>>>;
};

type ToolExecutionMode = "parallel" | "sequential";

/** How many queued items of one mode a boundary selects (section 6). */
type QueueMode = "all" | "one-at-a-time";

/** Read at every resolution and never copied; getters are fine. Synchronous: some readers run on the Session line. */
type HarnessSettings = {
  /** Default extension selection; absent: every installed extension, in install order. */
  readonly extensions?: readonly Extension[];
  readonly stream?: ConversationStreamOptions;
  readonly retry?: Partial<ConversationRetryPolicy>;
  readonly compaction?: CompactionSettings;
  readonly toolExecution?: ToolExecutionMode;
  readonly steeringMode?: QueueMode;
  readonly followUpMode?: QueueMode;
  /**
   * How long an inactive conversation keeps its last context read in memory, so its next run reads only newer entries.
   * Inactive: idle, or with all its live work parked (sleeping, waiting, or holding an outcome). Active conversations
   * always keep it; `0` drops it once the conversation is inactive.
   */
  readonly contextRetentionMs?: number;
  /** How long a loaded document no watch observes stays in memory after its last use (section 4). */
  readonly documentRetentionMs?: number;
  /** What a failed run does with the inputs queued behind it (section 6). */
  readonly afterFailedRun?: "keep" | "continue" | "withdraw";
  /** Restarts in a row without progress after which a task ends instead of running again (section 5.4). */
  readonly restartLimit?: number;
};

/** Resolved: every field over its built-in default, object fields merged. */
type Settings = {
  readonly extensions?: readonly Extension[]; // default: every installed extension, in install order
  readonly stream: ConversationStreamOptions; // default {}
  readonly retry: ConversationRetryPolicy; // { enabled: true, maxRetries: 3, baseDelayMs: 2000, maxAgentDelayMs: 60000 }
  readonly compaction: CompactionPolicy & Pick<CompactionSettings, "modelOverrides">; // { enabled: true, reserveTokens: 16384, keepRecentTokens: 20000, backgroundTokens: 32768 }
  readonly toolExecution: ToolExecutionMode; // "parallel"
  readonly steeringMode: QueueMode; // "one-at-a-time"
  readonly followUpMode: QueueMode; // "one-at-a-time"
  readonly contextRetentionMs: number; // 600000
  readonly documentRetentionMs: number; // 600000
  readonly afterFailedRun: "keep" | "continue" | "withdraw"; // "keep"
  readonly restartLimit: number; // 5
};

/** Stored choices of one conversation; names, not objects. Unset fields follow the host. */
type AgentState = {
  model?: ModelRef;
  thinkingLevel?: ModelThinkingLevel;
  /** An array selects exactly these extensions, in order. An object edits the host default selection. */
  extensions?: string[] | { add?: string[]; remove?: string[] };
  /** Filters the selected extensions' tools: the enabled tools. An array enables exactly these, in order. */
  tools?: string[] | { remove: string[] };
  /**
   * Filters the enabled tools the model may call: the tools it is offered. Unset: all but deferred ones. An array:
   * exactly these, in order, deferred ones too. An object: all but deferred ones and those in `remove`, in registry
   * order, followed by the deferred tools in `add` that are not in `remove`, in `add` order.
   */
  modelTools?: string[] | { remove?: string[]; add?: string[] };
  /** Rendered after every extension section, as the section `instructions`. */
  instructions?: string;
  /** Directory within the environment's file system, passed to `HarnessOptions.env`. */
  cwd?: string;
  /** Tool rounds one run takes at most (section 8.5); an integer, `1` or more; unset, no limit. */
  maxTurns?: number;
  /** This conversation's compaction settings over the harness's (section 8.7). */
  compaction?: CompactionSettings;
};

/** Built-in rewindable agent document; see below. */
declare const AgentDoc: RewindableConversationDocToken<AgentState>;

/** Objects are handles for their names. */
type AgentChange = {
  readonly model?: ModelRef | null;
  readonly thinkingLevel?: ModelThinkingLevel | null;
  readonly extensions?:
    | readonly Extension[]
    | { readonly add?: readonly Extension[]; readonly remove?: readonly Extension[] }
    | null;
  readonly tools?: readonly ToolRegistration[] | { readonly remove: readonly ToolRegistration[] } | null;
  readonly modelTools?:
    | readonly ToolRegistration[]
    | { readonly remove?: readonly ToolRegistration[]; readonly add?: readonly ToolRegistration[] }
    | null;
  readonly instructions?: string | null;
  readonly cwd?: string | null;
  /** `configure()` throws a `RangeError` unless it is an integer `1` or more, or `null`. */
  readonly maxTurns?: number | null;
  /** Replaces the stored settings as a whole; `configure()` throws a `RangeError` unless every token count is an integer `0` or more. */
  readonly compaction?: CompactionSettings | null;
};

/** One change in any commit. A given field replaces the stored one; `null` clears it; `undefined` changes nothing. */
function configure(tx: Tx, conversationId: ConversationId, change: AgentChange): Promise<void>;

/** A conversation's agent resolved against a registry snapshot and the settings (section 7.1). */
type Agent<Tool extends ToolRegistration = ToolRegistration> = {
  readonly model?: ModelRef;
  readonly thinkingLevel: ModelThinkingLevel;
  readonly extensions: readonly Extension<Tool>[];
  /** Offered to the model: enabled, `callers` includes `model`, and selected by `modelTools`. */
  readonly tools: readonly Tool[];
  /** Nested calls resolve among these: enabled, and `callers` includes `tools`. */
  readonly callable: readonly Tool[];
  /** Enabled deferred tools the model may call and is not offered yet, in registry order. */
  readonly deferred: readonly Tool[];
  /** Extension sections, then `instructions` when set. */
  readonly sections: readonly PromptSection<Tool>[];
  readonly instructions?: string;
  readonly cwd?: string;
  readonly maxTurns?: number;
  readonly compaction?: CompactionSettings;
};

/** Entry whose `data` has type `D`; `never` means the kind carries no data. */
type TypedEntry<D extends JsonValue> = Omit<EntryRecord, "data"> &
  ([D] extends [never] ? { readonly data?: never } : { readonly data: D });

type TypedEntryDraft<D extends JsonValue> = Omit<EntryDraft, "kind" | "data"> &
  ([D] extends [never] ? { readonly data?: never } : { readonly data: D });

interface Entry<D extends JsonValue = never> {
  readonly kind: string;
  is(entry: EntryRecord | undefined): entry is TypedEntry<D>;
}

function defineEntry<D extends JsonValue = never>(kind: string): Entry<D>;

type ContextView = {
  readonly head: EntryRecord | undefined;
  readonly entries: readonly EntryRecord[];
  /** Per entry of `entries`, its model messages after edits and rule 9, before rules 7 and 8. */
  readonly contributions: readonly (readonly Message[])[];
  readonly messages: readonly Message[];
};

type SettledSubmissionRecord = SubmissionRecord & {
  readonly status: "done" | "unanswered";
};

interface Submission {
  readonly id: SubmissionId;
  status(context: Context): Promise<SubmissionRecord>;
  /**
   * Resolves once the input is answered or unanswered: at the answer, also while the run still waits for its after-run
   * tasks (section 8.3), so the conversation may still be busy; with `onYield` tasks, once they let the answer stand.
   */
  wait(context: Context): Promise<SettledSubmissionRecord>;
  abort(context: Context): Promise<"aborted" | "already_placed" | "settled">;
}

type SettledTask<R> = TaskRecord<JsonValue, JsonValue, R> & {
  readonly state: Extract<TaskState<JsonValue, R>, { status: "terminal" }>;
};

type TaskInspection = {
  readonly record: TaskRecord<JsonValue, JsonValue, JsonValue>;
  readonly state:
    | { readonly kind: "running" }
    | { readonly kind: "pending"; readonly migrates: boolean }
    | { readonly kind: "waiting"; readonly on: readonly TaskId[] }
    /** A sleep that cannot wake yet (section 5.6): `until`, when set, not reached, and no listed signal arrived. */
    | { readonly kind: "sleeping"; readonly until?: number }
    /** Outcome held until its ordinary owned work drains (section 5.5). */
    | { readonly kind: "completing" }
    | {
        readonly kind: "blocked";
        readonly reason: "missing_task" | "task_too_old" | "migration_failed";
        readonly error?: unknown;
      };
};

/** When the Session next needs a running process (section 5.6). */
type Wake = { readonly active: boolean; readonly at?: number };

/** What a report is about (section 10.1). */
type ReportTask = { readonly id: TaskId; readonly kind: string; readonly conversationId: ConversationId };
type HostCallback = "now" | "settings" | "registry" | "env" | "models" | "setTimer" | "onWake" | "telemetry";
type ReportInfo =
  | { readonly kind: "storage_failed" }
  | {
      readonly kind: "task_faulted";
      readonly task: ReportTask;
      readonly extension?: string;
      readonly reason: "threw" | "restart_limit";
    }
  | {
      readonly kind: "task_interrupted";
      readonly task: ReportTask;
      readonly extension?: string;
      readonly reason: "restart_limit" | "interrupted";
      readonly restarts: number;
    }
  | { readonly kind: "migration_failed"; readonly task: ReportTask; readonly extension?: string }
  | {
      readonly kind: "task_outdated";
      readonly task: ReportTask;
      readonly extension?: string;
      readonly reason: "missing_task" | "task_too_old" | "migration_failed";
    }
  | { readonly kind: "task_error"; readonly task: ReportTask; readonly extension?: string }
  | {
      readonly kind: "extension_error";
      readonly extension?: string;
      readonly task?: ReportTask;
      readonly conversationId?: ConversationId;
    }
  | { readonly kind: "host_error"; readonly callback: HostCallback; readonly task?: ReportTask }
  | { readonly kind: "listener_error" };
/** One report: what it is about, and the error. */
type Report = ReportInfo & { readonly error: unknown };

type HarnessInspection = {
  readonly scheduling: "paused" | "running" | "closing";
  readonly tasks: readonly TaskInspection[];
  /** Queued and placed submissions in ID order. */
  readonly submissions: readonly SubmissionRecord[];
};

type ConversationWatch = WatchHandle<ConversationView>;

type HooksOf<K> = K extends Task<infer _I, infer _S, infer _R, infer H>
  ? H
  : never;

interface Conversation {
  readonly id: ConversationId;
  submit(submission: SubmissionDraft, context: Context): Promise<Submission>;
  /** Admit inside the caller's commit, with the same rules; stored with that commit (section 6). */
  admit(tx: Tx, submission: SubmissionDraft): Promise<SubmissionId>;
  /** Resolved with the current registry snapshot and settings. */
  agent(context: Context): Promise<Agent>;
  /** `configure()` in its own commit. */
  configure(change: AgentChange, context: Context): Promise<void>;

  commit<T>(
    change: (tx: Tx) => T | Promise<T>,
    context: Context,
    /** As for `Session.commit()` (section 4.1). */
    options?: CommitOptions,
  ): Promise<T>;
  /** With `at`, the context as of that visible entry, as `fork(at)` would start with. */
  context(context: Context, options?: { readonly at?: EntryId }): Promise<ContextView>;
  entries(
    query: Omit<EntryQuery, "conversationId">,
    limit: number,
    cursor: Cursor | undefined,
    context: Context,
  ): Promise<Page<EntryRecord, Cursor>>;
  fork(
    at: EntryId,
    options: ConversationCreateOptions,
    context: Context,
  ): Promise<Conversation>;
  compact(instructions: string | undefined, context: Context): Promise<TaskId<CompactionResult>>;
  reset(handoff: string | undefined, context: Context): Promise<void>;
  /**
   * `{ background: true }` also aborts background work under the conversation (section 5.4). Resolves with the
   * queued inputs it withdrew.
   */
  abort(context: Context, options?: { readonly background?: boolean }): Promise<ConversationAbortResult>;
  waitForIdle(context: Context): Promise<void>;
  /** The structural view (section 9.3) as a watch; `window` bounds its entries. */
  watch(context: Context, window?: ConversationWindow): Promise<ConversationWatch>;
}

interface Harness extends Session {
  resume(): void;
  /** When the Session next needs a running process, from memory; also while paused (section 5.6). */
  wake(): Wake;

  root(
    context: Context,
    options?: { readonly agent?: AgentChange; readonly init?: ConversationInit },
  ): Promise<Conversation>;
  conversation(id: ConversationId, context: Context): Promise<Conversation | undefined>;
  createConversation(options: ConversationCreateOptions, context: Context): Promise<Conversation>;

  getTask<R>(id: TaskId<R>, context: Context): Promise<TaskRecord<JsonValue, JsonValue, R> | undefined>;
  inspect(context: Context): Promise<HarnessInspection>;
  submission(id: SubmissionId, context: Context): Promise<Submission | undefined>;
  abortSubmission(
    id: SubmissionId,
    context: Context,
    conversationId?: ConversationId,
  ): Promise<"aborted" | "already_placed" | "settled" | "not_found">;
  abortTask(id: TaskId, context: Context): Promise<"marked" | "terminal">;
  /** `tx.signal()` (section 5.7) in a commit of its own. */
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T, context: Context): Promise<SignalResult>;
  waitForTask<R>(id: TaskId<R>, context: Context): Promise<SettledTask<R>>;
  waitForIdle(context: Context): Promise<void>;
  /** Session total of every conversation's `pi.usage` (section 8.6). */
  usage(context: Context): Promise<UsageState>;
  /** Live tasks as a structural view (section 9.4), as a watch. */
  watchTaskGraph(context: Context): Promise<TaskGraphWatch>;
  /** Synchronous observers of a conversation view and of the task graph, for adapters (section 9.1). */
  observeConversation(id: ConversationId, observer: Observer<ConversationView>, context: Context, window?: ConversationWindow): Promise<Observation<ConversationView>>;
  observeTaskGraph(observer: Observer<TaskGraph>, context: Context): Promise<Observation<TaskGraph>>;
}

declare const Harness: {
  open<Tool extends ToolRegistration>(
    storage: Storage,
    options: HarnessOptions<Tool>,
    context: Context,
  ): Promise<Harness>;
};
```

类型化文档和结构化对话 watch 是状态接口；没有固定的可回退或粘性访问器、命名空间路由器、语义视图事件或手动 Chord 视图桥。`submit()` 持久地接纳用户输入或被动条目写入，并返回一个跟踪其结算的 `Submission`。

`Harness.open()` 将 Session 绑定到一个由应用程序拥有的 registry（第 7.1 节）。`createRegistry()` 始终包含内置任务定义（第 8 节），open 会拒绝快照缺少其中任何定义的 registry。Open 将仍存活的 `running` 任务改为 `pending`，让 `waiting` 任务继续等待、`sleeping` 任务继续睡眠（因门而挂起的工具调用会在第一次调度时再次被询问，第 7.2 节），并为 `completing` 和 `waiting` 任务重新评估收尾与 `failFast`（第 5.5 节）。它绝不会因为某个任务的定义缺失或无法迁移就迁移或终止该任务。此类任务保持 `pending`、`waiting` 或 `sleeping`，并处于**阻塞**状态：调度器跳过它，并在 registry 变化时重新考虑（第 5.4 节）。恢复过程触及的任何内置文档都通过其普通的类型化访问路径迁移。Open 不扫描或迁移其他文档。Open 期间不分派任何处理器。应用程序应在 open 之前安装扩展，以便恢复的工作能立即继续；open 后安装也会解除阻塞。

根对话始终具有保留 ID `ROOT_CONVERSATION_ID`（`1`）。`root(context, { agent, init })` 延迟创建它：根不存在时，在 Session 变更线上的一次提交创建无 owner 的根、运行创建钩子（见下文）、通过 `configure()` 应用 `agent`，并运行 `init(tx, rootId)`。根已存在时，忽略 `agent` 和 `init`，不发生写入。重新打开按保留 ID 找到同一个根。agent 没有模型的对话会产生持久的 `no_model` 生成失败。

`resume()` 在运行期间是幂等的：它启用调度，并让时间已到的睡眠任务可运行，宿主唤醒正是通过它恢复这些任务（第 5.6 节）。它不重复 open 时的协调，且 close 后抛出异常。必须在任何任务运行前完成的工作（例如安装扩展或播种数据）在 `resume()` 之前完成。请求进度的调用也会启用调度，因此它们绝不等待已暂停的 Harness：`Conversation.submit()`、`Conversation.compact()`、`Conversation.abort()`、`Submission.wait()`、`Harness.signal()`、`Harness.waitForTask()`、`Harness.waitForIdle()` 以及 `Conversation.waitForIdle()`。恢复的工作随它们开始。只读取的查看器从不启用调度：`inspect()`、`getTask()`、`submission()`、`Submission.status()`、`usage()`、文档读取、所有对话读取、state 和 watch，以及任务图。

`HarnessOptions.readOnly` 打开另一个进程驱动的会话的查看器，例如仅用于显示它的设备上的同步副本。Open 按已提交内容加载存活任务，包括 `running` 的，且不进行协调。每个带写入的提交在到达 Storage 前以 `ReadOnlySession` 拒绝，因此 Session 保持健康；不写入的提交成功。`resume()` 抛出 `ReadOnlySession`，每个启用调度的调用都以它拒绝。`wake()` 始终不活跃，`onWake` 从不调用。不带 `readOnly` 重新打开会照常恢复：查看器没有计数任何重启。该选项不传递到 Storage，因为 Storage 在 Harness 之前打开：打开时会修复文件的后端（例如 JSONL，第 11.3 节）需要自己的只读打开。

`createConversation({ ownership, agent, init })` 和 `fork(at, { ownership, agent, init })` 原子提交：对话、其显式选择的所有权、创建钩子创建的文档、`agent` 变更，以及 `init` 所做的每次写入。首次输入随后是普通的 `submit()`。请求 ID 使对同一对话重试的 `submit()` 恰好一次；如果宿主必须在此两次调用之间崩溃后存活，它先再次找到自己的对话，例如通过 `init` 写入的键。宿主调用方必须选择无 owner 或任务所有权；Harness 和对话句柄都不从调用上下文推断所有权。

每个创建或 fork 对话的 Harness 提交都会在同一提交中运行内置创建钩子，无论是通过便捷方法还是通过原始 `tx.createConversation()` 和 `tx.forkConversation()`（例如在工具提交内）。它在 `tx.createConversation()` 和 `tx.forkConversation()` 内、返回之前运行，因此同一回调中稍后的 `configure()` 会覆盖其副本。它创建空的 `pi.live`、`pi.inbox` 和 `pi.usage`，用新的面向提供方的 UUIDv7 创建 `pi.provider`，并处理 `pi.agent`：

- fork 保留其父级 `pi.agent` 的 `asOf` 副本（第 3.7 节），无论其所有权如何。
- 新的任务所有对话获得其拥有任务的对话中存储的 `pi.agent` 的副本，包括所有字段和 `instructions`。之后对拥有者的更改不会到达子级。拥有者未设置的字段保持未设置并跟随宿主。
- 新的无 owner 对话获得空的 `pi.agent`，即 `{}`。

若提供 `HarnessOptions.conversationCreated`，它随后在同一提交中以新记录运行，适用于每个创建路径，因此宿主可以创建其应用在每个对话中需要的文档；记录的 `parent` 和 `owner` 可区分 fork 与任务所有对话。那里的表读取抛出 `ReadAfterWrite`，与 `init` 中一样，抛出会使创建提交失败。随后便捷方法应用其 `agent` 变更并运行 `init`。扩展没有创建钩子，因此其钩子和 section 将自身缺失的文档视为默认值。由普通 Session 创建的对话没有内置文档。

```ts
// In a tool's commit. The child starts as a copy of this conversation's agent: model, extensions, tools, cwd.
const child = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
// A cheaper model, only the read tool, and its own worktree; everything else stays as copied.
await configure(tx, child.id, { model: haiku, tools: [readTool], cwd: worktree });
```

`init` 在对话创建之后运行，而对话创建是一次表写入，因此其中的表读取抛出 `ReadAfterWrite`（第 4 节）。文档访问仍可用。

内置 agent 文档在版本 1 定稿：

| 字段 | 值 |
|---|---|
| kind | `pi.agent` |
| version | `1`（无迁移） |
| scope/history/fork | conversation、`rewindable`、`asOf` |
| schema | `AgentState` |
| `initial()` | `{}` |
| checkpoint | 每次变更时完整 base |
| view mount | `docs["pi.agent"]` |

它只存储有人为该对话选择的内容：扩展和工具名称，而非代码，除 `instructions` 外没有提示词文本。解析 agent 时，代码按名称来自 registry（第 7.1 节）。`configure(tx, id, change)` 可在任何提交中编辑它，包括创建或 fork 对话的提交；`Conversation.configure()` 在自己的提交中执行。`Conversation.agent()` 使用当前 registry 快照和设置解析它，将缺失文档读为 `{}`；它从不写入。

`configure()` 替换整个字段：给定字段替换存储的值，`null` 清除它，`undefined` 保持它。扩展和工具对象代表其名称，因此已重新安装的扩展的旧对象仍会选择它。

```ts
await root.configure({ tools: { remove: [editTool] } }, context);
await root.configure({ tools: { remove: [bashTool] } }, context); // edit is offered again
await root.configure({ tools: null }, context); // every tool of the selected extensions again
```

因此 UI 开关读取当前值并写入新值。`extensions` 对象 `{ add, remove }` 始终编辑宿主默认选择（第 7.1 节），而不是已复制的选择，无论该选择是数组还是 `{ add, remove }` 对象；要编辑已复制的选择，写入根据已解析 agent 的 `extensions` 计算的数组。

没有任何检查验证存储的扩展或工具名称是否已安装。文档记录选择；registry 记录此进程当前能执行什么。因此存储的名称可能未安装，例如在扩展重载期间、重启后安装前，或由缺少某扩展的进程打开的 fork 中。解析会跳过它，文档从不因 registry 变动而重写，重新安装后该名称再次生效。

变更既不启动生成，也不追加系统条目。请求准备稍后将期望的提示词和工具与对话记录历史比较，并追加所需的位置性系统基线或增量（第 7.4 节）。

内置 provider 文档在版本 1 定稿：

| 字段 | 值 |
|---|---|
| kind | `pi.provider` |
| version | `1`（无迁移） |
| scope/history/fork | conversation、`latest`、`initial` |
| schema | `{ sessionId: string }` |
| `initial()` | `{ sessionId: uuidv7() }` |
| checkpoint | 每次变更时完整 base |
| view mount | `docs["pi.provider"]` |

该 UUID 是面向提供方的对话标识，不是数字 Durable `ConversationId`，也不是外层应用的 Session ID。每个新建的、任务所有的、原始创建的以及 fork 的对话都在创建提交中获得自己的 UUID；fork 从不复制其父级的 UUID。生成请求和压缩摘要将其作为 `options.sessionId` 传给 pi-ai。重置、压缩、模型变更和重新打开都不会更改它。没有该文档的旧式对话会在首次生成或压缩提供方请求之前，在 Session 变更线上创建并持久化它。因此并发调用方观察到同一个胜出者。提供方行为仍然适用：例如当 `cacheRetention` 为 `"none"` 时，Codex 会抑制缓存/会话标识。

缺少工具实现从不会使请求失败。请求准备只提供 agent 已解析的工具。如果重放的工具状态仍提供不再能解析的工具，所追加的系统增量会在 `toolsRemoved` 中列出它；当它再次可解析时，之后的增量会添加其当前声明。当模型调用其请求未提供的工具，或该工具的实现在其工具任务运行时不解析（第 7.3 节）时，一个带错误诊断、代码为 `tool_unavailable`（第 7.3 节）的错误工具结果会说明该工具不可用，运行继续进行，以便模型做出反应（第 8.3 节）。

`HarnessOptions.settings` 保存 Harness 范围的运行策略：默认扩展选择、请求选项、重试、压缩阈值、工具执行和队列模式。没有任何东西复制或存储它。每个读者都重新将其解析为 `Settings`，每个缺失字段取其内置默认值，对象字段按键合并，并将该值用于一次决策（第 7.1 节列出了读者）。因此带 getter 的设置对象或 `settings` 函数可以跟随用户偏好而无需 Session 写入。`models` 同理：函数在每次使用时调用（生成和压缩请求，以及钩子和工具每次访问时的 `runtime.models`、`api.models`），因此宿主无需重新打开 Harness 即可替换其模型配置。设置是同步的，因为队列模式在 Session 变更线上读取。`stream` 转发给生成请求；`stream.maxRetries` 是一次请求内的提供方重试，而 `retry` 管理持久生成尝试（第 8.3 节）。设置变更不产生提交，也不改变视图。

```ts
// The user's settings, read live through getters.
class UserSettings implements HarnessSettings {
  readonly manager: SettingsManager;
  constructor(manager: SettingsManager) {
    this.manager = manager;
  }
  get stream() {
    return { timeoutMs: this.manager.get("timeoutMs") };
  }
  get compaction() {
    return { enabled: this.manager.get("autoCompact") };
  }
}
manager.set("autoCompact", false); // no Session write; every conversation follows at its next threshold check
```

`HarnessOptions.env` 根据对话 ID、其 agent 的 `cwd` 和用于已提交文档的 `DocumentReader` 构建对话的执行环境。Harness 从不在 Session 变更线上调用它，并在每次使用时调用：

- 工具任务为每次执行调用它，并将结果作为 `api.env` 传入（第 7.3 节）。恢复后的重跑获得该时刻对话的环境，包括其当前 `cwd`。抛出异常会成为调用的普通错误结果。
- 生成的 `prepare` 为 section 渲染器调用它一次（`input.env`，第 7.4 节）。抛出异常会被报告，section 以 `env: undefined` 渲染。
- `runtime.env(context)` 为自定义任务调用它，并以它的错误拒绝。

没有 `env` 选项或它返回 `undefined` 时，没有执行环境。宿主缓存昂贵的东西，例如每个目录一个环境。扩展读取已构建的环境（如 `env.cwd`），从不读取描述符。需要比每对话一个目录更多的应用将其保存在自己的文档中，并通过 `target.read` 读取：

```ts
// Absent: the conversation runs locally. Only conversations with this document run in a container.
// Subagents do not copy it: their creator writes it too when they should run in the container.
const ContainerDoc = defineDoc<{ image: string }>({
  kind: "app.container", version: 1, scope: "conversation", history: "latest", fork: "current",
  initial: () => ({ image: "node:22" }),
  checkpointWhen: () => false,
});
const harness = await Harness.open(storage, {
  models,
  registry,
  env: async ({ conversationId, cwd, read }, context) => {
    const container = await read.snapshot(ContainerDoc, conversationId, context);
    return container !== undefined
      ? containers.env(container.image, cwd ?? "/work", context)
      : localEnv(cwd ?? process.cwd()); // cached NodeExecutionEnv per directory
  },
}, context);
```

Agent 和设置的变更在其读者解析它们时生效（第 7.1 节）。生成准备每次请求解析一次 agent，并固定该轮次的提示词、提供的工具、模型和请求选项。轮次运行期间所做的变更在下次准备时生效。模型已调用的工具在其工具任务运行时解析；当其名称不再位于 agent 的工具中（因为过滤、选择或 registry 改变）时，调用产生 `tool_unavailable`（第 7.3 节）。重试策略在生成分类尝试结果时读取，因为它管理下一次尝试（第 8.3 节）。

`Conversation.commit()` 是绑定到该对话的 Session 提交。`tx.createTask()` 默认将 `TaskOptions.conversationId` 设为绑定的对话。`Conversation.entries()` 将查询绑定到该对话，并分页其 fork 感知的已存储历史；调用方不能替换为另一个对话 ID。通用 Session 范围的文档操作仍可直接在 `Harness` 上使用，因为 `Harness extends Session`。

`fork()` 要求一个具体的可见父条目和显式所有权，然后应用第 3.7 节。`compact()` 在一次提交中接纳手动压缩任务并返回其 ID，而不是其未来的摘要条目。该任务归对话所有且不是后台任务，因此 `Conversation.abort()` 会取消它，空闲等待也包含它。它不取得运行控制权，因此不使对话忙碌：对话在摘要期间继续工作，摘要通过写提交放置，空闲时立即放置，否则在下一个边界放置（第 8.7 节）。`reset()` 持久地接纳对 `pi.reset` 条目（第 8.1 节）的写提交，带 `head: "self"`，若给出交接文本则作为用户消息携带，然后解析；忙碌时放置遵循第 6 节，可能稍后发生。通过对话 watch 观察其放置。空闲等待不保证排队的被动写入被放置。

`abortTask()` 提交 `abortRequested`，然后发信号并 join 活跃运行；调度器随后启动中止调用，并在其下一次协调提交中标记前台拥有的子树（第 5.4 节）。`Conversation.abort()` 撤回排队的输入提交（`onAbort: "keep"` 的除外，第 6 节），标记由普通所有权遍历选中的非后台任务，向它们发信号，并且只在该作用域通常空闲后解析。被动写入和后台子树存活。对话空闲意味着没有从该对话选中的存活非后台任务。Harness 空闲从每个无 owner 的对话根应用相同遍历。等待、睡眠和 `completing` 工作仍存活，因此不算空闲，尽管 `wake()` 可能报告它不活跃（第 5.6 节）。取消空闲等待只中止该等待者。

对话句柄是无状态的；按 `id` 比较它们。宿主通过查找和扫描发现对话。没有创建监听器；任务图视图（第 9.4 节）、`inspect()` 和空闲等待报告存活工作。

`submit()` 在持久接纳后返回，而非结算后。输入提交在放置时创建带 Harness 时钟时间戳的用户消息，立即放置时即为接纳时；`whenBusy` 默认为 `followUp`。写提交使用第 6 节中的有序被动路径，从不启动生成。`Submission.wait()` 仅在输入的回答或终端失败后结算它；当条目被放置或写入变得终态不可放置时结算写入。取消 `wait()` 只取消该等待。它不撤回提交；`Submission.abort()` 是显式的排队撤回操作。`Harness.submission()` 在重新打开后重新获取提交；记录在结算后仍可查询。

`abortTask()` 持久地请求取消，并在标记提交且任何活跃运行调用已 join 之后返回 `marked`，或在没有存活普通拥有工作的阻塞任务被结算为 `orphaned` 之后返回（第 5.4 节）。一旦任务的普通拥有工作不再存活，中止调用便开始；`completing` 任务只会被标记，其最终记录保留被持有的结果并带有 `abortRequested: true`（第 5.5 节）。它不等待终端结算。`waitForTask()` 观察终端回执。中止已终端任务返回 `terminal`；未知 ID 拒绝。显式任务中止包括后台任务。取消任务或空闲等待不会中止工作。

`signal(taskId, token, key, value)` 从外部向存活任务投递值，保留到在该键上睡眠的任务因它唤醒，并在其提交被存储后以投递结果解析（第 5.7 节）。它不检查调用方：认证发送者是宿主的职责。与 `submit()` 一样，它可以使空闲 Session 变为活跃，因此宿主先设置其恢复唤醒（第 5.6 节）。

`inspect()` 在 Session 变更线上某一时刻返回存活工作，用于 open 后的恢复决策、查看器和诊断。它不写入、不启用调度，也不运行任何任务代码。每个存活任务携带当前 registry 下的状态：`running` 表示有活跃调用；`completing` 表示持有结果；`waiting` 表示它仍在等待的存活任务，即其 `on` 的存活部分，或当带中止标记时，其存活的普通拥有工作（第 5.5 节）；`sleeping` 在尚不能唤醒时携带已设置的 `until`（第 5.6 节）；`pending` 表示下一次调度将保留它，当其定义较新且有 `migrate` 时带 `migrates`；或 `blocked`（第 5.4 节）。迁移仅在调度器尝试过之后，或较新定义没有 `migrate` 时显示为失败；检查从不运行迁移来查明。阻塞原因是被推导的，从不存储。排队和已放置的提交补全该视图。已完成任务、已结算提交、对话记录和文档使用各自的 API。

`Conversation.watch()` 原子捕获其当前结构化挂载的不可变修订，并注册以接收之后精确的完整提交帧。其 `WatchHandle` 使用与第 9.2 节 `watchDoc()` 相同的序列化异步、有界缓冲约定。它不携带语义事件，也不拥有第二个持久化权威。

`close()` 封闭变更接纳和任务预留，向调用发信号，并在该封闭点结束每个 watch（`ended`）：关闭期间结算的提交不向它们发布任何内容，watch 保留其最后一个值。在 Session 变更线之外，它让已接纳的存储提交结算，join 任务、工具和钩子调用（包括忽略其信号的代码），然后关闭 Storage。`close()` 解析后，此 Harness 的任何调用代码都不再运行，任何处理器都不再持有 Storage，因此新的 Harness 可以打开同一 Storage。已在运行的 watch 回调仍归调用方所有，可以独立完成。Close 不写任务结果；它将其停止的任务写回 `pending`，因此重新打开不会为它们计数重启（第 5.4 节）。取消 `close()` 调用只取消该等待；关闭继续，之后每个 `close()` 等待同一关闭。

句柄属于该打开的 Harness，重新打开后必须重新获取。一旦 close 开始，每个新的 Harness、对话和提交操作都拒绝，`resume()` 抛出异常。封闭时已排队在 Session 变更线上的操作中，提交结算（第 4 节），读取完成。等待、状态和 watch 拒绝，除两个不需要后续提交的：已结算提交的 `Submission.wait()` 解析，以及获取缺失文档解析为 `undefined`。其中 `inspect()` 报告 `scheduling: "closing"`。

## 3. 文档

### 3.1 定义

作用域直接决定文档所有权和生命周期。只有对话文档声明历史和 fork 行为。

```ts
type LatestConversationSemantics = {
  readonly scope: "conversation";
  readonly history: "latest";
  readonly fork: "current" | "initial";
};

type RewindableConversationSemantics = {
  readonly scope: "conversation";
  readonly history: "rewindable";
  readonly fork: "asOf" | "current" | "initial";
};

type DocumentSemantics =
  | { readonly scope: "session" }
  | LatestConversationSemantics
  | RewindableConversationSemantics
  | { readonly scope: "task" };

type CheckpointInfo = {
  /** Deltas already stored after the newest base, excluding this change. */
  readonly deltasSinceBase: number;
};

type CommonDocDefinition<T extends JsonObject> = {
  readonly kind: string;
  readonly version: number;
  initial(): T;
  migrate?(value: JsonObject, fromVersion: number): T;
  /** Required, no default: whether this change is stored as a complete base (section 3.5). */
  checkpointWhen(value: Readonly<T>, ops: readonly Op[], info: CheckpointInfo): boolean;
};

type DocDefinition<T extends JsonObject> =
  CommonDocDefinition<T> & DocumentSemantics;

type DocFamilyDefinition<T extends JsonObject, I extends JsonValue> =
  Omit<CommonDocDefinition<T>, "initial"> & DocumentSemantics & {
    readonly family: true;
    initial(seed: I): T;
  };

declare const docType: unique symbol;
interface DocToken<T extends JsonObject, D extends DocDefinition<T>> {
  readonly definition: D;
  readonly [docType]?: T;
}
interface DocFamilyToken<
  T extends JsonObject,
  I extends JsonValue,
  D extends DocFamilyDefinition<T, I>,
> {
  readonly definition: D;
  readonly [docType]?: T;
}

type SessionDocToken<T extends JsonObject> = DocToken<
  T,
  CommonDocDefinition<T> & { readonly scope: "session" }
>;
type ConversationDocToken<T extends JsonObject> = DocToken<
  T,
  CommonDocDefinition<T> & (LatestConversationSemantics | RewindableConversationSemantics)
>;
type RewindableConversationDocToken<T extends JsonObject> = DocToken<
  T,
  CommonDocDefinition<T> & RewindableConversationSemantics
>;
type TaskDocToken<T extends JsonObject> = DocToken<
  T,
  CommonDocDefinition<T> & { readonly scope: "task" }
>;

type SessionDocFamilyToken<T extends JsonObject, I extends JsonValue> = DocFamilyToken<
  T,
  I,
  DocFamilyDefinition<T, I> & { readonly scope: "session" }
>;
type ConversationDocFamilyToken<T extends JsonObject, I extends JsonValue> = DocFamilyToken<
  T,
  I,
  DocFamilyDefinition<T, I> & (LatestConversationSemantics | RewindableConversationSemantics)
>;
type RewindableConversationDocFamilyToken<T extends JsonObject, I extends JsonValue> = DocFamilyToken<
  T,
  I,
  DocFamilyDefinition<T, I> & RewindableConversationSemantics
>;
type TaskDocFamilyToken<T extends JsonObject, I extends JsonValue> = DocFamilyToken<
  T,
  I,
  DocFamilyDefinition<T, I> & { readonly scope: "task" }
>;

function defineDoc<T extends JsonObject>(
  definition: CommonDocDefinition<T> & { readonly scope: "session" },
): SessionDocToken<T>;
function defineDoc<T extends JsonObject>(
  definition: CommonDocDefinition<T> & LatestConversationSemantics,
): ConversationDocToken<T>;
function defineDoc<T extends JsonObject>(
  definition: CommonDocDefinition<T> & RewindableConversationSemantics,
): RewindableConversationDocToken<T>;
function defineDoc<T extends JsonObject>(
  definition: CommonDocDefinition<T> & { readonly scope: "task" },
): TaskDocToken<T>;

function defineDocFamily<T extends JsonObject, I extends JsonValue>(
  definition: Omit<CommonDocDefinition<T>, "initial"> & {
    readonly family: true;
    readonly scope: "session";
    initial(seed: I): T;
  },
): SessionDocFamilyToken<T, I>;
function defineDocFamily<T extends JsonObject, I extends JsonValue>(
  definition: Omit<CommonDocDefinition<T>, "initial"> & LatestConversationSemantics & {
    readonly family: true;
    initial(seed: I): T;
  },
): ConversationDocFamilyToken<T, I>;
function defineDocFamily<T extends JsonObject, I extends JsonValue>(
  definition: Omit<CommonDocDefinition<T>, "initial"> & RewindableConversationSemantics & {
    readonly family: true;
    initial(seed: I): T;
  },
): RewindableConversationDocFamilyToken<T, I>;
function defineDocFamily<T extends JsonObject, I extends JsonValue>(
  definition: Omit<CommonDocDefinition<T>, "initial"> & {
    readonly family: true;
    readonly scope: "task";
    initial(seed: I): T;
  },
): TaskDocFamilyToken<T, I>;
```

校验规则：

- 版本是正整数。
- 当 token 的 scope 或对话历史/fork 策略与持久化实例不一致时，类型化访问拒绝。迁移不能重新解释这些生命周期语义。
- Session 文档是仅当前（current-only）的，属于 Session。关闭并重新打开 Session 不会使其退役。
- 对话文档声明 `history` 和 `fork`；`fork: "asOf"` 要求 `history: "rewindable"`。
- 任务文档是仅当前的，从不被对话 fork 复制，并在其任务变为终端时原子退役。
- `initial()` 和 `migrate()` 返回 JSON 对象。
- 每个 `defineDoc()` 和 `defineDocFamily()` 定义都提供 `checkpointWhen`；没有默认值。只需要必需 base 的定义写 `checkpointWhen: () => false`。

`checkpointWhen()` 只选择用于限制重放的完整存储 base。它不改变 scope、生命周期、历史或 fork 语义。

具体的内置文档分组和语义在内置定义实现时声明。通用文档机制不对 model、tool、inbox 或 presentation 状态做特例处理。

### 3.2 记录与生命周期

一个持久化文档实例有一个 `DocumentRecord`：

```ts
type DocumentRecord = {
  readonly id: DocumentId;      // unique incarnation
  readonly kind: string;        // stable definition kind
  readonly key?: string;        // families only
  readonly createdAt: Seq;      // stamped by the committing storage
  readonly retiredAt?: Seq;
} & (
  | { readonly scope: { readonly kind: "session" } }
  | ({ readonly scope: { readonly kind: "conversation"; readonly conversationId: ConversationId } } & (
      | { readonly history: "latest"; readonly fork: "current" | "initial" }
      | {
          readonly history: "rewindable";
          readonly fork: "asOf" | "current" | "initial";
        }
    ))
  | { readonly scope: { readonly kind: "task"; readonly taskId: TaskId } }
);

type DocumentCreate = DocumentRecord extends infer Record
  ? Record extends DocumentRecord
    ? Omit<Record, "createdAt" | "retiredAt">
    : never
  : never;
```

`id` 永不复用。退役并重新创建相同逻辑 kind、scope 和 family key 会创建新实例。成员关系是半开区间 `createdAt <= at < retiredAt`；未退役实例无上界。在同一次提交中创建并退役的实例具有空生命周期。

单例在逻辑上由 kind 和 scope 标识。族在逻辑上由 kind、scope 和 `key` 标识。记录保留 scope 和对话历史/fork 语义，因此不可用的扩展代码不会使现有数据消失。定义版本属于存储的 base 和 delta，因为一个实例可能包含由多个定义版本写入的记录。`DocumentCreate` 不是另一个持久化记录；它是相同的带作用域联合，但没有存储分配的生存期字段。

### 3.3 访问与创建

没有可变的 `session.document()` API。

```ts
type SessionEnd = { readonly kind: "closed" } | { readonly kind: "failed"; readonly error: unknown };

type CommitPersistence =
  | { readonly kind: "immediate" }
  | { readonly kind: "deferred"; readonly withinMs?: number };
type CommitOptions = { readonly persistence?: CommitPersistence };

/** One stored commit as `observeCommits()` publishes it (section 4.1); change order is unspecified. */
type CommitPublication = { readonly seq: Seq; readonly changes: readonly CommitChange[] };
type CommitChange =
  | Extract<StorageWrite, { readonly type: "conversation" | "entry" | "task" | "submission" }>
  | DocumentCommitChange;
/** A creation or update (`kind: "change"`), a retirement (`kind: "retire"`), or a definition-free copy. */
type DocumentCommitChange =
  | {
      readonly type: "document";
      readonly kind: "change";
      readonly record: DocumentRecord;
      readonly conversationId: ConversationId | undefined;
      readonly version: number;
      readonly value: JsonObject;
      /** Empty for a creation. */
      readonly ops: readonly Op[];
    }
  | {
      readonly type: "document";
      readonly kind: "retire";
      readonly record: DocumentRecord;
      readonly conversationId: ConversationId | undefined;
    }
  | {
      readonly type: "document.copy";
      readonly record: DocumentRecord;
      readonly conversationId: ConversationId;
      readonly source: { readonly id: DocumentId; readonly at: DocumentPoint };
    };
type CommitObserver = {
  advance(publication: CommitPublication, context: Context): void;
  end(end: WatchEnd): void;
};
type CommitObservation = { detach(): void };

interface Session extends DocumentObserver {
  /** `options.persistence` may defer storing the commit (section 4.1). */
  commit<T>(change: (tx: Tx) => T | Promise<T>, context: Context, options?: CommitOptions): Promise<T>;
  close(context: Context): Promise<void>;
  /** Settles once closed, Storage included: `{ kind: "closed" }`, or `{ kind: "failed", error }` (section 10.1). */
  readonly closed: Promise<SessionEnd>;
  observeCommits(observer: CommitObserver): CommitObservation;
  subscribeClose(listener: () => void): () => void;

  snapshot<T extends JsonObject>(token: SessionDocToken<T>, context: Context): Promise<Readonly<T> | undefined>;
  snapshot<T extends JsonObject>(token: ConversationDocToken<T>, conversationId: ConversationId, context: Context): Promise<Readonly<T> | undefined>;
  snapshot<T extends JsonObject>(token: TaskDocToken<T>, taskId: TaskId, context: Context): Promise<Readonly<T> | undefined>;
  snapshot<T extends JsonObject, I extends JsonValue>(token: SessionDocFamilyToken<T, I>, key: string, context: Context): Promise<Readonly<T> | undefined>;
  snapshot<T extends JsonObject, I extends JsonValue>(token: ConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string, context: Context): Promise<Readonly<T> | undefined>;
  snapshot<T extends JsonObject, I extends JsonValue>(token: TaskDocFamilyToken<T, I>, taskId: TaskId, key: string, context: Context): Promise<Readonly<T> | undefined>;

  snapshotAsOf<T extends JsonObject>(token: RewindableConversationDocToken<T>, conversationId: ConversationId, at: EntryId, context: Context): Promise<Readonly<T> | undefined>;
  snapshotAsOf<T extends JsonObject, I extends JsonValue>(token: RewindableConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string, at: EntryId, context: Context): Promise<Readonly<T> | undefined>;

  /** A synchronous observer of one document address, for adapters (section 9.1); the scope arguments as for `snapshot()`. */
  observeDoc<T extends JsonObject>(token: SessionDocToken<T>, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  observeDoc<T extends JsonObject>(token: ConversationDocToken<T>, conversationId: ConversationId, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  observeDoc<T extends JsonObject>(token: TaskDocToken<T>, taskId: TaskId, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  observeDoc<T extends JsonObject, I extends JsonValue>(token: SessionDocFamilyToken<T, I>, key: string, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  observeDoc<T extends JsonObject, I extends JsonValue>(token: ConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  observeDoc<T extends JsonObject, I extends JsonValue>(token: TaskDocFamilyToken<T, I>, taskId: TaskId, key: string, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
}

interface Tx {
  conversation(id: ConversationId): Promise<ConversationRecord | undefined>;
  entry(id: EntryId): Promise<EntryRecord | undefined>;
  /** Undefined when the entry is absent or has another kind. */
  entry<D extends JsonValue>(token: Entry<D>, id: EntryId): Promise<TypedEntry<D> | undefined>;
  task(id: TaskId): Promise<TaskRecord<JsonValue, JsonValue, JsonValue> | undefined>;
  scanConversations(query: ConversationQuery, limit: number, cursor?: Cursor): Promise<Page<ConversationRecord, Cursor>>;
  scanEntries(query: EntryQuery, limit: number, cursor?: Cursor): Promise<Page<EntryRecord, Cursor>>;
  scanTasks(query: TaskQuery, limit: number, cursor?: Cursor): Promise<Page<TaskRecord<JsonValue, JsonValue, JsonValue>, Cursor>>;
  submission(id: SubmissionId): Promise<SubmissionRecord | undefined>;
  submissionByRequest(conversationId: ConversationId, requestId: string): Promise<SubmissionRecord | undefined>;

  createConversation(options: { readonly ownership: ConversationOwnership }): Promise<ConversationRecord>;
  forkConversation(
    parentConversationId: ConversationId,
    at: EntryId,
    options: { readonly ownership: ConversationOwnership },
  ): Promise<ConversationRecord>;
  appendEntry(conversationId: ConversationId, value: EntryDraft): Promise<EntryRecord>;
  /** The token supplies `kind` and types `data`. */
  appendEntry<D extends JsonValue>(
    token: Entry<D>, conversationId: ConversationId, value: TypedEntryDraft<D>,
  ): Promise<TypedEntry<D>>;
  createTask<I, S extends { phase: string }, R, H extends object>(
    task: Task<I, S, R, H>, input: I, options: TaskOptions,
  ): Promise<TaskId<R>>;
  /** Raw submission record; no admission rules (busy check, inbox, placement). Hosts use `Conversation.submit()`. */
  createSubmission(create: SubmissionCreate): Promise<SubmissionRecord>;
  /** Settle a queued or placed submission; only a placed input or continue can be answered. A settled one stays unchanged. */
  settleSubmission(id: SubmissionId, settlement: SubmissionSettlement): void;
  /** Newest visible entry of the conversation that carries a `head`. */
  latestHeadMarker(conversationId: ConversationId): Promise<(EntryRecord & { readonly head: EntryId }) | undefined>;
  /** Record a queued submission's placement at `entry`: an input becomes `placed`, a write `done` (section 6). The caller appends the entry and edits `pi.inbox` and `pi.live`. */
  placeSubmission(id: SubmissionId, entry: EntryId): void;
  /** Deliver a signal to a task (section 5.7); reads the task, so it comes before the commit's first table write. */
  signal<T>(taskId: TaskId, token: SignalToken<T>, key: string, value: T): Promise<SignalResult>;

  doc<T extends JsonObject>(token: SessionDocToken<T>): Promise<Draft<T>>;
  doc<T extends JsonObject>(token: ConversationDocToken<T>, conversationId: ConversationId): Promise<Draft<T>>;
  doc<T extends JsonObject>(token: TaskDocToken<T>, taskId: TaskId): Promise<Draft<T>>;
  doc<T extends JsonObject, I extends JsonValue>(token: SessionDocFamilyToken<T, I>, key: string, seed: I): Promise<Draft<T>>;
  doc<T extends JsonObject, I extends JsonValue>(token: ConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string, seed: I): Promise<Draft<T>>;
  doc<T extends JsonObject, I extends JsonValue>(token: TaskDocFamilyToken<T, I>, taskId: TaskId, key: string, seed: I): Promise<Draft<T>>;

  retireDoc<T extends JsonObject>(token: SessionDocToken<T>): Promise<void>;
  retireDoc<T extends JsonObject>(token: ConversationDocToken<T>, conversationId: ConversationId): Promise<void>;
  retireDoc<T extends JsonObject>(token: TaskDocToken<T>, taskId: TaskId): Promise<void>;
  retireDoc<T extends JsonObject, I extends JsonValue>(token: SessionDocFamilyToken<T, I>, key: string): Promise<void>;
  retireDoc<T extends JsonObject, I extends JsonValue>(token: ConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string): Promise<void>;
  retireDoc<T extends JsonObject, I extends JsonValue>(token: TaskDocFamilyToken<T, I>, taskId: TaskId, key: string): Promise<void>;
}
```

创建 ID 的事务方法是异步的，因为远程存储可能持久地分配全局唯一的数字 ID。对话创建始终要求显式所有权；没有事务包装器会注入执行任务。对于任务所有权，调用方只提供类型化任务 ID。Session 从任务的最终候选记录推导持久化 owner 对话。

拥有任务可以在同一事务中更早提交或暂存。在 Storage 接纳之前，Session 会拒绝新任务或对话的缺失、`completing`、终端或带中止标记的拥有者，判断依据是该事务中拥有者的最终候选记录。因此任务不能在其完成的提交中创建拥有的工作。显式 `conversationId` 与其拥有者对话不同的子任务，以及 `background: true` 的子任务，同样被拒绝。现有 owner 边在其拥有者之后完成时仍然有效。对话创建返回惰性记录，绝不是可操作句柄。`forkConversation()` 额外校验一个可见条目并应用第 3.7 节。只有公共的类型化 `tx.doc()` 是 get-or-create。内部 fork 复制可以直接从存储值创建新实例而不需要定义。`tx.doc()` 接收定义 token，由其提供静态类型、初始化器、迁移和检查点策略。保持作用域的重载要求调用方只提供具体的 conversation/task ID，对于族还提供其 key 和创建 seed。普通定义不注册，普通文档在 open 时不扫描。

- 现有实例按第 3.6 节惰性重建和迁移。通过 `tx.doc()` 到达的迁移在其外层事务中暂存。
- 缺失的单例调用 token 的 `initial()`。缺失的族成员调用 `initial(seed)`。创建存储初始 base。
- 对同一逻辑地址的首次获取在 await 前记忆化。该事务中之后的获取返回同一草案；对于缺失的族，首次调用的分离 seed 胜出，之后的 seed 被忽略。
- `snapshot()`、`snapshotAsOf()` 和 `watchDoc()` 从不创建或持久化迁移。请求的实例缺失时返回 `undefined`，并只在内存中迁移重建的值。
- 任务作用域的 `tx.doc()` 对照事务的最新候选任务记录校验，回退到已提交状态。此内部校验不是调用方的表读取，不触发 `ReadAfterWrite`。其对话从任务记录推导。
- `retireDoc()` 解析逻辑地址而不创建它。退役已获取的草案会在退役前持久化其最终内容。同一事务中之后对该地址的 `tx.doc()` 以新草案和新 ID 创建新实例。
- 终端候选拒绝之后的任何任务文档访问。终端结算会退役现有任务文档以及同一事务中更早创建的任务文档。
- `snapshot()` 返回当前可共享的不可变修订。不支持修改它或任何保留的后代；需要可变所有权的调用方必须先复制它。
- `watchDoc()` 返回绑定到一个已提交实例的 watch（第 9.2 节）。
- `tx.doc()` 为该事务返回一个可撤销的 Astra overlay `Draft<T>`。
- 历史读取从不在过去创建文档。

`snapshotAsOf()` 仅适用于可回退对话文档。它校验 `at` 通过所请求对话的祖先可见，选择拥有该条目的祖先对话，然后找到其创建/退役区间包含该条目提交的逻辑单例/族实例。它从不从今天的实例开始，也从不创建实例。不存在此类实例时返回 `undefined`。

在 `B` 于条目 `E` fork `A` 后，请求 `B` 在继承的 `E` 处的状态读取 `A` 的历史实例；`B` 的复制实例是之后创建的。若实例被退役并重建，历史查找选择目标提交时存活的实例。

### 3.4 变更所有权

Durable 直接使用 Chord Delta 的不可变事务形态：

```ts
interface Prepared<T extends object> {
  readonly base: T;
  readonly value: T;
  readonly ops: readonly Op[];
  readonly baseRevision: number;
  abort(): void;
}
interface Change<T extends object> {
  readonly state: Draft<T>;
  prepare(): Prepared<T>;
  abort(): void;
}
interface Tracker<T extends object> {
  readonly value: T;
  readonly revision: number;
  beginChange(): Change<T>;
  prepareReplace(value: T): Prepared<T>;
  adopt(prepared: Prepared<T>): void;
}
```

每个已加载文档拥有一个 tracker，其 `value` 是其当前不可变修订。不可变性是受信任的所有权约定，而非运行时冻结：修订及其后代在转移给 tracker 后绝不能修改。`prepare()` 撤销草案、发出分离的自包含操作，并在 Storage 接纳前用优化的不可变应用器计算 `value`。未改变的子树与 `base` 结构共享。操作放置载荷也可能与 `value` 共享；修改已准备的操作或不可变修订均不受支持。Astra 对证明为无操作的变更保留空操作批次，但 Durable 对非空结构批次不执行额外的整体值相等检查。

`abort()` 是幂等的。`adopt()` 只接受来自该 tracker 当前修订的已准备结果，然后只执行同步指针交换到已计算的不可变 `value`。它不执行 diff、应用、分配或回调。Session 变更线允许每个 tracker 最多一个打开中的变更，并确保在准备、Storage 结算和采纳之间没有结果变陈旧。

首次 `tx.doc()` 获取调用 `tracker.beginChange()`，并在可能异步的 Session 回调剩余部分记忆化该变更的草案。

事务行为：

```text
begin transaction
  acquire and memoize document changes by logical address
  mutate revocable Astra overlay drafts
callback settles
  seal Tx; synchronously prepare or abort every open change, revoking every draft
  if any acquisition is pending: abort open changes, reject, then drain and abort it
callback fails with no pending acquisition
  abort every open change; persist and publish nothing
callback succeeds with no pending acquisition
  prepare every open change -> immutable next revision + self-contained Chord Op[]
  Session evaluates each required/ordinary document write exactly once
commit deferred and holdable (section 4.1)
  join the writer's queue unstored; release the line
  once the commits before it are published: adopt every prepared change by pointer swap;
    queue its ops per document; watches and view mounts capture it synchronously;
    observeCommits() does not; invoke listeners later
otherwise, at logical admission (section 4)
  take the held ops of every document the commit acquired and put them in front of its own
  join the writer's pending batch; release the line
the writer's storage call makes it durable (a receipt) and settles
  after the commits before it: apply it to the read caches, adopt every prepared change by
    pointer swap; record its telemetry events
  queue one microtask that calls observeCommits() observers with what was stored
  the Session's own observers, including watches and view mounts (section 9.3), capture it
    synchronously; the waits they resolve and the aborts they queue run after that microtask
  fail the Session if an own observer threw (the commit stands, the rest of the call is not published)
the call rejects after it stored the commit
  the commit is published; the storage error rejects it and fails the Session (section 10.1),
    and an own observer's throw is reported
the commit is not stored (refused, rejected, or after a failure)
  abort every prepared change, fail the Session (section 10.1), and publish nothing
```

在封闭后解析的待定获取从不暴露草案；其变更被中止，其 promise 拒绝。Session 在释放变更线前观察每个此类结算。初始化器、迁移和替换根来自调用方代码：Session 在某个值成为不可变 tracker 修订之前，将每个值复制到独占内核所有权，并拒绝任何非严格 JSON 值。已加载和 fork 复制的根已经是来自 Storage 的分离严格 JSON，无需再次复制即可进入 tracker。Chord 的 `track()` 和 `prepareReplace()` 在 O(1) 内取得所有权而不遍历，因此它们接收的每个根都必须来自这些来源之一。迁移回调从不接收活跃 tracker 修订。

准备、校验或检查点失败发生在 Storage 接纳之前并正常回滚。Session 不对已准备操作或选定 base 执行严格 JSON 遍历：根在入口被检查，Chord 检查每个草案放置，因此每个修订、操作载荷和 base 按构造都是严格 JSON。Tracker brand 和 `baseRevision` 强制所有权与陈旧性；Session 从不替换调用方创建的已准备值。已准备的不可变候选本身成为被采纳和发布的值。只有当 Session 选择 base 时，Storage 才接收完整值；否则只接收已准备的操作批次。现有当前版本文档在空批次时不写入也不发布任何内容。非空结构批次的最终值与其 base 深度相等时，仍是有效的持久变更和发布。创建和必需版本转换在已准备批次为空时仍写入 base；值相等的版本 base 不发出 watch 更新。

赋入草案的值立即按值复制。重复放置相互独立。Chord 在复制每个放置时检查它，若值不是严格 JSON，则在草案改变之前于违规赋值处抛出：`undefined` 数组元素或嵌套对象值、非有限数、函数、symbol、bigint、访问器、symbol 键、稀疏数组，或原型既非 `Object.prototype` 也非 `null` 的对象。直接向对象属性赋 `undefined` 会删除该属性。草案读写以及所有 `Tx` 操作在回调结算后拒绝。已准备的不可变值仍可由 Session 拥有的检查点和 Storage 准备读取。

```ts
let escaped: Draft<LiveState> | undefined;
await session.commit(async tx => {
  escaped = await tx.doc(LiveDoc, conversationId);
}, context);
escaped!.generation = undefined; // throws: the draft was revoked
```

在拥有回调结算前修改草案的 fire-and-forget 工作可能静默进入该事务，不受支持。

### 3.5 base 与检查点

创建始终存储完整 base。

对于之后的普通变更，仅由定义决定存储记录是否为 base：

```ts
const useBase = definition.checkpointWhen(candidateValue, ops, { deltasSinceBase });
```

Session 在 tracker 准备后恰好计算一次该谓词。`deltasSinceBase` 计数该实例最新 base 之后已存储的 delta，不包括正在评估的变更。Storage 在物化当前值时报告它；Session 在每次采纳写入后递增它，在每个 base 后重置它，因此评估不执行 Storage 读取。创建和版本转换要求 base，不调用它。延迟提交的谓词也只运行一次，在它被持有时对照存储计数运行；它选择的 base 与持有的变更一起存储，正如持有操作溢出的存储那样（第 4.1 节）。Session 随后只把选定表示交给 Storage：

```text
required or predicate true -> base with complete value
otherwise                  -> delta with the prepared Chord operation batch
```

除非定义选择了检查点，Chord 根替换操作仍是 delta；它不授权回收。谓词失败在 Storage 接纳之前中止已准备事务。Storage 不执行定义代码，且从不接收带有选定 delta 的未使用完整候选。

- 对于 Session、任务和 latest 对话文档，已提交 base 允许物理回收较旧记录。
- 对于可回退对话文档，base 限制重放，但从不允许移除可寻址历史。
- 从不设置检查点的定义可能创建无界重放尾部。这是定义缺陷，不是后端启发式。
- Storage 不计数编码字节、不与 `initial()` 比较，也不发明检查点。

定义可以直接限制重放：

```ts
checkpointWhen: (_value, _ops, info) => info.deltasSinceBase >= 31
```

高变更率的活跃文档可以在变为空时设置检查点：

```ts
checkpointWhen: (value, _ops) =>
  value.generation === undefined &&
  value.tools === undefined
```

### 3.6 版本与迁移

一个迁移回调处理所有受支持的旧版本。

```text
stored == token -> use value
stored < token  -> call migrate(value, storedVersion)
stored > token  -> reject typed access
no migrate      -> reject older stored version
```

`migrate()` 是纯函数，返回完整的当前版本值。迁移由访问驱动：`tx.doc()`、`snapshot()`、`snapshotAsOf()` 和 `watchDoc()` 通过传入该调用的 token 重建并迁移。Harness open 不扫掠普通文档。

- 只读访问只在内存中迁移，从不写入。它可以在该已迁移不可变修订上缓存 tracker，并附带较旧的存储版本标记；下一次成功的 `tx.doc()` 访问仍会写入所需的当前版本 base。缓存的 tracker 只服务于其值物化版本的 token。使用任何其他版本的访问（例如来自重载扩展代码的 token）会丢弃它并重新加载存储值，因此每个 token 都从存储版本迁移，或拒绝较新版本。迁移始终从分离的存储值开始。`tx.doc()` 在其外层事务中暂存迁移；回调失败不持久化任何内容，之后的草案编辑合并为一个最终必需 base。
- 可回退历史不被重写。当前和历史重建值在重放后迁移。
- 任何已存储版本迁移之后，首次 `tx.doc()` 事务写入必需的当前版本 base，即使迁移后的 JSON 深度相等。
- fork 从 Storage 取得选定的存储值/版本，而不是类型化迁移 tracker 缓存。子级复制该存储对，并在之后的类型化访问时迁移。
- 未访问的文档以及定义不可用的文档保留其存储实例、版本和字节。

### 3.7 Fork

对话 fork 指向一个具体的可见条目 `E`。

子级对话记录包含截至 `E` 的条目，即使同一提交还追加了更晚的条目。`E` 处的文档状态是包含 `E` 的提交的最终状态。不同文档状态需要不同提交。

每个对话文档遵循其 `DocumentRecord` 中持久化的 history/fork 策略：

| 对话设置 | 子级值 |
|---|---|
| `fork: "asOf"` | 父级在 `E` 提交时的值 |
| `fork: "current"` | 运行 fork 提交时选定的已提交父级值 |
| `fork: "initial"` | 不复制实例；首次子级访问时初始化 |

`current` 和 `asOf` 复制逻辑上存在的对话单例和族实例，保留未知定义及其存储版本。复制的值成为具有新 ID 和初始 base 的独立子级实例。`initial` 不复制实例；子级首次访问时从提供的定义创建它。任务文档和任务从不复制。Session 文档保持共享且不可回退。

Fork 复制读取已提交的存储值，而非类型化 tracker 缓存。因此，创建 fork 的事务若同时写入父级的某个 `fork: "current"` 文档则拒绝；先提交父级变更，使 fork 只有一个明确的存储源修订。

Fork 暂存后端侧 `document.copy` 命令，携带子级创建记录和精确的源实例/点。Storage 物化每个源，并将其存储值/版本持久化为子级的独立初始 base；远程 Storage 在服务端执行。每次复制读取独立于写数组顺序的已提交批次前源状态。选定的源不得在同一批次中被创建、更改或退役。复制与对话、覆盖、registry 写入及其他变更保持原子。

未访问的副本在 Session 内存中只保留其描述符。创建事务内的类型化访问惰性读取分离的源，按需迁移，并用包含最终已准备值的普通子级创建替换副本。无定义副本发布显式 `document.copy` 元数据而非值。该元数据宣告 Storage 支持的初始状态，从不被解释为文档值。Watch 和挂载视图通过在 Session 变更线上原子捕获基线和订阅来水合：已存在的更晚提交成为基线，而注册后提交的则被投递。发布和 watch 是收敛机制，不是审计流。挂载聚合必须在一个 Session 变更线操作中获取其所有文档基线并提交订阅，从而绝不暴露来自同一次提交的混合状态。

## 4. 事务与存储所有权

Session 在内存中以 Chord tracker 形式保存它加载或创建的文档，因此读取和变更无需 Storage 访问。缓存按使用而非按历史有界：没有 watch 观察的文档在 `documentRetentionMs`（默认十分钟；`0` 在使用后立即丢弃）内未被读写则离开，下一次访问从 Storage 加载。被观察的文档永不离开。逐出在变更线上运行，在每次提交后以及下一个到期时间的后台定时器（第 5.6 节）触发时（最旧空闲文档的，或保留时间缩短后更早），因此事务绝不丢失其持有的 tracker。不是毫秒数（`0` 或更大）的保留值表示默认；`Infinity` 保留文档。观察者固定它观察的实例，并在该实例退役时释放它。宿主拒绝后台定时器时（如 Cloudflare Workers 中的默认情况），只有提交执行逐出。反复使用的文档按粒度最多移动到逐出顺序的尾部一次，粒度为预留时间的十分之一，至多一秒。任务文档也随其任务退役（第 5.5 节）。`createSession(storage, { documentRetentionMs, setTimer })` 为普通 Session 设置它们；Harness 每次使用读取其设置。

Session 提交回调可以是异步的。Session 变更线一次运行一个作业：一个提交的回调及其结算，或变更线上的一次读取。带写入的提交随后加入待处理批次（逻辑接纳），变更线继续下一个作业。Storage 与变更线重叠（组提交）：变更线外的写入者将所有在无存储调用进行中时接纳的提交作为一次 `Storage.commit()` 调用发送（第 10 节），每个提交有自己的 `seq`，并按变更线顺序逐个发布。内存始终显示日志的完整前缀，加上延迟提交持有的内容（第 4.1 节）。外部模型、进程、工具、网络和人的效果在变更线外运行。

任何作业都不观察未发布提交写入的内容。作业每次读写都触及一个键：记录（任务、对话、条目、提交记录、对话作用域请求 ID）、文档地址或实例、作用域的文档、对话的最新条目，或在调度器中，所有权节点下的存活工作、无 owner 的根以及取消意图集合；无法键控的扫描触及每个键。当某个写该键的已接纳提交尚未发布时，作业等待直到它被存储并发布，然后继续；等待的作业持有变更线，因此未发布写入只会减少。作业首次如此触及之前的代码提前运行：回调可以在较早提交存储时运行，取消在作业开始时检查。调度器在记录其读取键的区域中决策，并在此类等待后再次运行（第 5.4 节）。提交的结果在发布后交付，每个作业的结果（带和不带写入的提交、读取、延迟提交、回调错误）按变更线顺序交付；不写入且未在任何门等待的调度器提交立即交付给调度器。使 Session 失败的失败让之后每个结果变为 `SessionFailed`；回调自身的错误、取消或被拒绝的只读提交只影响其作业。最多 256 个已接纳作业等待其结果；超过后变更线等待。界限是计数而非字节：等待内容受一个提交可持有量限制（工具输出受其输出限制），乘以计数。

提交在存储它的存储调用结算后发布，因此每个视图与内存在同一步改变。具有 `publishing()` 的 Storage 在其自身作用域内运行每个提交的发布：存储后端在其附加宿主的批次中运行它，因此 Durable 视图上的 Chord source 在每次提交一个批次中被标记。其发布将其应用到 Session 的读取缓存并在内存中采纳；然后同步地是提交的遥测事件（`pi.durable.entry`、`pi.durable.submission`），然后是 Session 自己的观察者：文档 watch、对话视图挂载、任务图、调度器和提交等待，以及适配器附加的观察者（`observeDoc()`、`observeConversation()`、`observeTaskGraph()`，第 9.1 节）。它们推进 watch 并解析等待，但不运行任何任务代码：提交新标记的任务的中止信号在微任务中随后发出。宿主 `observeCommits()` 观察者在发布后一个微任务运行，在提交记录到的运行结束的 `onRunEnd` 钩子之后（第 8.8 节），在提交解析的每个等待和排队的每个中止之前：这些续体由自有观察者在该分派之后排队。宿主监听器与 watch 监听器之间、以及 `onWake` 之间没有顺序：它们是提交的独立观察者，已为较早帧排队的 watch 投递可能先投递此提交。同一次存储调用的两个提交相隔一个宏任务发布，因此第一个的宿主监听器及其解析等待的续体（`commit()`、`Submission.wait()`、`waitForTask()`）在第二个发布前运行。

```text
commit([.., 41, 42]) settles
publish 41: caches, trackers, run ends noted (section 8.8), telemetry events, own observers (views advance, waits resolve)
microtask: onRunEnd hooks of 41's run ends
microtask: observeCommits() observers
microtasks after it: wait continuations, session.commit() resolves, abort listeners
microtasks, in no order relative to the above: watch listeners, onWake
macrotask: publish 42
```

发布从不抛出。抛出的遥测适配器被报告（`host_error`，回调 `telemetry`；普通 Session 丢弃它，如同丢弃每个报告），提交解析；宿主监听器的抛出被报告（第 10.1 节），适配器观察者的抛出也会被分离并结束（第 9.1 节）。自有观察者的首个抛出被保留，其他观察者和宿主监听器仍获得该提交，之后它在宿主监听器获得它之后使 Session 失败；提交成立并解析，同一次调用中其后的提交不发布（第 10.1 节）。在内存采纳提交时抛出则不同：它不再发布，Session 失败，提交以该错误拒绝。Storage 已存储但调用随后拒绝的提交是持久的：它被发布，其解析的等待保持已解析，提交以存储错误拒绝，Session 随之失败；该提交中自有观察者的抛出随后作为 `listener_error` 报告。

`observeCommits(observer)` 在变更线上通过每个观察者一次同步 `observer.advance(publication, context)` 调用观察已存储提交，每个调用恰好包含该存储事务存储的内容（第 4.1 节）。它同步附加并返回带幂等 `detach()` 的 `CommitObservation`；与其他 `observeXXX()` 不同，它没有 `value`：提交是事件而非状态，Session 在自身首次提交前不知道 Storage 的最新 `seq`。仅当观察者已附加时，发布才排队该提交的一次分派；分派调用运行时已附加的观察者。因此，在发布与分派之间附加的观察者只有在发布时已有某些观察者附加时才获得该提交；其间分离的不会获得；分派运行后附加的会错过它。`observer.end(end)` 带一个 `WatchEnd` 到达一次：`ended` 在 Session 关闭后、其最后一次发布之后，或 `failed` 带使其失败的错误；绝不在 `detach()` 后到达。`advance` 抛出或返回拒绝 promise 的观察者被报告（第 10.1 节）、分离并结束为 `listener_error`；其他观察者仍获得该提交。`subscribeClose()` 在关闭开始时、接纳封闭后同步观察关闭，失败关闭 Session 时也如此；Harness 在那里结束等待、watch 和流，并在每个关闭监听器运行后向任务调用发信号，因此任务持有的内容以 Session 的原因结束，而不是作为被中止。它返回幂等释放器；其监听器不得阻塞或调用 Session API，抛出的监听器被报告而不影响其他监听器（第 10.1 节）。Watch 监听器仍稍后作为变更线从不等待的微任务运行（不变量 7）。

```ts
await session.commit(async tx => {
  const conversation = await tx.conversation(conversationId); // table read
  const live = await tx.doc(LiveDoc, conversationId);

  await tx.appendEntry(conversationId, message);     // first table write
  delete live.generation;                            // document mutation remains valid
  await tx.createTask(Follow, {}, { ownership: { kind: "conversation" }, conversationId }); // further table writes are fine
}, context);
```

变更接纳发生在提交回调开始前的 Session 变更线上。关闭封闭变更接纳和任务预留，运行关闭监听器，并向每个任务调用发信号；已接纳的回调完成（包括在其触及处的等待），每个待定和进行中的存储调用结算并发布，关闭时的写入和持有的变更经过同一写入者，然后存储关闭。提交被接纳后，调用方取消不会中断存储结算或撤销提交。取消关闭等待不会重新开放接纳。`unloadDocuments()`、为另一定义版本的重载，以及持有文档到期时的存储等待直到每个已接纳提交发布，然后通过写入者存储该时点持有的内容。

表规则：

- 表是对话、条目、任务和提交记录。
- 首次表写入之前允许表读取。
- 首次表写入之后的任何表读取抛出 `ReadAfterWrite`。
- 表写入后文档访问和 read-your-writes 仍可用。
- 创建方法返回其创建的 ID/记录；调用方不回读它。
- `Conversation.admit(tx, draft)` 和 `ConversationHandle.admit(tx, draft)` 位于提交首次表写入（包括另一次接纳）之前；否则它们抛出 `ReadAfterWrite`，无论该接纳是否读取表（第 6 节）。`tx.signal()` 读取任务记录并遵循同一规则（第 5.7 节）。

存储所有权：

- 提交参数在 `Storage.commit()` 结算前是借用的。
- 结算后保留的任何内容先分离。
- 内存存储递归复制保留的 JSON 容器。
- JSONL 和 SQLite 通过序列化解离并解码索引。
- 每次存储读取返回分离的 JSON 值。
- 不可变字符串可以共享；可变数组和对象不可以。

### 4.1 延迟提交

写入只涉及可以廉价丢失的内容（例如流式回答或运行中的工具输出）的提交，可以在显示后稍晚存储：

```ts
await runtime.commit(
  async (tx) => { (await tx.doc(LiveDoc, conversationId)).generation!.message = partial; },
  context,
  { persistence: { kind: "deferred", withinMs: 1_000 } },
);
```

`Session.commit()`、`Conversation.commit()`、`TaskRuntime.commit()` 以及工具的 `api.commit()` 接受该选项；没有它，或使用 `{ kind: "immediate" }` 时，提交在解析前存储。`withinMs` 是毫秒数，`0` 或更大（`Infinity` 等待下文其他触发器之一）；其他任何值以 `TypeError` 拒绝。没有它时，Harness 使用 `settings.progress.persistWithinMs`（默认 1,000），普通 Session 使用其 `persistWithinMs` 选项（默认 1,000）。

该标记是一种许可。延迟提交只有在经过其回调、结算和只读检查后，其每个写入都更改一个现有的 `history: "latest"` 且 `fork: "initial"` 的对话文档（按其存储版本）时，才被**持有**。其他任何内容，例如条目、任务状态、提交记录、另一文档、文档的创建、迁移或退役，都会使其成为立即的普通提交。被持有的提交通过指针交换在内存中采纳、解析，并发布给 Session 自己的观察者：文档 watch 和对话视图（第 9 节）。其存储版本和 delta 计数保持不变；其操作等待并按实例折叠（Chord 的 `PendingOps`），实例在缓存中被固定，因此空闲逐出在任何保留时间下都跳过它。

持有的内容由以下最早者存储：

1. 获取该文档（`tx.doc()`）并存储任何内容的普通提交，无论它更改文档还是只读取：持有的操作在其自身操作之前，放入该实例唯一的内容写入，并在其存储事务中。因此被持有文档的已存储 delta 始终始于其持有的操作；提交写入的 base 覆盖它们；
2. 文档的截止时间，即其在 Session 时钟上持有提交的最早 `withinMs` 截止时间，由一个前台定时器维持（第 5.6 节）；触发时，每个持有文档在一个存储事务中存储：截止时间是最晚时间，其他文档在那里成本只多一点；
3. `close()`，在关闭时的写入之后、tracker 被丢弃之前；该存储失败会使 Session 失败，后端仍关闭；
4. 任何丢弃持有它们的 tracker：`unloadDocuments()`，以及另一文档版本的 token（它从 Storage 重新加载该文档）；退役是情况 1。

持有的操作只在提交的逻辑接纳时离开其队列（第 4 节），即所有可失败步骤之后：普通提交的回调、结算或检查点失败会保留它们，且提交绝不按变更线顺序存储排在其后的持有。被持有提交在其之前的提交发布时于内存采纳并发布，其写入在此之前保持未发布：读取该文档的提交等待它。存储像任何存储写入一样失败：它使 Session 失败（第 10.1 节）。超过 Chord 的 `MAX_PENDING_OPS`（10,000）持有操作，或当持有提交的 `checkpointWhen` 选择了 base 时，存储写入当前值的 base。失败的 Session 不存储任何内容；重新打开后没有持有内容。

发布：Session 自己的观察者每次持有提交被内存采纳时看到它一次；对于存储持有变更的普通提交，只看到其自身操作。`observeCommits()` 看到每个存储事务恰好存储的内容，并在存储后发布一次（第 4 节）：持有提交不产生任何内容，存储它们的提交或截止时间发布存储的操作（持有操作在前）。提交退役的文档只发布为其退役：之前存储的持有操作和提交自身变更不发布。将 `observeCommits()` 发布应用到存储状态的消费者（例如副本）在每个存活文档中与 Storage 保持相等。其 `seq` 值在未发布的地方有空缺。

一致性：每个已存储文档都是内存中曾有过的状态，通过 `tx` 读取持有文档的普通提交将其与所推导的任何内容一起存储。崩溃丢失的是持有提交的变更：最多 `withinMs` 加上变更线和 I/O 延迟。在提交之外读取的值（`snapshot()`、watch）可能领先 Storage；若不通过提交读取，不能从其推导任何持久内容。Storage 的其他读者（例如另一进程、副本或导出）在持有变更存储后看到它们。

Harness 恰好延迟两种提交：生成部分内容（第 8.3 节）和运行中的工具进度（第 7.3 节）。每个消费或清除它们的提交都读取 `pi.live`，因此先存储它们（第 8.2 节）。

## 5. 任务

### 5.1 定义

```ts
type TaskOutcome<R> =
  | { readonly status: "completed"; readonly result: R }
  | { readonly status: "failed"; readonly error: TaskOutcomeError; readonly result?: R }
  | { readonly status: "aborted"; readonly reason?: string; readonly result?: R }
  | { readonly status: "orphaned"; readonly reason: string }
  | { readonly status: "faulted"; readonly error: TaskOutcomeError };

/** `allSettled` and `failFast` resume once every task in `on` is terminal, `any` once one is (section 5.5). */
type JoinPolicy = "failFast" | "allSettled" | "any";

/** Why parked work runs again, written by the reservation that ends its wait or sleep (section 5.6). */
type WakeReason =
  | { readonly reason: "time" } // `until` reached, no signals listed
  | { readonly reason: "expired" } // `until` reached before any listed signal
  | { readonly reason: "signal"; readonly signal: string; readonly key: string } // the key whose value woke it
  | { readonly reason: "tasks"; readonly ended: readonly TaskId[] }; // terminal tasks of `on` at the reservation

type TaskState<S, R> =
  /** `wake`: why it woke from its last wait or sleep, kept while it runs at the checkpoint it woke at. */
  | { readonly status: "pending"; readonly checkpoint: S; readonly wake?: WakeReason }
  | { readonly status: "running"; readonly checkpoint: S; readonly wake?: WakeReason }
  /** Parked without an invocation until the tasks in `on` are terminal, as `policy` says; then resumes at `checkpoint` (section 5.5). */
  | {
      readonly status: "waiting";
      readonly checkpoint: S;
      readonly on: readonly TaskId[];
      readonly policy: JoinPolicy;
    }
  /**
   * Parked without an invocation until the Harness clock reaches `until` or one of `signals` holds a value no wake
   * used, whichever comes first; needs `until` or a non-empty `signals` (sections 5.6, 5.7).
   */
  | {
      readonly status: "sleeping";
      readonly checkpoint: S;
      readonly until?: number;
      readonly signals?: readonly SignalKey<unknown>[];
    }
  /** Outcome decided; terminal once no ordinary owned work below is live (section 5.5). Runs no more code. */
  | { readonly status: "completing"; readonly outcome: TaskOutcome<R> }
  | { readonly status: "terminal"; readonly outcome: TaskOutcome<R> };

/** Who owns a task: its conversation (a top-level task) or another task of the same conversation. */
type TaskOwnership = { readonly kind: "conversation" } | { readonly kind: "task"; readonly taskId: TaskId };

type TaskRecord<I, S, R> = {
  readonly id: TaskId<R>;
  readonly conversationId: ConversationId;
  readonly kind: string;
  readonly version: number;
  readonly input: I;
  /** Owning task; absent for a task its conversation owns. Immutable. */
  readonly owner?: TaskId;
  readonly background: boolean;
  readonly abortRequested: boolean;
  /** `restart` when the mark abandons the task after a restart, not an abort request (section 5.4). */
  readonly abortReason?: "restart";
  /** From `TaskOptions.abandonOnRestart`. Immutable. */
  readonly abandonOnRestart?: true;
  /** Wall clock at the first change to `running`; kept through waits and recovery. */
  readonly startedAt?: number;
  /** Wall clock at the change to `terminal`. */
  readonly endedAt?: number;
  /** Times in a row a crash cut it off without a state change since; a close does not count (section 5.4). */
  readonly restarts?: number;
} & (
  | {
      readonly state: Extract<TaskState<S, R>, { status: "pending" | "running" | "waiting" | "sleeping" }>;
      readonly memos?: Readonly<Record<string, JsonValue>>;
    }
  | {
      readonly state: Extract<TaskState<S, R>, { status: "completing" | "terminal" }>;
      readonly memos?: never;
    }
);

type RunningTask<I, S, R> = TaskRecord<I, S, R> & {
  readonly state: Extract<TaskState<S, R>, { status: "running" }>;
};

/**
 * State a task commits for itself: a replacement checkpoint, a wait, a sleep, or its outcome. A returned `terminal`
 * state becomes `completing` while ordinary owned work below is live (section 5.5). A task never writes its own `wake`.
 */
type NextTaskState<S, R> =
  | { readonly status: "running"; readonly checkpoint: S; readonly wake?: never }
  | Extract<TaskState<S, R>, { status: "waiting" | "sleeping" | "terminal" }>;

interface HookRunner<H extends object> {
  each<K extends keyof H>(name: K, invoke: (handler: NonNullable<H[K]>) => void | Promise<void>): Promise<void>;
}

type PhaseHandler<I, P, S, R, H extends object> = (
  task: RunningTask<I, P, R>,
  runtime: TaskRuntime<I, S, R, H>,
  context: Context,
) => Promise<void>;

interface TaskRuntime<I, S, R, H extends object> extends DocumentObserver, DocumentReader {
  readonly taskId: TaskId<R>;
  readonly conversationId: ConversationId;
  readonly signal: AbortSignal;
  /** Registry snapshot of the current phase; refreshed at every phase boundary. */
  readonly registry: RegistrySnapshot;
  /** The task's conversation's agent, resolved once for this phase (section 7.1). */
  agent(context: Context): Promise<Agent>;
  /** `HarnessOptions.settings`, resolved at each access. */
  readonly settings: Settings;
  /** `HarnessOptions.models`, resolved at each access. */
  readonly models: Models;
  readonly hooks: HookRunner<H>;
  /** Calls `HarnessOptions.env` for the task's conversation; rejects with its error. */
  env(context: Context): Promise<ExecutionEnv | undefined>;

  commit(
    change: (
      tx: Tx,
      current: RunningTask<I, S, R>,
    ) => NextTaskState<S, R> | undefined | Promise<NextTaskState<S, R> | undefined>,
    context: Context,
    /** May defer storing a commit that changes only documents (section 4.1); one that returns a state is stored. */
    options?: CommitOptions,
  ): Promise<void>;

  memo<T extends JsonValue>(name: string, context: Context): Promise<T | undefined>;
  memo<T extends JsonValue>(name: string, candidate: T, context: Context): Promise<T>;
  /** A signal key's committed state in this task, migrated to the token's version; undefined while nothing came (section 5.7). */
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
  conversation(id: ConversationId, context: Context): Promise<ConversationHandle | undefined>;
  /** Committed task record. */
  getTask<T>(id: TaskId<T>, context: Context): Promise<TaskRecord<JsonValue, JsonValue, T> | undefined>;
  /** Terminal receipt; rejects when the invocation ends. */
  waitForTask<T>(id: TaskId<T>, context: Context): Promise<SettledTask<T>>;
  /** `abortTask()` of a task this task owns, resolving once it is terminal; rejects for a task another owns. */
  abortOwned(id: TaskId, context: Context): Promise<void>;
  /** Live tasks this task owns directly, in ID order, whichever invocation created them; not those in its conversations. */
  ownedTasks(context: Context): Promise<TaskRecord<JsonValue, JsonValue, JsonValue>[]>;
  /** Outcomes of terminal tasks, in order; rejects when one is not terminal. Used after a wait (section 5.5). */
  outcomes<T>(ids: readonly TaskId<T>[], context: Context): Promise<TaskOutcome<T>[]>;
  /** Committed entry visible from the task's conversation. */
  entry(id: EntryId, context: Context): Promise<EntryRecord | undefined>;
  entry<D extends JsonValue>(token: Entry<D>, id: EntryId, context: Context): Promise<TypedEntry<D> | undefined>;
  /** Committed raw history of the task's conversation, fork-aware, as `Conversation.entries()`. */
  entries(
    query: Omit<EntryQuery, "conversationId">,
    limit: number,
    cursor: Cursor | undefined,
    context: Context,
  ): Promise<Page<EntryRecord, Cursor>>;
  /** Committed raw active transcript and model context, optionally cut off at `at`. */
  context(conversationId: ConversationId, context: Context, options?: { readonly at?: EntryId }): Promise<ContextView>;
  /** The Harness clock. */
  now(): number;
  /** Forward a non-fatal failure to `HarnessOptions.onReport`. */
  /** A `task_error`, or with `from` an `extension_error` or `host_error`, with this task (section 10.1). */
  report(
    error: unknown,
    from?: { kind: "extension"; extension?: string } | { kind: "host"; callback: HostCallback },
  ): void;
  /** Commit `{ status: "sleeping", until, checkpoint }`; resolves once stored (section 5.6). */
  sleepUntil(until: number, checkpoint: S, context: Context): Promise<void>;
  /** A `HarnessOptions.setTimer` timer for pacing work in a phase; the invocation's end disarms it. */
  setTimer(callback: () => void, delayMs: number): () => void;
}

type TaskDefinition<I, S extends { phase: string }, R, H extends object> = {
  readonly name: string;
  readonly version: number;
  initial(input: I): S;
  readonly phases: {
    [P in S["phase"]]: PhaseHandler<I, Extract<S, { phase: P }>, S, R, H>;
  };
  abort(task: RunningTask<I, S, R>, runtime: TaskRuntime<I, S, R, H>, context: Context): Promise<void>;
  migrate?(input: JsonValue, checkpoint: JsonValue, fromVersion: number): {
    input: I;
    checkpoint: S;
  };
  readonly hooks?: H;
};

interface Task<I, S extends { phase: string }, R, H extends object> {
  readonly definition: TaskDefinition<I, S, R, H>;
}

type TaskOptions = {
  /** Required: a task always names its owner (section 5.5). */
  readonly ownership: TaskOwnership;
  /** Default: the owner task's conversation, or the transaction's bound conversation. */
  readonly conversationId?: ConversationId;
  /** Conversation-owned tasks only: excluded from conversation abort and idle, and from cascades. */
  readonly background?: boolean;
  /** Its creator awaits it only in memory and does not resume after a restart (section 5.4). */
  readonly abandonOnRestart?: boolean;
};

function defineTask<I, S extends { phase: string }, R, H extends object = {}>(
  definition: TaskDefinition<I, S, R, H>,
): Task<I, S, R, H>;
```

`TaskId<R>` 是任务数字 ID 本身，带有擦除的结果类型 brand。它取代单独的任务引用包装器：`createTask()` 返回 `TaskId<R>`，类型化等待从该 ID 推断 `R`，结果无关操作接受 `TaskId<unknown>`。任务的 `conversationId` 创建后不可变；将现有任务移到另一对话的替换在 Storage 接纳前拒绝，因此持久化的对话-拥有者边不会变陈旧。

阶段映射是穷尽的，并按阶段收窄。处理器可以围绕一次效果执行多次提交，但每个持久检查点都是一次完整替换。`TaskRuntime.commit()` 在调用其回调前在 Session 变更线上重新读取并门控当前持久任务。当调用已结束、Harness 正在关闭、任务为终端，或运行调用的任务带中止标记时，它拒绝。其 `tx.createTask()` 默认为任务的对话，它追加的每个条目都将任务记录为 `byTaskId`。当回调返回状态时，运行时在同一提交中替换任务状态（即使 `options` 延迟它也会立即存储，第 4.1 节），因此检查点或结果与回调的条目、文档和子任务原子，并对照任务的检查点和结果类型类型检查。什么都不返回则保持状态不变。终端或 completing 状态丢弃 memo。`waiting` 或 `sleeping` 状态即使检查点未变也结束调用。等待在 `on` 命名缺失任务或闭合等待环时拒绝（第 5.5 节），因为环上没有任何任务能先完成；空 `on` 在下一次调度时恢复；sleep 拒绝非时间的 `until`、既无 `until` 也无非空 `signals` 的 sleep，以及已服务过等待或已过期的键（第 5.6、5.7 节）。`pending` 从不返回；只有协调和交接写入它。任务从不写 `wake`：结束等待或睡眠的保留才写（第 5.6 节）。提交相同检查点会保留它；任何其他状态丢弃它。

`Tx` 没有任务替换操作。任务只通过其运行时更改自身状态。调度器拥有预留、协调、交接、故障和孤立化；`abortTask()` 拥有中止标记。其他代码用 `abortTask()` 停止任务，并用 `waitForTask()` 读取其结果。

```ts
// Intent, effect, outcome.
prepare: async (task, runtime, context) => {
  await runtime.commit(() => ({ status: "running", checkpoint: { phase: "charge", key: newKey() } }), context);
},
charge: async (task, runtime, context) => {
  const receipt = await payments.charge(task.state.checkpoint.key); // idempotent by key
  await runtime.commit(async (tx, current) => {
    const entry = await tx.appendEntry(current.conversationId, receiptEntry(receipt));
    return { status: "terminal", outcome: { status: "completed", result: { entryId: entry.id } } };
  }, context);
},
// The abort handler decides the outcome; returning without one faults the task.
abort: async (task, runtime, context) => {
  await payments.cancel(task.state.checkpoint);
  await runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted", reason: "user" } }), context);
},
```
`memo(name, candidate)` 是一次门控提交；`memo(name)` 读取已提交记录。阶段从不在内存中等待时间：`sleepUntil()` 以持久睡眠结束阶段（第 5.6 节），`setTimer()` 只调节阶段内的工作节奏，例如进度提交；调用结束会解除其定时器，结束后的调用不设置任何定时器。通过运行时获取的 watch 在调用结束时停止。`snapshot()`/`snapshotAsOf()` 读取已提交文档，例如为 `PromptInput.read` 提供内容（第 7.4 节）。`getTask()` 和 `entry()` 各用一次查找读取已提交记录；`waitForTask()` 等待终端回执，例如工具创建的子任务。`context()` 在 Session 变更线上捕获其边界，并在变更线外从不可变条目推导视图，如同 `Conversation.context()`。调度器在内存中保留每个对话的最后一个范围和视图：其任务之后以相同 head 标记进行的读取只扫描并推导该范围尾部之后的条目。对话活跃时保留它们，失活后保留 `contextRetentionMs`。为此，存活非后台工作全部为 `sleeping`、`waiting` 或 `completing` 的对话计为失活，因为挂起工作无论等待多久都不持有调用；空闲等待仍将该工作计为存活。到期在任务变更时以及由一个后台定时器检查（第 5.6 节），该定时器从不保持进程存活；宿主拒绝它时（如 Cloudflare Workers 中的默认情况），只在任务变更时检查。保留的条目被冻结，每次读取返回各自的视图数组。与每个运行时操作一样，这些在调用结束后拒绝。

预留将 `pending`、可恢复时的 `waiting` 或可唤醒时的 `sleeping` 持久地改为 `running`。一次调用按顺序运行阶段处理器；检查点提交保持 `running`。在每个阶段（包括第一个）之前，调度器在 Session 变更线上运行一个步骤回调。它读取已提交任务，并同步对刚返回的阶段应用下面第一条匹配规则。它在同一提交中写入任何故障或交接，连同调度器写入结果时的 Harness 清理（第 5.4 节），回调内可以 await 文档访问。规则停止时会话即在此结束。因此，调用更早排队的运行时提交要么在步骤前落地并计数，要么在步骤后到达变更线并拒绝。在第一个阶段之前仅适用规则 1–3：

1. 终端、`completing`、`waiting` 或 `sleeping`：停止。
2. Session 正在关闭：停止；保留检查点和任何中止标记供重新打开。
3. 带持久中止标记的运行模式：结束并 join 运行调用；一旦任务的普通拥有工作不再存活，新的中止调用便启动（第 5.5 节）。
4. 未捕获错误：写入终端 `faulted`。
5. 检查点改变，包括同一阶段内的进度：刷新 registry 快照，并在同一任务调用中交接（第 5.4 节）或调用阶段处理器。
6. 检查点未变：写入终端 `faulted`，因为没有取得持久进度。

中止调用运行其中止处理器一次。其结算后，步骤应用规则 1、2 和 4；未返回终端结果的处理器使任务故障。当 Storage 拒绝步骤的故障或交接写入时，调用仍结束；任务保持 `running`，下一次预留再次运行它。

在 open 时，运行任务协调将存活的 `running` 任务改回 `pending`，保留其检查点和中止标记；`waiting` 任务继续等待，`sleeping` 任务继续睡眠，`completing` 和 `waiting` 任务被重新评估（第 5.5 节）。任务迁移在保留时运行，与 `pending`、`waiting` 或 `sleeping` -> `running` 原子。一个回调处理每个受支持的旧版本。定义缺失、比存储版本更旧或迁移失败的任务保持 `pending`、`waiting` 或 `sleeping` 并阻塞，直到安装合适定义或任务被中止（第 5.4 节）。`close()` 将运行时标记为正在关闭，封闭接纳和保留，向调用发信号，并结束状态和 watch。在 Session 变更线之外，它在关闭存储前结算已接纳提交并 join 调用。已在运行的 watch 回调仍归调用方所有。之后的运行时提交拒绝，close 不写任务结果；join 之后，它将其停止的任务直接写回 Storage 为 `pending`，不发布任何内容。关闭不启动新的阶段或中止调用。它不设置中止标记、不终止任务、不退役任务文档，也不发布文档退役。宿主层在关闭 Harness 之前停止向客户端暴露 Harness 状态，例如关闭为其对象提供服务的 Chord 宿主；重新连接到重新打开的 Session 会水合最后已提交状态，并从其持久检查点恢复恢复过程。

### 5.2 效果三明治

```text
commit intent phase
perform external effect
commit outcome or next phase
```

在 intent 阶段重新打开意味着效果可能已经发生。阶段处理器安全重试、轮询外部句柄或记录中断。延迟提供方由包含其句柄和下次轮询时间的持久阶段表示。

运行时拥有的 memo 是存储在存活任务信封中的小型先写者胜出值。候选插入和读取胜出者是一次 Session 提交，因此并发候选返回同一个持久胜出者。Memo 跨检查点存活，在终端替换中消失。批量进度应放在文档中。

### 5.3 终端任务

终端任务记录是持久结果回执。其结果可以直接包含小值或引用条目：

```ts
{ status: "completed", result: { entryId: toolResultId } }
```

终端转换原子地：

1. 写入终端任务记录。
2. 追加任何结果条目。
3. 退役所有以该任务为作用域的文档。
4. 解析由该任务结算的任何提交记录。

普通拥有工作仍存活的任务会在 `completing` 持有处分拆（第 5.5 节规则 4）：任务写入结果自身的写入在持有处落地，条目 1、3 及其等待者在最终提交中随后进行。

执行检查点和 memo 从终端表示中消失。终端记录仍可查询，用于等待、等待者、检查和重新打开。

Session 用它打开时的时钟（Harness 用 `HarnessOptions.now`，默认 `Date.now`）在任务记录上打生命周期时间戳：首次变为 `running` 时写 `startedAt`，变为 `terminal` 时写 `endedAt`。一旦设置，各自从被替换的记录结转，因此 `startedAt` 跨等待、`completing` 持有和重新打开存活，其间跨度包含这些时间。从未运行的任务（例如首次预留前被孤立）只有 `endedAt`；较早版本写入的记录两者都没有，升级期间存活的任务在下次运行时获得 `startedAt`。`inspect()` 在每个存活任务的记录上显示它们。工具结果的 `durationMs` 是从其工具任务 `startedAt` 到结果提交的跨度（第 8.4 节）。不存在独立的任务依赖：顺序来自任务等待其他任务（第 5.5 节）。中止标记让待处理工作到达其中止处理器，或在定义不可用时到达其 `orphaned` 结算。

### 5.4 调度器、中止与所有权

调度器串行预留符合条件的任务，然后在 Session 变更线外运行处理器。其决策在变更线上保持串行，而存储重叠（第 4 节）：每个决策在记录其读取内容的区域中读取随提交发布而变化的调度器内存（任务的记录、所有权节点下的存活工作、无 owner 的根、取消意图集合），且不暂存任何内容；当写入其中之一的提交未发布时，区域等待它并再次运行，因此 `migrate`、registry 快照、报告和清理在决策成立后只运行一次。每次提交写入其任务变更所改变的成员关系：任务创建或结束会改变从父级到最近存活任务或根对话的每个节点的存活工作，链在其接纳时加载。一个内存 `TaskInvocation` 包含模式、中止控制器和完成 promise。

中止协议：

```text
commit abortRequested
signal and join active run invocation
wait until ordinary owned work is no longer live (section 5.5)
start a fresh abort invocation
abort handler commits terminal outcome
```

运行调用在其持久中止标记出现后不得提交。每个运行时操作在其拥有调用结束后拒绝，即使 Session 仍打开；调用的信号和处理器上下文在其因任何原因结束时中止。调用只在其最后一个处理器返回后结束，因此这只取消分离的残留物，例如未 await 的 `waitForTask()` 或用处理器上下文启动的 fetch；它们已无法写入任何内容。从一个阶段处理器返回不会结束继续进入另一阶段的调用。调用模式是易变的，重新打开时从持久标记推导。取消某个调用方的 `Context` 只取消该调用或等待；它不持久中止共享工作，除非被调用的 API 提交中止标记。

任务可以创建拥有的对话和拥有的任务（第 5.5 节）。对话是持久作用域；任务是存活工作单位，由空闲计数并由中止标记。历史父子关系与所有权遍历无关。

普通遍历从显式寻址的对话开始，访问其对话拥有的任务，沿每个非后台任务拥有的任务前进，并沿每个非后台任务拥有的对话前进。拥有者变为终端后仍沿 owner 边走，但后台任务是边界：普通遍历跳过该任务及其整个拥有子树。直接对话操作从该对话内部开始，无论其拥有者是谁。直接中止存活的背景任务包括该任务并沿其普通拥有子树前进；嵌套后台拥有者仍是边界。`close()` 停止每个调用（前台和后台），不写结果，因此工作在重新打开时恢复。必须持久取消一切的宿主中止 `inspect()` 列出的每个存活任务。

`Conversation.abort()` 撤回排队输入，并标记普通遍历选中的存活非后台任务。使用 `{ background: true }` 时它跨越后台边界：标记操作被接纳时忽略后台标志的遍历到达的每个存活任务，并撤回它到达的每个对话的排队输入。然后等待它标记的每个任务变为终端且对话普通空闲；之后创建的后台工作既不被标记也不被等待。它以撤回的输入解析（`ConversationAbortResult` 的 `withdrawn`；以 `onAbort: "keep"` 保留的输入不在其中），每个是其 `pi.inbox` 项（mode、content、entry）及所属对话，按每个对话的 ID 顺序：撤回和标记是一次提交，因此将撤回输入交还发送者的宿主不会遗漏准备中止期间到达的任何输入。`Conversation.waitForIdle()` 等待该遍历不包含存活非后台任务。Harness 空闲从每个无 owner 的对话根执行相同遍历，而非全局计数任务，因此后台拥有者下的普通工作不会阻塞它。显式 `waitForTask()` 等待其引用任务，无论其后台标志如何。

中止标记幂等地级联到前台拥有的工作。持久取消意图是存活拥有者自己的记录：它的中止标记，或非 `completed` 的持有 `completing` 结果（第 5.5 节）。终端拥有者从不级联：它只在其普通拥有工作排空后才变为终端，因此其意图已应用；之后在其拥有的对话中启动的工作（例如用户询问已完成的子智能体）正常运行，并从上方由普通遍历到达。其拥有对话中的排队输入保持排队，如同失败运行后（第 6 节）。调度器在之后的协调提交中推导标记，并在 open 时再次推导，因此其间崩溃不丢失任何内容；已排队在 Session 变更线上的工作可能先多提交一次。每个存活非后台任务，若其 owner 链（向上经拥有任务和拥有对话）到达已取消的存活拥有者，且未先跨越没有自身取消意图的后台任务，则获得中止标记，包括级联后在那里创建的工作。在自身提交中推导标记使它们不进入拥有者的提交，后者可能已写入相关任务。级联到达的每个对话都像 `Conversation.abort()` 一样处理：其排队输入提交变为 `unanswered`，原因 `aborted` 并离开其 inbox，`onAbort: "keep"` 输入除外，而排队写入保留。级联从被取消任务下方开始，因此该任务自己的对话保留其队列。持有结果 `failed`、`faulted`、`orphaned` 和 `aborted` 记录与中止标记相同的持久取消意图；`completed` 不记录。对话记录和 owner 边从不随任务退役。活跃调用在提交后发信号。终端回执保证任务的普通拥有工作已排空；其下的后台工作可能继续。

每次运行调用启动都按 `TaskRecord.kind` 从调度器当前 registry 快照解析任务定义：

```text
restarts at restartLimit           -> a kind of an extension: terminal faulted (built-in tasks end themselves)
definition missing                 -> stay pending, blocked: missing_task
stored version newer than it       -> stay pending, blocked: task_too_old
stored version older than it       -> migrate(input, checkpoint, storedVersion)
  failure                           -> stay pending, blocked: migration_failed
  success                           -> commit migrated record + running atomically
equal version                       -> commit running
```

**重启。** Open 将每个存活的 `running` 任务计为被截断：它把任务写回 `pending`，并将 `restarts` 增加一。Close 不是崩溃：join 它停止的调用后，close 将这些任务写回 `pending` 而不计数，因此只有死亡、被驱逐或被重置的进程留下 `running` 记录。任务自己提交的、与其当前状态不同的状态（比较时不看 `wake`：新检查点、等待、睡眠、结果）是进度并清除计数；再次提交相同检查点、memo 和文档写入不是。挂起任务不持有调用，不累积重启。因此在下一个检查点前确定性地耗尽内存或 CPU 的工作会显示为递增计数，一旦 `restarts` 达到 `settings.restartLimit`（默认 5；`Infinity` 永不因此结束任务），任务会显式结束而不是再次运行：

| 任务 | 达到上限时 |
|---|---|
| 工具调用（`pi.tool`） | 以错误结果结束，诊断代码 `restart_limit`（"工具 X 连续被中断 3 次；不再运行"），像被中断调用那样从其槽位构建；其任务以 detail `{ reason: "restart_limit" }` 失败 |
| 压缩 | 以该错误和 detail 失败，记录在 `pi.live.compactionFailure` |
| 生成 | 以 `unanswered` 结束其运行，`pi.live.runFailure` 原因 `restart_limit`，以该 detail 失败；已经在 `finish`、`drain` 或 `yield` 中回答的运行无失败结束，其输入以该回答 `done`，生成完成（第 8.3 节） |
| 扩展的某种任务 | 调度器以 detail `{ reason: "restart_limit" }` 将其结束为 `faulted`，作为 `task_faulted` 报告，原因 `restart_limit` |

以这种方式结束自己的内置任务，以及运行以 `interrupted` 结束的生成（第 8.3 节），报告为 `task_interrupted`，带原因、任务及其 `restarts`，因此宿主保留崩溃循环信号。内置任务在阶段开始时检查计数，工具调用在读取其调用后检查；仅当任务有计数时才读取设置，因此正常路径不做更多工作。调度器在保留扩展任务时检查它，读取当前设置，因此提高上限后任务可以运行；已结束的任务保持结束。宿主死亡时在途的生成请求或延迟轮询首先是重试策略下的失败尝试（第 8.3 节）；上限仍约束它，因此本身持续截断任务的费用（例如转换巨大部分内容）最终会结束运行。达到上限时任务仍执行其通常清理，例如转换部分内容或取消延迟响应；超过后（该清理也被截断），它无清理地结束。进程死亡时运行的每个任务都被计数，不只是杀死它的那个，因此元凶旁边的长流也可能结束。重放安全调用方 await 的嵌套调用只在该调用方运行时运行，因此崩溃同时计数两者，调用方不晚于其嵌套调用达到上限；模型看到的是调用方自己的 `restart_limit` 结果。挂起在嵌套调用任务上的调用方（第 7.3 节）未运行，不计任何数。中止标记重置计数，仍运行中止处理器；被截断 `restartLimit` 次的中止处理器不再运行，任务以 detail `{ reason: "restart_limit" }` 结束为 `faulted`，作为 `task_faulted` 报告，原因 `restart_limit`。有人中止了该任务，因此其对话显示中止：运行以 `runFailure` 原因 `aborted` 结束，截断信息作为 `detail`，不转换其部分内容；压缩状态被移除而无失败。

中止调用以相同方式解析定义。当定义可以接管任务时，运行其中止处理器；否则任务按下文所述被孤立。

迁移失败报告一次为 `migration_failed`，并且仅在 registry 为该任务 kind 解析到不同定义对象后重试。

Harness 绝不因为 registry 代码缺失或不兼容就终止任务，无论在 open 时还是之后。没有中止标记的阻塞任务保持其持久记录不变、仍存活、仍阻塞普通空闲等待，并在 registry 变化时重新考虑。阻塞原因是推导的运行时状态，不是持久化任务状态。阻塞任务在 `wake()` 中不活跃（第 5.6 节）：只有 registry 变化才能让它运行，而 registry 变化会使 `onWake` 报告它活跃，因此宿主无需轮询它。任务图显示原因并跟随 registry 变化（第 9.4 节）。文档迁移仍由访问驱动。

中止阻塞任务不能运行其中止处理器，因为该代码缺失或无法接管任务。因此 Harness 将其结算为终端 `orphaned`，而不是 `aborted`：`aborted` 意味着任务自己的中止处理器运行并决定了结果，而 `orphaned` 意味着没有任务代码运行，因此任务启动的外部效果可能保持未清理。孤立的 `reason` 是阻塞原因（`missing_task`、`task_too_old` 或 `migration_failed`）。当 `abortTask()` 发现无活跃调用、无存活普通拥有工作，且当前快照无法接管任务时，标记提交直接结算它；否则调度器在它将保留中止调用时结算它，即在拥有工作排空之后（第 5.5 节），因此孤立结果从不持有。只有中止（直接、按对话或按级联）使任务孤立；仅定义缺失从不；`restart` 标记（下文）也不，其任务等待其定义，因此其中止处理器仍可清理。

以 `abandonOnRestart` 创建的任务只在其创建者的内存中被 await，且创建者在重启后不恢复，如同重放不安全工具那样。另一个 Harness 开始调度时（`resume()`，或首次提交或等待），如此任务若仍存活，就是无意义的：首次预留会将其中止标记设为 `abortReason: "restart"` 且不保留任何任务，因此下一轮看到标记。仅打开不标记任何内容，因此仅检查的 open 不标记任何任务。拥有者的检查点优先于子级的标志：拥有者位于检查点 `call` 或 `parked` 的工具任务（第 8.4 节）的子级不会被标记，无论任一状态如何，因为该拥有者不是运行时被截断，而是会再次运行；拥有者位于 `execute` 的子级会被标记。级联将 `restart` 原因向下传递给普通拥有工作；其他任何取消意图无原因地标记，并替换其下的 `restart` 标记。请求（`abortTask()`、对话中止）也替换 `restart` 标记，因此等待其定义的 restart 标记任务随后被孤立；拥有者通过 `runtime.abortOwned()` 进行的自身清理保留该标记。中止处理器在任务记录上看到原因，可区分抛弃与请求。

拥有者带取消意图时，其下任何任务都不启动运行阶段，甚至在级联标记它之前：预留会跳过它，运行中的调用在下一阶段前结束，两者都再次调度级联。此类工作只运行其中止处理器。协调或预留提交失败会使 Session 失败（第 10.1 节）。

孤立提交执行任务代码无法执行的清理：受影响的输入提交变为 `unanswered` 并带原因，任何匹配的活跃运行控制被清除，任务作用域文档退役。终端任务记录和未回答提交携带原因；唯一写入的对话记录条目是已提交生成部分内容的转换（见下文）。使运行任务故障会以 `faulted` 结果执行相同控制/提交清理；普通拥有工作仍存活时的故障会持有，其清理在最终提交中运行（第 5.5 节规则 4）。

调度器对运行或任务种类一无所知。拥有提交记录、运行控制和内置任务的 Harness 给调度器一个钩子，调度器在使自身写入的结果（`faulted` 和 `orphaned`）变为终端的提交（即持有后的最终提交）中调用它。该钩子忽略 kind 不是内置 run、tool 或 compaction 的任务，因此绝不在别处创建 `pi.live`。当 `pi.live.run` 命名任务时它结算运行（第 8 节）：已提交的生成部分内容变为中止的 `pi.assistant` 条目，正如生成中止处理器转换它那样，因此对话记录保留模型产生的内容，`pi.usage` 计数其花费（调度器提交没有任务作用域，因此条目没有 `byTaskId`）；其输入变为 `unanswered`，原因 `faulted`（detail：错误消息）或阻塞原因；`run`、`generation` 和 `tools` 被移除。故障来自任务缺陷或畸形提供方数据，例如响应中的非 JSON 值。存储失败使 Session 失败且不写结果（第 10.1 节）。对于 `pi.tool` 任务，它将任务的工具槽位标记 `done` 而不带条目；运行继续，上下文推导合成缺失结果（第 2.1 节）。对于 `pi.compaction` 任务，它移除任务的压缩状态（第 8.7 节）。任务自己提交的结果进行自身结算。Harness 还提供 `runtime.hooks` 和 `runtime.agent()` 背后的逐阶段 agent 解析（第 7.1 节）；调度器只将每个阶段的 registry 快照传给它。

在每个普通阶段边界（第 5.1 节规则 5），步骤刷新调用的 registry 快照。如果按名称解析的任务定义是与调用开始时不同的对象，且新定义可以保留任务（相同版本，或带 `migrate` 的更高版本），调用交接：步骤将任务连其检查点、memo 和中止标记提交回 `pending` 并结束调用，下一次预留在新定义下启动全新调用，应用上述保留规则。当定义缺失或不能保留任务时，调用在旧定义下继续运行，每个已解析定义报告一次 `task_outdated`，并在下一个边界重新考虑。从不结算的处理器从不交接。

### 5.5 结构化并发

任务和对话形成一棵所有权树。每个任务在创建时命名其拥有者：`tx.createTask(task, input, { ownership })`，带必需的 `TaskOwnership`：其对话（`{ kind: "conversation" }`，顶层任务）或任务（`{ kind: "task", taskId }`，子任务）。每个对话要么无 owner，要么由任务拥有（第 2.2 节）。子任务始终位于其拥有者的对话中；只有拥有的对话跨越对话边界。Owner 边不可变。

任务 `T` 的**普通拥有工作**是普通遍历在 `T` 下方到达的每个任务：`T` 拥有的任务、`T` 拥有的对话中的任务，以及对每个非后台任务同样的任务传递下去。后台任务及其下方一切被排除。对话拥有的任务可以是后台；子任务不可以。生成为其 `afterTools`、`onYield` 和 `afterRun` 钩子（第 8.3 节）创建的任务就是这样的子任务，因此 Stop 和空闲等待包含它们，从生成开始的级联首先中止它们。

从该树得出两条规则。

**中止向下流动**（第 5.4 节）。存活拥有者的取消意图（其中止标记，或持有的非 `completed` 结果）标记其普通拥有工作。后台任务是边界，除非被直接中止或被 `Conversation.abort(context, { background: true })` 中止。

**拥有工作不超出拥有者的结束而存活。** 任务只在其普通拥有工作排空后结束：

1. 任务提交的终端状态，或调度器写入的终端结果（`faulted`、`orphaned`），在任务的普通拥有工作仍存活时改为存储为 `{ status: "completing", outcome }`。调度器在没有普通拥有工作存活时，在之后的提交中写入最终 `terminal` 记录，该判断在每次提交后评估，包括持有后创建的工作。工作是否存活按提交的候选记录判断，因此完成提交本身创建的工作（例如任务拥有的对话中的任务）会持有它。Open 时重新评估每个 `completing` 任务。
2. 持有的结果是最终的：不再运行任何阶段、运行时提交或中止处理器，不需要定义，任务从不被保留或迁移，对其 `abortTask()` 只标记并返回 `marked`，从而取消下方工作。最终记录保留持有的结果和标记。
3. 持有的非 `completed` 结果是取消意图，因此下方工作被中止、排空，然后任务变为终端。持有的 `completed` 结果等待工作正常结束。
4. 写入在持有处分拆。任务写入的终端提交在持有处落地其所有其他写入，例如工具的结果条目和槽位。只有记录的终端状态、任务文档退役和任务等待者推迟到最终提交。调度器写入的结果在持有处只写记录；其 Harness 清理（第 5.4 节）在最终提交中运行，因此故障的运行任务保持 `pi.live.run` 直到其工具排空。
5. 等待者、空闲等待、检查和普通遍历在最终提交前将 `completing` 任务视为存活。

新拥有的工作需要存活拥有者：任务所有权的 `createTask` 和任务所有权的 `createConversation` 在提交最终候选中拒绝 `completing`、`terminal` 或带中止标记的拥有者（第 3.3 节）。拥有者结束后对话仍可用：在那里启动的新运行（例如询问已完成的子智能体）是该对话的普通工作，从上方由遍历到达，不属于任何结束过程。

**等待。** 阶段可以提交 `{ status: "waiting", checkpoint, on, policy }`。任务停止且不持调用，一旦 `on` 中每个任务变为终端（或在 `policy: "any"` 时至少一个变为终端，可能多个）便在 `checkpoint` 恢复；其 `wake` 命名已终端者（第 5.6 节）。`on` 可以命名任何任务，包括已终端任务；等待任务不拥有的任务（其 `owner` 不是等待任务）需要 `allSettled` 或 `any`。`any` 遵循 `allSettled` 的规则：不为其标记任何中止，空 `on` 在下一次调度时恢复，下面的环检查不变地适用（对它保守）。`on` 不得命名缺失任务或在等待图中闭合环（第 5.1 节），其边从每个任务指向它等待的任务以及其存活普通拥有工作（后者以 `completing` 持有它）。等待自身或等待持有它的拥有者会闭合最短的这种环；后台任务可以等待其对话的拥有者，因为它不持有该对话。检查从 `on` 中的任务沿两种边前进，每个任务访问一次，拒绝会命名该环。只有持久等待是边：只保存在内存中的等待（例如 `runtime.waitForTask()` 或嵌套调用的）不被检查。带中止标记的任务只等待其拥有工作，因此其 `on` 不是边。使用 `failFast` 时，`on` 中第一个持有或以非 `completed` 结果结束的任务在调度器下一次协调提交中为 `on` 中其他每个存活任务设置中止标记。等待任务自身不被标记：它在 `on` 全部终端后恢复，并用 `runtime.outcomes()` 读取其结果。任务可以在等待前创建子任务并继续运行阶段，也可以按顺序等待其子任务的任意子集。

**中止顺序自底向上。** 任务的中止调用只在其普通拥有工作不再存活后开始，因此中止处理器看到其下最终结果。等待任务上的中止标记让它按同一规则提前离开等待进入中止处理器；其 `on` 中它不拥有的任务不被等待。顺序按已提交记录判断：子任务在其终端提交后运行的代码不受顺序约束。中止处理器不得返回 `waiting`，也不能创建拥有的子任务，因为其任务带中止标记（第 3.3 节）：它内联补偿，或创建后台对话拥有任务（级联不触及），并用 `runtime.waitForTask()` 等待它们，后者持有其调用。

示例 `Checkout` 任务的级联，它对四个 `Payment` 子任务 `failFast` 等待：过期卡使其支付失败；三个存活支付获得中止标记并在各自中止处理器中退款；四个全部终端后，`Checkout` 恢复，通过 `outcomes()` 读取 `[aborted, failed, aborted, aborted]`，并决定自己的结果。`abortTask(Checkout)` 则标记 `Checkout`，级联标记存活支付，它们的 abort 处理器先运行，然后 `Checkout.abort` 运行并看到其最终结果。

### 5.6 睡眠、定时器与唤醒

**睡眠。** 阶段可以提交 `{ status: "sleeping", checkpoint, until?, signals? }`，或调用 `runtime.sleepUntil(until, checkpoint, context)`，后者提交只带 `until` 的睡眠。任务停止且不持调用，一旦 Harness 时钟到达 `until`（`HarnessOptions.now` 上的 epoch 毫秒），或 `signals` 之一持有未被 wake 使用的值（第 5.7 节），以先到者为准，便在 `checkpoint` 恢复。睡眠需要 `until`、非空 `signals` 或两者。`sleepUntil()` 在睡眠存储时解析，而非时间到达时；阶段紧随其后返回。`until` 必须是有限数，`0` 或更大；中止处理器不能睡眠。睡眠不添加等待边。中止标记结束它：中止处理器在任务拥有工作排空后运行，不等待其信号或 `until`。Open 让睡眠任务继续睡眠，其截止时间跨任意次重新打开存活。读取睡眠任务 `until` 的代码要处理其缺失。

阶段内没有 sleep：阶段在崩溃或关闭后从顶部重跑，因此内存等待会持有调用，而阶段内计算的截止时间会在每次重跑时移动。等待后的工作属于下一阶段，所需内容放在检查点中：

```ts
work: async (task, runtime, context) => {
  const a = await stepA();
  await runtime.sleepUntil(runtime.now() + 10 * 60_000, { phase: "afterSleep", a }, context);
},
afterSleep: async (task, runtime, context) => {
  const b = await stepB(task.state.checkpoint.a);
  await runtime.commit(() => ({ status: "running", checkpoint: { phase: "next", b } }), context);
},
```

睡眠前的工作不是恰好一次：在睡眠存储前崩溃会重跑它（第 5.2 节）。在其 `until` 之前，睡眠只被其 `signals` 之一的值、中止，以及对于挂起在其门处的工具调用的 registry 变更或 open 唤醒（第 7.2 节）。在其时间到达前运行的阶段（如在内置重试或轮询提前唤醒后）以相同检查点再次睡眠（第 8.3 节）。

**唤醒。** 将挂起任务改为 `running` 的预留提交写入其 `wake`（第 5.1 节）：

- 睡眠的列出键持有未被任何 wake 使用的值时，按 `signals` 顺序为第一个此类键获得 `signal`，且该键在同一提交中被标记为已消费（第 5.7 节）。其他键保持开放：之后投递给它们的值保留给之后的睡眠；
- 否则，时钟已到达其 `until` 的睡眠在列出信号时获得 `expired`，同一提交将每个不持有值的列出键标记过期，因此之后对其投递返回 `closed`；没有信号时获得 `time`；
- 等待获得 `tasks`：使用 `any` 时为预留时 `on` 中的终端任务，否则为 `on` 中全部任务。

中止调用不获得 wake。Open 和 close 时的协调以及交接将任务写回 `pending`，带其检查点和 `wake`，下一次预留保留它，因此崩溃或关闭后重跑的阶段读到相同 wake。Wake 保持到任务提交不同检查点、挂起或结束。它是普通 JSON 且很小：对信号它命名键，被唤醒的代码用 `readSignal()` 读取值。

**定时器。** Session 和 Harness 的每个定时器都通过 `HarnessOptions.setTimer`（默认 `setTimeout`）设置。后台定时器只释放内存：文档逐出（第 4 节）和保留的上下文（第 5.1 节）。宿主可以返回 `undefined` 拒绝一个；该内存随后在之后的提交和任务变更时释放。默认在 Cloudflare Workers 中拒绝它们，因为待定定时器即使 `nodejs_compat` 给了 `unref()` 也会阻止 Durable Object 休眠或被驱逐，在定时器无法 unreference 的地方也如此。前台定时器调节或恢复工作：通过 `TaskRuntime.setTimer()` 节流的进度提交、延迟提交的截止时间（第 4.1 节），以及在没有 `onWake` 时调度运行期间最早睡眠的定时器。该定时器保持 Node.js 进程存活，因为睡眠任务是待做的工作。定时器不应提前触发，可以延迟触发；每个调用方在触发时再次检查时钟。默认将超出 `setTimeout` 支持范围的延迟分步等待。对前台定时器抛出或拒绝的宿主改用 `setTimeout` 设置它，并报告首次失败。

**唤醒状态。** `Harness.wake()` 从内存说明（调度暂停时也如此）Session 下一次何时需要运行进程：

- `active`：某任务现在可运行或正在运行：未阻塞的待处理任务、运行中的调用、`on` 已结算的等待任务（`any` 时其中一个任务已终端）、可唤醒的睡眠（到期，或列出键持有未被任何 wake 使用的值），或拥有工作已排空的带中止标记任务；调度了或正在进行协调过程（第 5.5 节，例如 open 的恢复）时也是，因为它可能最终化持有结果并标记级联。宿主在它设置时保持一个恢复唤醒，因此崩溃截断的工作会恢复。
- `at`：尚未到期睡眠的最早 `until`。

阻塞任务（第 5.4 节）、`completing` 任务、对存活任务的等待以及没有 `until` 等待信号的睡眠两者都不计；它们等待的工作计。因此存活工作全部挂起的 Session 不活跃，尽管空闲等待仍包含该工作：宿主根据 `wake()` 决定其进程是否必须保持运行。使用 `HarnessOptions.onWake` 时，Harness 不为睡眠设置定时器。它在 open 后以及值变化时在从不被变更线等待的微任务中以 `wake()` 调用 `onWake`；抛出会被报告。宿主设置自己的唤醒，并在其触发时调用 `resume()`，这使到期睡眠可运行。进程可被驱逐的宿主（例如只有一个警报的 Durable Object）在 `at` 设置警报，若 `active` 则取 `at` 与 `now + heartbeat` 中较早者，两者都未设置时删除。`onWake` 在改变值的提交被采纳后运行（第 4 节），因此可能使空闲 Session 活跃的宿主调用先设置恢复唤醒：`submit()`、`signal()`、`compact()`、`abortTask()`、`Conversation.abort()`、registry 变更以及 open 后的 `resume()`。空闲时进程退出的宿主只在将其下一个 `at` 交给比它更长寿的东西后退出，因为 `onWake` 在提交后运行且不被 await；对进程已消失的 Session 发信号，先启动它并打开 Harness。提前唤醒无害；缺少唤醒使工作搁浅。警报写入失败会重置对象，对象下次启动时再次设置。打开也可能失败，例如在协调中：除非已设置较早的唤醒，宿主在 `Harness.open` 前设置后备唤醒，因此启动抛出的对象会再次启动。

### 5.7 信号

信号是从外部投递给存活任务的有类型 JSON 值，位于命名一次等待的键下：webhook 的结果、人的回答、提交记录的结算。工作通过在其键上睡眠等待它（第 5.6 节），同时不持有调用。

```ts
function defineSignal<S extends object>(definition: {
  /** Unique like a task or document kind; non-empty, without "/". */
  readonly name: string;
  /** A positive integer. */
  readonly version: number;
  /** A pi-schema schema of a JSON value; the value type is `Static<S>`. */
  readonly schema: S;
  /** A value stored by an older version, to the current shape. */
  readonly migrate?: (value: JsonValue, fromVersion: number) => Static<S>;
}): SignalToken<Static<S>>;

interface SignalToken<T> {
  readonly name: string;
  readonly version: number;
  /** The key of one wait; throws for an empty key. */
  key(key: string): SignalKey<T>;
}

/** JSON: the token's name and the wait's key. `T` is a phantom type. */
type SignalKey<T> = { readonly signal: string; readonly key: string; readonly "~value"?: T };

/** A key's state: the value delivered under it, or expired because its sleep's deadline came first. */
type SignalState<T> = { readonly kind: "value"; readonly value: T } | { readonly kind: "expired" };

type SignalResult = "delivered" | "duplicate" | "invalid" | "closed" | "not_found";

/** Built in, named `pi.submission-settled`: what `Submission.wait()` resolves to, delivered to `notify`. */
declare const SubmissionSettled: SignalToken<SettledSubmissionRecord>;
```

`defineSignal()` 对含 `/` 的名称、非正整数版本以及接受非 JSON 值的 schema（pi-schema 的 `bigint()`、`bytes()`）抛出。

**投递。** `tx.signal(taskId, token, key, value)` 读取任务记录，并按顺序返回：

1. 无任务时 `not_found`；终端、`completing` 或带中止标记的任务时 `closed`；
2. 空键、非 JSON 值或不匹配 token schema 的值时 `invalid`；
3. 键持有值（无论已消费与否）时 `duplicate`；已过期时 `closed`；
4. 任务在此键上睡眠且其 `until` 已过时 `closed`；同一提交将键标记过期；
5. 否则 `delivered`：它存储带 token 版本的值。

任务不必已在该键上睡眠：运行时投递、或睡眠在其他键上时投递的值被保留，之后在该键上睡眠会立即唤醒。`delivered` 意味着持久接纳，不是已消费：任务可能不等待该键就结束。与 `admit(tx)` 相同，`tx.signal()` 位于提交首次表写入之前，之后抛出 `ReadAfterWrite`，其结果在提交存储前是临时的。`Harness.signal()` 在它自己的提交中运行它（第 2.2 节）。两者都不检查调用者。

**存储。** 键的状态位于任务的 memo（第 5.2 节）中，前缀 `pi.signal.<signal name>/<key>`：`{ version, value }`（一旦 wake 使用过则带 `consumed: true`），或 `{ expired: true }`。信号名称不含 `/`，因此名称不冲突；`pi.` memo 前缀属于 pi core（第 12 节，"预留的 `pi.` 名称"）。Memo 具有信号所需的生命周期：跨检查点、协调、交接和迁移保留，随终端或 `completing` 状态丢弃。在一个事务内，对任务记录的每次写入（投递、consumed 和 expired 标记、状态变更）保留该记录事务最新候选的 memo，因此没有写入会擦除另一个；终端或 `completing` 替换照旧丢弃它们。

**读取。** `TaskRuntime`、`HookApi` 和 `ToolExecutionApi` 的 `readSignal(token, key, context)` 在提问任务中返回键的已提交状态，尚无内容时返回 `undefined`；它从不等待。旧版本存储的值用 `migrate` 迁移并对照 schema 检查；缺失或抛出的 `migrate`、无效结果或比 token 更新的存储版本会抛出，该代码的任何抛出落在何处：任务阶段故障，`execute()` 以 `tool_error` 结果结束，`beforeTool` 钩子阻止调用。值保持可读直到任务结束。

**每键一次等待。** 在键上唤醒任务的预留将其标记为已消费，在已消费或过期键上的睡眠拒绝（对任务提交抛出；对工具或门，调用以 `invalid_park` 结束，第 7.3 节）。否则再次睡眠在唤醒它的键上的阶段会立即唤醒，永远，重启限制也无法阻止。提前投递（在任何 wake 使用前）的值不是已消费：睡眠立即唤醒。同种信号的第二次等待使用新键（`ci-1`、`ci-2`）；首次投递的重试得到 `duplicate`。

**大小。** 每个任务的值和键都无界。大内容不进入任务记录（值、检查点、wake）：调度器在内存中镜像存活记录并在每次写入时重写它们。大载荷先放入发送者写入的文档，或留在原处，信号携带引用。

**提交记录。** 带 `notify: { taskId, key }` 的提交记录在结算它的提交中，将 `SubmissionSettled` 连同其已结算记录投递给该任务、该键。该投递是该提交的组装工作，如同 `tx.settleSubmission()` 的解析（第 8.2 节）：它在提交的表写入之后对照事务候选记录运行，适用于提交结算的每个提交记录（通过 `settleSubmission()`、结算写入的放置，或创建时已结算的记录），并遵循 `tx.signal()` 的规则；`closed` 或 `not_found` 结果不使任何东西失败。

一个询问人并等待四小时的任务：

```ts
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

无论什么展示问题（inbox、卡片、聊天桥接），都保留自己的记录，以任务 ID 和键为键，并用回答调用 `harness.signal()`。Durable 不存储睡眠等待内容的描述。

## 6. 提交记录与 inbox

提交记录为可等待的宿主对象提供后备。接纳是 Harness 内部的；边界用 `tx.placeSubmission()` 放置排队提交记录，运行任务用 `tx.settleSubmission()` 结算它们回答的输入。排队提交记录等待在内置 inbox 文档中，一个有序的带标签项列表：

```ts
type InboxItem =
  /** `entry` is the input's `InputEntry` (`kind` and optional `data`), present when given; `onAbort` only as `keep`. */
  | { readonly id: SubmissionId; readonly mode: "steer" | "followUp"; readonly content: UserInput; readonly entry?: InputEntry; readonly onAbort?: "keep" }
  /** `entry` is the write's `EntryDraft`, stored as plain JSON. */
  | { readonly id: SubmissionId; readonly mode: "write"; readonly entry: JsonObject };

type InboxState = { items: InboxItem[] };

/** A queued input `Conversation.abort()` withdrew, with its conversation. */
type WithdrawnInput = Exclude<InboxItem, { mode: "write" }> & { readonly conversationId: ConversationId };

/** What `Conversation.abort()` resolves with: the queued inputs it withdrew in its commit. */
type ConversationAbortResult = { readonly withdrawn: readonly WithdrawnInput[] };
```

| 字段 | 值 |
|---|---|
| kind | `pi.inbox` |
| version | `1` |
| scope/history/fork | conversation、`latest`、`initial` |
| `initial()` | `{ items: [] }` |
| checkpoint | 每当 `items` 为空时完整 base |
| view mount | `docs["pi.inbox"]` |
| created | 随每个 Harness 对话创建（第 2.2 节） |

条目按 ID 顺序。排队输入存储其内容以及其条目的 kind 和 data；其条目在放置时获得 Harness 时钟时间戳。

输入被放置为一个条目，其 `model` 是其 `content` 的用户消息：`pi.user` 条目，或使用 `entry: { kind, data }` 时为携带该数据的该 kind 条目。只从 `entry` 取 `kind` 和 `data`；接纳拒绝非非空字符串的 kind；`pi.` kind 按惯例预留给 pi core（第 12 节，"预留的 `pi.` 名称"）。Harness 中没有任何东西按 kind 读取输入条目；上下文、压缩和运行记账按 `model` 和提交记录进行。

只写 `kind` 和 `data`，没有 `model`、`head` 或 `edits`（存在即计数，即使为空）的写入是仅显示写入：它不改变模型上下文，因此接纳将其追加并在同一提交中结算为 `done`，无论忙碌或空闲，排在仍在排队的更早提交之前。在工具调用与其结果之间它不改变任何内容，因为结果按消息排序。唯一例外是排队的 reset：若在其之前追加，条目会落在 reset 开始的上下文之外，因此仅显示写入排在排队 reset 之后，并在同一边界处放在其后。排队提交属于其对话，因此 fork 以空 inbox 开始。

运行控制位于内置活跃文档 `pi.live`（第 8 节）。其可选 `run` 值命名当前负责运行的任务及其已放置的输入提交 ID。`run !== undefined` 定义 `busy`；对空闲文档的 get-or-create 不是。该值在生成、工具以及工具之间移交工作时保留：`taskId` 命名结算输入的生成，包括其工具轮次运行时，然后是下一生成。工具任务从不拥有运行；当前轮次的工具任务列在 `pi.live.tools` 中。ID 列表是可变状态，因为边界会把已放置的引导输入加入活跃运行；每条终端路径恰好结算列出的输入。在选择了 `afterRun` 钩子（第 8.3 节）时已回答的运行在回答处将其输入结算为 `done`，并保持 `run`（ID 列表为空且设置 `run.afterRun`）直到钩子请求的任务变为终端：对话保持忙碌，且 `Submission.wait()` 已解析。

接纳与终端转换：

| 动作 | 提交状态 | 其他写入 |
|---|---|---|
| 输入，空闲且 inbox 为空 | `placed`，带用户条目 | 创建 run 和 generation |
| continue，空闲 | `placed`，无条目 | 放置排队项（最终边界）；用它们及 continue 自身创建 run 和 generation |
| continue，忙碌 | 无 | 以 `ConversationBusy` 拒绝 |
| 带 `whenIdle: "reject"` 的输入，空闲 | 无 | 以 `ConversationIdle` 拒绝 |
| 仅显示写入，无排队 reset | `done`，带条目 | 追加条目；无 run |
| 写入，空闲且 inbox 为空 | `done`，带条目 | 追加条目；无 run |
| 输入或其他写入，忙碌或 inbox 非空 | `queued` | 追加 inbox 项 |
| 边界放置用户项 | `placed`，带条目 | 将 ID 加入当前或后继 run |
| 边界放置写入 | `done`，带条目 | 追加条目 |
| 运行回答 | 输入或 continue `done`，带所需回答条目 | 移除 `run`，或交给后继；选择了 `afterRun` 钩子时保持 `run` 直到它们请求的任务变为终端 |
| 运行带 `onYield` 任务回答 | 保持 `placed` 直到它们变为终端，然后如上或继续 | 保持 `run` 及 `run.yield`（第 8.3 节） |
| 运行失败或其任务被中止 | 输入 `unanswered`，带原因；当它以 `yield` 结束时为 `done` 并带回答 | 移除 `run`；inbox 按下方 `afterFailedRun` 处理 |
| 工具轮次达到 `maxTurns` | 输入 `unanswered`，原因 `turn_limit` | 同失败运行 |
| 撤回排队项 | `unanswered`，原因 `aborted` | 移除 inbox 项 |
| 过期 head 写入 | `unanswered`，原因 `stale` | 移除 inbox 项 |

`requestId` 在写入前于一个对话内去重；为另一提交类型复用一个会拒绝。忙碌输入带 `whenBusy: "reject"` 不写记录并报告 `ConversationBusy`。空闲输入带 `whenIdle: "reject"` 不写记录并报告 `ConversationIdle`，即使 inbox 持有排队项也如此，因此该输入绝不自行启动运行：带 `whenBusy: "steer"` 时它引导当前运行或被拒绝，除下文所述。空闲意味着 `run === undefined`，即上文 `busy` 的反面。已回答并等待其 after-run 任务的运行是忙碌的，因此此类输入在那里排队；在该运行结束时它启动下一个运行，如同最终回答后排队的每个项那样。空闲输入在 `whenBusy` 为 `steer` 时以模式 `steer` 排队，否则以 `followUp` 排队。

`Conversation.admit(tx, draft)` 在调用方的提交内而非自身提交内运行相同接纳，并返回提交 ID；任务或工具通过 `ConversationHandle.admit(tx, draft)` 在自己的提交中这样做。Harness 提供时钟、队列模式、`pi.durable.submit` span（与 `submit(draft, context)` 相同的父级、链接和 trace carrier），以及已启动运行所需的进度请求。接纳的写入（包括启动的运行）与调用方的其他写入一起存储在该提交中，或完全不存：宿主可以在一个提交中检查自己的文档和 `pi.live`、接纳并记录提交。拒绝在任何写入前抛出。接纳必须位于提交首次表写入（包括另一次接纳）之前：否则在所有路径上都抛出 `ReadAfterWrite`，即使它不读取任何表（无请求 ID 或 trace 的忙碌输入）。它在任务或工具提交内追加的条目像提交自身的追加一样携带该任务的 `byTaskId`。Span 只覆盖接纳：它在调用方提交存储前结束，其 `result` 是临时的（回调稍后抛出或存储失败不会留下提交记录），提交的事件（`pi.durable.entry`、`pi.durable.submission`）进入调用方的提交上下文。不是草案的第一参数被当作事务；来自另一 Session 的抛出。

Continue 在上下文原样时启动运行，不带用户消息，例如在没有回答结束的运行之后。它只在对话空闲时被接纳，从不排队：运行能否继续取决于当前运行如何结束，因此忙碌对话在任何写入前以 `ConversationBusy` 拒绝它。其记录为 `placed` 且无条目；空闲对话的排队项先由同一提交中的最终边界放置，其选中的用户项加入运行，排在 continue 之前。上下文是否有内容可回答在运行的生成准备时检查（第 8.3 节），而非接纳时：不以用户消息或工具结果结尾的上下文（系统消息除外）会无请求地结束运行，`unanswered` 原因 `nothing_to_answer`。在其输出限制处（`length`）截断的回答仍是回答，因此文本回答不继续；带工具调用的回答会继续，因为其调用从未运行，上下文以其合成的 `missing_result` 错误结果结尾（第 2.1 节）。宿主在对话空闲且设置了 `pi.live.runFailure` 时提供 continue（第 8.2 节）；过期的失败（其提交中启动的更晚运行保留了它）结算为 `nothing_to_answer`。每次 continue 以其自身的轮次预算启动运行。

`settings.afterFailedRun` 决定以 `model_error`、`no_model`、`interrupted`、`restart_limit`、`nothing_to_answer` 或 `turn_limit` 失败的运行在结算自身输入的提交中对排在其后的输入做什么：`keep`（默认）让它们保持排队；`continue` 应用最终边界，因此下一个运行带它们启动，如回答后一样；`withdraw` 将它们结算为 `unanswered`，原因 `run_failed`，保留排队写入。任务被中止、故障或孤立的运行保留其 inbox。使用 `continue` 时，持续存在的原因（如缺少模型）也会使下一个运行失败，因此队列每个输入排空一次失败运行。

inbox 非空的空闲对话（例如失败运行后）将每个新输入和每个非仅显示写入排在等待项之后，并在同一提交中运行最终边界。仅显示写入不伴随边界地追加，因此聊天消息从不重启失败的工作。顺序保持：失败前排队的后续消息在新输入之前选中。

`Submission` 等待直到 `done` 或 `unanswered`；abort 只撤回仍排队的提交，对已放置输入报告 `already_placed`，对任何终端提交报告 `settled`。对话中止撤回排队的 steer/follow-up 提交，但保留写入供之后放置，并保留以 `onAbort: "keep"` 提交的输入：它们保持排队，如同 `afterFailedRun: "keep"` 下的失败运行后，因此下一个输入或排队写入放置它们，其运行回答它们。它用于发送者无法收回的输入，例如另一智能体的消息，人的 Stop 不得丢弃它。`Submission.abort()` 也撤回保留的输入：它是显式撤回，必须清空队列的宿主用它撤回保留输入。运行失败只遵循 `afterFailedRun`。

边界选择按项 ID 确定性进行，使用设置中的 `steeringMode` 和 `followUpMode`（第 2.2 节），在每个边界于 Session 变更线上读取：`one-at-a-time` 选择该模式的第一个项，`all` 选择该模式的每个项。

| 边界 | 写入 | steer | follow-up |
|---|---|---|---|
| `postTools` | 全部 | 按模式取第一个/全部 | 无 |
| `final` | 全部 | 按模式取第一个/全部 | 按模式取第一个/全部 |

边界先按 ID 顺序放置选定的写入，然后按 ID 顺序放置选定的用户项。因此排在 reset 或压缩摘要之前的用户项落在其后，并在新上下文中运行。排队用户项从不因 head 而过期。

head 写入（排队的或立即放置的）若其目标早于活跃范围起点（最新 head 标记的 `head`），则过期：放置它会带回该 head 截断的历史。同一边界中更早放置的 head 计入：排队 reset 之后，以更旧条目为目标的排队摘要过期。`head: "self"` 写入从不过期。

压缩摘要是 head 写入（第 8.7 节），因此仅此规则就按截断位置排列压缩：在活跃范围起点之前截断的摘要过期，在其处或之后截断的摘要被放置，无论何时选中。示例：后台压缩 B 在尾部 100 选中并在 70 截断。它摘要期间，阻塞压缩 A 在 150 截断并追加其摘要。B 的摘要随后结算为 `stale`，因为 70 早于 150。若 A 在 60 截断，B 会被放在其后：B 在选中时摘要了上下文，即当时最新摘要加 70 之前的条目，覆盖 A 摘要覆盖的一切。只要唯一的 head 是压缩摘要和 reset（它们使更旧截断过期），这成立；在压缩摘要期间放置的应用编辑会丢失，应用 head 也可能被撤销（第 12 节）。

选择 `head: "self"` 写入（reset）的 `postTools` 边界行为如 `final`：它也选择 follow-up，当前运行以输入 `unanswered`、原因 `reset` 结束，因为其上下文在回答前被截断。在 `final` 边界放置的 reset 跟在回答之后，因此输入已经是 `done`。

在普通 `postTools`，即使没有排队触发器，生成也继续；选中的 steer ID 加入该继续。交接工具轮次（第 8.5 节）先追加其 reset，然后应用此普通 `postTools` 边界，因此排队写入和选中的 steer 落在新上下文中，follow-up 等待运行的最终边界。终止工具轮次改用最终行为。在 `final`，当前运行的已放置输入提交先结算，除非 `onYield` 继续保持它们开放（下文）；选中的用户 ID 以这些 ID 为新运行输入启动一个后继生成。写入本身从不触发生成。没有用户触发器的最终边界让对话空闲，`onYield` 继续（第 8.3 节）除外，它仅在边界未选择任何用户项和 reset 时应用。

只有成功的运行结束才应用最终边界：回答或 `terminate`。选择了 `afterRun` 钩子时，它在运行于 after-run 任务之后结束时应用，而非回答时，因此在回答前排队的项是否紧随回答落地取决于对话的扩展选择。其间排队的项也等待，steer 包括在内：运行中没有下一个模型请求供它们加入。after-run 阶段被截断 `settings.restartLimit` 次的运行无此边界结束，如同失败运行。失败、运行任务的中止处理器、故障和孤立将运行输入结算为 `unanswered`，除非运行已经回答：在等待 after-run 任务时其输入为 `done`，在其 `onYield` 任务运行（`yield`）时保持 `placed`，中止、故障、孤立或重启限制将它们以该回答结算为 `done`。这些路径不触碰 inbox（`Conversation.abort()` 单独撤回排队用户项）；排队项在 `pi.inbox` 中保持可见，直到下一个输入或排队写入运行边界，或它们被撤回。

选中和过期项按位置移除，同时保留项的顺序得以维持。Chord 的 Astra 操作生成器必须表达分散移除而不携带保留值；不得用 ID 替代位置性 inbox 语义。

## 7. 扩展、钩子、工具与系统提示词

### 7.1 扩展、registry 与 agent 解析

扩展代码通过一个由应用程序拥有的扩展 registry 到达 Harness。扩展是工具、提示词 section、钩子、工具和 section 包装器以及任务定义的命名包。Registry 是进程本地的，可以比 Harness 更长寿，且不持久化；持久状态留在对话、条目、任务和文档中。对话在其 `pi.agent` 文档中按名称选择扩展（第 2.2 节）。

```ts
type DocumentReader = Pick<Session, "snapshot" | "snapshotAsOf">;

type PromptInput<Tool extends ToolRegistration = ToolRegistration> = {
  readonly conversationId: ConversationId;
  /** The request's resolution; `agent.tools` are the tools offered in this request. */
  readonly agent: Agent<Tool>;
  /** Built by `HarnessOptions.env` for this preparation (section 2.2). */
  readonly env: ExecutionEnv | undefined;
  /** Sections already in effect after replaying the active transcript. */
  readonly shown: Readonly<Record<string, string>>;
  /** Committed document reads. */
  readonly read: DocumentReader;
};

type PromptSection<Tool extends ToolRegistration = ToolRegistration> = {
  /** Unique in its extension, never empty; a tagged section's key is its tag, an untagged one's any text. */
  readonly key: string;
  render(input: PromptInput<Tool>, context: Context): string | undefined | Promise<string | undefined>;
  /** Default true: wrap the text as `<key>\n...\n</key>`. */
  readonly tag?: boolean;
};

/** Built by `hook()`; matches tasks by name. */
type HookRegistration = { readonly task: string; readonly handlers: object };

/** Built by `wrapTool()` and `wrapSection()`; targets a tool name or a section key. */
type Wrap<Tool extends ToolRegistration = ToolRegistration> =
  | { readonly kind: "tool"; readonly tool: string; wrap(tool: Tool): Tool }
  | { readonly kind: "section"; readonly section: string; wrap(section: PromptSection<Tool>): PromptSection<Tool> };

interface Extension<Tool extends ToolRegistration = ToolRegistration> {
  readonly name: string;
  readonly tools?: readonly Tool[];
  readonly sections?: readonly PromptSection<Tool>[];
  readonly hooks?: readonly HookRegistration[];
  /** Apply where this extension is selected, in order. */
  readonly wraps?: readonly Wrap<Tool>[];
  /** Resolved by name for every task, whichever conversations select this extension. */
  readonly tasks?: readonly AnyTask[];
}

function defineExtension<Tool extends ToolRegistration = ToolRegistration>(extension: Extension<Tool>): Extension<Tool>;
function section<Tool extends ToolRegistration = ToolRegistration>(
  key: string,
  render: PromptSection<Tool>["render"],
  options?: { readonly tag?: boolean },
): PromptSection<Tool>;
function hook<K extends AnyTask>(task: K, handlers: Partial<HooksOf<K>>): HookRegistration;
function wrapTool<Tool extends ToolRegistration>(tool: Tool, wrapper: (tool: Tool) => Tool): Wrap<Tool>;
function wrapSection<Tool extends ToolRegistration = ToolRegistration>(
  key: string,
  wrapper: (section: PromptSection<Tool>) => PromptSection<Tool>,
): Wrap<Tool>;

interface RegistryReader<Tool extends ToolRegistration = ToolRegistration> {
  /** Immutable view of the whole current registry. */
  snapshot(): RegistrySnapshot<Tool>;
  /** Called synchronously after every publication; wakes the scheduler to reconsider blocked tasks. */
  subscribe(listener: () => void): () => void;
}

interface RegistrySnapshot<Tool extends ToolRegistration = ToolRegistration> {
  installed(): readonly Extension<Tool>[];
  extension(name: string): Extension<Tool> | undefined;
  /** Every installed tool with its extension, in install order. Names may repeat across extensions. */
  tools(): readonly { readonly extension: Extension<Tool>; readonly tool: Tool }[];
  sections(): readonly { readonly extension: Extension<Tool>; readonly section: PromptSection<Tool> }[];
  /** Built-in and installed task definitions. */
  tasks(): readonly AnyTask[];
  task(name: string): AnyTask | undefined;
}

interface Registry<Tool extends ToolRegistration = ToolRegistration> extends RegistryReader<Tool> {
  /** Installs `extension`, or replaces the installed extension with its name in place. Publishes at once. */
  install(extension: Extension<Tool>): void;
  /** Removes the installed extension with `extension.name`, whichever object it is. A later install appends. */
  uninstall(extension: Extension): void;
}

function createRegistry<Tool extends ToolRegistration = ToolRegistration>(): Registry<Tool>;
```

`Tool` 参数让应用程序可以给其工具附加元数据（例如提示词片段），并在其 section 渲染器中类型化读取。Harness 只依赖 `ToolRegistration`；它自己的接口（例如 `runtime.agent()`）使用默认值。元数据字段必须是可选的：registry 不检查它们，且可以安装默认类型化的扩展。从工具派生的 pi-ai 声明只保留 pi-ai `Tool` 字段（`toToolDeclaration`），因此应用元数据从不进入对话记录。

```ts
type CodingAgentTool = ToolRegistration & { readonly promptSnippet?: string };
// The renderer sees CodingAgentTool: no cast needed to read promptSnippet.
export const ToolList = defineExtension<CodingAgentTool>({
  name: "tool-list",
  sections: [section("tools", ({ agent }) => agent.tools.map((tool) => `- ${tool.name}: ${tool.promptSnippet ?? tool.description}`).join("\n") || undefined)],
});
const registry = createRegistry<CodingAgentTool>();
```

规则：

- 第 8 节的内置任务始终存在，不是扩展：`tasks()` 包含它们，没有任何东西卸载或替换它们。任何扩展都针对它们注册钩子。
- 工具名称和 section key 在一个扩展内唯一；跨扩展可以重复。section key 从不为空；带标签 section 的 key 匹配 `^[a-z][a-z0-9_-]*$`（它成为标签），无标签 section 的（`tag: false`）可以是任意文本，例如文件路径。key `instructions` 保留给 agent 的 instructions（下文）。
- 任务名称在内置任务和每个已安装扩展中唯一。`install()` 按替换后的 registry 校验，包括上述规则，无效时不发布任何内容并抛出。`defineExtension()` 和 `section()` 不做任何检查。
- 发布是同步的，不调用任何扩展回调，并通知订阅者。没有批次：扩展是重载单位，再次安装它在一次发布中在其安装位置替换其工具、section、钩子、包装器和任务。
- 扩展、工具和任务定义不可变，包装器是纯函数：包装器返回新对象，从不修改其输入。
- 作为选择或包装器目标传入的扩展或工具对象代表其名称：持有旧 `Skills` 对象的 `settings.extensions` 解析为已安装的 `skills` 扩展。

快照是普通不可变值；没有任何东西被释放。调度器每次调用阶段处理器时取一个快照，并通过运行时传递；处理器和钩子读取该快照，绝不自行获取。在每个普通阶段边界，调度器取新快照，任务定义按第 5.4 节交接。不同阶段可能观察到不同 registry 状态；没有任何要求规定一次运行在其生成和工具任务中必须看到单一 registry 状态。

```ts
export const ContextFiles = defineExtension({ name: "context-files", sections: [section("agents-md", renderAgentsMd)] });
export const Skills = defineExtension({ name: "skills", sections: [section("skills", renderSkills)] });
export const Coding = defineExtension({
  name: "coding",
  sections: [
    section("preamble", () => "You are an expert coding assistant.", { tag: false }),
    // The environment the host built for this conversation, in the conversation's directory.
    section("cwd", (input) => input.env && `Working directory: ${input.env.cwd}`),
  ],
});
export const Permissions = defineExtension({
  name: "permissions",
  hooks: [hook(ToolTask, { beforeTool: async (call) => (isDangerous(call) ? { block: "Needs approval" } : undefined) })],
});
// A role and a review loop, for conversations that select it.
export const Reviewer = defineExtension({
  name: "reviewer",
  sections: [section("role", () => "You review diffs. Report problems as a list. Never edit files.")],
  hooks: [hook(GenerationTask, { onYield: requestSecondPass })],
});

const registry = createRegistry();
for (const extension of [CodingTools, Coding, ContextFiles, Skills, Permissions, Reviewer]) registry.install(extension);
const harness = await Harness.open(storage, {
  models,
  registry,
  // Reviewer is installed but not selected by default: only conversations that select it get its role and hooks.
  settings: { extensions: [CodingTools, Coding, ContextFiles, Skills, Permissions] },
  env: ({ cwd }) => localEnv(cwd ?? process.cwd()), // cached NodeExecutionEnv per directory
}, context);
// The conversation remembers its model and directory; a restart elsewhere keeps both.
const root = await harness.root(context, { agent: { model: sonnet, cwd: process.cwd() } });
```

Registry 不跟踪哪些运行中工作仍在使用被替换或卸载的扩展。已启动的工作继续使用它取得的代码，因此在 `uninstall()` 后立即释放资源的扩展可能使仍在运行的调用以普通错误结果失败。需要优雅处置的扩展自行管理其资源生命周期，例如通过引用计数。

**解析。** 对话的 `Agent` 从其存储的 `pi.agent`（缺失：每个字段未设置）、registry 快照和已解析设置解析：

```text
extensions  base = settings.extensions ?? every installed extension; in that order
            array: exactly these, in array order; { add, remove }: base, then add appended, minus remove
            duplicates keep their first position; names not installed are skipped
tools       the selected extensions' tools in extension order; a later same-name tool replaces an earlier one in place
            then every selected extension's tool wrappers, in extension order, then in each extension's order
            then the `tools` filter, which yields the enabled tools: an array keeps exactly these names in its order,
            a repeated name at its first position; { remove } drops these names
            `tools`: the enabled tools whose `callers` include "model" (default both), through the `modelTools`
            filter, the same way; `callable`: the enabled tools whose `callers` include "tools"
sections    the selected extensions' sections, same-key replacement in place, then their section wrappers,
            then `instructions` when set
hooks       the selected extensions' hooks for the task's name, in extension order
model       stored, else none: the request fails no_model
thinking    stored, else "off"
cwd         stored, else undefined
compaction  stored, else undefined; readers resolve the policy from it and the settings (section 8.7)
```

抛出或返回不同名称工具或 section 的包装器在该次解析中丢弃其目标：工具不被提供，对其调用产生 `tool_unavailable`；失败通过 `onReport` 报告。找不到目标的包装器什么都不做，因此下文 `Timing` 可以在没有 `bash` 时被选中。设置 `instructions` 时，`Agent.sections` 以渲染该文本的带标签 section `instructions` 结尾；包装器不适用于它。

较后扩展的同名工具会为同时选择两者的对话覆盖较早扩展的工具，包装器适用于胜出的工具：

```ts
export const Timing = defineExtension({
  name: "timing",
  wraps: [wrapTool(bashTool, (tool) => ({
    ...tool,
    execute: async (args, api, context) => {
      const start = Date.now();
      try {
        return await tool.execute(args, api, context);
      } finally {
        metrics.record("bash", Date.now() - start);
      }
    },
  }))],
});
// A bash inside a Python virtualenv for one conversation: it replaces CodingTools' bash in place,
// and Timing, if selected, wraps it.
export const Venv = defineExtension({
  name: "venv",
  tools: [createBashTool({ commandPrefix: "source .venv/bin/activate" })],
});
registry.install(Venv); // installed, but not in the default selection
await conversation.configure({ extensions: { add: [Venv] } }, context);
```

**谁解析什么，以及何时。** 每个读者每次决策解析一次：

| 读者 | 解析内容 | 时机 |
|---|---|---|
| 生成 `prepare` | agent（工具、section、模型、思考级别）、stream 选项、该对话和模型的压缩阈值 | 每次请求一次；模型、stream 选项和提供的工具固定在请求检查点中（第 8.3 节） |
| 每个任务阶段 | 钩子的扩展选择；`runtime.agent()` | 每个阶段处理器至多一次，在其首次钩子分派或 `agent()` 调用时，从该阶段快照和已提交 `pi.agent`，在 Session 变更线外，带调用上下文；阶段剩余部分固定 |
| 工具任务 | 被接受调用的实现 | 在 `call` 和 `execute`：名称位于阶段 agent 的 `tools` 中，即工具过滤后的当前选择；无此工具（例如准备后移除的，或标记 `unoffered` 的调用，第 8.3 节）：`tool_unavailable`。重新打开时的重放策略使用相同查找（第 7.3 节） |
| 生成，工具轮次开始时 | 工具执行模式 | 每轮一次（第 8.3 节） |
| 生成、压缩 | 重试策略 | 每次尝试分类时 |
| 生成，上下文溢出时 | 该对话和请求模型的压缩策略，来自该阶段 agent | 分类时 |
| 压缩 `select` | 模型、思考级别、stream 选项、该对话和模型的压缩阈值 | 一次；摘要请求在其重试中保持固定（第 8.7 节） |
| 边界和空闲接纳，在 Session 变更线上 | 队列模式 | 每个边界（第 6 节） |
| 工具任务、`prepare`、`runtime.env()` | 执行环境 | 每次调用（第 2.2 节） |

Registry 安装和设置变更不产生提交，因此视图不改变（第 9.3 节）。使用默认选择的对话在设置或已安装扩展改变时变化；其下一次准备追加系统增量（第 7.4 节）。显示已解析工具或模型的 UI 通过 `Conversation.agent()` 再次解析。

### 7.2 钩子

钩子是任务在提交决定前提出的类型化问题。钩子由任务定义声明并随扩展提供，通过 `hook(task, handlers)` 构建（第 7.1 节）。任务询问其对话所选扩展的钩子。`hook()` 按任务 token 类型化，但分派匹配任务名称，因此钩子跨任务重载存活；跨任务版本保持钩子签名兼容是任务作者的责任。钩子在变更线外按扩展顺序运行；在消费提交前崩溃可能重跑它们。中止错误始终传播。

`onRunEnd` 是例外：Harness 在结束运行的提交之后调用的观察者，带 `RunEndApi`，从不重跑也从不被 await（第 8.8 节）。本节其余部分关于任务询问的钩子。

| 钩子 | 组合 | 普通抛出 |
|---|---|---|
| `beforeRequest` | 替换链 | 报告，继续 |
| `beforeProviderRequest` | 替换链 | 报告，继续 |
| `afterResponse` | 全部观察者 | 报告，继续 |
| `onYield` | 首个结果胜出：继续或任务 | 报告，继续 |
| `beforeTool` | 参数替换链；首个 block 或 sleep 胜出 | 以错误文本阻止工具 |
| `afterTool` | 结果替换链 | 报告，继续 |
| `afterTools` | 全部运行；请求的任务按扩展顺序拼接 | 报告，继续 |
| `afterRun` | 全部观察者；请求的任务按扩展顺序拼接 | 报告，继续 |
| `onRunEnd` | 全部观察者，运行结束后不由任何任务调用（第 8.8 节） | 报告，继续 |
| `beforeCompact` | 首个决定胜出 | 报告，继续 |

钩子使用任务 memo 进行持久先写者胜出决策。没有公共语义事件通道；当前 UI 状态是文档状态。

```ts
type HookResult<T> = T | undefined | Promise<T | undefined>;

/** What a hook may use: committed reads and the asking task's memos. */
interface HookApi extends DocumentReader {
  readonly taskId: TaskId;
  readonly conversationId: ConversationId;
  /** The current `HarnessOptions.models`, read at each access. */
  readonly models: Models;
  /** As `TaskRuntime.agent()` (section 5.1): the conversation's agent as the asking task's phase resolved it. */
  agent(context: Context): Promise<Agent>;
  memo<T extends JsonValue>(name: string, context: Context): Promise<T | undefined>;
  memo<T extends JsonValue>(name: string, candidate: T, context: Context): Promise<T>;
  /** As `TaskRuntime.readSignal()` (section 5.7), in the asking task. */
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
  /** The Harness clock. */
  now(): number;
  /** As `TaskRuntime.entry()` (section 5.1). */
  entry(id: EntryId, context: Context): Promise<EntryRecord | undefined>;
  entry<D extends JsonValue>(token: Entry<D>, id: EntryId, context: Context): Promise<TypedEntry<D> | undefined>;
  /** As `TaskRuntime.entries()` (section 5.1). */
  entries(
    query: Omit<EntryQuery, "conversationId">,
    limit: number,
    cursor: Cursor | undefined,
    context: Context,
  ): Promise<Page<EntryRecord, Cursor>>;
}

interface GenerationHooks {
  /** Before every request attempt, including recovery; the result is used for that request only. */
  beforeRequest(
    request: { readonly messages: readonly Message[] },
    api: HookApi,
    context: Context,
  ): HookResult<{ readonly messages: readonly Message[] }>;
  /** After pi-ai builds the provider request body, before it is sent; replaces the body for that request only. */
  beforeProviderRequest(
    request: { readonly model: Model<Api>; readonly payload: unknown },
    api: HookApi,
    context: Context,
  ): HookResult<{ readonly payload: unknown }>;
  /** Every terminal provider message, before classification. */
  afterResponse(message: AssistantMessage, api: HookApi, context: Context): void | Promise<void>;
  /** A final answer; the first result wins: a continuation now, or tasks that decide whether it stands (section 8.3). */
  onYield(
    answer: AssistantMessage,
    api: HookApi,
    context: Context,
  ): HookResult<
    | { readonly kind: "continue"; readonly continue: UserInput }
    | { readonly kind: "tasks"; readonly tasks: readonly HookTask[] }
  >;
  /** After every tool of the round is terminal; `results` are its result entries in call order. Tasks run before the round ends. */
  afterTools(
    assistant: EntryId,
    results: readonly EntryId[],
    api: HookApi,
    context: Context,
  ): HookResult<{ readonly tasks: readonly HookTask[] }>;
  /** After a run answered: the tasks to run before it ends (section 8.3). */
  afterRun(run: RunSummary, api: HookApi, context: Context): HookResult<{ readonly tasks: readonly HookTask[] }>;
  /** Observe-only: every run's end, once, after the commit that ended it; never awaited (section 8.8). */
  onRunEnd(end: RunEnd, api: RunEndApi, context: Context): void | Promise<void>;
}

/** What an `onYield` task completes with to continue the run. */
type YieldDecision = { readonly continue?: UserInput };
/** What an `afterTools` task completes with to end the run after this round. */
type AfterToolsDecision = { readonly terminate?: true };

/** How a run ended, for `afterRun`. */
type RunSummary = {
  /** A final answer, or a tool round whose every call asked to `terminate`. */
  readonly reason: "answer" | "terminate";
  /** The run's first entry (`pi.live.run.first`, section 8.2), or the answer for a run without one. */
  readonly first: EntryId;
  /** The answer, or the terminating round's tool-calling answer. */
  readonly answer: EntryId;
  /** The run's last entry: the answer; for a `terminate` round its newest result, or the reset of its handoff. */
  readonly last: EntryId;
};

/** How a run ended, for `onRunEnd` (section 8.8). */
type RunEnd =
  /** It answered, and its inputs settled `done`: how, as for `afterRun`. */
  | (RunSummary & {
      readonly kind: "answered";
      /** The generation whose commit ended the run; unique per run end. */
      readonly taskId: TaskId;
      /** Set when the run answered and the tasks it then waited for (`onYield`, `afterRun`) did not finish. */
      readonly cut?: RunCut;
    })
  | {
      /** It ended without an answer; `reason` and `detail` are those of `pi.live.runFailure` (section 8.2). */
      readonly kind: "unanswered";
      readonly reason: RunFailureReason;
      readonly detail?: string;
      readonly taskId: TaskId;
      /** `pi.live.run.first`; absent for a run that has none. */
      readonly first?: EntryId;
      /**
       * The conversation's newest entry when the run ended: what the ending commit appended for the run included,
       * what it placed for a later run not. Absent only in a conversation without entries.
       */
      readonly last?: EntryId;
    };

/** How the after-answer tasks of a run that answered were cut short: aborted, its task faulted or orphaned, or cut off. */
type RunCut = "aborted" | "faulted" | "orphaned" | "restart_limit";

/** What an `onRunEnd` hook may use: committed reads of the run's conversation; no task runs it. */
interface RunEndApi extends DocumentReader {
  readonly conversationId: ConversationId;
  readonly models: Models;
  now(): number;
  entry(id: EntryId, context: Context): Promise<EntryRecord | undefined>;
  entry<D extends JsonValue>(token: Entry<D>, id: EntryId, context: Context): Promise<TypedEntry<D> | undefined>;
  entries(
    query: Omit<EntryQuery, "conversationId">,
    limit: number,
    cursor: Cursor | undefined,
    context: Context,
  ): Promise<Page<EntryRecord, Cursor>>;
}

/** A task a hook asks for, built by `hookTask(task, input)`, which types `input` by the task. */
type HookTask = { readonly task: AnyTask; readonly input: JsonValue };

/** What a `beforeTool` hook sleeps for. */
type GateSleep = { readonly until?: number; readonly signals?: readonly SignalKey<unknown>[] };

/** `parent` is set for a nested call (section 7.3). */
type ToolHookCall = ToolCall & { readonly parent?: { readonly taskId: TaskId; readonly callId: string } };

interface ToolHooks {
  /** Before intent; replaces the arguments, blocks the call with error text, or parks it at its gates (below). */
  beforeTool(
    call: ToolHookCall,
    api: HookApi,
    context: Context,
  ): HookResult<{ readonly arguments?: JsonObject; readonly block?: string; readonly sleep?: GateSleep }>;
  /**
   * Before the result is committed; replaces the result. Runs on every result the tool task writes, also the error
   * results the Harness writes itself (section 8.4), except past the restart limit.
   */
  afterTool(
    call: ToolHookCall,
    result: ToolExecutionResult,
    api: HookApi,
    context: Context,
  ): HookResult<ToolExecutionResult>;
}

interface CompactionHooks {
  /**
   * After range selection, before summarizing; the first decision wins. `entries` are the active entries the summary
   * replaces, the head marker first, and `messages` their model context, the summarizer's source; `firstKept` is the
   * first entry kept verbatim.
   */
  beforeCompact(
    compaction: {
      readonly reason: CompactionReason;
      readonly entries: readonly EntryRecord[];
      readonly messages: readonly Message[];
      readonly firstKept: EntryId;
      readonly instructions?: string;
    },
    api: HookApi,
    context: Context,
  ): HookResult<{ readonly kind: "decline" } | { readonly kind: "summary"; readonly summary: string }>;
}
```

`GenerationTask`、`ToolTask` 和 `CompactionTask` 是导出的内置任务 token，其 `H` 参数为这些接口。`runtime.hooks.each(name, invoke)` 以阶段已解析钩子中 `name` 下的每个处理器调用 `invoke`：即任务对话所选扩展中针对该任务名称的，按扩展顺序（第 7.1 节）。`invoke` 的普通抛出通过 `onReport` 报告，`each` 继续下一个处理器；调用一旦被发信号，错误传播。组合方式不同的任务（例如 `beforeTool` 将抛出转为 block，或首个决定后停止）在自己的 `invoke` 内处理。钩子接收任务的运行时作为其 `HookApi`；钩子 memo 和任务自身 memo 共享一个命名空间，因此钩子作者应为其 memo 名称加前缀。

钩子在变更线外运行时读取当时的已提交状态，因此崩溃重跑的钩子可能看到更多。条目从不改变，压缩从不移除它们（第 8.7 节）：由条目 ID 界定的范围（例如 `afterRun` 钩子的 `entries({ minEntryId: run.first, maxEntryId: run.last })`）在压缩前后和重跑中读取相同内容。`HookApi` 没有 `context()`：活跃对话记录在运行中途会因压缩摘要或交接 reset 落地而改变，因此询问运行做了什么钩子改为读取其历史。范围也包含其他条目，例如仅显示写入、压缩摘要和其他任务的条目；钩子按 `kind` 过滤。

选择决定对话具有哪种行为；扩展自己的文档保存该行为的状态：

```ts
const PlanModeDoc = defineDoc<{ enabled: boolean }>({
  kind: "app.plan-mode", version: 1, scope: "conversation", history: "latest", fork: "current",
  initial: () => ({ enabled: false }),
  checkpointWhen: () => false,
});
export const PlanMode = defineExtension({
  name: "plan-mode",
  hooks: [hook(ToolTask, {
    // An absent document means plan mode is off.
    beforeTool: async (call, api, context) =>
      (await api.snapshot(PlanModeDoc, api.conversationId, context))?.enabled && writes(call)
        ? { block: "Plan mode: read-only" }
        : undefined,
  })],
});
// PlanMode is in the default selection; /plan toggles this conversation's state.
await root.commit(async (tx) => {
  (await tx.doc(PlanModeDoc, root.id)).enabled = true;
}, context);
```

`afterRun` 钩子在运行结束时启动持久工作，无需工具调用，运行等待它（第 8.3 节）。这里项目测试在每次编辑了文件的运行之后运行，失败启动修复运行：

```ts
const RunTests = defineTask<{ command: string }, { phase: "run" }, string>({
  name: "app.run-tests", version: 1,
  initial: () => ({ phase: "run" }),
  phases: {
    run: async (task, runtime, context) => {
      // The app's helper over `ExecutionEnv.exec()`: { passed: boolean; output: string }. A rerun after a crash runs it again.
      const result = await runTests(await runtime.env(context), task.input.command, context);
      const handle = (await runtime.conversation(runtime.conversationId, context))!;
      await runtime.commit(async (tx) => {
        // Admitted in this commit, before its table writes; placed when the run ends, in queue order with other input.
        if (!result.passed) {
          await handle.admit(tx, { type: "input", content: `Tests failed:\n${result.output}`, whenBusy: "followUp" });
        }
        await tx.appendEntry(runtime.conversationId, { kind: "app.tests", data: { passed: result.passed } });
        return { status: "terminal", outcome: { status: "completed", result: result.output } };
      }, context);
    },
  },
  abort: async (_task, runtime, context) =>
    runtime.commit(() => ({ status: "terminal", outcome: { status: "aborted" } }), context),
});
export const TestsAfterEdits = defineExtension({
  name: "tests-after-edits",
  tasks: [RunTests],
  hooks: [hook(GenerationTask, {
    afterRun: async (run, api, context) => {
      const range = { minEntryId: run.first, maxEntryId: run.last, order: "ascending" } as const;
      const { items } = await api.entries(range, 1000, undefined, context);
      const edited = items.some((entry) => {
        const message = entry.model?.[0];
        return ToolResultEntry.is(entry) && message?.role === "toolResult" && ["edit", "write"].includes(message.toolName);
      });
      return edited ? { tasks: [hookTask(RunTests, { command: "npm test" })] } : undefined;
    },
  })],
});
```

修复运行启动另一个运行，后者再次询问 `afterRun`，使用全新轮次预算（`AgentState.maxTurns`）；扩展自行限制此类循环，例如在自身文档中使用计数器。

`afterTools` 和 `onYield` 钩子也可以返回任务，用 `hookTask()` 构建并像 `afterRun` 的任务那样检查（第 8.3 节）。`afterTools` 任务在轮次结束前运行，可以用 `{ terminate: true }`（`AfterToolsDecision`）结束运行，或在其终端提交中以 steer 回答。`onYield` 任务在运行的输入仍开放时决定回答是否成立，因此 `Submission.wait()`、`notify` 和每个调用方只看到通过它的回答，并可以用 `{ continue }`（`YieldDecision`）将智能体送回工作。`afterRun` 任务对已成立回答采取行动：它们在输入结算后运行，只启动新工作。因此评审是 `onYield` 任务；将回答投递到聊天或通知是 `afterRun` 工作。钩子从不挂起生成：其钩子位于阶段中间，重跑会重复模型请求。

**门。** 只有 `beforeTool` 挂起其任务，因为工具任务的 `call` 阶段在 intent 之前且在每次唤醒时整体重跑。链与上文相同：按扩展顺序替换参数，首个 `block` 或 `sleep` 停止它。`sleep` 将工具任务在检查点 `{ phase: "call" }` 提交为 `sleeping`，其槽位为 `sleeping`。intent 之前的每次唤醒从头再次运行整个阶段：解析、修复、校验、按扩展顺序运行每个 `beforeTool`、再次校验。等待过的钩子用 `api.readSignal()` 读取其键（值、过期或尚无内容），并通过、阻止或在新键上睡眠。仅当整轮以没有 block 或 sleep 结束时调用才执行；一旦 intent 提交，`beforeTool` 永不再运行。第 5.6 和 5.7 节的睡眠规则适用；违反规则的 sleep 通过 `afterTool` 链以 `invalid_park` 错误结果结束调用，工具任务完成，如同 block。

当前安装的门作出决定，因此挂起在门处的调用在以下情况下被唤醒（不带 `wake`）：它睡眠期间发生 registry 发布；其 sleep 在 registry 已替换的快照下提交；以及 open 后的第一次调度。当其 `until` 已过时，此类唤醒改走截止时间路径（`expired`，第 5.6 节），因此带截止时间睡眠的门只固定一次，例如放在 memo 中：

```ts
const Approval = defineSignal({ name: "approvals.decision", version: 1, schema: obj({ allow: bool() }) });
const DAY = 24 * 60 * 60 * 1000;

export const Approvals = defineExtension({
  name: "approvals",
  hooks: [hook(ToolTask, {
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
  })],
});
```

无论什么展示问题，都保留自己的记录，并用调用槽位中的任务 ID 调用 `harness.signal()`。批准绑定到它看到的参数：之后替换参数的 `beforeTool` 可能使调用以无人批准的参数运行。将参数变更排在批准之前、合并多个门的回答以及类似策略是宿主对扩展的组合。

钩子没有 `commit`：钩子回答问题，提问任务提交决定。写入其他地方的钩子执行外部效果：它与任务提交不原子，且随阶段重跑，在 intent 之前的每次唤醒和崩溃后都如此，因此通过从任务派生的键幂等，它保留的任何内容从调用结果中释放，`afterTool` 在每个结果上看到该结果（第 8.4 节）。

### 7.3 工具

```ts
type ToolControl = {
  readonly addTools?: readonly string[];
  readonly terminate?: true;
  readonly handoff?: string;
};

/** Remark about a call for the model and the UI; never part of the tool's data. */
type ToolDiagnostic = {
  readonly severity: "info" | "warn" | "error";
  readonly message: string;
  readonly code?: string;
};

/** Three channels: `output` for the model, `structuredOutput` for programs that call the tool, `details` for UIs. */
type ToolExecutionResult<TDetails extends JsonValue = JsonValue> = {
  readonly output?: ToolResultMessage["content"];
  readonly structuredOutput?: JsonValue;
  readonly isError?: boolean;
  readonly details?: TDetails;
  readonly diagnostics?: readonly ToolDiagnostic[];
  /** Spend of the execution itself, such as a model call; stored on the result and in `pi.usage.tools`. */
  readonly usage?: Usage;
  readonly control?: ToolControl;
  /** A result is no park: only parks have a `kind`. */
  readonly kind?: never;
};

/** What `execute()` returns instead of a result to park the call; it carries no result field. */
type ToolPark<C extends JsonValue = JsonValue> =
  | {
      readonly kind: "sleep";
      readonly checkpoint?: C;
      readonly until?: number;
      readonly signals?: readonly SignalKey<unknown>[];
    }
  | { readonly kind: "wait"; readonly checkpoint?: C; readonly on: readonly TaskId[]; readonly policy: JoinPolicy };

interface ConversationHandle {
  readonly id: ConversationId;
  /** Any submission, as `Conversation.submit()` takes: a task may also continue a conversation it owns. */
  submit(submission: SubmissionDraft, context: Context): Promise<Submission>;
  /**
   * Inside the invocation's commit (`runtime.commit()`, a tool's `api.commit()`), as `Conversation.admit(tx, ...)`;
   * appended entries carry the task's `byTaskId`. Rejects once the invocation is aborted or ended.
   */
  admit(tx: Tx, submission: SubmissionDraft): Promise<SubmissionId>;
  abort(context: Context): Promise<ConversationAbortResult>;
  waitForIdle(context: Context): Promise<void>;
}

interface ToolExecutionApi<TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue>
  extends DocumentObserver, DocumentReader {
  readonly taskId: TaskId;
  readonly conversationId: ConversationId;
  readonly callId: string;
  /** Why this run started after a park; undefined on a fresh call and in `cancel`. */
  readonly wake: WakeReason | undefined;
  /** What the call last parked with; undefined on a fresh call or after a park without one. */
  readonly checkpoint: C | undefined;
  /** The tool task's phase snapshot. */
  readonly registry: RegistrySnapshot;
  /** The calling conversation's agent, as the tool task's phase resolved it. */
  agent(context: Context): Promise<Agent>;
  /** `HarnessOptions.models`: the catalog, credentials, and request transforms generation uses. */
  /** The current `HarnessOptions.models`, read at each access. */
  readonly models: Models;
  /** Built by `HarnessOptions.env` for this call. */
  readonly env: ExecutionEnv | undefined;
  /** The Harness clock, for times a rerun after a restart compares against. */
  now(): number;
  output(chunk: string | Uint8Array): void;
  /** The output retained so far, as the model will see it, and whether earlier output was dropped. */
  retainedOutput(): { readonly text: string; readonly truncated: boolean };
  diagnostic(diagnostic: ToolDiagnostic): void;
  details(value: TDetails, context: Context): Promise<void>;
  /** A commit of the call's task; `options` may defer storing it (section 4.1). */
  commit<T>(change: (tx: Tx) => T | Promise<T>, context: Context, options?: CommitOptions): Promise<T>;
  memo<T extends JsonValue>(name: string, context: Context): Promise<T | undefined>;
  memo<T extends JsonValue>(name: string, candidate: T, context: Context): Promise<T>;
  /** As `TaskRuntime.readSignal()` (section 5.7), in the call's task. */
  readSignal<T>(token: SignalToken<T>, key: string, context: Context): Promise<SignalState<T> | undefined>;
  /** With `key`, a later call with the same key returns the task created under it (below). */
  createTask<I, S extends { phase: string }, R, H extends object>(
    task: Task<I, S, R, H>,
    input: I,
    options: Omit<TaskOptions, "conversationId"> & { readonly key?: string },
    context: Context,
  ): Promise<TaskId<R>>;
  getTask<R>(id: TaskId<R>, context: Context): Promise<TaskRecord<JsonValue, JsonValue, R> | undefined>;
  waitForTask<R>(id: TaskId<R>, context: Context): Promise<SettledTask<R>>;
  conversation(id: ConversationId, context: Context): Promise<ConversationHandle | undefined>;
  /** Run another tool as a nested call of this one (below) and wait for its result. */
  executeTool(
    name: string,
    args: JsonObject,
    context: Context,
    options?: { readonly key?: string; readonly progress?: boolean; readonly wait?: true },
  ): Promise<NestedToolExecutionResult>;
  /** Start or find the nested call and return a handle at once. */
  executeTool(
    name: string,
    args: JsonObject,
    context: Context,
    options: { readonly key?: string; readonly progress?: boolean; readonly wait: false },
  ): Promise<NestedToolCall>;
}

type NestedToolCall = {
  /** The nested call's tool task, for a park's `wait.on`. */
  readonly taskId: TaskId;
  /** The stored result once the nested call is terminal; otherwise waits for it. */
  result(context: Context): Promise<NestedToolExecutionResult>;
};

/** A nested call's result, for programs: no output for the model, and `control` does not apply. */
type NestedToolExecutionResult = {
  /** The nested call's tool task. */
  readonly taskId: TaskId;
  /** The tool's own value: a schema tool's validated `structuredOutput` (absent on an error result without one, whose text is then a `tool_error` diagnostic); a schema-less tool's bounded output, collapsed (below). */
  readonly structuredOutput?: JsonValue;
  readonly isError: boolean;
  readonly details?: JsonValue;
  readonly diagnostics: readonly ToolDiagnostic[];
  readonly usage?: Usage;
  readonly durationMs?: number;
  /** What the call acted on: its tool's `subject()` of its recorded final arguments, for callers that list calls (below). */
  readonly subject?: JsonObject;
};

type ToolRegistration<
  TParameters extends object = object,
  TDetails extends JsonValue = JsonValue,
  C extends JsonValue = JsonValue,
> = Tool<TParameters> & {
  readonly replay?: "safe" | "unsafe";
  readonly executionMode?: ToolExecutionMode;
  /** Pure repair of commonly malformed arguments; runs before validation, which still checks its result. */
  prepareArguments?(args: unknown): Static<TParameters>;
  /** Schema of `structuredOutput`; omitted, programs get the bounded output, collapsed (section 7.3). */
  readonly structuredOutputSchema?: object;
  /** What a call acts on, for a caller listing its nested calls: a small object from its final arguments (below). */
  subject?(args: Static<TParameters>): JsonObject;
  /** Who may call the tool; default both. */
  readonly callers?: readonly ("model" | "tools")[];
  readonly outputLimits?: {
    readonly maxBytes?: number;
    readonly maxLines?: number;
    readonly retain?: "head" | "tail";
  };
  /** A result, or a park: the call runs `execute()` again once woken. */
  execute(
    args: Static<TParameters>,
    api: ToolExecutionApi<TDetails, C>,
    context: Context,
  ): Promise<ToolExecutionResult<TDetails> | ToolPark<C>>;
  /** Clean up the external work of a call that parked while no code of the tool runs (section 8.4). */
  cancel?(args: Static<TParameters>, api: ToolExecutionApi<TDetails, C>, context: Context): Promise<void>;
};

/** Identity function that infers `TParameters` from `parameters`, `TDetails` from the reported details; `C` types parks. */
function defineTool<TParameters extends object, TDetails extends JsonValue = JsonValue, C extends JsonValue = JsonValue>(
  tool: ToolRegistration<TParameters, TDetails, C>,
): ToolRegistration<TParameters, TDetails, C>;
```

`execute()` 接收由 `parameters` 类型化的 `args`：Harness 在运行前对照该 schema 校验调用参数。`defineTool()` 让内联工具字面量推断其类型，如 `tools: [defineTool({ ... })]`。`execute` 是方法，因此不同类型的工具共享一个 `tools` 数组。

省略 `replay` 时为 `unsafe`。省略 `outputLimits` 时为 50 KiB、2,000 行和 `retain: "head"`。省略 `executionMode` 时遵循设置的 `toolExecution`；一个 `sequential` 调用使其整个轮次顺序执行（第 8.3 节）。

运行中的工具用 `api.executeTool()` 调用另一个工具，如代码模式脚本或 MCP 桥接所做。嵌套调用是它自己的 `pi.tool` 任务，由调用工具的任务拥有，因此它有自身任务 ID 用于幂等和所有权，运行整个工具管线（第 8.4 节），包括看到 `call.parent` 的 `ToolTask` 钩子，并在 `pi.live.nestedTools` 中报告进度（第 8.2 节）。其结果作为 `NestedToolExecutionResult` 返回调用方，从不进入对话记录；模型只看到调用方放入自身结果的内容。其工具在 agent 的 `callable` 工具中解析：即 `callers` 包含 `tools` 的已启用工具（第 7.1 节）。不可用、无效、被阻止、抛出、被中断或被中止的调用返回 `isError` 结果；调度器故障或孤立的嵌套任务返回合成结果。

嵌套调用的键在其调用方内命名它；嵌套调用 ID 为 `<callId>/<key>`。默认键是调用在该调用的嵌套调用中的位置，`1`、`2`……显式 `key` 必须非空、不含 `/`、不是 `__proto__` 且不是正整数，因此调用 ID 从不冲突。唤醒后（设置了 `api.wake`）同一位置可能意味着另一调用，因此那里需要键。一次提交创建嵌套任务、其槽位及其 `NestedCallDoc`（`pi.tool.nested-call`）成员，后者是以调用键为键、归属于调用方的任务作用域文档族，持有 `{ kind: "nested", taskId }`（没有 `kind` 的成员是嵌套调用的）；它随调用方退役。每次调用一个文档，因此接纳一次调用不会重写其他调用的文档。非重放安全的调用方创建其嵌套调用，以及它通过 `api.createTask()` 创建的子任务（除非选项另行说明），都带 `abandonOnRestart`（第 5.4 节）：重启截断其执行时它不被恢复，子任务也不被恢复。重启到来时已挂起或尚未开始的重放不安全调用照常唤醒并保留它们（第 5.4 节的 owner 规则）。使用 `progress: false` 时，嵌套调用只将状态提交到其槽位，不写运行输出、details 或 diagnostics；其结果仍携带 details 和 diagnostics，无 schema 工具的输出作为 `structuredOutput`，但从中断或中止调用（其结果从槽位构建）则没有这些。程序从不获得被中断或中止调用的部分输出。调用嵌套深度无界；`callers` 可阻止工具被工具调用。

**主体。** 列出嵌套调用的调用方（如代码模式在其结果的 `details` 中）只保留为显示而截断的调用参数（代码模式：其 JSON 的 200 个字符），因此参数以长值开头的调用（`write` 的 content 在其 path 之前）会丢失其作用对象；且即使完整，列出的参数是请求，`prepareArguments` 和 `beforeTool` 可能改变它。工具通过声明 `subject(args)` 说明此类列表应保留什么：从调用记录的最终参数（经过 `prepareArguments`、校验和 `beforeTool`，即 intent 存储的内容，无论 `execute` 或 `cancel` 之后对收到的对象做什么；此类工具的挂起存储该副本，因此被唤醒运行也获得它）得到的小对象，例如文件工具作用的路径；`write` 和 `edit` 声明 `{ path }`。对于无错误完成的调用，它还会得到调用结果，`subject(args, outcome)`，其中 `outcome` 是其结果的 `structuredOutput` 和 `details`（`ToolOutcome`），因此 subject 可以命名调用创建的内容，无参数能命名它（它打开的终端）；其他任何结束方式都得不到，只保留记录的 intent。它必须纯且快。它在结果提交之外被调用：当到达 intent 的嵌套调用结算时，无论其结束方式（完成、错误结果、抛出、无效挂起、中断、被截断 `restartLimit` 次、运行或挂起时中止），每次结算尝试调用一次：在结果提交前胜出的中止，或调用与提交之间的崩溃，再次结算并再次调用。只有已提交结果保存值，作为嵌套结果的 `subject` 与其一起存储并完整保留，已存储结果从不再次计算（带键重放读取它）。从未到达 intent 的调用（不可用、无效、被阻止、在门处中止）没有 subject，模型发起的调用也没有，其参数由其助手条目完整保留；当工具不再解析或在跳过钩子的尝试中（超过 `restartLimit`、最后一次中止尝试）不计算，为故障或孤立任务合成结果也没有。其紧凑 JSON 最多 1,024 个字符（字符而非字节）：脚本的每个列出调用完整保留其 subject，而脚本的调用数无界，因此每个保持小，为长文件路径（1,024 是 macOS 的 `PATH_MAX`）及其 JSON 引用留出空间。更长的 subject、非严格 JSON 值或抛出会被丢弃，绝不截断（截断就不是 JSON）：嵌套结果获得 `warn` 诊断 `subject_dropped` 说明原因，Harness 将工具缺陷作为命名工具扩展的 `extension_error` 报告（第 10.1 节），如同对无效 `structuredOutput` 一样。Subjects 存在之前写入的已存储结果没有 subject；读者将其视为缺失。

嵌套调用的结果不进入其回执，回执保持 `{ kind: "nested" }`。其终端提交将结果作为 `result` 写入其 `NestedCallDoc` 成员，并设置其槽位的 `summary`（`isError`、`durationMs`、`usage`、有界错误文本）。已存储结果正是 `executeTool()` 返回的内容：它不保留 `output`（只有模型读取它），因此每个结果（图像或 `bash` 尾部）只存储一次。调用方在其拥有的嵌套调用前绝不会终端，因此写入总能找到其文档打开；命名另一任务的成员抛出。调用方在等待后读取结果，调用方终端后每个嵌套结果从存储中消失。调度器故障或孤立的嵌套调用没有已存储结果；调用方获得合成的 `isError` 结果。

之后使用已用键的 `executeTool()`（来自同一调用，或来自恢复后按相同顺序调用或传入相同 `key` 的重放安全重跑）再次等待该任务，无论已完成还是仍在运行，而非创建另一个；不同工具名称或结构不相等的参数抛出。因此重放安全调用方只接纳每个嵌套调用一次并复用其已提交结果。这不是恰好一次执行：在结果提交前被崩溃中断的嵌套调用遵循自身重放策略，安全时重跑，否则返回 `interrupted`，因此带外部效果的重放安全工具仍需自身幂等性。嵌套调用在发起时开始，无论其 `executionMode`；调用方通过其 await 的内容决定什么立即运行。嵌套结果的 `usage` 在其结算时计入其工具下（第 8.6 节）；在其自身结果中转发的调用方会再次计数它。

在调用方以任何路径结算前，它让该调用启动的嵌套调用接纳提交，然后通过 `runtime.abortOwned()` 一次性中止它拥有的每个存活嵌套调用（用 `runtime.ownedTasks()` 找到，因此也包括更早尝试创建的、重跑从未再创建的），并等待它们，使其在调用方结算移除它们之前结算进其槽位。`execute()` 返回后 `executeTool()` 抛出；调用方被中止或 Harness 关闭时拒绝；取消其 `context` 只停止等待。在此清理期间到达的中止仍中止调用方，其已完成结果随后被 `aborted` 结果替换。调用方的结果消息不列出任何嵌套调用（无 pi-ai `nestedCalls`）：其任务记录保留每次调用及其参数，希望在结果中列出列表的工具（如代码模式）将列表写入自身 `details`。调用方返回与其结果提交之间的崩溃使其留在 `execute`：重放安全调用方再次运行并通过键找到其嵌套调用；其他任何调用方结算为 `interrupted`，其嵌套调用在能运行前被抛弃。

带 `wait: false` 的 `executeTool()` 在相同键规则下启动或找到嵌套调用，并立即返回 `NestedToolCall`；其 `result()` 等待已存储结果。带键的 `createTask()` 在创建提交中将任务记录在同一 `NestedCallDoc` 成员映射中，为 `{ kind: "task", taskId }`，使用相同键校验：之后带该键的调用（同一运行、重跑或唤醒后的运行）返回该任务；另一任务 kind、其他输入或嵌套调用使用的键抛出，反之亦然。无键 `createTask()` 照旧创建任务，唤醒后抛出。

**挂起。** 工具通过返回 `ToolPark` 而非结果来挂起：`sleep` 用于截止时间、信号（第 5.7 节）或两者；`wait` 用于调用任务拥有的任务，如其嵌套调用和带键子任务。调用随后不持有调用，在 `wake()` 中不活跃。唤醒后，`execute()` 以相同参数再次运行，`api.wake` 说明原因，`api.checkpoint` 设为挂起的 `checkpoint`；新调用时两者均为 `undefined`。每次运行以空运行输出开始，并添加到更早运行留下的 details 和 diagnostics。违反规则的挂起（同时有 `sleep` 和 `wait`、结果字段与任一并列、第 5.6 和 5.7 节的睡眠规则、`on` 命名调用任务不拥有的任务、等待环）通过 `afterTool` 链成为代码 `invalid_park` 的错误结果，任务像抛出一样以 `failed` 结束。挂起关闭调用的嵌套调用接纳并让已接纳提交落地，如调用方结算前，但不中止调用的存活嵌套调用：挂起不是结算。`beforeTool` 和 `afterTool` 都看不到挂起；第 8.4 节给出工具任务的阶段。重放不安全工具可以挂起：其挂起期间的重启不中断任何东西，其子任务被保留（第 5.4 节）。

使用 `wait: true` await `executeTool()` 的工具在嵌套调用持续期间持有其调用，嵌套调用挂起时也如此。只有挂起在句柄上的工具才让 Session 空闲，如代码模式对等待挂起调用的脚本所做（第 7.6 节）：

```ts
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

`cancel` 清理挂起调用在工具代码不运行时的外部工作：中止处理器为挂起的调用运行它，或唤醒后在再次挂起前被截断的调用，恢复在唤醒运行的 `interrupted` 结果前运行它（第 8.4 节）。在 `cancel` 中，`api.wake` 未定义，`api.checkpoint` 是最后一次挂起的，`executeTool()` 和 `createTask()` 抛出。它可能运行多次（在工具自身中止处理后、每次中止尝试时），因此幂等；抛出会被报告，调用仍结束。挂起在门处的调用不运行它（未运行工具代码），首次运行在挂起前被截断也不运行：该工作只能通过工具自身的幂等键找到，在外部调用前 memo 化。

```ts
const HOUR = 60 * 60 * 1000;
const CiResult = defineSignal({
  name: "app.ci-result",
  version: 1,
  schema: obj({ status: oneOf(["passed", "failed"]), logUrl: str() }),
});
const CiParameters = obj({ ref: str() });

const runCi = defineTool<typeof CiParameters, JsonValue, { buildId: string }>({
  name: "run_ci",
  description: "Run CI on a git ref and report the result",
  parameters: CiParameters,
  replay: "safe",
  async execute({ ref }, api, context) {
    // The result, the deadline's expiry, or nothing yet (a fresh call).
    const state = await api.readSignal(CiResult, "done", context);
    if (state?.kind === "value") {
      const { status, logUrl } = state.value;
      return { output: [{ type: "text", text: `CI ${status}: ${logUrl}` }], isError: status !== "passed" };
    }
    if (state !== undefined) {
      return { output: [{ type: "text", text: `CI build ${api.checkpoint?.buildId} never reported` }], isError: true };
    }
    // The tool's own idempotency key with CI, stable across reruns (memos are first-writer-wins).
    const runId = await api.memo("ci.run", crypto.randomUUID(), context);
    // Registered before triggering, so a fast webhook already finds this task.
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

这里 `webhooks` 是宿主的持久 registry（"当 `match` 的 webhook 到达时，向此任务发信号到此键"），`ci` 是 CI 服务的客户端。

调用工具的程序获得其 `structuredOutput`。声明 `structuredOutputSchema` 的工具必须返回匹配的 `structuredOutput`，错误结果除外，此时可以省略；Harness 在 `afterTool` 链后校验它，如同参数。没有 schema 的工具不得返回；程序获得其有界输出，即模型看到的内容（不含渲染的诊断），成功和错误都一样：一个文本项作为其字符串，一个图像作为其 `ImageContent`，无项为 `""`，其他任何为内容列表。`structuredOutput` 始终是工具自己的值，绝不是 Harness 生成的文本：schema 工具的错误结果保留其返回的值，无 schema 工具不给程序 `structuredOutput`；其输出文本改为嵌套结果的 `tool_error` 诊断，除非错误诊断已说明问题，因此程序获得它，例如 `"permission denied: /etc"`。抛出的错误的消息也在其 `tool_error` 诊断中。因此脱敏无 schema 工具输出的钩子会脱敏程序获得的内容。Harness 自己写入的错误结果（不可用、无效参数、被阻止、中断、中止、抛弃、达到重启限制或调度器故障）没有 `structuredOutput`；其诊断说明问题。当 `afterTool` 钩子将此类结果转为成功时，无 schema 工具或未解析工具的程序获得其有界输出，schema 工具无值；钩子自己的 `structuredOutput` 被丢弃。抛出的错误成为带其消息的 `tool_error` 诊断。结果违反此规则的嵌套调用获得带 `invalid_structured_output` 诊断的错误结果，不含违规值：schema 工具随后没有 `structuredOutput`，无 schema 工具有其输出；模型发起的调用（模型从不看到其 `structuredOutput`）只丢失它，违规通过 `HarnessOptions.onReport` 报告。`structuredOutput` 无大小限制；保持其小是工具的职责，如 `bash` 保留其尾部及溢出路径而非全部输出。模型发起调用的结果条目不存储它，Harness 也不为其构建无 schema 输出；嵌套调用的结果会存储直到其调用方结算。在其 `structuredOutput` 中返回所流式文本的工具用 `api.retainedOutput()` 读取它，即结果省略 `output` 时模型看到的有界文本。

`callers` 说明谁可以调用工具：模型、其他工具通过 `executeTool()`，或两者（默认）。代码模式工具是 `["model"]`，因此脚本不能启动脚本；代码模式背后的工具（如 MCP 工具）可以是 `["tools"]`，因此模型从不被提供它们。对话的 `modelTools` 收窄其可被模型调用的工具中哪些提供给模型，例如只提供代码模式工具，而其他仍可被工具调用。两者都不能扩大 `tools` 启用的内容。

`deferred` 工具在被加载前不提供给模型：`modelTools` 必须命名它（在其数组或 `add` 中）。其他工具可随时调用它。工具用 `control.addTools` 加载延迟工具，将其名称写入 `modelTools`（第 8.5 节）；由于 `pi.agent` 可回退并在 fork 条目处 fork，已加载工具是分支本地的，head 标记之后的基线从已解析工具构建并声明它们。已加载工具按加载顺序跟随其他工具，因此加载向对话记录追加声明，缓存前缀得以保持。`@earendil-works/pi-durable/tool-search` 提供编码智能体的 `tool_search`（`createToolSearchExtension()`）：它用编码智能体的工具排名对 `Agent.deferred` 排名并加载匹配项。排名是对工具描述及参数名称和描述的 BM25，名称作为单独字段：匹配更多查询词的工具排在匹配更少之前，名称中的查询词压过描述中任意多次提及，最后一个 `__` 之后的完整名称在查询中的工具获得大加分，查询恰好等于工具名称时其排第一。代码模式的 `searchTools()` 以同样方式排名，每个工具的命名空间文本作为进一步的低权重字段。`codemode` section 不列出延迟工具；脚本用 `searchTools()` 找到它们。

工具只通过 `api.env` 访问文件和进程，绝不通过构建工具时捕获的环境。工具任务为每次调用用 `HarnessOptions.env` 从对话 ID 和 `cwd` 构建它（第 2.2 节），因此对话的目录或沙箱无需包装器。`env` 的抛出成为调用的普通错误结果。恢复后重跑获得该时刻对话的环境。`api` 是普通对象，因此包装器可以展开它。需要环境却未获得的工具抛出，产生普通错误结果。

运行中的工具向 UI 报告输出和 details，对应其最终结果的两半，加上 diagnostics（见下文）：

- `output(chunk)` 追加运行文本输出，如同 stdout。如果 `execute()` 省略 `output`，最终保留输出成为一个文本内容项；无输出成为空内容列表。保留输出是流的整行精确切片（`head` 取前几行，`tail` 取后几行），包含尾随换行；单行超过 `maxBytes` 时在字节限制处的字符边界截断。除制表符和换行外的控制字符从保留文本中移除；接受 chunk 不做逐 chunk 清理。
- `details(value)` 用完整 JSON 值替换运行中的 details；它不合并键。如果 `execute()` 省略 `details`，最后一个值成为最终 `details`，因此渲染器从第一次更新到最终结果处理一种 details 形状。

工具运行时两者都不发送给模型。`output()` 同步将 UTF-8 输出接受到该调用拥有的有界缓冲，调用结束后抛出。节流提交将其 `pi.live.tools` 槽位中的保留输出、丢弃字节/行计数以及当前 details 和 diagnostics 发布。节流是自适应的，如同环境的 shell 输出捕获：空闲期后的首次变更立即提交；每次提交随后至少延迟 `settings.progress.outputIntervalMs`（默认 100 ms）以及按其写入大小以 100 KiB/s 计算的延迟到下一次，因此大重写购买比例更长的暂停。延迟期间的变更合并到下一次提交。节流是 Harness 策略，不是 `outputLimits` 的一部分，后者只限制保留内容。显式结果内容中的显式文本在对话记录持久化前受相同限制约束；非文本内容按其 pi-ai 类型声明保留。当限制丢弃文本时，Harness 添加 `warn` 诊断，代码 `truncated`，说明丢弃的行和字节。

诊断是通道，不是文本。关于调用的备注（如截断输出、溢出路径、修正路径、磁盘上文件变化或有上限的搜索）通过 `api.diagnostic()` 或 `ToolExecutionResult.diagnostics` 传递，绝不进入模型作为工具数据读取的内容。Harness 添加其拥有的诊断，工具只添加它独自知道的内容。每条诊断模型可见；仅给 UI 的信息属于 `details`。`diagnostic()` 同步将诊断记录到工具槽位，随下一次节流提交并抛出在调用结束后。结算时结果的诊断是先通过 `api` 记录的，然后是结果中的，再是 Harness 的。有任何诊断时，结果内容以一条文本项结尾：

```text
<harness>
[warn] output truncated: 51,204 lines, 2,301,112 bytes dropped
</harness>
```

每条诊断一行 `[severity] message`，`pi.tool-result` 条目将可能为空的结构化列表存储为 `data: { diagnostics }`（第 8.1 节）。存储的消息正是模型看到的内容，而 UI 和代码读取列表。`warn` 诊断不设置 `isError`。

`output()` 从不将完整输出溢出到文件，因为溢出需要文件系统，而它可能远程或不可用。必须保留完整输出的工具通过其获得的 `ExecutionEnv` 或 `FileSystem` 溢出，并在诊断中报告结果路径，渲染器需要时也在其 details 中报告。环境的 shell 流式发送原始输出块，并在超过字节或行阈值后将完整输出溢出到文件；它自己不保留有界视图，因此 `output()` 是输出被限制、清理和节流的唯一位置。`bash` 工具将这些块管道到 `output()`，将溢出路径报告为诊断，返回 `structuredOutput: { output, truncated, fullOutputPath?, exitCode }` 及保留输出，以带 `exit_code` 诊断的错误结果应答非零退出，超时时抛出；任一错误结果仍携带保留输出和诊断。

通过慢速链路传输输出的环境（例如位于另一主机）不必传输全部。`api.outputWindow` 命名保留尾部的调用所保留的尾部及其进度提交节奏；`bash` 工具将其作为 `ShellExecOptions.window` 传入。环境随后可以省略输出，并在紧随其后的 chunk 上以 `info.skipped` 报告省略：解码字节数、换行数以及省略文本是否以换行结尾。它只能省略后面跟着超过窗口至少一字节或一行的输出，并在同一 chunk 中投递所有后续输出，因此省略的文本永远不可能属于保留尾部，进度提交也看不到缺口。`output(chunk, skipped)` 将省略加入丢弃计数，因此保留尾部、丢弃计数和 `truncated` 诊断与每个字节都到达时相同；只有进度采样时刻不同。环境投放速度不应快于该节奏，因为进度提交采样不会更快。保留头部的调用没有窗口。替换 `output` 以转换文本的包装器将 `outputWindow` 设为 `undefined`，因此没有省略文本绕过其转换。

`exec` 接收字符串或 argv 数组。字符串通过环境的 shell 运行。数组直接以第一个元素运行、其余为参数，不经 shell，因此从数据（例如文件名）构建命令的宿主永远不需要为特定 shell 引用它。每个 `onOutput` chunk 命名其来源流；`bash` 工具忽略它，而需要分开 stdout 和 stderr 的宿主分别收集、自行限制，并在足够时中止调用。`openBinaryReader` 打开一个常规文件进行位置读取，因此宿主读取有界范围而非整个文件，且每次读取都看到它打开的文件即使路径被重命名；`noFollow` 拒绝作为最终路径组件的符号链接。其 `scanLines` 在环境内对文件进行一遍扫描，报告换行数、一段行的字节范围以及该段及其首行的解码大小，因此调用方可以在不移动文件的情况下计数和定位行。`openDirReader` 按文件系统顺序分页目录，只为返回的条目读取元数据并跳过期间移除的条目。可选 `listFiles` 为文件补全等索引列出整棵树：文件、目录和符号链接（不跟随），使用 `/` 分隔的相对路径，按名称字节顺序深度优先，排除 `.git` 且在 git 工作树内排除 git 忽略的内容；`maxEntries`、`maxBytes` 和 `timeoutMs` 以 `truncated` 提前结束。当前无法列举的环境以 `not_supported` 失败，调用方回退到自身遍历。所有操作在其上下文中止时停止，且只停止该调用的工作：超时或中止只杀死该命令的进程。`cleanup()` 杀死环境仍在运行的每条命令，属于其拥有者的关闭，绝不属于单个请求。`watch` 为从环境加载资源（例如 instructions 或技能）的宿主报告文件和目录变更；Durable 自身从不调用它。目标可能缺失，创建它是变更；递归目标覆盖其子树（排除项除外），不跟随其下的符号链接。当 `watch` 解析时覆盖已建立，因此先 watch 后加载的宿主不会丢失加载期间的变更。变更以报告的路径到达（每个覆盖其子树；调用可能虚假），或当覆盖一度不确定且一切必须重扫时以 `overflow` 到达，或作为最终 `error` 到达。`native` watcher 约在两秒内报告变更；`polling` watcher 比较快照，因为其文件系统（例如网络或 FUSE 文件系统）不报告其他地方做的变更，且可能错过两次快照之间撤销的变更。`NodeExecutionEnv` 仅用事件触发重扫，并报告快照间的差异，因此被替换的文件、重命名的父级以及随内容创建的目录无论平台发送什么事件都被报告。环境是受信任的，不是隔离边界：在打开前检查规范路径并不能阻止并发重命名或符号链接交换，因此限制路径的调用方这样做是为了卫生，而非安全。

`details()` 的 promise 在相应或合并的文档提交后解析，内存在提交时立即采纳，Storage 在下一次读取 `pi.live` 的提交中或在 `settings.progress.persistWithinMs` 内获得它（第 4.1 节）。在正常结算期间，工具任务停止其节流并等待进行中的提交；追加结果条目的终端提交是最终刷新，结算任何仍待定的 `details()` promise。中止和 close 遵循调用和 Session 接纳门：未提交的缓冲更新可能被丢弃，而已接纳提交结算。取消、回调、tracker 准备和检查点失败发生在 Storage 接纳之前，不使 Session 失败。Storage 失败遵循致命 Session 规则（第 10.1 节）。

工具随扩展提供（第 7.1 节），具有名称、描述、JSON schema、重放策略和执行函数。`wrapTool(tool, wrapper)` 装饰工具而不替换它。每次解析将胜出的同名工具与所选扩展的包装器组合（第 7.1 节）；包装器从不捕获基础，因此重载基础保留其包装器。组合提供声明、参数校验、重放策略和执行。包装器装饰执行且从不挂起：Harness 给每个包装器一个基础，其 `execute()` 在运行的 `api` 中记录它返回的每个挂起（包装器原样传递或展开），组合返回而其基础未返回的挂起成为 `invalid_park` 结果。映射结果的包装器原样传递挂起。

只有请求提供了该工具，工具调用才被接受。生成对照从已提交模型上下文通过请求 `cutoff` 重放的工具集检查这一点；`beforeRequest` 替换不改变它。它对其未提供的工具的调用以第 2.2 节所述的 `tool_unavailable` 回答，通过输入标记为 `unoffered` 的工具任务：该任务不解析任何内容，因此即使 agent 拥有该工具（尚未加载的延迟工具）也绝不运行，`afterTool` 和 `control` 像对任何调用一样应用于结果。准备后的 agent 变更不影响此检查（第 2.2 节）。工具任务在阶段 agent 解析的 `tools` 中解析被调用名称（已应用工具过滤）。它使用该实现直到执行结算：一个阶段处理器解析、校验、运行 `beforeTool`、记录 intent、执行并提交结果，因此没有阶段边界分隔解析与结算。不解析的名称（例如其扩展被卸载或取消选择，或工具过滤在请求准备后将其丢弃）产生 `tool_unavailable`。实现的 `prepareArguments`（若有）先修复调用参数，例如以 JSON 字符串发送的 `edits`；存储的调用保留模型发送的内容。参数在 `beforeTool` 前后对照已解析实现的 schema 校验；失败或修复抛出产生 `invalid_arguments` 错误结果。

经过钩子和校验后，工具任务在执行前持久记录最终参数和已解析重放策略。恢复不重跑 `beforeTool`，并将相同存储参数传给 `execute()`。重放安全工具可以在该转换为纯函数时从这些参数重建提交。必须保持稳定的随机值、时间戳、可变文档/配置读取或其他派生输入先捕获到持久 memo、检查点或任务输入中。后台报告任务在其自身持久输入中接收最终消息，以便独立完成。恢复不让改变的 registry 声明修改存储的重放策略。

工具获取的对话句柄只接受输入提交；工具对被动条目使用普通事务写入。

工具在持久任务中执行。它可以：

- 向 `pi.live.tools` 槽位发布有界运行输出和 details；
- 提交 memo；
- 创建并等待任务；
- 挂起在截止时间、信号或其任务拥有的任务上，并在唤醒后再次运行；
- 通过 `commit()` 原子地创建或 fork 显式拥有的对话；
- 观察其有 token/引用的文档；
- 通过 `commit()` 修改已授权文档；
- 返回有界模型内容及单独诊断 details。

工具操作使用调用任务的接纳和调用生命周期门。任务创建默认为该任务的对话。受信任的文档和对话访问遵循第 3.3 和 9.2 节；没有额外的子树授权层。在受信任代码中拥有 Session 全局类型化 ID 就足够。

工具没有创建对话的便捷方法。它们在 `commit()` 内创建或 fork 对话，显式声明其所有权，原子暂存任何相关文档/任务写入，并只接收惰性记录。该提交结算后，`conversation(id)` 获取调用绑定的操作句柄，用于提交、显式中止和空闲等待，而不改变所有权。提交回调不得调用 `conversation()` 或使用先前获取的句柄：变更线被持有时禁止嵌套 Session 操作和外部效果。句柄的操作在调用结束后拒绝。其 `submit()` 返回的 `Submission` 同样绑定调用；这些方法拒绝后，已接纳提交仍持久。调用拥有的文档 watch 在调用结束时停止。

前台子智能体对话由其工具任务显式拥有。一个事务创建或 fork 子对话；owner 边是其持久记录，因此重放安全重跑在创建前用 `scanConversations({ ownerTaskId })` 找到子对话。结算后工具重新获取子对话，用从其任务 ID 派生的请求 ID 提交（重跑保留该 ID），并等待该提交的结果。提供方调用 ID 在 Session 内不唯一，不得用作请求 ID。中止或异常终止工具任务会通过拥有作用域级联。工具在其运行 details 中报告子对话，例如 `api.details({ conversationId })`，因此看到调用的 UI 可以附加到子对话视图。

```ts
export const Subagent = defineExtension({
  name: "subagent",
  tools: [defineTool({
    name: "subagent",
    description: "Delegate a self-contained task to a subagent and get its answer back.",
    parameters: Type.Object({ task: Type.String() }),
    replay: "safe",
    execute: async (args, api, context) => {
      const { task } = args;
      const child = await api.commit(async (tx) => {
        const existing = (await tx.scanConversations({ ownerTaskId: api.taskId }, 1)).items[0];
        if (existing !== undefined) return existing.id;
        // Starts as a copy of this conversation's agent: model, thinking level, cwd, extensions, tools.
        const created = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
        // Without this extension, the child is not offered this tool.
        await configure(tx, created.id, { extensions: { remove: [Subagent] } });
        return created.id;
      }, context);
      await api.details({ conversationId: child }, context);
      const handle = (await api.conversation(child, context))!;
      const request = { type: "input", content: task, requestId: `subagent:${api.taskId}` } as const;
      const settled = await (await handle.submit(request, context)).wait(context);
      if (settled.status !== "done" || settled.type !== "input") throw new Error(`Subagent failed: ${settled.status}`);
      return { output: [{ type: "text", text: await answerText(api, settled.answer, context) }] };
    },
  })],
});
```

`{ remove: [Subagent] }` 编辑宿主默认选择（第 2.2 节）。这里主对话使其选择未设置，因此那也是它的选择。拥有任何存储选择的父级（数组或 `{ add, remove }` 对象）改为在提交前从 `(await api.agent(context)).extensions` 计算子对话的数组。

该工具在子对话工作时持有调用。改为挂起的工具用 `notify` 提交并在 `SubmissionSettled` 上睡眠（第 5.7 节）；在睡眠前结算的提交是提前信号，睡眠立即唤醒。子对话工作时 Session 本来就活跃；一旦子对话也挂起，每个任务都挂起，Session 空闲：

```ts
export const ParkingSubagent = defineExtension({
  name: "parking-subagent",
  tools: [defineTool({
    name: "subagent",
    description: "Delegate a task to a subagent and get its answer back",
    parameters: obj({ task: str() }),
    replay: "safe",
    async execute({ task }, api, context) {
      const state = await api.readSignal(SubmissionSettled, "answered", context);
      if (state?.kind === "value") {
        const settled = state.value;
        if (settled.status !== "done" || settled.type !== "input") {
          return { output: [{ type: "text", text: `Subagent ended: ${settled.status}` }], isError: true };
        }
        return { output: [{ type: "text", text: await answerText(api, settled.answer, context) }] };
      }
      const child = await api.commit(async (tx) => {
        const existing = (await tx.scanConversations({ ownerTaskId: api.taskId }, 1)).items[0];
        if (existing !== undefined) return existing.id;
        const created = await tx.createConversation({ ownership: { kind: "task", taskId: api.taskId } });
        await configure(tx, created.id, { extensions: { remove: [ParkingSubagent] } });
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
  })],
});
```

持久后台子智能体比父级的轮次更长寿，之后可以被发消息、引导、停止和列出。一个事务在按应用程序 registry 文档中的子智能体名称去重后，在父级中创建后台对话拥有的锚任务 `A`、由 `A` 拥有的子对话 `C`，以及从名称到 `C` 的 registry 映射。`A` 立即完成；它持有 `completing` 而 `C` 有普通工作（第 5.5 节），然后保持终端。其记录保留 `background`，因此父级的普通中止和空闲遍历在它处停止，而 `Conversation.abort(context, { background: true })` 仍通过它到达 `C` 的工作，`Harness.waitForIdle()` 不等待它。`C` 中之后的运行是 `C` 的普通工作；终端拥有者从不级联。

发给子智能体的每条消息由父级中的后台对话拥有报告任务投递，该任务在工具的事务中创建，并以工具任务 ID 为键，因此调用重跑不会创建另一个。报告者用从自身任务 ID 派生的请求 ID 向 `C` 提交，等待该提交结算，并将回答作为输入以 `whenBusy: "followUp"` 发布到父级，使用从自身任务 ID 派生的另一个请求 ID。任一接纳前的崩溃会重试；之后的崩溃返回现有 `Submission`，因此子级只收到消息一次，父级只收到回答一次。因此报告者无需事务级接纳；`tx.createSubmission()` 写入原始记录而不应用接纳规则。应用程序的名称文档使用 `fork: "initial"`，因此父级的 fork 不继承它。UI 从该文档列出子智能体；子级的 `pi.live.run` 设置时它在工作。仅 owner 边驱动中止和空闲遍历。锚和报告者任务定义随子智能体扩展提供，因此待定报告者在重启后宿主再次安装扩展时恢复：

```ts
export const SubagentTools = defineExtension({ name: "subagent-tools", tasks: [Anchor, Reporter], tools: [subagentTool] });

// In subagentTool's spawn commit, after the name checks:
const anchor = await tx.createTask(Anchor, null, { ownership: { kind: "conversation" }, background: true });
// Owned by a task of the parent: starts as a copy of the parent's agent.
const child = await tx.createConversation({ ownership: { kind: "task", taskId: anchor } });
await configure(tx, child.id, {
  extensions: { remove: [SubagentTools] },
  instructions: `You are the subagent "${name}". Answer the main agent's requests.`,
});
```

工具结果可以请求 `addTools`、`terminate` 或 `handoff`。生成的 `tools` 阶段（第 8.5 节）将命名工具加入对话的存储工具过滤器；它们在下次准备时生效。仅当轮次中每个结果都请求 `terminate`（如同 pi agent 循环），或 `afterTools` 任务以 `{ terminate: true }` 完成（第 8.3 节），轮次才终止；`tools` 阶段随后使用最终边界。轮次中的任何 `handoff`（有多个请求时取调用顺序中最后一个）追加带 `head: "self"` 的 `pi.reset` 条目，交接文本作为用户消息（第 8.1 节），正是 `reset(handoff)` 写入的内容，运行继续：下一个生成在新上下文中回答，运行的输入以该最终回答或错误结算，而非工具调用回答。之后的轮次可以再次交接。同时终止的轮次写入 reset，然后像 `terminate` 一样结束运行。

结果的 `usage` 存储在工具结果消息上，并在结果提交中加到对话的 `pi.usage.tools[toolName]`（第 8.6 节）。运行拥有对话的工具不得再次报告该对话的花费：子级自己的 `pi.usage` 已计数它（第 12 节）。

重新打开时，仅当其存储 intent 策略和当前声明（如同 `call` 时解析）都说 `safe`，工具才重跑。当前 `unsafe` 声明可以否决存储安全的重放；当前安全声明绝不升级存储不安全。不再解析的工具被视为 `unsafe`。这是在 `execute` 中被截断运行的恢复：重启到来时挂起或尚未开始的调用照常唤醒，无论是否重放不安全。其他每个孤立效果产生包含持久部分输出的中断结果。完成、失败和中止的工具终端结果保留其工具结果条目 ID 供生成的 `tools` 阶段使用。

Harness 自己写入的错误结果设置 `isError`，携带代码为 `tool_unavailable`、`invalid_arguments`、`blocked`、`interrupted`、`abandoned`、`restart_limit`（第 5.4 节）、`aborted`、`invalid_park`（违反规则的挂起或门睡眠）或 `tool_error`（`execute()` 抛出）之一的 `error` 诊断，消息为错误文本。其内容是持久部分输出（若有），`details` 是工具最后报告的值（若有）。

`@earendil-works/pi-durable/tools` 提供 `read`、`write`、`edit` 和 `bash` 工厂，移植自 agent harness 工具，包含全部四个的 `CodingTools` 扩展，以及 `createCodingTools({ images })`（同样但为 `read` 带图像处理器）。它们只使用 `api.env`；没有东西自动安装它们。

工具的 `path` 按原样由 `env.absolutePath()` 放置：前导 `@`、Unicode 空格（U+00A0、U+2000-U+200A、U+202F、U+205F、U+3000）和 Unicode 形式被保留，因为名称可能真的持有它们（`会議　メモ.md`）。`write` 精确创建或替换该文件，即使存在其他拼写的文件。`read` 和 `edit` 需要现有文件，并按顺序尝试：原样路径，然后其变体（macOS 截图名称中 AM/PM 前的窄不换行空格、NFD 形式、弯撇号、带弯撇号的 NFD），然后将 Unicode 空格作为普通空格的路径及其变体；首个 `exists()` 者胜出，因此输入带普通空格的 `Screenshot 2024-01-01 at 10.00.00 AM.png` 的模型仍能读取 macOS 用 U+202F 命名的文件，把普通空格输成 U+00A0 的也能找到它。只改变给定拼写（`file://` URL 的解码路径，每个拼写写回为 URL），绝不改变其所在的工作或主目录，且仅在前面的拼写未命名任何内容时才放置每个拼写。按原样命名的条目即使无法打开（文件夹、悬空链接）也胜出，因此工具在其上失败而非触碰另一文件；`exists()` 失败（期望文件夹处是文件、丢失链接）以错误结束查找。没有其他拼写的路径不查找，无匹配时工具按原样路径工作，因此错误命名它。由另一拼写匹配时，工具的消息和 `edit` 的补丁命名该拼写。NFD 只查找，从不写入。文件 URL 的形式逐个名称写回、百分号编码，因此名称中的 `%`、`\`、`?`、`#` 或制表符保持为其一部分。

`read` 将按内容检测到的图像文件作为一个图像块返回，并带 `info` 诊断（代码 `image`）说明其类型及对其做了什么，因此程序获得裸 `ImageContent`。图像必须完整读取：与文本不同，读取期间增长的图像会被再次读取。限制是对话模型的 `inputLimits.images.resize`，每个缺省为 `DEFAULT_IMAGE_LIMITS`（2000x2000 像素、4.5 MiB base64）。没有 `ImageProcessor` 时，如果文件大小使其 base64 在字节限制内（读取文件前检查）且其头部声明尺寸在限制内，`read` 不解码地传递 PNG、JPEG、GIF 和 WebP；否则以及 BMP 返回错误结果（代码 `unsupported_image`）。有处理器时，`await processor.prepare(bytes, mimeType, limits)` 返回适配限制的图像，或对错误结果返回 `undefined`；诊断说明格式何时改变或何时调整大小，以及映射坐标的因子。包中附带两个处理器，两者遵循一种策略（`src/images/encode.ts`）：它们解码每个图像，若其直立、内联、声明类型（从字节读取，因此动画 PNG 或 JPEG-LS 从不原样返回：动画 PNG 作为首帧静态 PNG 到达模型，无提示；两种解码器都不读 JPEG-LS）且在内限制内则原样返回，否则以限制内最大尺寸重新编码为 PNG 或 JPEG，质量依次 80、70、55、40（JPEG 源先试 JPEG），然后每次缩小 3/4 直到 1x1，直到 base64 适配。`@earendil-works/pi-durable/images` 提供 `createPhotonImages(wasm)`，基于 Photon 的 WebAssembly，需给其模块或字节：它整体解码并用 Lanczos3 调整大小，其内存永不收缩。`/images/pi-images` 提供 `createPiImages(module)`，基于 `@earendil-works/pi-images`，需给其编译模块或其 promise：它从字节读取格式，流式处理 PNG 行并将 JPEG 按缩小尺寸解码进面积过滤器，写入时转正图像，每批图像保持一个库实例，最后一次后 `idleMs` 丢弃（默认 1 s，未引用定时器；在工作线程中，只要线程存活，其空闲退出是唯一时钟）；实例陷入（其 512 MiB 内存上限、panic）回答 `undefined`，其他任何错误拒绝，两者都只丢失该实例。`onDropped`（在调用线程上）在实例每次被丢弃时调用一次，在处理器放开它之后（图像失败后，在它自己的任务中，失败帧仍到达实例并解开之后），因此希望在引擎下一次回收前拿回内存的宿主可以在那里启动一次。每个都有 `/node` 入口，从已安装包读取 wasm 并在 30 s 无图像后退出的工作线程中准备图像（`{ worker: false }` 在调用线程上准备），以及 `/cloudflare` 入口，将 wasm 作为 Workers 模块导入并在调用线程上准备（pi-images 用 `idleMs: 0`：不保留只释放内存的定时器）。除非导入，否则都不加载。模型不接受图像的对话仍获得图像；pi-ai 在请求中用占位符替换它，诊断说明这一点。

图像还以另外两种方式到达模型，`/images/fit` 在存储前用任何处理器适配它们，因此对话记录及随之而来的提供方提示词缓存之后从不改变（没有逐请求适配）：`fitImage(bytes, mimeType, limits, processor)` 和 `fitImages(content, limits, processor)` 在宿主提交输入前适配它，`createFitImagesExtension(processor)`（`fit-images` 扩展）是 `afterTool` 钩子，适配模型发起调用写入的每个结果的图像，无论哪个工具制作，带 `info` 诊断（代码 `image`）说明变动。嵌套调用的结果原样保留：调用程序获得它们，而非模型。在其之前安装的扩展的钩子看到未适配的图像。图像进入时限制是对话模型的（`imageLimits(model)`，由 `/tools` 导出）；之后切换到限制更小的模型不重新适配已存储图像。每个图像都经过处理器解码，如同编码智能体的图像，因此损坏图像从不进入对话记录；其类型从字节读取，处理器无法准备或失败的图像以及畸形 base64 被省略并附注。与编码智能体在无法处理时保留工具原始图像不同，图像被省略：若保留，它会使之后每个请求失败。`/images/fit` 不加载处理器。

对于文本，`read` 通过 `openBinaryReader` 读取文件：图像检测读取头部（以及 PNG 的 chunk 头），`scanLines` 计数并定位选中的行，只读并解码显示的头，因此其成本和传输受输出限制加上环境内对文件的一遍扫描约束。其结果与解码整个文件、按行拆分并截断选择的结果完全相同。读取期间变化的文件会再读一次，然后失败。`edit` 和 `write` 在进程内序列化对单个文件的读-改-写，以环境的 `FileSystem.id`（相同 id 在同一路径看到相同文件）和规范路径为键，因此为同一文件系统使用新环境对象的两次调用仍排队，其他文件和文件系统从不等待。它不是针对 `bash` 或其他进程的锁。

### 7.4 系统提示词与动态工具

Durable 没有持久提示词 section。对话已解析的 agent 为每个请求产生期望 section；对话记录的 `pi.system` 条目是模型所见的唯一持久记录。Durable 将提示词和工具变更直接作为 PR #9548 `SystemMessage` 值存储在其对话记录位置，始终带空 `content`：

```ts
type SystemEntry = EntryRecord & {
  readonly kind: "pi.system";
  readonly model: readonly [SystemMessage];
};

const baseline: SystemMessage = {
  role: "system",
  content: "",
  sections: { preamble: renderedPreamble, cwd: renderedCwd },
  toolsAdded: allEffectiveTools,
  timestamp: now,
};

const delta: SystemMessage = {
  role: "system",
  content: "",
  sections: { cwd: nextRenderedCwd, legacy: null },
  toolsRemoved: [{ name: "read" }],
  toolsAdded: [nextRead],
  timestamp: now,
};
```

生成准备针对其阶段快照采取以下步骤：

1. 解析对话的 agent（第 7.1 节），并将活跃对话记录的系统消息重放为显示的 section 和提供的工具。
2. 期望工具是 agent 的 `tools`，按顺序。
3. 用 `HarnessOptions.env` 构建环境（第 2.2 节），并用 `PromptInput` 按顺序渲染 agent 的 `sections`：对话、agent、环境、显示的 section，以及用于已提交文档的 `DocumentReader`（即任务运行时）。结果是期望 section。
4. 将期望 section 和工具声明与重放状态比较，不同时追加一个位置性 `pi.system` 条目。

准备在追加前不重新检查对话记录：只有 Harness 通过提交、运行任务、边界和阻塞压缩向忙碌对话写入模型上下文，后者仅在其生成等待它时追加（第 8.7 节），因此它读取的上下文仍是当前的（第 12 节）。仅显示写入（第 6 节）可能其间落地；它们不贡献消息，系统条目规划、压缩阈值和请求 cutoff 只依赖贡献和最新条目 ID。

模型和思考级别是请求选项，不是提示词状态。

所选扩展的 section 和 agent 的 `instructions` 是提示词文本的唯一来源；没有单独的构建器。`section(key, render, { tag })` 构建 section，`wrapSection(key, wrapper)` 装饰一个，按解析像工具包装器一样组合。Section 按 agent 顺序渲染：扩展顺序，较后扩展的同键 section 就地替换较早的，`instructions` 最后（第 7.1 节）。`render` 返回 `undefined` 的 section 被省略。省略 `tag` 或其为 true 时，文本包装为 `<key>\n...\n</key>`。抛出的 section 保留其已有显示文本，并被报告；请求仍发送。在生成调用被取消后抛出的错误传播；section 自己的中止错误（例如其 fetch 超时）是普通失败。没有 section 时期望 section 集为空。

最小提示词是一个无标签 section：

```ts
const Chat = defineExtension({
  name: "chat",
  sections: [section("preamble", () => "You are a helpful assistant.", { tag: false })],
});
registry.install(Chat);
```

对话的提示词通过其扩展选择、`instructions`、`input.env` 和 `input.read` 变化。不应看到技能的子智能体不选择技能扩展，cwd section 渲染 `input.env.cwd`；没有 section 检查自己是否在子智能体中运行。渲染器对相等输入必须是确定性的：渲染文本的任何变化（例如嵌入的时间戳）都追加系统增量。该增量总消耗 token；在支持对话中途系统消息的提供方上它跟随较早消息且缓存前缀保持，而对其他提供方 pi-ai 将其折叠进前导系统提示词，这可能使其提示词缓存失效。

重放按对话记录顺序应用消息。非空 `content` 追加指令。Section 字符串添加或替换该名称而不移动现有 section；`null` 移除它，之后的重新添加将其追加到有序 section 映射。在一条消息内，工具移除发生在添加之前，因此同名替换获得新声明和位置。

准备比较 section 值，而非其顺序。它发出最小补丁：每个变化或新 section 的文本以及每个消失 section 的 `null`，放在一个 `pi.system` 条目中，值相等时什么都不发。Section 保持模型放置它的位置，即使其值改变；新 section 或移除后返回的 section 追加。因此在基线之间，模型可能按出现顺序而非 agent 顺序看到 section。恢复该顺序需要移除每个 section 再全部重新添加，这会重新发送整个提示词（数千 token 保留在上下文中直到下次压缩）而无意义变化；下一个基线恢复它。

```ts
// shown: { a, c }; desired, in the agent's order: { a, b, c }
{ sections: { b: "<b>…</b>" } } // one patch; replay shows a, c, b
```

PR #9548 `SystemMessage` 始终是补丁，不是重置：它不能仅通过重述当前值来移除先前的 `content` 或恢复 section 顺序。因此，当 head 移除先前请求可见基线时（活跃上下文有 head 标记且该标记之后没有追加 `pi.system` 条目（具有更高 ID）），新的 `pi.system` 条目为仍保留在截断后的每个更早 `pi.system` 条目添加 `ContextEdit` 省略。它自己的消息随后是包含每个期望 section 和每个生效工具声明的完整基线，按 agent 顺序。模型上下文重放看到新基线，而非被省略的保留增量。准备即使重述重放值也写入此基线，因此之后每次准备都在标记后找到 `pi.system` 条目。Head 重建基线优先于最小补丁。

工具变更搭载在 section 补丁的条目上，或在 section 未变时搭载在自己的一个条目上。它们是提供的工具与期望工具之间的 pi-ai `getToolStateChanges()`，如编码智能体声明的那样：声明用 `declarationsEqual()` 比较并用 `toToolDeclaration()` 写入，因此应用元数据从不进入对话记录；新声明添加，消失的移除，变化的在同一消息中移除并重新添加。顺序也比较不比较：重放保持提供的工具原位并追加添加项（变化声明移到末尾），因此另一顺序的相同工具什么都不发送，提供的顺序可能与 agent 的不同直到下一个基线。Head 重建基线添加每个期望工具。

历史 `SystemMessage.sections` 中存储的渲染字符串保持权威，即使当前渲染器改变。Pi-ai 决定是将消息位置性地发送给支持的提供方，还是将其折叠为一条前导系统消息；Durable 不为提供方兼容性重写其存储对话记录。

### 7.5 扩展重载

扩展代码通过 registry 在进程内重载。宿主以已安装名称安装新扩展对象，在一次发布中就地替换旧对象。Harness 继续运行；无需 close 或重新打开。

```ts
registry.install(SkillsV2); // same name: conversations selecting skills render v2 at their next request
registry.uninstall(Skills); // selecting conversations get a system delta removing its section; nothing is rewritten
// Restart: the host installs its extensions again; stored names resolve against them.
```

- 新阶段调用和工具任务立即使用新扩展；运行中的调用在下一个阶段边界看到它。
- 已运行的工作保留其快照直到其阶段处理器结算，固定工具保留其实现直到其执行结算。替换从不向其发信号或中断它。旧代码使用的资源是扩展的责任（第 7.1 节）。
- 按名称替换的任务定义在其下一个普通阶段边界交接（第 5.4 节）。当持久输入或检查点状态的含义改变时，任务定义必须递增版本并迁移受支持的旧状态；迁移失败阻塞任务而非终止它。
- 被替换的扩展保持其安装位置，因此重载不会移动其钩子、工具和 section 相对于其他扩展的位置；扩展内部适用新对象的顺序。将任务定义从一个扩展移到另一个会在两次安装之间留下间隙，其间其待处理任务被阻塞。
- 文档定义显式传给类型化访问，无需注册；改变的 token 在下次访问时生效。

如果旧扩展代码忽略取消且永不结算，新工作已经使用替换。Harness 关闭仍 join 每个调用。安全强制终止任意不合作的 JavaScript 需要 worker/进程隔离；宿主终止进程并从持久状态重新打开 Session。旧和新 Harness 实例绝不能并发拥有同一 Session：在旧实例的 `close()` 解析后、其调用代码不再运行时打开新实例（第 2.2 节）。

### 7.6 代码模式

`@earendil-works/pi-durable/codemode` 提供 `codemode` 工具（`createCodemodeExtension({ sandbox })`）：`callers: ["model"]`、`replay: "safe"`。其参数是脚本，用 pi-codemode 的确定性 `sandbox.start()` 运行。脚本以 `tools.<name>(args)` 调用 agent 的 `callable` 工具；每次调用是键为 `c<id>` 的嵌套调用，`<id>` 是 VM 为该调用分配的编号。与编码智能体中一样，声明 `structuredOutputSchema` 的工具以其 `structuredOutput` 解析，错误结果携带它时也如此（非零退出的 `bash` 以 `{ output, exitCode, ... }` 解析，由脚本检查），无 schema 工具以其文本输出解析，不含图像，如其声明（`Promise<string>`）所述。其他每个错误都拒绝，消息为无 schema 工具的非空文本，否则为错误诊断的消息，值（若有）为 `error.structuredOutput`。哪些工具声明 schema 记录在启动数据中，因此恢复的脚本按开始时的方式映射结果。

当无 schema 嵌套工具报告 `truncated` 时，`codemode` 结果警告哪个工具返回部分文本，包括其 `full_output` 通知（若提供）。警告是 `nested_output_truncated` 诊断，不是返回给脚本的字符串的一部分。只命名调用顺序中前五个受影响调用；其他调用被计数。结构化工具不转发这些警告：其面向模型输出的截断不一定影响其脚本值。

工具的描述固定为脚本环境及其全局变量。扩展的 `codemode` 提示词 section 以 TypeScript 声明列出 agent 的 `callable` 工具，未分组工具在前，然后每个所选扩展声明的每个命名空间（`Extension.namespace`；多个扩展命名的工具属于第一个），按名称以 `## <name>` 及其一行描述列出，没有工具时也列出（等待登录的 MCP 服务器）且不带工具计数，因此 section 只随声明的工具变化。工具可以声明自己的命名空间（`ToolRegistration.namespace`），优先于其扩展的：一个扩展随后将其工具分组到多个命名空间（每个 MCP 服务器一个）。此类命名空间只在其某个工具存在时列出，因此随其工具出现和消失：section 随之变化，如扩展出现或消失时一样。扩展还可以声明没有自己工具的命名空间（`Extension.namespaces`）。标记 `pending` 的命名空间（其工具可能仍会到达：MCP 服务器正在连接）列为 connecting 并进入启动数据：脚本下未声明的成员按名称调用 `<namespace>__<tool>`（命名空间匹配，工具部分按原样保留），作为带 `executeTool()` 的 `namespace` 的嵌套调用。此类调用在该命名空间的工具（`<namespace>__*`）中解析：精确名称，否则唯一只在大小写和标点不同的；它运行、其钩子看到它，其检查点以工具名称在 `tool` 下记录它。在命名空间 pending 期间无法解析时（其名称的首次声明作决定），它挂起（`sleeping`，阶段 `call`，直到从其首次挂起起 memo 化的一分钟）而非失败；每次 registry 变更唤醒它再次解析。一旦命名空间不再 pending（命名其工具）或一分钟结束（说明仍在连接），它以 `tool_unavailable` 失败。嵌套结果说明工具是否声明 `structuredOutputSchema`（`structured`），这决定脚本得到什么。延迟工具从不在那里声明。声明适合 3000 估计 token 的内联预算：每个命名空间在任何一个放置第二个工具之前先放置其最便宜的工具，放不下的会说明并用 `searchTools()` 找到。命名空间的 `instructions` 仅由 `describeNamespace()` 返回；`searchTools()` 搜索其名称、描述和 instructions。脚本用 `ALL_TOOLS`、`searchTools(query, { limit?, namespace? })`（BM25）、`describeTool(name)` 和 `describeNamespace(name)` 找工具，从启动数据回答并像其他全局变量一样记入日志。结果内容是带自 `startedAt` 起墙钟时间的 `Script completed`/`Script failed` 头、文本项（多个时 `==> text N/M <==`）、一个 `<console_output>` 块中的 `console` 行、返回值，失败时为错误及已做调用。超过 `max_output_tokens`（默认 10000）的文本保留其开头和结尾，完整文本写入文件（`details.fullOutputPath`）；图像保存到文件，路径在旁边。Harness 在没有此类文件时截断超过工具 `outputLimits`（4 MiB、100,000 行）的结果，因此文本超过 1 Mi 字符或行限制时也被截断，无论 `max_output_tokens` 如何。文件进入环境的一次性临时目录，运行创建并在写入前记录在其运行文档（`outputDir`）中，使用固定名称（`output.txt`、`image-<n>.<ext>`）：崩溃后重跑覆盖它们而非添加新的。

扩展的 `afterTool` 钩子说明仅脚本可到达的工具在哪里：模型发起的调用（无 `parent`）在 agent 提供 `codemode` 而未提供被调用工具（后者在其 `callable` 工具中）时以 `tool_unavailable` 失败，获得诊断 "工具 X 不可作为直接工具调用：请在 codemode 脚本中调用它，如 `await tools.X(args)`"。模型会做此类调用，因为 `codemode` section 命名了那些工具。嵌套调用、内部工具（`pi.codemode.*`）以及下一个请求提供的工具（运行期间安装）保留其消息。

使用 `models`（默认开启）时，脚本获得模型目录（`models.getModelsOfType`、`getAvailableOfType`、`getModelOfType`；记入日志的全局变量，已配置的 `headers` 移除）以及 `models.classify()` 和 `models.generateImages()`。后两者是付费效果，因此各自作为扩展的内部工具运行：`pi.codemode.models.classify` 和 `pi.codemode.models.generateImages`（`callers: ["tools"]`）：代码模式工具将脚本对这些全局变量的调用转为对工具的嵌套调用，后者随后有自己的任务、活动行、中止、用量记账和重放策略。名为 `pi.codemode.*` 的工具在启动数据中记录为 `hidden`：从不在 section、`tools`、`ALL_TOOLS` 或工具搜索中。它们声明 schema，因此像任何此类工具一样以模型结果解析，无论其 `stopReason` 如何，由脚本检查；其行将失败的显示为错误。一个脚本至多四个此类调用同时运行，脚本结束时等待槽位的调用不启动。收到生成图像却未展示任何图像的脚本在其结果中获得提示。工具声明将脚本源码的 Lark 语法作为 `constrainedSampling` 携带，pi-ai 对支持的模型应用它。

结果的 `details` 按调用顺序列出脚本的工具调用（`CodemodeToolDetails`：id、name、截断的 arguments、状态 `ok`/`error`/`cancelled`、duration、截断的 error，以及结果有 `subject` 时完整的 subject，第 7.3 节），随结果写入一次；脚本结束时仍在运行或尚未启动的调用为 `cancelled`，无 subject。超时脚本的列表从每个调用已存储结果取 subject，从事务中复制出来。脚本运行时，UI 从 `pi.live.nestedTools` 显示其嵌套调用。

三个文档，其中两个以代码模式调用的任务为作用域：

- `pi.codemode.run`：`start`，在 VM 启动前写入一次（模块版本、`startedAt`、seed、报告后的 VM 指纹、来自 `timeout_ms` 的截止时间、脚本看到的工具和全局变量、store 快照），以及 `result`，结果，写入一次。
- `pi.codemode.journal`：`entries`，每个投递给 VM 的结果一个，按投递顺序：调用 ID、时钟值、`issuedAfter`（VM 处理它后已发出的调用，来自其确认），全局变量的话还有其名称、参数和结果；以及 `firstIssued`，VM 在脚本首次运行后已发出的调用。
- `pi.codemode.store`：对话作用域，`history: "rewindable"`、`fork: "asOf"`；成功脚本的 `store()` 写入在写入其 `result` 的事务中按键应用。

运行时，已完成调用的结果先追加到日志，然后作为结果编号 `entry index + 1` 投递，时钟为条目时间；一次只有一个日志提交在途，之后的结果加入下一次。确认计数随下一次日志提交记录，或在 VM 已处理所有投递内容时立即记录。调用只在使其产生的排空计数提交后启动，因此每次尝试接纳的每个键至多是其最后记录的计数。

沙箱以 `aborted` 结束运行而调用未请求它（例如宿主在关闭 Harness 前关闭沙箱）时不决定任何事：调用不存储结果并随其调用结束，因此之后的尝试重放脚本。

重跑（恢复后的 `execute()`）返回已存储 `result` 而无 VM。否则当模块版本不同或截止时间已过（"脚本超时：其截止时间在其未运行时已过。"）时，它以已存储错误结果结束调用，不接纳新嵌套调用；它从 `start` 启动 VM，并在 VM 报告的指纹不同时同样处理，在投递或重新附加任何内容之前。然后它按顺序投递日志，每个条目在 VM 已发出其调用后投递；工具结果按 key 来自其嵌套调用，全局变量结果来自日志（比较名称和参数后）。日志没有的调用被持有直到最后一个已记日志结果被确认。分歧以已存储错误结果结束调用，然后以脚本无法捕获的错误停止 VM：计数不同于记录的 `issuedAfter`；VM 等待却未发出下一条目的调用；以另一名称或参数调用 key 或全局变量；脚本在处理其 `issuedAfter` 已记录的条目时结束（或在首次运行且有非空日志时）；或在发出后续条目回答的调用前结束。已接纳的存活调用，其 key 被更早尝试以另一工具或其他参数接纳，也以同样方式分歧。每个记录的计数（包括 `firstIssued`）必须等于重放的。重跑时，存活调用被持有直到最后一个已记日志结果被确认，或日志为空时首次运行的确认；到那时计数已匹配，因此脚本已发出更早尝试可能接纳的每个调用。每个被持有调用的 key 都对照其已存储嵌套调用检查，无论调用目标如何，仅在无差异时启动；之后的调用是新的。运行有结果后不再接纳或投递任何内容。脚本在未使用每个条目之前结束在其他方面没问题：实时运行也在那里结束。重放确认但日志缺失的计数随第一次实时提交记录。重启前接纳的嵌套调用可能自行恢复，无论重跑决定如何；调用的清理中止它们。

**挂起。** 只等待挂起嵌套调用的脚本不持有调用：调用挂起（第 7.3 节），唤醒重放脚本。示例：`await Promise.all([tools.deploy({ env: "a" }), tools.deploy({ env: "b" })])`，其中 `beforeTool` 门挂起两个调用直到人批准：一旦两个槽位都是 `sleeping`，代码模式调用停止其 VM 并以 `{ kind: "wait", on: [taskA, taskB], policy: "any" }` 挂起，`wake()` 在回答到来前不活跃。以下同时成立时调用挂起：

- VM 空闲，已处理投递给它的每个结果，且自上次确认以来未发出调用；
- 无日志写入：没有结果等待其日志提交，没有确认计数等待记录，没有提交在途；
- VM 发出的每个调用都已启动，每个仍无结果的调用都是存活嵌套调用，其句柄由代码模式持有（`executeTool(..., { key, wait: false })`），且其 `pi.live` 槽位为 `sleeping` 或 `waiting`。仍在回答的全局变量、等待槽位的模型调用、正在接纳的调用，以及槽位为 `pending`、`running` 或 `done`（包括 `completing` 调用）的嵌套调用，都让脚本继续运行；
- 调用未被中止、其运行未结束、其重放完成。

规则读取槽位而非任务：挂起在门处的调用在其槽位保持 `sleeping` 期间，唤醒、registry 发布或 open 会在 intent 之前再次运行其门（intent 将槽位设为 `running`，第 8.2 节），因此其任务运行而槽位仍说 `sleeping`。此时挂起是安全的：结束的调用唤醒挂起的代码模式调用，而门再次睡眠的调用（在另一键或同一键上）让它保持挂起。按任务状态的规则会使脚本在那次过程中保持运行，而再次睡眠的门不写入能结束它的槽位变更。槽位按下文 watch 最后投递的内容读取：在 intent 已落地后挂起在调用上只在该调用结束时花费一次重放。

代码模式从 `pi.live` 的一个 watch 读取槽位，在脚本首次只等待嵌套调用时设置，在尝试结束时停止；每个槽位按任务 ID 查找（槽位任务 ID 递增，第 8.2 节）。操作未将任何嵌套槽位设为 `sleeping` 或 `waiting` 的提交（运行输出、details、开始或结束的调用）按其操作被丢弃。规则在调用被接纳时、日志提交后以及可能挂起调用的提交后检查，watch 设置后同步检查一次：尚未见挂起的调用按顺序读取直到第一个未挂起的，因此每个调用大约读取一次，无论它们以什么顺序挂起；看到全部后，决定挂起前全部再次读取。快速调用的顺序脚本每次调用读一个槽位，200 个并行调用读一次；从不只等待嵌套调用的脚本不设置 watch，从不挂起的脚本从不重放。

挂起的首次决定胜出，在整条规则成立的点：停止 VM 即结束运行，因此此后不启动、不记录日志、不投递任何内容，仍到达的结果被丢弃（下一次尝试按 key 读取它们），不写 `result`。挂起不中止任何嵌套调用，也不中止调用自己的上下文；其间到达的 Stop 仍中止调用。决定后唤醒或结束的嵌套调用只让等待立即结束（第 5.5 节）。

唤醒再次运行 `execute()`（第 8.4 节），像重跑一样重放脚本：按提交顺序的日志，然后对照 key 检查被持有调用。其嵌套调用已终端的被持有调用在无 VM 运行时结束，因此没有 VM 观察到它们。哪些结束在一点读取：先读 key 的任务，然后在一个事务中一起读其记录，因此该批次是曾经存在的状态。它们先按任务结束顺序（`endedAt`，同时结束的按调用 ID）在一批中记入日志并投递；其他在其后启动。因此使用 `Promise.race(calls)` 时，脚本挂起期间回答的两个调用中先回答的胜出。脚本随后继续，并可能再次挂起，在仍未完成的调用和此后发出的调用上。每次挂起和唤醒花费一次日志重放，绝不是已完成嵌套调用效果的重放。

带 `timeout_ms` 的脚本只在其调用旁有定时器时挂起，因为挂起是 sleep 或 wait，不能两者兼有：其首次挂起创建一个由调用拥有、键为 `deadline` 的 `pi.codemode.deadline` 任务，睡眠到启动数据的 `deadline`，每次挂起将其加入 `on`；截止时间是原始时间，绝不被挂起移动。触发时，调用唤醒，发现其截止时间已过，在启动 VM 前以 "脚本超时：其截止时间在其未运行时已过。" 作为脚本自身失败结束；不再运行任何内容，其清理中止挂起的嵌套调用。如任何失败脚本，结果在文本和 `details` 中列出已做调用（"它们未被撤销"）：它们在一点、一个事务中从嵌套调用的带键记录读取，无结果的调用为 `cancelled`，其截断通知和脚本未展示生成图像的提示随之出现。其文本像任何结果一样截断到 `max_output_tokens`，完整文本在文件中（`details.fullOutputPath`）。存储调用 `result` 的提交（无论什么结束它）先以私有信号解除任务武装，因此已完成调用从不作为 `completing` 等待定时器；调用按 key 找到任务无论安装了什么，因此没有 deadline 定义的重载也解除它（定义回来后任务接收信号）。中止或失败/截断调用通过级联到达它。任务随 `createCodemodeExtension()` 提供：仅安装代码模式工具时，带超时脚本不挂起（无超时脚本会），其截止任务在截止前自行结束（中止或故障）的脚本停止挂起并保留其 VM 自己的截止时间。带超时的挂起脚本保持 `wake().at` 设置直到其截止任务结束。

## 8. 内置任务

初始实现提供：

| kind | 职责 |
|---|---|
| `pi.generation` | 准备系统提示词和工具、请求或轮询模型、重试、分类响应 |
| `pi.tool` | 校验、钩子、执行、持久化输出和 details、追加结果 |
| `pi.compaction` | 选择对话记录范围、摘要、放置带头摘要 |

生成使用 `HarnessOptions.models`，无需 Durable 专用模型适配器。它解析 `models.getModel(ref.provider, ref.modelId)`，从准备的提示词/消息/工具构建 pi-ai `Context`，并用任务调用的中止信号、agent 的思考级别和设置的 stream 选项调用 `models.streamSimple()`。延迟继续用相同模型和信号调用 `models.fetchDeferred()` 和 `models.cancelDeferred()`。缺少模型以及同步/流式 pi-ai 错误被分类为下述持久生成结果。

生成和工具进度是节流的文档提交，延迟（第 4.1 节）：watch 立即看到每个，Storage 在下一次读取 `pi.live` 的提交中或在 `settings.progress.persistWithinMs`（默认 1,000 ms）内获得它们。崩溃可能丢失节流窗口加上尚未存储的内容：首次存储前崩溃的流不留下中止条目，该尝试的用量不被记录。恢复将已存储部分内容转为普通中断/中止对话记录条目、清除呈现状态，然后按任务阶段重试或终止。重试截止时间、尝试、压缩和工具进度是后来加入者的当前文档状态；已完成尝试的用量/记账是条目或终端 detail。截断和溢出路径是工具诊断（第 7.3 节）。

压缩通过追加带头摘要条目改变模型上下文。它不删除对话记录历史。

### 8.1 内置条目

内置条目 kind 不带 `data`，例外是 `pi.tool-result`（其 token 为 `Entry<{ diagnostics: ToolDiagnostic[] }>`；每个工具结果携带 `data`，无诊断时为空列表，第 7.3 节）和 `pi.compaction`（其 token 为 `Entry<{ reason: CompactionReason }>`）。每个 kind 导出为 `Entry` token。

| kind | `model` | 写入者 |
|---|---|---|
| `pi.user` | `[UserMessage]`，时间戳来自接纳或放置时的 Harness 时钟 | 提交、`onYield` 继续 |
| `pi.assistant` | `[AssistantMessage]`，任意停止原因 | 生成 |
| `pi.system` | `[SystemMessage]`，`content: ""`（第 7.4 节） | 生成准备 |
| `pi.tool-result` | `[ToolResultMessage]` | 工具任务；被中止轮次从未启动的调用由生成写入 |
| `pi.reset` | 缺失，或带交接文本的 `[UserMessage]`；始终 `head: "self"` | `reset()`、生成 `tools` 阶段对 `handoff` |
| `pi.compaction` | 带包装摘要的 `[UserMessage]`；`head` 是首个保留条目 | 压缩任务（第 8.7 节） |

每个生成响应成为 `pi.assistant` 条目：回答、带错误文本和用量的失败尝试，以及停止原因 `aborted` 的转换部分内容。上下文推导（第 2.1 节规则 9）将失败和中止消息排除在之后请求之外，因此没有单独的用量或通知 kind。

### 8.2 活跃文档

```ts
type LiveState = {
  /**
   * Run control (section 6); present exactly while the conversation is busy. `turns` counts the run's tool rounds,
   * which `AgentState.maxTurns` bounds (section 8.5); an `onYield` continuation starts it over (section 8.3).
   */
  run?: {
    taskId: TaskId;
    /** Placed inputs, settled when the run ends; `[]` once it answered and waits for its after-run tasks. */
    inputs: SubmissionId[];
    turns: number;
    /**
     * The run's first entry, where `afterRun` hooks start reading (section 8.3): the first one the boundary that
     * started it placed, a write's or an input's; a continue's `runFailure.first`; otherwise the run's first
     * tool-calling answer. A run started before it was recorded may lack it and gets its answer instead.
     */
    first?: EntryId;
    /**
     * The run answered and waits for the tasks its `afterRun` hooks asked for, listed once created (section 8.3).
     * `summary` is how it answered, which its end reports (section 8.8); a run held by an earlier version has none.
     */
    afterRun?: { tasks?: TaskId[]; summary?: RunSummary };
    /**
     * The answer's entry and the tasks an `onYield` hook asked for, while they decide whether it stands (section
     * 8.3); the inputs stay open meanwhile.
     */
    yield?: { answer: EntryId; tasks: TaskId[] };
  };
  /** Presentation of the current generation attempt. */
  generation?: {
    attempt: number;
    /** Committed throttled partial of the in-flight response. */
    message?: JsonRepresentation<AssistantMessage>;
    /**
     * Durable backoff before the next attempt: scheduled `from` (the scheduling commit's `now`), due `at`, so a client
     * that joins during it can show how much of it has passed.
     */
    retry?: { from: number; at: number; error: string };
    /** Provider-side deferred response being polled. */
    deferred?: { pollAt: number };
  };
  /**
   * Nested calls of running tool calls (section 7.3), in creation order, so a parent precedes its children and task
   * IDs ascend.
   */
  nestedTools?: {
    /** `<parentCallId>/<key>`: the call's ID, unique because keys contain no `/`. */
    callId: string;
    parentCallId: string;
    /** The calling tool task, model-issued or nested; the Harness relates slots by task ID. */
    parentTaskId: TaskId;
    taskId: TaskId;
    name: string;
    /** The call's arguments, unbounded; once it executes, those it runs with, after repair, hooks, and coercion. */
    arguments: JsonObject;
    /** `sleeping` or `waiting` while the call is parked (section 8.4). */
    status: "pending" | "running" | "sleeping" | "waiting" | "done";
    output?: string;
    droppedBytes?: number;
    droppedLines?: number;
    details?: JsonValue;
    diagnostics?: ToolDiagnostic[];
    /** Once done: how the call ended, with up to 500 characters of error text; the result is not here (section 7.3). */
    summary?: { isError: boolean; durationMs?: number; usage?: Usage; error?: string };
  }[];
  /** The current tool round in call order, from the tool-calling answer until the generation's `tools` phase ends it. */
  tools?: {
    callId: string;
    name: string;
    /** Absent for a call not started yet (sequential round, `pending`). */
    taskId?: TaskId;
    /** A call to a tool its request did not offer: its task settles `tool_unavailable` without running anything. */
    unoffered?: true;
    /** `sleeping` or `waiting` while the call is parked at its gates or in `execute()` (section 8.4). */
    status: "pending" | "running" | "sleeping" | "waiting" | "done";
    /** Retained running output and what the bounds dropped. */
    output?: string;
    droppedBytes?: number;
    droppedLines?: number;
    /** Last `details()` value. */
    details?: JsonValue;
    /** Diagnostics recorded through `api.diagnostic()`. */
    diagnostics?: ToolDiagnostic[];
    /** Result entry once done; absent when the tool task faulted or was orphaned. */
    entry?: EntryId;
  }[];
  /** Live compaction tasks in task ID order; absent when none (section 8.7). */
  compactions?: CompactionStatus[];
  /**
   * The newest compaction failure since a compaction last produced a summary (section 8.7), so a client can show it
   * after the task ended.
   */
  compactionFailure?: CompactionFailure;
  /**
   * Why the newest run ended without an answer, so a client can show it after the run ended. Set in the commit that
   * ends the run; removed when a later commit starts a run.
   */
  runFailure?: RunFailure;
};

/** The newest run that ended without an answer. */
type RunFailure = {
  /** The run's task at its end. */
  taskId: TaskId;
  /** The run's inputs, settled `unanswered`. */
  inputs: SubmissionId[];
  reason:
    | "model_error"
    | "no_model"
    | "aborted"
    | "reset"
    | "faulted"
    | "orphaned"
    | "interrupted"
    | "restart_limit"
    | "nothing_to_answer"
    | "turn_limit";
  /**
   * `model_error`: the error text; `no_model`: which model is missing; `faulted`: the error message; `orphaned`: why
   * the task could not run (`missing_task`, `task_too_old`, `migration_failed`); `interrupted` and `restart_limit`:
   * what was cut off, and how often; `turn_limit`: the tool rounds the run took, `"1 turn"` or `"N turns"`.
   */
  detail?: string;
  /** The failed run's `run.first`, which a continue takes over. */
  first?: EntryId;
};

type CompactionFailure = {
  taskId: TaskId<CompactionResult>;
  /** What started the compaction that failed. */
  trigger: CompactionReason;
  /** The failed or faulted outcome's error message, or why the scheduler orphaned the task. */
  error: string;
};

type CompactionStatus = {
  taskId: TaskId<CompactionResult>;
  /** What started it: `compact()`, a threshold, or a context overflow. */
  trigger: CompactionReason;
  /** Whether a generation waits for it: a compaction the generation owns. */
  blocking: boolean;
  attempt: number;
  /** Durable backoff before the next summarization attempt: scheduled `from`, due `at`, as `generation.retry`. */
  retry?: { from: number; at: number; error: string };
};
```

| 字段 | 值 |
|---|---|
| kind | `pi.live` |
| version | `4` |
| scope/history/fork | conversation、`latest`、`initial` |
| `initial()` | `{}` |
| `migrate()` | 从版本 1：每个 `compactions` 状态和 `compactionFailure` 的 `reason` 更名为 `trigger`；从版本 1 和 2：缺失处将 `run.turns` 设为 `0`（第 3.6 节）；从版本 1 到 3：待定 `generation.retry` 和每个 `compactions` 状态的 `retry` 将 `from` 设为它们的 `at`（起点未知：显示为到期的退避）；`run.first`、`run.afterRun` 及其 `summary`、`run.yield`、`runFailure.first` 以及挂起槽位状态是新增项，无需步骤 |
| checkpoint | 每当无内容运行时完整 base：`generation` 缺失且无 `running` 工具或嵌套槽位 |
| view mount | `docs["pi.live"]` |
| created | 随每个 Harness 对话创建（第 2.2 节） |

空闲时、最终边界时、生成交接给其工具轮次的提交中（每个槽位仍为 `pending` 或 `done`）、顺序轮次的工具之间，以及并行轮次没有工具 `running` 时，无内容运行。槽位只在 `running` 时持有输出，挂起的不持有，因此每个 base 都小，存储的 delta 链至多跨越一次生成（包括其重试和延迟轮询）或一轮工具的重叠执行。保留的头输出通过 Chord 字符串追加增长。滑动尾部通常成为前端修剪加追加；当 Chord 的有界重叠搜索找不到共享部分时（如高度重复的输出或大于其 64 KiB 扫描的窗口），提交将保留窗口作为一次 set 写入。无论哪种方式，每次提交至多写一个窗口，节流限制速率。

生成在追加工具调用回答的提交中创建 `tools`，每个调用一个 `pending` 槽位；其请求未提供的调用标记 `unoffered`。工具任务在其 intent 提交前用延迟提交（第 4.1 节）将槽位设为 `running`（及嵌套槽位的最终 arguments），用延迟提交向其发布节流输出和 details，并在其终端提交中设为 `done` 及 `entry` 并移除 `output`、`droppedBytes`、`droppedLines`、`details` 和 `diagnostics`（结果条目现在携带它们，第 7.3 节）。生成的 `tools` 阶段移除 `tools`。槽位更新仅在存在带任务 `taskId` 的槽位时应用；没有时，持久部分输出、details 和 diagnostics 为空。

嵌套槽位在创建其任务的提交中推入 `nestedTools`，带调用方传入的参数，像工具槽位一样运行，在其 intent 提交中获得执行时参数（不同时）（模型发起调用的参数在其助手条目中），在其终端提交中变为 `done`，像工具槽位一样移除进度并设置 `summary`，足够用于状态行；其结果在调用方的 `NestedCallDoc` 中，绝不在 `pi.live`（第 7.3 节）。任何调用结算时，其终端提交按 `parentTaskId` 传递地移除其下的嵌套槽位；其仍在运行的嵌套调用先被中止。`endRun` 和生成的 `tools` 阶段随 `tools` 移除 `nestedTools`。

压缩状态在创建任务的提交中添加，并在决定其结果的提交中移除：任务自己的结果提交，即使该结果作为 `completing` 持有（第 5.5 节），或调度器的清理（第 5.4 节）。它保持小：摘要文本位于任务放置处，绝不在那里。部分内容在赋值前规范化为严格 JSON。运行任务的每条终端路径在结算运行输入的提交中移除 `run`、`generation` 和 `tools`。选择了 `afterRun` 钩子时已回答的运行是唯一例外：回答的提交结算其输入并移除 `generation` 和 `tools`，`run` 保持并设置 `run.afterRun`，直到运行在其 after-run 任务后结束（第 8.3 节）。`onYield` 钩子请求任务的回答是另一例外：其提交移除 `generation`，`run` 保持且输入开放并设置 `run.yield`，直到任务变为终端。此类运行除继续外的每个退出都将其输入以 `run.yield.answer` 结算为 `done`，包括调度器清理（第 5.4 节），且不记录 `runFailure`。

挂起调用的槽位为 `sleeping` 或 `waiting`：挂起提交存储最新缓冲 details 和 diagnostics 并移除 `output`、`droppedBytes` 和 `droppedLines`；details 和 diagnostics 跨运行保留（第 8.4 节）。

没有回答结束的运行在其输入结算为 `unanswered` 的提交中在 `runFailure` 记录原因：

| 原因 | 运行结束因为 | 输入结算 |
|---|---|---|
| `model_error` | 响应在任何重试后失败，或其需要的阻塞或溢出压缩失败；`detail` 是错误文本 | `model_error` 带文本 |
| `no_model` | 未配置模型，或配置的模型不可用；`detail` 命名它 | `no_model` |
| `aborted` | 其任务被中止（`Conversation.abort()`、`abortTask()`）；`detail` 说明其中止处理器何时被截断 `restartLimit` 次（第 5.4 节） | `aborted` 带该 detail |
| `reset` | 排队 reset 在 post-tools 边界启动新上下文（工具 handoff 继续运行） | `reset` |
| `faulted` | 调度器使其任务故障（第 5.4 节）；`detail` 是错误消息 | `faulted` 带消息 |
| `orphaned` | 其任务在无定义可接管时被中止；`detail` 是原因 | 原因 |
| `interrupted` | 模型回答时宿主停止，且无重试剩余（第 8.3 节）；`detail` 命名尝试 | `interrupted` 带文本 |
| `restart_limit` | 其生成连续被截断 `restartLimit` 次（第 5.4 节），中断请求计费时也如此；`detail` 说明阶段 | `restart_limit` 带文本 |
| `nothing_to_answer` | 其生成发现不以用户消息或工具结果结尾的上下文（系统消息除外），例如回答后的 continue（第 8.3 节）；无 `detail` | `nothing_to_answer` |
| `turn_limit` | 工具轮次达到对话的 `maxTurns` 并运行其工具（第 8.5 节）；`detail` 是运行计数，`"1 turn"` 或 `"N turns"` | `turn_limit` 带计数 |

下一个启动运行的提交移除它。同一提交中启动的运行（`afterFailedRun: "continue"` 下队列的下一个运行，第 6 节，或 reset 后）保留它，因此失败显示到之后运行启动。以回答结束的运行（包括所有工具都请求 terminate 的轮次）不触碰它；已回答然后在其 after-run 任务前结束（中止、孤立或截断）的运行也不触碰：它已回答。失败的运行将其 `first` 复制到 `runFailure.first`，因此 continue 也读取失败运行的历史。未带运行而结算的输入（撤回、过期、排队时中止、`run_failed`）不是运行失败；其提交记录说明原因。`tx.settleSubmission()` 在组装期间像任务文档校验一样暂存每个输入的新状态并解析事务最新候选提交记录（回退到已提交状态，第 3.3 节），因此它不是调用方表读取，且在提交首次表写入后工作。

流式字段 `generation.message` 以及运行槽位的 `output`、`droppedBytes`、`droppedLines`、`details` 和 `diagnostics` 由延迟提交写入（第 4.1 节）。每个从中推导任何内容或清除它们的提交都获取 `pi.live`：将部分内容转换为中止条目、从槽位结算工具、将生成交接给其工具轮次、结束运行以及清除安全重跑进度。因此它先将其与自身变更一起存储，崩溃后 Storage 持有的 `pi.live` 是内存曾有过的：控制字段为上次普通提交时的，流式字段为上次存储时的。恢复自身的转换和清除是普通提交，因此第二次崩溃绝不两次转换同一部分内容。

### 8.3 生成

```ts
type GenerationInput = {};
type GenerationCheckpoint =
  | {
      phase: "prepare";
      attempt: number;
      /** The blocking compaction this generation waited for; it starts no other compaction. */
      compacted?: TaskId<CompactionResult>;
      /** Error text of the overflow that started `compacted`; checked once when `prepare` resumes. */
      overflow?: string;
      /** Set when the blocking threshold started `compacted`; its outcome is checked once when `prepare` resumes. */
      threshold?: true;
    }
  | {
      phase: "request";
      attempt: number;
      compacted?: TaskId<CompactionResult>;
      model: ModelRef;
      thinkingLevel: ModelThinkingLevel;
      streamOptions: ConversationStreamOptions;
      /** Newest entry included in the request. */
      cutoff: EntryId;
    }
  | { phase: "retry"; attempt: number; compacted?: TaskId<CompactionResult>; until: number }
  | {
      phase: "poll";
      attempt: number;
      compacted?: TaskId<CompactionResult>;
      model: ModelRef;
      cutoff: EntryId;
      handle: DeferredHandle;
      pollAt: number;
    }
  | {
      /** Waiting on the round's tool tasks; `waiting` holds this checkpoint (section 8.5). */
      phase: "tools";
      assistant: EntryId;
      tools: TaskId<ToolTaskResult>[];
      /** Calls of a sequential round not started yet, in call order. */
      pending: string[];
    }
  | {
      /** The run answered; its `afterRun` hooks are asked for tasks, again after a crash. */
      phase: "finish";
      run: RunSummary;
    }
  | {
      /** Waiting on the tasks the hooks asked for, which the generation owns; `waiting` holds this checkpoint. */
      phase: "drain";
      answer: EntryId;
      tasks: TaskId[];
    }
  | {
      /** The round is complete; waiting on the tasks its `afterTools` hooks asked for. */
      phase: "afterTools";
      assistant: EntryId;
      tools: TaskId<ToolTaskResult>[];
      tasks: TaskId[];
    }
  | {
      /** The answer is appended and the inputs are open; waiting on the tasks its `onYield` hook asked for. */
      phase: "yield";
      answer: EntryId;
      tasks: TaskId[];
    };
type GenerationResult = { entryId: EntryId };
```

`pi.generation` 是版本 3，从 `{ phase: "prepare", attempt: 1 }` 开始；`migrate` 将较旧记录原样保留。版本 2 保留顺序轮次 `pending` 中未提供工具的调用及其槽位中的 `unoffered` 标记（第 8.5 节），版本 1 Harness 会将其作为无标记的工具任务启动，因此它让版本 2 保持阻塞（`task_too_old`）；下文 `finish` 和 `drain` 阶段也属于版本 2。版本 3 添加 `afterTools` 和 `yield` 阶段。运行的输入位于 `pi.live.run`，而非任务输入。

- `prepare` 用阶段 agent 解析运行第 7.4 节，并解析一次设置。当 agent 没有模型或 `models.getModel()` 不认识它时，任务以 `no_model` 失败。当它以 `overflow` 恢复且其压缩未以 `entryId` 完成时，运行以 `model_error` 失败，detail 为溢出文本。当已提交模型上下文不以用户消息或工具结果结尾（系统消息除外）（它是空的，或以回答结尾，如回答后的 continue）时，在任何 section 渲染或请求发送前运行以 `nothing_to_answer` 失败。只计角色：只有文本的 `length` 回答结束上下文，而带工具调用的回答后面跟着为其调用合成的错误结果（第 2.1 节），因此 continue 回答它们。否则一次提交追加计划的 `pi.system` 条目（若有），并移到 `request`，以新尾部为 `cutoff`、agent 的模型和思考级别以及设置的 stream 选项。这些在此请求尝试中保持固定；重试再次准备。`compacted` 结转到 `request`、`retry`、`poll` 和下一次 `prepare`。
- 在该提交前，当压缩策略（第 8.7 节）启用、模型的 `contextWindow` 为正且 `compacted` 缺失时，`prepare` 检查压缩阈值（第 8.7 节）。估计从已提交模型上下文中条目在 head 标记之后追加（无标记则全部符合）且用量非零的最新助手消息开始：其用量的 pi-ai `calculateContextTokens()`，加上其后每条上下文消息及计划系统消息的 pi-ai `estimateMessageTokens()`。其请求包含该标记，因为 head 只在无请求在途时放置。没有此类消息时，估计每条消息。两个阈值仅在范围选择找到截断时适用。
  - 超过 `contextWindow - reserveTokens`（阻塞阈值）：不追加，一次提交创建由生成拥有、原因为 `threshold` 的压缩，添加其状态，并以 `allSettled` 和检查点 `{ phase: "prepare", attempt, compacted, threshold: true }` 在其上提交 `waiting`。`prepare` 恢复时读取一次压缩结果。若压缩完成（无论有无摘要：无可压缩或拒绝），`prepare` 继续并发送请求。若它失败、故障、被孤立或被直接中止，生成无请求地以 `model_error` 失败，其输入结算为 `unanswered`，detail 为 `Compaction failed: <error>`（中止时为 `Compaction was aborted`）。失败的压缩留下高于阻塞阈值的上下文，此时请求至多没有给回答留空间。
  - 当 `backgroundTokens > 0` 且 `pi.live` 中无压缩状态时超过 `contextWindow - reserveTokens - backgroundTokens`：移到 `request` 的提交还创建由对话拥有、原因为 `threshold` 的后台压缩并添加其状态。生成不等待它。设置的的重试策略在尝试结果分类时读取，因为它管理下一次尝试（第 7.1 节）。
- `request` 和 `poll` 通过 `models.getModel()` 解析检查点的模型；未知模型像 `prepare` 一样以 `no_model` 使任务失败。`request` 在解析模型前转换遗留的部分内容（见下文）。
- `request` 先将中断尝试留在 `pi.live` 中的已提交部分内容转换为中止的 `pi.assistant` 条目，并用延迟提交（第 4.1 节）将 `pi.live.generation` 设为该尝试，该转换使其立即。当此请求在途时宿主死亡（记录的 `restarts`，第 5.4 节），尝试失败：该提交要么在重试策略允许另一次尝试时在 `retry` 处睡眠到 `now + retryDelayMs(policy, attempt)`，`pi.live.generation.retry` 从 `now` 起说明 "宿主在模型回答时停止，第 N 次尝试"，要么将其输入结算为 `unanswered` 并以 `runFailure` 原因 `interrupted` 及该文本结束运行，使任务失败。Close 停止的请求不计数并再次发送（见下文）。fetch 在途的 `poll` 以同样方式计费（"宿主在获取延迟回答时停止"），在其 `pollAt` 之前检查，替换宿主的时钟可能尚未到达：其 `retry` 保留延迟响应并作为下一次尝试再次轮询它，而非发送另一请求；改为结束的运行取消它，如中止处理器所做。睡眠在 `retry` 或 `poll` 中或等待其工具的生成未运行，绝不计费。超过 `restartLimit` 时运行改为以 `restart_limit` 结束（第 5.4 节）。否则它用调用信号、作为 `reasoning` 的思考级别（`off` 时省略）、对话持久化的提供方 `sessionId` 和固定的 `streamOptions`，流式发送到 `cutoff` 的模型上下文，至多每 `settings.progress.partialIntervalMs`（默认 100 ms）提交节流部分内容，延迟（第 4.1 节），因此 Storage 在下一次读取 `pi.live` 的提交中或在 `settings.progress.persistWithinMs` 内获得它们。流式发送前，`beforeRequest` 链可以仅为该请求替换消息。pi-ai 构建提供方请求体后，`beforeProviderRequest` 链可以替换它，同样仅为该请求；pi-ai 每次构建请求体时运行。Close 后，恢复用相同的固定模型、思考级别和 stream 选项重发相同已提交消息，并重跑 `beforeRequest`；崩溃后则改为对该尝试计费（见上文）。
- `afterResponse` 在分类前观察来自 `request` 或 `poll` 的每个终端消息；仍延迟的结果不是终端。
- 分类前，处理器停止部分内容节流并 await 任何在途部分提交，因此没有过期部分在结果后落地。终端消息在一个也清除部分内容的提交中分类：
  - `stop`/`length`：提交前运行 `onYield` 链；首个结果胜出。当结果为 `{ tasks }` 且请求的任务通过下述检查时，提交追加回答、保持 `run` 及其输入开放、记录 `run.yield = { answer, tasks }`、移除 `generation`、不应用边界、将任务创建为生成的子任务，并以 `allSettled` 在 `{ phase: "yield", answer, tasks }` 等待它们；任务从 `run.yield.answer` 读取回答条目，因为钩子在它存在前运行。否则提交追加回答并应用最终边界（第 6 节）。有继续且未选择用户项或 reset 时，它以继续内容追加 `pi.user` 条目、创建后继生成并将 `pi.live.run` 交给它，保持输入开放并将其 `turns` 设为 `0`：每个继续开始的段获得整个轮次预算，限制 `onYield` 循环是扩展的职责（它用 `api.snapshot` 读取 `pi.live.run.turns` 和 `pi.agent.maxTurns`）。无论计数如何链都运行。否则它将运行输入结算为 `done`、移除 `run` 和 `generation`，并为选中的用户项（若有）启动后继运行；丢弃的继续不重试。两者以 `{ entryId }` 完成。继续是否适用在边界放置任何内容之前从 inbox 决定：当 inbox 不持有 steer、follow-up 和 reset 时适用。当阶段 agent 选择 `afterRun` 钩子且无继续适用时，提交改为追加回答、将运行输入结算为 `done`、保持 `run` 及 `inputs: []` 和 `afterRun: { summary }`、移除 `generation`、不应用边界，并以该摘要移到 `finish`，`{ reason: "answer", first, answer, last }`：`first` 是 `run.first`，运行没有时是回答，`answer` 和 `last` 是回答。
  - `toolUse` 且至少有一个工具调用：提交追加助手条目并启动下述工具轮次，在 `tools` 阶段移到 `waiting`。无调用的 `toolUse` 消息像 `stop` 一样分类。
  - pi-ai `isContextOverflow()` 识别的 `error`，且压缩策略（第 8.7 节）启用、`compacted` 缺失、范围选择找到截断：提交追加错误条目、移除 `generation`、创建由生成拥有、原因为 `overflow` 的压缩、添加其状态，并以 `allSettled` 和检查点 `{ phase: "prepare", attempt, compacted, overflow }` 在其上提交 `waiting`；恢复请求不计入重试策略。其他任何溢出（包括第二次）从不重试，像下述不可重试错误一样失败。`stop` 或 `length` 响应从不分类为溢出；下一次阈值检查处理静默溢出。
  - `isRetryableAssistantError()` 接受的 `error`，且设置的重试策略允许另一次尝试（`enabled` 且 `attempt <= maxRetries`，因此 `maxRetries` 计数首次尝试后的重试）：追加错误条目并在 `retry` 处睡眠（第 5.6 节）到 `until = now + retryDelayMs(policy, attempt)`，`pi.live.generation.retry` 为 `{ from: now, at: until, error }`。
  - 其他任何 `error`，或无中止标记的 `aborted`：追加错误条目、将输入以 `model_error` 结算为 `unanswered`、移除 `run` 和 `generation`，并失败。
  - `deferred`：在 `poll` 处睡眠到 `pollAt = now + (handle.pollAfterMs ?? 5000)`。
- `retry` 在退避睡眠到期后运行，以下一次尝试返回 `prepare`，因此退避期间所做的 agent 和设置变更生效。在 `until` 前运行（如更早版本在运行中的 `retry` 阶段内睡眠的记录）时，以相同检查点再次睡眠。
- `poll` 到期后运行并调用 `models.fetchDeferred()`；在 `pollAt` 前运行时再次睡眠。仍延迟的结果睡眠到严格更晚的 `pollAt`；其他任何结果按上述分类。重新打开后消失的模型在轮询到期后以 `no_model` 失败。
- `finish` 用其 `run` 询问 `afterRun` 钩子（第 7.2 节），并在变更线外检查每个请求任务，如同对钩子请求的每个任务（`afterTools`、`onYield`、`afterRun`）：其 kind 必须是已安装且非内置（`pi.*`）的任务，其输入是 JSON，且已安装定义的 `initial()` 必须返回其某个阶段的 JSON 检查点。未通过检查的请求被跳过，并作为请求它的钩子的 `extension_error` 报告；运行绝不因其失败。任务从已安装定义（而非钩子的 token）创建，检查点为 `initial()` 返回的内容，因此 `initial()` 运行一次。一次提交将任务创建为生成的子任务，列在 `run.afterRun.tasks` 中，并以 `allSettled` 在 `{ phase: "drain", answer, tasks }` 提交对其 `waiting`。没有任务时立即结束运行，如 `drain` 所做。`finish` 中崩溃再次运行并再次询问钩子；没有创建任何内容。任务存在后，此运行不再询问钩子，崩溃留下等待和任务恢复。
- `drain` 在每个 after-run 任务终端后运行，无论其结果。一次提交应用最终边界（第 6 节）、移除 `run`、为选中的用户项启动后继运行，并以 `{ entryId: answer }` 完成。
- `yield` 在每个 `onYield` 任务终端后运行。按创建顺序第一个以 `YieldDecision` 完成且其 `continue` 持有有效 `UserInput` 的任务提供继续，其适用方式如钩子的 `{ continue }`：仅当 inbox 不持有 steer、follow-up 或 reset。没有时，运行像 `stop` 回答一样结束（选择 `afterRun` 钩子时为 `finish`，否则最终边界）。一次提交移除 `run.yield` 并执行其一。
- `afterTools` 在每个 `afterTools` 任务终端后运行，并像 `tools` 阶段结束轮次那样结束轮次（第 8.5 节）。任何任务以 `{ terminate: true }` 完成时，轮次像所有调用都请求 `terminate` 的轮次一样结束。既不是缺失（`null`）也不是 `AfterToolsDecision` 的已完成结果作为 `extension_error` 报告并忽略；其他结果忽略。否则任务通过在其终端提交中提交 steer（`whenBusy: "steer"`）回答运行，由轮次边界放置。任务存在前崩溃再次询问钩子；之后恢复等待。
- `finish`、`drain` 和 `yield` 像每个阶段一样检查重启计数（第 5.4 节）。达到上限时运行以回答 `completed` 结束，不含其任务、不含 `runFailure`、不含最终边界，因此排队项保持排队如失败运行后；调度器将其报告为 `task_interrupted`；在 `yield` 中其输入以回答结算为 `done`。在 `afterTools` 中上限像 `tools` 中一样以 `restart_limit` 结束运行。
- 中止处理器在模型已知时于 `poll` 调用 `models.cancelDeferred()`（失败被报告），转换已提交部分内容，将输入以 `aborted` 结算为 `unanswered`，移除 `run` 和 `generation`，并以 `aborted` 结束。在 `finish` 和 `drain` 中运行已回答：处理器在 after-run 任务终端后运行（第 5.5 节）、移除 `run`，不记录 `runFailure`；输入保持 `done`。在 `yield` 中它也已回答：处理器以 `run.yield.answer` 将输入结算为 `done`。

`onYield` 任务和 `afterRun` 任务不同时刻。`onYield` 任务在输入仍开放时决定回答是否成立：一个决定者胜出，并可在同一次运行中将智能体送回工作。`afterRun` 任务在输入结算为 `done` 后运行，仅在无继续适用时，每个钩子的任务拼接，它们只能启动新工作。

工具轮次在追加工具调用回答的提交中开始：

1. 用 pi-ai `getCurrentTools()` 从到 `cutoff` 的已提交模型上下文重放提供的工具：`request` 已持有它，`poll` 再次推导。
2. 每个调用获得由生成拥有的 `pi.tool` 任务，按调用顺序，输入 `{ assistant, callId }`，对未提供工具的调用另带 `unoffered: true`（槽位上也带），其不解析名称地结算 `tool_unavailable`（第 8.4 节）。当轮次开始时读取的设置的 `toolExecution` 为 `sequential`，或任何提供的被调用工具（按工具任务解析方式从阶段 agent 解析，第 7.3 节）具有 `executionMode: "sequential"` 时轮次顺序执行：此时只有第一个调用立即获得任务，其余在 `pending` 等待。否则每个调用立即获得任务并并行运行。检查点的 `tools` 列出迄今创建的任务，每个启动的顺序调用增长一个，而 `pending` 缩小。
3. 生成以 `allSettled` 和 `tools` 检查点在其工具任务上提交 `waiting`（第 8.5 节）；`pi.live.run` 与它保持。
4. `pi.live.tools` 接收轮次的槽位（第 8.2 节），`generation` 移除，`pi.live.run.turns` 增长一；没有 `first` 的运行以工具调用回答为首条目。

输入和 continue 提交以这些原因之一结算为 `unanswered`：`no_model`、`model_error`（detail：提供方错误文本）、`nothing_to_answer`、`turn_limit`（detail：轮次计数，第 8.5 节）、`aborted`、`faulted`（detail：错误消息）或孤立阻塞原因（第 5.4 节）。故障和孤立结算像中止处理器一样将已提交部分内容转换为中止的 `pi.assistant` 条目。

### 8.4 工具

```ts
type ToolTaskInput =
  | { kind: "model"; assistant: EntryId; callId: string }
  | { kind: "nested"; parent: TaskId; parentCallId: string; key: string; call: ToolCall; progress?: false };
type ToolTaskCheckpoint =
  | { phase: "call" }
  /** Intent: `execute()` runs in the phase that commits it; reached as a phase only by recovery. */
  | { phase: "execute"; arguments: JsonObject; replay: "safe" | "unsafe"; wake?: WakeReason; checkpoint?: JsonValue }
  /** The call is parked; its `sleeping` or `waiting` state holds this checkpoint. */
  | { phase: "parked"; arguments: JsonObject; replay: "safe" | "unsafe"; checkpoint?: JsonValue };
type ToolTaskResult = { kind: "model"; entryId: EntryId; control?: ToolControl } | { kind: "nested" };
```

`pi.tool` 是版本 5，从 `{ phase: "call" }` 开始；`migrate` 为版本 1 输入添加 `kind: "model"`，保留版本 2 输入（版本 3 添加 `unoffered`）和较旧检查点（版本 4 添加 `parked` 和 `execute` 的可选字段；版本 5 添加嵌套输入的 `namespace` 和检查点的 `tool`），读者将无 `kind` 的终端结果视为模型发起调用的。标记 `unoffered` 的调用不解析任何工具：`call` 将其结算为 `tool_unavailable`，中止处理器也如此。模型发起调用的输入保持小，因为终端记录保留它；调用从助手条目读取。嵌套调用（第 7.3 节）携带其调用（没有条目持有它），并不同地结算：其结果提交记录结果的 `usage`（第 8.6 节），将供程序使用的结果写入调用方的 `NestedCallDoc`（第 7.3 节），到达 intent 时带调用最终参数的 `subject()`（第 7.3 节 "Subjects"），将其嵌套槽位标记 `done` 及摘要，不追加条目，并以 `{ kind: "nested" }` 结束；`control` 不适用。下文 `{ entryId }` 是模型发起调用的结果。

- `call` 用 `runtime.entry()` 读取调用，在阶段 agent 的 `tools` 中解析工具（第 7.3 节），用 pi-ai `validateToolArguments()` 校验参数，运行 `beforeTool` 链并再次校验（第 7.3 节）。链的 `sleep` 将调用挂起在其门处：一次提交将槽位设为 `sleeping` 并在 `{ phase: "call" }` 提交 `sleeping`，每次唤醒从头再次运行 `call`（第 7.2 节）；提交拒绝的 sleep 像 block 一样以 `invalid_park` 结束调用。否则延迟提交将槽位设为 `running`；然后一次提交记录 intent：它以最终参数和工具的重放策略移到 `execute`。崩溃后槽位可能仍显示 `pending` 而任务检查点为 `execute`；安全重跑再次将其设为 `running`。同一处理器执行工具、运行 `afterTool` 链并提交结果；它在执行前立即用 `HarnessOptions.env` 构建 `api.env`（第 2.2 节）。不解析的工具、无效参数或 block 改为在相应错误结果上运行 `afterTool` 链并提交它，无 intent。
- 当 `execute()` 返回 `ToolPark`（第 7.3 节）时，处理器关闭调用的嵌套调用接纳并让已接纳提交落地，停止进度节流，并 await 在途提交。一次提交随后存储最新缓冲 details 和 diagnostics（结算待定 `details()` promise）、将槽位设为 `sleeping` 或 `waiting` 并清除其输出、写入检查点 `parked`，并提交挂起的 `sleeping` 或 `waiting` 状态。违反规则的挂起改为结算 `invalid_park` 结果并以 `failed` 结束。当挂起提交因调用其间被标记中止而拒绝时，调用以 `api.checkpoint` 设为挂起检查点、在仅 Harness 的 close 取消的上下文中运行 `cancel`，然后结束。挂起未存储，因此在该 `cancel` 完成前崩溃使调用留在 `execute`：首次运行（无 `wake`）中止处理器不运行 `cancel`，工具自身幂等键是到达其工作的唯一方式（第 12 节）；唤醒运行以先前存储挂起的检查点运行 `cancel`。
- `parked` 在保留唤醒调用时运行，带其 `wake`。它像 `call` 一样解析工具；不再解析的工具结算 `tool_unavailable` 结果而不 `cancel` 并以 `failed` 结束，因此调用拥有的工作（已无东西监督）被中止，失败被报告。否则它提交 intent：`execute`，带参数、当前重放策略、wake 和检查点，并由延迟提交将槽位设为 `running`，在同一处理器中执行带 `api.wake` 和 `api.checkpoint` 的 `execute()`：结果结算调用，挂起再次挂起它。代码模式在其脚本只等待挂起嵌套调用时以此方式挂起，其唤醒的 `execute()` 重放脚本（第 7.6 节）；该重放期间崩溃留下带 wake 的 `execute`，重放安全重跑再次重放。
- `execute` 仅由恢复到达。当存储策略和当前策略（按 `call` 中解析）都为 `safe` 时，它用存储参数、wake 和检查点再次执行，无 `beforeTool`，并像 `call` 一样结算；重跑清除槽位的运行输出，以及其 details 和 diagnostics，除非运行被唤醒。否则在运行被唤醒（存储的 `wake` 已设置）时先运行 `cancel`，然后从槽位的持久部分输出、details 和 diagnostics 提交 `interrupted` 错误结果（在 `afterTool` 链后），并以 `{ entryId }` 结束为 `failed`。Close 和崩溃都留下 `execute`，因此重放不安全运行绝不重复。无论哪种方式，被截断 `settings.restartLimit` 次的任务以 `restart_limit` 结果结束（第 5.4 节），也在链后。
- 结果提交限制内容、追加诊断块（第 7.3 节）、追加一个 `pi.tool-result` 条目，带 `model: [{ role: "toolResult", toolCallId, toolName, content, details, isError, durationMs, timestamp }]` 和 `data: { diagnostics }`、将槽位标记 `done`，并以 `{ entryId, control }` 完成。`isError` 结果仍完成。任务写入的每个结果（及其嵌套结果和槽位摘要）的 `durationMs` 是从任务 `startedAt` 到结果提交在 Harness 时钟上的跨度：包括门等待、挂起、崩溃停机时间和重跑。没有 `startedAt` 的较早版本记录获得最后一次尝试中 `execute()` 的耗时，未执行时无值。
- 来自 `execute()` 或 `HarnessOptions.env` 构建其环境的抛出成为 `tool_error` 结果，任务以 `{ entryId }` 结束为 `failed`；调用被发信号后则传播。以 `failed` 结束如同 `aborted` 记录取消意图（第 5.4 节），因此调用拥有的对话（已无东西监督）被中止。返回的 `isError` 结果仍完成，其调用拥有的工作存活。无论哪种方式运行带着结果条目继续。工具任务在提交其结果时其拥有对话仍有普通工作时持有 `completing`，结果条目已写入（第 5.5 节）；生成仅在工具任务终端后恢复。
- 中止处理器在检查点为 `parked`，或带 `wake` 的 `execute`（被截断的唤醒运行、在 `execute()` 进入前被中止或在重启后被标记中止）时，在每次尝试先运行 `cancel`；对不再解析的工具报告调用未取消。然后它从槽位的持久部分输出、details 和 diagnostics 在 `afterTool` 链后提交 `aborted` 错误结果，并以 `{ entryId }` 结束为 `aborted`。重启标记的消息命名调用所在阶段：在 `execute` 中中断、在 `parked` 中挂起、在 `call` 中未开始。挂起的 `cancel` 持有 Stop，如缓慢的 `afterTool` 一样。调度器使中止处理器被截断 `restartLimit` 次的任务故障且无结果（第 5.4 节），因此其运行的最后一次尝试（在 `restartLimit - 1` 次重启时）跳过链。
- 每次运行 `execute()` 以空输出开始；details 和 diagnostics 跨挂起及其下一次运行留在槽位中，下一次运行添加到它们，因此省略 `details` 的结果获得最新值，结果的 diagnostics 是槽位的。`progress: false` 的嵌套调用不向其槽位写任何内容，因此没有结转。`beforeTool` 在 intent 前运行，intent 提交后永不再运行；`afterTool` 在最终结果上运行；两者都看不到挂起。
- 任务写入的每个结果都经过 `afterTool` 链：槽位在结果提交前读取（钩子在提交外运行），工具不运行时不变。Harness 自己写入的结果随后用工具的输出限制（未解析时为默认值）限制，当丢弃内容时获得截断诊断（槽位的截断诊断仅在钩子保留其输出时保留），并失去任何 `structuredOutput`，例外是链转为成功的嵌套调用将获得其有界输出作为值，如同无 schema 工具的成功（除非工具声明 schema，第 7.3 节）；`control` 仅在任务完成时适用。一旦任务重启超过 `settings.restartLimit`，链不再运行，因为它可能是持续截断任务的原因。没有工具任务写入的结果从不经过它：顺序轮次从未启动调用的生成 `aborted` 结果（第 8.5 节）、嵌套调用的后备结果（第 7.3 节）以及上下文中合成的缺失结果（第 2.1 节）。

### 8.5 工具轮次

生成在其等待的每个工具任务终端后于 `tools` 阶段恢复。在仍有调用留在 `pending` 的顺序轮次中，一次提交创建下一个调用的拥有工具任务，并以更短的 `pending` 再次等待它。否则它用来自 `pi.live.tools` 槽位的轮次结果条目询问 `afterTools` 钩子。它们请求任务时，一次提交将任务创建为生成的子任务，并以 `allSettled` 在 `{ phase: "afterTools", assistant, tools, tasks }` 等待它们（第 8.3 节），任务终端后在那里结束下述轮次。否则，以及在该阶段中，它用 `runtime.getTask()` 读取工具记录并提交一次：

- 它为每个 `addTools` 名称编辑对话存储的 `pi.agent` 的 `tools` 和 `modelTools`：数组在未持有该名称时追加它，`{ remove }` 失去该名称。未设置的 `tools` 已启用每个工具，不为其写任何内容。未设置或对象形式的 `modelTools` 也将名称追加到其 `add`，这加载延迟工具且对其他工具无影响。写入名称时不咨询 registry，因此现在未注册的工具在再次注册后被提供。下一次准备在工具解析且模型可调用时提供该工具。
- 任何结果请求 `handoff` 时，它先按调用顺序追加最后一个的 `pi.reset` 条目，并将边界的活跃范围起点推进到它，因此下述边界在其写入和用户项放在交接文本之后，以更早条目为目标的排队 head 写入过期。
- 轮次每个结果都请求 `terminate`，或 `afterTools` 任务以 `{ terminate: true }` 完成时，它将运行输入以工具调用回答结算为 `done`、移除 `run` 和 `tools`、应用最终边界。阶段 agent 选择 `afterRun` 钩子时，它改为保持 `run` 并移到 `finish`（第 8.3 节），`{ reason: "terminate", first, answer, last }`：`answer` 是工具调用回答，`last` 是轮次结果条目与交接 reset 中最新的；最终边界等待运行结束。
- 否则，当运行的 `turns`（在启动轮次的提交中计数）达到阶段 agent 的 `maxTurns` 时，运行作为失败运行结束（第 6 节）：其输入以 `turn_limit` 结算为 `unanswered`（detail：计数），`runFailure` 记录它，`afterFailedRun` 决定排队项，生成仍以 `{ entryId }` 完成。Continue 在轮次结果上恢复它（第 6 节）。
- 否则它移除 `tools` 并应用 `postTools` 边界。该边界放置了排队 reset 时（它胜过在其之前写入的 handoff），运行输入以 `reset` 结算为 `unanswered`，选中的用户项启动后继运行（第 6 节）。否则选中的 steer ID 加入 `pi.live.run`，它创建下一个由对话拥有的生成并将运行交给它；交接后，该生成在新上下文中准备和请求。

它以工具调用回答的 `{ entryId }` 完成。其中止处理器仅在其工具任务终端后运行（第 5.5 节）。对每个仍在 `pending`（从未启动）的调用，它追加 `aborted` 错误结果（`unoffered` 的为 `tool_unavailable`），无 `afterTool`；已启动且任务故障或被孤立的调用保持其 `done` 槽位而无条目（第 8.2 节）。然后它将输入以 `aborted` 结算为 `unanswered`、移除 `run`、`generation` 和 `tools`，并以 `aborted` 结束。因此对生成的 `abortTask()` 中止其整个轮次。

### 8.6 用量

```ts
type UsageState = {
  /** Assistant entries and compaction summarization attempts, keyed `provider/modelId`. */
  models: Record<string, Usage>;
  /** Tool results, keyed by tool name; their usage has no model identity. */
  tools: Record<string, Usage>;
};
```

| 字段 | 值 |
|---|---|
| kind | `pi.usage` |
| version | `1` |
| scope/history/fork | conversation、`latest`、`initial` |
| `initial()` | `{ models: {}, tools: {} }` |
| checkpoint | 每次变更时完整 base |
| view mount | `docs["pi.usage"]` |
| created | 随每个 Harness 对话创建（第 2.2 节） |`pi.usage` 是对话自身支出的账本。每个 `pi.assistant` 条目的内置写入者在其消息自己的 `provider/model` 下将其消息的 `usage` 加入 `models`，每个带 `usage` 的 `pi.tool-result` 条目写入者在同一提交中将其加入 `tools`，带 `usage` 的嵌套调用结果提交（第 7.3 节）也如此。压缩任务的每次摘要尝试在分类其响应的提交中将其响应的 `usage` 加入 `models`（第 8.7 节）；该支出没有条目，无论摘要被放置、失败还是过期结束。失败和中止的尝试计数。Fork 从零开始，因此没有支出被计两次。`Harness.usage()` 将每个对话的文档加总到 Session 总计；其他总计（如所有权子树）是应用对 `scanConversations()` 的加总。没有东西跨对话存储总计。

### 8.7 压缩

```ts
type CompactionReason = "manual" | "threshold" | "overflow";
type CompactionInput = { reason: CompactionReason; instructions?: string };
/** The pinned summarization request. */
type SummaryRequest = {
  attempt: number;
  model: ModelRef;
  thinkingLevel: ModelThinkingLevel;
  streamOptions: ConversationStreamOptions;
  maxTokens: number;
  /** Newest entry of the context the range was selected from. */
  tail: EntryId;
  /** First entry kept verbatim; the summary's `head`. */
  firstKept: EntryId;
};
type CompactionCheckpoint =
  | { phase: "select" }
  | ({ phase: "summarize" } & SummaryRequest)
  | ({ phase: "retry"; until: number } & SummaryRequest);
/**
 * `entryId` of a blocking compaction's summary, or the `submissionId` of a conversation-owned compaction's summary
 * write; both absent when nothing was compacted.
 */
type CompactionResult = { entryId?: EntryId; submissionId?: SubmissionId };
```

`pi.compaction` 是版本 1，从 `{ phase: "select" }` 开始。压缩用摘要条目替换模型上下文的旧前缀，其 `head` 是首个保留条目（第 2.1 节）。原始历史留在存储中。有三种启动方式；任务相同，仅所有权和放置不同：

| 启动者 | 拥有者 | 后台 | 生成等待 | 放置 |
|---|---|---|---|---|
| `Conversation.compact()` | 对话 | 否 | 否 | 写入提交记录 |
| 生成高于后台阈值 | 对话 | 是 | 否 | 写入提交记录 |
| 生成高于阻塞阈值，或溢出 | 生成 | 否 | 是 | 直接追加 |

只有阻塞压缩在对话运行等待它时运行。其他从不接管运行控制：对话在它们摘要时继续工作，其摘要像任何被动写入一样放置：在已回答且等待其 after-run 任务的运行中（第 8.3 节），在结束它的边界处放置。压缩彼此不协调；多个可同时运行，第 6 节在它们的摘要之间决定。

**策略。** 每个读者为对话的 `AgentState.compaction` 及其所代表的模型逐字段解析 `CompactionPolicy`，来自首个设置该字段的层：对话的 `modelOverrides` 条目、设置的 `modelOverrides` 条目、对话自身字段，然后是基于默认值的设置策略。模型特定的值胜过通用值，同一层中对话胜过 harness。一个例外：当对话的 `modelOverrides` 条目未设置 `enabled` 时，对话自身的 `enabled: false` 胜过设置的条目，因为为对话关闭压缩不取决于模型。

```text
settings      { keepRecentTokens: 20000, modelOverrides: { "local/small-32k": { keepRecentTokens: 8000 } } }
conversation  { keepRecentTokens: 60000 }
large/1m      keepRecentTokens 60000 (conversation's own field)
local/small-32k  keepRecentTokens 8000 (settings' model override beats the conversation's general field)
conversation  { enabled: false }: no threshold or overflow compaction on any model, even one whose settings entry sets enabled: true
```

**范围选择**是 `ContextView` 的纯函数，其 `contributions` 给出范围内每次编辑后每个活跃条目的模型消息（第 2.1 节规则 4 和 9），包括由更早范围内标记携带的编辑，以及已解析的 `keepRecentTokens`。

1. 截断候选是以用户或助手消息开头的非标记条目。工具结果和系统条目从不是候选，因此保留的助手消息保留其工具结果。用户条目在其之前的助手的调用结果跟在其后、下一个助手之前时也不是候选（第 2.1 节规则 7）。
2. 从最新到最旧遍历非标记条目，累加每个贡献的 pi-ai `estimateMessageTokens()`。在总和首次达到 `keepRecentTokens` 的条目处，截断是对话记录顺序中该条目处或之后的第一个候选，其后无候选时是最新候选。
3. 总和从未达到 `keepRecentTokens`，或截断前没有非标记条目贡献模型消息时，无可压缩内容。

被摘要的条目是 head 标记（若有）后跟截断前的非标记条目。它们的消息是其贡献，按第 2.1 节规则 7 和 8 排序，因此更早的摘要与其后的历史一起再次被摘要。上下文小于 `keepRecentTokens` 时不压缩任何内容，因此在 `contextWindow - reserveTokens` 低于它的窗口中，溢出可能先于任何阈值压缩到来。

```text
1 user   2 assistant (read)   3 tool result, 30k tokens   4 assistant   5 user   6 assistant
keepRecentTokens 20k: the walk from 6 reaches 20k at 3; the first candidate at or after 3 is 4.
The summary covers 1-3; the model context becomes [summary, 4, 5, 6].
```

阶段：

- `select` 取阶段 agent 解析、解析一次设置，并捕获已提交上下文。当 agent 没有模型或 `models.getModel()` 不认识它时，任务以 `no_model` 失败。无可压缩内容时以 `{}` 完成。否则 `beforeCompact` 钩子（第 7.2 节）以待摘要条目和消息运行；首个决定胜出。`{ kind: "decline" }` 以 `{}` 完成，`{ kind: "summary", summary }` 如下文所述在同一提交中放置。无决定时，一次提交移到 `summarize`，带尝试 1、agent 的模型和思考级别、设置的 stream 选项、`maxTokens` = `min(floor(0.8 * reserveTokens), model.maxTokens)`（模型值仅当为正时）、捕获的尾部，以及作为 `firstKept` 的截断。
- `summarize` 从不可变的 `tail` 处上下文再次推导被摘要消息，并将其序列化为文本：`[User]: ...`、`[Assistant]: ...`、`[Assistant tool calls]: name(key=json, ...)` 和截断到 2000 字符的 `[Tool result]: ...`；系统消息和思考省略（重放的思考通常不是活跃上下文的一部分，因此可能使请求大于它所摘要的上下文）。请求无工具、两条消息：带内置摘要系统提示词的系统消息，以及带 `<conversation>` 标签中序列化文本后跟内置摘要提示词的用户消息，输入有 instructions 时还有 `Additional focus: <instructions>`。它使用固定的思考级别作为 `reasoning`、对话持久化的提供方 `sessionId` 和不带 `deferred` 的固定 stream 选项，`cacheRetention: "none"` 和固定的 `maxTokens`。Codex 等提供方可能在禁缓存时抑制该身份。恢复重发相同请求，直到任务连续被截断 `restartLimit` 次（第 5.4 节）。响应在一个将其 usage 加入 `pi.usage`（第 8.6 节）的提交中分类：
  - `stop` 且文本非空、无工具调用：文本是摘要，如下文放置。
  - `isRetryableAssistantError()` 接受的 `error`，且分类时读取的设置的重试策略允许另一次尝试：在 `retry` 处睡眠（第 5.6 节）到 `until = now + retryDelayMs(policy, attempt)`，并设置状态的 `attempt` 和 `retry`（`from: now`、`at: until`）。
  - 其他任何情况，包括留下不完整摘要的 `length` 停止：以 `model_error` 失败。
- `retry` 在睡眠到期后运行，以下一次尝试和相同固定请求返回 `summarize`；在 `until` 前运行时再次睡眠。

内置提示词是编码 agent 的结构化检查点格式。提示词还要求模型在对话开头结转更早的摘要。

**放置。** 摘要条目是

```ts
{
  kind: "pi.compaction",
  head: firstKept,
  model: [{ role: "user", content: [{ type: "text", text: wrapped }], timestamp: now }],
  data: { reason },
}
```

其中 `wrapped` 是 `"The conversation history before this point was compacted into the following summary:\n\n<summary>\n"`、摘要，以及 `"\n</summary>"`。放置它的提交还移除任务的状态、移除 `pi.live.compactionFailure`，并提交任务的 `completed` 结果：

- 阻塞压缩直接追加条目并以 `{ entryId }` 完成。其生成持有运行并等待，因此没有其他东西写对话。
- 对话拥有的压缩以请求 ID `compaction:<taskId>` 将条目接纳为写入提交记录，完全遵循第 6 节：inbox 为空的空闲对话立即追加或结算 `stale`；有排队项的空闲对话中它排队并运行最终边界；忙碌对话中它排队到下一边界。它以 `{ submissionId }` 完成，从不等待排队放置；`Harness.submission()` 观察放置。

下一次生成的准备找到 head 标记而没有其后的 `pi.system` 条目，并写入完整系统基线（第 7.4 节）。

**取消。** 中止处理器移除任务状态并以 `aborted` 结束；不写条目。被中止或崩溃截断的尝试没有已提交响应，因此其 usage 不计数。手动压缩是其对话的普通工作：`Conversation.abort()` 中止它。后台压缩在其中存活，仅通过 `abortTask()` 或 `Conversation.abort(context, { background: true })` 停止。阻塞压缩随其生成在中止处理器运行前被中止（第 5.5 节）。已排队的摘要是写入提交记录：对话中止保留它，`Submission.abort()` 撤回它。

**失败。** 使压缩失败（`model_error`、`no_model`）的提交移除其状态并将 `pi.live.compactionFailure` 设为其任务、触发器和错误消息，替换更早的失败；对调度器使其故障或孤立的压缩，Harness 清理做相同的事，带故障消息或孤立原因。只有产生摘要的压缩移除它；被中止或发现无可压缩内容的压缩保留它。

当阻塞压缩结束时无 `entryId`，溢出生成以 `model_error` 失败。阈值生成在压缩完成（发现无可压缩或拒绝）时仍发送请求，在压缩失败、故障、孤立或被直接中止时以 `model_error` 失败（第 8.3 节）。

### 8.8 运行结束

运行恰在一提交中结束：该提交移除 `pi.live.run` 且不将其交给另一生成。该提交结算运行输入（为 after-run 任务持有的运行已为 `done`），未回答时记录 `runFailure`，并记下运行的 `RunEnd`。每种结束：

| 结束 | `RunEnd` | 写入者 |
|---|---|---|
| 最终回答，也在 `onYield` 任务让其成立后 | `answered`、`answer` | 生成（`request`、`poll`、`yield`） |
| 调用或 `afterTools` 任务都请求 terminate 的轮次 | `answered`、`terminate` | 生成（`tools`、`afterTools`） |
| 上述任一为 `afterRun` 任务持有，在它们终端或无任务后 | 如回答时 | 生成（`finish`、`drain`） |
| 持有或让出的运行被中止、故障、孤立或截断 `restartLimit` 次 | 如回答时，带 `cut` | 生成的中止处理器或上限；调度器清理（第 5.4 节） |
| `model_error`、`no_model`、`nothing_to_answer`、`interrupted`、`restart_limit`、`turn_limit`、`reset` | `unanswered` | 生成（第 8.3、8.5 节） |
| `aborted` | `unanswered` | 生成的中止处理器；对截断 `restartLimit` 次的调度器清理 |
| `faulted`、`orphaned` | `unanswered` | 调度器清理（第 5.4 节） |

不是运行结束：`onYield` 继续、运行从工具轮次交给下一生成（交接后也如此），以及空闲时放置的 reset 或写入。生成被阻塞的运行在被中止（作为 `orphaned`）前不结束。

`onRunEnd` 钩子观察结束。Harness 为每个运行结束调用它们一次，带其 `RunEnd`，在发布结束提交的 Session 所在进程中：

- **何时：** 该提交发布后一个微任务，在其宿主观察者（`observeCommits()`）前，在它解析的等待继续（`Submission.wait()`、`commit()`）前，在任何更晚提交发布前。对话的更晚运行（包括结束提交启动的）在此之前不运行任何阶段，因此其首个钩子（`beforeRequest`）在之前运行结束之后，一个对话的结束按运行结束顺序到来。
- **谁的：** 对话截至结束提交所选择的扩展（其存储的 `pi.agent` 扩展）的钩子，调用时对照 registry 和设置解析，按扩展顺序。提交的每个结束都在调用任何钩子前解析：registry 回调（快照或其 `installed()`、`extension()` 查询）或设置回调此时抛出则一次报告为 `host_error`，该提交的结束不调用任何钩子。
- **如何：** 每个钩子立即启动且从不 await，因此缓慢或挂起的钩子不延迟下一个钩子、更晚结束、运行、空闲等待或 close。抛出或拒绝报告为 `extension_error`，带扩展和对话，并忽略；上下文已中止（close 时）后的拒绝不报告，同步抛出总是报告。钩子获得已提交读取的 `RunEndApi` 和 Harness 的上下文，其信号在 close 开始时中止。它不返回也不改变任何内容：必须持久的工作是任务，如 `afterRun` 所请求。
- **进程存活期间恰好一次，总体至多一次：** 运行在一提交中结束，Harness 当且仅当该提交被发布时调用钩子。不为调用存任何内容。在持久前失败的提交，或因 Session 失败而从未发布的提交不调用任何内容。在结束提交已存储之后、该微任务之前停止（崩溃、驱逐、重置）的进程不调用，之后也没有进程为该运行调用。close 前接纳的提交在 close 期间发布并调用其钩子，上下文已中止。
- **崩溃、close 和重启：** 被崩溃或 close 截断的运行未结束；它在重新打开并运行它的进程中结束（重发或重试后回答、`interrupted`、`restart_limit` 等），该进程调用钩子一次。
- **Continue 和后继运行：** continue 启动带自己结束的新运行，其 `first` 是失败运行的；失败运行的结束在其失败时报告。结束提交启动的运行（排队输入或 `afterFailedRun: "continue"`）有自己结束，在首个后报告。
- **Reset：** 在工具轮次放置的排队 reset 以原因 `reset` 将运行结束为 `unanswered`；其 `last` 是 reset 前运行的最新条目。

`RunEnd.taskId` 是运行结束时持有它的生成，每个运行结束唯一。`first` 和 `last` 限定运行历史，供 `api.entries({ minEntryId: first, maxEntryId: last })`，其中也持有其他条目，如仅显示的写入。持有的运行报告其回答时记录的摘要。更早版本持有的运行没有记录摘要，则从生成检查点取得：在 `finish` 中是整个摘要，`finish` 创建任务时也记录它；在 `drain` 中只有回答，因此结束报告原因 `answer` 及作为最后条目的回答，对 `terminate` 轮次也如此（检查点不再保留更多）。持有结果（第 5.5 节）不保留检查点：此类更早持有运行在其拥有的工作仍存活时生成故障，调度器最终提交中两者皆无地结束，因此 `unanswered` 原因 `faulted`。

## 9. 文档观察与 Chord

### 9.1 Watch

Durable 仅通过 watch 暴露已提交状态：Chord 的 `WatchHandle` 及其结束类型 `WatchEnd`，由 `@earendil-works/chord/watch` 导出（Durable 重导出两者）：

```ts
type WatchEnd =
  | { readonly kind: "stopped" | "aborted" | "ended" }
  | { readonly kind: "listener_error"; readonly error: Error }
  /** The source failed for good; for Durable, what failed the Session, usually a storage error (section 10.1). */
  | { readonly kind: "failed"; readonly error: unknown };

/**
 * One listener call: the newest value, the ops from the previous value, and a retirement since the previous value
 * call; or a failure the source may recover from, after which the watch stays open. Durable sends no `failed` call.
 */
type WatchCall<T> =
  | { readonly kind: "value"; readonly value: T; readonly ops: readonly Op[]; readonly retired: boolean }
  | { readonly kind: "failed"; readonly error: unknown };

interface WatchHandle<T> {
  /** Acquisition revision before start; latest delivered immutable revision afterward. */
  readonly value: T;
  /** Installs the sole serialized asynchronous listener. */
  start(listener: (call: WatchCall<T>, context: Context) => Promise<void>): void;
  /** Idempotently stops future callbacks and returns this watch's terminal result. */
  stop(): Promise<WatchEnd>;
  /** Settles when the watch terminates; an already-running callback remains caller-owned. */
  readonly closed: Promise<WatchEnd>;
}

type DocumentWatch<T extends JsonObject> = WatchHandle<Readonly<T>>;

interface DocumentObserver {
  watchDoc<T extends JsonObject>(token: SessionDocToken<T>, context: Context): Promise<DocumentWatch<T> | undefined>;
  watchDoc<T extends JsonObject>(token: ConversationDocToken<T>, conversationId: ConversationId, context: Context): Promise<DocumentWatch<T> | undefined>;
  watchDoc<T extends JsonObject>(token: TaskDocToken<T>, taskId: TaskId, context: Context): Promise<DocumentWatch<T> | undefined>;
  watchDoc<T extends JsonObject, I extends JsonValue>(token: SessionDocFamilyToken<T, I>, key: string, context: Context): Promise<DocumentWatch<T> | undefined>;
  watchDoc<T extends JsonObject, I extends JsonValue>(token: ConversationDocFamilyToken<T, I>, conversationId: ConversationId, key: string, context: Context): Promise<DocumentWatch<T> | undefined>;
  watchDoc<T extends JsonObject, I extends JsonValue>(token: TaskDocFamilyToken<T, I>, taskId: TaskId, key: string, context: Context): Promise<DocumentWatch<T> | undefined>;
}
```

watch 以首个适用结束结束一次，按 `kind` 标记：`stopped` 由 `stop()`；`aborted` 当其获取 `Context` 被中止；`ended` 当其观察对象的拥有者结束（Session 关闭，或任务文档的任务变为终端）；`listener_error` 当其监听器抛出或拒绝；`failed` 当 Session 失败。Durable 的失败是最终的，因此 Durable watch 只得到 `value` 调用；Chord 对可恢复源的 `failed` 调用从不出现。

watch 获取从不创建；缺失查找返回 `undefined`。文档 watch 从获取时发现的化身开始跟随其地址（kind、scope 和 key）。退役不结束它：下一次调用带 `retired` 设置，带 watch 获得的最后一个值且无操作（Durable 没有缺失文档的值；`null` 从不出现）。改变文档并使其退役的提交只发布退役，因此该调用携带提交前的值，而不是随退役存储的内容。之后在该地址创建的文档作为新化身的根替换 `[["r", value]]` 到达，与待处理内容折叠，因此一次调用可报告退役并携带下一化身：

```text
commit: retireDoc(StateDoc); doc(StateDoc).value = 10
call:   { kind: "value", value: { value: 10, ... }, ops: [["r", { value: 10, ... }]], retired: true }
```

任务文档在任务变为终端时退役且永不再次创建，因此任务文档的 watch 获得该提交的退役作为最后一次调用，该调用返回后以 `ended` 结束。直到那时 Session close 或失败立即结束它，丢弃尚未投递的退役，如同从未启动的 watch。被永久退役的 session 或 conversation 文档的 watch 保持到被停止、其上下文被中止或 Session 结束；其地址缺失时不固定任何内容。

Session close 在其封存时结束每个 watch：watch 保持最后值，不接收 close 期间结算提交的任何帧。

终止丢弃 watch 持有的对其源的每个引用：其监听器、其订阅及分离、报告和替换的闭包，以及其中止钩子。仍被引用的已停止 watch 只保持最后值存活，绝不保持 Session 或监听器；已在运行的回调保持所需直到结算。watch 独立于已加载 tracker 缓存保留不可变修订。Reopen 创建新 watch 生命周期。

获取在 Session 线上原子地捕获值并注册后续提交：获取值包含获取前的每个提交，每个更晚提交缓冲到 `start()`。这防止值与被基于更新未见修订的操作配对。

**观察者。** Watch 用于应用代码。必须与 Durable 内存同步变化的适配器（如 Durable 视图上的 Chord 源）改为附加同步观察者；每个 watch 都构建于其上：

```ts
/** The shapes of Chord's watch: `advance` gets a `WatchCall` (always a `value` call), `end` a `WatchEnd`. */
type Observer<T> = {
  advance(call: WatchCall<T>, context: Context): void;
  end(end: WatchEnd): void;
};
type Observation<T> = { readonly value: T; detach(): void };

interface Session {
  observeDoc<T extends JsonObject>(token: SessionDocToken<T>, observer: Observer<Readonly<T>>, context: Context): Promise<Observation<Readonly<T>> | undefined>;
  // ... and the other five scopes (section 3.3), the observer before the context
}
interface Harness {
  observeConversation(id: ConversationId, observer: Observer<ConversationView>, context: Context, window?: ConversationWindow): Promise<Observation<ConversationView>>;
  observeTaskGraph(observer: Observer<TaskGraph>, context: Context): Promise<Observation<TaskGraph>>;
}
```

附加像获取 watch 一样，在 Session 线上原子地工作：observation 的 `value` 包含此前每个提交，`advance` 获得 watch 会获得的每个更晚变更，未折叠，随着内存采纳它们：对已存储提交在其发布时（第 4 节），对延迟提交在内存采纳它时、其存储前（第 4.1 节）。一个提交给视图或图至多一次调用，给文档观察者每个其地址变更加一次调用：使文档退役并再次创建的提交给两次调用，退役然后新化身的 `[["r", value]]`。任务图也在无提交时推进，当 registry 变更或失败的迁移改变任务的 `blocked` 原因（第 9.4 节）：该调用在 Session 线上运行，在任何提交的发布之外，带自己的上下文。文档观察者像文档 watch 一样跟随其地址，`observeDoc()` 对缺失者返回 `undefined`。`end` 到来一次：当 Session 关闭（`failed` 带错误 "session closed"：跟随 Session 的适配器如 Chord 的 `self.follow` 失败并跟随下一个 Session；watch 以 `ended` 结束）或失败（`failed` 带错误），或对任务文档，在使其任务终端的提交的退役变更后立即，在该提交发布时（`ended`）。`detach()` 幂等，在其后不跟随任何内容，甚至不跟随正在进行提交的其余部分；已分离观察者不被 Session 的任何内容引用。`detach` 不需要接收者：适配器可单独保留它（Chord 的 `self.follow` 如此）。Session 对已附加观察者只保留后续变更所需内容，绝不保留 observation 的首个 `value`：视图的 mount 保留每个观察者的最新窗口（由其推导下一个），图和文档保留其当前值，因此无其他东西持有的首值在被后续值替换后被回收。`context` 只管理附加：附加期间取消它拒绝附加且不留下附加物；之后取消它不做任何事，`detach()` 结束观察。

附加在线上完成，调用方继续稍后运行，因此其间采纳的提交先到达 `advance`，然后 `observeXXX()` 的 promise 才解析。每个变更携带整个新值，其操作应用于其前一值，从 `observation.value` 开始：在记录其 observation 前得到变更的适配器在获得 observation 后应用它，或取 `call.value`。

`advance` 在存储的提交内运行，因此观察者记录变更并返回：无 await、无 Session 调用、无抛出，且快速，因为其时间是每个提交的一部分；任务结束时 `end` 也如此。仍抛出或返回拒绝 promise 的观察者报告为 `listener_error`、分离并以 `listener_error` 带错误结束；提交和其他观察者不受影响。调用对象是纯数据，由文档或任务图的每个观察者及构建于其上的 watch 共享，不得修改；对话视图的每个观察者获得自己的调用对象，用于自己的窗口（第 9.3 节），共享文档值。

### 9.2 `watchDoc`

任务、钩子和工具可观察任何存在且其代码有 token 和拥有者/键的文档。受信任 Session 代码内没有额外的子树权限系统。

在 Session 线上，`watchDoc()` 解析地址处的化身，以 O(1) 捕获其当前不可变 tracker 修订，并注册该地址及其操作批次的每个后续已提交修订。缺失时返回 `undefined`。`start()` 前，`watch.value` 保持获取修订，而后续帧缓冲。

```ts
const watch = await api.watchDoc(JobOutputDoc, producerTaskId, context);
if (watch === undefined) return;
try {
  await initializeConsumer(watch.value, context);
  watch.start(async (call, deliveryContext) => {
    if (call.kind === "value") await consume(call.value, call.ops, deliveryContext);
  });
} catch (error) {
  await watch.stop();
  throw error;
}
```

`start()` 安装唯一监听器并调度投递；它从不内联调用用户代码。每个回调接收最新不可变已提交值及将上次投递值转为它的操作：监听器跟上时是其提交的精确操作批次，或自上次回调以来每个提交的折叠批次。调用前立即，`watch.value` 推进到该值。watch 在启动下一个回调前 await 监听器，但 Session 提交从不等待回调结算。

回调运行时或 `start()` 前落地的提交作为原始操作等待在 Chord 的待处理队列（`PendingOps`）中，并在一次回调中与最新值和最新提交的 Context 一起投递。等待时，叶上的操作（append，或原语的 set）折叠到同一路径上最后一个待处理操作：append 合并，set 替换更早的 set 或 append。其他任何操作保持其前一切顺序，根替换丢弃其前一切。折叠后超过 10,000 个待处理操作时，回调改为获得一个自包含根替换 `[["r", newestValue]]`。无序列化字节测量、值复制、操作重放或重新 diff。这是收敛观察，不是审计流；需要每个过渡的消费者必须单独持久化这些事实。

`watch.value` 和每个此前返回的修订在受信任不可变契约下永远稳定。消费者不得修改它们或保留的后代。所选提交 Context 的值被保留而不继承生产者的取消。回调拥有自己的异步工作。

watch 跟随其地址（第 9.1 节）。退役像任何提交一样折叠到待处理调用并设置其 `retired` 标志；其值是最后一个，其操作是仍待处理的。更晚化身作为 `[["r", value]]` 到达。结束任务文档的任务的退役是该 watch 的最后调用：它被投递，然后调用返回后 watch 以 `ended` 结束。其地址缺失时 watch 不固定任何内容；新化身在受观察时被固定。

`stop()` 幂等。它同步注销、丢弃待处理帧、阻止另一回调启动，并返回公共终端 promise。已运行回调不被中止或 join，仍归调用方所有。获取 `Context` 管理 watch 生命周期。获取期间取消在拒绝前清理；之后取消和 Session close 同样停止未来投递。监听器失败丢弃待处理工作并仅将该 watch 以 `listener_error` 关闭。首个终止原因胜出，每个延迟拒绝都被观察。

### 9.3 对话视图

公共视图是对话对话记录及其内置文档上窗口的固定结构 mount：

```ts
type ConversationView = {
  readonly conversation: ConversationRecord;
  /**
   * A window over the transcript, its fork-aware history (`Conversation.entries()`), in entry ID order. Head markers
   * such as compaction summaries sit where they were written; their `head` tells where the entries they summarize end.
   */
  readonly entries: readonly EntryRecord[];
  /** ID of the entry just before the window; absent when the window starts the transcript. */
  readonly before?: EntryId;
  /** `pi.agent`, `pi.live`, `pi.inbox`, `pi.provider`, and `pi.usage`, keyed by kind; absent documents are absent. */
  readonly docs: Readonly<Record<string, JsonObject>>;
};

type ConversationWindow = {
  /**
   * Where the first value's window starts, inclusive, such as right after the newest entry a client has
   * (`ConversationTranscript.resume`). It selects only that first value.
   */
  readonly from?: EntryId;
  /** Default 50; an integer, at least 1. */
  readonly min?: number;
  /** Default `2 * min`; an integer, at least `min`. */
  readonly max?: number;
};

interface Conversation {
  watch(context: Context, window?: ConversationWindow): Promise<ConversationWatch>;
}
interface Harness {
  observeConversation(id: ConversationId, observer: Observer<ConversationView>, context: Context, window?: ConversationWindow): Promise<Observation<ConversationView>>;
}
```

这些 kind 及其字段是公共协议。第三方文档通过自己的 Chord 对象暴露，不 mount。渲染器绘制的所有内容都是此值中的状态：`entries` 中的对话记录，`pi.live` 中的运行及其呈现（`run`、`generation`、`tools`、`nestedTools`、`compactions`、`compactionFailure`、`runFailure`，第 8.2 节），`pi.inbox` 中的队列，`pi.agent` 中的 agent，`pi.usage` 中的支出。已回答并等待其 after-run 任务的运行显示为带 `run.afterRun` 且无 `generation` 的 `run`。渲染器渲染最新值；它从不从事件流组装状态。

**窗口。** 每个 watch 和观察者有自己的窗口。它以最新 `min` 个条目及 `before` 中它们之前条目的 ID 开始。带 `from` 时，当至多 `max` 个条目在它处或之后时改为从 `from` 开始；此时 `before` 是 `from` 前最新条目，紧接最新条目后恢复的窗口以空开始。否则以最新 `min` 开始，`before` 向客户端显示它错过的条目。`from` 只选择该首个值：附加后提交的每个条目都追加，无论其 ID，因此 `from` 超过最新条目时，例如客户端相对另一副本计算时，给出空窗口，其 `before` 是最新条目，然后是之后的每个条目。窗口有稳定起点，因此新条目是 append。当它将持有超过 `max` 个条目时，最旧的在一个 splice 中离开直到 `min`，`before` 移到离开的最后一个：

```text
min 3, max 5; the window holds 4..7, before 3
commit appends 8:  ["p", ["entries"], 4, 0, [8]]                     window 4..8
commit appends 9:  ["p", ["entries"], 5, 0, [9]], ["p", ["entries"], 0, 3, []], ["s", ["before"], 6]
                                                                     window 7..9, before 6
```

一次追加超过 `max` 个条目的提交保留其最新 `min` 个。因此首值和溢出替换（第 9.2 节）至多持有 `max` 个条目，绝不持有整个对话记录。条目 ID 有序但不连续：客户端从不计数条目或从 ID 推断范围。`before` 告诉窗口是否延续客户端已有内容，带 `minEntryId`/`maxEntryId` 的 `Conversation.entries()` 及其游标获取其间内容；从紧接最新条目后恢复和 `maxEntryId: oldest - 1` 是排他边界，这是客户端对 ID 做的唯一算术，`ConversationTranscript` 两者都做。边界不是整数或 `max` 低于 `min` 的窗口以 `RangeError` 拒绝。

Head 标记留在原地：压缩摘要、reset 或 handoff 是像其他条目一样追加的条目。视图不推导活跃对话记录；`Conversation.context()` 推导（第 2.1 节）。

Harness 每个对话至多保留一个 mount。首个 `watch()` 或观察者在 Session 线上构建其文档，每个附加在那里以有界扫描读取其窗口；最后一个观察者分离时 mount 被丢弃。mount 随着内存采纳 Session 提交推导每个下一修订，对已存储提交在其发布时（第 4 节），对持有提交在内存采纳它时（第 4.1 节），如 `watchDoc()`：它显示已提交状态，包括延迟提交在其存储前（第 4.1 节）。一次触及对话的发布为每个观察者产生一个 Chord 批次：文档操作应用一次并共享，然后是该观察者的条目 splice：

```text
document op ["s", ["generation", "message"], value]
-> view op ["s", ["docs", "pi.live", "generation", "message"], value]
```

文档创建和退役设置并删除 `docs` 键。通过 `parent.at` 的父条目不可变，因此子 mount 只跟随自己的对话。不触及任何 mounted 内容的发布不创建修订；冗余的非空批次仍是真实发布。已 mount 文档修订在受信任不可变契约下结构共享，留在窗口中的条目跨修订保持其身份。提交的成本是其操作加上每个获得条目的观察者一份其窗口副本，至多 `max` 个条目。mount 不执行语义投影，也不拥有持久化。

`Conversation.watch()` 通过第 9.2 节的序列化 watch 暴露 mount，带折叠待处理提交和全值溢出替换；`Harness.observeConversation()` 附加同一 mount 的同步观察者（第 9.1 节）。视图从不退役，因此其变更从不设置 `retired`。

**客户端的对话记录。** 窗口只向客户端已见内容添加：条目提交后从不改变，离开窗口的条目留在客户端。`ConversationTranscript` 保留它们，作为任何视图之上的层，无论其来自何处（watch 或另一宿主上的副本）：

```ts
type TranscriptItem =
  | { readonly kind: "entry"; readonly entry: EntryRecord }
  /** Entries strictly between `after` and `upTo` are missing: render "load more". */
  | { readonly kind: "gap"; readonly after: EntryId; readonly upTo: EntryId }
  /** The transcript continues above: render "load earlier". */
  | { readonly kind: "earlier" };

/** The conversation view as a renderer sees it: `items` instead of the window. */
type TranscriptView = Omit<ConversationView, "entries" | "before"> & { readonly items: readonly TranscriptItem[] };

type EntryLoader = (query: Omit<EntryQuery, "conversationId">, limit: number, context: Context) => Promise<Page<EntryRecord, Cursor>>;

class ConversationTranscript {
  constructor(load: EntryLoader, options?: { readonly pageSize?: number }); // default 50
  /** Call with every value of the view. */
  merge(view: ConversationView): TranscriptView;
  /** The page before the oldest entry held. */
  loadEarlier(context: Context): Promise<TranscriptView>;
  /** The next page of a gap, from its start. */
  fillGap(gap: Extract<TranscriptItem, { kind: "gap" }>, context: Context): Promise<TranscriptView>;
  /** The ID the transcript reaches: its newest entry, or a later empty window's `before`. */
  readonly newest: EntryId | undefined;
  /** `{ from }` right after `newest`, `{}` for an empty transcript, undefined before the first merge. */
  readonly resume: ConversationWindow | undefined;
}
```

```ts
const transcript = new ConversationTranscript((query, limit, ctx) => conversation.entries(query, limit, undefined, ctx));
const watch = await conversation.watch(context);
render(transcript.merge(watch.value));
watch.start(async (call) => {
  if (call.kind === "value") render(transcript.merge(call.value));
});
// A marker scrolled into view:
render(await transcript.loadEarlier(context));
// Reconnect after a drop:
const resumed = await conversation.watch(context, transcript.resume);
```

`before` 超过客户端已有最新条目的窗口不延续它：停顿、溢出或重连后，其间条目成为间隙，每段缺失条目一个（结束于已知最新 ID 的间隙会变宽）。客户端跟上时从不出现间隙：窗口只追加，其 splice 移除客户端已持有的条目。空窗口只说条目到达其 `before`：超过 `newest` 时它开启或加宽间隙到该处；在 `newest` 处或之前它不改变任何内容，因为它可能是更早的值，之后才有条目到来。窗口的 `before` 也显示它与其首条目之间没有条目，因此间隙不保留窗口显示为空的任何 ID。`fillGap()` 从间隙起点加载 `pageSize` 个条目并缩小它，无缺失时移除它；`loadEarlier()` 加载所持最旧条目之前的页，页到达对话记录起点后 `earlier` 项消失。覆盖部分间隙的窗口或页填充该部分。项按 ID 顺序：`earlier` 在前，然后条目，每个间隙在其后条目之前。

`items` 是普通数组。合并成本 O(items)，从不重新排序或重新获取，不添加任何内容的合并返回先前的 `items` 数组；`docs` 和 `conversation` 相同时返回先前视图本身。留下的项保持其对象（条目、`earlier` 标记、边界不变的间隙），因此渲染器可按项作为间隙状态的键。并发 `loadEarlier()` 调用共享一次加载。解析到同一起点（间隙的 `after`；过期描述符解析到它变成的间隙）的并发 `fillGap()` 调用共享一次加载，即使窗口在加载期间改变了间隙的上界（加宽间隙在该页之后缺失的内容保持为间隙，下次加载）；起点移动的间隙自行加载。过期描述符只加载与它曾代表的间隙重叠的间隙，绝不加载邻居。拒绝或加载器抛出的加载不被保留，因此下一次调用再次加载。无下一游标或无项的页结束范围：间隙关闭，或到达对话记录起点。空窗口不添加条目。首次合并前的 `loadEarlier()` 拒绝；到达起点后以及 `fillGap()` 对已消失的间隙返回当前视图。插入上方项时保持滚动位置是渲染器的职责。

### 9.4 任务图视图

任务图视图将 Session 的每个存活任务显示为一个结构值，供 UI 和调试使用：什么在运行、什么在等什么，以及每个任务拥有哪些对话。它之于 Session 的任务如同对话视图（第 9.3 节）之于一个对话。

```ts
type TaskGraphState =
  | { readonly status: "pending" | "running"; readonly phase: string }
  | {
      readonly status: "waiting";
      readonly phase: string;
      readonly on: readonly TaskId[];
      readonly policy: JoinPolicy;
    }
  /** Asleep until the Harness clock reaches `until`, or one of `signals` holds a value no wake used (section 5.6). */
  | {
      readonly status: "sleeping";
      readonly phase: string;
      readonly until?: number;
      readonly signals?: readonly { readonly signal: string; readonly key: string }[];
    }
  /** Outcome held until its ordinary owned work drains (section 5.5). */
  | { readonly status: "completing"; readonly outcome: TaskOutcome<JsonValue>["status"] };

type TaskGraphNode = {
  readonly id: TaskId;
  readonly kind: string;
  readonly conversationId: ConversationId;
  /** Owner task; absent for a conversation-owned task. */
  readonly owner?: TaskId;
  readonly background: boolean;
  readonly abortRequested: boolean;
  readonly state: TaskGraphState;
  /** Conversations this task owns, in ID order. */
  readonly conversations: readonly ConversationId[];
  /** Why it cannot run here, when it cannot (section 5.4); follows registry changes. */
  readonly blocked?: "missing_task" | "task_too_old" | "migration_failed";
};

type TaskGraph = {
  /** Every live task, keyed by its decimal ID. */
  readonly tasks: Readonly<Record<string, TaskGraphNode>>;
};

type TaskGraphWatch = WatchHandle<TaskGraph>;

interface Harness {
  watchTaskGraph(context: Context): Promise<TaskGraphWatch>;
  observeTaskGraph(observer: Observer<TaskGraph>, context: Context): Promise<Observation<TaskGraph>>;
}
```

节点持有已提交任务记录，不含其输入、检查点负载、结果负载和 memo：`phase` 是检查点的阶段，`on` 和 `policy` 是存储的等待，`until` 和 `signals` 是存储睡眠的截止时间和键，`outcome` 是持有结果的状态。挂起任务等待的键和截止时间之外的内容（问题的文本、批准参数）由启动等待的一方保留，按任务 ID 和键索引。`running` 是持久状态：open 将存活的 `running` 任务改为 `pending`（第 5.4 节），因此它们显示为 `pending` 直到调度器再次保留它们，而 `waiting` 和 `completing` 任务保持其状态。`blocked` 从 registry、设置和记录的 `restarts` 推导；仅 registry 变化或迁移失败时图也发布其变更。`on` 中哪些任务仍存活取决于图的其余部分。节点从创建其任务的提交起存在到使任务终端的提交。拥有者边不可变，因此节点的 `conversations` 在其存活期间只增长。

图只持有存活任务。拥有者任务终端（如后台子智能体 的对话在其锚点完成后）的对话没有列出它的节点；那里之后的顶层任务是该对话的顶层节点。将其放在父节点下的 UI 从 `ConversationRecord.owner` 读取对话的拥有者边，`ConversationView.conversation` 也携带它。

Harness 至多保留一个图 mount。首个 `watchTaskGraph()` 在 Session 线上从已提交存活任务及其拥有的对话构建其修订，每个存活任务一次拥有者扫描，并在期间持有该线；最后一个观察者分离时 mount 被丢弃。它随着内存采纳 Session 已存储提交而在其发布时推进（第 4 节），如同对话视图：触及对话视图和图的提交在那一步同时改变两者。无提交而变化的 `blocked` 原因（registry 变更、失败迁移）在 Session 线上的 job 中再次推导，并在那里发布，在任何提交及其发布之外，带后台上下文。改变节点的发布产生一个 Chord 批次，设置或删除 `tasks[id]`，或设置节点的 `conversations`。不改变任何节点的发布不创建修订。任务和对话记录是不可变值；节点与它们不共享。

`watchTaskGraph()` 通过第 9.2 节的序列化 watch 返回 mount，`observeTaskGraph()` 附加其同步观察者（第 9.1 节）。两者只读：它们从不启用调度。Close 像每个其他 watch 一样在其封存时结束它们（第 2.2 节）。

```ts
const graph = await harness.watchTaskGraph(context);
graph.start(async (call) => {
  if (call.kind !== "value") return;
  for (const node of Object.values(call.value.tasks)) {
    const where = node.owner === undefined ? `conversation ${node.conversationId}` : `task ${node.owner}`;
    render(`${node.id} ${node.kind} ${node.state.status} under ${where}`);
  }
});
```

## 10. 存储契约

有序扫描基于游标。精确身份查找是按键的。

```ts
type Page<T, C> = {
  readonly items: readonly T[];
  readonly next?: C;
};

type Cursor = Readonly<Record<string, JsonValue>>;

/** ID order: `ascending` is oldest first, `descending` newest first. */
type ScanOrder = "ascending" | "descending";

type ConversationQuery = {
  readonly ownerConversationId?: ConversationId;
  readonly ownerTaskId?: TaskId;
  readonly order?: ScanOrder; // default ascending
};

type EntryQuery = {
  readonly conversationId: ConversationId;
  readonly minEntryId?: EntryId; // inclusive
  readonly maxEntryId?: EntryId; // inclusive
  readonly order?: ScanOrder; // default descending
};

type TaskQuery = {
  readonly conversationId?: ConversationId;
  readonly kind?: string;
  readonly status?: "pending" | "running" | "waiting" | "sleeping" | "completing" | "terminal";
  readonly abortRequested?: boolean;
  readonly background?: boolean;
  readonly order?: ScanOrder; // default ascending
};

type SubmissionQuery = {
  readonly conversationId?: ConversationId;
  readonly status?: SubmissionRecord["status"];
  readonly order?: ScanOrder; // default ascending
};

type DocumentPoint = Seq | "current";

type DocumentAddress = {
  readonly kind: string;
  readonly scope: DocumentRecord["scope"];
  readonly key?: string;
};

type DocumentQuery = {
  readonly scope: DocumentRecord["scope"];
  readonly at: DocumentPoint;
  readonly kind?: string;
};

type DocumentContent =
  | { readonly version: number; readonly kind: "base"; readonly value: JsonObject }
  | { readonly version: number; readonly kind: "delta"; readonly ops: readonly Op[] };

type StoredDocument = {
  readonly record: DocumentRecord;
  readonly version: number;
  readonly value: JsonObject;
  /** Deltas replayed after the selected base to materialize `value`. */
  readonly deltasSinceBase: number;
};

type StorageWrite =
  | { readonly type: "conversation"; readonly value: ConversationRecord }
  | { readonly type: "entry"; readonly value: EntryRecord }
  | { readonly type: "task"; readonly value: TaskRecord<JsonValue, JsonValue, JsonValue> }
  | { readonly type: "submission"; readonly value: SubmissionRecord }
  | {
      readonly type: "document.create";
      readonly record: DocumentCreate;
      readonly content: Extract<DocumentContent, { kind: "base" }>;
    }
  | {
      readonly type: "document.copy";
      readonly record: DocumentCreate;
      readonly source: { readonly id: DocumentId; readonly at: DocumentPoint };
    }
  | {
      readonly type: "document.change";
      readonly id: DocumentId;
      readonly content: DocumentContent;
    }
  | { readonly type: "document.retire"; readonly id: DocumentId };

/**
 * Trusts the owning Session to supply semantically valid records, references,
 * ancestry, and transitions. Enforces atomicity, global ID ownership, immutable
 * conversation/entry creation, document record consistency, and detached
 * values; Session serializes commits. Sequences strictly increase but may have
 * gaps. Once commit() resolves, later reads through that Storage observe it.
 */
interface Storage {
  /**
   * Persist `batches` in order, each as one ordinary atomic commit with its own seq, checked against the state the
   * earlier ones left, in as few round trips as the backend can. Every batch has at least one write: a commit without
   * writes never reaches Storage, so the Session never sends an empty batch. Stops at the first batch Durable's own
   * checks refuse (global IDs, document actions, copy resolution): the batches before it are durable, it and the ones
   * after are not. Calls `receive(index, seq)` once per durable batch, in order, synchronously, after all of them are
   * durable and before the next commit starts, and resolves with the number of durable batches and the refusal, if
   * any. Rejects for an unknown outcome (connection lost, statement or commit failed); `receive` calls made before the
   * rejection still stand. A receipt is not publication: the Session publishes later; it calls no Storage method and
   * never throws.
   */
  commit(
    batches: readonly (readonly StorageWrite[])[],
    receive: (index: number, seq: Seq) => void,
    context: Context,
  ): Promise<
    | { readonly kind: "stored"; readonly stored: number }
    | { readonly kind: "refused"; readonly stored: number; readonly refused: unknown }
  >;
  /**
   * Optional. Run `publish`, the Session's publication of one commit (cache write-through, adoption, observers),
   * inside this storage's own scope, such as a store host's batch. Call it exactly once, now or soon after; the
   * Session publishes the next commit only once it ran.
   */
  publishing?(publish: () => void, context: Context): void;
  /**
   * Allocate from the one global numeric namespace, above every ID minted since this storage was opened and every ID
   * stored, also across reopen: scans order by ID as creation order, and the Harness relies on it. The generic brand
   * is compile-time only.
   */
  mintId<I extends Id<string>>(): Promise<I>;

  conversation(id: ConversationId, context: Context): Promise<ConversationRecord | undefined>;
  scanConversations(query: ConversationQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<ConversationRecord, Cursor>>;

  entry(id: EntryId, context: Context): Promise<{ readonly entry: EntryRecord; readonly commitSeq: Seq } | undefined>;
  entry(conversationId: ConversationId, id: EntryId, context: Context): Promise<{ readonly entry: EntryRecord; readonly commitSeq: Seq } | undefined>;
  findLatestHeadMarker(conversationId: ConversationId, atOrBeforeEntryId: EntryId | undefined, context: Context): Promise<(EntryRecord & { readonly head: EntryId }) | undefined>;
  scanEntries(query: EntryQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<EntryRecord, Cursor>>;

  task(id: TaskId, context: Context): Promise<TaskRecord<JsonValue, JsonValue, JsonValue> | undefined>;
  scanTasks(query: TaskQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<TaskRecord<JsonValue, JsonValue, JsonValue>, Cursor>>;

  submission(id: SubmissionId, context: Context): Promise<SubmissionRecord | undefined>;
  scanSubmissions(query: SubmissionQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<SubmissionRecord, Cursor>>;
  submissionByRequest(conversationId: ConversationId, requestId: string, context: Context): Promise<SubmissionRecord | undefined>;

  findDocument(address: DocumentAddress, at: DocumentPoint, context: Context): Promise<DocumentRecord | undefined>;
  document(id: DocumentId, at: DocumentPoint, context: Context): Promise<StoredDocument | undefined>;
  scanDocuments(query: DocumentQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<DocumentRecord, Cursor>>;

  close(context: Context): Promise<void>;
}
```

每个后端原生实现 `commit()`。它在批次写入任何内容前检查每个批次（全局 ID、文档操作、复制解析），因此拒绝留下更早批次已存储且自身无内容；不需要保存点，Durable Objects 的 SQL 不允许保存点。SQLite 每次调用运行一个事务。IndexedDB 每次调用运行一个 `readwrite` 事务：拒绝时它停止发出写入，事务提交前缀；IndexedDB 自身的错误中止事务，调用拒绝且无内容存储。store 后端将一次调用存储为 store 提交队列（`ChordStore.commitSeries`）的一个系列：每个批次一个后端事务、一个 seq 和一个 outbox 提交，store 元数据写一次。JSONL 在一次写入中追加每个批次的 sidecar 记录然后其所有标记（撕裂 append 恢复更短的完整前缀），memory 逐个应用它们。

方法抛出的每个错误对 Session 是最终的（第 10.1 节），因此后端自行重试其瞬态失败。读取对无效请求抛出 `StorageRequestError`，无持久影响；来自 `commit()` 时它像任何其他错误一样致命。

`document.copy` 读取已提交批次前源状态，独立于命令顺序。源必须是所选点上存活的对话文档，且 kind/key/history/fork 必须匹配子创建记录。存储以源的已存储版本持久化一份独立完整子 base。批次不得创建、改变或退役选中的源。之后的源变更、回收、退役或后端 reopen 不能影响子。

游标是后端拥有的 JSON 对象。调用方只将它们往返到同一存储上的同一扫描；不支持跨存储或跨查询使用。对话、条目、任务和提交扫描按其查询的 `order` 按 ID 运行。游标携带返回它的扫描的顺序：带游标的扫描以该顺序继续，无论其查询重复 `order` 还是省略它，对请求另一顺序的查询拒绝。存储实现必须遵守 `order`；忽略它的实现会无错误地以错误方向返回页。Session 拥有变更线，因此存储实现不添加第二个面向调用方的提交互斥锁。每个后端仍使一个接纳批次原子化。

`findLatestHeadMarker()` 返回在其可选包含截止点处或以下携带 `head` 的最新可见条目。返回的条目是标记；其 `head` 值是上下文的实际下界。`scanEntries()` 分页包含的 ID 范围，默认最新在前，同时应用每个对话祖先上限；最旧在前时，它先读根的段然后每个 fork 的段。无边界时分页完整可见历史。要读取到条目 `E` 的上下文，找到 `E` 处或之前的标记，然后从 `marker?.head` 扫描到 `E`。当前上下文省略上界。对话拥有者过滤器已索引且合取。它们支持所有权遍历而无需全对话扫描；应用维护的 registry 不能替代这些内核索引。

`entry(id)` 将精确全局查找与历史文档读取所需的提交序列结合。`entry(conversationId, id)` 仅当条目通过所请求对话的祖先可见时返回该对。`limit` 总是最大页大小。`findDocument()` 在当前或历史成员身份下解析一个精确逻辑 kind/scope/key 地址。缺失键表示 singleton，而非每个 family 成员。`scanDocuments()` 仅枚举其选定点在一个精确 scope 中存活的化身，可限制一个 family/singleton kind。它使用递增化身 ID。没有普通的打开时全文档扫描。任务查询支持 conversation、kind、live/terminal 状态、abort mark 和 background 状态。

`document(id, at)` 物化一个特定化身，绝不跟随同一逻辑地址处的替换。调用方未持有化身 ID 时用 `findDocument()` 解析地址。它选择最新适用 base，应用其有序 Chord delta 尾部，返回分离的物化值、存储定义版本以及该 base 后重放 delta 的数量。Base/delta 记录是后端私有的。查找从不扫描无关文档。未知 ID 返回 `undefined`。在 `"current"` 处，已退役化身返回 `undefined`。可回退对话化身的数值查找在其半开生命周期外返回 `undefined`，在其内重建所选值。已知仅当前化身的数值查找拒绝，而非依赖已回收内容。元数据成员身份历史上仍可查询。缺失必需 base、delta 尾部内版本变化，或无法在可寻址生命周期内应用的操作是存储损坏，而非缺失。

一个规范化批次每个化身至多包含一个 create/change 内容命令，也可退役该化身。存储独立于写入数组顺序在退役前应用内容。Create 加 retire 以批次序列标记两个生命周期边界。同一逻辑地址处 retire 加 create 使新化身在该序列成为当前。Delta 不能跨越已存储版本边界；版本过渡必须是 base。

语义一致性套件覆盖 memory、SQLite 和 JSONL。

任务记录是 JSON，因此对信号的睡眠、`any` 等待、wake 和信号 memo（第 5.7 节）不需要新列、新索引或 schema 变更；无 `until` 的睡眠记录有效，调度器的内存截止跟踪跳过它。一致性套件往返无 `until` 的睡眠、带 `signals` 和信号 memo 的睡眠、带 `any` 的等待记录，以及带 `wake` 的 `pending` 和 `running` 记录。此版本写入的存储不打算由更早版本打开，后者会将无 `until` 的睡眠视为立即到期。

### 10.1 失败

每类错误一条规则，因此宿主无需读代码就知道发生什么。

**存储错误结束 Session。** `Storage` 方法抛出的任何错误、提交、读取或 `mintId()` 使 Session 失败，下面有两个例外。Session 和 Harness 都不重试任何内容：Storage 在方法内重试自身瞬态失败。重新打开从已提交内容恢复，后者总是一致，因为提交是原子的；抛出的调用可能已提交也可能没有，因此重新打开后重新提交的宿主复用其 `requestId`，它找到已接纳提交。首次失败时：

- 遭遇它的调用以该错误拒绝。每个更晚调用、每个待定等待（`submission.wait()`、`waitForTask()`、`waitForIdle()`、`abortTask()`）以及此后开始的每个等待以 `SessionFailed` 拒绝，其 `cause` 是首个错误；返回时仍在进行的每个 Storage 调用也如此，无论其返回了什么。
- Watch 以 `{ kind: "failed", error }` 结束并保持最后值。
- 运行中的任务调用获得中止信号。`HarnessOptions.onReport` 在 Session 封存后得到错误一次，因此回调的 report 处理器发现它已失败。
- Session 关闭自身。该 close 运行后 `closed` 结算 `{ kind: "failed", error }`，即使后端无法干净关闭；普通 `close()` 后它结算 `{ kind: "closed" }`。关闭后端等待每个进行中的 Storage 调用、拒绝新调用，并等待运行中的任务代码返回：忽略其中止信号的代码使后端保持打开，`closed` 保持待定。
- 失败的 `Storage.close()` 也使 Session 失败，除非它已失败；`close()` 调用以它拒绝，`closed` 结算 `failed`。等待和 watch 已像 close 一样结束（`ended`）。

例外只使其调用失败，且仅适用于读取：Storage 对无效读取抛出的 `StorageRequestError`，无持久影响（未知对话、格式错误游标或来自另一扫描顺序的游标、文档不保留的历史），以及因调用方上下文被中止而拒绝的读取。来自 `commit()` 或 `mintId()` 的错误从不豁免：批次一旦接纳，是否提交未知。

捕获失败读取的提交回调之后不能提交：Session 在回调后检查其健康。在内存中采纳已提交批次失败也使 Session 失败，因为内存会落后于存储；对报告已存储的批次无 receipt 解析的存储调用也如此。

一个存储调用的每次提交（组提交，第 4 节）按行顺序获得自己的结果：

- Storage 已存储的提交（receipt）被发布，然后解析。
- 在提交 `k` 的拒绝处停止的调用：`k` 之前的提交被发布并解析；`k` 以拒绝拒绝；`k` 之后的提交以及此后接纳的每个提交以 `SessionFailed` 拒绝且不发布；在 `k` 之前的提交发布后 Session 以该拒绝失败。
- 拒绝的调用：它存储的提交是持久的，因此不回滚：它们被发布，`observeCommits()` 观察者获得它们且它们结算的等待解析，然后它们以存储错误拒绝，未存储的提交也如此；Session 以该错误失败。在此类提交上抛出的自身观察者报告为 `listener_error`。
- 采纳或自身观察者抛出的提交：它以采纳错误拒绝，或对观察者的抛出保持并解析，且 Session 失败；调用中其后的提交是持久的但不发布，并以 `SessionFailed` 拒绝。重新打开恢复它们。
- 在另一错误已使 Session 失败后结算的调用，或发布在另一错误使其失败之后的调用提交：它存储的内容是持久的但不发布，并以 `cause` 为首个错误的 `SessionFailed` 拒绝，无论调用返回了什么。重新打开恢复它；`observeCommits()` 消费者（如副本）在此之前错过它。

结果晚于失败结果的 job 获得 `SessionFailed`，即使其回调在失败前运行；之前的 job 保持自己的结果。

**Session 自身的簿记也使其失败。** 调度器为自身所做的提交（协调、预留、故障或终端写入）中的抛出使 Session 失败。那里唯一的扩展代码是任务的 `migrate`，其抛出被捕获并阻塞该任务；其他任何抛出都是存储失败、宿主回调（如 `snapshot()` 抛出的 `RegistryReader`）或 bug，再次运行提交不能修复它们。Session 自身组件（调度器、提交、视图、任务图、文档观察者）的提交监听器中的抛出也使其失败，因为它们的内存会落后于存储；提交本身保持。这些监听器在提交发布时运行（第 4 节），因此 Session 在其他观察者和 `observeCommits()` 观察者获得提交后失败。

**用户代码只使其单元失败。** 抛出的任务阶段将该任务结束为 `faulted`；抛出的 `migrate` 将其阻塞为 `migration_failed`；抛出或其环境无法构建的工具获得错误结果；抛出的钩子被报告并跳过，`beforeTool` 除外，其抛出阻塞调用；提交回调、`conversationCreated`、`init`，或文档的 `initial`、`migrate` 或 `checkpointWhen` 抛出则回滚其提交并拒绝它。不得使调用方失败的被包容：宿主 `observeCommits()` 观察者或 `subscribeClose()` 监听器、watch 监听器，以及抛出或返回拒绝 promise 的视图或文档观察者被报告，其他仍运行；监听器抛出的 watch 和抛出的观察者以 `listener_error` 结束。抛出或拒绝的 `onReport` 被丢弃，因为没东西可报告它，report 自身抛出的事件或指标也如此。抛出的 `now()` 报告一次，改用 `Date.now`。对提交事件或活跃任务指标抛出的遥测适配器报告为 `host_error`，回调 `telemetry`（普通 Session 丢弃它）；提交解析，内存和视图保持它。

**每个报告说明发生了什么。** `onReport(report)` 获得一个 `Report`：`error`，以及 `ReportInfo` 的字段，其 `kind` 为以下之一：

- `storage_failed`：使 Session 失败的错误（Storage 错误，常为平台重置，或 Session 自身簿记）；
- `task_faulted`：任务结束为 `faulted`，因为其阶段抛出（原因 `threw`），或它或其中止处理器被截断 `restartLimit` 次（原因 `restart_limit`，第 5.4 节）；
- `task_interrupted`：崩溃结束任务：内置任务在重启上限结束自身（原因 `restart_limit`），或生成的运行因宿主在模型回答时持续停止而结束（原因 `interrupted`），带任务的 `restarts`（第 5.4 节）；
- `migration_failed`：任务的迁移抛出，任务被阻塞；
- `task_outdated`：运行中的任务保持其旧定义，该定义缺失（`missing_task`）、比任务旧（`task_too_old`），或更新但无 `migrate`（`migration_failed`）；
- `task_error`：任务自身的 `runtime.report()`，或运行它的失败；
- `extension_error`：钩子、包装器、系统提示词 section、工具无效结构化输出，以及嵌套调用丢弃的 subject（工具的 `subject()` 抛出或给出太长或非严格 JSON 的值），带运行它们的任务；对任务外的包装器，带解析其 agent 的对话；
- `host_error`：宿主回调，按其 `HarnessOptions` 名称：`now`、`settings`、`registry`、`env`、`models`（提供方调用如取消延迟响应）、`setTimer`、`onWake`，或 `telemetry`（提交发布时抛出的遥测适配器）；若任务调用了它则带该任务；
- `listener_error`：提交、close、watch、视图或文档监听器。

每个任务报告携带 `task`（其 ID、kind 和 conversation）。`extension` 在已知时命名代码失败的扩展。任务报告命名安装任务所运行定义的扩展（截至其预留时）；内置任务没有。`extension_error` 命名钩子或包装器的扩展，或提供或包装该 section 或工具的最后一个所选扩展；对结果不是 `AfterToolsDecision` 的 `afterTools` 任务，命名安装任务 kind 的扩展。宿主在调度器外对报告采取行动，例如将一个任务 kind 的故障计数用于熔断器。

## 11. 后端

### 11.1 Memory

Memory 存储是参考语义。它复制保留的写入值和所有读取结果。这有意模拟 SQLite 编码/解码和 JSONL 序列化自然创建的有权边界；它不是防御性校验。它保留可回退记录，仅在已提交 base 或退役后回收最新记录。

### 11.2 SQLite

一个 SQL 事务是一个存储调用：`commit()` 调用的批次，每个在写入前检查。检查在几条语句中读取调用所有批次的已存储状态并在内存中运行，每个批次对照它之前批次留下的内容；接受的批次按表写入多行语句（行作为一个 JSON 数组参数，大量文本的行按列绑定，在 Durable Objects 的 100 个参数内），因此一次调用无论批次数多少花费几条语句（远程 SQLite 每条语句支付一次往返）。复制从数据库读取其源，因此它之前的批次先写入。SQLite 存储：

- conversation、entry、task 和 submission 记录；
- 文档记录；
- 按文档和提交序列索引的文档 base/delta。

存活任务转换替换一行。终端任务预留为小记录。打开在一个事务中应用待定 schema 迁移；schema 版本 2 重建任务表以接纳 `sleeping` 状态。由更新版本迁移的数据库被更旧版本拒绝。文档读取使用已索引的 base 加尾部范围。首个实现直接存储 Chord 记录；不将通用操作翻译为 SQLite JSON 函数。

Schema 形状、WAL 检查点节奏和同步默认值是后端实现选择，由一致性、reopen、查询计划和存储基准验证。

### 11.3 JSONL

JSONL 依赖可移植 `FileSystem` 能力，而非更广的 `ExecutionEnv`。它使用可回收 sidecar 而不将其暴露给 harness。仅持久化不提供所有权边界：保留在内存中的任何已解码索引、物化值或缓存必须与提交参数分离，且绝不直接被读取暴露。JSONL 后端不能简单地在别名内存表周围添加文件 append。

```text
main.jsonl       table writes, document records, and one marker per commit
doc-<id>.jsonl   one document incarnation
task-<id>.jsonl  live task replacements
```

发布协议：

1. 将完整准备好的记录追加到每个受影响的 sidecar。
2. 追加一个列出这些记录的完整主标记。
3. 仅在标记写入成功后发布到内存。

每次提交使用此协议；没有独立 sidecar 快速路径。`commit()` 调用先追加每个批次的 sidecar 记录，然后在一次写入 `main.jsonl` 中追加其所有标记；它追加时读取等待。JSONL 创建接受 `fsync` 选项，默认 `false`。没有 `fsync`，它保证普通进程崩溃一致性，而非在断电、宿主、内核或文件系统故障中存活。带 `fsync: true`，后端追加所有受影响 sidecar 记录、刷新每个受影响 sidecar、在提交创建 sidecar 或追加到自回收重命名或移除的 sidecar 时刷新存储目录（`flushDir`），然后才追加主标记：sidecar 的内容和名称都在确认它的标记前到达磁盘。仅丢失回收重命名无害（旧文件仍持有每个已确认记录）；其后的 append 不然，这就是为什么对 sidecar 的下一次提交先刷新目录。带 `fsync: true` 的可写打开刷新它所创建的每个目录的父目录，缺失时创建 `main.jsonl`，并在恢复后刷新目录一次：它列出的每个名称（包括 `main.jsonl`）此时都在磁盘上，早于它写入的任何标记，也早于回收依据这些标记销毁记录。在创建目录与刷新其父之间停止的打开将该名称留给系统自己的回写：下一次打开时没有可刷新的内容。普通发布不显式刷新 `main.jsonl`；因此已确认的尾部提交可能仍消失，但存活的标记不应越过其 sidecar 数据。仅主文件的提交没有 sidecar 可刷新。带 `fsync: true` 的破坏性回收前，后端刷新 `main.jsonl` 一次，因此授权标记不能在其替换或移除存活时消失。若该刷新失败，已提交状态保持发布，回收推迟。非空临时替换在重命名前也刷新。

恢复：

- 移除撕裂的最终行。
- 忽略并移除未确认 sidecar 尾部。
- 仅应用已确认记录。
- 缺失必需的已确认数据是损坏，打开失败。
- 更晚提交的最新 base 或退役可使更早物理记录不必要。
- 任何不确定的 append 失败毒化已打开后端。

只读打开（`readOnly: true`）用于另一进程写入目录的查看者。它不创建目录且不写任何内容：撕裂最终行和未确认 sidecar 尾部在内存中跳过，遗留临时替换保留，不回收任何内容。它持有打开时已提交状态，`commit()` 拒绝。恢复先于 sidecar 读取 `main.jsonl`，写入者仅在追加授权它的标记后回收 sidecar，因此 `main.jsonl` 大小不变时读取的 sidecar 匹配其标记。`main.jsonl` 变化大小时因损坏失败的恢复与提交竞争，重试几次；大小不变时失败的则是损坏。

回收仅在授权 base/退役提交后开始。无 sidecar 记录剩余时，它直接移除 sidecar。否则它写入临时替换、重命名它，并使缓存文件描述符失效，因此未来 append 不能指向未链接 inode。为授权回收而刷新 `main.jsonl` 不压缩它。初始实现不压缩 `main.jsonl`。

## 12. API 陷阱

这些是契约，不是添加防御机制的依据：

- **分离的草稿工作：** 草稿读取、草稿写入和所有 `Tx` 操作在 Session 回调结算后拒绝。回调结算前运行的即发即弃工作仍可改变活跃事务，不受支持。
- **写后读：** 在首次表写入前读取每个所需表行。文档草稿之后仍可用；表读取不可。
- **提交内接纳：** `admit(tx, draft)` 在提交首次表写入后抛出 `ReadAfterWrite`：每次提交一次接纳，在提交自身 `appendEntry()`、`createTask()` 或 `createSubmission()` 前。接纳在提交存储前是暂定的：回调中稍后抛出或存储失败将其随提交其余部分丢弃，尽管其 `pi.durable.submit` span 已以 `result` 结束。
- **写入忙碌对话：** 只有 Harness 向有活跃运行的对话追加。生成准备请求时由 `Harness.commit()` 或自定义任务追加的原始条目可能错放其系统提示词条目；使用写入提交记录。
- **失败运行后的排队项：** 失败和任务中止不改变 inbox。排队 follow-up 留在 `pi.inbox`，其 `wait()` 不结算，直到下一输入或排队写入的边界放置它们或宿主撤回它们；仅显示写入不运行边界。压缩摘要是此类提交记录：手动或后台压缩在该空闲对话中完成时，其最终边界放置等待的 follow-up 并启动运行。
- **压缩支出：** 每次手动和后台压缩每次尝试支付一次摘要请求，即使其摘要因更晚压缩切得更远而过期结束。
- **压缩期间的 head 和编辑：** 摘要反映其压缩选择范围时的上下文。摘要期间放置的应用编辑（例如替换条目 20 的写入）在摘要切过其目标时丢失：摘要仍描述旧条目 20，编辑目标离开范围。同时放置的应用 head（例如在 85 处截断以遗忘条目 10-84）被在 90 处截断的摘要撤销：该摘要仍描述 10-84。此类写入在压缩前放置。
- **摘要时间戳：** 排队摘要的用户消息携带其压缩完成的时间，而非放置时间。按消息时间戳判断 usage 过期的代码（如对视图消息的 pi-ai `estimateContextTokens()`）可能误判；Harness 估计使用条目顺序（第 8.3 节）。
- **原始 head 写入过去：** 用 `tx.appendEntry()` 直接写入 targeting 对话活跃范围之前条目的 head 以排队写入不会的方式改变模型上下文。使用写入提交记录，其过期检查拒绝它。
- **重复计数的子智能体 支出：** 运行拥有对话的工具不得在其结果中报告该对话的 usage；子的 `pi.usage` 已计数它，子树加总会重复计数。
- **拥有工作持有其拥有者：** 拥有存活普通工作的任务保持 `completing` 直到该工作结束（第 5.5 节）。扩展在子智能体 对话中启动的前台工作持有调用工具，并因此持有运行；在工具完成时询问子智能体 延长持有。Esc 或宿主超时结束它；不应持有其拥有者的工作创建为对话拥有的 `background`。
- **钩子创建的工作：** 钩子在询问任务调用内运行，因此它们创建并由该任务拥有的工作持有它。必须延迟任务完成的工作必须在任务提交其结果前创建；之后对已发布事件作出反应的监听器无法延长它。运行任务的拥有工作不得在运行释放后写对话记录。
- **中止处理器中的补偿：** 中止处理器不能创建拥有的子任务，因为其任务被标记中止。在产生效果的那一层、该任务自己的中止处理器中补偿，或内联补偿，或通过用 `waitForTask()` await 的后台对话拥有任务补偿；非后台任务会被到达其对话的任何级联中止。
- **中止处理器中的钩子：** 工具任务的中止处理器在其 `aborted` 结果上运行 `afterTool` 链，中止调用不能中止。缓慢钩子延迟结果，也因此延迟 `Conversation.abort()` 和 `waitForIdle()`；挂起的钩子持有它们直到宿主重启，处理器在重启上限前的最后一次尝试无钩子运行（第 8.4 节）。
- **回答后忙碌：** 选择 `afterRun` 钩子时，`Submission.wait()` 在回答处解析，而对话保持忙碌直到 after-run 任务结束：`whenBusy: "reject"` 和 continue 抛出 `ConversationBusy`，steer（即使带 `whenIdle: "reject"`）排队并启动下一次运行。带 `onYield` 任务时，仅在它们让回答成立后解析。
- **钩子任务等待自己的运行：** await 自己对话的 `waitForIdle()` 或其所做提交记录结算的 `afterTools`、`onYield` 或 after-run 任务，等待等待它的运行，永不解析。提交并让运行边界放置它。
- **缺失 after-run 任务：** 定义被卸载的 after-run 任务保持阻塞，其运行也如此：对话忙碌直到 Stop 孤立该任务。
- **运行结束不重投：** `onRunEnd` 钩子由发布运行结束的进程调用，或无进程调用：结束提交后立即崩溃丢失调用。在其状态中只保留该进程内存所持有的内容即可；运行结束时的持久工作是任务，而最新运行为何失败的持久记录是 `pi.live.runFailure`。Harness 从不 await 钩子：它不延迟任何内容，也没有东西等待它。
- **修复循环：** after-run 任务提交的 follow-up 启动带新轮次预算的运行，它再次询问 `afterRun`；`maxTurns` 不限制循环，扩展限制，例如用其自己文档中的计数器。
- **来自 after-run 任务的提交记录：** 在任务自己的提交中用 `admit(tx, draft)` 在其表写入前接纳它们；在提交外提交的一个应携带稳定的 `requestId`，因为崩溃后重跑会再次提交它。
- **钩子 memo 名称：** 钩子与任务及其他钩子共享询问任务的 memo 命名空间。为 memo 名称加前缀；`pi.` 属于 pi core。
- **挂起前的工作：** 工具外部调用后、其挂起存储前崩溃会重跑重放安全的 `execute()`。使用工具拥有、在调用前 memo 化的幂等键。
- **首次运行无 `cancel`：** 挂起前被截断的首次运行不运行 `cancel`；其外部工作仅通过该幂等键找到。
- **重复 `cancel`：** `cancel` 可在工具自身中止处理后、每次中止尝试以及崩溃后运行。使其幂等。
- **延迟和重复信号：** 投递到持有值的键获得 `duplicate`；中止、任务结束或截止时间之后的投递获得 `closed`。宿主将两者作为最终结果回复给发送者。
- **每键一次等待：** 唤醒过等待的键不能再次睡眠；第二次等待使用新键。多键睡眠的其他键在其中一个唤醒它后保持开放，它们之下稍后的值保留给稍后的睡眠。
- **信号值来自外部：** schema 在投递时检查其形状；它们意味着什么以及谁可发送它们，由接收者和宿主检查。
- **门重跑：** `beforeTool` 在每次唤醒时、intent 前以及 registry 变更时再次运行，因此其副作用幂等、截止时间 memo 化，批准绑定到它见过的参数。
- **Await 挂起的嵌套调用：** 以 `wait: true` await `executeTool()` 的调用方在嵌套调用挂起时保持其调用；只在句柄上挂起才释放它，如代码模式对只等待挂起调用的脚本所做（第 7.6 节）。
- **挂起调用保持其运行忙碌：** 新消息排队并在轮次后放置；Stop 是出路。
- **空闲宿主：** 空闲时进程退出的宿主在退出前将其下一个 `at` 交给比它活得久的东西（第 5.6 节）。
- **长事务：** 异步提交回调持有 Session 变更线。绝不在其中 await 模型、工具、进程、网络调用、人类、嵌套 Session 提交或 Session 等待者。使用当前 `Tx` 上的方法。
- **提交内读取：** `snapshot()`、`watchDoc()`、`getTask()` 以及其他 Session、Harness 和运行时读取可能在变更线上排队，例如加载不在内存中的文档。持有该线的提交回调内，此类读取永不解析，线保持被持有。只有缓存命中返回，因此挂起是间歇性的。通过 `tx` 读取。
- **显式创建：** 只有类型化 `tx.doc()` 创建缺失文档。快照和 watch 查找改为返回 `undefined`。
- **Family 初始化：** 缺失 family 地址的首次获取选择其 seed。现有实例和更晚调用忽略 seed；seed 既非身份也非更新。
- **检查点饥饿：** 若 `checkpointWhen()` 从不返回 true（如 `() => false`），文档存活时重放和仅当前文档存储可无界增长。
- **错误的 fork 设置：** `current`、`initial` 和 `asOf` 是产品语义，不是优化。改变一个会改变子对话行为。
- **Schema 稳定性：** 文档 kind 和可见 mount 路径是持久化/公共协议。值迁移不能重命名 kind；kind 变更需要显式复制和退役。传入声称相同 kind 的不兼容定义 token 是不受支持的调用方误用；Session 不维护文档定义 registry 来检测它。
- **受信任不可变修订：** `snapshot()`、状态值、watch 值及其后代可能共享 tracker 拥有的容器。绝不修改它们；需要可变所有权时先复制。不提供运行时冻结。
- **Watch 激活：** `start()` 前，`watch.value` 保持不可变获取修订。先从它初始化消费者。启动后，属性在其回调前推进到每个投递的不可变修订；每个更早引用保持稳定。
- **缓冲 watch：** 缓慢或未启动的 watch 在一次回调中投递其间所做提交，带折叠操作，待处理操作超过 10,000 时一次全值根替换，因此中间已提交状态被省略。必须审计每个过渡的消费者必须将每个事实持久化到不可变条目或 journal，并显式扫描该历史。
- **Watch 停止：** 监听器可调用并 await `stop()`；它阻止未来回调，但不中止或 join 已运行回调。
- **持久进度节奏：** 客户端只看到已提交进度。崩溃可能丢失当前未提交节流窗口。
- **大终端结果：** 终端任务记录保持可查询。将大结果放入条目或更长寿文档，结果中只保留其 ID。绝不引用被同一结果退役的任务作用域文档。
- **原始对话记录：** 视图条目不是模型上下文。渲染编辑、仅显示条目和模型过滤需要适当的 reducer。
- **预留的 `pi.` 名称：** 以 `pi.` 开头的任务名称、文档 kind、条目 kind 和 memo 名称预留给 pi core：Harness 的内置项和构建于 Durable 上的 pi 应用（其插件命名其项为 `pi.<plugin>.<name>`）。其他人在自己的前缀下命名。这是约定：没有东西强制它，复用内置名称与 Harness 行为冲突，如 `pi.system` 条目被重放为系统消息。
- **过早资源释放：** 卸载或替换扩展只停止新使用。立即释放资源可能使仍在运行的调用失败。
- **选择中未包含的守卫：** 数组选择省略守卫扩展（如权限钩子）的对话在其缺失下运行。扩展整体选择；没有 registry 范围的钩子或包装器。
- **选择编辑和复制：** `{ add, remove }` 总是编辑宿主默认选择。写入从其拥有者复制了任何选择（数组或 `{ add, remove }` 对象）的子时，它替换该选择，因此子获得带编辑的宿主默认，而非拥有者的选择。改为从已解析 agent 计算子的数组（第 7.3 节）。
- **复制是一次性的：** 新的任务拥有对话在创建时复制其拥有者的 `pi.agent`；之后的 owners 变更不到达它。Fork 改为保持其 `asOf` 副本（第 2.2 节）。
- **恢复时的环境：** 恢复后重跑的工具用对话当前 `cwd` 再次构建其环境，可能与首次尝试不同。
- **移动的默认选择：** 默认选择上的对话在设置或已安装扩展变化时改变；section 文本或工具声明每次变化追加 `pi.system` 条目（仅顺序变化不追加）。条目消耗词元。section 变化在有对话中系统消息的提供方上保持缓存前缀；在其余提供方 pi-ai 将其折叠到前导系统提示词，可能错过提供方提示词缓存。工具变化可能重写请求的顶层工具列表，即使在有对话中系统消息的提供方上也可能错过它。
- **不稳定的提示词文本：** 输出无真实内容变化而变化的 section 渲染器（例如嵌入时间）在每次请求追加系统 delta：每次消耗词元，在没有对话中系统消息的提供方上每次错过提示词缓存。
- **Close 时不合作代码：** close join 每个调用。忽略信号的 Task 处理器、工具或钩子使 `close()` 保持待定、Storage 保持打开直到它返回；取消 close 等待不结束它。
- **比 Harness 活得久的对象：** 在关闭 Harness 前关闭暴露 Harness 状态的 Chord 对象和链接。被 close 结束的状态保持最后值，永不再次更新。
- **致命存储错误：** 存储错误后 Session 已失败并关闭自身；重新打开它（第 10.1 节）。重试失败调用不能成功：在 Storage 内重试瞬态失败。
- **JSONL 持久性：** 默认 JSONL 排序处理普通进程崩溃；没有持久模式时不保证已确认提交在断电或宿主故障中存活。

## 13. 非目标

Durable 没有：

- 整个 Session 的 DOM；
- 延迟提交（第 4.1 节）之外可见但非持久的发布：未标记提交，以及每个写入除现有 latest、initial-fork 对话文档以外任何内容的提交，都在任何东西观察它之前存储；
- Session 内核语义事件日志或独立维护的事件状态；
- session 作用域的可回退文档；
- 自动检查点启发式；
- 自动第三方视图 mount；
- CRDT/离线多写者合并；
- 任意 Chord 操作的 SQL 翻译；
- JSONL 全局压缩或自动损坏修复；
- 更早 harness 原型的兼容层；
- 单进程内强制终止不合作扩展代码。
