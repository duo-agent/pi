# 切片6a：商店（规格）

状态：**已构建**（2026-10-27：四个构建审核轮次和六个修复轮次；稍后的规则在决策日志中
2026-10-27条目和`design.md`，这赢得了这个规范）。 是：**准备构建**（2026-10-27；第二次规格审查由其多数决定，第15节），由重新设计会议后编写
第一次规格审查（`/tmp/s6a-review-{astra,fable,opus,sol}.md`）和业主的决定2026-10-26和
2026-10-27，包括一般模型讨论（方面，尝试，密封围栏，键控成员）。 指导规则
（所有者）：简单，快速，正确;Chord和Durable尽可能对齐。

建筑6a的单一来源，连同：`design.md`阅读全文；商店书籍`store/book.md`；
决策日志`packages/chord/docs/decisions.md`（后来的条目获胜；被取代的部分被标记），特别是"
存储",S1-S17,W1-W14,P2,P3,"平列","查询运行器","索引定义被记录",R8,R12-R15,D9,D10,
"Slice6first decisions","One retirement mechanism","Text is plain UTF-8,in code point order",and every entry of
2026-10-26和2026-10-27从"主机的商店和它是如何打开的"到"切片6a小件物品";特征图和
`slices.md`的结转（切片6a）;根`AGENTS.md`部分"Chord v2代码样式"。 基于slice5构建
(`4a5b45c45`)，适配共享的`watch.ts`(`cc2d61f53`)和pi `8025c414d`(`runCounted`)。

6a构建存储并将Chord的持久化数据放在其上（表，持久化文档，键控状态成员），以及
重做商店需要的构建切片的三个部分：facets只声明，objects拥有他们的文档，line
和作业运行跨越尝试，和密封围栏。 商店上的Durable（`StoreStorage`），持续的工作和
`durableView`是6b。同步不是一个切片：存储保留一个可选的发件箱，同步层将读取。

**单词。****对象**是一个身份（类型，params，主键）;**尝试**是一个尝试激活它
（工厂，引用，本地，成员，派生，例程）。 A**seq**编号一个提交，每个存储一个计数器;
**`lastSeq`**是商店最后一次提交的seq。 A**写入**（`StoreWrite`）是商店（`put`）的一个变化,
`update`,`updateWhere`,`table`,`index`,`document.create`,...);发件箱中的a**commit**是一个seq的写入;a
**批处理**是同步船舶的提交`from..to`；**存档**是清单，从0到`lastSeq`的写入和
`end`。 **行**序列化一个对象的事务；**提交队列**仅序列化存储的提交步骤。 A
**pin**保持一个键控文档的一个键加载。

## 这个切片后应用程序可以做什么

```ts
// the start code of a session's worker
const db = await openNodeSqliteDatabase(join(dir, "session.sqlite"));          // chord/sqlite/node
const store = await openStore(sqliteBackend(db), ctx, { outbox: false });       // omitted: keep the persisted setting
const worker = createHost<P>({ address: Session({ id }), principal, store, onError });
…
await worker.close(ctx);
await store.close();                                                            // the app owns the store

// contracts
const NoteSchema = obj({ title: str(), body: str(), author: str() });
export const NoteStore = local("notes.store", {
  version: 1, params: {},
  members: {
    notes: keyed(NoteSchema),                                                   // a keyed state member
    create: method(obj({ title: str() }), str()),
    rename: method(obj({ id: str(), title: str() })),
    remove: method(obj({ id: str() })),
  },
});
export const NoteView = remote("notes.view", {
  version: 1, params: { session: str(), id: str() },
  placement: ({ session }) => Session({ id: session }),
  variants: {
    editor: { state: { note: NoteSchema }, methods: { rename: method(obj({ title: str() })) } },
    reader: { state: { note: obj({ title: str(), body: str() }) } },
  },
});

// a plugin: the facet only declares
const Note = defineState("notes.note", {
  schema: NoteSchema, version: 1, initial: () => ({ title: "", body: "", author: "" }),
  keyed: true, persist: true, checkpointWhen: (_v, _ops, info) => info.deltasSinceBase >= 64,
});
const Edits = defineTable("edits", {
  version: 1,
  columns: { id: str(), path: str(), at: int(), note: opt(str()), meta: json(EditMeta, { version: 1 }) },
  key: ["id"],
  indexes: { by_path: ["path", "at"] },
});

export default defineFacet((host) => {
  host.serve(NoteStore, (_, self) => {                     // local, empty params (P3): host lifetime
    const notes = self.state(Note);                        // persisted, keyed, evictable
    const edits = self.table(Edits);
    self.on(notes.at("pinned"), async ({ value, retired }, ctx) => { … });   // routines live in objects
    return {
      notes,
      create: async ({ title }, ctx) => {
        const id = uuidv7();
        await self.tx(async (tx) => {
          tx.put(edits, { id: uuidv7(), path: `notes/${id}`, at: Date.now(), meta });
          (await tx.draft(notes, id)).title = title;
        }, ctx);
        return id;
      },
      rename: ({ id, title }, ctx) => notes.change(id, (d) => { d.title = title; }, ctx),
      remove: ({ id }, ctx) => notes.retire(id, ctx),
    };
  });
  host.serve(NoteView, ({ id }, principal, self) => {      // a view with params: only in-memory state of its own
    const store = self.get(NoteStore, {});
    const note = store.notes.at(id);                       // pins key `id` while this view lives
    if (principal.kind === "owner") {
      return { variant: "editor", members: { note, rename: ({ title }, ctx) => store.rename({ id, title }, ctx) } };
    }
    return { variant: "reader", members: { note: self.derive([note], ([n]) => ({ title: n.title, body: n.body })) } };
  });
});

// a browser tab: an ordinary hold of the view
const view = await tab.get(NoteView, { session: "S1", id: "n-42" }, ctx);
const watch = await view.note.watch(ctx);
watch.start(async ({ value, retired }) => (retired ? showDeleted() : show(value)));

// tables
await self.tx(async (tx) => {
  const old = await tx.get(edits, { id });
  tx.update(edits, { id }, { note: "fix" });                                    // plain values
  tx.updateWhere(edits, (e) => prefix(e.path, "a/"), (e) => ({ path: replacePrefix(e.path, "a/", "b/") }));
}, ctx);
const page = await edits.page(query(Edits).where((e) => eq(e.path, p)).orderBy((e) => e.at, "desc"), 20, ctx);

// export and import
await pipeline(Readable.from(encodeJsonl(store.export(ctx))), createWriteStream(archivePath));
const copy = await importStore(sqliteBackend(otherDb), decodeJsonl(createReadStream(archivePath)), ctx);
```

## 1. 对已构建切片的更改

### 1.1Facets only declare（决定"Facet文档被移除"，"Facets only declare"）

Facet的设置只声明`host.serve`和`host.references`（`self.contribute`随slice8一起提供）。 已删除:
`FacetSelf`（设置单独使用`host`直到slice8），facet文档（`FacetSelf.state`），facet例程
（`FacetSelf.on`/`onLive`），平面的`Documents`和行，跨两行的锁定顺序，`Documents.facet`,
`Transaction.#facetLine`/`close()`，小平面水合和常规在`host.ts#setUp`开始，小平面在
`#close`，`ChordHost.#facets`超出了名称，以及它们的测试（`facet.test.ts`，
`routines.test.ts`和`documents`/`transaction`测试，`support.ts`助手）。 在`load`（a）之后，平面不能失败
投掷设置仍然拒绝`load`，切片2）。 一个事务只复盖它自己的对象。

### 1.2对象拥有文档，行和作业运行（决定"文档和行属于对象"，"作业运行属于对象"）

-**插槽和手柄。**对象（`ChordObject`）每个声明的文档名称（跟踪器，存储的
  版本和指纹，引脚）和线路。 每次尝试的`self.state(def)`返回一个绑定到
  尝试的印章 token 和定义的版本;旧句柄保留他们的 token 和版本（R15：旧代码）
  一个槽迁移过去它的版本抛出，每个读取和草稿一个整数比较）。 同名有更高
  版本在访问时迁移（在内存中也是如此）;具有另一个指纹的相同版本是`broken`;一个翻转
  `keyed`或`persist`为`broken`。 每次尝试都会检查"声明两次"。
-**一生。**插槽从对象的第一次激活到结束，跨越重试、失败和本机
  重新启动。 `initial()`每个插槽取一次（当声明定义更改时再次取一次）。 新的内存插槽
  当工厂返回时，工厂不再声明被丢弃（从不在投掷工厂上）；持久的声明被丢弃
  只有他们的追踪者。 持久性单例每个对象加载一次，每个驻留一次键数据，在失败后再次加载一次
  负载或下降（第15节）。 内存状态
  在失败中存活并重试;结束对象将清除它。
-**作业运行。**每个作业名称对象保存记录、密钥、活动计数、`running`、运行状态文档和
  挂起的操作；尝试保存实现（`run`，`finish`）和正在运行的调用（其耗尽，其
  封）。 运行的状态发生变化，其结果由运行自己的调用来控制；`finish`在当前的实时运行中运行
  尝试（完成运行等待一个）；新代码不再声明的作业的运行停留在`blocked`；运行
  等待活动尝试仅在活动尝试或激活时使其对象保持活动状态。 `Job.seal`火灾
  仅信号;服务员在对象的末端拒绝。
-**watch和watch。**派生与他们的尝试分离，下一次尝试的派生附加到相同的插槽。
  常规watch以其尝试的ctx取消而结束，从不以插槽下降而结束。 本地引用重新绑定每个状态
  当对象的新尝试生效时，成员按名称，作为远程引用重新持有并获得新的快照:
  他们的成员watch在尝试（文档和派生一样；一帧从最后一个值）和一个
  consumer's derive over a member从新尝试的成员重新计算。 当对象失败或激活时
  同样，成员保留他们的最后一个值并且没有得到帧;构建器在`members.ts`中的一条规则中说明了这一点。
  键一个引用持有一个键成员（`at(key)`，`watch(key)`）遵循对象的尝试相同的方式（修复
  第3轮）。 失败的派生会在其后源的每次更改和重新绑定时治愈;失败会到达watch
  `failed`调用（决定"失败是watch调用"，修复第4轮）。

### 1.3海豹围栏（决定"海豹围栏"）

-**token。**每个尝试都有一个seal token;每个作业运行调用它自己的（对于`ctx.state.change`和它的
  结果）。
-**在使用：**密封后，通过尝试的手柄的新工作被拒绝与`released`：`self.tx`，`ctx.get`
  （它首先检查呼叫的中止信号，在创建任何东西之前），作业开始，例程开始。 尝试的
  引用保持可用于其自己的土着人的关闭，然后被释放。
-**At commit:**一个commit在进入store的commit步骤时被检查(sealed:rejected `released`,nothing
  写入，而不是存储故障）和at采用（在当前时被承认，在SQL期间被密封：持久，采用到
  对象的插槽，其暂存的作业更改被采用到对象中，它们的调用推迟到下一个活
  尝试;处理程序的`self.tx`与`fn`的结果，Durable的规则解析）。 内存中的提交在内部进行检查
  的批次。 商店通过其接口获取检查：`store.commit(writes, { admit, adopt }, ctx)`（第15节）。
-**行：**在印章处，尚未进入步骤的尝试的事务被中止，行
  释放；一个已经开始的步骤在尝试的拆卸完成之前完成。
-**清理仍然运行**密封后：`ctx.get`引用在拆卸时释放的卡住调用，存在条目,
  `host.activity`计数。 现有的启动守卫停留（`ChordObject.#run`的尝试身份，`Job.#invoke`，a
  `ctx.get`（其呼叫结算后）。
-**不是替换：**一个纯粹的交换（切片7）保持尝试。 Chord之外的原生效果是插件的;
  他们的`close`很荣幸。

### 1.4a live object can fail(决定"a live object can fail")

所有者的运行时失败（`migrate`在访问时失败，存储的版本比代码更新）密封了实时
尝试并使对象`failed`与`broken`原因：调用拒绝一次与原因（触发调用
也是如此），状态成员保留他们的最后一个值（相同的主机读取返回它们），并且在提交之后没有帧
承认步骤（那些采用和发布一次），当地人关闭，插槽停留;`onError`得到`object_failed { object, cause }`
一次;通过重新加载或`ref.retry()`恢复（新尝试;只有失败的加载被重做）。 活的受养人住着;
他们对它的呼吁失败了。

### 1.5较小的变化

- `ctx.get`首先检查呼叫的中止信号（结束的处理程序不创建任何内容）。
-**名称**（决定"受限制的名称而不是分配的表名称"）：对象类型名称和主机类型名称使用
  `[a-z0-9@/._~-]+`，小写，在声明时检查（`contracts/declare.ts`，`host-kind.ts`）;`hostKind("client")`
  被拒绝了。
-**错误：**一个新的`HostError`类型`storage_failed { error }`和`object_failed { object, cause }`;一个新的原因
  协议的原因列表中的`unavailable/storage_failed`（固定列表的测试更改;`PROTOCOL_VERSION`
  保持1直到p3船舶）。
-**键控句柄**获取上下文：`get(key, ctx)`，`keys(ctx)`（代码点顺序，在内存中也是如此），`watch(key, ctx)`
  （决定"切片6a的三个代码问题"）。
-**`retired`在电线和来源**（决定"一个退休机制"）：`Source.advance`取`retired`;
  `Subscriber.next`得到它;`Singleton.remove`发送`{ value: initial(), ops: [["r", initial()]], retired: true }`;
  一个`state`条目列出了退休成员（`retired: [index]`），在其窗口已满时保留（或直到
  消息携带它，如`#failed`），验证为成员索引；在退休源上的派生携带标志;
  `bound`快照没有标志。

## 2. 那家商店

-**打开：**`openStore(backend, ctx, { outbox? })`与`sqliteBackend(db)`在任何`SqliteDatabase`（节点通过
  `chord/sqlite/node`，Durable对象通过`chord/sqlite/cloudflare`，sqlite-wasm后面）。 没有手写的
  内存后端：测试使用SQLite `:memory:`到`chord/sqlite/node`。 后端接口是内部的；
  便携式核心不导入节点模块. 没有`openNodeStore`快捷方式。
- `openStore`运行存储自己的架构迁移(`applySqliteMigrations`)，检查文件是否使用UTF-8
  编码，并读取元数据一次：`lastSeq`，发件箱设置，表定义（版本，状态，列
  与`json(...)`版本和指纹，索引定义）和文档id计数器（S10）;在内存中从那时起
  on（每个商店一个writer），坚持每次更改它们的提交（S9）。 内存中的元数据仅在之后更改
  `COMMIT`返回。
-**Lifetime：**应用程序拥有商店;主机永远不会关闭它（6b的Durable Session共享它）。 `store.close()`（无
  上下文，如Durable的`Storage.close()`）等待正在运行的步骤，拒绝排队的提交，运行导出和读取
  使用`released`，关闭后端;幂等，也在`storage_failed`之后。 没有存储的主机失败对象
  在激活时声明持久化数据（`broken`，"persist需要存储"）。
-**`storage_failed`通过存储调用一次的内部侦听器到达主机**；主机报告
  `{ kind: "storage_failed", error }`一次并自行关闭。
-**发件箱**（决定"发件箱是可选的，内部和版本"，小项目3-4）：打开
  `{ outbox: true }`，关闭与`{ outbox: false }`，一个省略的选项保持持久设置（新商店：关闭）。
  将其打开记录"来自seq N+1的发件箱";将其关闭会删除其提交。 A表`outbox(seq, format, writes)`
  在后端，写在步骤的事务中;`store.outbox`是没有发件箱（类型化）的`undefined`。 那家商店
  持续一个楼层（在N打开时为N，由`trim`推进）：`store.outbox.read(afterSeq, limit, ctx)`返回
  `{ seq, writes }[]`在当前的`format`（旧的向前走，一个较新的拒绝与数据完好无损）为
  `floor <= afterSeq <= lastSeq`并拒绝任何其他`afterSeq`（`invalid/args`）;`store.outbox.trim(throughSeq,
  ctx)` is idempotent, rejects beyond `lastSeq`，不接受seq并在提交队列之外运行（由
  后端）。 没有可插拔编码。

## 3. 提交步骤

-**每个存储一个提交队列**仅序列化步骤;每个对象为整个事务保留自己的行。
-**一个步骤：**密封围栏检查;`BEGIN`;写入（行，修订，发件箱提交时有发件箱,
  新的`lastSeq`）;`COMMIT`;然后所有者的`adopt(seq, ids)`在一个`host.batch.commit(...)`（W1），所以每个来源
  触摸的提交在步骤中标记，并且在每个链接发送一条消息后立即刷新。 下一步开始
  只有在`adopt`返回后（S1）。 文档id在步骤中分配（与seq单调）并传递给`adopt`。
-**接口**（内部，Durable的形状）：`store.commit(writes, adopt, ctx): Promise<number>`。
-**seq：**每个商店一个计数器，严格增加;空提交不需要。
-**错误**（决定"存储错误：Durable的规则"）：步骤中的任何后端错误都是`storage_failed`：存储
  停止，每次以后提交和读取拒绝`unavailable/storage_failed`，主机关闭。 插件错误被拒绝
  当写入被暂存（`invalid/args`）并且永远不会到达步骤时。 一个seal-fenced提交被拒绝`released`之前
  `BEGIN`。 读取的后端错误是`storage_failed`，除非读取的`ctx`被中止（`aborted`）；无效
  参数（外部游标，坏键）在后端（`invalid/args`）之前进行检查。 抛出的`adopt`是
  `storage_failed`。 接受：整数溢出超过2^63在批量`add`是致命的。
-**计数**通过`chord/sqlite`的`runCounted`（pi `8025c414d`），只有在计数重要的地方：批量写入，
  发动机的条件`UPDATE`，单`update`/`delete`。
-**每个提交的语句：**一个文档的增量提交大约是三个语句（修订，记录的
  `UPDATE … WHERE id = ? AND version = ?`Q，`lastSeq`），加一个`INSERT`带发件箱，加一个`DELETE`上一个
  检查点（修剪）。
-**内存中提交**永远不要进入队列，也不要采取seq：只有内存中写入提交的事务
  同步地在一批自己的（没有额外的等待，没有承诺；一个标志设置在第一次持久写，没有扫描）。

## 4. 事务（决定"Chord事务像Durable那样进入提交步骤"）

```
take the object's line
  -> run fn (only await tx.*)
  -> abort or error: discard everything, reject
  -> prepare every draft; checkpointWhen picks base or delta per persisted document
  -> nothing persisted written: batch.commit(adopt) synchronously (W12)
  -> otherwise: await store.commit(writes, adopt, ctx without its abort signal)
       queue; seal check; BEGIN; revisions, rows, outbox, lastSeq; COMMIT
       adopt(seq, ids) = host.batch.commit(() => { persisted slots; in-memory slots; staged changes })
-> release the line; settle the staged changes; drafts revoked (R12)
```

- 该行一直保持到步骤返回为止；一旦被承认，提交就会运行到它的末尾（调用者的中止不再
  计数）；内存部分采用同一步骤（P2）。
-**冷键控负载**（决定"冷键控负载在线"）：一个冷键控文档的`get`，`watch`或引脚是一个
  对象行上的作业，如Durable的`snapshot`;缓存读取不占用行;`tx.draft`在其内部加载
  事务；每个密钥一个负载，共享，每个调用者的`ctx`只结束自己的等待；一个负载安装它的
  只有当钥匙仍然不存在时才跟踪。 卸载的键控持久化文档的`tx.retire(handle, key)`找到它
  事务内部（一个读取;缺席：一个no-op，R13）。
-**一个迁移的基础**由下一个更改文档的提交写回；直到负载再次迁移
  （每个对象一次）。

## 5. 表格

- `defineTable(name, { version, columns, key, indexes? })`（更高版本通过`evolveTable`，第9节）。 `columns`是L1助手的平记录
  受限子集：`str()`、`int()`、`bool()`、`num()`、`opt(...)`和`json(schema, { version,
  migrate? })`; defaults as `int({ default: 0 })`; no nesting outside `tx.get(table, key)`（类型和声明）。 键，索引
  列和`orderBy`列是非`opt` `str`或`int`列。 每个索引都以主键结尾。
- `self.table(Def)`仅在具有空参数的`local`类型的工厂中（p3;类型错误和声明错误）,
  每个表名每个对象一次。
-**Names**（决定"Restricted names"）：表名`[a-z0-9@/._~-]+`，小写；SQL表名为
  `"<host kind>:<object type>:<table>"`（没有地址的主机使用`client`）;`:`不能发生在零件中，因此
  渲染是注射性的. 索引名称`[a-z0-9_]+`，渲染`<table>:<index>`。 列名称
  `[A-Za-z_][A-Za-z0-9_]*`，没有两个相等的忽略ASCII大小写，没有`$`。
-**布局**（S16）：一个真正的SQLite表每个逻辑表（`STRICT`，`WITHOUT ROWID`，声明的键为主
  键），每个声明列一列；一个`json(...)`列是`TEXT`加上一个隐藏整数`<column>$v`；一个隐藏
  每行整数`$v`（应用多个步骤）。 存储呈现DDL并将每个定义记录为`table`写入
  （具有类型，`opt`，默认值，`json(...)`版本和指纹，密钥，版本，状态的列）。
-**Text**("Text is plain UTF-8,in code point order"):`str()` is plain UTF-8`TEXT` comparison by code point;written
  值和每个操作数都经过`toWellFormed()`（首先检查`isWellFormed()`;仅在需要时复制）;NUL失败
  `invalid/args`;`compareText(a, b)`导出;前缀的上界是其最后一个后的下一个码点，携带
  过去的U+10FFFF（全U+10ffff前缀没有上限；空前缀匹配每个值）；`substr`偏移量
  计数码点。
-**写入时的值：**`int`一个安全整数，`num`有限，`bool`存储0/1并回读为`boolean`，`str`为
  上面;一行有每个非`opt`列，没有其他字段;每个表一个编译的封闭检查（插件的行是
  信任边界）;`json(...)`值不走（R9）。
-**可空列**（决定"可空列和`set`表单"）：`opt(...)`列是一个可选字段,
  没有`NULL`时，从来没有明确的`null`;SQL的`NULL`规则适用于每个比较。

## 6. 查询和读取

- `query(Table)`是不可变的数据：`.where((t) => …)` with `eq ne lt lte gt gte inArray isNull prefix and or not` over
  标量列，`.orderBy((t) => t.col, "asc" | "desc")`（几个，6a中每个查询一个方向）;没有连接,
  分组或投影(S12)。 默认顺序是键升序;键附加到每个`orderBy`作为
  决胜局。
-**SQL**是从查询数据生成的；值总是绑定的，标识符引用的；`limit`和游标值绑定的,
  `inArray`通过`json_each`一个JSON参数（没有32,766参数限制;`inArray([])`不匹配任何内容）。 查询
  形状是无界的（任何`and`/`or`树），因此facade的prepared-statement缓存是有界的（pi change，a fixed
  `chord/sqlite/node`中的LRU，第15节）。
-**事务外部**句柄读取committed状态：`page(q, limit, ctx, { after? })`→`{ items, next? }`,
  `rows(q, ctx)`（所有页面），`get(key, ctx)`，`count(q, ctx)`。 键是一个具有键列的对象
  （`{ id }`，`{ path, entry }`）;其他或缺失字段失败`invalid/args`。 对另一个表的查询被拒绝。
-**游标**是绑定到表，顺序列和方向的不透明字符串;解码一个是信任边界
  (`invalid/args`)。
-**内部`self.tx`**：表句柄第一（另一个对象被拒绝）;读取async：`tx.page(table, q, limit,
  { after? })` and `tx.rows(table, q)` read committed rows, stable for the transaction; `rename | add | drop | json`复盖
  事务自己的`put`/`update`/`delete`（`where`和`set`的一个赋值器，也用于叠加）;
  在表上的`updateWhere`/`deleteWhere`之后，其上的`tx.get`抛出`invalid/read_after_bulk`（W10）。

## 7. 写道

- 五次写入（S17），同步和缓冲，就像草稿的操作（检查和暂存，没有I/O，没有行;一个坏行
  抛出自己的调用;缓冲区写在步骤或丢弃）：`tx.put(table, row)`（一个upsert：整行
  替换），`tx.update(table, key, set)`，`tx.delete(table, key)`，`tx.updateWhere(table, where, set)`,
  `tx.deleteWhere(table, where)`。 手柄上没有写短柄。 缺席密钥更改的`update`/`delete`
  虚无。
-**`set`**是值的普通对象或具有类型化列引用的回调：`{ note: "fix" }`,
  `(e) => ({ hits: add(e.hits, 1), path: replacePrefix(e.path, from, to) })`;`undefined`清除一个`opt`列。
  仅在实数列上的表达式：`add sub max min concat replacePrefix coalesce when`(`when(cond, a, b)` with
  `cond` a `where` expression over the row);integer arithmetic only;every right side is evaluate against the row
  在写入之前（`{ a: e.b, b: e.a }`交换）;没有前缀的值上的`replacePrefix`保持不变。
-**写入发件箱提交**携带副本需要的东西，明确（决定"写入携带他们的版本"）:
  `put`与行，`v`和每个`json(...)`列的版本;`update`与其`set`和`count`;`delete`与
  key和`count`；`updateWhere`/`deleteWhere`与`where`、`set`和`count`（影响另一个计数的副本）
  申请，S17)。
- `$v`仅通过急切迁移步骤（内部写入形式）和`put`（表的版本）编写;`update`,
  `updateWhere`，`deleteWhere`永远不会触摸它;一个`json(...)`列的写入存储其当前版本（W11）。

## 8. 文档引擎

- 一个发动机（S13）。 地址`(namespace, owner, kind, key)`;Chord's:namespace `chord`,owner
  `<host kind>:<object type>`(w7;`client`没有地址)，输入定义的名称，输入键控文档的
  单例的key或`""`（因此live地址上的部分唯一索引也拒绝两个live单例）。 业主,
  kind、key和`meta`字符串遵循`str()`规则。
- 每个化身A记录（`id`，地址，`history: "latest" | "rewindable"`，`createdAt`（a seq），`retiredAt?`，`meta`,
  `revision`）;修订：基础（版本，指纹，值）和增量（ops）。 Chord使用`history: "latest"`（一个新的
  基地和一个退休修剪旧的修订）。
- 读取：`find(address)`，`load(id)`（base plus deltas应用一次：值，版本，指纹，`deltasSinceBase`）,
  `list(query, limit, cursor)`按键。 在较旧的seq(`at`)和`history: "rewindable"`处读取为6b。
- 写入步骤内：`document.create`，`document.change`，`document.retire`，由写入检查（每个活
  通过部分唯一索引进行地址；通过计数的条件，仅在其记录的当前版本上使用增量
  `UPDATE`;退休后什么都没有）;失败的检查是`storage_failed`（内存和磁盘不同意）。

## 9. 迁移

-**`json(schema, { version, migrate? })` columns**（"`json(...)` columns helper"）：读取旧值运行
  `migrate`并检查一次结果（R8）;读取永远不会写回;没有`migrate`，抛出一个或无效
  结果拒绝读取，所有者失败（第1.4节）；以同样的方式拒绝较新的存储版本；
  激活，具有另一个指纹的相同版本失败对象`broken`（D9）。
-**渴望迁移：`evolveTable`**（决定"第二个规格审查：多数"；所有四个审查者都接受它；
  派生的添加和删除被撤回：v1的存储不能从v3的声明中重建v2的列）:

  ```ts
  const EditsV1 = defineTable("edits", { version: 1, columns: { id: str(), file: str(), at: int() }, key: ["id"] });
  const EditsV2 = evolveTable(EditsV1, (t) =>
    t.rename("file", "path").add("dir", str({ default: "" })).rows((row) => ({ dir: dirname(row.path) })));
  const EditsV3 = evolveTable(EditsV2, (t) => t.drop("dir").index("by_path", ["path", "at"]));
  host.serve(FileHistoryStore, (_, self) => { const edits = self.table(EditsV3); … });
  ```

  -**历史。**`defineTable(name, { version, columns, key, indexes? })`是一个完整写入的基础（没有`migrations`
    option);`evolveTable(prev, (t) => t…)`追加`prev.version + 1`(合约的`Increment<N>`)及其编辑返回
    给出的编辑器（合同规则，检查）。 每个版本都是物化和指纹
    声明（`TABLE_FORM_VERSION`，它自己的表单版本：表指纹被持久化，而不是发送）。 对象
    供应最新的。 一个新的基地（`defineTable(name, { version: 7, … })`）开始一个新的历史记录;它下面的商店失败
    `broken`。
  -**编辑：**`rename(from, to)`（键，索引和隐藏`<column>$v`引用跟随），`add(name, column)`（`opt(...)`
    或者使用`default`），`drop(name)`（它的索引在同一个提交中首先被删除;键列不能是
    下降），`index(name, columns)`，`dropIndex(name)`，`json(name, json(schema, { version, migrate? }))`（a
    `json(...)`列的版本更改：没有DDL，没有数据步骤，单元格仍然在访问时迁移；每更改一个表
    定义为表格版本），最多一个数据步骤：`rows(fn)`或`update({ where?, set })`。 没有钥匙或
    列型变化（`rebuild`，结转）。 编辑器的类型强制执行顺序：`rename`/`add`/`json`
    数据步骤，之后是`drop`/`index`/`dropIndex`；数据步骤的行类型是链的该点的列,
    因此，一个步骤可能会读取其版本下降的列并填充其版本添加的列。
  -**每个版本提交N：**（A）数据步骤之前的编辑为DDL加`table { version: N, state: "migrating" }`,
    一个提交；数据步骤的块；（Z）最后一个块（或`update`）与步骤后的编辑，它们的索引
    变化和`state: "ready"`，一次提交。 没有数据步骤:(A)和(Z)是一个提交. 记录写道`alter
    { table, version, edit }` per column edit (`decodeJsonl(bytes: AsyncIterable<Uint8Array>)`), `index`/`dropIndex`, `table { version,
    state, columns, key, fingerprint }`; the applier renders DDL from them. Resume at `version N, migrating`(A)为
    完成；步骤继续；然后(Z);N+1仅在N为`ready`之后开始。
  -**数据步骤：**`rows`是同步和纯的；它得到该版本的类型行（`json(...)`单元格迁移到
    访问该版本的列版本），并返回非键列的补丁（仅`{}`邮票`$v`;一个键或
    未知列失败`broken`）;按密钥顺序为100的块，按最后处理的密钥向前分页（崩溃
    重新启动扫描，用`$v >= N`跳过行）;补丁加上`$v = N`通过内部写入形式写入。
    `update`是一个`updateWhere`与`and(where, lt($v, N))`冲压`$v = N`，`ready`在同一提交，所以一个
    非幂等`set`从不应用两次。 一个抛出`rows`失败拥有对象`broken`，表停留
    `migrating`，承诺大块留下。 数据函数在部署后是不可变的（指南）。
  -**激活：**记录的版本比代码的最新版本更新，比代码的基础版本旧，或相同的版本
    使用另一个指纹（就地编辑的历史记录）失败`broken`;`self.table`的旧版本比
    录的一个失败`broken`。 一个新的表直接在最新版本（`ready`，`$v`=最新）创建，
    它的索引，没有重播。
  -**与合同共享：**`hash64`，L1的`snapshotSchema`每列正常形式，`Increment<N>`和"返回"
    它被赋予的编辑器"检查移动到一个共享模块;表历史记录是它自己的概念
    （`store/table-history.ts`，`store/table-evolve.ts`），而不是合同的`Draft`，`Editor`或`checkAccepts`。
-**何时何地：**在拥有对象的激活时，在其持久化文件加载后和
  引用绑定在拥有数据的存储上（副本永远不会迁移）。 尝试的`readyTimeout`
  截止日期暂停，而急切的迁移工作运行和恢复其剩余的预算（一个暂停范围超过
  表检查，（A）和（Z）提交，数据块和它们在提交队列中的等待；在`finally`中恢复）；在块之间检查尝试的中止（一个块被接受到步骤完成）；迁移
  产生块之间的事件循环；启动屏障等待主机生存期对象的迁移。 盖特斯和
  停放的电话保持自己的最后期限。
- 旧代码满足较新的表版本或较新的`json(...)`版本失败对象`broken`，数据完好无损。

## 10. 持久化文件

- `defineState(name, { …, persist: true, checkpointWhen })`：持久化所需的`checkpointWhen(value, ops, info)`
  文档（类型级约束），每个更改的文档每次提交调用一次；创建和版本转换
  始终存储一个基地。 指纹是l1的架构结构指纹，计算一次。
- 仅在具有空参数（P3）的`local`类型中。
-**在激活时加载：**每个对象一次，在第一个工厂之后，每个持久的单例和每个
  固定`at(key)`与普通读取（对象保持其行;没有读取事务）：查找，加载，指纹
  检查，`migrate`，其结果检查一次（R8）;缺席文档读取`initial()`（Q11）。 存储错误是
  `storage_failed`;一个指纹不匹配，一个抛出`migrate`或一个无效的结果失败的对象`broken`。
-**键控持久化文档**按需加载（第4节）：`get(key, ctx)`（`undefined`缺席时），`keys(ctx)`
  （以代码点顺序来自引擎的页面），`watch(key, ctx)`（不存在时为`undefined`），`tx.draft(handle, key)`。
-**引脚和驱逐：**每个加载的密钥计数其引脚：当前尝试的工厂声明的`at(key)`，a
  一个消费者的钥匙成员的`at(key)`，当它生活，每个手表，每个负载在飞行。 没有引脚的键不读或
  写入10分钟离开内存（一个所有者级计时器和空闲结构，每个键没有计时器;驱逐运行在
  物的线）。 持久化单例在对象存活时留在内存中（`handle.value`是同步读取）。

## 11. 键控手表，`at(key)`和退休

- 每个文档，在内存或持久化，都是可监视的;一个手表跟随地址:
  - 单例的退休是一个调用`{ value: initial(), ops: [["r", initial()]], retired: true }`;它读取
    `initial()`x;后面的写入是一个普通的变化;
  - `await handle.watch(key, ctx)`缺席时是`undefined`;一个退休是同一个电话和手表继续;一个
    稍后写入提供新的化身为`[["r", value]]`（一个退休和重新创建在一个事务：一个调用
    与`retired: true`和新值）;
  - 手表结束`ended`与他们的对象。
-**`handle.at(key)`**在工厂：该键的键控手柄插槽的视图（相同的跟踪器，相同的草稿
  在一个事务中：从来没有第二个文档），在声明的尝试存在时被固定，`initial()`在不存在时被固定;a
  态成员，一个派生源，一个`on`源。

## 12. 键控成员国（决定"键控成员国，仅限`local`合同"）

- `keyed(schema)`是第三种成员（`MemberKind` `"keyed"`），指纹的一部分（正常形式更新），只
  在`local`合约中（`remote()`在类型级别和声明中拒绝它）。
-**提供程序：**返回一个键控文档句柄（在内存中或持久化），或重新公开另一个引用的
  键控成员;在激活时检查为状态成员.
-**同一主机上的消费者：**`ref.member.at(key)`仅在其工厂（`Watchable<T>`：提供商的pin
  每个密钥源，而消费者的尝试生活;在消费者上线之前加载;`initial()`，而缺席;
  退休时的`retired`标志）;`ref.member.get(key, ctx)`和`ref.member.watch(key, ctx)` anywhere（`watch` on an
  键给出`undefined`)。
-**水合：**消费者的`host.get`等待其声明的`at(key)`来源，就像任何成员国的价值一样;键
  动态读取不是水合作用的一部分。
- 一个`migrate`失败的密钥失败了它的拥有对象`broken`（第1.4节），而不是存储。 在切片7中，键控成员的版本映射每个键。
- 线路上没有任何变化：跨链接每个实体的视图被保存为普通的远程对象。

## 13. 导出和导入（决定"导出档案是操作"，"写入携带他们的版本;档案是无损的"，小项目6-7）

- `store.export(ctx)`产生`AsyncIterable<ArchivePart>`：其`lastSeq`之后的状态作为写入，无损：a
  清单`{ kind: "manifest", format: 1, lastSeq, schema }`;每个表它的`table`写入（与`state`），它的`put`s
  （存储的值和版本）及其`index`写入;该`document.create`s（存储的版本和指纹;对于
  `latest`当前值作为基础）;一个`end`与计数。 退休的`latest`记录、blob、发件箱和
  同步状态不在其中;未加载的插件表沿行进。

  ```
  {"kind":"manifest","format":1,"lastSeq":4812,"schema":1}
  {"kind":"table","table":"session:file-history.store:edits","version":4,"state":"ready","columns":{…},"key":["id"]}
  {"kind":"put","table":"session:file-history.store:edits","row":{…},"v":4,"columns":{"meta":1}}
  {"kind":"index","table":"session:file-history.store:edits","name":"by_path","columns":["path","at"]}
  {"kind":"document.create","record":{…},"base":{…}}
  {"kind":"end","writes":10061}
  ```

- 它在其第一个`next()`处获取提交队列并保持它，直到迭代结束，抛出，关闭
  （`return()`）或`ctx`中止（中止侦听器在消费者暂停时释放它；稍后的`next()`
  （`aborted`）;它用普通读取（没有长读事务）逐页读取。 指南：出口到本地
  文件，然后上传。
- `importStore(backend, parts, ctx, { outbox? })`是一个信任边界：每个部分检查一个编译
  `ArchivePart`模式，每个名称与名称规则相对，每行与表的记录列相对，顺序
  上面和`end`计数;它拒绝非空后端（一个与商店的表）和`end`之后的部分;
  使用副本的applier（一个用于导入、引导和引导的代码路径）在一个后端事务中应用所有内容。
  batch apply）并返回清单的`lastSeq`处的商店，其发件箱（如果询问）从它之后开始。
- 编码是可插拔的：商店产生并接受部分;它提供普通的JSONL（`encodeJsonl(parts):
  AsyncIterable<Uint8Array>`, `json(...)`)。

## 14. 基准和测试

-**基准**（`test/bench/store.ts`，结果为`benchmarks.md`），门（决定"提交步骤"
  基准"）：没有发件箱的商店不慢于Durable的`SqliteStorage`每次提交（a）一个文档delta,
  （b）一个表`put`（针对`SqliteStorage`的条目追加），（c）1,000个提交背靠背，有和没有a
  观看文档;突发（多次运行的中位数和p95），GC后的内存，相同的编译指示和文件系统。 该
  发件箱的额外费用单独报告;也查询页面，一个10k行`updateWhere`（它的步骤时间：批量写入块
  每个所有者的提交），每行文本，一个迁移块。 在构建继续之前，失败的门会转到所有者。
-**成本保护**（内存遥测适配器）：验证（`migrate`结果），具体化（文档加载）,
  每个提交存储提交和语句；在内存中唯一路径上没有；缓存的键控`get`不接触SQLite。
-**测试，**每个机制一个`describe`：仅声明的方面;插槽，句柄和作业在对象上运行
  重试，失败和本机重新启动（r15通过旧句柄）;密封围栏（密封句柄，两个提交检查,
  一个密封尝试的排队提交被拒绝，一个被接受的被接受到对象中，行被释放，清理）;
  一个活对象失败；提交步骤（顺序，在步骤内部采用，错误，`storage_failed`一次，读取后
  停止）；事务（跨步骤的行，一旦承认就没有中止，内存中的部分在同一步骤中,
  in-memory-only commit without a step);cold keyed loads on the line(一个cold `get`是同一个key的草稿，一个
  取消服务员）;发件箱（开，关，省略，切换，`read`间隙，`trim`，`format`）;表（声明和
  名称检查，DDL，P3错误，值，文本，可空列）;查询（每个运算符，`NULL`规则，顺序和
  tie-breaks,cursors,keys as objects,read inside and outside transactions,W10,bounded SQL text);writes(all
  五，`set`形式，交换，upserts，计数，他们的发件箱写入）;迁移（`json(...)`在访问，指纹,
  急切的步骤，块，恢复，索引，暂停的截止日期与假时钟，计时器在长时间迁移期间触发）;
  文档引擎（规则、id、修剪、单例地址）；持久化文档（每个对象加载一次）,
  指纹，`migrate`，键控`get`/`keys`/驱逐和引脚，检查点，迁移的基础写回）;
  退休（单例，键控，`at(key)`，`self.on`，派生携带标志，线与一个完整的窗口）；键控
  成员国（别针，水合，退休，一键两个消费者）;出口和进口（与旧的往返
  版本，迁移中期和未选中的增量，每次拒绝，暂停时中止释放的队列）;GC
  （驱逐文档，未固定键，结束对象，停止监视，导出迭代器提前关闭，中止侦听器）。
  例子：`20-tables.ts`，`21-persisted-documents.ts`，`22-migrations.ts`，`23-keyed-watches.ts`,
  `24-keyed-members.ts`，`25-export-import.ts`。

## 15. 第二次规格审查的规则（决定"第二次规格审查：多数"）

所有者将第二次审查的结果委托给了审查者的多数（`/tmp/s6a-review2-{astra,fable,opus,sol}.md`）;
一个审稿人提出的一个观点只接受该审稿人的建议）。 这些规则完成了上面的部分;
如果上面的一个部分另有说明，则该部分获胜。

**对象，尝试和围栏**
1. **插槽版本：**一个插槽保持`valueVersion`（其值在内存中的版本，句柄围栏，R15）和
   `storedVersion`（磁盘上的版本，用于写入准备），与他们的指纹，作为Durable的
   `LoadedDocument`。 版本低于插槽的旧句柄无法访问，而不是所有者;存储的版本
   比当前定义更新的所有者失败（1.4）。 6a构建版本比较和内存中
   `migrate`（通过重试测试，其工厂声明了较新的定义）;slice7将其连接到重新加载。
   当声明定义的版本或指纹更改时，`initial()`会被重新调用，而不是每次尝试。
2. **商店的入场检查：**`store.commit(writes, { admit, adopt }, ctx)`（内部）：`admit()`在
   步骤的条目（false：商店拒绝`released`并丢弃条目，从不写入）;`adopt(seq, ids)`
   在`COMMIT`之后，`ids`将提交的`document.create`按索引写入到它们的id。 6b的`StoreStorage`
   通过`admit: () => true`。
3. **密封处的事务**被丢弃：草稿中止，每晚`tx.*`抛出`released`，一个回调
   之后的返回在没有提交的情况下被拒绝`released`，并且该行被释放。 作为Durable的`Transaction`,
   它跟踪其挂起的async `tx.*`操作，并拒绝一个仍然挂起的回调。
4. **密封句柄**仍然可以同步读取（`.value`，缓存键控读取）;任何取行（`change`,
   `retire`，一冷`get`/`watch`/`keys`)被拒绝`released`。 一个已经密封的尝试的活失败被忽略.
5. **印章处的作业：**已承认提交的分阶段更改被采用到对象中（第1.3节）。 跑步切断
   通过其尝试的密封结束`failed { aborted, reason: "restart" }`（设计§15的原因，现在也是"尝试
   在对象继续时结束"）；其结果事务在对象的行上运行，该行由运行自己的 token 围起来
   （对象拥有的事务路径，而不是尝试）。 一个`finish`密封中途被拒绝在步骤和
   重试下一次现场尝试，不算作五次失败之一。 运行状态更改入场关闭
   当`run`返回;变化已经承认漏，然后结果被记录。
6. **尝试之间的引脚：**对象持有工厂的`at(key)`引脚，直到下一个工厂返回（时刻）
   未使用的内存插槽将被删除）。 每次尝试都会加载其声明的单例和不在内存中的引脚（行作业）
   在它生效之前。 Pin加载失败的使用者提供程序失败作为依赖关系失败（`transient`，R18）。
7. **每个商店一台主机**`createHost`拒绝连接到开放主机(`invalid/args`)的商店。

**提交步骤和错误**
8. **在`BEGIN`之前序列化：**每次写入在暂存（表写入）或准备（文档）时序列化,
   队列之前）;一个值`JSON.stringify`不能编码（一个周期，一个`BigInt`）在那里失败（`invalid/args`或
   交易），从不在步骤中。
9. **在一个提交内订购：**在创作前退休（活地址上的部分唯一索引），然后
   更改，行，发件箱提交，`lastSeq`。
10. **整数：**一个`int`列有一个SQL `CHECK`，它保持在`±(2^53 - 1)`之内；一个表达式结果在它之外
    （`add`超过安全范围）失败的步骤，这是`storage_failed`（接受，因为2^63的情况）;JS
    评估器（`tx.get`复盖）检查相同的范围并拒绝超出范围的结果。 `add`/`sub`/`int`
    仅列;`max`/`min`取`int`或`num`。
11. **失败后读取：**作为Durable的`GuardedStorage`，在商店停止后结算的读取。
    `unavailable/storage_failed`，从不返回值。 共享冷负载在所有者的上下文下运行，而不是其
    第一个服务员的。
12. **打开和导入失败：**`openStore`和`importStore`关闭拒绝时给出的后端;
    拒绝导入将回滚其创建的每个表。 输入迭代器停止的导入被`ctx`取消
    而不让后端事务超过它。

**表，查询，写入**
13. **键列是不可变的**在`update`，`updateWhere`和迁移补丁（类型和暂存，`invalid/args`）中;
    移动一行是`delete`加`put`。
14. **规范写道：**两个`set`表单在暂存时编译为一个仅限数据的表达式词汇，并带有
    明确的`null`字面量（`{ note: undefined }`将序列化为`{}`）；发件箱和档案携带
    这种形式，从来没有回调或`undefined`。 一个空的`set`是`invalid/args`。
15. **默认值：**在`put`（SQL `DEFAULT`）中可以省略带有`default`的列；读取总是返回它。
16. **操作数：**将`opt`列与`undefined`进行比较是`invalid/args`（用`isNull`询问）。
17. **页面：**`limit`是一个正的安全整数；`rows()`内部页面由100或其条件的值
    列表更多时绑定（ERNDL-1403，设计§10）;`next`来自获取`limit + 1`;游标是
    顺序中的位置（接受具有相同顺序的另一个`where`）;重复的`orderBy`列是
    拒绝和关键的决胜不重复。
18. **`chord/sqlite/node`的prepared-statement cache**是一个固定的LRU(pi change,upstream first,before the
    build）：任意查询形状不能在没有绑定的情况下增长它。

**文件及键控会员**
19. **退出`latest`记录**删除其行和修订（Chord从不读取历史记录；一个键退出并
    重新创建通常不会留下死行）;`full`记录保留它们（6b）。 记录的计数器是`revision`（不是
    "版本"）在条件`UPDATE`。
20. **缺席键：**缺席键的键控`get`不会被缓存（一行作业加上每次读取；接受，在
    指南）;`watch(key)`在一个不存在的键返回`undefined`，稍后的创建通过`at(key)`或a看到
    新表。
21. **退休派生：**退休源上的派生发布`retired: true`，即使其值不变，
    它的ops是空的（`Derive.deliver`的身份和empty-diff快捷方式不得吞下标志）。
22. **键控成员：**重新暴露的键控成员解析为最终提供者的源（没有第二个跟踪器）；引脚
    被释放一次（失败的消费者激活，重试，释放，重新暴露）；`ref.member.get/watch`
    正在加载或失败的提供程序表现为调用（加载时停车，失败时拒绝原因）；
    成员没有`keys`（方法列出键）;`keyed(...)`向指纹添加节点而不会碰撞
    `NORMAL_FORM_VERSION`。
23. **驱逐的空闲结构**是Durable的（`#touchDocument`的颗粒规则：每保留十分之一移动一个,
    O（1）每次触摸）;一个所有者级计时器。

**出口和进口**
24. **清单载有`nextDocumentId`**（id高水标记），以原子方式还原，并根据
    导入的记录;导入保留id和`createdAt` seqs。
25. **导入验证**还包括记录id和seq范围，每个地址一个实时记录，版本，重复
    定义和与清单的协议；`json(...)`单元格被检查为JSON文本（没有插件代码运行）。
26. **导出取消**释放队列及其页面缓冲区和元数据引用（GC-tested with a retained,
    中止迭代器）。 在使用自己的导出时提交的代码会等待，直到`ctx`中止（指南;测试）。

**基准和成本**
27. 第四个门情况，（d）只包含一个内存文档的提交（存储不会向W12路径添加任何内容）；队列
    等待与步骤时间分开报告;后期迁移块测量以及第一个。

**结转(至slices.md）：**切片7：远程持有和远程对象离开`live`（`Hold.moved`,
`RemoteObject.failed`;在6a，P3中不可达），旧表句柄的版本围栏，常规切换围栏每
例程调用，持有重新绑定的成员名称，每个键的键成员版本，`rebuild`。

## 种族

1. 两个对象同时提交：它们的步骤队列；每个对象按照seq顺序在自己的步骤中采用。
2. 当另一个所有者的步骤运行时，在其回调后丢弃的事务：它从未进入队列。
3. 存储在一个步骤中失败：该提交拒绝；稍后提交和读取拒绝`unavailable/storage_failed`;
   主机关闭。
4. 当一个对象的提交在队列中等待时，它的尝试被密封：在步骤的入口处被拒绝；一个已经在
   步骤降落并被采用到对象的插槽中;下一次尝试从他们那里起草。
5. 一个冷的`get`和一个事务的草稿相同的密钥：都在线上；负载只在不存在的时候安装。
6. 当一个`get`正在飞行时，一个键控文档被驱逐：驱逐在线上运行并跳过固定的键。
7. 迁移在中间崩溃：下一个激活找到`version N, migrating`并继续。
8. 导出保存队列，而提交和迁移块等待;导出的`ctx`中止，而其消费者是
   挂起：队列被释放。
9. 在一个事务中退出和重新创建一个键：一个调用`retired: true`和新值。
10. 旧代码（回滚后）满足较新的表，列或文档版本：对象失败`broken`，data
    完好无损;一个较新的发件箱`format`：`outbox.read`拒绝，数据完好无损。
11. 发件箱为具有数据的存储打开：元数据显示它从哪个seq启动。

## 成本

| 工作 | 成本 |
| --- | --- |
| 提交一份文件delta | 一步：大约三个语句，加上一个带发件箱，再加上一个检查点 |
| 仅提交内存中的文档 | 就像今天：没有步骤，没有seq，没有等待 |
| 放桌 | 步骤中的两个语句（行，`lastSeq`），以及它在发件箱提交中的写入 |
| `updateWhere`过N行 | 一个语句，一个写入；保持队列的持续时间 |
| 阅读一页 | 一个查询 |
| 键控`get`（缓存） | 没有SQLite;一个触摸空闲结构（Durable的颗粒规则）;（冷）一行作业和一两个读取 |
| 使用持久单例激活对象 | 普通读取，每个对象一次 |
| 在当前版本读取的`json(...)`列 | 一个`JSON.parse`;旧版本增加了`migrate`和一个检查 |
| `rows`迁移 | 每行约15µs，每100行一次提交 |
| 一个键控提交，键上没有引脚 | 一个`Map.get` |

## 结转

From `slices.md`"Slice6a":facets only declare(1.1),documents,line and job runs on the object(1.2),keyed state
成员（12），W12和W7（第3，5，8节），退休在Chord（1.5，11）。

## 结转左

- 切片6b：持久作业，`StoreStorage`（Durable在商店中的记录表：声明表或内部），读取
  在较旧的seq，`history: "rewindable"`出口，`durableView`。
- 切片7：重新加载时的内存`migrate`；每例程调用的例程切换；取消接收
  密封和重新绑定成员名称；每个密钥的密钥成员版本；本机重新启动首先耗尽（决定）；`rebuild`
  （键或列类型的变化），如果一个案例需要它。
- 同步层：上传、确认和`outbox.trim`、时代、回拉、拆分、快照读取
  出口。
- 跨链接键控成员（寓言的设计或选择器持有），当一个真实的案例需要他们。

## 尺寸

大约3,000-3,500个源行（商店核心大约1,650个，持久化文档大约400个，表格和迁移
约600，退休和键控手表约200，键控成员约300-350，对象/尝试/围栏返工约
（300），减去切面代码删除，加上测试。
