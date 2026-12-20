# 属于主机的文档和表行(spec)

构建决策"文档和表格行可以属于主机"（`decisions.md`，2026-11-09）。 上下文：p3的
服务器上的会话数据（`apps/p3/docs/decisions.md`，最后一个条目;`status-2026-11-09.md`§6）。

**问题。**p3保留有关服务器上会话的事实（标题，pin，通道绑定），因为它们是需要的
当会话的worker关闭时。 他们必须与会话一起旅行：`exportData(Session({ id: "S1" }))`必须携带
他们，`importData`必须把他们带回来，一个删除必须删除它们。 今天，服务器商店里没有任何东西说哪个
记录和行是关于`S1`;字符串键`"S1"`可以是任何东西。

**解决方案。**文档键或表格单元格可以是主机类型的地址。 商店将地址键记录在
索引的`host`列（文档）或表的一个主机列中，因此它可以精确地导出、导入和删除
属于一个地址的数据。 插件不写导出代码。

## 1. 由主机类型键入的文档

```ts
const Meta = defineState("session-meta", {
  schema: obj({ title: str() }), version: 1, initial: () => ({ title: "" }),
  keyed: Session,                        // a host kind; `true` keeps string keys
  persist: true, checkpointWhen: () => true,
});
const meta = self.state(Meta);           // KeyedHandle<{ title: string }, Address<typeof Session>>
await meta.change(Session({ id }), (d) => { d.title = "x"; }, ctx);
for await (const address of meta.keys(ctx)) …           // addresses, decoded from their keys
self.tx(async (tx) => (await tx.draft(meta, Session({ id }))).title = "y", ctx);
```

- `defineState`的`keyed?: true | HostKind`。 `StateDefinition<T, K, P>`冒`K extends boolean | KindShape`;
  `definition.keyed`保持`boolean`（两者都是如此），新的`definition.host: HostKind | undefined`。
- `KeyedHandle<T, Key = string>`：`get`，`keys`，`watch`，`at`，`change`，`retire`采取/产量`Key`。 `HandleOf<D>`:
  `keyed: true`给`KeyedHandle<T>`，`keyed: K`给`KeyedHandle<T, Address<K>>`。 `Tx.draft`/`Tx.retire`取
  `KeyedHandle<T, Key>`和`NoInfer<Key>`。
- 主机键定义的句柄只接受**类型的地址**（JavaScript调用者的信任边界）:
  一个字符串（空字符串和一个省略的键包括：每个输入键的入口点，`tx.draft`和`tx.retire`，也是
  通过`slot.key(slot.keyOf(key))`;singleton（忽略它），另一种或不适合这种类型的params
  字段类型为`invalid/args`。
-**规范存储的地址键**（`keyOfAddress`）：对于插件手中的地址（文档键，
  `host(...)`单元格或操作数，一个键控成员的键）从参数（`addressKey`）计算，从不从其
  `.key`;主机数据调用（导出和删除选择，导入的复制目标）按原样采用`address.key`。 两者兼而有之
  然后通过`str()`文本规则（`storedText`：一个单独的Agent变成U+FFFD，NUL被拒绝
  `invalid/args`)。 相同的密钥是文档在内存和存储中的密钥，一个`host(...)`单元格，一个记录的`host`
  和主机-数据选择。 `keys()`将每个存储的密钥解码回一个地址（`addressOfKey`：分割
  转义键，`int()`字段为数字，`bool()`字段为布尔值；另一种或部分数的键
  抛出）。 解码的密钥不会重新验证（所有者，审查第2轮：没有过度热心的检查）。
- 一个持久的主机键控文档的记录得到`host = key`;一个字符串键控或单例一个`host = NULL`，所以一个
  字符串键永远不能作为一个地址. **在每次查找和加载时都会检查鉴别器：**主机键控
  定义查找具有`host` NULL（或另一个`host`）的记录，或字符串键的记录查找具有
  `host`，失败它的对象`broken`（"用字符串键存储;通过会话声明键控：显式转换它"），作为
  翻转`keyed`做。 没有隐式转换；转换是存储中的显式一次性迁移（§9）。
- 用另一种`keyed`类型（字符串到主机或另一种主机类型）重新声明名称失败尝试`broken`，作为
  翻转`keyed`今天做（`SlotDefinition.check`）。
-**键控成员携带钥匙类型。**`keyed(schema, Session)`声明本地合约的keyed成员
  `Session`的地址（`keyed(schema)`保留字符串键）。 该成员的名称是该成员的正常形式的一部分
  （`{ keyed: <schema normal>, key: "session" }`，只有当存在，所以现有的指纹留下）。 类别:
  `KeyedWatchable<T, Key>`;主机键控成员的实现是一个`KeyedWatchable<T, Address<K>>`(a
  主机键控句柄是一个）。 引用的键控成员（`ReferenceKeyed`）检查并编码具有
  `keyOfAddress`在它们穿过电线之前;电线，引脚和提供商的插槽使用规范密钥。 `evolve`
  取`keyed(member, schema, kind?)`/`addKeyed(member, schema, kind?)`;更改的密钥类型是
  成员，而`checkAccepts`只需要`"refuse"`（值映射不能映射键）。

## 2. 存储架构版本3

```sql
ALTER TABLE chord_documents ADD COLUMN host TEXT;
CREATE INDEX chord_documents_host ON chord_documents (host) WHERE host IS NOT NULL;
```

在`store/schema.ts`中追加到`MIGRATIONS`；`STORE_SCHEMA`变为3。 `DocumentRecord.host?: string`;
`createDocument`的地址可能携带`host`;`insertDocument`写入它，每次读取的记录都会返回它。 档案室的
`RECORD`模式采用`host: opt(str())`;`importStore`将其作为格式良好的文本进行检查。 档案保持`format: 1`;他们的
manifest说`schema: 3`（旧代码通过架构检查拒绝它们）。

## 3. `host(Kind)`表列

```ts
const Labels = defineTable("labels", {
  version: 1,
  columns: { session: host(Session), label: str() },
  key: ["session", "label"],
});
tx.put(labels, { session: Session({ id }), label: "red" });
await labels.page(query(Labels).where((t) => eq(t.session, Session({ id }))), 50, ctx);   // rows read back as Address
```

- `host(kind)`（新文件`store/host-column.ts`）返回值为`Address<K>`的列架构。 存储为
  持有地址键的非`opt` `TEXT`单元格;对于存储引擎，它是一个`str`列（SQL，applier，evaluator,
  出口不需要新的类型）。 它的`ColumnRecord`是`{ type: "str", host: "<kind name>" }`;该`table`写和
  目录携带`host`，因此表指纹包括它（存档`column`架构：`host: opt(str())`）。
- 规则（声明错误）：每个表最多一个主机列;从不`opt(...)`;没有默认值。 它可能是一个关键列
  和一个索引列（`OrderColumn`，`KeyOf`给出`Address<K>`）。
-**自动索引：**定义在列上添加索引`host`，除非键以它开头（
  主键已经复盖它）。 声明的名为`host`的索引被拒绝，除非它正是该索引（
  `evolveTable`以那种方式进行）。 仅由`defineTable`（或新基地）添加：`evolveTable`的`add`拒绝a
  主机列（无默认值）；`drop`删除其索引；`rename`重命名索引的列。
- 值：`put`，键，`set`和比较操作数采用列类型的地址，存储为规范键
  （§1，包含文本规则）;将解码密钥读取到地址中。 `eq`、`ne`和`inArray`比较主机列；`lt`/`lte`/`gt`/`gte`/`prefix`、`isNull`
  主机列上的表达式被拒绝`invalid/args`。
- Applier只在没有默认值的非`opt` `str`列上检查记录的`host`，每个表最多检查一个。

## 4. 存储操作(`store/host-data.ts`)

公共（`store/index.ts`），只读:

```ts
exportHostData(store: Store, address: Address, context: Context): AsyncIterableIterator<ArchivePart>;
readHostArchive(parts: AsyncIterable<unknown> | Iterable<unknown>, context: Context): Promise<HostArchive>;
```

内部，仅由主机的协调调用（§5;主机的`importHostData`/`deleteHostData`是公共
方式）:

```ts
importHostData(store: Store, archive: HostArchive, plan: HostImportPlan, commit: HostCommit, context: Context): Promise<HostDataCounts>;
deleteHostData(store: Store, key: string, commit: HostCommit, context: Context): Promise<HostDataCounts>;
// plan: { target, existing, histories }; commit: { fence, after } (the host's fence and its reads in the step)
```

主持人的选项和结果:

```ts
type HostImportOptions = {
  readonly address?: Address;                   // a copy under this address; default the archive's
  readonly existing?: "refuse" | "replace";     // default "refuse"
};
type HostDataCounts = { readonly documents: number; readonly rows: number };   // created or retired, put or deleted
```

**导出**（`export.ts`的`StoreExport`与选择`{ kind: "all" } | { kind: "host"; key }`）：现有的
格式，像`store.export`那样持有提交队列。 使用`host: <address key>`的清单（新的可选清单
字段；`importStore`拒绝带有`host`的清单）。 然后，每个记录的表与主机列（通过SQL名称），其
`table`写入，其主机单元是键的行的`put`s（键顺序，100页），其`index`写入。 然后将
以`host = key`（按id）作为`document.create`的记录没有基数，每个记录都有其保留的修订。 `end`。

**读取**（`readHostArchive`，信任边界）：归档模式（`checkPart`）检查的每个部分，顺序:
清单（`format`1，`schema`到我们的，`host`目前，格式良好的文本），表格组，文档，`end`与正确的计数。 每个表都有一个主机
列；每个`put`的主机单元，每个记录的`host`和密钥等于清单的`host`；记录是活的，历史的
`none`（Chord's），格式良好的文本；修订从基础开始，版本开始。 每个记录的值都被折叠
（基地加三角洲）一次。 保存在内存中：一个存档就是一个提交。

**公共表面。**只有`exportHostData`和`readHostArchive`是应用程序可以调用的存储函数（都是只读的）。
导入和删除更改数据活动对象持有，因此它们只能通过主机到达（§5）；存储级别
`importHostData`/`deleteHostData`是内部的（不是从`store/index.ts`导出的，不是在`Store`上）;主机调用
它们在其协调范围内（§5）。

**将**导入到可能保存数据的存储中（通过提交队列进行一次提交，记录在发件箱中作为普通
写入，所以同步和备份看到它）:

1. 目标密钥=`options.address?.key ?? archive.host`;另一种比存档的是`invalid/args`。
2. `existing: "refuse"`：具有`host = target`的任何记录或目标的主机列中的任何行
   kind拒绝提交`invalid/args`（"...有数据;用现有导入：替换"）。 `"replace"`：那些记录是
   在同一个提交中，先删除（`document.retire`）和删除的行（`deleteWhere`，计数）。
3. 表（存档的元数据没有比较：指纹是公共的，没有安全边界；所有者，审查
   第2轮):
   -**这里没有记录：**从存档的`table`和`index`写入创建（applier-checked）;它的行放为
     记录下来。 它的所有者的激活稍后会检查并迁移它，就像每个表一样。
   -**记录在这里的存档版本，都`ready`：**行被合并，因为它们是。
   -**记录在较新的版本，或存档的表`migrating`（在急切迁移期间采取的导出）:**
     行在合并之前在内存中迁移（如下所示）。 比记录的存档表更新的存档表，或
     记录表本身是`migrating`，被拒绝`invalid/args`。
   - 每个`put`，在迁移和副本重写之后，必须将目标保存在**记录的**表自己的主机中
     列（从不存档的）;否则`invalid/args`。 每个`put`由应用程序根据记录的列进行检查;一个主要的行
     键已经存在（另一个地址的行）拒绝`invalid/args`而不是被复盖。

   **导入时迁移**（决定：导入的内容与所有数据一样迁移）。 它需要插件的代码，
   表的`evolveTable`历史记录：主机从表的实时所有者声明中获取它（激活
   所有者，一个`local`类型，在导入进入其独占阶段之前，在这里提供空参数；未提供或
   未能激活：拒绝`invalid/args`）。 存档的版本`a`（在历史中；一个`migrating`与一个
   data step to resume)带到录制的版本`n`
   逐行，就像急切的迁移一样：对于来自`a`的每个版本`w`（仅适用于`migrating`存档表：
   数据步骤）或`a + 1`到`n`：步骤之前的编辑（`rename`移动单元格，`add`放置其默认值或离开
   它不存在，`json`什么也不改变），一行的数据步骤与`$v < w`（`rows`：行上的补丁解码与
   步骤的表，其结果检查和设置，`$v = w`;`update`：其`where`在存储的行上评估，其
   `set` applied，`$v = w`），之后的编辑（`drop`删除单元格）。 `json(...)`细胞保持其记录
   版本（它们在访问时迁移）；一个步骤设置的单元格在该步骤采用列的版本。 结果是一个
   `put`在`$v`计算，从来没有推断。
4. 文档：每个记录一个`document.create`，带有**新id和seq**（提交的），其折叠值为基础
   在记录的版本和指纹，`host = target`。 保留版本：迁移发生在拥有版本时
   对象加载它，就像每个文档一样。
5. **复制**（目标与存档的不同）：宿主细胞和记录的`host`成为目标键，而记录的
   当它等于存档的密钥时，`key`也是如此。 没有别的：JSON值中的地址不会被重写。

**删除**：一个提交使用`host = key`退出每个记录，并在每个表上运行`deleteWhere(col = key)`
其主机列具有地址的类型（删除没有数据的地址仍然需要seq;它的发件箱提交
记录计数为0的`deleteWhere`s)。

## 5. 现场业主(主机API)

存储操作更改保存在内存中的数据实时对象（驻留和固定键控文档、实时查询,
事务正在读取的表行）。 主机是导入和删除的唯一公共方式:

```ts
interface Host<P> {
  exportHostData(address: Address, context: Context): AsyncIterableIterator<ArchivePart>;
  importHostData(parts: AsyncIterable<unknown> | Iterable<unknown>, context: Context, options?: HostImportOptions): Promise<HostDataCounts>;
  deleteHostData(address: Address, context: Context): Promise<HostDataCounts>;
}
```

**主机数据门**（`host/host-data.ts`，每个主机一个）：主机数据操作之间的读写器门
（编写者，一次一个，按调用顺序）和每个激活（读取器）的加载阶段：来自`documents.hydrate`
通过持久负载、表准备和实时查询负载的尝试（第一次激活、重试、
reload的继任者）。 操作的回合包含一个或多个独占部分：在一个等待期间到达的激活
在负载阶段之前，一个部分只有在负载阶段完成后才开始。 因此，没有所有者可以加载
独占部分期间的地址，以及插槽和实时查询集不能在其下更改；
部分（为其表历史记录激活所有者的导入）激活运行。 线只在一个
exclusive section,in identity order,by one operation at a time:两个操作之间没有锁顺序循环，一个load
阶段从不等待等待它的操作。

`importHostData(parts, ctx, { existing: "replace" })`对`Session({ id: "S1" })`的跟踪:

1. 在批处理之外;存档读取并检查（可取消）。
2. 等待操作的回合（可取消），然后独占（正在进行的负载阶段首先等待，所以一个
   reload的后继者或更改表的较早操作可见）：存档的表，其行必须
   迁移，针对目录，因为它是现在，和他们的历史从活所有者的声明。 没有的业主
   一个在独占部分之间被激活（服务的`local`类型的`get`），并且该部分再次运行;仍然
   没有一个，进口被拒绝。 它激活的所有者在操作结束时被释放，但是它结束。
3. 在同一独家部分：**受影响的拥有者**：拥有
   `host(...)`类型的列（目录和存档），目标（存储）和存档的记录的所有者
   记录，以及具有由该类型键控的持久插槽的活动对象。 它们的活物的线条是用身份来识别的
   订单（可取消；一个被放弃的收购在它到来时释放该行）：他们的交易没有运行，所以没有
   `tx.get`看到行在事务中期发生变化。
4. 行迁移（§4），写入暂存。 只有在调用方的上下文未中止时，提交的围栏才承认
   （`released`否则，没有写入）;承认后提交运行到其结束。 没有防范电话后
   `host.close()`（业主，审查轮2）：商店自己关闭拒绝他们。
5. **在提交步骤**中，在写入之后：对于每个受影响的对象，每个主机键槽和目标键,
   存储的文档通过步骤找到并加载（它看到提交的写入），并通过插槽的
   定义（版本检查，`migrate`，鉴别器）;在受影响的表上的每个实时查询都会在
   步。 还没有采取任何措施;拒绝的步骤没有采取任何措施。
6. **采用**（围栏的`adopt`，在`COMMIT`之后，在一个`host.batch.commit`中）：每个插槽的密钥都采用新的
   值（其观察者的根替换），其退休（`retired`帧）或在其记录没有时保留
   变化；每个查询采用其运行。 派生重新计算一次，每个链接得到一个消息（W1），作为一个普通
   承诺。 它的所有者无法读取的文档（失败的`migrate`）在其插槽中不会更改任何内容（它的引用保留
   他们拥有的值）并且显式地失败了所有者`broken`（`fail`，在批处理之后）；a
   失败的查询是一个失败的成员，就像在提交中一样。 也不能阻止其他人。 采用是同步的：没有
   呼叫者可以取消它.
7. 线,门和所有者引用发布.

`deleteHostData`是步骤1，3到7（无迁移）。 Export既不需要门也不需要行：它持有提交队列。 没有商店或
在批处理中，调用拒绝（`invalid/args`）。

## 6. 套件

- `exportData(address, path, ctx)`：服务器首先将`host.exportHostData(address)`作为JSONL写入暂存文件
  在`path`旁边;tar得到它作为`server.archive`（在`store.archive`之后，在`files/`之前）。 正在运行的工人包
  它进入它的tar（`HostData.exportTo`采取`server`，暂存路径）;否则`packData`做
  (`packData(dir, manifest, server, path, ctx)`，`packStore(store, files, manifest, server, path, ctx)`)。 套件的
  存档`ARCHIVE_FORMAT`变为2（需要`server.archive`;格式1存档被拒绝）。 服务器的部分
  工人的部分是在两个时间点采取的：没有交易跨越两个商店（接受）。
- `importData(archive, address, ctx, options?: DataImportOptions)`（`{ existing?: "refuse" | "replace" }`）：
  清单的地址必须有`address`的种类；当`address`与清单的不同时，它是一个副本。
- `deleteData(address, ctx)`（新）：在其worker运行时拒绝。

**一个提交，最后，在工人的锁下**（所有者，在三角洲审查之后：没有日志，没有提交标记）。 该
服务器的主机数据提交是一个提交，也是最后一步；当之前发生任何故障时，它之前的内容将被撤消
它。

`importData`:

1. 将整个存档解压缩到地址旁边的暂存目录中（`unpackStaging`：创建的存储，文件
   恢复，`server.archive`保持）。 易犯错误;什么都没有改变。
2. 使用`existing: "replace"`，将旧目录移到一边（`<dir>.aside-<uuid>`）。
3. 将暂存目录重命名到位。
4. 服务器的导入（`host.importHostData(parts, ctx, { address, existing })`），一次提交，最后一次。

如果（4）之前的任何事情失败，或者（4）肯定拒绝，重命名被撤消（新目录被删除，旧目录
一个放回去），分期被清理，进口拒绝。 如果（4）以未知的结果拒绝（商店停止了）
期间或之后`COMMIT`：`unavailable/storage_failed`），什么都没有撤消：进口拒绝这么说，新的
目录到位，旧的放在一边。 （4）成功后，`server.archive`和aside目录被删除
（尽最大努力：吃剩的是无害的）。

`deleteData`（worker运行时拒绝）：服务器先删除（一次提交），然后删除目录。

**崩溃窗口**（记录，未自动恢复）:

- 在（3）和（4）之间的导入崩溃：新目录没有服务器数据（和旧目录）就位
  躺在一边）。 修复：使用`existing: "replace"`再次运行导入。
- 一个删除崩溃后，服务器的删除：目录停留，一个孤儿什么都没有指。 一个重复
  `deleteData`删除它（服务器的部分已经消失了，所以没有被拒绝）。
- 在（3）之前或解压缩期间崩溃：暂存目录（`.chord-import-*`）留在
  地址的目录；它们没有任何人读到的东西。

## 7. 测试（每个源文件一个文件；全部存在）

- `contracts/host-kind.test.ts`：`addressOfKey`往返（str，int，bool，oneOf，转义`|`和`\`，没有params,
  另一种拒绝）;`keyOfAddress`拒绝字符串，另一种，缺失，额外或错误类型的字段，并重新计算
  一个伪造的`.key`。
- `contracts/declare.test.ts`，`contracts/accepts.test.ts`：主机键控键控成员（数据中的类型和
  指纹，一个未申报的种类拒绝;一个改变的关键种类只拒绝）。
- `documents/definition.test.ts`：`keyed: Session`设置`host`;类型;未声明的类型。
- `documents/handles.test.ts`：主机键控句柄的`change`/`get`/`keys`/`watch`/`at`/`retire`与地址（在
  内存）;字符串，空字符串和省略的键拒绝。
- `documents/slot.test.ts`：使用另一种密钥类型重新声明失败。
- `documents/keyed-slot.test.ts`：在步骤中读取的主机数据更改文档（`readChanged`：不存在，不变,
  现在）和采用（`adoptChanged`：一个固定钥匙的创建和退休，一个居民的）；一个`failed`离开
  驻留键和固定键的上一个（非`initial()`）值。
- `documents/persistence.test.ts`：主机键控记录存储`host = key`，字符串键控`NULL`;鉴别器。
- `host/members.test.ts`：通过同一主机引用按地址读取并固定的主机键成员
  `at(address)`在另一个工厂，字符串拒绝;一个键控否则拒绝的句柄。
- `store/store.test.ts`：架构2存储迁移到3及其记录。
- `store/engine.test.ts`：`host`写入，读取，按主机列出;部分索引。
- `store/host-column.test.ts`：辅助，编码/解码，规范密钥（单独Agent，NUL），拒绝。
- `store/table.test.ts`，`store/columns.test.ts`：一个主机列，没有`opt`，自动索引（当
  密钥从它开始），一个声明的`host`索引，指纹与种类，密钥和行类型的变化。
- `store/rows.test.ts`,`store/expression.test.ts`:puts,keys,`stored`/`addressed`,set,`eq`/`ne`/`inArray`
  地址;订单比较，`isNull`，`prefix`和表达式拒绝。
- `store/table-changes.test.ts`：主机列的`tx.get`复盖。 `store/applier.test.ts`：主机列记录。
- `store/export.test.ts`：主机选择。 `store/import.test.ts`：`importStore`拒绝主机存档。
- `store/host-data.test.ts`:export;import到一个空的store,into one with data(refuse,replace),a copy under a
  新地址（重写键和单元格，JSON不变）；另一种，没有所有者历史记录的旧表
  和密钥碰撞拒绝;伪造档案拒绝（没有主机，没有结束，没有主机列，外国主机单元格或记录,
  另一个历史记录，没有基地）;与三角洲折叠的基地;由记录的主机列检查的行（移动的主机
  注释）；一个没有历史记录的`migrating`表被拒绝；由规范键选择；导入和删除
  公共表面;删除及其发件箱写入。
- `store/import-migration.test.ts`：行通过编辑和`rows`/`update`步骤与`$v`精确，停止在
  记录的版本，一个`migrating`存档恢复，一个`json(...)`单元格一个步骤设置采取列的版本（一个
  不变的一个保持自己的），历史之外的版本拒绝了。
- `host/host-data.test.ts`：门（独占部分，放弃时打开）;固定钥匙，居民和
  在一个批处理中导入和删除后的实时查询（派生看到一个帧）；仅表的所有者
  coordinated(`tx.get` stable);入学前的一个abort writing nothing;入学后的一个取消。
  和采用；一个不能单独读取导入失败的所有者；一个较旧的表迁移（它的所有者激活），
  较新的拒绝；在导入期间等待的激活（视图固定板的密钥）；在
  导入，排队导入看到其后继者迁移的表；激活的所有者在导入时释放
  拒绝了；没有商店。
- `node/app/archive.test.ts`：服务器部分打包和解包成暂存;拒绝留下任何东西。
- `node/app/app-export.test.ts`：导出、导入（复制、拒绝、替换）和删除携带服务器的记录和行；
  排序（在提交之前撤消，在未知结果之后保留，首先在服务器上删除一个孤立目录
  通过重复删除删除）。
- 示例`test/examples/66-host-data.ts`：由worker主机地址键控的服务器文档和表行。
  以该主机的导出和导入（Chord级别：`exportHostData`，`importHostData`作为副本，拒绝,
  `deleteHostData`;该套件每个地址做同样的事情）。

## 8. 没有改变

Durable的文档（从不主机键），同步批次（写入是普通的），`Files`（它的每个地址索引
服务器不是主机键控的;稍后的更改可以给它一个主机列）。

## 9. 开放点（也在`slices.md`"结转"中）

- 将存储的字符串密钥文档转换为主机密钥：显式一次性存储迁移（无构建）。
- 将主机列添加到现有表（`evolveTable`拒绝：没有默认值;新的基础工作）。
- 导入时的迁移需要在导入主机上服务的所有者;没有其所有者代码的商店拒绝。
  桌子。
