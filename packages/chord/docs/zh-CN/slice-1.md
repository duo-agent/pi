# 切片1：一个主机，本地对象（规格，供所有者批准）

状态：**批准（所有者，2026-10-22）**，经过阿斯特拉和寓言的规范审查。 构建切片1的单一来源,
与`slices.md`（分配给切片1的条目）和`design.md`中的特征图一起，完整读取（最
相关部分：§3主机, §5-§7, §8, §9, §11, §12, §16, §18); 规则来自决策日志
(`packages/chord/docs/decisions.md`);代码样式：根`AGENTS.md`的部分"Chord v2代码样式"。 建立在
L1(`src/contracts`、`src/data`)和Chord的共享watch手柄(`src/watch.ts`)。

## 这个切片后应用程序可以做什么

```ts
const Notes = local("notes.store", {
  version: 1,
  params: {},
  members: {
    notes: obj({ list: arr(Note) }),
    titles: arr(str()),
    count: int(),
    add: method(obj({ text: str() })),
    saveDraft: method(obj({ conversation: int(), body: str() })),
  },
});
const Draft = local("notes.draft", {
  version: 1,
  params: { conversation: int() },
  members: { summary: str() },
});

const NotesDoc = defineState("notes", { schema: obj({ list: arr(Note) }), version: 1, initial: () => ({ list: [] }) });
const Drafts = defineState("drafts", { schema: obj({ body: str() }), version: 1, initial: () => ({ body: "" }), keyed: true });

const facet = defineFacet<AppPrincipal>((host) => {
  host.serve(Notes, (_, self) => {                                // empty params: lives as long as the host
    const notes = self.state(NotesDoc);
    const drafts = self.state(Drafts);                             // keyed: one document per conversation (P3 pattern)
    const title = mapShared((note: Note) => note.text.slice(0, 20));
    return {
      notes,
      titles: self.derive([notes], ([n]) => title(n.list)),
      count: self.derive([notes], ([n]) => n.list.length),
      add: async ({ text }, ctx) => {
        await self.tx(async (tx) => { (await tx.draft(notes)).list.push({ text }); }, ctx);
        return null;
      },
      saveDraft: async ({ conversation, body }, ctx) => {
        await self.tx(async (tx) => { (await tx.draft(drafts, String(conversation))).body = body; }, ctx);
        return null;
      },
    };
  });
  host.serve(Draft, ({ conversation }, self) => {                  // params: lives while referenced
    const store = self.get(Notes, {});                              // declared here, live before this object is
    return { summary: self.derive([store.count], ([c]) => `conversation ${conversation}, ${c} notes`) };
  });
});

const host = createHost({ onError: (error) => log(error) });       // no address: local types only
await host.load([{ name: "@app/notes", facet }], ctx);
const notes = await host.get(Notes, {}, ctx);                      // live and hydrated
await notes.add({ text: "milk" }, ctx);
notes.count.value;                                                 // 1
const w = await notes.count.watch(ctx);
w.start(async (value) => console.log(value));
notes.release();                                                   // ends w; the object lives on (empty params)
await host.close(ctx);
```

## 1. 主机和方面

- `createHost({ telemetry?, onError? })`：一个没有地址的主机；它只服务于这个切片中的`local`类型。
  `telemetry`是适配器（默认为NOOP）;`onError`接收后台错误（一个抛出的监视侦听器）。
- `defineFacet<P>(setup)`返回为应用程序的主体类型`P`键入的facet（基本代码绑定一次;没有什么是
  在运行时检查）。 `setup(host, self)`在`host.load`内部同步运行，只声明：`host.serve(Type,
  factory)` and facet documents through `host.serve` (C16, owner: built now). `self.state(Def)`
  投掷。
-**Facet文档（设计§9，§16）：**facet是一个具有主机生存期的纯对象;它的文档寿命一样长
  作为主持人。 Facet服务的对象可以读取facet的句柄，并在它们自己的`self.tx`中起草它们
  用自己的文档，原子地（锁定顺序：对象自己的行，然后是平面的行）。 切面永远不会
  起草服务对象的文档；其他方面的对象不能使用它们。
- `host.load(facets, context)`：`facets`是带有npm风格插件名称的`[{ name, facet }]`;重复名称或类型
  服务两次被拒绝。 每次安装运行后，每个服务的`local`类型与空参数被激活（Q-A，
  start barrier);`load`当所有都是live时解析。 如果一个失败，`load`结束它激活的所有内容并拒绝;
  然后主机为空。 在`load`解析之前制作的`host.get`等待它。
- `host.close(context)`：拒绝新调用，结束每个对象（以反向激活顺序），并在所有具有
  结束了。

## 2. 对象

-**标识：**每个`(type, params key)`一个对象（L1的`checkParams`和`identityKey`;本地没有主体）。
-**Lifetime(Q-A):**在`load`创建一个空params的本地类型，并一直存在到`close`；一个有params的类型
  由第一个`get`创建，并在其最后一个引用被释放时结束。
-**工厂：**`(params, self) => implementation`，同步和声明式，每个对象运行一次。 该
  实现完全具有合同的成员：状态成员是其值的JSON `Watchable`（文档
  句柄，一个派生，一个引用的成员），一个方法是`(args, ctx) => Promise<result>`。 L1的`Implementation<C>`
  将成员国类型为`Watchable<Static<schema>>`（所有者，2026-10-22）。
-**激活（设计§6）：**运行工厂;获取它用`self.get`声明的引用（激活它们的
  对象，如果需要的话），并等待，直到他们是活的;检查成员（正是合同的，状态成员JSON
  watchables，Q14）;计算每个派生的第一个值;然后对象是活的，调用继续。 扔到任何地方
  在激活（工厂，依赖的激活，成员检查，第一个派生计算，`initial()`失败
  schema）拒绝带有该错误的`get`（或`load`），释放获取的所有内容，不留下任何对象。 失败
  状态，退避和重试是切片2。
-**结束：**对象上的新调用失败`released`;其每个正在运行的调用的上下文被中止;从那时起
  在它的`self.tx`抛出`released`（一个仍然运行的方法不能再改变任何东西）;它的派生是分离的
  从它们的源（没有源保持对结束对象的派生的引用）；它的引用被释放；
  文件被删除;其成员上的每个watch都结束`ended`。 结束不等待正在运行的呼叫（流失
  与当地人一起到达切片2，设计§3）。

## 3. 参考资料

- `host.get(Type, params, context)`返回一个引用，一旦它的对象是活的;`self.get(Type, params)`声明一个
  在工厂中：它在对象生效时生效，并在对象结束时释放。
- 引用是从合同的成员列表（没有Agent）构建的普通对象：`ref.<state>`是`Watchable`
  （`value`，`watch(ctx)`），`ref.<method>(args, ctx)`调用方法，`ref.release()`释放它（幂等）。 之后
  释放，每次使用抛出`released`。
-**调用：**参数和结果通过引用传递；参数在提供程序中用L1的`checkArgs`进行检查
  针对当前版本（`bindProvider(contract, {})` at serve）：未知方法`invalid/member`，错误参数
  `invalid/args`;不检查结果;无参数方法采用`null`。
-**Per-reference watches**(owner)：在发布时通过参考端(`ended`)获得的watch，甚至
  而其他引用使对象保持活动状态。
-**合同匹配**（所有者）：在`get`，调用者的合同必须有提供者的版本和指纹（
  相同的声明，或一个相同的声明），否则`contract_mismatch`。 通过`accepts`的旧版本附带
  切片7。
-**保留的会员名称**（所有者）：`then`，`release`，`state`和`retry`被拒绝作为会员名称
  声明（`remote`，`local`和`evolve`中的L1检查），因为引用有它们（`release`现在，`state`和
  切片2中的`retry`和`then`将成为一个等待的引用。
-**Cycles(Q5,one host;owner):**在`self.get`激活期间，Chord遵循等待的对象链
  激活；到达被激活的对象失败，用`invalid/cycle`激活，命名周期
  （`a → b → a`）;什么都没有保留。
- `ctx`在这个切片是一个普通的`Context`（取消和遥测）;`ctx.get`和`ctx.principal`附带
  切片3。

## 4. 内存中的文档（§9，P2）

- `defineState(name, { schema, version, initial, keyed? })`：根是JSON对象。 需要`checkpointWhen`
  仅适用于持久化文档（切片6;所有者，2026-10-22）。 `migrate`带有切片6和7。
- `self.state(Def)`返回与此对象绑定的句柄;每个文档都在内存中，对象的实例状态
  （P2），结束时就消失了。
-**单例句柄：**`handle.value`是当前值，`initial()`直到写入或退休后（Q11）；
  手柄是一个`Watchable`。
-**键控句柄：**`await handle.get(key)`给出值或`undefined`;`handle.keys()`是`AsyncIterable`的
  当前键（形状持久性保持）;键是字符串。 键控句柄不是`Watchable`（活句柄）
  集合是持有列表或地图的单例）。
- `initial()`在第一次使用定义的`initial()`（R8）时，会根据模式检查一次。

## 5. 交易（§9，R12，R13）

- `self.tx(fn, ctx)`：一个对象的事务一次运行一个（它的行）。 `fn`得到`tx``await tx.draft(handle,
  key?)` returns the document's draft (Delta's `track`, `beginChange`;同一份文件给出了相同的草案内
  一个事务）;`tx.retire(handle, key?)`删除一个文档（缺席时为无操作）。 `self.tx`返回什么`fn`
  回报。
-**提交：**当`fn`解析时，如果`ctx`被中止，则事务将被丢弃；否则每个草稿都准备好
  （Delta的`prepare`：ops记录，只检查放置值），未更改的草稿不提交任何内容，所有更改
  文档在**一批**中采用（指针交换）（第6节）。 一扔就丢弃了一切.
- 当事务结算时，草稿被撤销（触摸一个抛出，R12）;事务返回普通值和
  提交后从句柄读取数据。
- 一个事务只起草它自己的对象的文档和它的面（任何其他句柄抛出）。 里面`fn`：没有
  第二个`self.tx`，没有对其他对象的调用（Durable的规则;记录，未检测到）。
-**Shorthands(C14,owner:built now):**`handle.change(fn, ctx)`(keyed:`handle.change(key, fn, ctx)`)运行一个
  加载文档并调用同步`fn(draft)`的事务;`handle.retire(ctx)`(keyed:
  `handle.retire(key, ctx)`)使其退休。 两者都是`self.tx`的薄包装。

## 6. 衍生品和批次(W1,§11,§12)

- `self.derive(sources, compute)`：来源是JSON `Watchable`s（此对象的句柄和派生，
  其`self.get`引用）;仅跟踪声明的源。 `compute`是它们的同步纯函数
  值；其结果是JSON。
-**拉模型。**只提交标记：依赖于已更改文档的每个派生，直接或通过其他
  派生，包括主机上其他对象的派生，被标记为脏（O（依赖项），仅标记）。 一个派生的
  `value`在读取其源的值（如果它们是脏的，则首先重新计算）后，当它是脏的时重新计算;
  因此，每个派生每批最多计算一次，并且总是在其来源之后，包括钻石。
-**批处理**（每个主机一个）：提交的采用发生在它里面；在最后一次采用之后，仍然是同步的,
  每个改变的监视值都被读取（监视派生通过拉重新计算），它的操作计算
  （`diffRevisions(old, new)`对于一个派生，提交的ops对于一个文档），它的watch每个得到一个帧。 A
  只有当观察到的东西依赖于它时，才会在批处理中重新计算派生；否则它会保持脏状态直到读取。
  阅读一次`.value`并不能让它被观看。
- 一个抛出的派生只失败自己：它的`value`抛出错误，它的watch结束`failed`；一个派生它
  读取时抛出相同的错误。 在激活过程中失败的派生失败激活（第2节）。 失败了
  派生保持失败，直到重建对象。
-**重入：**批处理内部（采用，派生计算，包括提交外部的惰性计算），`self.tx`,
  `watch`，`release`，`get`，`load`和`close`，`invalid/reentrant`。 每个主机一个标志，在`finally`中清除。
- `mapShared(f)`：映射一个数组调用`f`只为以前没有看到的对象元素（通过标识），返回
  以前的结果是不变的；基元元素每次都被映射；缓存是`WeakMap`。
- `constant(value)`：一个永远不会改变的JSON `Watchable`（开始数据，§18）；可用作状态成员和源。
- 状态仅为JSON（L2决定）：文档或派生中没有字节。

## 7. 观看

`watchable.watch(ctx)`返回Chord的共享`Watch`(`src/watch.ts`)：采集时的值，然后每帧一帧
改变它的批处理，`(value, ops, ctx)`，按顺序，异步，其溢出，`stop`和结束语义。
每个帧与其提交一致;两个不同的watch不相对于彼此排序。 一个退休的
单例给出了帧`[["r", initial]]`（它变回`initial()`;单例总是有一个值）。 `ctx`的
中止取消watch。 抛出的监听器结束其watch`listener_error`并报告给`onError`（取
从结转）。

## 每跳成本

| 跳 | 工作 |
| --- | --- |
| 一个电话 | L1的三个查找和一个编译检查;引用参数 |
| 一个承诺 | 增量准备每个更改的文档，指针交换，每个依赖的脏标志，然后每个监视的更改值一个读取（派生重新计算一次）和一个帧每个监视，通过引用 |
| 一个未匹配的派生 | 读之前什么都没有 |

计数器（遥测，工作发生的地方）：L1的，加上`chord.derive.computes`和`chord.derive.diffs`。

## 这片带走的结转

从`carry-over.md`（L4部分）：向`onError`报告的监视侦听器错误；本机监视器拒绝作为状态
（通过成员检查：此切片中仅存在JSON watchables）;`defineFacet`由`P`键入。 离开这里
后来：插件错误形状，旧版本调用（7），`broken()`（2），削减C5，C6，C7，C13（2）。

## 测试

- 主机：负载运行设置，激活空参数类型，拒绝重复和双重服务；失败的激活
  使`load`结束它激活的东西;`get`在加载等待期间;`serve`外部设置抛出;关闭结束一切。
- 对象：每个params键一个对象；在第一次获取时创建并在上次发布时结束的params类型（文档消失了）,
  watch结束`ended`，它的派生物与其他对象的成员分离）；空params类型跨版本存在;
  激活失败（工厂，依赖关系，成员检查，首先派生，`initial()`）拒绝get并不留下任何东西;
  在其对象结束时运行的方法无法提交（`self.tx`抛出`released`）并看到其`ctx`中止。
- 引用：水合get；成员可观察；调用检查；释放引用抛出；`self.get`依赖
  保持活着，并在结束释放;每参考watch;合同不匹配;保留的成员名称拒绝在
  声明;一个两个对象和一个三个对象的循环失败与`invalid/cycle`，什么都不留下。
- 文档：单例初始，退休回到初始;键控get，键，退休;`initial()`检查一次。
- 事务：每个对象序列化；两次相同的草稿；不变的提交什么；抛出和中止丢弃；草稿
  在结算后被撤销；另一个对象的句柄被拒绝；一个被服务对象对自己的事务和它的方面的事务
  文档在一个批次中提交;shortthands。
- 批处理和派生：一个事务中的两个文档在一个计算和一个监视中同时获得派生
  框架；派生另一个对象的成员更新在该对象的提交批处理中；钻石计算一次;
  未抛出的派生保持懒惰，一次性读取不会使它渴望；抛出的派生只会失败自己和它的
  依赖项；重入引发提交和惰性计算，抛出后标志清除；`mapShared`标识。
- 观看：帧顺序，退休帧，取消，报告的侦听器错误。
- 每张桌子都有警卫。 GC：一个带有文档、派生和监视的结束对象被收集；一个释放的对象
  参考和停止的watch没有任何东西；分离的派生物不被它以前的来源持有。

## 尺寸

约1100条源极线。
