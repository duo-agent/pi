# 切片5：例程和作业（规范）

状态：**审查，准备建立**（2026-10-24；阿斯特拉，寓言，Opus，Sol折叠）。 指导规则（所有者）：简单，快速，正确。 建筑的单一来源
切片5与`design.md`§14（例程）和§15（作业）一起，与`design.md`的其余部分一起完整读取，
`slices.md`中的特征图（分配给切片5的条目）及其切片5的"结转"，决策日志条目
"例程为切片5"，"例程和作业开放点"（与"作业保持接受"和"作业崩溃处理"），D4，R11,
Q9，S8，W2b，P2和根`AGENTS.md`部分"Chord v2代码样式"。 建立在切片4b（`1c88b45d7`）。

切片5构建例程完全和作业**在内存**。 作业的持久性是第6片（它需要商店）；
两者的重新加载规则（切换，使用中的`accepts`，`blocked { version }`，本机重新启动）都是slice7（它们需要
重装)。 它们的Api在这里声明，以便以后的切片添加行为，而不是形状。

## 这个切片后应用程序可以做什么

```ts
// routines
host.serve(ForwardStore, (_, self) => {
  const forwards = self.state(Forwards);
  const catalog = self.get(Catalog, {});
  self.on(catalog.sessions, async (sessions, ops, ctx) => {
    for (const f of forwards.value.list) if (sessions[f.session]?.archived) await closeForward(f.id, ctx);
  });
  self.onLive(async (ctx) => {
    for (;;) { await sleep(HOUR, ctx); await dropExpired(ctx); }
  });
  return { … };
});

// jobs
const ShellJob = defineJob("chat.shell", {
  version: 1,
  args: obj({ command: str(), author: Author }),
  result: obj({ exit: int(), output: str() }),
  state: ShellState,
  concurrency: 1,
});
const shell = self.job(ShellJob, { run, finish });
await shell.start({ command: "npm test", author }, ctx, { key: requestId });
```

## 1. 例程（§14）

- `self.on(source, fn)`和`self.onLive(fn)`，仅在工厂运行时声明（作为`state`，`derive`，`get`,
  `open`），在两种类型的对象和方面（设计§16：一个方面保存文档，引用，例程和
  贡献）。
- `on` over A JSON `Watchable` calls `fn(value, ops, ctx)`;over a `NativeWatchable`(a registry value,`ref.state`)
  `fn(value, ctx)`。 按源的类型重载。 在运行时，源在声明时被解析为
  `resolveWatchable`（Chord自己的源，常量，引用成员）;其他任何`NativeWatchable`
  （它的`watch`产生一个`NativeWatch`）后面是原生的。 没有单独的kind标签。
- 开始：在对象上线后，在同一回合（所有者）;在该回合中承认的方法调用可能会运行
  在第一次`on`调用之前。 停止：当对象结束时，他们的`ctx`被中止与对象的结束错误；
  drain（§6）等待例程调用，如方法调用，以`closeTimeout`为界。
- `on`是在共享的`Watch`上实现的，侦听器**从不抛出**（抛出的侦听器将结束
  watch）：它运行处理程序，捕获其错误，报告它（`routine_failed`）并安排自己的重试。 电话
  永远不要重叠；在调用过程中更改折叠到下一个（watch的挂起队列：最新值，折叠操作）；
  正在运行的呼叫永远不会因更改而中止。
  - 第一次调用获取当前值与`[["r", value]]`（W2b）。
  - 在一个抛出的呼叫之后，下一个呼叫（退避后的重试，1秒加倍到60秒，或者在
    退避，这一次调用）再次得到`[["r", value]]`，永远不会只有变化，因为：一个处理程序，适用
    ops增量否则会漂移。 成功的呼叫将重置退避。
  - 源结束（`ended`，`retired`：文档退役，引用发布）结束例程没有
    报告;源失败（`failed`：派生的计算结果，提供者成员失败）以一个结束
    `routine_failed`报告。 （在提供程序重新加载后恢复的失败的提供程序成员：slice7结转。)
- `onLive`：当对象处于活动状态时调用一次。 返回结束它（直到下一次重新加载或激活，切片7）;
  抛出报告并在相同的退避后重新启动它（当运行持续至少一分钟时重置）;中止
  （对象结束）没有错误，也没有报告。
- 每个调用的`ctx`：对象的主体（远程）或主机的（本地），主机的化身，遥测和
  `ctx.get`引用在调用结算时发布(`CallContext`)。
- 不计入`host.activity`。
- 助手，导出为应用程序：`sleep(ms, ctx)`（当`ctx`被中止时，以中止原因拒绝；清除其计时器
  和侦听器；超过定时器限制2^31-1毫秒的延迟被链接）和`untilAborted(ctx)`（当`ctx`时解析
  被中止）。 便携式（仅限定时器和`AbortSignal`）。
- `HostError`获得`routine_failed { object, routine, error }`，`routine`是种类和声明位置
  (`"on #2"`，`"onLive #1"`)。
- 每个对象的重新加载切换是切片7（结转）;在这个切片中，例程只从对象和
  止其端。

## 2. 乔布斯（§15），在内存中

### 声明

- `defineJob(name, { version, args, result, state?, concurrency?, accepts?, persist? })`：`args`关闭（类似方法
  参数：在`start`用编译的验证器（`invalid/args`）检查；`result`未验证（提供者的）;
  `state`一个单例文档定义;`concurrency`一个正整数;`accepts`在声明时检查（形状,
  仅限旧版本）并在slice7中使用。 `persist`现在有它的最终形状，'persist:{resume:"rerun|`persist: { resume: "rerun" |
  "abandon" }` (resume required, Durable's wording), and is refused in this slice (`not supported before slice 6`之前支持）
  而不是默默地留在记忆中。
- 对象工厂中的`self.job(Job, { run, finish? })`：每个对象的每个作业名称一次;返回`JobHandle`。
- 每个运行状态文档是Chord的：每个作业的内部键控句柄（以作业命名，按运行id键控）,
  与作者自己的`self.state`句柄分开，因此作者也可以对文档使用相同的定义
  他们自己没有"宣布两次"。

### 运行记录和`running`

- 作业将其记录保存在所有者上（按运行id映射，带有键索引）;记录和状态文档更改
  只有在业主线上的内部交易。 `Transaction`上的两个钩子：分阶段记录更改（创建、结果）,
  删除、阻止、删除）与文档一起在提交步骤中采用，以及提交后的操作（启动
  `run`，结算服务员）。
- `running`是自己的`Source`（不是`Derive`：键控文档不发布任何内容），标记为在提交中更改
  步骤每当记录或运行状态文档发生更改时，在该批次中交付新列表。 参赛作品:
  `{ id, version, key?, args, state, phase: "running" | "finishing" } | { id, version, phase: "blocked", reason }`。
  条目是一个新对象，恰好在其记录或其状态文档的值更改时（按记录每次运行缓存
  和状态值标识，从不单独通过记录）;列表在更改时复制（O（未解决的运行））。

### 开始

- `start(args, ctx, { key? })`：所有者行上的一个事务;在提交后用`Run`解析。
  `self.tx`内部的`tx.start(job, args, { key? })`加入事务的其他写入并返回一个`Run`句柄
  一次（句柄，而不是草稿中的数据）;它的`outcome(ctx)`等待运行，并拒绝`released`，如果
  事务被丢弃。 所以调用者永远不会错过一个短暂的运行：句柄存在之前运行可以解决。
  `job.outcome(id, ctx)`仅按id等待未结算运行（已结算或未知运行的id拒绝`gone`;
  有记载的）。
- 交易内的订单：检查args;按密钥进行dedupe（使用密钥进行未解决的运行，包括之前启动的运行
  在同一个事务中，返回其`Run`;args不进行比较：一个键名（运行）;并发：运行
  加上完成运行加上在同一事务中较早开始的运行，**不包括其`finish`的运行
  事务是**（所以`finish`可以在`concurrency: 1`链相同的作业）;在极限`unavailable/busy`;然后
  记录和状态文档（`initial()`，每个定义检查一次，R8/D3）。
- `run`在提交之后，在批处理之外，在`self.tx`解决之后（提交之后的操作）开始。 安`abort`
  在提交和开始之间预先标记了运行的信号，因此`run`开始中止。
- 一个`start`只到达一个活动对象（方法和例程只在那时运行）。 新错误原因`unavailable/busy`（
  误表；`PROTOCOL_VERSION`保持1)。 运行id：uuidv7。

### 跑

- `run(args, ctx)`在事务之外运行。 `JobCtx`=`Ctx`加上`jobId`和`state: { value; change(fn) }`（仅
  当作业具有`state`;键入so）。
- `ctx.state.change(fn)`需要**没有上下文**：它是所有者行上的事务，仅包含运行的
  文档，在所有者的上下文中没有运行的中止信号，所以在`run`停止后所做的更改
  中止仍然提交。 当运行的调用是活的（直到`run`解决）时，它被接受，然后被拒绝
  使用`released`（一个调用围栏：它检查运行的调用，而不仅仅是所有者的活力）；它永远不会
  重新创建已停用的文档。 在结果记录之前`run`结算提交之前承认的更改（行
  令），所以`outcome.state`包括它们。
- `run`的中止信号在`abort(id)`、对象端和`host.close`上触发。 在它之后的奔跑
  信号触发结束`failed { aborted, reason: "abort" }`（不是`threw`）;中止后返回的运行保持其
  结果。
- `run`投掷（不中止）：`failed { threw, error }`和一个`HostError` `job_failed { object, job, id, error }`。

### 完成

- 当`run`结算：结果记录在运行（`phase: "finishing"`），`finish(outcome, tx)`运行在
  一个事务;同一个提交删除记录和密钥并退出状态文档。 没有`finish`,
  提交只会清理。
- `finish`投掷：没有任何变化；用退避重试（1秒加倍到60秒），每个失败报告
  (`job_finish_failed { object, job, id, error }`);连续五次失败后运行变为
  `blocked { reason: "finish_failed" }`：结果，状态和密钥保存，不计算并发，重试
  下次重新加载（切片7）;稍后的`start`及其密钥返回阻塞的运行（dedupe）。
- `Run.outcome(ctx)`在`finish`提交（也没有`finish`）时解析结果;阻塞的运行
  waiters keep waiting（他们自己的`ctx`结束等待）;一个丢弃的运行的waiters reject `aborted`;对象的结束
  拒绝他们与它的错误。

### Abort,keep-alive,对象结束

- `abort(id)`：触发正在运行的运行信号;删除阻塞的运行（所有者：没有`finish`;记录，密钥和状态
  document go in one transaction;reported `job_dropped { object, job, id }`;waiters reject `aborted`);ignore for
  完成运行和未知id。
- 保持活动状态：运行和完成运行是对象上的**计数**，而不是`Holder`s（它们不是引用，所以
  它们从未出现在`host.references`中）。 当计数高于零时，最后一个引用仍然存在的对象;
  当计数达到零时，没有持有者，它结束在其最后一个版本（在其类型的`linger`之后）。 阻塞的运行
  不计数：在这一端，它们被丢弃，每个都有一个`job_dropped`报告。 `host.activity.jobs`计数运行
  加上整理运行。
- 对象结束（撤销R11，`host.close`，最后一个版本）：runs'signals fire;drain等待`run`
  像调用一样的调用（以`closeTimeout`为界）；没有`finish`；结果、状态和服务员以
  对象（服务员拒绝对象的结束错误）。

## 讯息

无：作业和例程是主机本地的；`running`是普通状态。

## 种族

1. 两个具有相同键的`start`s在一个回合中：行序列化它们;第二个看到第一个的记录和
   返回其运行。
2. 运行结束时处于并发限制的`start`：完成计数；`busy`。
3. 然后丢弃的事务中的`tx.start`：没有记录，没有运行;它返回的`Run`句柄拒绝
   `released`来自`outcome(ctx)`。
4. `ctx.state.change`在`run`返回之后，但在`finish`提交之前：拒绝（`released`）；结果的状态是
   在`run`的状态解决。 当`run`仍在停止时，在`abort`之后所做的更改：提交（没有运行中止
   上的信号）。
5. `ctx.state.change` in flight(waiting for the line)当`run` settles:it was admitted while live,so it commit
   在完成交易（行顺序）之前;结果的状态包括它。
6. `abort`而`finish`运行：忽略。
7. 对象在`finish`等待行时结束：结束事务被拒绝（`released`）;没有任何东西是
   报告为完成失败（它是对象的结束）。
8. `finish`抛出五次：阻塞；一个新的`start`具有相同的密钥返回阻塞的运行；一个不同的密钥
   开始一个新的运行（阻塞的运行不计算并发）。
9. `on`的源在抛出后的退避过程中发生变化：调用使用最新的值立即发生。
10. 例程调用在对象结束时抛出：结束获胜；没有重新启动，没有中止报告。
11. 具有巨大延迟和中止的`sleep`：链式计时器被清除。
12. 作业的`run`在同一作业上调用`start`（递归）：allowed;a new run（它是不同的键或none）。
13. `finish`在`concurrency: 1`链相同的作业：整理运行被排除在它自己的事务检查之外。
14. 在一个事务中具有相同密钥的两个`tx.start`：第二个返回第一个的`Run`。
15. 从`tx.start`开始的短期运行在调用者等待`outcome`之前解决：句柄无论如何都会解决。
16. `abort`在start的commit和`run`的start之间：`run`以其信号aborted开始。
17. 最后一次运行在一个没有持有者的对象上：该对象在其`linger`之后结束；一个阻塞的运行被删除。

## 成本

| 工作 | 成本 |
| --- | --- |
| `on`每次更改 | 共享watch的框架；在繁忙的呼叫下折叠 |
| `start` | 一个事务：一个args检查（编译），一个记录和一个文档 |
| `state.change` | 所有者行上的一个内存中事务（准备，采用，刷新） |
| `running`每次更改 | 一个条目被替换;数组复制（O（未解决的运行）） |
| `finish` | 一个事务（完成的写入加清理） |

## 结转

From `slices.md`"Slice5":例程错误报告给`onError`用自己的种类;W2b(`on`获取获取
值优先）;C3和C4（决定）;作业和撤销（R11）和`host.activity.jobs`。

## 结转左(到`slices.md`在相同的变化)

- 切片6：`persist: { resume }`构建（所有者商店中的记录和状态文档;仅在`local`中持久化
  具有空参数的对象，P3，在声明时强制执行）；结果和中止请求持续存在（记录的结果
  仅恢复`finish`）;重新启动限制（五次崩溃中断，持续，清洁关闭不计算在内;是否
  状态更改重置计数;什么干净关闭记录）;状态文档的延迟持久性（之前刷新
  结果被记录）；`finish`失败计数持续存在；作业指纹与来自
  开始;运行的开始跟踪载体存储(§29).
- 切片7：在重新加载时每个对象的常规切换（以`closeTimeout`为界，调用不等待它）;作业
  使用中的`accepts`（args和结果映射每运行一次；`blocked { version }`没有适配器或
  较新的版本）；当一个较旧的运行的状态文档可能会迁移，而它的旧代码仍然写它，而一个较旧的运行
  保持其旧句柄有效，直到它解决;本机重新启动中止正在运行的运行（`aborted`，原因`reload`）
  并且`finish`在新代码上运行;一个`finish`在飞行中跨越重新加载;运行记录和状态文档属于
  跨尝试的对象（文档属于今天的尝试）；阻塞的运行在重新加载时重试；作业声明
  在运行过程中删除；在args、结果和状态上的作业指纹（没有版本碰撞的模式更改）；
  `on`例程，其源失败并在提供程序重新加载后恢复。
- 切片9：常规调用和作业运行的跨度。

## 测试

以上每个规则和种族，每个机制一个`describe`:

- `on`：第一次用`[["r", value]]`调用；折叠；没有重叠；一个抛出报告，之后用`[["r", value]]`重试
  退避，一次退避呼叫期间的更改，成功重置它;watch在投掷中幸存下来
  处理程序；源`ended`/`retired`（无报告）和`failed`（一个报告）；本机源（`ref.state`）；在一个方面。
- `onLive`：返回；抛出和退避，长时间运行后复位；中止无报告。
- 助手:`sleep`中止,链接以上2^31-1毫秒(假定时器),没有计时器左;`untilAborted`.
- 例程与排水和`host.close`;在方法调用旁边的第一回合中承认的例程调用。
- 作业，开始：args检查;dedupe（跨事务和一个事务中的两次;不同的args，相同的密钥）;
  并发性和`busy`（运行加整理；早期在同一事务中启动；从
  `finish` at `concurrency: 1`);`tx.start`原子与其他写入;一个丢弃的`tx.start`的句柄拒绝;
  短期解析的句柄；`outcome(id)`用于未结算、已结算和未知的id；`run`在
  在批处理之外提交；在`run`启动之前中止。
- 作业，运行：有和没有状态;`state.change`围栏（定居后拒绝;在定居前承诺的飞行中
  结果；在停止提交后中止；从不重新创建已退休的文档）；在中止后抛出
  `aborted`;投掷是`threw`与`job_failed`;中止后的结果保持。
- 作业、完成：结果类型；完成提交中的记录、关键和状态文档；用退避重试,
  `job_finish_failed`，`blocked`后五;dedupe返回阻塞的运行;abort将其丢弃（`job_dropped`，waiters
  `aborted`)。
- `running`：每个阶段的条目；没有args或状态的阻塞条目；在仅状态更改中替换的条目；没有
  其他运行的步行；每个主要视图（示例19）。
- 保持活动：一个没有持有者的对象在运行时停留，在最后一个（用`linger`）之后结束，下降
  阻塞运行;`host.activity.jobs`;不在`host.references`中运行。
- 对象结束:撤销和`host.close`中期运行(信号,漏,没有`finish`,服务员拒绝).
- 成本守卫：每个定义编译一次args;`running`只触及更改的运行。
- GC：一个结束的对象释放运行，文档和服务器;例程释放他们的watch;`sleep`不留下计时器;
  下降和完成运行什么都不留下。

示例：`18-routines.ts`（具有重试的`on`，具有`sleep`的`onLive`），`19-jobs.ts`（具有节流的shell作业
状态文档，在`finally`中刷新，等待或捕获的更改，`OutputBuffer`及其所需的边界,
per-principal views,abort and a chained job)。

## 尺寸

约900-1,200个源极线。

## 决定草案(业主,2026-10-24)

1. 例程在对象上线后立即开始，在同一回合中;在该回合中承认的方法调用可能会运行
   在第一次`on`调用之前。
2. `abort(id)`在一个阻塞的运行下降它：没有`finish`，它的记录，密钥和状态文档去，报告
   （`job_dropped { object, job, id }`），服务员用`aborted`拒绝。
3. `running`携带每次运行的`args`;视图过滤器（无选择加入）。

从规范评论中折叠（`/tmp/s5-review-{astra,fable,opus,sol}.md`）：方面例程（设计§16）;`on`
在一个永不抛出的监听器上，它有自己的退避和一个完整的值，在失败后；没有类型标签（分辨率）
at declaration）;内部每个作业状态句柄;具有事务钩子和`running`作为自己源的记录;
`tx.start`返回一个`Run`句柄；在一个事务中进行dedupe和并发，并且不包括完成运行;
`run`在批处理外部提交后启动，早期中止预先标记它；`state.change`没有上下文;
abort后的throw是`aborted`;`job_failed`;运行计数，不保持，最后一个结算时结束的对象;
`persist`的最终形状。
