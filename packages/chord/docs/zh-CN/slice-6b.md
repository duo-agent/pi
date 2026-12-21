# 切片6b：Durable和商店上的作业（spec）

状态:**built**(2026-10-28,pi `14b4c56e5`:一个构建,一个构建审查和两个修正轮次由四个规范审查;
重新打开，一次性提交的均值和所有者接受的resume watch的CPU）。 是：准备建造（2026-10-27）。

构建6b的单一来源，与`design.md`一起完整读取;决策日志`decisions.md`（稍后
条目获胜），特别是"商店"，S1，S2，S4，S10，S11，S13，S15，W1，W12，"切片6第一决定"，"Durable的
同步观察者"，"文本是纯UTF-8"，"失败是监视调用"，"一个词汇"条目，"表现
和内存条"，以及每个"切片6b"条目；`slice-6a.md`（6a构建的）；特征图和
`slices.md`(6b);根`AGENTS.md`"Chord v2代码样式"。

6b将Durable放在商店（`StoreStorage`）上，遵循Durable的视图作为Chord源（`self.follow`），持久化作业,
并将applier扩展到每种写入类型。 一个worker有一个store：Chord的objects和Durable的Session commit
通过一个队列，任何一个提交都是一个发件箱中的一个seq。

## 这个切片后应用程序可以做什么

```ts
// p3 worker base code
const store = await openStore(sqliteBackend(db), ctx);
const host = createHost<P>({ address: Session({ id }), principal, store, onError });
await host.load([{ name: "@p3/core", facet: coreWorkerFacet({ init, store }) }, ...plugins], ctx);

// the core facet: the harness object opens Durable on the same store, its data under the harness's own type
host.serve(Harness, (_, self) => {                     // local, empty params (P3)
  const harness = self.open(async (context) =>
    Harness.open(await StoreStorage.open(store, Harness.name, context), { models, registry, … }, context),
    (h, _reason, context) => h.close(context));
  const view = self.follow((observer, ctx) => harness.value.observeConversation(rootId, observer, ctx, { min: 50 }));
  return { view };
});

// a persisted job: survives a crash, a clean close and its object's retry
const ImportJob = defineJob("notes.import", {
  version: 1, args: obj({ path: str() }), result: obj({ count: int() }),
  state: ImportState /* persist: true, checkpointWhen */, persist: { resume: "rerun" },
});
const imports = self.job(ImportJob, { run, finish });
await imports.abort(id, ctx);                          // "marked" | "terminal", stored
await ctx.state.change((d) => { d.output = text; }, ctx, { persistence: { kind: "deferred" } });
```

## 1. 更改6a的商店

下面的每个项目都会更改6a的代码;没有部署任何内容，因此架构和存档格式会发生变化。

### 1.1名称和索赔（决定"R2"，"所有者名称和索赔"）

- 表是`"<owner>:<table>"`（`"notes.store:edits"`），文档所有者`"<owner>"`;没有主机类型。 应用程序和
  导入检查两个名称部分。
-**索赔**（业主，2026-10-27，决定"业主姓名和索赔"，精炼）：可以碰撞的东西每索赔一次
  存储在内存中：一个表按其SQL名称，文件按`(owner, namespace)`。 对象声明其表和
  `(type, "chord")`（加上带有持久作业的`chord.jobs`和`chord.job-states`）在声明它们时;
  `StoreStorage.open`声明其五个表及其文档命名空间（Durable的作用域包含一个`:`，Chord的
  命名空间永远不会）。 第二个索赔被拒绝`invalid/args`;索赔由其所有者结束释放
  （`StoreStorage.close`在它的调用被耗尽后，对象的结束），所以一个新的Session可以在同一个上重新打开
  商店。 因此，打开Durable的对象可以在相同的所有者名称下声明自己的持久化数据，并且两个
  安全带可以用两个所有者的名字共享一个商店。

### 1.2一个id分配器(D3)

- 商店拥有一个同步分配器：`mintId()`获取下一个id；提交步骤从
  创建应用时的相同分配器（在`Step`中没有副本，在`COMMIT`之后没有复盖）；
  暂存写入在暂存时引发它(`max`)；拒绝的步骤使其id未使用(gaps,S10)。 每个提交都持续存在
  分配器的当前值。
- 它从2开始（id1是Durable的根对话）。 它饱和在`Number.MAX_SAFE_INTEGER`：一个明确的写
  该id被接受，持久化的值保持`MAX_SAFE_INTEGER`，每晚`mintId`拒绝"ID空间是
  耗尽"，并且饱和分配器处的Chord创建拒绝其自己的提交（1.4）。
- 每个提交在其写入应用后，为发件箱提交（`{ seq, nextId,
  writes }`) and the metadata row (mints meanwhile only raise it further); an export reads it once with `lastSeq`;
  archive manifest的`nextDocumentId`是`nextId`;import和batch apply恢复它，所以每个id上面都有一个副本薄荷糖
  它成立。

### 1.3提交步骤

-**暂存写入返回其记录的写入：**`StagedWrite.apply(step): Promise<readonly StoreWrite[]>`。
  `StoreStorage`每个Durable提交一次复合写入（第2节的1.3）。
-**顺序：**在步骤中，写入应用于阶段的顺序，除了释放一个活地址的阶段写入
  （另一个化身的退休）在该地址的创建之前应用（规则9的原因，部分
  唯一索引）；Chord自己的暂存保持6a的顺序。 发件箱按应用顺序记录写入；应用程序
  按该顺序重播它们（没有重新排序）。
-**Stamp：**分阶段写入只能获取步骤知道的值（`step.seq`）：Durable的`entries.commit_seq`。 该
  发件箱记录解析的值。
-**在所有者的批次中采用：**主机在附加时给商店其批次（`attach({ failed, batch })`）;
  适配器的围栏在`batch.within(…)`中运行其`adopt`（加入正在运行的批处理，否则打开一个）;Chord自己的
  交易保持他们的`batch.commit`。 没有主机，`adopt`运行正常。

### 1.4错误：Durable的Storage语义（D4）

- 该步骤记录了它自己的代码在事务回调中抛出的错误。 拒绝后端
  这是非常错误的事务是一个**拒绝**：门面回滚（失败的`ROLLBACK`到达我们作为
  另一个错误，节点上的`AggregateError`），提交拒绝，没有任何东西被采用，分配器保持其引发
  值，商店继续。 任何其他拒绝（`BEGIN`，`COMMIT`，`ROLLBACK`，一个投掷`adopt`）是未知的
  结果：商店停止（`storage_failed`）。 检查Cloudflare门面以保持相同的身份;一个测试
  在`BEGIN`、车身、`COMMIT`和`ROLLBACK`两个司机的正面注入故障。
-**拒绝的错误到达所有者不变**（Durable的套件匹配其消息）;商店对其进行分类
  对于Chord的所有者：一个`int` `CHECK`失败（节点上的SQLite扩展代码`SQLITE_CONSTRAINT_CHECK`;错误
  Durable对象（没有扩展代码）上的消息是`invalid/args`和
  仅失败该事务;Chord提交的每个其他拒绝（引擎的计数`UPDATE`/`DELETE`，
  live-address index,a primary key,the saturated allocator,a backend error in a statement)失败对象live
  （`object_failed`，`broken`：内存和磁盘不同）。
-**6a的所有者：**a拒绝`self.tx`拒绝上述错误，对象失败如上；a拒绝
  迁移提交（一个块，（A）或（Z））整个回滚，激活`broken`失败，表保持不变
  `migrating`，早期提交的块停留；拒绝的作业开始拒绝开始；拒绝的结果或完成提交失败的对象（记录和
  内存不同意）;携带持有更改（D8）的拒绝提交失败对象。
-**读取：**读取的回调返回数据，从不抛出请求：适配器的请求检查（未知
  会话，光标，文档不保留的历史记录）发生在被保护的读取返回后，从标记
  结果，因此只有后端错误使存储失败。 商店为读取多个查询提供读取事务
  那必须看到一个状态（S4）。

### 1.5文档引擎

-**地址：**`(owner, namespace, kind, key?)`：`owner`所有者名称;`namespace`适配器的分区，声称
  与所有者（Chord：`chord`用于文档，`chord.jobs`和`chord.job-states`用于持久运行；Durable：
  文档的范围，`session`，`conversation:<id>`，`task:<id>`，Durable的范围需要读取）;`kind`和`key`作为适配器写入它们（Durable JSON-编码两者,
  作为其索引字符串）。 每个地址一个实时记录（部分唯一索引）。
-**`history`每条记录（R1）：**`none`（Chord：旧的修订版本在新的基础上删除;行和修订版本在
  退休），`latest`（Durable的会话，任务和最新的会话文档：旧版本下降;行
  在退休时与`retired_at`保持），`rewindable`（没有下降;行保持）。 `retireDocument`读取记录
  并适用其规则。
-**显式id：**一个创建可以携带它的id（Durable mints前面），否则分配器给出一个。
-**没有已知修订的更改：**一个写入没有修订的适配器（Durable）阶段一个读取的更改
  步骤中的记录并使用其修订；计数的条件`UPDATE`保持保护。
-**`meta`：**Durable的`fork`政策和`history`细节住在记录的`meta`。
-**在一个点上读取：**`find(address, at)`，`load(id, at)`（`at`或以下的基数加上它的三角洲，
  版本基础的），`list(owner, namespace, at, kind?, limit, after?)`按id，半开寿命
  (`createdAt <= at < retiredAt`);记录携带`retiredAt`。 新索引（存储架构版本2）:
  `(owner, namespace, kind, key, created_at)`，`(owner, namespace, id)`，修订`(document_id, kind, seq)`;他们的
  测量Chord的提交门上的成本。

### 1.6存档和批处理应用

-**格式1增益**（没有部署）：`document.create`携带`history`，`retiredAt?`和`meta`;a
  `document.revision { id, seq, content }`(`content`一`DocumentContent`:`{ kind: "base", version, value }`或`{ kind:
  "delta", version, ops }`)part per keep revision,in seq order after its create;for
  实时`none`和`latest`记录仅导出当前基数及其增量（作为6a）;一个退役的`latest`记录
  仅作为其记录导出（无基数：其内容在退休时被删除）；对于`rewindable`，每次修订,
  包括退役记录。 导入检查：seq顺序的修订，基数优先，`seq <= lastSeq`，生命周期
  在一个地址从不重叠（第二个实时记录仍然被拒绝），每个版本的版本；`end`计数
  包括修订。
-**批量申请**（`applyBatch(store, commits, ctx)`，内部）：拒绝，而任何所有者持有对商店的索赔
  （一个对象或一个`StoreStorage`：它的内存将过时）并通过存储的提交队列运行;`commits[0].seq`遵循`lastSeq`（S5）;批处理的一个后端事务，每次应用写入
  通过上次提交的seq、`lastSeq`和`nextId`设置；applier处理每种`StoreWrite`类型
  （`alter`，`dropIndex`，`update`/`updateWhere`/`delete`/`deleteWhere`及其记录的计数和版本,
  `document.change`,`document.retire`,`document.revision`)，根据商店的记录（信任边界）进行检查;
  与记录的计数不同的计数停止应用并标记存储发散（S17）：每隔一段时间
  `applyBatch`拒绝。 测试将商店的发件箱重放到空商店中，并比较出口清单
  包括在内。

## 2. `StoreStorage`：Durable的`Storage`在商店（D1，D2）

在Durable的`src`（一个普通的pi模块）中，导入Chord v2（`@earendil-works/chord`，然后`/next`）用于
商店和下面的适配器表面，标记为适配器的内部。 它通过Durable的存储
sqlite `:memory:`上的一致性套件和跨重新打开（一个包装器，在之后关闭并重新打开存储文件
每次提交，Durable的（harness）和Durable的Session和harness测试文件都在其上运行。

### 2.1开口和适配器表面

`StoreStorage.open(store, owner, ctx)`:claims `owner`(1.1);通过store的table声明其表
准备（`self.table`采用的路径：在最新版本创建或迁移）；将分配器提升到
`max(record_ids.id) + 1`，饱和在`Number.MAX_SAFE_INTEGER`（一个索引读取;涵盖通过导入或构建的商店
batch apply）;附加到商店的主机
批，如果有一个。 Chord为其导出：`StoreOwnerTables`（声明并准备所有者下的表）,
暂存表写入和引擎写入，步骤读取器，读取事务，`mintId`，带围栏的提交。 其
`close(context)`拒绝新呼叫（"StoreStorage已关闭"），等待其正在进行的呼叫，然后释放其声明；商店保持开放（
app拥有它）。

### 2.2表格

每行携带记录的索引列和整个记录作为`json(unknown(), { version: 1 })`;索引
必须保持无损的字符串（`kind`，`request_id`）持有Durable的JSON编码;索引列是非`opt`，因此
不存在的值采用没有编码值的哨兵（`0`表示不存在的所有者id，id从2开始；`""`表示
没有请求id，JSON编码的字符串以`"`开头）。 SQLite的partial head index是表`entry_heads`
（builder，2026-10-27：`(conversation_id, has_head, id)`上的索引每次提交花费约5.5μs;该表被写入
仅适用于具有头部的条目，并且在两条路径上更快）。

| 表 | 钥匙 | 列 | 索引 |
| --- | --- | --- | --- |
| `record_ids` | `id` | `record_type str` |  |
| `conversations` | `id` | `owner_conversation_id int`, `owner_task_id int`, `record` | `(owner_conversation_id, id)`, `(owner_task_id, id)` |
| `entries` | `id` | `conversation_id int`,`commit_seq int`(盖章),`record` | `(conversation_id, id)` |
| `entry_heads` | `id` | `conversation_id int`（每个条目一行，带有`head`，用它编写） | `(conversation_id, id)` |
| `tasks` | `id` | `conversation_id int`, `kind str`, `status str`, `abort_requested int`, `background int`, `record` | `(status, id)`, `(conversation_id, id)`, `(kind, id)`, `(abort_requested, id)`, `(background, id)` |
| `submissions` | `id` | `conversation_id int`, `request_id str`, `status str`, `record` | `(conversation_id, request_id)`, `(conversation_id, id)`, `(status, id)` |

### 2.3提交

`commit(writes, adopt, ctx)`阶段一个复合写入并调用存储的提交与`{ admit: () => true,
adopt: (seq) => adopt(seq) }`（在主机的批处理中采用，1.3）。 在步骤中，复合写入做了什么
`SqliteStorage`在它的事务中执行，步骤的读取器是：`checkGlobalIds`（一个已经被
另一种记录类型，两次写入的对话，条目或文档：Durable的消息），每个文档的操作
`prepareDocumentActions`/`checkDocumentActions`（每个文档一个内容命令，版本上的增量，一个活的
每个地址的化身："已经有一个当前的化身"），那么表`put`s（`record_ids`仅适用于尚未的id
由相同类型声明），然后在两个传递的文档：首先已经存在的每个文档（其内容,
然后它的退休），它释放了这个提交的创建需要的地址，然后是创建和复制（每个
随着它的退休，创建-加-退休是一个空的一生，`createdAt = retiredAt = seq`）。 Durable的
"reconstructs rewindable documents"案例（地址A的`create secondId`，地址A的`retire firstId`，地址A的`change firstId`）
需要这个命令。 副本（`document.copy`）之前解析
步骤（S11）：源读取在它的点，检查副本的记录（"在副本批处理中更改"）,
种，钥匙，历史，叉），作为携带基地的创作进入。 拒绝检查拒绝与Durable的消息（a
拒绝，1.4）：商店继续，Durable的Session失败（`GuardedStorage`）。

### 2.4阅读

`conversation`，`entry`（两个重载，`commitSeq`从其列），`findLatestHeadMarker`，`scanEntries`（两者
订单，叉链（如`SqliteStorage`），`task`，`scanTasks`，`submission`，`scanSubmissions`,
`submissionByRequest`，`scanConversations`：查询表，Durable的游标（`scan.ts`）;
`findDocument`，`document`（一个读事务），`scanDocuments`：引擎在一个点（1.5）的读取。 请求错误
（`StorageRequestError`）在保护读取（1.4）之后抛出。

### 2.5成本

每个提交的语句，作为门测量它们：一个条目追加，一个`record_ids`检查读取，`record_ids` put,
条目put，元更新（4;`SqliteStorage`5）;文档增量，记录读取，修订插入，
计数更新，元更新（约4-5;`SqliteStorage`约7）。 每个`put`一个编译行检查和JSON
索引字符串的编码。

## 3. `self.follow`:Durable作为Chord来源的观点(D9,R4)

工厂中的`self.follow(attach)`返回一个`Watchable`（一个状态成员，一个派生源，一个`on`源）;
`attach(observer, ctx)`返回`Promise<{ value, detach } | undefined>`(Durable's `Observation`;`undefined` for an
缺席`observeDoc`地址）。 在6b中，它用于打开Durable（本机的值）的对象内部;达到
来自其他对象的Durable是slice8的（注册表项中的Harness，结转）。

-**激活：**在本地打开后，在成员被检查并派生计算之前：Chord使
  观察者和调用`attach`;在解析之前到达的调用将排队并按顺序应用于`value`;a拒绝
  或者`undefined`附加会像失败的依赖关系(`transient`)那样使激活失败；失败的激活会分离
  什么附加。 这次尝试的结局是分离的.
-**调用：**正在运行的批处理（商店中的Durable的`adopt`）内的调用首先应用排队的调用，然后标记
  该批处理中的源；任何批处理外部的调用（Durable的延迟提交、`#hold`和任务图的
  `blocked`刷新，即使在商店上;任何不是商店的Durable存储）排队，下一个批次
  microtask应用排队的所有内容。 一个提交的两个视图的派生在一个计算中看到两个变化。
-**Ends(R4):**`failed`失败活动对象`transient`(报告一次作为`object_failed`与该失败,其
  identity的退避，一次结束的几个源失败一次;它的重试重新打开Durable并再次附加）;`ended`是最终的:
  一个挂起的退休调用首先到达源的watch（Durable的`endAfterDelivery`），然后它们结束`ended`;
  该成员保留其最后一个值；一个新的`watch`在一个结束的跟随源上打开该值并一次结束`ended`。

## 4. 持续工作(D5-D8,R3)

`persist: { resume: "rerun" | "abandon" }`仅在具有空参数的`local`类型中（P3，在`self.job`）;持久作业
需要具有`persist: true`和`checkpointWhen`的状态定义，如果它具有状态，并且只有JSON结果（没有`bytes()`,
申报时拒绝）。

### 4.1记录

每个未解决的运行都是命名空间`chord.jobs`中的键控持久化文档（键入作业名称，键入运行id,
`history: none`）;它的状态是命名空间`chord.job-states`（同种和键）中的键控持久化文档，所以两个
共享州定义的工作永远不会满足。 记录:

```ts
{ version, fingerprint, args, key?, trace?,
  phase: "pending" | "running" | "stopped" | "finishing" | "blocked",
  restarts, finishFailures, abort?: true, blocked?: "finish_failed" | "version",
  outcome?: { kind: "done", result } | { kind: "failed", error: StoredJobError } }
// StoredJobError: { kind: "threw", error: WireError } | { kind: "aborted", reason } | { kind: "restart_limit", restarts }
```

错误以线错误格式存储（`PluginError`的代码、消息和细节仍然存在）；存储的结果是
重建为内存中的一个。

### 4.2过渡

| 活动 | 写入（除非注明，否则一次提交） | 之后 |
| --- | --- | --- |
| 开始 | 录`pending`,状态`initial()` | 在现场尝试中调用 |
| 预订（`run`之前） | 录`running` | 调用`run`（计数后崩溃） |
| `ctx.state.change` | 状态;记录的`restarts: 0`只有当它不是0 |  |
| 中止(D7) | 记录`abort: true`（在线）；信号在提交后触发，在批处理之外；行被释放，然后`abort`加入`run` | `"marked"` |
| `run`沉降 | 保持状态刷新（D8），记录`finishing`与结果 | `finish`在现场尝试 |
| `finish`失败 | 记录`finishFailures + 1`;在5`blocked: "finish_failed"` | 在退避后重试，在重新加载时阻塞运行 |
| `finish`成功 | 记录删除，状态退休（Q9），用`finish`写的 | 奔跑平息了 |
| 清洁停止（主机关闭，本机重新启动，R3的密封） | 停止运行写入`stopped`，保持状态刷新，由关闭写入器 |  |
| 激活（每个对象加载一次记录；每次实时尝试恢复等待的内容） | 每个`running`记录：`restarts + 1`（或者，在5，`failed { restart_limit }`和`finishing`，`job_interrupted`报告）;`stopped`和`pending`：回到`pending` | 映射，键，活动计数，`running`在任何东西运行之前重建;`rerun`调用，`abandon`记录`failed { aborted, restart }`;中止标记的运行完成`aborted`而没有`run`;`finishing`恢复`finish`;`blocked`停留;另一个作业版本的记录，或具有另一个指纹的相同版本的记录是`blocked: "version"` |

-**密封后的重试（R3）：**密封停止的运行只有在其旧的运行后才会被下一次现场尝试恢复
  调用解决（以`closeTimeout`为界，作为流失；一个调用超过它的围栏，它的运行恢复
  然后），所以忽略其信号的`run`永远不会一次运行两次。
-**接近的作者：**在对象的末尾，在排水之后和文件下降之前，一个提交通过印章
  （Durable的`writeAtClose`）：运行结束时停止写入`stopped`，保持状态刷新；运行其`run`
  耗尽的时间也被围起来并写入`stopped`；阻塞的持久运行保留它们的记录（只被丢弃）
  `abort`)。 内存中运行保持6a的规则。
-**固定：**未解决运行的记录和状态文档留在内存中（从不驱逐）：`ctx.state.value`和
  `running`同步读取它们。
-**指纹：**作业的指纹（args，结果，状态）被存储;不匹配是`blocked: "version"`（解决
  由切片7)。 以极限结束的运行报告`job_interrupted { object, job, id, restarts }`（一个新的`HostError`）。

### 4.3延迟状态(D8)

正如Durable所持有的那样：插槽采用并一次发布更改（`valueVersion`领先于存储的内容），保持
在`PendingOps`中持有的操作（当`checkpointWhen`选择一个时，一个基本标志），并且运行的文档保持固定;
状态文档的下一个立即更改将持有的ops和它自己的ops存储为存储的修订版本上的一个增量
（或一个基地）；每个对象一个前景计时器，用于最早的截止日期（`withinMs`，默认1,000ms，`Infinity`等待
对于其他人；负数或非数字`withinMs`是`invalid/args`）；结果的提交和接近的作者
存储持有的内容；仍然存储有围栏调用的持有更改；崩溃会丢失它。 延迟更改
将重置`restarts`存储一次（重置必须是持久的）。 在内存作业中，该选项被接受，
什么也不做。

## 5. 基准和测试

-**门**（"性能和内存栏"）：Durable的存储基准（`test/storage.bench.ts`，每次读取和读取
  写案例，1k和10k）和`test/conversation-view-bench.ts`上的`StoreStorage`对`SqliteStorage`，发件箱关闭
  （其成本单独报告）：每个热路径在大约5％内，每个op的分配和保留内存不会更糟。
  噪声；Chord的6a提交门再次与新的索引和分配器；持久的作业开始和状态变化
  针对内存中的报告（磁盘提交不保留到内存中的编号）。
-**测试：**一致性套件（两个夹具）;D4矩阵（`BEGIN`，body，`COMMIT`，`ROLLBACK`）;a
  拒绝的Durable提交保留存储；拒绝的Chord提交失败其对象；`CHECK`失败仅其
  事务；拒绝的迁移块；多查询读取内部的请求错误保留存储）；分配器（一个
  mint在一个正在运行的Chord步骤中，跨越重开的饱和，一个被拒绝的步骤的间隙，重放恢复`nextId`）;
  通过发件箱和应用程序创建-加-退休和更改-加-退休；在退休的`latest`上的某个点上读取
  和`rewindable`记录;导出和导入可倒带历史记录和混合Chord和Durable数据;`applyBatch`
  （每一种，重播相等，一个发散计数）；`self.follow`（每个提交一帧，一个派生两个视图,
  在商店外的一批电话，早期的电话，缺席的`observeDoc`，`failed`和`ended`，之前的退休
  结束）;持久作业（每次4.2的转换，预订和`run`之间的崩溃，关闭期间的崩溃
  写入器，密封和重试，重新启动计数及其重置，限制，完成失败计数跨越崩溃，中止
  加入和存储，中止比赛结果，延迟状态合并，刷新结果和关闭，固定过去
  保留）；GC（关闭`StoreStorage`，结束跟随源，取消中止服务员，延迟计时器，结算和
  下降运行）。
-**示例：**Durable的`test/examples/35-durable-on-the-store.ts`（具有Durable的Session和Chord商店的worker
  对象在一个存储上，导出存档）和`36-durable-views.ts`（Chord的测试不导入Durable）;
  Chord的`28-persisted-jobs.ts`。

## 结转

来自`slices.md`"切片6b"：持久作业（所有这些，包括完成失败计数），`StoreStorage`（ids，fork）
副本，`adopt`在批处理中），Chord源在Durable的视图上（`self.follow`），批处理应用程序;
`job.abort`异步并存储。

## 结转左

切片7：`blocked: "version"`在重新加载时解决；代码不再声明的作业运行；阻塞的运行重试
重新装填。 切片8：来自其他对象的Durable视图（注册表项中的Harness）。 切片9：跟踪载体的
使用。
