# 切片3b：幸存的滴剂（规格，供业主批准）

状态：**批准（所有者，2026-10-22）**，经过阿斯特拉和寓言的规范审查。 指导规则（所有者）：简单，快速,
正确。 构建3b的单一来源，以及`slices.md`中的特征图（分配给3b的条目）,
`design.md`阅读全文（最相关：§3链接，恢复和超时，§4，§6，§7参考文献, §8, §19, §22), 该
决策日志，结转（L4，L5，L6）和根`AGENTS.md`样式部分。 基于L1和切片1、2和3a构建
(`76b32ed2d`)。

## 这个切片后应用程序可以做什么

```ts
const notes = host.hold(Notes, { session: "S1" }, ctx);        // a reference at once, not awaited
notes.state.value;                                              // { kind: "loading" }
const w = await notes.state.watch(ctx);                         // the current state, then every change
w.start(async (state) => render(state));                        // loading → live → loading (link dropped) → live …

await notes.add({ text: "milk" }, ctx);                         // parks while loading, sent once live
if (notes.state.value.kind === "failed") notes.retry();         // a Retry button

client.connect(newLink, { principal: { kind: "server" } }, ctx);  // after a drop: every reference re-holds

host.serve(Notes, factory, { linger: 5 * 60_000 });             // a just-released object stays warm for 5 minutes
```

## 1. 参考状态（§7）

- 每个引用都有`ref.state`，一个`NativeWatchable<RefState>`（进程中：它保存错误;开放点1）:

  ```ts
  type RefState =
    | { kind: "loading" }
    | { kind: "live" }
    | { kind: "failed"; cause: FailureCause; retryAt: number | undefined }   // undefined: broken, no automatic retry
    | { kind: "released" };
  ```

  `ref.state.watch(ctx)`提供当前状态，然后每次更改。 在释放状态变为`released`和
  手表结束`ended`（结束是通知;本机手表在结束时丢弃未交付的帧）。
-**双方都有一个规则：**引用是`loading`，而它的对象正在激活或重试，而它等待
  `load`或父链接，当其链接关闭时；`failed`当其对象失败且没有尝试运行时；`live`
  绑定时；`released`一次释放。 `variant`在第一次绑定之前是`undefined`，并保留最后一个绑定
  变体，而`loading`或`failed`。

| 国家 | 电话 | 成员国 |
| --- | --- | --- |
| `loading` | 公园(第三节) | 可读：最后一个值；在第一次绑定之前，读取抛出`not_ready`，`watch`等待第一个值 |
| `live` | 跑 | 可读性 |
| `failed` | 立即拒绝与原因的错误 | 读取抛出原因的错误；现有的手表保持打开状态 |
| `released` | 扔`released` | 读取throw `released`;手表结束`ended` |

- 成员手表生存`loading`和`failed`（参考状态）：他们得到下一帧时，参考是活的
  又来了。 只有当引用被释放，成员本身失败（W1，`failed`），或者成员不在
  新结合的变体（`ended`)。
-**重试**（打开点2）：`ref.retry()`现在请求对象尝试，跳过退避窗口并更新
  破碎对象的准备就绪（结转L5）；一次运行一个尝试，因此在一个尝试期间的重试被忽略。 本地：
  对象的`attempt()`。 远程：一个新的消息`retry { hold }`;提供程序对持有的对象执行相同的操作，对于所有
  它的持有者。 在`live`和`released`引用上，`retry()`什么也不做；如果没有打开的父链接，下一个
  `connect`无论如何重新持有。
-**尝试通知**（打开点2）：当失败的对象开始新的尝试（退避，重试或依赖项正在进行
  live），它的持有得到`loading { hold }`，所以远程引用移动`failed → loading`和公园调用完全像本地
  一个。 `failed { hold, cause, retryIn? }`携带提供者窗口的剩余延迟（`until - now`，从a
  新的`until`在slice2的退避条目，结转L4）作为`retryAt`的建议;尝试本身由
  `loading`。

## 2. 获取：`hold`和`get`（§7）

| 情况 | `host.hold(Type, params, ctx, options?)` | `host.get(…)` |
| --- | --- | --- |
| 无效的params，此处未提供的本地类型，同一主机远程类型没有主体 | 一次抛出（在`load`之前：`failed`在`load`解决后被打破，因为类型只有在那时才知道） | 立即拒绝 |
| 在`load`解决之前，或者还没有父链接（远程） | `loading` | 等待 |
| 对象激活 | `loading` | 等待 |
| 瞬态故障 | `failed`（带有`retryAt`），然后在下一次尝试时`loading` | 等待;在其截止日期，它释放引用并拒绝最后一个原因 |
| 一个破碎的失败 | `failed` | 释放引用并立即拒绝原因 |
| 链接在第一次绑定之前下降 | `loading`，在下一个`connect`上重新举行 | 在一个期限内等待 |
| 生活 | `live` | 解决方案 |
| 调用方的上下文中止 | （对`hold`没有影响） | 释放引用并拒绝 |

一个`hold`跟随它的对象直到释放并且从不拒绝。 一个`get`有一个截止日期（`readyTimeout`，每个get）
它被调用的那一刻，跨越重新连接。

## 3. 停车（§3，§7）

- 在`loading`引用上进行的调用排队有自己的截止日期，从调用的那一刻开始计算（a
  重新连接永远不会更新它）。 当引用转为`live`时，排队的调用将按发出的顺序**发送**,
  在任何以后的呼叫之前（一个新的呼叫不能超过排队的呼叫）；它们的完成可以以任何顺序到达。 当
  参考去`failed`他们拒绝与原因;在其截止日期调用拒绝`unavailable/park_timeout`;
  呼叫者的取消一次拒绝它;释放拒绝他们`released`。
- 一个排队的调用是根据它发送的绑定来解决的：在重新连接绑定了另一个变体后，一个方法
  新变体缺少`invalid/member`;索引取自新绑定。
- 呼叫已经**发送**当链接下降失败`unavailable`（永不发怒，§7）。
-**公园截止日期为`readyTimeout`**（业主，2026-10-22；C13的两个主机超时停留）：排队的电话最多等待
  引用的`readyTimeout`（主机默认值为60s，每个`get`/`hold`复盖），然后拒绝`unavailable/park_timeout`。

## 4. 链路断开和重新保持（§3恢复，§4，§22）

-**跨链接的远程对象的一个所有者：**主机保持其远程引用（其对象）独立于任何
  一个链接；每个`connect`创建一个带有新id计数器（id是链接本地的）的链接，并重新保存每个未发布的
  远程引用；一个关闭的链接的表被删除，一个旧的链接（一个迟到的回调）没有触及
  新的。
-**在一个下降：**每个非发布的远程引用去`loading`（也是一个`failed`一个），发送调用失败
  `unavailable`，新呼叫队列。 一旦上一个父链接关闭，`host.connect(link, …)`可能会被再次调用
  （开放点6）;当一个是开放的，它抛出。
-**重新持有：**一个新的`hold`（新id）；在它的`bound`上，在这个主机的一批**中，在任何排队的调用之前
  已发送：绑定变体的每个成员获取一个帧`[["r", value]]`和一个新的增量的快照值
  解码器（开放点4）；不在绑定变体端的成员（`ended`，派生失败）；新成员得到他们的
  第一个值；在`bound`失败（W1）中列出的失败成员；`variant`被更新。 一个不同的变体是正常的结果
  更改授权(设计§4:重新连接、重新认证、重新持有). 然后发送排队的呼叫。
-**提供者端**不变：一个封闭的链接释放它的持有（具有params的对象以它们的最后一个结束）
  参考，除非他们徘徊，第5节）;重新连接的孩子是一个新的`accept`与新的持有。
-**引用主机的对象hold**（远程类型的`self.get`）以同样的方式去`loading`;a**live**依赖
  保持活动状态（R18：离开`live`的依赖项不会改变它）及其通过它们的调用队列。 激活****
  dependent一直在等待依赖关系;它自己的`readyTimeout`限制它（切片2），R18在`bound`上重试它。
- 谁重新连接是应用程序（其链接适配器再次调用`connect`）;Chord只重新持有。

## 5. `linger`(§3, §6, §19, D8，C7）

`host.serve(Type, factory, { linger })`（毫秒，默认为0）：一个带有最后引用的params的**活**对象
为`linger`发布，保持它自己的依赖关系；一个`get`，`hold`或到达`hold`的消息
那个时间重用它;否则就结束了。 当其最后一个引用转到时正在等待，激活或失败的对象
一次结束（切片2）。 一个失败的成员国不是一个失败的对象，也不会结束一个挥之不去的对象。 `host.close`
立即结束挥之不去的对象。 主机生存期对象（`local`，空参数）永远不会以引用结束；远程类型
空的params像其他任何人一样徘徊。

## 比赛(在调整前列出)

1. 当链接下降时发送的呼叫：失败`unavailable`，永远不要发邮件。
2. 在`loading`时发出的呼叫：在截止日期排队；按顺序发送一次；`park_timeout`；取消;
   释放。
3. 在`loading`（无链接）时发布的引用：没有发送任何东西；没有重新持有；排队的调用拒绝`released`。
4. `connect`而上一个父链接还没有结束关闭：throws。
5. 在重新保持握手期间或在其`bound`之前下降：保持`loading`;下一个`connect`再次重新保持。
6. 重新持有发现对象失败：`failed`与`retryIn`;提供者的下一次尝试发送`loading`，然后
   `bound`时活.
7. 重新连接创建一个新的对象（旧的对象没有停留）：新的快照；旧的内存文档是
   不见了（记录）。
8. 在`linger`中获取或到达`hold`与langer计时器：重用取消计时器；持有者计数
   决定，所以一个到期永远不会结束一个对象，有一个持有人再次;没有宽限期。
9. 没有引用的失败对象立即结束，永远不会徘徊;激活期间的最后一个版本将结束它。
10. 带有排队调用和加载引用的`host.close`：排队调用拒绝`released`，引用去`released`。
11. `ref.retry()`在尝试或挂起的重新持有期间：忽略。
12. 共享远程重试：两个消费者持有一个失败的对象;一个重试;都得到`loading`，然后`bound`或
    `failed`。
13. 另一个消费者持有的破碎物体：`retry`为每个人更新它。
14. 重新连接绑定另一个变体（一个改变的授予）：复制在一个批次中重建；消失的成员的手表结束;
    根据新变体检查排队调用。
15. 采用快照或发送排队调用时的发布或调用截止日期：引用的
    状态在每个步骤中决定;没有任何东西被发送给发布的引用。
16. 在第一次绑定之前的成员`watch`：waits;拒绝`failed`（原因）或释放。
17. 当前一个实例（由下降释放，没有停留）仍然下降时，重新保持到达：等待它
    结束（切片2），然后是一个新的对象。
18. 一个激活的依赖项，其远程依赖项的链接下降：它在下降时暂时失败（依赖项的
    pending output(`unavailable`);r18再次绑定依赖时重试。
19. 下降，而`failed`：`loading`，重新举行了下一个`connect`。

## 每跳成本

实时引用（调用，提交，帧为3a）没有任何变化。 一个下降成本一个`hold`和一个快照
重新连接时的引用；排队的调用保存其参数直到发送；`ref.state`在第一次访问时懒地创建。

## 基准

扩展`test/bench/links.ts`（两个编解码器）：重新连接1和100个引用（所有活动的时间，字节），1,000
排队的调用在重新连接时刷新（时间，顺序），并且3a的实时路径不变（回归行）。

## 这片带走的结转

L4:`retryAt`(退避`until`)。 L5：`ref.retry()`更新损坏的对象的就绪状态；调用失败的引用
拒绝其原因;C8。 L6：`linger`，`ref.state`，`ref.retry()`，`host.hold`。 移出：第二个`bound`作为复位
（溢出后`reset`的切片4，重新启动的对象的切片7）;公园截止日期的每类型复盖不是
建成了。

## 测试

- `ref.state`：本地和远程引用的每个转换，监视（第一个值，每个更改，最后
  释放）;`variant`在绑定之前，期间和之后。
- `hold`和`get`：第2节表的每一行。
- 停车：队列顺序，跨越重新连接，取消，释放，失败，变体更改的一个截止日期。
- 删除和重新持有：引用加载；发送的调用失败；用新的id重新连接重新持有；每个绑定一批
  使用`[["r", value]]`帧;重新连接的另一个变体;旧链接回调永远不会触及新链接。
- 重试：本地和远程;在消费者之间共享;中断更新;在尝试期间忽略;`loading`通知。
- `linger`：在窗口内重用，在它之后结束，只有活动对象徘徊，失败的成员不结束它,
  `host.close`，在灵格内重新连接保存在内存中的文档。
- 上面的每一场比赛，都是涉及链接的编解码器。
- GC：发布的`hold`引用，跨drop的引用，关闭链接的表，过期后的延迟对象。
- 例子:`10-drops.ts`(下降,公园,重新连接,重新持有,`ref.state`),`11-linger-and-retry.ts`.

## 与业主决定(2026-10-22)

`ref.state`是一个`NativeWatchable<RefState>`（`NativeWatchable`接口在`src/watch.ts`中加入`Watchable`,
upstream first);远程重试使用两个新消息，`retry { hold }`和`loading { hold }`;停放的呼叫最多等待
`readyTimeout`(没有第三个主机超时);a re-hold用`[["r", value]]`替换每个成员;C8(`state: false`)是
切；`connect`可以在上一个父链接关闭后再次调用；`host.root`移动到切片8。

## 尺寸

大约1,100-1,400个源线（参考状态、获取、队列停车、变量更改重新持有）,
重试和加载通知，`linger`)。
