# Durable Session 的组提交

状态：设计，修订 2（三次评审之后）。分支 `durable-perf`（slayer 上的 worktree `~/pi-perf`），基于尚未提交的前置工作（记录缓存、对话尾部、在发布时推进的保留上下文范围、任务-文档索引、延迟工具槽位的 `running` 和生成尝试）。请一并阅读 `docs/spec.md` §1、§4、§4.1、§5、§8、§10.1。

## 1. 问题

Session 只有一条变更线（`SessionImpl.#tail`）。每次提交运行其回调、settle、调用 `Storage.commit()` 并在持有该线时采纳，因此每个对话的每次存储往返都被串行化。完成前置工作后，该线在正常运行中不进行存储读取；一次调用一个工具的运行会存储 12 次提交。在 slayer 上测量（一个 Harness、伪模型、每次调用模拟一次往返的 MemoryStorage、32 个并发对话）：4 ms 时 26.8 runs/s，1 ms 时 84，0 ms 时 895（单核 CPU）。吞吐量由该线决定。

组提交将在一次写入进行中累积的提交作为一次存储调用发送。用结果栅栏建模（运行关键路径上的每个作业等待大约一次往返）：32 个对话、4 ms 时为约 250 runs/s，随对话数增加趋近 CPU 上限。冲突探测（`/tmp/conflict`）测量每次运行：0 个会等待一次工具调用或流式回答的写入作业，三个并行工具时为 0.13。

## 2. 语义

### 未改变

- 每次逻辑提交保留自己的 `seq`；历史（`snapshotAsOf`、fork 的 `asOf` 副本、`createdAt`/`retiredAt`）保留每次提交的边界。
- 提交的 promise 仅在其持久化并发布后 resolve；结果按线顺序投递（§5.1）。
- 发布按线顺序进行，包括延迟提交（§5.2）：遥测事件、Session 监听器、`observeCommits()` 分发、每次提交的等待和中止；提交 A 的宿主观察者运行、A resolve 的公共等待的延续启动，都在提交 B 发布之前（§5.3）。
- 没有回调观察未存储状态（§4）。内存在提交发布时采纳它。
- 被 Storage 采纳然后被拒绝的提交保持已发布并 reject，与今天相同（§3.4）。
- 存储失败是致命的；调用方永远不会被告知存储未持有的内容。

### 已更改（已接受）

1. 回调可以在较早提交的存储调用进行中运行。它运行直到首次触及未发布提交写入的键，等待该提交的存储调用 settle 并发布，然后继续。该触及之前的代码提前运行，包括对调用方变量的赋值；在提交 resolve 之前基于此类值行动本就不安全（今天回调自己的写入也可能存储失败）。
2. 取消在作业开始时检查；作业可能更早开始。
3. 如果批次致命失败，后续回调可能已经运行；它们的结果为 `SessionFailed`（§5.1）。
4. 在使 Session 失败的路径上，哪些提交存活不同：已存储的前缀存活。每个调用方的结果与存储一致。在 bug 路径上（第 i 部分的采纳或内部监听器抛出异常），第 i 部分之后的各部分可能已持久化但未发布；它们的提交以 `SessionFailed` reject；重新打开可恢复它们。同样，一旦另一个错误已使 Session 失败，之后 settle 的调用，以及失败时尚未发布的调用部分，都已持久化但未发布，并以 `SessionFailed` reject（第一个错误）；`observeCommits()` 消费者（如副本）在重新打开前会错过它们。
5. 读取结果（`tx.task()`、`tx.conversation()`、`getTask()`、`runtime.entry()`、已发布提交中的条目）是冻结的共享对象；修改会抛出异常（见 `Tx` 文档）。
6. 前置工作的呈现更改（spec §8.2、§8.4 已更新）：工具槽位的 `running` 和嵌套槽位的最终参数，以及生成的尝试，像进度一样存储；崩溃后槽位可能显示 `pending`，而任务检查点为 `execute`（安全重跑会再次设置它）。
7. 关闭开始时其提交正在进行的等待以已关闭错误结束；提交通常仍由排空存储并发布（今天在 close 落在 adopt 之前时已经如此）。
8. 要更新的 spec 文本：不变量 7、§4（宿主监听器在线被持有时运行）、§4.1（持有在 `Storage.commit()` 之前的最后一步离开：现在在逻辑准入时）、§10.1（每部分结果）、`observeCommits` 文档、`SessionImpl` 类文档、调度器类不变量（决定保持串行；其存储重叠）。

## 3. 存储

### 3.1 `commit`

```ts
/**
 * Persist `batches` in order, each as one ordinary atomic commit with its own seq, checked against the state the
 * earlier ones left, in as few round trips as the backend can. Stops at the first batch Durable's own checks refuse:
 * the batches before it are durable, it and the ones after are not. Calls `receive(index, seq)` once per durable batch,
 * in order, synchronously, after all of them are durable and before the next commit starts. Resolves with the number of
 * durable batches and the refusal, if any. Rejects for an unknown outcome (connection lost, statement or commit
 * failed); `receive` calls made before the rejection still stand.
 */
commit(
	batches: readonly (readonly StorageWrite[])[],
	receive: (index: number, seq: Seq) => void,
	context: Context,
): Promise<
	| { readonly kind: "stored"; readonly stored: number }
	| { readonly kind: "refused"; readonly stored: number; readonly refused: unknown }
>;
```

`receive` 是持久性回执，不是发布：Session 稍后发布（§5.3）。它是 Storage 唯一的写入方法（它替换了早先的单批次 `commit(writes, adopt, context)` 并沿用了其名称）：每个后端都原生实现它。直接写单个批次的测试和套件使用 `commitWrites()`（`@earendil-works/pi-durable/testing`），它会抛出拒绝。

示例：`[A, B, C, D]`，C 被拒绝。A 和 B 持久化并发布；C 以该拒绝 reject；D 以 `SessionFailed` reject；Session 失败。这是今天的结果（A 和 B 已存储，C 失败，D 从未到达存储）。

### 3.2 后端

拒绝是 Durable 自身检查之一（`checkGlobalIds`、`checkDocumentActions`、副本解析），针对该批次写入任何内容之前的事务状态运行。任何其他错误是未知结果。不使用保存点（Durable Objects 的 SQL API 不允许）。

- SQLite：一个事务；每批次：读取 `next_seq`，运行检查，应用，推进；遇到拒绝时停止并提交前缀。每批次运行 `prepareDocumentActions` 和 `candidateNextId`。
- MemoryStorage：每批次 `prepareCommit()`（检查并分离，不做更改）然后应用；在首次拒绝时停止（前缀语义允许）。
- JSONL：逐批次对照内存状态检查，一次写入追加前缀的提交标记；撕裂的追加恢复较短的完整前缀，前缀语义允许。
- IndexedDB：每次调用一个 `readwrite` 事务（元数据读取一次，末尾写入一次）。每批次先运行所有读取和检查（`checkGlobalIds`、`checkDocumentActions`，然后 `resolveCopies`，它对照先前批次留下的状态读取每个副本的源），然后才写入。拒绝停止发出写入；事务提交前缀。IndexedDB 自身的错误（`DOMException`，或无错误但失败的请求或事务，也包括作为检查的 cause）中止事务：调用 reject 且不存储任何内容。
- StoreStorage（p3 的主要存储）：每次调用一个 Chord 存储提交队列系列（`ChordStore.commitSeries`）：所有批次一个后端事务，每批次一个 seq 和一个 outbox 提交，存储元数据（`last_seq`、`next_id`）每次调用写入一次。批次的 `DurableCommit.check(step)`（id、文档、通过步骤的 reader 解析副本，因此它看到先前批次；与单次提交相同的读取）在其写入之前运行；抛出异常则拒绝它，系列提交前缀，除非检查的某个语句失败（存储监视检查的执行器），这会回滚系列并 reject，写入抛出异常同样如此；失败的 `COMMIT` 是未知结果，会停止存储。回执在 `COMMIT` 之后、队列下一步之前运行；然后 Session 在各自宿主批次中发布每次提交（`publishing`）。每次调用的内存为该调用暂存的提交和每批次一个回执条目；仅当批次更改表记录时才复制目录。

Storage 也可以实现 `publishing?(publish: () => void, context: Context): void`：Session 对每部分的发布调用它，Storage 在自己的作用域内运行 `publish`。StoreStorage 用其附加宿主的 `batch.within(...)` 实现它，因此基于 Durable 视图的 Chord 源在每次提交一个批次中保持标记。

### 3.3 包装器

- `CachedStorage` 在发布时（§5.3）而非回执时应用写穿。其读取规则变为按每个键：读取在其开始时记录 `version(key)`，仅当之后没有已发布提交写入该键时保留其结果。版本只为有进行中读取的键存在（读取开始时注册，读取结束时移除），因此映射受进行中读取数量约束。
- `GuardedStorage.commit` 保护调用但本身不在 rejection 时使 Session 失败；写入者在发布已接收部分后使其失败（§3.4）。

### 3.4 每次逻辑提交的结果

写入者每次调用维护一个账本：哪些部分已接收。

- 已接收：发布（§5.3），然后通过栅栏 resolve。
- `commit` 以第 k 部分的拒绝 resolve：k 之前的部分按已接收处理；第 k 部分以拒绝 reject；k 之后的部分及所有排队作业：`SessionFailed`；Session 在已接收部分发布后失败。
- `commit` reject：先发布已接收部分，然后以该错误 reject（已采纳然后被拒绝，与今天相同）；未接收部分以该错误 reject；Session 失败。
- 第 i 部分的采纳或内部监听器抛出异常：第 i 部分与今天相同（Session 在其存储调用后失败）；第 i 部分之后不发布并以 `SessionFailed` reject。

## 4. 变更线

### 4.1 机制

- 线一次运行一个作业；回调从不与彼此的同步代码交错。
- 有写入的作业在其回调与结算成功后，取出它将存储的持有更改（`takeHeld`）并加入待处理批次（逻辑准入）。其结果被暂存（§5.1）。
- 写入者在线外运行：当没有调用在进行且前一次调用的部分已发布时，它用 `commit` 发送待处理批次。等待门的作业从不阻塞写入者。
- 背压：最多 `MAX_OUTSTANDING`（初始 256）个结果尚未投递的已准入作业，无论是否写入；超过后线等待。
- 未发布写入集：按每个键，最新未发布写入者。在逻辑准入时注册（立即提交）或在回调结束时注册（延迟提交，保持在其中直到发布）；仅在键仍映射到该写入者时于发布时移除。
- 触及：作业进行的每次读取或写入都检查其键。命中时作业等待该键最新写入者的门，然后继续。门在该提交已发布且其存储调用 settle（持有释放）时打开。

### 4.2 键

| 键 | 读取方 | 写入方 |
|---|---|---|
| `task:<id>` | `tx.task`、已提交任务读取、调度器区域读取的每个任务记录（决定的 task、等待成员及其 `on`、循环遍历） | 任务创建或写入 |
| `owned:<node>` | 对活跃子节点遍历展开的每个节点（`#hasOwnedLive`、`#ownedLive`、`#walkDown`、`#waitCycle`、`ownedTasks`、线作业中的 `#idle`） | 任务创建和任务变为终端：从任务的父节点向上直到并包括最近的活跃任务或根对话的每个节点（`#relist` 列出或取消列出的节点），需要时在准入时加载链；任务下的对话创建：该任务的链 |
| `roots` | 线作业中的全局空闲（`#idle(undefined)`） | 每个链到达无主对话（直接或通过终端任务和对话）的任务创建，以及在那里变为终端的每个任务（保守：根是否被列出可能在待处理提交下改变） |
| `intent` | 每次取消检查（`#belowCancelled`、`#cancellingOwner`，包括空 intent 快速路径、`#inScope`、`#nearestLiveAbove`） | 中止标记（设置、升级、清除）、非完成的持有或终端结果、重启标记 |
| `conv:<id>` | `tx.conversation`、`#requireConversation`、边加载 | 对话创建 |
| `entry:<id>` | `tx.entry(id)`、`storage.entry(conv, id)` | 条目追加 |
| `entry-append:<conv>` | `latestEntryId`、`latestHeadMarker`、条目扫描、上下文边界 | 条目追加（盲写） |
| `sub:<id>` | `tx.submission`、结算/放置解析 | 提交记录创建或写入 |
| `req:<conv>:<requestId>` | `submissionByRequest` | 带请求 ID 的提交记录创建 |
| `doc:<address>` | `tx.doc`、`retireDoc`、冷加载、`conversationDocumentOnLine`、源的 fork 副本 | 该地址的文档创建/更改/退役/复制；提交取出的持有更改 |
| `docscope:<scope>` | `scanDocuments`、任务-文档索引读取 | 作用域中的文档创建/退役（盲写） |
| `*` | 无法键控的扫描（`scanTasks`、按状态的 `scanSubmissions`、`scanConversations`）；`unloadDocuments`、关闭、版本重载 | 与每个未发布写入冲突 |

盲写与键的读取冲突，彼此不冲突（使用不同新分配 ID 的追加、同一作用域中的创建）。创建记录的键是普通键：新分配的 ID 可能在发布前通过调用方变量泄漏，对其的读取会等待。

### 4.3 仅活性读取（无键）

只延迟工作的陈旧读取不需要键：预留遍历未看到待处理提交使其可运行的任务；等待者检查其依赖是否仍活跃；链加载期间对不可变所有权字段（`owner`、`conversationId`、`background`）的投影（不是 `#loadChain` 的其余部分，它在检查后安装已结算节点和空边）；预留遍历跳过带调用的任务而不读取其记录。取消决定和终端化从不属于仅活性读取。

### 4.4 `tx` 外的线读取

`readOnLine(job)` 变为 `readOnLine((storage) => job)`：作业获得带门 Storage 视图，其读取记录键并等待门。所有当前 `readOnLine` 调用点（harness.ts、scheduler.ts 运行时读取、submissions.ts、task-graph.ts、view.ts、`captureContextBounds`）都使用它；Session 的线辅助函数（`latestEntryId`、`latestHeadMarker`、`conversationDocumentOnLine`、冷加载）也带门。线外读取继续使用无门 Storage。

## 5. 结果与发布

### 5.1 结果栅栏

每个作业的结果（有写入和无写入的提交、`readOnLine` 作业、延迟提交、回调错误）按线顺序投递。Session 致命失败使所有后续结果为 `SessionFailed`；非致命 rejection（回调自身错误、取消、校验、`ReadOnlySession`）仅影响其作业。栅栏持有结果，不持有线。豁免：无写入且结果只到达调度器代码且触及集干净（没有命中）的调度器内部作业立即投递；它等价于在每个未发布提交之前运行。有写入的作业（保留、出错的步骤、对账遍历）从不豁免：其结果等待自身发布，因此没有调用会在尚未持久化的保留上开始。

### 5.2 延迟提交

延迟提交的回调像任何作业一样运行和 settle；其内存采纳和发布像立即提交的发布一样带栅栏：它们在每个较早未发布提交已发布时发生。其键在此之前保留在未发布写入集中。持有在逻辑准入时取出，因此提交从不存储在其之后按线顺序采纳的持有。

### 5.3 发布调用的各部分

在 `commit` settle 后（或已接收前缀已知，§3.4）：发布第 0 部分（缓存写穿、对话尾部、采纳、Session 监听器、宿主分发、等待），然后一个宏任务跳转（可用时 `setImmediate`，否则 `MessageChannel` 消息），然后第 1 部分，依此类推。该跳转让第 i 部分的公共等待延续（`Submission.wait()`、`waitForTask()`、`commit()`）在第 i+1 部分发布前启动。测试使用公共 API。

### 5.4 关闭、卸载、持有、驱逐

- 关闭：封闭准入；运行关闭监听器；向每个调用发出信号（调度器）；让已准入回调完成（包括门）；排空待处理和进行中的调用及其发布；汇合调用并通过写入者运行 `writeAtClose()`；通过写入者存储剩余持有；结束后观察者；关闭 Storage。
- `unloadDocuments()`、版本重载（也包括嵌套在回调中的）、持有定时器存储：通过写入者的 `*` 屏障；屏障之后捕获的持有。
- 带未发布更改的文档保持固定。

## 6. 调度器

调度器状态在发布时更改，与今天相同。在回调内，决定同步读取它。每个决定重构为纯计划：

1. 决定区域在同步 "recording" 标志设置下运行；辅助函数仅在它设置时记录键（§4.2）（相同的辅助函数在 `#observe` 内的发布时运行，不记录）。
2. 区域读取、记录并计算计划或错误，不暂存任何内容也不修改调度器状态。
3. 如果已记录的键有未发布写入者：丢弃计划（或错误），等待门，重新加载作用域（`#loadScopes`），重建覆盖（`overlayOf`、`#links`），并再次运行区域。等待的作业持有线，因此未发布写入只会减少；重跑收敛。
4. 检查干净后：应用计划：暂存写入、修改调度器集合、创建或结束调用、运行 `migrate`、取注册表快照、报告。这些都不在区域内运行，因此都不重复。

要重构的站点（最难优先）：`#reserve`（可运行遍历、放弃标记、截断故障、带 `migrate` 和报告的 `#resolve`、调用创建）；`#step`/`#decide`（注册表刷新、`task_outdated` 报告、取消、`#end`）；`#finalize`（轮次、覆盖修改、轮次之间 await 的 `#settleOutcome`：每轮一个区域）；`#validateWait`/`#waitCycle`（异步成员加载，循环错误像计划一样带门）；`abort`；`#commitState` 终端（每个覆盖任务的链加载、遍历）；`#reconcile`（intent 遍历、标记；它在提交前捕获并清除工作列表：将取出移到内部，检查之后）。`abortConversation` 和级联用 `*` 扫描。

扫描：`#sweep` 和 `#scheduleSweep` 不丢弃由提交尚未发布的作业加载的节点；链加载为其作业记录它们安装的节点，在该提交发布或失败时释放。

以后，所有权索引可以移入 Session，位于带相同键的 `tx` 读取之后。

## 7. 边界

- 未完成作业：最多 `MAX_OUTSTANDING`，是计数而非字节：待处理写入受一次提交可持有的内容约束（工具输出受输出限制约束）乘以计数。
- 未发布写入集：每个键每个最新写入者一个条目，发布时移除。
- 缓存版本：仅进行中读取的键。
- 栅栏、门、账本：在发布或 Session 失败时结算；没有任何东西在关闭后存活。
- 现有：记录缓存（对话 4096，提交记录 256；任务：每个活跃任务、等待或刚恢复任务命名的已结束任务，外加 256 个已结束任务）、对话尾部（4096 个 ID，256 个标记）、任务-文档索引（活跃任务及其文档）、保留上下文范围（忙碌或在保留期内；空闲范围过期后在条目会扩展它时丢弃；过期在空闲开始时固定，定时器使用当前设置：文档和测试）、文档缓存（保留）。

## 8. 测试

- 每个后端的 `commit`（每个后端的一致性）：前缀已存储、拒绝索引、每批次 seq、对照较早批次状态的副本、JSONL 撕裂追加；IndexedDB：调用中途被拒绝的副本保留前缀，检查或写入中的 IndexedDB 错误 reject 且不存储任何内容；StoreStorage：每次调用一个后端事务；Chord 的 `commitSeries`：拒绝、失败的检查语句和抛出的写入回滚，抛出的回执停止存储。
- 按键类别的门控，带确定性交错：记录；祖先链成员关系（活跃 P → 终端 B → 终端 A → 空 C，在 C 中创建 vs P 终端）；空根时的全局空闲；待处理中止标记 vs 子步骤（空 intent 快速路径）；并发相反等待；`tx.entry` 读取泄漏的条目 ID；请求 ID；不存在的地址；持有文档（读取者准备后创建持有）；`*` 屏障；未等待提交后的 `readOnLine` 读取。
- 结果栅栏：按线顺序的无写入、读取、延迟、回调错误；非致命 rejection 不毒化后续作业；致命失败毒化后续结果。
- 延迟发布位于待处理立即提交之后，以及该提交失败时。
- 每部分失败：拒绝、回执后 rejection（已接收部分发布，然后 reject）、采纳失败。
- 通过公共等待的发布顺序：A 的 `Submission.wait()`/`waitForTask()` 延续看到 B 未发布。
- 进行中调用期间关闭且调用在等待其信号；进行中的卸载、版本重载、持有定时器；所有未完成作业的背压。
- 调度器重试：`migrate`、注册表快照、报告和清理在重跑之间只运行一次；扫描 vs 链加载。
- 随机交错：在重叠键上的随机提交、随机延迟和拒绝；存储等于按 seq 顺序重放的已存储提交，没有回调观察未发布状态（插桩 oracle），结果与存储一致。
- 前置工作：intent 提交两侧的工具崩溃（同级先刷新呈现）；返回与安装之间发布后安装的预留范围；活跃保留更改；缓存驱逐和关闭；尾部驱逐、fork 标记。
- 边界：空闲时未完成数、写入集、版本、栅栏回到零。
- 现有套件：durable（两种保留模式）、workers。

## 9. 基准

并发探针在 0/1/4/20 ms 下，1/8/32/64/128 个对话，一个工具、三个并行工具、流式；dpetrou 的复现按原样及带热文档。报告吞吐量、p50/p95 运行延迟、批次大小、每次运行的门数、栅栏延迟。