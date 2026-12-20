# L2:watchables和derives(spec,for the owner's approval)

状态：**被取代（所有者，2026-10-22）**：从这个规范构建的L2代码被丢弃（太通用了
还不存在的呼叫者的机器：节点，接收器，交付，发布）和构建切换到
垂直切片(`slices.md`)。 仍然有效：下面的"在指定时决定"部分，以及Chord的共享watch
柄(`src/watch.ts`)。 这里的其他一切都只是背景;不要从中实现。

原始状态：已批准；已决定开放点（下文）。 实现L2的单一来源；每个规则都来自决策日志
(`packages/chord/docs/decisions.md`:"Watchable and one watch API",W1,W2,W3,W4,W12,W14,Q14,R23,R24,
"更改捐款，`self.writable`"，"成本计数器"），除非标记**决定需要**。 代码样式：该部分
根`AGENTS.md`的"Chord v2代码样式"。

## L2是什么

在一个主机上可观察到的所有内容，以及更改的传播方式：一个值在**发布**（一个原子步骤）内更改
这可能会改变许多来源），之后重新计算它的派生，每个消费者都看到每个
出版一次，完全，按顺序。 没有对象，没有存储，没有链接：L3（存储）发布文档提交
通过它，L4（对象）从中构建成员，L6（链接）编码它刷新的内容，L9（注册表）从中组成。

来源：`packages/chord/src/next/watch/`（一个目录;文件按概念）。 重复使用不变：Chord的共享
`src/watch.ts`（watch-handle类型**和实现**，通过pi更改从Durable的`CommittedWatch`移动到那里
一、（2026-10-22；Durable使用相同的实现）、`src/delta/`（`Op`、`diffRevisions`）、`src/context/`,
`src/json.ts`，和L1的`data`错误（`invalid/reentrant`）。 没有从`next-frozen/`。

## 1. 两种

```ts
interface Watchable<T extends JsonValue> {          // documents, derives, reference members, constant(v), Durable views
  readonly value: T;
  watch(context: Context): Promise<WatchHandle<T>>;  // listener (value, ops, context)
}
interface NativeWatchable<T> {                       // writable(initial), composed registry values
  readonly value: T;
  watch(context: Context): Promise<NativeWatchHandle<T>>;  // listener (value, context)
}
```

- 一个`Watchable`携带JSON和ops的变化（Delta的`Op[]`）：ops将前一个值变成下一个值。
  按照惯例，值是不可变的：一个新值与旧值共享不变的部分；没有人改变一个值。
- 一个`NativeWatchable`携带任何进程内值（函数，运行时）;一个变化是一个新的值由身份
  (`!==`)。 改变本机值不会通知任何人。 它没有ops，永远不能成为合同成员国或
  去电线（Q14，W4）。
- 两者都带有运行时类型标签（`"json"`/`"native"`），因此L4可以通过一次比较拒绝本机状态
  （没有价值步行）。

## 2. 刊物(W1,W12)

```ts
const publication = createPublication();             // one per host
publication.publish(() => {                          // one atomic step
  notes.set(nextNotes, ops);                         // adopt: pointer swap + mark
  index.set(nextIndex, indexOps);
});                                                  // flush runs here, synchronously, before publish returns
```

- `createPublication()`返回主机的发布。 A**来源**(`jsonSource(initial, publication)`,
  `writable(initial, publication)`)属于一种出版物。
- `publish(adopt)`同步运行`adopt`。 在它里面，`source.set(value, ops)`（JSON）或`source.set(value)`
  （本机）交换值和**标记**：依赖派生变得脏，并且操作通过引用附加到每个派生
  watch的队列和每个水槽的批次。 O(1)每个依赖. 然后，仍然同步地并且没有任何`await`，
  **冲水**:
  1. 按照依赖顺序重新计算每个有消费者的脏派生（每个派生每次刷新一次，毕竟它
     sources），将其与`diffRevisions`的新旧值扩散到ops中，并标记其自己的依赖项;
  2. 为本出版物交付每个触摸水槽其批次（第6节）;
  3. 调用发布的flush侦听器一次（L6使用它每个链接发送一条消息）;
  4. 安排排队的监视帧（它们的侦听器稍后按顺序异步运行）。
- 每次更改都经过`publish`：L3的提交步骤（后端提交后;S1），内存提交（没有存储
  seq，出版物自己的计数器，W12），`writable.set`（它发布自己），注册表重新编译和
  入站电线批次。 每个发布都有一个数字（每个发布的计数器），用于排序和延迟检查。
-**重入：**在`adopt`和冲洗期间，`publish`，`watch`，`attach`，水槽的`detach`和`writable.set`
  抛出`invalid/reentrant`（W1：没有新的交易，观察或释放内部的步骤）。 停止watch手柄是
  允许在任何地方：它只分离，并且交付允许在迭代期间删除。
-**Context**(context last,required,as in Durable):`createPublication(context)`保持主机的上下文(it
  计数延迟读取计算，因为getter没有）;`publish(adopt, context)`和`writable.set(value, context)`接受上下文
  这计数刷新的工作，并成为帧的上下文。 `publication.number`是公开的（L3的内存提交
  号，W12);`publication.onFlush(listener)`返回其去除。
-**源结束：**一个JSON源有`set(value, ops)`，`retire()`，`end()`和`end({ error })`，都只在里面
  `publish`（发布顺序中的事件），在其批次后在该发布的同花顺中交付：watch退休，结束
  或失败;汇得到一个退休为`update(null, [["r", null]])`然后`end()`，结束为`end()`，失败为
  `fail(error)`。 一个失败的源的`value`抛出它的错误，所以派生它失败与相同的错误；一个退休
  是对`null`进行派生的更改；结束对它们没有任何改变。 端源上的`watch`或`attach`
  返回以相同方式结束的句柄或接收器。 一个可写只有`set`。
- `publish`之外的源集抛出（编程错误，`Error`，而不是ChordError）。

## 3. 衍生品(W1,W4,W14,R24)

```ts
const count = derive([notes], ([n]) => n.list.length, publication);
const visible = derive([notes, settings], ([n, s]) => ({ list: n.list.filter(...), theme: s.theme }), publication);
```

- `derive(sources, compute, publication)`：来源是由L2创建的`Watchable`s和`NativeWatchable`s（混合）
  相同的发布（源、派生、可写、常量；一个外部的可观察性，如Durable视图成为一个
  L2source first，L3d）;`compute`是它们当前值的同步纯函数;结果是JSON和
  派生是一个`Watchable`。
-**仅在消费时附加：**至少有一个消费者的派生（watch、水槽或消费派生）
  它）附加到它的来源，并在冲洗中重新计算。 没有消费者的用户没有订阅;阅读
  它的`value`重新计算它，如果任何来源的发布编号移动自上次计算（懒惰）。 所以一个未使用
  派生永远不会让工作或内存保持活力，当消费者离开时，没有任何泄漏。
- Ops：当一个用户派生重新计算时，`diffRevisions(old, new)`给出它的ops（身份短路：不变
  共享子树花费一个`===`)。 一个本机源的改变标志着没有ops的派生脏。 重新计算
  返回相同的值(`===`)不发布任何内容。
-**依赖顺序：**派生的等级比其最高等级的来源多一个；刷新按等级重新计算。
  源存在于派生之前，因此无法构建循环（在激活时，Q5，L4拒绝跨对象循环）。
-**一个抛出派生**只失败自己：它的`value`抛出错误，它的watch结束`{ reason: "failed", error }`,
  它的接收器得到一个失败，并派生它失败与相同的错误。 它保持失败（破碎：没有自动
  重试;L4在重新加载时重建它）。 该出版物和所有其他消费者仍在继续。
- 没有`previous`（W14）。 Footgun及其补救措施是文档：为未更改构建新对象的派生
  每个消费者每次冲水的数据成本为O（值）；`mapShared`（第7节）保持不变的元素相同。

## 4. 常量和可写（R23，W4）

- `constant(value)`：一个永远不会改变的`Watchable`;它的watch永远不会得到一个框架，只有`stop`或
  取消。 不需要出版。 用于启动数据。
- `writable(initial, publication)`：一个`NativeWatchable`与`set(value)`;`set`自行发布（一个发布
  每个调用）;相同的值（`===`）不会发布任何内容。 用于仅在运行时已知的注册表贡献。

## 5. watch句柄（W2，W3;Chord的共享实现）

L2不实现监视句柄：它使用Chord的`src/watch.ts`（Durable的语义）中的一个实现,
通过pi变化移动到那里）。 源创建一个句柄每`watch(context)`和饲料它：`advance`每出版物
（在刷新期间，通过引用），`retire`，`end`，`end({ error })`，从上下文的信号取消。

- `watch(context)`一次返回句柄（Promise立即解析本地源；L5引用
  员可能会等待）。 它保存采集时的当前值，并在以后的每次发布时缓冲。
- `start(listener)`安装一个侦听器；帧按顺序传递，每个等待，从不内联；侦听器
  获取没有中止信号的上下文。
-**溢出：**在100个挂起的帧之后，积压折叠：JSON为一个帧`[["r", newest]]`，本机为
  最新价值。
-**Retirement**是一个显式源事件（`source.retire()`，L3用于退休文档）：最后一帧是
  `[["r", null]]`与值`null`，则watch结束`retired`。 从不从`null`值（W2a）推断。
-**结束：**`stopped`，`cancelled`，`retired`，`ended`（源结束），`failed { error }`（源失败，例如
  一个抛出帧），`listener_error { error }`;`stop`丢弃挂起的帧并且从不中止或等待正在运行的调用。
  终止清除源（W3）中的每个引用。
- `NativeWatchHandle<T>`：与侦听器`(value, context)`相同的生命周期。
-**W2b**（例程首先提供获取值）是L8的。

## 6. 水槽（内部，用于L6和L9）

接收器是flush内部的同步消费者，用于watch的异步传递太晚的地方：线
编码器（L6：每个保持一个部分，每个发布每个链接一条消息）和注册表组成（L9）。

```ts
const sink = attach(watchable, { update(value, ops) {...}, fail(error) {...}, end() {...} });  // returns detach()
```

- `update`在刷新期间，与该出版物的操作一起，每个触及源的出版物调用一次
  （一个出版物中的几组一个源作为一个批次到达，按顺序）。 本机来源：`update(value)`。
- 汇算作消费者（派生于源保持连接）。 `detach()`删除它;在
  冲水抛出`invalid/reentrant`。
- 不导出到应用程序;L4-L9从`next/watch`导入它。

## 7. `mapShared`(W14,设计§12)

`mapShared(f)`在数组上返回一个函数，该函数只对它没有看到的元素调用`f`（通过标识）和
对于未更改的音符返回以前的结果，因此在2,000个音符的列表中派生一个变化会生成一个新的
对象和`diffRevisions`发出一个操作。缓存是从源元素到结果的`WeakMap`。

## 每跳成本

| 跳 | 工作 |
| --- | --- |
| 出版物 | per set source:指针交换,o(1)per dependent(标记,通过引用追加ops) |
| 冲水,冲水 | 每个消耗的脏派生：一个计算加一个`diffRevisions`；没有消耗的派生 |
| 一种表架 | 通过引用的值和操作；没有复制，没有差异 |
| 汇更新 | 项目事务处参考 |
| 一个未使用的派生阅读 | 一个计算，如果一个源移动，否则什么都没有 |
| 常数 | 什么都没有 |

**计数器**（遥测，做工作的函数计数它）：`chord.watch.computes`（派生计算）和
`chord.watch.diffs`（`diffRevisions`调用）。 在L2的任何地方都不能散步或复制。

## 脚枪

- 重新生成未更改数据的派生每个消费者每次刷新成本为O（值）（使用`mapShared`;R24：更改一个
  平面数组的项仍然复制数组的插槽）。
- 在适当的地方改变一个值会默默地打破每个消费者（按照惯例是不可变的）。
- 派生中的异步工作在设计上是不可能的;它属于编写内存文档的例程（L8）。

## 测试（每个机制一组，每个案例）

- 出版物：一个出版物中的几个来源作为连续帧到达watch，作为一个批次到达接收器;
  出版物数量增加;在`publish`之外设置抛出。
- Derives：依赖顺序（菱形：A→B，A→C，B+C→d计算D一次，在B和C之后）;相同的结果。
  没有；没有ops的本地源标记；只有在源移动后才会延迟读取重新计算；附加在第一个消费者上,
  在最后一个之后分离（没有订阅；GC）；a链A→B→C，其中B抛出（C失败，A的其他消费者）
  续）；失败的派生保持失败。
- 两个源交替发布与派生在两个：派生看到每个组合正好一次每
  出版。
- 可重入性：`publish`，`watch`，`attach`，`writable.set`，`detach`内部派生和水槽抛出
  允许sink或listener内部的`invalid/reentrant`;`stop`，并且正确地继续传递。
- watch手柄（手柄本身在Chord的共享测试中测试）：通过L2源，watch在150之后启动
  发布；退出；结束并从源失败；在正在运行的调用期间停止；由上下文取消。
- 常量和可写：常量永远不会传递;可写的相同集合不会发布任何内容。
- `mapShared`：不变的元素返回相同的结果；更改的元素被重新计算。
- 汇:每个出版物一批;失败和结束;分离。
- 成本守卫：每跳计算和差异（未使用的派生在发布时不计算任何东西）。
- GC：停止的句柄不持有源；未使用的派生不持有订阅，并与它们的源一起收集;
  `mapShared`缓存随其元素一起下降；溢出后保留的修订是有界的（W1的GC计数）。

## 尺寸

目标：大约500个源线，排除测试。

## 指定时决定(业主,2026-10-22)

-**可监视状态仅为JSON。**文档、派生、引用成员或任何可监视值中没有字节；字节
  只出现在方法参数和结果中（传递的是整体，由L6作为原始字节段进行）和分块中
  转让。 Delta保持JSON-only。 取代w4的"JSON加上字节"的观察对象。
-**`mapShared`现在住在`next/watch/`**;当v2上行时，它进入Delta。
-**C10拒绝：**`constant`（JSON `Watchable`）和`writable`（`NativeWatchable`）保持两个，因为Q14需要
  种区别。
-**每个主机一个发布**（`createPublication()`，由主机创建并传递给每个源，派生和
  可写在上面;应用程序永远不会看到它），从来没有一个模块级单例。
-**没有CBOR：**线保持JSON加上原始字节段（R1，Q4）;只有当L6基准将编码显示为
  瓶颈。
