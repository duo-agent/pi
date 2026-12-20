---
title: 在步骤中：当用户的观点发生变化时，谁听到它
cover: 在/步骤
kicker: 解释器*Chordv2切片6和pi-Durable*2026-10-26
subtitle: 为什么持久的视图必须在存储的提交中改变，为什么第一个构建破坏了主机，以及"采用时发布"建议改变了什么
stats:
  - 1 | 持久提交，看作是一个变化
  - 4 | 第一个构建的回归，都在一个间隙中
  - 7 | 与HEAD相比，hosts改变的事情
  - 5 | 业主的决定
note: |
  从`/home/badlogic/pi-observers`的构建（未提交）为所有者编写的四个评论
  (`/tmp/observers-review-{astra,fable,opus,sol}.md`)和提案的四项检查
  （`/tmp/observers-proposal-{astra,fable,opus,sol}.md`），其探针与HEAD，第一个构建和
  提议。 代码是Durable的`session/session.ts`和`harness/*.ts`在头部，简化。 这里没有决定
  超出决策日志所说的内容（"切片6第一决策"，2026-10-26）。
colophon: 在步骤*第一版*2026-10-26*从观察员构建，其审查和建议检查
---

# 开始之前{.preface}

马里奥的手机显示p3对话。 在成绩单旁边，一个小的状态行写着"最后：工具调用，1个任务
运行"。 它是一个Chord派生两个Durable视图：对话视图（抄本）和任务图（
正在运行的任务）。

模型要求一个工具。 Durable做一个提交，seq41，附加工具调用条目并创建工具的
任务。 手机应该一步从"最后：助手，0运行"到"最后：工具调用，1运行"。 今天它可以
显示"last:tool call,0running"in between:a state that never exist. 切片6也将Durable和Chord放入一个
使用一个提交步骤进行存储，其中每个所有者的内存都必须显示日志的完整前缀（S1，W1）。 两者都需要
同样的事情：Durable的视图必须在存储的提交中更改，而不是在它之后。

这本书解释了Durable今天在哪里发布一个提交，为什么要移动一半的主机，以及是什么移动了所有的主机。
它改变了。

## 要知道的七件事

:::findings
1. **Durable在存储内部采用，但在其之后发布。**`Storage.commit(writes, adopt, context)`电话
   `adopt`一旦批处理持久；Durable的视图、调度程序和主机侦听器都在稍后运行，之后
   `Storage.commit`返回。
2. **两只watch撕裂一个承诺。**两个Durable视图上的派生视图在一个视图中先于另一个视图看到seq41。
3. **第一个构建只移动了Durable的内部观察者。**主持人听众和遥测人员在
   存储。 主持人在两者之间所能看到的一切都以错误的顺序出现。
4. **所有四个回归都生活在一个间隙中：**`adopt`和`Storage.commit`结束之间的时间。
5. **该提案消除了差距：**整个出版物发生在`adopt`内部。
6. **它改变了主机可以观察到的七件事**，其中大多数是没有记录的时间，一个是错误修复，一个是真实的
   Chord的问题。
7. **真正的问题有一个小修复：**主机监听`adopt`之后的一个微任务，在Chord的批处理之外（Opus's
   变体）。
:::

## 贯穿始终的单词

**Durable**是pi的AgentHarness;A**Session**是它的一行原子提交。 **Storage**是Durable的存储
接口；`Storage.commit(writes, adopt, context)`存储一个批处理，一旦持久调用**`adopt(seq)`**。
Durable的**跟踪器**将每个加载文档的值保存在内存中。 **内部观察者**是Durable自己的提交
监听器（`observeCommits`）：对话**视图**挂载，**任务图**，**调度程序**和
**意见书**。 **主机侦听器**是应用程序向`subscribeCommits`注册的内容。 A**watch**是一个
`WatchHandle`：它的监听器在一个帧到达后运行一个微掩码。 **差距**是`adopt`和
矩`Storage.commit`解析。 在Chord的store中，**提交步骤**是提交的全商店序列化部分
（后端事务加采用），而**批处理**是Chord的同步采用、标记和刷新。
跟踪中的字母：**A**=`adopt`，**R**=`Storage.commit`解析，**H**=主机侦听器，**C**=
`session.commit()`解析。

# 今天{#today lede="Where a Durable commit is adopted and where it is published, at HEAD."}

一个Durable提交从开始到结束在Session的行上运行。 在里面，`#runCommit`将批次交给存储
使用`adopt`回调，等待它，然后才发布:

```ts
// session.ts, #runCommit, at HEAD (simplified)
const adopt = (seq: Seq): void => {
  adoption = { documents: tx.adopt(seq) };          // trackers swap to the new values
};
seq = await this.#storage.commit(writes, adopt, context);
// ... back in the Session, after R:
this.#publish(seq, writes, documents, context);      // telemetry events, internal observers, host listeners
return result;                                       // C
```

SQLite存储在`COMMIT`返回后立即调用`adopt`。 JSONL调用它，然后仍然等待自己的清理
在解析之前的sidecar文件:

```ts
// jsonl/storage.ts
adopt(seq);                                           // A
await this.reclaimSidecars(reclamations, context);   // still inside Storage.commit
return seq;                                           // R
```

:::sequence animate | One Durable commit at HEAD. The trackers change inside the storage; everything that tells anyone about it happens after the storage returned.
actor session "Session" "the line" accent
actor storage "Storage" "JSONL" muted
actor obs "internal observers" "views, graph, scheduler"
actor host "host" "subscribeCommits"
actor watch "watch listeners" "microtasks" blue
session -> storage: commit(writes, adopt)
storage -> storage: write, marker durable
storage => session: A: adopt(41), trackers swap
storage -> storage: reclaim sidecars
storage --> session: R
session -> obs: telemetry events, then observers (views advance, waits resolve)
session -> host: H: subscribeCommits(41)
obs -> watch: frames queued, delivered next microtask
session --> session: C
:::

接下来是两件事。 主机侦听器始终在同一提交的任何监视侦听器之前运行：观察者将
以微塔克的形式观看交付，主机侦听器在它们之后同步运行。 并没有公布
直到储存完全完成。

## 眼泪

Chord通过其watch跟随Durable视图。 两个视图意味着两块watch，每块watch都有自己的微面具:

```ts
const status = self.derive([conversationView, taskGraph], ([view, graph]) => ({
  last: view.entries.at(-1)?.kind,
  running: graph.tasks.filter((t) => t.status === "running").length,
}));
```

```trace
commit 41 (entry + task)
  microtask 1: view watch delivers 41   → derive: last "toolCall", running 0    ← never existed
  microtask 2: graph watch delivers 41  → derive: last "toolCall", running 1
```

电话接收两者。 Chord的规则W1说一个提交在一个步骤内改变它的源，并且派生它们
重新计算一次，马上。 对于Durable的视图意味着：它们必须在`adopt`内部改变，Chord必须遵循
他们是在那里标记的来源，而不是通过watch。

## 为什么之后对商店来说不够好

在Chord的商店中，Durable的存储（`StoreStorage`）在商店的提交步骤中运行`adopt`，该步骤允许
下一个所有者的提交在`adopt`返回后立即开始。 Durable的`#publish`在其`await`之后运行。 在
之间，Chord对象的提交可以采用，刷新和重新计算读取仍然在40的Durable视图的派生。 该
所有者排除了替代方案，等待Durable延续的商店：商店中没有Durable特殊情况。

# 第一次构建{#first lede="Moving half the publication into adopt, and the four things that broke."}

第一个构建将Durable的内部观察者移动到`adopt`中，并留下了`#publish`的其余部分（主机侦听器,
telemetry events）在R之后，为了防止主机代码过早醒来，它添加了`afterPublish(callback)`：observer队列
什么唤醒主机（解决等待，中止运行，`onWake`），队列在主机侦听器之后运行。

```ts
const adopt = (seq: Seq): void => {
  const documents = tx.adopt(seq);
  this.#observeStored(seq, writes, documents);       // internal observers, inside A
};
seq = await this.#storage.commit(writes, adopt, context);
this.#publish(...);                                    // host listeners, after R
this.#settle();                                        // afterPublish callbacks
```

Durable的状态（视图、调度程序的空闲状态、度量计数）现在在A处发生变化。,
在R之后，在两者之间运行的所有内容都会看到一半发布的提交。 四位评论家发现了四种方法
示，每个用探针再现。

:::steps | The four regressions
+++ Watch listeners before host listeners
The observers call `Watch.advance()` inside A; the watch delivers a microtask later. The storage's own `await` and the
Session's `await` resume later still, so the watch listener runs first.

```trace
HEAD:        A … R → H → watch
first build: A (watch queued) → watch → R → H
```

Even with the memory storage. With JSONL the watch listener runs before `Storage.commit` resolved; if the storage then
rejects, the watch has shown a commit whose `commit()` failed.
+++ waitForIdle answers early
The scheduler's idle state is updated in A. A host that calls `waitForIdle()` in the gap gets the fast path ("already
idle") and resumes before H.

```ts
harness.subscribeCommits((p) => seen.push(p.seq));
// a task-graph watch listener runs in the gap:
await harness.waitForIdle(ctx);          // resolves before seen has the terminal commit
```
+++ A late subscriber misses the commit
When nothing listened at A, the publication is never built. A host that subscribes during the gap gets nothing for
that commit; at HEAD the listener list was read after R, so it did.
+++ The metric drifts after a rejection
A storage that rejects after A (JSONL's cleanup fails): the scheduler counted the new task in A and queued its `+1`
for the metric; the failure seals the scheduler, which subtracts `-1`; the queued `+1` is dropped with the failed
commit.

```trace
HEAD:        []        (nothing observed, net 0)
first build: [-1]      (net -1)
```
:::

寓言发现了三个同样的类型：一个关闭Harness的主机侦听器使解析的等待被拒绝;
调度程序行作业在主机侦听器自己的提交之前的跳转中排队；中止侦听器在H之后移动。
每个评论者建议的补丁更多`afterPublish`。 所有者称之为它是什么：特殊外壳。

# 在采用{#proposal lede="One rule: a commit is published when it is adopted, all of it, inside adopt."}时发表

差距是bug。 第一个构建通过拆分发布来创建它。 该提案移动所有它:

```ts
const adopt = (seq: Seq): void => {
  const documents = tx.adopt(seq);                              // trackers, as today
  const publication = this.#publication(seq, writes, documents);
  this.#events(writes);                                         // pi.durable.entry / .submission, contained
  this.#notifyInternal(publication);                            // views, graph, scheduler, submissions
  this.#notifyHosts(publication);                               // subscribeCommits
};
seq = await this.#storage.commit(writes, adopt, context);
// after R: touch documents, sweep, fail() for an error an observer threw; nothing is published here
```

里面的顺序是HEAD的：遥测事件，内部观察者，主机监听器。 `afterPublish`消失。 等待
不需要什么特别的：一个观察者在A中解析一个承诺，而服务员的延续则是在本质上运行的，之后
主机侦听器已同步运行。 一个规则替换了特殊情况：`adopt`不运行任务代码。 该
进入任务代码的唯一同步路径是新标记运行的`AbortController.abort()`（中止侦听器在内部运行
`abort()`)，使得一个用`queueMicrotask`排队。 `adopt`从不抛出：每个听众，每个报告和每个
内包含遥测呼叫。

:::sequence animate | The same commit under the proposal. Everything happens inside A; R and C only end it.
actor session "Session" "the line" accent
actor storage "Storage" "JSONL" muted
actor obs "internal observers" "views, graph, scheduler"
actor host "host" "subscribeCommits"
actor watch "watch listeners" "microtasks" blue
session -> storage: commit(writes, adopt)
storage -> storage: write, marker durable
storage => session: A: adopt(41)
session -> session: trackers swap, telemetry events
session => obs: observers: views advance, waits resolve
session => host: H: subscribeCommits(41)
obs -> watch: watches, waits, abort: next microtasks
storage -> storage: reclaim sidecars
storage --> session: R
session --> session: C
:::

这对回归有什么影响，由Opus和Fable用探针对HEAD进行验证:

| 回归 | 头 | 第一次建造 | 建议书 |
| --- | --- | --- | --- |
| 观看听众vs H | H，看 | **watch，H** | H，看 |
| 间隙中的`waitForIdle` | 后H | **h之前** | 后H |
| 拒绝后的指标 | 0 | **−1** | 0 (+1, −1) |
| `close()`从H，然后`waitForTask` | 解决方案 | **拒绝** | 解决方案 |
| 调度程序作业与H自己的提交 | H先 | **工作优先** | H先 |
| 卡住的状态，丢失的报告 | 无 | 是的 | 无 |
| 每次提交的分配 | 基线 | 更多 | 关于头 |

HEAD的整个非e2e Durable套件（73个文件，1404个测试）通过了提案的构建。 四个测试第一个
构建添加编码其拆分失败，因为他们应该，并被替换。

# 主机{#changes lede="Seven things a host, a task or a storage could observe, compared with HEAD."}有什么变化

公共API中没有任何更改。 这些是四项检查发现的行为差异。

## 1. 使用JSONL，一切都在存储完成之前运行

```trace
HEAD:     marker → A → cleanup … → R → observers → H → watches, waits → C
proposal: marker → A { observers, H } → watches, waits, abort → cleanup … → R → C
```

由提交唤醒的主机和任务代码现在运行，而JSONL仍然清理其sidecar。 它无法到达存储
通过Session：该行仍然被保留，因此提交或读取它开始等待。 内存，SQLite和IndexedDB
存储在A之后没有工作，所以对于他们来说，只有微掩码的位置不同，并且顺序是头部的。没有规格
节承诺"`Storage.commit`解决后"。 判决：无害;规范得到一句话。

## 2. 中止侦听器在主机侦听器后触发

```ts
runtime.signal.addEventListener("abort", () => log(hostSaw(id)));
// HEAD: false (abort before H)    proposal: true (abort after H)
```

首先，调度程序在主机侦听器之前中止了`#publish`内部新标记的运行。 根据建议，
abort是A之后的微掩码，所以在H之后没有合约修复这个顺序。 业主的决定。

## 3. 发布后存储拒绝的提交

主机保留`subscribeCommits`的副本。 JSONL编写了标记（提交是持久的），称为`adopt`，然后
清理时失败并被拒绝。

```trace
HEAD:     durable, but no observer and no host listener ran → the replica misses it
          → replica ≠ storage; waits of that commit reject; the Session fails
proposal: published at A → the replica gets it → replica = storage
          → waits of that commit resolve; the Session fails after R
```

Durable的规范说，由`subscribeCommits`提供的副本"保持等于Storage";HEAD打破了这一点，提案保持不变
它。 Spec invariant2从"仅在其存储提交成功后发布"更改为"一旦发布
Durable，即使`commit()`然后拒绝"。 所有者的决定;所有四个检查都推荐它。

## 4. 延迟到达的订阅服务器会错过提交

```ts
// host code that runs in the gap, between A and R:
harness.subscribeCommits(listener);   // HEAD: gets commit 41; proposal: does not, 41 was published at A
```

与规则一致：在发布之后添加的侦听器错过了它，就像在`#publish`之后添加的侦听器在
头。 记录下来，没什么可决定的。

## 5. 抛出的观察者在主机侦听器之后失败Session

在头部，一个抛出的内部观察者一次失败了Session，在`#publish`内部：关闭侦听器和
`session_failed`报告出现在主持人听众面前。 根据建议，`adopt`记录错误，让其他
观察者和主机侦听器运行，并且Session在R之后失败。 在一个
相反，Durable的存储防护会拒绝使用`SessionFailed`进行持久提交的调用者。 判决：保留
确实如此。

## 6. 抛出的遥测不再破坏内存

在头，`#publish`调用`context.telemetry.addEvent`为每个条目和提交没有保护。 投掷
适配器拒绝了一个已经持久并被采用的提交，跳过了每个观察者和主机侦听器，并离开了
Session健康：调度程序和视图永远错过了提交。 在`adopt`里面没有任何东西可以抛出，所以
提案包含它并报告它;提交解决。 这修复了一个头部错误。 报告需要一个类型（`host_error`
与回调`"telemetry"`是建议）。 同样的容器必须复盖Durable的报告路径本身
（`safeReport`在其`try`之外记录度量和span事件），或者`adopt`不是真正的无抛出。

## 7. 主机侦听器将在Chord的批处理中运行

这才是最重要的。 在Chord的store中，`StoreStorage`在store的commit步骤中运行Durable的`adopt`,
在Chord的批处理内部，其中Chord拒绝重入调用（`self.tx`，`get`，`watch`，`close`）
`invalid/reentrant`)。 根据建议，主机侦听器在`adopt`中运行，因此在该批处理中运行:

```ts
// p3 code that mirrors Durable's commits into a Chord object
harness.subscribeCommits((publication) =>
  chord((ctx) => audit.record(publication.seq, ctx), context));   // throws invalid/reentrant
```

侦听器保留每个规则Durable状态（同步，没有Session调用），但仍然失败。 它的错误被报告;
一个本身使用Chord的`onReport`也会抛出，一个抛出的`onReport`也会被丢弃，所以没有一个
追踪。 每个主机侦听器的运行时间都会添加到每个其他对象提交的存储范围提交步骤中
等待。

:::flow wide | Under the proposal, a host listener runs inside Chord's batch; Chord calls from it are refused.
row "Store commit step (one at a time for the whole store)" accent
box backend "backend transaction" "`BEGIN … COMMIT`" muted
box adopt "Durable's adopt" "trackers, views, scheduler" accent
box hostin "host listeners" "inside the batch" dashed
row "Chord"
box flush "flush" "derives, wire, watches queued" blue
box refused "`self.tx` from a listener" "`invalid/reentrant`" dashed
arrow backend -> adopt "durable"
arrow adopt -> hostin "proposal"
arrow hostin -> refused "Chord call"
arrow adopt -> flush "after the step"
:::

# 微掩码变体{#variant lede="Host listeners one microtask after adopt: same results, outside Chord's batch."}

Opus提出了一个变体，它保留了提案的每个结果，并且只将主机侦听器移出步骤。
该出版物仍然在A中构建，内部观察者仍然在那里运行。 主机侦听器在
在内部观察者运行之前排队的一个微任务:

```ts
// inside adopt, after tx.adopt(seq)
this.#events(writes);                                            // contained
if (this.#commitListeners.size > 0) {
  const listeners = [...this.#commitListeners];
  queueMicrotask(() => {
    for (const listener of listeners)
      contained(() => listener(stored, context), (error) => this.report(error, LISTENER, context));
  });
}
for (const listener of [...this.#internalListeners])
  contained(() => listener(observed, context), (error) => { failure ??= { error }; });
```

微塔先进先出。 主机调度在观察者队列之前排队，所以主机
听众仍然在每次watch交付，每次解决等待，每次中止和`onWake`之前运行。 它是一个
微掩码，所以它在存储的同步步骤之后运行：在Chord的批处理和刷新之后，其中Chord调用工作。

:::sequence animate | The variant inside Chord's store. The step stays synchronous and short; host listeners run right after it, first of everything the commit woke.
actor store "store step" "one at a time" accent
actor durable "Durable adopt" "views, scheduler"
actor chord "Chord batch" "mark, flush" blue
actor host "host listeners"
actor later "watches, waits, abort" muted
store -> store: backend COMMIT
store => durable: adopt(41): trackers, events
durable -> host: queue H (microtask 1)
durable -> durable: observers: views advance (sources marked)
durable -> later: queue watches, waits, abort (microtasks 2…)
store => chord: flush: derives over both views recompute once
store --> store: step ends, next commit may start
host -> host: H runs: Chord calls allowed
later -> later: then watches, waits, abort
:::

Chord不需要Durable特定的东西：只有它的提交步骤和刷新是同步的，这是它的设计
已经说过了。 商店永远不知道Durable的延续，正如所有者所要求的那样。

与提案相比，变体放弃了什么：主机侦听器不再从内部同步调用
`adopt`，但后来一个微任务，仍然在Session线上，仍然在C.Opus运行HEAD的完整非e2e套件之前
针对变体（1404的1404）和所有十二个探针：与提案相同的结果。 一个细节要解决
构建：侦听器列表在A处复制，因此在a和微掩码之间删除的侦听器仍然被调用一次;
在微掩码中复制它可以避免这种情况，但是在两者之间添加的侦听器也会被调用。

# 决策{.epilogue lede="What the owner decides before the rebuild."}

1. **备选案文或提案。**变体（由Opus推荐）在`adopt`之后运行主机侦听器一个微掩码,
   外Chord的批次。 该提案在`adopt`内部运行它们，并需要记录的规则"no Chord calls from
   `subscribeCommits`或`onReport`"。
2. **在主机侦听器之后中止侦听器**（更改2）：可以接受，或者中止必须在它们之前保持头部的位置。
3. **在`adopt`之后发布存储拒绝的提交**（更改3）：由所有四个检查推荐;它修复了HEAD的
   副本间隙和变化spec不变2。
4. **抛出遥测呼叫的报告类型**（更改6）：建议`host_error`与回调`"telemetry"`。
5. **发布内的头的顺序**（事件，内部观察者，主机监听器）和一个完全无抛出
   `adopt`，报告路径包括在内。 这些是修复而不是选择;列出，所以他们不会丢失。

决定之后：规范重写（不变2，第4节及其伪代码，Storage合同，第10节
失败），新的测试取代了对分割进行编码的四个测试（顺序与内存存储和存储
在间隙中`adopt`，`waitForIdle`之后工作，在具有平衡度量的拒绝上发布，在间隙中关闭,
Chord-like reentrancy，telemetry throws），一个新的构建者的重建，以及四个审稿人再次。

# 来源{.appendix}

| 什么 | 哪里 |
| --- | --- |
| 头部代码 | `packages/durable/src/session/session.ts` (`#runCommit`, `#publish`), `harness/view.ts`, `harness/task-graph.ts`, `harness/scheduler.ts`, `harness/submissions.ts`, `storage/jsonl/storage.ts` |
| 第一次建造 | `/home/badlogic/pi-observers`(未提交) |
| 第一个构建的评论 | `/tmp/observers-review-{astra,fable,opus,sol}.md` |
| 建议书 | `/tmp/observers-proposal.md` |
| 检查建议书 | `/tmp/observers-proposal-{astra,fable,opus,sol}.md`;`/tmp/obsprobe-*`中的探针 |
| 迄今为止的决定 | `packages/chord/docs/decisions.md`，"切片6第一决定" |
| Chord规则 | `packages/chord/docs/design.md`§11（w1，批次），§24（Durable集成） |
