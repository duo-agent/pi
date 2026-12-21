# 切片2：失败和当地人（规范，供业主批准）

状态：**批准（所有者，2026-10-22）**，经过阿斯特拉和寓言的规范审查。 构建切片2的单一来源，以及`slices.md`中的特征图
（分配给切片2的条目），`design.md`完整读取（最相关的：§3超时，§6生命周期和故障，§7
参考文献，§135，§21开始障碍），决策日志，结转（L4部分）和根`AGENTS.md`
样式部分。 基于slice1（`src/state`，`documents`，`host`，`d8f5e67e6`）和l1构建。

## 这个切片后应用程序可以做什么

```ts
host.serve(Inbox, (_, self) => {
  const settings = self.get(Settings, {});
  const watcher = self.open(
    async (context) => watchDir(settings.dir.value.path, context.abortSignal),   // opened during activation
    async (w, reason) => w.close(),                                               // closed in reverse when the object ends
  );
  return { count: …, rescan: async (ctx) => watcher.value.rescan(ctx) };
});

host.serve(Remote, (_, self) => {
  self.open(async (context) => {
    const config = readConfig();
    if (!config) throw broken(new Error("no remote configured"));   // retrying is pointless: broken
    return connect(config, context.abortSignal);                    // a throw here is transient: retried with backoff
  }, (c) => c.close());
  return { … };
});

const host = createHost({ onError, closeTimeout: 30_000, readyTimeout: 60_000 });
await host.load(facets, ctx);          // resolves once every host-lifetime object is live or failed; failures reported
const inbox = await host.get(Inbox, {}, ctx);   // waits through transient retries up to readyTimeout
await host.close(ctx);                 // closes natives (reason "stop"); rejects with every close error
```

## 1. 当地人（§13）

- 工厂中的`self.open(open, close, options?)`返回句柄（`Native<T>`）。 它的`value`是从可读
  时刻它自己的`open`解决，直到它的`close`开始（所以稍后的开瓶器和排水期间的处理程序可以使用
  它）;在此之前它抛出`not_ready`，之后`released`。
- `open(context)`接收一个上下文，其中止信号在尝试被放弃时触发（对象结束，
  尝试超时）。 `close(value, reason, context)` with`reason: { kind: "end" } | { kind: "stop" } | { kind:
  "reload" }` (`end`: last reference gone or a failed attempt; `stop`: `host.close`; `reload`从切片7使用）;
  关闭上下文的信号在本机的`closeTimeout`上触发，因此缓慢关闭可以停止它自己的工作。 `options.closeTimeout`
  复盖此本机的主机默认值。
-**激活顺序：**工厂;单例文件水合;引用活;当地人打开**一个接一个在
  声明顺序**;成员检查;派生计算;生活。 开瓶器可以阅读文件、参考资料和更早的内容
  本地，而不是派生（它们是在打开后计算的）。
-**关闭：**以相反的顺序。 每次收盘价都等待到它的`closeTimeout`；一个需要更长时间的收盘价报告到
  `onError`作为可能的泄漏和其他继续。 投掷关闭不会阻止其他人：`host.close`收集
  每个关闭错误并拒绝它们（`AggregateError`）;一个在后台结束的对象报告每个
  `onError`。
-**放弃打开：**失败或放弃的尝试关闭本地已经打开（原因`end`）。 一个`open`那
  resolves在其尝试被放弃后立即关闭其值，恰好一次（原因`end`）;一个被放弃的
  尝试永远不会起死回生。 稍后的尝试将重新打开每个本地。
- 刻面不能打开本土派（`FacetSelf`没有`open`）。 R16的两个重启模式（在后台引流,
  通过注册表交换）是主机自述文件中的文档;没有什么可以构建的。

## 2. 失败（§6）

- 每个激活失败成为一个`FailureCause`（L1：`{ kind: "transient" | "broken"; error: ChordError }`,
  `asChordError`包装的外来错误）。 那种来自它失败的地方，从不来自错误:

| 哪里 | 种 |
| --- | --- |
| 工厂抛出；单例的`initial()`失败了它的模式；成员检查（包括。 a native watchable as state,Q14);first derive compute;a dependency cycle(Q5) | 破碎了 |
| 一个`open`抛出 | 瞬态，除非它抛出`broken(error)`（L1） |
| 这次尝试并没有在`readyTimeout`中活下来 | 瞬态：`unavailable`"没有成为生活在......" |
| 依赖失败(R18) | transient:`unavailable`"A:dependency b failed"，以B的错误作为其`cause` |

  一个键控文档的第一个`initial()`在后面的事务中运行；该事务失败，而不是
  对象。
-**每个尝试都以主机的`readyTimeout`为界**：当它通过时，尝试被放弃（openers'
  上下文中止，打开（关闭`end`，一个晚开一次关闭）并暂时失败。 悬挂式`open`罐
  因此，永远不要阻挡物体或启动障碍。
-**失败对象保留的内容：**只有R18失败保留对象的引用（因此依赖项的恢复可以
  重试）;每个其他失败一次释放它们（一个周期，一个工厂，一个开放，一个派生）。 失败的对象停留
  当任何东西引用它时（主机生存期对象总是）;它以它的最后一个引用结束。
-**重试。**每个对象一次尝试一次；在尝试期间到达的触发器将被忽略。 暂态：重试
  每个身份**的退避，1s加倍到60s。退避住在主机地图`identity → { delay, timer }`中
  不持有对象（窗口是它的计时器）；它在成功、失败或窗口有
  传递时没有对象可以重试，并由`host.close`清除；当它的对象保持失败时，条目保持
  延迟下一倍。 A进入
  window在第一次尝试之前一直等到`until`；没有引用的失败对象不会重试
  （主机生存期对象始终是）。 Broken：没有自动重试，也没有条目;结束后的新对象尝试
  有一次。 在这个切片中，一个损坏的主机生存期对象保持失败，直到重新创建主机（重新加载、切片7和
  `retryOn`，切片8，添加触发器）。
-**依赖关系恢复（R18）：**当一个失败的依赖关系生效时，它的R18依赖关系会立即重试（它们的
  退避计时器取消）。 每次重试时，新尝试都会将其`self.get`引用**绑定在前一个引用之前
  尝试被释放，所以只有这个对象持有的依赖永远不会在尝试之间结束。
-**报告：**每个失败的尝试都报告给`onError`（带有对象的名称和原因）；等待它
  另外被拒绝（第3节）。
-**启动障碍（§21）：**`load`解决时，每个主机生存期对象的**第一次**尝试有一个结果（活
  或失败）；稍后重试从不持有`load`。 抛出facet设置或facet文档的`initial()`失败
  架构仍然拒绝`load`（代码错误）。

## 3. 获取失败的对象（§7）

- `host.get(Type, params, context, { readyTimeout? })`解析与实时参考。 每个吸气剂都有自己的截止日期
  （`readyTimeout`，主机默认值，每个get可复盖）整个等待，包括对`load`的等待；它是独立的
  从企图自己的束缚。 一个破碎的原因立即拒绝吸气剂与它的错误;一个短暂的保持它
  等待重试，直到对象处于活动状态或其截止日期过去，然后拒绝最后一个原因的错误
  （或`unavailable`，如果还没有尝试失败）。 截止日期已过或上下文已取消的getter
  拒绝并只释放它自己的引用；它永远不会取消对其他getter的尝试。

## 4. 以当地人结尾（§3，§6）

- 当一个对象结束时：它的事务一次被密封（`self.tx`抛出`released`）；它正在运行的调用的调用者
  一次被拒绝`released`，处理程序的上下文中止（切片1）；Chord保持每个正在运行的**处理程序的**
  自己的承诺，并等待那些定居（排水），以`closeTimeout`为界;然后它关闭了它的当地人
  反向顺序（在`closeTimeout`之后仍在运行的处理程序看到其本机关闭;这是报告的）;它的文档
  保持可读性，直到它的关闭完成，然后被删除;然后剩下的就像在切片1中一样。
- 只有在前一个实例的结束完成后，才会开始对同一身份的新尝试或新对象;
  到达的同时等待。
- `host.close(context)`：标记一次结束的每个对象（主机上的每个调用都失败`released`，每个`self.tx`
  抛出），中止挂起的打开（它们的后期值被关闭），连接已经在后台运行的结束，然后
  以相反的实时顺序（依赖项之前的依赖项）逐对象排出和关闭对象，原因是`stop`;
  解决时，所有完成，或拒绝与收集的关闭错误。

## 5. 超时(§3,切C13)

具有每个事物复盖的主机选项：`closeTimeout`（默认30s;每个本机），`readyTimeout`（默认60s;每个
get;也限制了每次尝试）。 调用漏极使用`closeTimeout`（没有单独的设置；设计的每种类型漏极
复盖未构建）。 停车截止日期（第3片）、例行移交和`finish`重试（第5片）和推出安装
（切片7）来与他们的切片。

## 每跳成本

提交和派生是不变的。 一个调用为其处理程序的promise添加一个set条目（drain需要它）。
激活添加一个等待打开每本机和一个尝试计时器;失败添加一个退避条目;结束添加
排水和关闭。

## 这片带走的结转

来自`carry-over.md`(L4)：用于打开的`broken()`/`openFailure()`；本机监视状态失败`broken`
命名成员;结束的排水;削减C5，C6，C7，C13在这里决定。

## 测试

- 本地:打开顺序和访问早期的句柄;`not_ready`前活;关闭反向与原因`end`和
  `stop`;在`closeTimeout`和其他仍然关闭之后报告的缓慢关闭;投掷关闭由
  `host.close`（AggregateError）并报告给`onError`进行后台结束;部分失败的尝试会关闭它
  打开；当对象在打开时结束时，打开器的上下文中止；面没有`open`。
- 失败：表的每一行都给出了正确的类型;原因的错误是ChordError;瞬态重试如下
  退避（假定时器）并在成功时重置；并发共享一次尝试；不重试中断的失败;
  失败的对象以其最后一个引用结束，其退避条目过期；在失败等待后立即获取
  计划的重试。
- R18：一个失败的依赖项的依赖项失败瞬态与依赖项的原因，保持引用和是
  当依赖项生效时立即重试；释放依赖项会释放依赖项。
- 启动屏障：负载解析与失败的主机生存期对象，报告给`onError`，对象上线
  在稍后的重试中;投掷方面设置仍然拒绝加载。
- 获取：一次破碎拒绝；短暂等待并在重试时成功；短暂过去`readyTimeout`拒绝
  cause;per-get `readyTimeout`;一个被取消的调用者只释放它自己的引用。
- Ending：drain在本机之前等待正在运行的处理程序（它自己的承诺，而不是被拒绝的调用者）
  关闭，以`closeTimeout`为界；关闭期间可读的文档；一次密封的事务。
- 比赛：在尝试被放弃后，一个开放的解决方案被关闭一次；一个到达前一个实例
  关闭等待并获得新的尝试；同时重试触发器给出一个尝试；两个不同的getter
  截止日期；仅由重试依赖项持有的依赖项在尝试之间不会结束；`host.close`在
  挂起打开，在后台结束期间，并以依赖顺序与多个对象；一个周期释放其
  参考资料。
- GC：失败的对象（文档，依赖关系，本地，回调）在其最后一次引用后被收集，而其
  退避条目仍然存在；条目自行过期。
- 例子：`06-natives.ts`，`07-failures.ts`（编号从切片1继续）。

## 与业主决定(2026-10-22)

- `ref.state`，`ref.retry()`和`host.hold`移动到切片3（在此之前没有应用程序持有的引用可以失败）。
- `host.get`在一个失败的对象和开始障碍，如第2和第3节；C13如第5节；C5：在
  切面；开窗器取一个`Context`；`close`得到一个在`closeTimeout`中止的上下文。
- C7：`linger`内置于slice3中，带有链接。 插件错误的形状在切片3中决定，其中错误首先交叉
  个链接。

## 尺寸

大约700个源极线（两个评论者：尝试状态，退避映射，漏极和计时器）。
