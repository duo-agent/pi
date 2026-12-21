---
title: 一个商店：p3会话如何保持，导出和同步它拥有的所有内容
cover: 一个/商店
kicker: 一本设计书·Chordv2和p3*2026-10-21
subtitle: 为什么持久的成绩单，Chord的文档和每个插件自己的表都生活在一个事务存储中，以及该存储如何将会话移动到另一台机器而不会分开
stats:
  - 17 | 决定检讨项目(S1-S17)
  - 1 | 每个商店提交队列，每个所有者一个seq
  - ~150 B | 发件箱写入重命名10,000行（而不是~40MB）
  - 0 | 副本需要的插件代码行
note: |
  从2026-10-21的讨论和寓言和阿斯特拉的商店评论中为业主写的。 每一个决定都在
  决策日志（`packages/chord/docs/decisions.md`，条目"商店"，"S1"到"S17"，"上下文最后"）;
  回顾总结在`apps/p2/docs/p3-reviews/store-review-summary.md`，批量操作和迁移
  `store-bulk-migrations.md`，前面讨论了`session-data-scenarios.md`中的测量。 数字是
  在节点24.4.1和`node:sqlite`的slayer上测量，除非标记为估计值。 这里还没有建成。 注意事项
  标记*评论*是评论者提出的设计答案的要点。
colophon: 一个商店*第一版·2026-10-21*基于重新设计决策日志和商店审查
---

# 开始之前{.preface}

马里奥在他的笔记本电脑上的s1会话中工作。 Agent编辑文件，一个名为**file-history**的插件会记住每个
编辑：哪个文件，哪个对话条目制作它，前后的内容。 它将这些行保留在自己的表中,
因为它需要查询：`src/app.ts`的每个版本，最后一转触及的每个文件，`a/`下的每个编辑。 何时
马里奥将目录`a/`重命名为`b/`，万行变化。

晚上他想在他的桌面上继续S1。 另一天，他将S1导出到一个文件，并将其导入到一个
同事的p3。 每次其他机器必须结束对话（Durable），插件的文档（Chord）
和文件历史表，并且所有三个必须同意：一个写着"条目812进行此编辑"的行必须找到条目812,
同的条目812。

复制文件不会这样做，也不会单独同步每个存储。 这本书解释了这个问题，
尝试和放弃的解决方案，以及出现的设计：每个会话一个事务存储，下
Durable，Chord和每个插件。

## 要知道的八件事

:::findings
1. **会话是自包含的。**它拥有的所有东西都存在于它的商店和目录中;它可以从
   单独的会话，在其他地方导入，在另一台机器（P1）上同步并继续。
2. **一个商店拥有一切。**Durable的记录（通过适配器），Chord的持久化文档和插件
   表通过一个提交队列提交到一个存储中，由一个seq编号。
3. **订单在可观察的地方得到保证。**磁盘、发件箱和导出遵循seq；内存采用运行
   在提交步骤（S1）内，所以没有读者看到seq41没有seq40。
4. **发件箱记录更改的内容，而不是代码。**行，列更新，批量操作和表更改，写在
   数据相同的事务。 副本在没有任何插件代码的情况下应用它们。
5. **表是具有小型查询语言的真实表。**键和索引列类型;文本是UTF-8和
   按每个后端的代码点进行比较。
6. **批量写入保持小。**`updateWhere`记录一个操作，而不是每个更改一行，每个副本运行
   同的操作。
7. **迁移仅在代码所在的位置运行。**`json(...)`列内的更改在access上迁移；键和索引更改在
   驱动程序和船舶作为普通写道。
8. **失去控制永远不会回滚。**一个学习另一个接管的设备将其副本变成一个单独的
   会议。
:::

## 贯穿始终的单词

一个**会话**是一个Agent工作区：它的对话，任务和插件数据。 一个**所有者**是编写一个
一块数据：Durable的Session，一个Chord对象，一个插件的对象。 **商店**是一个交易商店
session;a**backend**是它运行的东西（SQLite，包括在浏览器中作为WebAssembly;测试使用SQLite `:memory:`）。 A**表**是一组
一个对象拥有的行。 **Commit**是一个原子写入；**commit步骤**是提交的简短序列化部分
其中存储检查，写入和数字;**seq**是那个数字。 发件箱**保存每个发件箱的记录。
提交，写在同一个后端事务中。 **驱动程序**是写入会话的机器;**副本**是
应用驱动程序记录的另一台计算机上的副本。 **采用**是所有者将其内存状态更新为
承诺写。

# A Session比其成绩单{#problem lede="What has to travel with a session, and why separate storages cannot keep it consistent."}多

P3会话保存由三种所有者写入的三种数据。 Durable写成绩单：对话,
条目，任务和自己的文档。 Chord对象编写持久化文档：设置，草稿，插件状态。 和一个
插件可能需要为查询形状的数据，例如文件历史记录的编辑。

P3(**P1**)的所有者规则是会话是自包含的。 它的一切都生活在它的存储加上它的
目录;服务器仅镜像它（会话目录）并保留实例数据（共享，设备，设置）。 那个
使三件事成为可能：单独从其文件导出会话，将其导入另一个p3，并将其同步到Radius
所以另一个设备可以继续它。

Durable本身已经支持这种形状：一个存储，原子提交中的每个更改，由seq编号。 阿明(氏)
同步设计建立在它的基础上：装饰器将每个提交的批次捕获到发件箱中，批次转到半径，一个副本
重播它们。 一旦会话具有第二个存储，它就会中断。

:::steps | One edit, two storages, synced separately
+++ On the laptop
The edit tool records the edit in file-history's own `history.sqlite` (row: path `x.ts`, entry 812). Durable commits
the tool's result. Both exist and agree.
+++ The history arrives first
The desktop has received `history.sqlite` up to the edit, but Durable's log only up to the commit before. The row says
entry 812 made the edit; the desktop has no entry 812.
+++ Mario takes over now
The laptop is closed; the desktop becomes the driver and writes its next entry, which gets id 812: a different
message. The row now points to the wrong entry, for good.
:::

每个存储都是一致的。 缺少的是它们之间的一个顺序：`history.sqlite`的哪个变化
发生在抄本的哪个提交之前。 下面的每个解决方案都是通过它是否提供该顺序来判断的,
让一个副本在没有插件代码的情况下工作，并使插件能够建模他们需要的东西。

# 我们尝试和放弃的{#dropped lede="The solutions discussed on the way, and the reason each one failed."}

第一个答案试图避免给插件存储在所有。 后来的人给了他们存储，并试图同步它。

| 想法 | 为什么它被丢弃 |
| --- | --- |
| 插件自己的数据库只保存派生数据（索引，缓存），在导入后重建 | 过于限制：一些插件需要自己的写入模型和查询（所有者） |
| 将插件目录导出为不透明文件 | 需要停止会话；更改的数据库无法小块同步 |
| 插件导出和导入钩子 | 每个插件都会构建自己的同步增量日志 |
| 插件在会话日志中记录日志，插件的数据库由`apply`函数从它们重建 | 插件必须永远保持`apply`确定性和每个记录版本 |
| 几个存储库，每个存储库都有一个发件箱，由一个共享位置计数器订购 | 工作（原型），但许多发件箱和"安全剪切"规则;SQLite的行更改记录是每行（10k行重命名为259-418KB）;不会捕获架构更改 |
| 一个SQLite存储，记录插件的SQL语句，通过其效果的哈希检查 | 仅SQLite;任意SQL可以在副本上给出不同的结果（`random()`，无序`INSERT … SELECT`，SQLite版本） |
| 原始SQL读取与受控写入 | 将每个后端绑定到SQLite，并需要防止写入的SQL |
| 仅IndexedDB形API（键，索引，范围） | 对于真正的查询（所有者）来说太弱了 |
| Chord的文档在Durable的现有存储中 | 涵盖Chord，而不是插件表 |

商店的设计几乎每个都保留了一些东西：每件东西都有一个订单（来自共享柜台），记录
在可能的情况下，操作而不是行（从语句的想法，使安全，因为操作是存储的
自己的），以及一个小的查询语言（来自IndexedDB形状，但在真实表上）。

在商店内部，审查期间放弃了更多选择:

| 选择 | 为什么下降 |
| --- | --- |
| 一个通用表中的所有表的所有行`rows(tbl, key, v, row JSON)` | 所有者想要真正的表;在发件箱中有表定义，副本无论如何都不需要插件代码 |
| 存储在单独表中维护的索引条目 | 每次写入每个索引一个额外的行;SQLite无法再本机过滤 |
| ~~代码点顺序（SQLite的本机顺序）与单独的Agent人替换~~ | 首先拒绝，然后选择（所有者，2026-10-26，"文本是纯UTF-8，按码位顺序"） |
| text only for equality，order only over integers（Durable自己的方法） | 有序的文本，范围和前缀必须是可能的（所有者） |
| 批量更新中的JSON字段操作数 | 它们依赖于SQLite的JSON函数;只有在真实案例需要它们时才添加 |

# 商店{#store lede="Layers, tables owned by objects, and the one transaction API."}

存储位于后端和会话中保存数据的所有内容之间。

:::flow wide | The layers. Durable keeps its existing storages and gets one more, the adapter; Chord and plugins use the store directly.
row "Owners" blue
box durable "Durable Session" "`StoreStorage` adapter"
box chord "Chord objects" "persisted documents"
box plugin "plugin objects" "`self.table(...)`"
row "Store" accent
box docs "documents engine" "records, revisions, versions" accent
box tables "tables" "query language, writes" accent
box commit "commit step" "seq, outbox, adoption" accent
row "Backends" muted
box sqlite "SQLite" "Node, Durable Objects, browser (WebAssembly)"
box memory "SQLite :memory:" "tests"
arrow durable -> docs
arrow chord -> docs
arrow plugin -> tables
arrow docs -> commit
arrow tables -> commit
arrow commit -> sqlite
note "Durable's memory, SQLite and JSONL storages stay (S15), with only the adopt argument added (S1); StoreStorage joins them."
:::

**一个表属于一个对象**，就像一个文档：只有那个对象对它进行读写；它的地址是(host kind,
对象类型，表名），从来没有一个主机实例，如会话id（W7），所以一个参数更改，一个拆分或一个导入
永远不会丢失数据;其他插件只能通过对象的
态和方法。

```ts
const Edits = defineTable("edits", {
  version: 2,
  columns: { id: str(), path: str(), entry: int(), at: int(), meta: json(EditMeta, { version: 1 }) },   // flat
  key: ["id"],
  indexes: { by_path: ["path", "at"], by_entry: ["entry"] },
});

host.serve(FileHistoryStore, (_, self) => {          // a local object with empty params
  const edits = self.table(Edits);
  return {
    record: (edit, ctx) => self.tx((tx) => { tx.put(edits, edit); }, ctx),
    versions: ({ path }, ctx) =>
      edits.page(query(Edits).where((e) => eq(e.path, path)).orderBy((e) => e.at, "desc"), 20, ctx),
  };
});
```

- 表的`columns`是一个平面记录：每列是一个标量（`str`，`int`，`bool`，`num`）或`json(...)`;嵌套
  仅存在于`json(...)`内部。 每一列都是一个真正的SQLite列。 标量可以被过滤和排序;键
  必须是`str`或`int`，索引列`str`、`int`或`bool`（`bool`自ERDL-1317以来：标志上的相等性,
  `showsPeople`或`archived`，通过索引运行）。 一个`json(...)`列保存JSON文本：读取时键入，从不
  可查询或可索引（类型检查器拒绝它）。
- 对象的表和文档写在同一个事务API中，`self.tx(fn, ctx)`（S14）。 上下文
  在每个签名（所有者规则）中排在最后。
- 索引**定义**像其他表更改一样记录：当拥有对象在驱动程序上启动时，存储
  创建或删除声明索引和现有索引之间的差异，并且每个副本都应用它。 索引内容
  永远不要旅行;每个后端都从行中维护它们。 所以商店的每个副本都是同一个文件。

# 写下来{#commit lede="One commit queue per store, one seq for every owner, and adoption inside the step."}

两个不同的东西都是序列化的，绝对不能混淆。 A**行**序列化整个事务
回调：读，决定，写。 Chord每个对象有一行，Durable每个Session有一行。 **提交队列**序列化
只有最后一步：检查，写入，seq，发件箱的提交。 它很短，每家商店都有一个。

:::sequence animate | Two Chord objects and a Durable turn commit at the same time. Their callbacks never wait for each other; only the short commit steps queue.
actor a "object A" "its own line"
actor b "object B" "its own line"
actor d "Durable Session" "its own line"
actor q "commit queue" "one per store" accent
a -> a: draft notes …
b -> b: draft drafts …
d -> d: phase writes …
a -> q: commit
q => q: seq 41: write, outbox, adopt A
b -> q: commit
q => q: seq 42: write, outbox, adopt B
d -> q: commit
q => q: seq 43: write, outbox, adopt Durable
:::

当步骤排队时，队列将它们写在一起（**组提交**，S18）：在正在运行的步骤后面等待的提交
在下一个回合被承认并写在一个后端事务中，每个事务仍然有自己的seq，发件箱提交和
采用，按队列顺序。 组内的拒绝将组回滚并逐个运行其提交，因此它保留
它自己的承诺。

Durable的seq是商店的seq。 Durable看到差距（其他所有者的提交之间），这是无害的：每次使用
Durable中的seq比较（`created_at <= at`, `seq > base`）;没有计算`seq + 1`来找到邻居（检查
在仓库和Session）。

## 步骤内采用(S1)

在磁盘上提交后，每个所有者将其内存状态交换到提交的版本。 如果以后发生这种情况，在
业主自己的延续，订单可以翻转:

```
disk:    40 file-history, 41 Durable
memory:  Durable adopts 41 first (one await fewer)
         a routine on "entry 812 committed" reads file-history → still at 39
```

因此，在下一个提交开始之前，采用在提交步骤中同步运行。 Durable的存储接口
将其作为新的必需参数:

```ts
commit(writes: readonly StorageWrite[], adopt: (seq: Seq) => void, context: Context): Promise<Seq>;
```

每个存储调用`adopt(seq)`，一旦它的提交是持久的，并在下一次提交之前。 Session抓住了自己的
采用错误；采用后的拒绝会使Session失败，而不会丢弃采用的更改。

## 在步骤中采用并标记，在（W1）之后立即冲洗

步骤本身很短：它写入，采用（指针交换每个更改的值，包括Durable的视图
提交触摸）和**标记**（依赖派生脏，通过引用附加到每个触摸持有的批处理和每个
watch的队列）。 在步骤之后，同步地和任何其他代码运行之前，提交所有者**刷新**:
它重新计算某人持有或观看的脏消息，将每个触摸持有的一个部分编码为每个链接的一条消息,
队列监视回调。 因此，源和派生总是在一条消息中传播；抛出派生失败
只有它自己的成员，从不提交。

```
step 40:  write · adopt notes · mark count dirty, notes' ops into tab 1's batch
flush 40: count = 3 → its ops join the batch · ONE message to tab 1 { notes: +1, count: 3 }
step 41:  write · adopt Durable's view · mark lastReply …
```

观看监听器之后运行，每个顺序;他们在所有者之间的顺序可能与seq不同，但每个监听器
读取日志的完整前缀。

## 当提交算作完成(S3)

该步骤仅在后端的终端成功结束：SQLite的`COMMIT`返回（具有异步后端，
交易的最终完成事件，而不是其个别请求）。 步骤中的任何后端错误都会停止存储
（`storage_failed`，Durable的规则）：一个模糊的`COMMIT`不能从失败的语句中被告知，所以没有更多的是
撰写或出版。

:::review | Review: request success is not commit completion
Astra的trace：IndexedDB报告seq40的put成功，商店发布40，交易稍后中止
（配额），50个提交：内存有40个，磁盘没有。 上面的规则就是答案。
:::

## Ids

每个所有者的id计数器在商店打开时启动，高于该所有者的最高存储id：每个表一个索引查找
(S10)。 Chord的文档id在提交步骤中分配;对于Durable的`mintId`（6b），一个id分发给a
从未提交的事务可能会在重新启动后再次发出。 没有人能
请注意，因为在提交（S2）之前没有任何东西离开事务，所以Durable的`mintId`合同被缩小到说
正是如此。

# 阅读{#reading lede="A small query language, one text order on every backend, and cursors."}

查询是以TanStack DB的风格构建的不可变数据;S12在没有连接，分组和投影的情况下开始:

```ts
query(Edits).where((e) => eq(e.path, "src/app.ts")).orderBy((e) => e.at, "desc")
query(Edits).where((e) => and(gte(e.at, from), lt(e.at, to)))
query(Edits).where((e) => prefix(e.path, "a/"))
```

`where`取`eq ne lt lte gt gte inArray isNull prefix and or not`。 `limit`和游标是
runner，而不是查询的一部分。 `count(q)`是一个聚合；其他聚合是在javascript中通过索引扫描计算的
直到真正的案例需要更多。

## 一个文本顺序

文本在每个后端按Unicode代码点进行比较（所有者，2026-10-26；这取代了第一个设计UTF-16Blob
按JavaScript顺序，S16和W8)。 这就是SQLite在本机中比较UTF-8文本和Durable对象的顺序,
sqlite-wasm，Postgres（`COLLATE "C"`）和MySQL（`utf8mb4_0900_bin`）也这样做。 每个`str()`列都是纯UTF-8
`TEXT`：字符串转到驱动程序并返回原样，在`sqlite3`和任何其他工具中可读。

它与JavaScript的`<`和`sort()`仅在一个范围内不同：字符U+E000-U+FFFF（全角形式，如
`～`,私用,U+FFFD)针对U+FFFF以上的字符(emoji):

```
JS sort():    "测试😀" < "测试（一）"
store order:  "测试（一）" < "测试😀"
```

商店导出`compareText(a, b)`用于对商店文本本身进行排序的插件。 页面与商店的游标和使用`prefix()`;一个手工构建的绑定，如
`p + "\uffff"`错过了每个`p`，然后是表情符号。

UTF-8不能保存一个单独的Agent，所以写入的每个`str()`值和每个查询操作数都经过
`toWellFormed()`：一个单独的Agent变成U+FFFD，就像`TextEncoder`一样。 表情符号中间的字符串
`slice()`以U+FFFD存储在其位置;用`[...s].slice()`剪切文本以保持整个。 一个`str()`值可能不会
包含NUL(`invalid/args`);内容属于`json(...)`列，它们转义两者。 没有Unicode
规范化："é"写成一个代码点和"e"加上一个组合重音是两个键。

| 100k路径式按键 | UTF-16BLOB（第一个设计） | UTF-8文本 |
| --- | --- | --- |
| 插入，一个事务 | 125毫秒 | 113毫秒 |
| 讀！ | 106毫秒 | 32毫秒 |
| 18个字符的ASCII路径的字节 | 36 | 18 |

## 运行查询

查询是不可变的数据；表句柄运行它，上下文排在最后:

```ts
const edits = self.table(Edits);
const byPath = query(Edits).where((e) => prefix(e.path, "src/")).orderBy((e) => e.path);

const page = await edits.page(byPath, 100, ctx, { after: cursor });   // { rows, next? }
for await (const row of edits.rows(byPath, ctx)) { … }                 // all pages
const e1 = await edits.get({ id: "e1" }, ctx);                         // keys are objects of the key columns

await self.tx(async (tx) => {
  for await (const row of tx.rows(edits, byPath)) {                    // committed rows, stable during the tx
    tx.update(edits, { id: row.id }, { dir: dirname(row.path) });         // writes are synchronous, buffered
  }
  const again = await tx.get(edits, { id: "e1" });                     // sees this transaction's own writes
}, ctx);
```

在事务内部，`tx.page`和`tx.rows`返回已提交的行：一个稳定的视图，因为只有拥有的对象
写入其表，其事务一次运行一个。 它们不显示事务自己的写入；`tx.get`显示。
一句话中的规则：事务内部的查询看到它之前的状态;你自己的写入在之后变得可见
的承诺。 在表上的`updateWhere`或`deleteWhere`之后，该表上的`tx.get`抛出`read_after_bulk`
(W10)：存储需要第二个求值器才能知道批量操作对一行做了什么。

## 游标和一致读取

每个索引都以主键结尾，因此顺序是总计的，游标是稳定的。 光标是不透明的，携带它的
方向及其最后一个键作为逻辑值，绑定到其查询的顺序，并被另一个查询或
其他方向。

在事务外部读取，请参阅提交状态，一次一个查询。 需要多个查询的读取，例如
文档从它的基础和后来的版本组装到它的所有者行之外（Durable的读取，6b），在一个后端运行
读取事务（S4）;Chord自己的负载在对象的行上运行，不需要。 两个分开
目标代码中的读取不是快照，指南是这样说的。

# 文档{#documents lede="One documents engine in the store, used by Durable's adapter and by Chord."}

Durable和Chord都以相同的方式持久化文档：每个化身的记录，基础和以后的修订
三角洲，版本，`checkpointWhen`，每个地址一个活文档。 商店实现一次(S13):

```ts
type DocAddress = { namespace: string; owner: string; kind: string; key?: string };

interface Documents {                                   // reads, committed state
  find(address: DocAddress, at: At, context: Context): Promise<DocRecord | undefined>;
  load(id: number, at: At, context: Context): Promise<StoredDoc | undefined>;   // base + deltas, applied once
  list(query: DocListQuery, limit: number, cursor: Cursor | undefined, context: Context): Promise<Page<DocRecord>>;
}
interface DocumentWrites {                              // inside the commit step
  create(record: NewDocRecord, base: BaseContent): number;
  change(id: number, content: DocContent): void;
  retire(id: number): void;
}
```

`owner`字符串对引擎是不透明的；每个适配器都填充它:

|  | 命名空间 | 业主 | 种 | 钥匙 |
| --- | --- | --- | --- | --- |
| Durable会话文档 | `pi-durable` | `session` | `pi.settings` |  |
| Durable对话文档 | `pi-durable` | `conversation:7` | `pi.provider` |  |
| Durable任务文档 | `pi-durable` | `task:31` | `pi.codemode` |  |
| Chord持久化文档 | `chord` | `session:notes.store` | `notes` | `n-42` |

所有者字符串的含义（会话的文档用它分叉和倒带，任务用任务退役）
留在适配器中。 引擎在内存中不保留任何内容;Durable的Session和Chord的对象保留它们的增量
跟踪器，缓存，pin和驱逐完全像Durable今天做的。 叉子的文档副本由
`StoreStorage`在进入提交步骤（S11）之前，因此该步骤在每个所有者等待时从不重播修订;
发件箱只会携带生成的文件。

# 写多行{#bulk lede="Bulk operations recorded as operations, and migrations that run only where the code is."}

每个更改行的全行放置使`a/`重命名为`b/`超过一万个4KB行的成本约为40MB
发件箱。 商店的写入因此是五个:

| 写 | 记录 |
| --- | --- |
| `tx.put(table, row)` | 整排 |
| `tx.update(table, key, set)` | 一行的更改列 |
| `tx.delete(table, key)` | 钥匙 |
| `tx.updateWhere(table, where, set)` | 一个操作，加上受影响的行计数 |
| `tx.deleteWhere(table, where)` | 一个操作，加上受影响的行计数 |

```ts
await self.tx((tx) => {
  tx.updateWhere(edits, (e) => prefix(e.path, "a/"), (e) => ({ path: replacePrefix(e.path, "a/", "b/") }));
}, ctx);
```

```sql
-- on SQLite: one statement; path is UTF-8 TEXT, "a/" is 2 code points
UPDATE "session:file-history.store:edits" SET path = :to || substr(path, 3) WHERE path >= :lo AND path < :hi
```

```
outbox, seq 57 (about 150 bytes):
{ kind: "updateWhere", table: "session:file-history.store:edits", where: { prefix: ["path", "a/"] },
  set: { path: { replacePrefix: ["a/", "b/"] } }, count: 10000 }
```

副本运行相同的操作，没有插件代码，并比较受影响的行数。 一个不同的数字
表示发散：它停止应用该存储并从快照恢复它。 `set`表达式只接触真实的
列（普通值或回调中的列引用）：`add`、`sub`、`max`、`min`、`concat`、`replacePrefix`,
`coalesce`，`when`。 它们是商店的
拥有，指定一次，并通过一个一致性套件在每个后端检查，这就是为什么没有SQL子查询的原因,
连接，大小写折叠或浮动：每个在某个地方的行为都不同。

## 迁移(S17)

添加、重命名或删除列是一个记录的表更改（`alter`）；一个新列的默认值没有
批量重写。 在`json(...)`列内更改形状**（添加、重命名、重组的字段）**迁移到
access**（W11）：每个`json(...)`列都有自己的版本和仅值迁移,
`json(MetaV2, { version: 2, migrate: (old, from) => … })`，存储其值;读取较旧的值将其迁移,
写入列存储新的形状和版本。 不会批量重写任何内容，并且索引不受影响。 排的
`$v`只计算急切的步骤（下图）；`update`、`updateWhere`和`deleteWhere`从不设置它。 旧的代码拒绝更新的代码
表版本或较新的JSON列版本。

对键或索引列的更改必须是**渴望**，因为仅在访问时填充的列上的索引将
默默想念行。 它在拥有对象在驱动程序上启动时运行，在对象生效之前:

```ts
const EditsV4 = evolveTable(EditsV3, (t) =>
  t.add("dir", str({ default: "" })).rows((row) => ({ dir: dirname(row.path) })).index("by_dir", ["dir"]));
const EditsV5 = evolveTable(EditsV4, (t) =>
  t.add("size", int({ default: 0 })).update({ where: (e) => lt(e.size, 0), set: { size: 0 } }));
```

每个版本都是自己的物化定义（作为合同的`evolve`），所以版本3的商店重播4，然后重播5,
每个都有自己的列。

:::steps | Migration 4 on the driver
+++ The table change
Commit 80 records `alter: add column dir` and marks table version 4 as `migrating`. Every replica adds the column
from the record.
+++ The scan
The store reads rows with `$v < 4` in key order, 100 at a time (about 1 ms per commit step), applies `rows` to each and writes the changed columns
plus `$v = 4` in the same write. One commit per chunk, so other owners' commits interleave and the commit step stays
short. (A full-row `put` also sets `$v`; partial and bulk writes never do.)
+++ Ready
The last chunk marks version 4 `ready`. The store creates the `byDir` index and records it, and `FileHistoryStore`
goes live.
+++ After a crash in the middle
The next start finds `migrating`, scans again from the first key and skips rows with `$v >= 4`. Each row is
transformed exactly once, even when the transform is not idempotent. A key change is never a `rows` step: it is a
recorded `rebuild` that every replica performs itself.
:::

无论有没有插件，副本都应用记录的列更改和列更新；它从不运行
迁移本身。 Chord文档在访问时保留自己的每个文档`migrate`，并且
Durable版本其记录本身。

# 易件{#easy lede="Blobs and derived data: why they need none of the store's ordering machinery."}

两种会话数据留在商店的表之外，并且由于相同的原因，两者都很容易：没有任何关于它们的内容
永远都在变化。 Blob在写入后是最终的；派生数据没有自己的数据。

## 斑点

工件版本、上传和发送的文件是**blob**：会话目录中的文件，由它们的哈希命名
容（`blobs/sha256/9f/9f3a…`），从未改变。 它们是应用程序层，而不是存储：任何进程都可能写一个，因为
由其内容命名的文件不能与其他编写者冲突。 顺序是整个技巧：blob首先写入,
然后命名它的行或文档。

:::sequence animate | Saving artifact "chart" version 3. The blob exists before anything refers to it.
actor tool "artifact tool"
actor blobs "blobs/" muted
actor store "store" blue
tool -> blobs: write sha256:9f3a… (tmp, fsync, rename)
tool => store: seq 41: chart.versions[2] = { blob: "sha256:9f3a…" }
tool => store: seq 42: entry 812 "chart v3 saved" (Durable)
:::

-**导出**将`blobs/`与商店快照一起复制。 每个blob记录到出口的`lastSeq`名称是
  写在那个记录之前，所以它在目录中。 **导入**将它们复制回来并检查每个散列。
-**同步：**在上传批处理之前，同步层会上传每个存在但尚未上传的blob文件。 非也。
  引用跟踪是必要的：一个blob总是写在命名它的提交之前，所以一个副本永远不会看到一个
  文件丢失的哈希。
-**删除：**在删除其会话之前没有删除blob。 一个不再引用的blob（崩溃）
  在写入和提交之间，一个退休的文档只会花费磁盘；垃圾收集器必须知道每个
  每个表中的参考。

## 派生数据

一个全文索引，一个缓存，一个插件自己的搜索数据库：**派生数据**可以从存储和
blob，因此它永远不会导出或同步。 它的所有者通过将其与商店进行比较的例程使其保持最新状态。
工件插件在自己的SQLite文件中的全文索引:

```ts
host.serve(ArtifactStore, (_, self) => {
  const artifacts = self.document(Artifact);                         // keyed documents in the store
  const blobs = self.get(SessionBlobs, {});
  const index = self.open(async () => openIndex(join(dir, "derived/artifacts/index.sqlite")), (db) => db.close());

  self.onLive(async (ctx) => {                                     // the index repairs itself
    for await (const name of artifacts.keys(ctx)) {
      const a = await artifacts.get(name, ctx);
      if (a && index.value.versions(name) !== a.versions.length)
        index.value.put(name, a.versions.length, await blobs.read(a.versions.at(-1)!.blob, ctx));
    }
  });
  …
});
```

:::steps | One routine, three situations
+++ Normal save
`save` writes the blob, commits the document, then updates the index. The routine finds nothing to do.
+++ Crash after the commit
The process dies between the commit and the index update. The document says version 3, the index still has version 2.
On the next start the routine sees the difference, reads the blob of version 3 and indexes it.
+++ Import or sync
On the desktop `derived/artifacts/` does not exist. The routine finds every artifact missing and indexes them all from
the documents and blobs that came with the session.
:::

这个例程访问每个开始的每个工件：几百个好，几百个慢。 一家大型衍生商店
它应用的最后一个seq，并且只读取它之后发生的变化。

# 移动一个Session {#sync lede="Outbox, replicas (no compaction yet), takeover, export and import."}

使用发件箱（可选：使用`{ outbox: true }`打开的商店），每个提交的写入都进入它，写入
与其数据相同的后端事务，因此崩溃保留两者或两者都不保留。 Sync是商店上方的一层;它遵循Armin的传输和围栏与审查添加的规则。

-**上传：**驱动程序可以并行上传批次，重新提交每个批次，直到半径承认它，并修剪a
  只有在确认后才从发件箱批次（S5）。
-**应用：**每批携带`from`和`to`。 副本仅在其`from`等于
  副本的`lastSeq`（它应用的最后一个提交的seq）作为一个整体，在一个后端事务中与
  它的新`lastSeq`。 后一批
  等待一个失踪的。 崩溃会留下一批或一批都没有。
-**一开始没有压实（W9）：**批次完全按照提交的顺序执行命令操作。 "保留最后一次写入。
  行"将丢失从`put`加上部分`update`s构建的行;稍后的压缩必须合并这些行并处理批量
  操作作为障碍。
-**断电后**驾驶员的本地`lastSeq`可能落后于Radius所拥有的;它首先拉回自己的上传
  批次，然后继续(S3)。
-**Blob**在可能命名它们的批处理之前上升：每个blob文件都存在但尚未上传（第八章）。

## 失去司机角色(S7)

:::sequence animate | The laptop learns the desktop took over. Nothing is rolled back.
actor laptop "laptop" "driver, epoch 3"
actor radius "Radius" blue
actor desktop "desktop"
desktop -> radius: take over S1
radius => desktop: epoch 4
laptop -> laptop: commits 40, 41 locally (a routine, a late tool result)
laptop -> radius: upload 40–41 (epoch 3)
radius --> laptop: refused: epoch 4
laptop => laptop: the copy becomes session S1′ (new id)
note laptop..desktop: S1 continues on the desktop; S1′ on the laptop; they never sync again
:::

回滚是不可能的：工具运行，文件被写入，本地数据和派生数据跟随尾部。 笔记本电脑的
复制成为一个单独的会话与一个新的id，并保持运行;提交在飞行土地在它。 目录显示两者,
标有其来源的分拆副本.

## 进出口(S4)

导出在读取时保存提交队列，因此存档是一个seq之后的状态，它的`lastSeq`：Durable的记录，Chord的
文档和每个插件表，包括未安装的插件表，以及会话目录的
斑点（第八章）。 存档写在发件箱自己的操作（一个清单，`table`，`index`，`put`和`document.create`
记录，一个`end`记录），作为一个批次从0到它的`lastSeq`，因此导入由与
副本的批次。 导入将存档恢复到一个新的存储在一个事务中；然后服务器镜像
会话到它的目录。 编码是可插入的（存储产生并获取记录）;普通JSONL首先发货。
派生数据（全文索引，缓存）永远不会导出;它会在需要的地方重建。

# 插件作者规则{#rules lede="What the store does not do for you."}

**在提交之前没有任何东西离开事务（S2）。**Id在创建它们的事务中分发。
引用提交的内容：file-history插件引用工具调用条目，该条目在工具之前提交
运行，从来没有工具-结果条目，这还不存在。

**完成的工作是你的（S8）。**每次更改都启动缓慢作业的例程可以让旧的结果
复盖较新的。 一个例程的处理程序调用永远不会重叠，因此要么通过例程链，要么丢弃
目的地交易内的陈旧结果:

```ts
self.on(conversation.entries, async ({ value: entries }, ctx) => {
  const run = await summarize.start({ upTo: entries.at(-1)!.id }, ctx);
  await run.outcome(ctx);                                  // the next handler waits for this run
});
```

**文本按代码点进行比较。**不要自己对键进行排序，以便在表中进行分页；使用商店的游标，或
`compareText`。 如果两个拼写必须是一个键，请自行规范化文本。

**批量更改是操作。**更喜欢`updateWhere`和`deleteWhere`而不是put循环;循环记录每一行。

# 下一步是什么{.epilogue lede="What is decided, and the order in which it gets built."}

方向和所有十七个审查项目决定（决定日志，2026-10-21）。 商店是新的代码；零件
外面是pi的小变化:

-**pi，一个变化：**`Storage.commit(writes, adopt, context)`与每个存储调用`adopt`（S1），
  Session对采用后拒绝的处理，缩小的`mintId`注释（S10），`traceIn(options, fn,
  context)` (context last), Durable's `WatchHandle`/`WatchEnd`移入Chord具有通用结束原因和显式
  退休（W2），以及Durable的状态getters和`replicatedState`家族移除（W14）。
-**商店**在`packages/chord/src`：提交步骤和发件箱，表和查询语言，SQLite
  后端与文本编码，文档引擎，批量操作和迁移，导出和导入;
  根据寓言的估计，大约有1650行，加上它的测试。
-**`StoreStorage`**，通过Durable现有的存储一致性套件。
-**同步层**（上传，应用，回拉，时代，分裂会话）在顶部，当半径同步建立。

开放，在构建时解决：拆分会话如何获取其新id（存储元数据，目录，目录），以及Postgres后端，一旦无服务器目标需要一个（W14）。

# 决策{.appendix}

| # | 决定 |
| --- | --- |
| 那家商店 | 每个会话在Durable（适配器）、Chord文档和插件表下有一个事务存储 |
| S1 | 提交步骤内采用；`Storage.commit(writes, adopt, context)` |
| S2 | 在事务提交之前，没有任何东西离开事务；没有机制 |
| S3 | 提交是在后端的终端成功上完成的;不明确的结果停止存储;重新启动后回拉 |
| S4 | export保存提交队列；在一个读取事务中进行多查询读取；没有全局快照 |
| S5 | 并行上传，重新提交直到确认，确认后修剪；按顺序应用整个批次 |
| S6 | (由W9取代) |
| S7 | 失去驱动程序角色会拆分会话；没有回滚 |
| S8 | 乱序工作是一个应用程序关注的问题；常规处理程序永远不会重叠 |
| S9 | `lastSeq`（最后一个提交的seq）在每次提交时都被持久化 |
| S10 | 开放时派生的id计数器；`mintId`合同缩小 |
| S11 | 在提交步骤之前由`StoreStorage`重建的fork副本 |
| S12 | 查询语言开始时没有连接、分组和投影 |
| S13 | 商店中的一个文档引擎，不透明的所有者 |
| S14 | 一个交易API，`self.tx(fn, ctx)` |
| S15 | Durable现有仓库保留 |
| S16,文字 | 真正的表；以代码点顺序显示为纯UTF-8的文本（替换了W8的UTF-16Blob） |
| S17, W11 | 五次写入，批量操作记录与行计数;JSON列迁移在访问与自己的版本;通过扫描与行`v`急切步骤 |
| W1 | 在提交步骤中采用和标记，一个同步刷新后（派生，电线，watch） |
| W6, W7 | worker在加载之前连接;存储地址携带主机类型，而不是实例 |
| W9, W10 | 一开始没有压缩；在同一事务中进行批量操作后，表上没有`tx.get` |
| W14 | 没有IndexedDB后端（浏览器中WebAssembly中的SQLite）;没有`replicatedState` |
| 索引定义 | 记录在发件箱中，并由每个副本应用；内容永远不会移动 |
| blob，派生数据 | blob是用哈希命名的应用程序层文件，写在它们的名字之前，在每个批次之前上传，只在会话中删除；派生数据是重建的，永远不会发送 |

# 词汇表{.appendix}

**采用：**所有者将其内存状态更新为已提交写入。 **Blob:**会话目录中的文件
由其内容的散列命名，从未改变。 **派生数据：**从存储和blob重新计算的数据，从不
装船了。 **后端：**商店运行的内容（SQLite,
内存）。 **写：**商店的一个变化（`put`，`update`，`updateWhere`，`table`，`document.create`，...），在相同的
发件箱和存档。 **提交**（在发件箱中）：一个seq的写入。 **批处理：**从`from`到`to`的提交,
上传并作为一个整体应用。 **存档：**一个清单，从0到`lastSeq`的写入和一个`end`。
**提交步骤：**提交的短的序列化部分，其中存储检查、写入、编号和记录它，以及
业主采用。 **驱动程序：**写会话的机器。 **行：**一个所有者的交易序列化
（每Chord对象，每Durable Session）。 **发件箱：**每个提交的记录，写在同一个事务中。
**所有者：**写入一段数据的代码。 **副本：**应用驱动程序批次的会话的副本。
**Seq：**提交的数量，每个存储一个序列。 **存储：**一个会话的事务存储。
**表：**由一个对象拥有的一组行，具有类型化列（标量或`json(...)`）的平面记录。
