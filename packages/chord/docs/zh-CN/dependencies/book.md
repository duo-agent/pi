---
title: 停放直到解决：Chordv2中依赖关系的一个模型
cover: 停泊/直至解决
kicker: 设计方案·Chordv2·切片7·2026-10-29
subtitle: 当一个对象需要的东西还不在那里，在其他地方，已经消失或不适合时，会发生什么，通过决定它的场景告诉
stats:
  - 5 → 1 | 今天"提供者不在那里"的答案
  - 0 | 等待依赖项的截止日期
  - 300+ | 由四位评论员播放的场景
  - 6 | 留给业主的决定
note: |
  一个建议，而不是一个决定。 它说明了依赖模型的重新设计会议在晚上起草。
  2026-10-28/29从业主的方向（"停泊直到解决";"本地和远程之间没有区别
  resolution: 一个链接去就像一个插件卸载"）和Astra，Fable，Opus和Sol的五轮审查，谁
  从p2的插件和他们自己的插件中播放了300多个场景。 工作文件是
  `/tmp/model/model.md`;评论在`/tmp/dep-graph-*.md`，`/tmp/barrier-*.md`和`/tmp/model/review*-*.md`。
  代码引用是在`358f7d46a`（`packages/chord/src/next`，现在是`src`）处pi `main`。 注释标记*回顾*记录一个点
  审稿人发现或仍然不同意;*所有者*标志着他的决定。
colophon: 停到解决*第一版*2026-10-29*Chordv2设计建议切片7
---

# 开始之前{.preface}

这是一个星期二的早晨，马里奥在他的手机上打开了一个会话。 服务器为其启动一个worker。 工人
连接到服务器，加载其插件并打开Agent的Harness。 其中一个插件，代码模式，需要
在它可以贡献它的工具之前利用它。 另一个，搜索，需要生活在服务器上的饲料。 第三，分享,
昨晚从worker的插件集中删除了，但notes视图仍然要求它。 在同一时刻
浏览器选项卡保存会话的注释，这些注释存在于仍在启动的worker上。

其中每一个都是在不同地方提出的相同问题：*我需要的还没有;现在呢？*Chord
v2今天以五种不同的方式回答它，具体取决于依赖项的声明方式及其提供者的位置
生命。 同一主机上缺少的类型会永远破坏对象;另一台主机上缺少的相同类型会使其成为
永远每隔几秒钟重试一次;缺少的注册表等待一个值;删除类型的重新加载结束每
参考它。 当两个主机同时启动，并且在一个根本没有循环的链中需要彼此的对象时,
两者都等到60秒的截止日期打破了结。

所有者的方向很短：一个对象应该被**停放，直到它的依赖关系解决**，并且应该有
在这个主机上的依赖项和另一个主机上的依赖项之间没有区别：一个链接消失就像提供者的插件
被卸载，一个链接回来就像它被加载。 这本书弄清楚了这意味着什么，规则规则,
并通过决定它是否成立的场景播放它。

## 要知道的八件事

:::findings
1. **一个请求比它的提供者更长。**引用代表请求（类型、参数、主体、版本）。 结束了
   只有当它的持有者结束它，永远不会因为提供者失踪，离开或不适合。
2. **一个本地和远程解析器。**地址决定请求的去向；提供者发现有
   检查;这里缺少的提供者和另一台主机上缺少的提供者给出了相同的答案。
3. **两种还没有。**正在进行的事情（激活，重新连接，安装，尚未发布）显示为
   `loading`；未进行中的任何内容（未提供、无适用版本、依赖项失败）在新版本中显示为 `failed`
   致`waiting`。
4. **家属停泊。**依赖关系不是全部实时的对象在没有计时器和退避的情况下等待，并且是
   被事件唤醒：依赖项更改状态，或名称在主机上可用。
5. **`broken`表示对象自身的故障。**只有它自己的代码和循环打破一个对象;无论它等待的是
   `waiting`。
6. **启动需要一个短门，而不是一个障碍。**请求只等待主机的方面被发布，
   是同步的；这结束了启动死锁。 `load`是否也等待第一个结果是所有者的
   打电话。
7. **周期检测中的一个间隙需要选择。**在同一时刻启动并需要每个主机上的两个对象
   其他人今天只在最后期限前被捕。 探针可以在等待的边缘行走并找到环而不会失败
   任何东西（推荐）;缩小的截止日期更简单，但投票，错过了一个戒指，或者根本找不到周期。
8. **只有来电者和自己的工作保持时钟。**Getters，停放的调用和对象自己的步骤保持他们的截止日期;
   等待依赖没有。
:::

## 贯穿始终的单词

**主机**是一个参与者（服务器、会话工作程序、浏览器选项卡）。 一个**提供者**是服务于一个类型或
主机上的注册表：facet将其注册为`host.serve`。 一个**请求**是引用所代表的：一个类型
或注册表，它的参数，它作为主体和消费者的合同版本。 它的**持有人**使它和
拥有它：对象的尝试（`self.get`，`self.registry`），调用（`ctx.get`），外部代码（`host.get`,
`host.hold`)或对等主机(通过链路到达的`hold`)。 当一个请求指向一个对象（这里）时，它是**绑定的**
或保持（通过链接），以及**解除绑定**，否则有其他原因。 一个**尝试**是一个尝试激活一个对象:
它的工厂，它的要求，它的当地人。 一个**依赖**是一个请求尝试需要生活之前，它可能会去生活。 一个
尝试是**停放**，而它的一个依赖项不是活的。 一个**出版物**是主机做出它的那一刻。
facets的声明可见：`load`的设置，重新加载的提交，安装的提交。 A**wake**是一个
使解析器再次查看请求的事件。

正在运行的示例是一个小型p3：一个带有会话目录和搜索提要的服务器**S**；一个工作者**w**
会话`S1`与Harness，代码模式，笔记存储和搜索索引器;和一个浏览器选项卡**T**，显示
笔记。 插件是`core`，`models`，`codemode`，`notes`，`search`和`sharing`。

# 一题五答{#today lede="What Chord v2 does today when a dependency is missing, and why the answers disagree."}

Chord v2是一个一个切片构建的，每个切片都为它前面的案例回答"提供者不在那里"。
Slice1使`self.get`的类型没有人提供throw，因为类型名称中的拼写错误应该大声失败。 切片3b制作
远程保留在链接丢失后仍然存在，因此另一台主机上丢失的提供程序成为拒绝保留，消费者重试。
Slice8使`self.registry`成为等待值的依赖项。 每个答案都是合理的。 他们在一起
为一种情况给出五个结果。

| 声明为 | 提供程序丢失 | 今天 |
| --- | --- | --- |
| `self.get(LocalType)` | 没有任何方面服务它 | `self.get`抛出，所以工厂抛出：对象是`broken` |
| `self.get(RemoteType)` | 工人不为它服务 | 保持被拒绝`broken`;依赖是`transient`，每1到60秒重试一次，永远 |
| `self.registry(R)` | 没有插件服务`R` | `transient`，只在`R`的第一个值唤醒 |
| `self.registry(R)`，比提供者更新的阅读器 |  | `broken` |
| 重新加载删除类型 |  | 每个持有者都得到`gone`：永远结束 |

差异不是关于情况的。 无论notes插件在这个主机上还是在worker上丢失，
notes视图无法工作，直到有人安装它。 然而，在一种情况下，视图被破坏，直到重新加载，在另一种情况下
在会话的其余部分中每分钟轮询一次worker，最终将插件带回来的重新加载不能
恢复得到`gone`的引用。

## 没有循环的死锁

启动障碍有一个更糟糕的问题。 Sol根据当前代码（`/tmp/dep-graph-sol-barrier.log`）复制它。

:::sequence animate | The startup deadlock today. Nothing in the object graph is cyclic; the two barriers block each other.
actor s "server S" "load: waits for A"
actor w "worker W" "load: waits for BStore"
s -> s: setups: serve C; start eager A
s => w: A needs B: hold B
w -> w: setups: serve B; start eager BStore
w => s: BStore needs C: hold C
s -> s: Hold.start waits for S.pendingLoad
note s..w: S's load waits for A, A for B, B for BStore, BStore for C, C's hold for S's load
divider "60 s later"
s -> s: A's activation deadline fires, A fails
s --> w: C binds, BStore and B go live, A is retried
:::

`C`没有依赖关系，并且在s的设置运行的那一刻注册。 它的持有等待反正，因为传入持有
等待`pendingLoad`，`pendingLoad`是`load`的全部：设置和等待每个
主机生存期对象，包括`A`。 两份工作共享一个承诺。 持有者只需要第一个（"是类型吗？
注册？"）;第二个（"每个插件都有第一次尝试吗？"）是为应用程序。 混合它们会形成无环链
在两个主机之间等待，直到超时触发。

## 定时器站在事件

这两个问题都有相同的根源。 其中Chord不知道什么时候会发生变化，它轮询或等待一个
截止日期：身份退避重试远程提供程序拒绝的依赖项；激活截止日期打破
启动结;相同的截止日期是在同一时刻启动并需要的两个主机上的两个对象的唯一答案
激活链不能看到的循环（设计§6，"已知限制"）。

当没有其他东西可以告诉Chord世界发生了变化时，计时器是正确的工具：一个可能回来的磁盘，一个工人
这次可能开始的过程,一个无声的运输. 当事件存在或可以存在时，它是错误的工具。 A
缺少的插件通过重新加载回来，这是服务它的主机上的一个事件。 一个依赖项是
一个事件。 链接打开是一个事件。 下面的模型使用这些事件，并仅在没有事件可以的情况下保留计时器
存在。

# 等待{#requests lede="A reference is a request with a holder; it outlives every provider it meets."}的请求

第一个变化是代码今天只做了一半的分离：在引用**要求**和什么之间
目前**回答**它。 当w上的notes视图做`self.get(NoteStore, {})`时，它要求"这个NoteStore
主机，作为主机，在合同版本3"。 哪个对象答案是第二个问题，答案可以改变：否
对象然而，一个对象激活，一个活的，一个失败的，一个没有重新加载后，一个新的下一个。

## 请求及其持有人

请求是请求部分：类型（或注册表）、参数、主体和消费者的合同版本。 每个
请求只有一个**持有人**，这使得它，并且是唯一一个结束它。

| 持证人 | 制造的 | 结束时 |
| --- | --- | --- |
| 一次尝试 | `self.get`，`self.registry`，一个键控引脚`ref.notes.at(key)` | 尝试结束（它的对象结束，或者重新加载替换它） |
| 一个电话 | `ctx.get` | 电话解决了 |
| 外部代码 | `host.get`, `host.hold`, `host.registry` | `release()`，或者吸气剂放弃 |
| 对等主机 | 通过链接到达的`hold` | 对等方释放它，或其链接或源关闭 |
| 他们中的任何一个 |  | 撤销其委托人；其自己的主机关闭 |

该列表是请求如何结束的全部。 **一个请求永远不会因为它的提供者丢失、消失或消失而结束。
不适合。**今天它在两个地方：一个没有人服务的类型的`self.get`在请求存在之前抛出,
和删除类型的重新加载发送`gone`。 两个都去了。

## 地址决定在哪里

一个请求去一个地方，地址决定哪个。 对于`local`类型，地方是这样的
主机。 对于`remote`类型，消费者使用自己的合同从params计算地址
`hostAddress`功能（设计§3;`placement`直到2026-10-29）：`Notes { session: "S1" }`放置在`Session { id: "S1" }`上。 如果这是主人的
地址，请求转到这里;否则通过该类型的路由，或通过父链接。

直到2026-10-29代码先检查了别的东西：类型是否在这里注册。 放置在此主机上但不是的类型
注册尚未通过父链接发送，这是错误的两次。 Sol的例子：服务器有地址`Server`,
目录类型放在`Server`上，还没有facet服务它。 该代码，`Placement.reference`（`host/placement.ts`，现在`host/destination.ts`），发送服务器的
通过服务器从未拥有的父链接拥有自己的请求，并且稍后安装目录插件时，没有任何东西会被唤醒
那个请求，因为它从未被登记为在这里等待。 重命名删除了前半部分;切片7构建
等等！.

:::flow wide | The destination by address. The destination follows from the address alone; only then is the provider found there checked.
row "Where" accent
box addr "the request's address" "from the consumer's own `hostAddress`" accent
box here "here" "a local type, or this host's address"
box away "a route or the parent" "every other address" blue
row "Then" muted
box check "check the provider here" "served? fitting version? authorize, own host address"
box hold "hold over the path" "the provider host checks it the same way" blue
arrow addr -> here
arrow addr -> away
arrow here -> check
arrow away -> hold
:::

该规则，从评论（Sol B1，Astra F1）：目的地永远不依赖于什么是注册时的类型名称an
地址。 放置在这里的请求，其提供程序丢失是**在这里解除绑定**，等待名称。 版本检查
将消费者与实际选择的提供者进行比较，从不与消费者自己的同名注册进行比较
主机（今天`#assertRoute`在选择目标之前执行此操作，因此服务于`Notes` v1的worker W1拒绝`Notes` v2请求
置于w2上，其服务于v2)。

每个`remote`类型都声明其`hostAddress`（所有者，2026-10-29，他也将`placement`重命名为它）。 在那之前
`remote()`允许遗漏它，一个
slice3a的剩余部分，它在主机类型存在之前通过一个链接构建远程对象;这样的类型在这里"如果
服务，否则父"，这需要自己的回退和重新放置时，一个标签加载之前
connections获取其第一个父链接（Opus，Sol）。 Opus和Fable提议要求它;所有者同意。

## 检查发现什么

一旦放置，提供者发现那里被检查：服务，一个合适的版本（当前版本或接受的旧版本,
使用从提供者自己的历史计算的指纹）、`authorize`和提供者自己的主机地址检查。
然后请求被**绑定**（到这里的一个对象，或者到一个路径上的一个保留），或者**解除绑定**有一个原因:

| 检查发现 | 的请求 | 表演节目 |
| --- | --- | --- |
| 合适的供应商 | 绑定 | 其对象的状态 |
| 这个主机还没有发布它的方面 | 未绑定`unpublished` | `loading` |
| 没有人在它的地址上提供这个名字 | 未绑定`not_served` | `failed { waiting }` |
| 没有合适的版本，在同一版本不同的指纹，提供者在其他地方计算的主机地址 | 未绑定`version` | `failed { waiting }` |
| 注册表服务，但它的第一个`compose`，或读者的版本映射，抛出 | 未绑定`compose` | `failed { waiting }` |
| 提供程序主机正在安装，保留不适合其当前代码 | 未绑定的`installing`，在提供者处 | `loading` |
| 路径没有链接（一个下降，一个路由解析） | 在小路上等待 | `loading` |
| `authorize`被拒绝，或参数无效 | 拒绝了 | `failed { broken }`，如今 |

等待名称（`unpublished`，`not_served`，`version`，`compose`）的原因保存在该名称下的索引中
名称，在决定它们的主机上：消费者的主机用于本地请求，提供者的主机用于保持
通过一个链接到达。 提供者今天已经保留了**拒绝**（`remote/hold.ts`）这样的保留，并且`retry`重新运行
他们。 `installing`属于提供者主机自己的安装；`no_link`位于路径上，下一个链接所在
再次请求，就像今天一样。 每个索引在请求结束时都会删除一个条目，所以一个释放的getter，一个关闭的选项卡或一个
客人什么都不留下。 一个被拒绝的请求（没有权威，坏的参数）永远不会被索引：一个以后
发布不能授予权限。

## 出版门

有一个短门。 在主机运行其方面的设置之前，它不知道它提供了什么，所以它不能告诉它
"尚未送达"来自"尚未注册"。 Worker在加载（W6）之前连接到其父级，因此hold可以到达
那个窗口，p2的web shell在自己的`load`解析之前保存引用。

因此，在主机的**第一次发布**之前，在主机上提出或到达其链接的请求根本不会被放置:
它是未结合的`unpublished`并显示`loading`。 出版物放置它。 没有这个门，要求将是
放置在一个半空的注册表（寓言的跟踪：W1自己的`Notes`发送到父级，由
服务器，永远），并且一个选项卡会在每个worker启动期间看到"未服务"（Opus的跟踪）。

大门不是屏障. 它只持续到设置运行，并且设置是在开始时的同步代码
`load`：他们注册类型和注册表并贡献，并等待什么。 这就是结束的区别
启动死锁（第六章）。

# 加载或等待{#states lede="What a reference shows while it is not live, and why a missing plugin is an answer rather than a spinner."}

`ref.state`保持其四种：`loading`，`live`，`failed`，`ended`。 变化的是一种新的故障原因。

```ts
type RefState =
  | { kind: "loading" }
  | { kind: "live" }
  | { kind: "failed"; cause: FailureCause; retryAt: number | undefined }
  | { kind: "ended"; error: ChordError };

type FailureCause =
  | { kind: "transient"; error: ChordError }   // the object's own effect failed (an open, a follow): backoff
  | { kind: "broken"; error: ChordError }      // the object's own code, a cycle, or authority: retry() or a reload
  | { kind: "waiting"; error: ChordError };    // not the object's fault: woken by an event, never by a timer
```

## 映射

不是实时的请求是否显示`loading`或`failed { waiting }`从它等待:

| 请求是 | `ref.state` | 呼吁它 |
| --- | --- | --- |
| 绑定，其对象激活，或停放没有失败的阻止程序 | `loading` | 停泊，有界 |
| 未绑定的`unpublished`或`installing`，或其路径没有链接 | `loading` | 停泊，有界 |
| 未结合的`not_served`、`version`或`compose` | `failed { waiting }`没`retryAt` | 用原因立即拒绝 |
| 绑定，其对象失败 | `failed`与对象自己的原因和`retryAt`，如今天 | 立即拒绝 |
| 绑定，其对象活 | `live` | 跑 |
| 由其持有人终止、撤销或其主机关闭 | `ended` | 拒绝 |

直觉是"正在进行的事情吗？"：激活，重新连接，安装，加载。 当有东西在
方式，引用等待并调用park;当什么都没有时，引用说缺少什么，调用快速失败。
审稿人指出，"正在进行"不是Chord一般可以观察到的东西（父级重新连接是
app的，一个`resolve`可能会挂起），所以表是规则，直觉只解释它。

## 一个链接下降和一个卸载，并排

所有者的观点是，一个链接消失就像提供者的插件卸载。 对于请求，他们是
same：它保持不变，它保持其最后一个值可读，当提供程序可达时再次绑定，以及它的持有者
只注意到国家。 它们在正在进行的事情上有所不同。

:::steps | The notes view on T, once through a link drop and once through an unload on W
+++ Live
T's notes view holds `Notes { S1 }` on W through the server. `ref.state` is `live`; the view renders the notes.
+++ The link drops
W's link to the server closes (a crash, a network change). The request on T stays; the path has no link: unbound
`no_link`, `ref.state` `loading`. The last notes stay readable. A call made now parks, bounded by `readyTimeout`.
Calls already sent fail and are never resent: their outcome is unknown.
+++ The link comes back
The route resolves again, the request is held anew on the new link, `bound` arrives with a fresh snapshot. `live`.
Parked calls go out in order.
+++ The plugin is removed on W
A reload on W removes the `notes` plugin. The provider's object ends as today: its natives close, its callers are
rejected at once, its handlers drain. The request on T does not end: W sends `failed { waiting, not_served }` on
the bound hold, which unbinds it. `ref.state` is `failed { waiting }`; the last notes stay readable; new calls fail at once with "notes is
not served on Session S1".
+++ The plugin comes back
A later reload on W serves `Notes` again. The publication re-runs W's refused holds for that name: `loading`, then
`bound`. T's view is live again without having done anything.
:::

一个区别必须保持：已经发送的电话。 当一个链接下降时，一个发送的呼叫的结果是未知的，所以它失败和
不是怨恨。 当一个插件在同一个主机上卸载时，它的处理程序会在旧代码上耗尽（设计§21）。 地点
没有别的决定。

:::review | Review: a third cause kind, or not
Opus和Fable推荐`waiting`如上。 Astra将保留两种，并将事件等待失败标记为`transient`
没有`retryAt`（今天的电线已经带有`transient`原因没有`retryIn`，`remote/remote-object.ts`），所以
不添加任何类型;成本是`transient`意味着两件事，正在进行的退避或等待的事件。 Sol会显示带有诊断的`loading`;这会将每个调用停在一个缺失的插件上60
秒和旋转永远在UI。 草案推荐`waiting`。 **所有者**决定3。
:::

# 停放的{#parked lede="An object whose dependencies are not all live waits, with no timer, and goes on the moment they are."}

所有者的直觉是，一个对象被停放，直到它的依赖关系全部干净地解决。 本章使
确切：依赖是什么，停放的对象显示什么，它保留什么，以及停车结束的位置。

## 什么算作依赖

一个**依赖**是一个尝试在其工厂中发出的请求，并且需要在对象可以生效之前生效:

- `self.get(Type, params)`，本地或远程：两者的一个规则;
- `self.registry(R)`：读者版本的注册表（第十章）;
- 另一个对象的键控成员上的键控引脚`ref.notes.at(key)`：必须加载键。

两件事不是依赖关系。 `self.follow(attach)`是尝试自己的步骤：它的`attach`运行Durable的代码
并且可能像`open`一样失败，对象自己的`transient`失败和退避（一个想要恢复的追随者
一个新的Harness出现的那一刻在注册表上声明`self.retryOn`它通过读取Harness）。 和一个
方法中的`ctx.get`根本不是对象激活的一部分：它是调用的请求。

## 依赖检查

一个尝试运行它的工厂，水合它持久的单例（它们是对象的文档，保存在
尝试，就像今天一样），提出它的请求，并且在任何依赖项都不是活的（和水合的）时被**停放**。 它是什么
显示遵循其依赖关系:

| 其依赖关系 | 停放的对象显示 |
| --- | --- |
| 任何`loading`，都没有失败 | `loading` |
| 任何`failed` | `failed { waiting, "waiting for X: <X's cause>" }`，no `retryAt`；消息将最近的阻止程序和根本原因保留在500个字符的规则内 |
| 一个失败与`invalid/cycle`(一个依赖关闭环) | 具有相同错误的`broken`：它将等待一个永远不会自行愈合的环 |
| 一个`ended`（撤销，或其主机关闭） | 带有该错误的`broken`：请求无法返回；`retry()`或重新加载发出新请求 |

当每个依赖项都处于活动状态时，尝试通过**依赖项检查**并运行自己的步骤：
声明顺序，其遵循附加，成员检查，其派生。 这些是
以自己的`readyTimeout`截止日期为界，就像今天一样。 然后它就活了。

依赖性检查是等待和工作之间的边界（Astra的F3）。 在它之前，尝试成立没有
natives;在它之后，离开`live`的依赖项被视为after live（R18）：尝试继续，它的调用
通过该引用满足引用的状态。 所以一个停着的尝试永远不会让一个土生土长的人，而一个尝试
打开一个本地永远不会停。 它不是自己的规则：它是r18对活动对象的规则（一个依赖项）。
goes away离开对象live;飞行中的同一主机调用完成，远程调用失败，新调用满足引用的
状态），从依赖性检查中应用。 没有这个边界，贡献者卸载，而尝试打开它的本地
会让它半开半停，或者强制密封，排水和新的尝试依赖对象可能不会
甚至一次使用。

:::sequence animate | Code mode on W parks on the harness and goes on the moment it is live.
actor cm "CodeMode" "host-lifetime, local"
actor h "Harness" "host-lifetime, local"
actor m "HarnessModels" "registry"
cm -> h: self.get(Harness): loading
note cm: parked: shows loading, no timer
h -> m: self.registry(HarnessModels): usable
h -> h: own steps: open Durable
h => cm: Harness live: a state change
cm -> cm: dependency check passes; open the sandbox
cm -> cm: live; contribute tools
:::

## 停车时没有时钟

停放的尝试没有依赖期限，也没有退避。 它的`readyTimeout`截止时间暂停，而它是
停着，因为急切的迁移已经暂停了它（`attempt.ts`，`deadline.pause()`），并在
尝试通过检查。 今天，一个在60秒内没有上线的依赖项会失败它的依赖项
`transient`，然后用退避从1到60秒重试。 两者都是：当依赖项被唤醒时，依赖项被唤醒
变化，依赖所花费的时间是由依赖自身的步骤限定的。

## 一个停着的尝试让你保持着多么美好

它保留它的文档（对象的），它的声明和它的请求（r18今天持有），以及它的印章标记。
它没有土生土长的。 它以它的对象结束：当它的最后一个持有者释放它时，或者，对于主机生存期对象，当
它的插件被删除或主机关闭。 停放的物体
有了没有人持有更多的结束并释放它的请求的params，所以当它的顶部是
被释放了。

## `broken`是对象自己的错

在模型之后，`broken`意味着三件事：对象自己的代码失败（一个抛出工厂，一个派生
引发激活，水合或`migrate`失败，文档指纹不匹配，引发`open`
`broken(...)`），对象在一个循环中，或者它失去了它的权威（`forbidden`，结束的依赖项）。 对象等待的所有内容，包括本身的提供程序
断，使其`waiting`。 恢复的区别很重要：一个损坏的对象需要`ref.retry()`或重新加载它的
自己的插件；等待的插件在等待的东西恢复时会自行恢复。

## 重试传递

等待对象上的重试按钮应该执行某些操作。 Opus的跟踪：选项卡的`Panel`等待服务器的`Dash`,
它等待`Catalog`，它被一个工厂错误打破，配置修复将在下次尝试时治愈。
用户看到"waiting for Dash:waiting for Catalog:..."并按下重试。 今天`Panel`会重新检查，找到`Dash`
还是失败了，什么也不做。

因此，`failed { waiting }`对象上的`ref.retry()`使用现有的`retry`逐跳重试其失败的阻止程序
链接上的消息：它重试`broken`或`transient`的阻止程序（重试可以更改的唯一阻止程序）,
通过`waiting`的那些，并留下其余的单独。 每个重试携带一个操作id，因此
依赖关系重试一次共享叶。 重试`broken`或`transient`对象将开始新的尝试，就像今天一样。 A
`retryOn`值调用仍会按照切片8的决定重试失败的对象；当对象停放`waiting`时，它会重试失败的对象
什么都没有：它的依赖决定。

## 重新加载停放的对象本身

停放尝试的工厂在停放时不会再次运行，但有一个例外：重新加载对象自己的工厂
插件用新工厂的尝试替换停放的尝试，作为一个切换：新的请求被提出和
首先绑定，然后释放旧的（Astra：仅由该对象持有的依赖项，由重新加载保持不变，必须
之间不结束;今天的`#activate`已经在`#releasePrevious`之前绑定）。 如果新代码不再声明
缺少的依赖关系，对象可以立即上线。

## 活着之后，什么都没有改变

R18的后半部分停留：一旦一个对象是活的，一个离开`live`的依赖（一个链接下降，一个移除）离开
对象活。 它使用依赖项的调用获取依赖项的状态：它们在`loading`时停放并拒绝
虽然它是`failed`。 在每个依赖关系丢失时重新激活每个活的消费者将使一个工人断开连接变成
关闭本地居民，撤回贡献并中止服务器上的作业;审稿人同意不应该这样做。

# 是什么唤醒了谁{#wakes lede="Two kinds of event replace every poll and every dependency deadline."}

一个没有计时器的模型会因其唤醒而生死攸关：一个丢失的唤醒会让一个物体永远停着。 所以醒来
被保存到两种事件中，每种事件都有一个所有者，每个未绑定的请求和每个停靠的尝试都是
订阅了可以改变它的事件。

| 活动 | 谁被告知 | 今天存在吗？ |
| --- | --- | --- |
| **目标更改状态**：对象生效、加载或失败，或获得新原因；保持接收`bound`、`loading`或`failed`，也是在重新保持新链接后 | 绑定到它的请求，以及依赖于这些请求的尝试 | 部分：`dependencyLive`只复盖"上线" |
| **名称在主机上可用**：发布（`load`的设置、重新加载的提交、安装的提交）服务于类型、注册表或版本；注册表在版本上组合或映射值 | 在该主机上以该名称索引的未绑定请求;拒绝保留重新运行其开始并发送`loading`，然后发送`bound`或`failed` | 部分：拒绝持有和`retry`存在；在发布时重新运行是新的；注册表仅在其第一个值唤醒 |

## 每一个改变，不只是"活"

草案1仅在依赖项上线时才唤醒停放的尝试。 阿斯特拉，寓言和索尔发现了同样的洞：一个依赖
从`loading`移动到`failed`，或从一个原因移动到另一个原因，使其依赖项显示陈旧状态，并且
现在应该显示`failed { waiting }`的依赖保持停车呼叫。 所以一个停着的尝试重新评估每个
它的任何依赖项的状态更改并更新它显示的内容。 只有当所有人都活着的时候，它才会停车。
它的工厂从不在守灵时重新运转.

三个细节保持这个正确和便宜:

-**聚结，在批次之后。**唤醒在导致它们的批处理（发布、提交、入站）之后运行
  `bound`），每个对象一次，所以一个改变了三个依赖的提交唤醒了它们的依赖一次，没有工厂
  在另一个所有者的批次中运行。
-**记住了。**在尝试运行自己的步骤或删除时到达的更改会被记住并应用
  后（今天的R18唤醒记忆，广义）。
-**按名称索引。**发布只涉及等待其服务的名称的未绑定请求。 重新装填
  `notes`从不查看等待`search`的请求。

## 跨链接：没有新消息

主机间的唤醒不需要新的消息类型。 今天，一个供应商保持一个持有它不能作为拒绝，和一个
`retry`从消费者重新运行它的开始。 该模型增加了一件事：提供者重新运行它的拒绝持有自己,
在自己的出版物上，为出版物服务的名称。

:::sequence animate | The search indexer on W waits for the server's feed, which a reload on S adds.
actor w "worker W" "Indexer, parked"
actor s "server S" "search plugin missing"
w -> s: hold SearchFeed
s --> w: failed { waiting, not_served }
note w: Indexer shows failed { waiting }; no timer, no retries
divider "a reload on S adds the search plugin"
s -> s: publication serves SearchFeed; re-run refused holds for it
s --> w: loading
s --> w: bound (snapshot)
w => w: a target changed state: Indexer re-evaluates, passes the check, goes live
:::

两个现有消息更改：`failed`携带新的原因类型`waiting`，以及`loading`和`waiting` `failed`
携带周期探测的提供者的尝试id(第八章). 固定的原因列表及其测试更改
他们，和`PROTOCOL_VERSION`保持1，直到p3船舶。

## 登记处

当注册表的版本值转换为可用时，注册表读取器会被唤醒：当注册表
当它第一次组成时，当一个老读者的映射失败后再次成功时，它就被服务了。 今天
`RegistryValueSource`仅在第一个良好值(`#valued`)唤醒，该值是一个提供程序被删除的注册表
并再次添加将永远不会通过第二次。

# 启动{#startup lede="The barrier did two jobs with one promise; separated, the deadlock disappears."}

`load`今天做了三件事：它运行每个方面的设置，发布它们（服务的类型，组成的注册表）
一旦，贡献在他们的表中），它等待，直到每个主机生存期对象都有它的第一个结果。 该
整个事情的承诺，`pendingLoad`，也是传入持有和`host.hold`等待的。 这就是启动
第一章的僵局。

## 先出版

模型在发布时拆分`load`:

1. **设置。**每个方面的设置运行。 设置只声明：`host.serve`，`self.contribute`，`host.references`。
   他们是同步的，什么都不等待。
2. **出版。**所有声明在一个批次中立即可见：服务类型、服务注册处和
   组成一次，在他们的表中的贡献。 那批里面什么也没有激活。
3. **醒来。**在批处理之后，放置等待发布的每个请求（未绑定的`unpublished`），并且
   对发布服务的名称的每个未绑定请求都会重新评估。
4. **第一个结果。**主机生存期对象激活。 `load`是否等待它们是下面的障碍问题。

请求仅等待步骤2。 由于设置等待什么，主机总是到达第2步，并从
另一台主机永远不能等待该主机的激活。 第一章心结散开:

:::sequence animate | The same startup as in chapter I, under the model. No deadline is needed.
actor s "server S" ""
actor w "worker W" ""
s -> s: setups, publication: C served
s => w: A needs B: hold B
w -> w: setups, publication: B served
w => s: BStore needs C: hold C
s --> w: bound C (S has published; C activates and goes live)
w -> w: BStore live, B live
w --> s: bound B
s -> s: A live; S's first pass done
:::

## 障碍：(a)或(b)

剩下的障碍是应用程序的问题"每个插件都有第一次尝试吗？". R17需要它：p3的基本代码
在`load`之后恢复Harness，因此第一回合看到加载的每个插件的工具。 两个形状在
表。

**（a）Chord保持它。**`load`解析当这个`load`的每个主机生存期对象都有一个**第一个结果**：它是
活的，由于自己的原因而失败的，或者没有拦截器的停放是一个本地对象，仍然没有它的第一个结果。 在
代码，每个对象:

```ts
const firstOutcome = (o: Obj): boolean =>
  o.live || o.ownFailure || (o.parked && o.blockers.every((b) => !b.local || firstOutcome(b)));
```

因此，`CodeMode → Harness`，都是本地的，等待，直到Harness有它的结果：代码模式停放在本地对象上
这仍然是第一次尝试，所以代码模式没有完成。 在另一台主机上或在失败的依赖项上的等待,
结束第一次传递：屏障从不等待另一个主机、重试、稍后的贡献或重新加载。 信号
是独立于依赖者等待的准备就绪（Sol：解决一个停放的对象会让它的依赖者
打开（太早），并且每个对象计数一次，从不通过重试重新打开。 队列的一个对象
在其第一个结果（其插件删除，主机关闭）之前结束，并将其条目设置为已结束，`host.close`
解决一个仍在等待的`load`（Astra）。

**（b）应用程序保持它。**`load`在发布后解析。 Chord增加了`host.startup`，一个可观察的
主机生存期对象及其带有原因的第一个结果;基代码决定何时恢复（寓言）。 跟踪器是
一样;只有等待它的人才会改变。

四位评论者中的三位推荐（a）：激活图是Chord的，每个需要R17行为的应用程序
否则会建立相同的队列跟踪器。 寓言建议（b）：策略属于应用程序，p2已经有
三个不同的。 **所有者**决定1。

## 障碍没有承诺的东西

两个形状都不能保证每个工具都在那里进行第一次转弯，并且模型不会假装它可以。 索尔
根据今天的代码（`/tmp/barrier-sol-first-outcome.log`）复制它：对象A的`open`第一次失败
尝试（A的第一个结果）;B上线并贡献;注册表更改，`retryOn`唤醒A一秒钟,
慢`open`;`load`解析表中只有B的贡献。 在`onLive`（MCP）中找到的工具稍后通过
设计。 第一个回合真正需要的（一个模型，一个环境，一个协调的工作目录）是p3的显式
入场检查，因为p2的`whenRegistered`及其Harness先决条件是今天。

:::note | What p2 does today
p2在第一回合之前不等待所有主机对象。 它的工人（`apps/p2/src/hosts/worker.ts`）加载与
`awaitHostObjects: false`，等待Harness，恢复Durable，告诉其父`control.ready()`，然后才
等待`host.ready()`。 它必须：它的子 Agent工具和搜索索引器需要服务器类型，服务器承认
仅在`control.ready()`之后的工人链接。 在这一点之前的障碍将陷入僵局，正如第一章所述
（Astra和Sol，独立）。
:::

# 插件来来去去{#reload lede="Removals, versions and rollouts across hosts, as events the requests wait for."}

Slice7带来了重新加载和推出，随之而来的是提供者故意消失的情况。 今天的设计
通过其自身的机制处理它们：`gone` 当类型被移除时，`contract_mismatch` 当版本被
下降，`updating`在推出期间有一个截止日期。 在模型下，所有这些都是一回事：请求变成
与一个原因解除绑定，修复原因的事件唤醒它。

## 一个类型删除，并再次服务

删除类型的重新加载会像今天一样结束它的对象：当关闭时，由于原因`end`，正在运行的调用的调用者是
一次性拒绝，处理程序流失。 什么变化是指向这些对象的请求会发生什么。

-**在链接上，**提供者在绑定的持有上发送`failed { waiting, not_served }`。 绑定持有的`failed`
  解开它（寓言：一条消息，一条规则;消费者将其应用为今天的`#startOver`加上`failed`）。 该
  提供者分离持有的源并删除其未发送的待处理操作和任何排队的`bound`。 两件事它不能
  do（Sol）：释放已经发送的`bound`和`state`消息的ack插槽，这些消息一直计数到它们的`ack`或
  链接的丢失，或重新发送呼叫，失败并释放他们的插槽一次。
-**在同一主机上，**一个`Binding`，其目标以移除结束，成为未绑定的，并接受第二个`bind`。 其
  成员源按名称重新绑定（距离最后一个值的一帧，就像今天重新启动时一样），键控引脚重新绑定，停放
  调用flush或reject，presence再次列出它。 这是模型中真正新的一台机器
  （寓言，Sol）：今天`bind`每个绑定运行一次，结束的对象被遗忘。

当以后的提交再次提供名称时，发布会唤醒在其下索引的每个请求，在每个主机上
持有一个，他们绑定，好像什么都没有发生。

## 不再接受的版本

重新加载也可以保留类型并停止接受旧版本（它会删除`accepts[1]`）。 草案1结束了提供者
对象然后;Sol和Astra抓住了它：对象，它的文档，它的作业和它在当前版本上的持有者是
好嘞！. 只有版本1上的请求成为未绑定的`version`。 对象自己的插件重新加载仍然会重新启动它，如果它
有本地人（§21），至于任何重新加载。

## 移动的类型

插件可以通过更改其`hostAddress`将类型从worker移动到服务器。 消费者的请求携带
地址自己的代码计算，所以出现在服务器上的提供程序无法唤醒它：请求没有等待
在那儿。 老主机回答`not_served`;消费者自己的重新加载，带来新的`hostAddress`，使一个新的
请求。 该模型没有添加重定向：在主机之间移动状态是故意的迁移，而不是Chord猜测的。

## 跨主机推出

部署首先在服务器上安装修订，然后在工作人员上安装修订，然后在选项卡上安装修订（设计§21）。 在那些之间
安装，主机运行不同的代码。 模型只需要一个规则：**每个主机都知道自己的安装，并且
仅此而已。**

- 正在**安装**的提供程序主机保留不适合其当前代码的未绑定`installing`：
  消费者看到`loading`，它的电话停泊。 当安装结束时，通过其提交或拒绝，主机
  根据它现在运行的代码重新评估它们（Astra，Sol：被拒绝的安装不能让它们处于睡眠状态）。
- 已**排队**但尚未安装的提供程序主机回答与`failed { waiting, version }`不匹配
  直到它的安装提交并唤醒请求。 这是最多一个安装的可见昙花一现;Opus判断它
  可以接受，并且避免它将需要在每个答案中的修订字段。
-**安装从不等待激活。**等待其对象上线的安装将使推出陷入僵局
  它以另一个顺序运行：worker的对象等待服务器的新类型，服务器的install等待
  的工人。
- 一个主机，其**自己的**安装被拒绝失败，其自己的请求一次与原因（设计§21）。

:::steps | The sharing plugin's contract goes from v1 to v2; the server installs first
+++ Before
S and W run revision R. W's `ShareStatus` holds the server's `Sharing` v1; T's tab holds W's `ShareBadge`. All `live`.
+++ S installs R+1
R+1 makes `Sharing` v2, with no `accepts[1]`. While S stages it, S still runs R: W's v1 hold fits the running code
and stays `live`. A hold that arrived now from a host already on R+1 (a v2 hold) would not fit R: it would wait
`installing` (`loading`, calls park) until the install ends.
+++ S commits R+1
The install ends. S re-evaluates: v1 is not served. W's hold becomes `failed { waiting, version: asked 1, served 2 }`.
`ShareStatus` stays live (R18 after live); its calls that use sharing reject at once with the cause.
+++ W installs R+1
W's new code bundles `Sharing` v2. Its own reload's handover makes the new request at v2 and releases the old one. The
new hold binds; `ShareStatus` is fully back. T's `ShareBadge` never noticed anything but one stale value.
:::

## 旧电话

当重新加载时正在运行的调用遵循§21不变：纯交换允许它们在旧句柄上完成;
本机重新启动首先会耗尽它们;移除会立即拒绝其呼叫者并耗尽其处理程序。 Chord永远
重新发送呼叫。

# 查找周期{#cycles lede="Without the deadline, the one gap left in cycle detection needs an answer: a narrowed deadline, or a probe."}

一个从未出现的提供者保持其依赖者的停放，这是可见的：他们说他们等待的是什么。 一个周期是
不同：A等待B，B等待A，每个提供者都存在，仍然都不能先上线。 今天Chord有两个探测器和一个截止日期。 在一台主机上，`self.get`遵循的等待边缘
激活对象。 在主机中，保留携带它所做的激活链，而提供者拒绝保留
其链包含被激活的对象。 差距被记录（设计§6）：当a在服务器上，B在a上
worker在同一时刻开始，持有者携带`[A]`和`[B]`，两者都没有找到另一个，并且都在60秒时失败
截止日期。 该模型消除了截止日期，因此差距必须缩小。

## 两个答案

业主已经决定了这个差距一次。 在2026-10-24，在slice4b评论之后，他同时开始了
主机"一个记录的限制：他们超时瞬态和重试;没有探测消息。"这一决定假定
激活截止日期。 该模型删除了依赖等待的截止日期，因此决策需要以下两种方法之一
延续，而这一个是他的（**所有者**决定6）:

-**（A）4b决定，缩小。**一个截止日期停留：试图停放在一个链接上的依赖项上，其
  目标尝试已知且仍在激活或暂停，在其 `readyTimeout` 之后失败 `transient` 并重试，使用
  退避;它的下一次尝试通常在另一侧之后开始，并且其保持中的激活链找到循环。
  通过工作显示了捕获。 *Parked*的目标是跨主机等待的链的常见情况
  对于缺少的插件：等待卸载类型的worker对象上的选项卡视图。 那些受抚养人会时间
  和今天一样，再次轮询，所以"local=remote"将停止在链接处。 将截止日期缩小到以下目标
  `loading`避免了轮询，但错过了一个真正的环：两个主机上的A和B相互等待，b也在一个丢失的
  X.B是`failed { waiting }`，所以A也是;当X出现时，两者彼此保持`failed { waiting }`，没有
  截止日期打破它，没有链子看到它。 更糟糕的是（寓言，第6轮）：一个物体的激活链是固定的
  当它被创建并且其实例id在重试中存活时，因此重试尝试发送具有相同保持的相同保持
  链;两个同时启动超时和重试在锁步和永远找不到. 截止日期将投票。
  找到它的用途。
-**（B）探针（建议，待审）**本章其余部分描述：根本没有截止日期，一个新的
  消息类型，以及模型中最复杂的规则。 五轮评审在每轮评审中发现了一个反例。
  前四个草案;下面的版本回答了所有这些草案，规则5中剩下一个选择。 第7片
  在旧的最后期限到来之前，用测试来证明这一点。

本章的其余部分描述了（B）：它是在链接的两侧保留一条规则的答案，以及它的审查
历史表明一个完整的答案需要什么。

## 为什么不断增长的链条是不够的

草案1建议让链增长：一个激活的对象接收到一个链的持有，将增长的链发送到
到自己的依赖关系。 阿斯特拉和索尔表现出两个缺陷。 链今天在32个条目被削减，所以一个33个对象的环
一次启动永远找不到：到达每个对象的链总是缺少该对象自己的id。 和一个
链记录的是a，而不是当前的等待图：一旦A停止等待B，B的链仍然命名为A，稍后命名为a
b在A上的等待看起来像一个不存在的循环。

## (B)探头

该模型使用边缘追逐探针（Chandy，Misra和Haas的想法），用于交叉链接的环;在一个主机上`self.get`
步行停留,同步和准确,就像今天(作品).
五轮审查塑造了它;下面的规则是结果。

1. **尝试，边缘，token。**每次尝试都有自己的id，每次尝试都铸造：重试或重新加载是新的
   尝试（今天id是每个实例并在重试中存活）。 A**等待边缘**从停放的尝试运行到
   通过绑定请求激活或停放它等待的尝试。 未绑定的等待和注册表读取永远不会
   边缘：它们不是死锁，它们在提供者出现时结束。 每个边都带有一个**边 token**：一个来自计数器的数字
   尝试保持，永远不会重复使用，在该边缘的任何中断或更改（Astra，Sol：两个
   对一个对象的请求是两条边）：一个新的目标尝试（也是当一个本地
   没有重新绑定的目标重试），绑定或挂起的任何`loading`（包括中继重新保持上游）,
   一个解除绑定，一个重新绑定，一个重新连接后的重新保持。 一个尝试只停留一个时间间隔（一旦超过它的时间间隔）。
   dependency check it never parks again），并且尝试id永远不会被重用。 提供者告诉其消费者，他们在每个不是`bound`的答案上等待哪个尝试:
   `loading { hold, attempt }`，和一个`waiting` `failed { hold, cause, attempt }`。
2. **每个边缘变化的搜索。**每当一个停放的尝试得到一个新的边缘，或一个新的 token，它开始一个
   搜索：`probe { kind: "search", round, initiator, trail }`，尝试保留计数器的下一个数字,
   它自己的尝试id，和`(attempt, edge token)`跳的踪迹跨越至此，从它的
   自己的。 一个环在它的最后一个边缘关闭,
   而那个边缘的来源开始了找到它的搜索（Sol在Astra的反例之后的简化：一个环
   这仅在重新连接后形成，具有未更改的尝试，否则会错过）。 搜索每批合并。
   在同一台主机上，探测是对目标尝试的调用，通过队列而不是递归转发；
   链接它是一个新的消息，`probe { hold, to, ... }`，消费者到提供者，通过保持id与来源中继。
   **无论`trusted`怎么说，探测在父链路和路由链路上被接受，在子链路上被丢弃**（`accept`）
   （Opus）：一个标签从`loading`学习尝试id，否则可能会用伪造的探针破坏一个对象，而
   运输不受信任的工人仍必须参加. 客户端服务没有远程类型，因此没有真正的循环运行
   通过一个。
3. **转发。**如果`to`不是其当前尝试或不是，则接收搜索的尝试会将其丢弃
   停着。 如果发起者是自己，搜索回来了。 如果尝试已经在跟踪中，它会下降它：一个戒指
   不包含发起者是通过其自己的成员搜索（Opus）找到的。 否则它会把它转发出去
   每个等待边缘，将自身和边缘的标记追加到跟踪中，但前提是它的轮数高于它存储的轮数
   那个发起者;然后它存储它。 一个较晚的，较旧的回合被放弃，即使这种尝试从未见过它：它的发起者
   已经继续前进（Astra，Opus）。 看到的地图持有每个发起者一个数字，最多256个发起者，并与
   尝试。
4. **支票。**发起者接受返回的搜索，而它仍然停留，无论它携带什么回合（Astra:
   重新搜索不得使仍在进行的旧搜索无效）;检查决定。 它验证自己的跳跃，然后
   发送一个
   沿着记录的轨迹`probe { kind: "check", round, trail }`：只有当它仍然是，每跳传递它
   尝试，仍然停放，仍然持有记录的边缘 token，指向下一跳的尝试。 检查遵循
   跟踪位置,忽略看到的地图和死亡的任何不匹配. 当它返回时，启动器验证它自己的跳
   再来一次。 如果支票来了
   回，发起者失败`broken invalid/cycle`，从线索命名路径，今天的传播中断
   环上的其他激活对象和它的依赖者。
5. **没有无声的损失。**阿斯特拉发现了最后一个洞：搜索可以通过快捷方式首先到达尝试并被丢弃
   在那里，当它沿着环本身再次到达;如果快捷方式在支票之前破裂，支票就死了，
   什么都没有找到戒指。 第6轮尝试发送回发起者的`dead`通知。 索尔和阿斯特拉展示了
   可靠的通知需要恢复状态每次搜索，看到的地图的驱逐可能不会下降，而且很长一段时间-
   停放的尝试否则会保留每个通过的发起者：一个泄漏，除非每个搜索得到一个完整的
   生命周期与完成和取消. 所以规则5是一个选择，是**所有者**决定6的一部分:
   -**（B1）重新搜索与退避（推荐）。**停放在远程尝试上的尝试再次启动新的搜索
     退避后，1秒加倍到60，通过边缘变化重置，无论它显示`loading`还是`failed
     { waiting }`; the timer stops when the attempt leaves parking. No `dead`消息和无恢复状态;
     驱逐只需要花费工作；一个新的搜索在一个退避期内开始，所以每个稳定的环
     交叉链接最终被发现（没有挂钟限制：交付只是公平的）。 该
     只要尝试停留在远程尝试上，计时器就会运行：等待
     缺少插件每分钟重新搜索一次，直到重新加载（寓言）。 定时器只发送探测：它
     永远不要失败对象，永远不要重新持有，永远不要轮询提供者。 它的成本是每个停放的远程依赖一个探头
     每个周期，它在下游等待图的叶子死亡。
   -**(B2)只限活动。**每个搜索都是拥有的，直到它解决：分支报告完成或中止沿着它们的
     轨迹，一个下降的探针通过反向路线回答`dead { initiator, round }`，边缘记住他们的搜索
     携带，直到那些定居，并结束或继续移动的发起者取消其旧的搜索。 完全没有任何
     定时器，以飞行中的搜索为界，以及Chord中最复杂的协议；尚未指定
     审稿人的满意度。

   Sol的正确性参考，枚举每个简单的线索没有dedupe，从来没有抑制一个环副本，但它的
   钻石链上的工作是指数级的.

:::sequence animate | Two objects on two hosts start at the same moment and need each other. The probe finds it; nothing times out.
actor a "A on server S" "attempt a1"
actor b "B on worker W" "attempt b1"
a -> b: hold B (A activating)
b -> a: hold A (B activating)
b --> a: loading { attempt: b1 }
a --> b: loading { attempt: a1 }
a => b: search { to: b1, round: 1, initiator: a1, trail: [a1·t1] }
b => a: forward: search { to: a1, round: 1, trail: [a1·t1, b1·t1] }
a -> a: search 1 came back: check the trail
a => b: check { round: 1, trail }: b1 still waits on a1 with token t1
b => a: check passes on
a -> a: check came back: broken invalid/cycle "A → B → A"
:::

## 为什么有报告的戒指存在

草案4确认了第二个独立回合的循环。 索尔展示了一个时间表，其中两轮通过两个
不同的陈旧路径，它们中的每一个都被重新加载所取代，并且一起报告一个从未存在过的环
矩(`/tmp/model/sol-probe4.log`)。 检查关闭：它走的是搜索记录和要求的路径
每个边缘仍然带有搜索越过它时所拥有的标记。 token 在每次中断时都会更改，并且是
永远不要重复使用，并且尝试只停留一个时间间隔，所以边缘不会消失并不被注意回来（寓言和作品
检查了第5轮的论点）。 因此，这条小径的每一条边都存在于......
搜索越过它，直到检查越过它的那一刻;在检查开始之前，搜索越过了所有这些，所以
当检查开始时，戒指的每个边缘都立即存在。 在Sol的时间表检查死在`B`，其边缘现在
点在另一个尝试。

## 为什么每个戒指都被发现

在最终稳定的等待图和公平的交付（无休止的边缘流失可以使搜索无效）下，
规则5的（B1）或（B2）对于一条被抑制在一条被破坏的路径后面的搜索，一圈停着的尝试被它的最后一圈关闭
边缘。 当该边缘出现时，其源开始搜索;
环存在于那一刻，环上的每一次尝试都在源上等待，直接或不等待，所以它们都不能
在搜索和检查回来之前去住。 任何长度的环被发现，通过本地和远程边缘
相似。 在没有周期的图形上，搜索在叶子处死亡;在钻石上，看到的地图会下降第二次到达。

## 它没有承诺的东西

-**一个戒指刚分手。**检查开始时存在的环可能会被重新加载、重试、
  片刻后解除绑定或撤销;它仍然被报告，因为它确实存在。 它打破的对象恢复
  正如每个破碎的对象所做的那样，通过`ref.retry()`或重新加载他们的插件。
-**每个时间表下的线性工作。**超过256个发起者一次通过一次尝试，一个被驱逐的条目可以
  搜索将再次转发，因此在对抗性计划中，工作可以随着简单路径（Astra，Sol）的数量而增长;永远不会无休止地，因为
  搜索永远不会重新审视已经在其踪迹的尝试。
  看到的地图的记忆是有界的. 每个边缘更改都会花费一次搜索，该搜索跨越每个下游边缘一次,
  每个返回的搜索一个检查；使用（B1），每个停留在远程尝试上的尝试每个退避添加一个搜索
  期，同时一个非循环链只等待一个缺失的插件。
-**恒定的消息大小。**探测器携带它的踪迹，因此它随着它穿过的路径的长度而增长;搜索
  返回的痕迹和它的戒指一样长. 这是支票的价格;链条被削减在32，小径是
  不是，因为线索就是证据。

:::review | Review: the state of (B)
支票的论点（在支票开始的那一刻存在一个报告的戒指）得到了所有四位评论者的证实。
第5轮和第6轮,给出确切的边缘身份(token). 最终稳定图下的完整性与
(B1);with(B2)一旦指定了搜索生命周期，它就成立了，这还没有草稿完成。 如果业主选择(B),
slice7使今天的激活截止日期跨链接等待，直到探针的测试通过：长环,
钻石，一个戒指在重新连接未改变的尝试后关闭，索尔的幻影时间表，阿斯特拉的破碎捷径,
Sol的驱逐时间表，300个并发启动器，添加和删除边缘，重新加载，中继，伪造探针。
:::

# 来电者{#callers lede="Getters, holds and calls get one rule: wait while something is under way, answer when nothing is."}

对象停放;呼叫者没有。 调用者是需要答案的代码：一个现在需要引用的方法，一个工具
在一个回合内运行，一个想要渲染的选项卡。 该模型保持他们的最后期限，并给他们一个规则。

## `host.hold`

`host.hold`一次返回一个引用，从不拒绝；只有无效的params抛出，也在`load`之前。 那是
已经是设计；模型消除了今天的不一致性：缺少的本地类型在`load`之后抛出，但失败了
之前的参考。 现在缺少的本地类型在发布之前给出`loading`，在发布之后给出`failed { waiting }`
它，并且当提供程序出现时引用绑定。 一个想要等待可能永远不会到来的东西的UI
持有它并显示它的状态。

## `host.get`，`ctx.get`，`host.registry`

当引用是活的时，getter解析。 虽然它是`loading`，或`failed { transient }`（它的对象自己的
重试正在进行中），他们等待，以他们的`readyTimeout`为界。 在`failed { waiting }`或`failed { broken }`他们
立即拒绝。 在成功，拒绝或超时他们的临时等待去;被拒绝的getter释放其请求。
`host.registry`返回`RegistryValue`，它的watch和观察员都是今天拥有的；它没有
`release()`。

Opus的案件决定了建议。 一个Durable工具运行`chord((ctx) => ctx.get(SharingView, { session }), ctx)`
虽然没有安装共享。 如果getters等待通过`waiting`，那么该工具，以及该Agent的轮到，将
挂起60秒，然后失败；对同一引用的调用将立即失败。 有了上面的规则，吸气剂
呼叫在同一时刻给出相同的答案。 该规则有一个名为的成本Opus：一个依赖，其唯一的阻止者是
一个自己恢复的对象（一个SSH环境回来，`transient`有自己的退避）是`waiting`，所以一个
在依赖拒绝一次getter。 想要使用它的代码持有引用而不是获取它。

:::review | Owner decision 2: getters on `waiting`
建议：立即拒绝（Opus;寓言在第2轮同意）。 替代方案通过`waiting`等待到
`readyTimeout`，它保持"local=remote"一样好，但使得缺少插件的每个getter都花费了全部费用
截止日期。
:::

## 电话

按顺序调用`loading`引用停泊，每个停泊从引用的那一刻起就以引用的`readyTimeout`为界
制作（从不通过重新连接或重新加载更新）。 对`failed`引用的调用立即拒绝原因。 一个电话
已经发送时，它的链接下降，或当它的对象结束，失败，永远不会被重新发送;其结果是未知的，并且
幂等性是应用程序的（一个`requestId`，就像p2的聊天一样）。

## 一张表中的规则

| 参考书 | `host.hold` | 盖特斯 | 电话 |
| --- | --- | --- | --- |
| `loading` | 还回去 | 等等，有界 | 停泊，有界 |
| `failed { transient }` | 还回去 | 等等，有界 | 拒绝 |
| `failed { waiting }` | 还回去 | 立即拒绝 | 拒绝 |
| `failed { broken }` | 还回去 | 立即拒绝 | 拒绝 |
| `live` | 还回去 | 决心 | 跑 |

# 注册表{#registries lede="The same resolver on one host, with versions that can differ inside one revision."}

注册表是本地主机：它的贡献是进程中的值，通常是本地值。 切片8制成`self.registry(R)` a
等待值的依赖关系。 模型保留它并将其折叠到一个解析器中。

## 读者的要求

读者要求`R`在其自己的捆绑构建的版本。 请求绑定，而`R`服务和
在该版本中有一个可用的值：组成，以及由提供者映射回来的旧读者
`accepts[old].value`。 否则它是未绑定的：`not_served`（没有插件在这里提供`R`），`version`（提供者提供
不接受读者的版本，或者读者较新），`compose`（`R`服务，但它的第一个组成，或者这个
版本的映射，扔），或`loading`发布之前。 读者在每次值的转换时都会被唤醒
在它的版本可用. S2的`broken`用于较新的阅读器和S3的退避去;`#valued`也是如此，唤醒的锁存器
读者只在第一个好的价值。

注册表等待一个值，而不是一个特定的贡献：一个空表组成。 "等到model X
有"是应用程序的准入检查，而不是注册表规则;Durable自己的"模型不可用"等待涵盖了Harness。

## 一台主机内的版本

草案1声称，注册表的提供者及其贡献者始终运行相同的版本，因为主机安装
原子上的修订。 Astra纠正了它：修订版是一组插件捆绑包，并重新加载拥有的插件
注册表将其他插件的贡献者和读者留在他们构建的版本上。 所以
提供者的适配器在一个主机内完成实际工作：`accepts[old].contribution`映射一个较旧的贡献，`accepts[old].
value`映射组合物回一个老读者。 没有适配器的贡献被遗漏并报告；
没有一个的阅读器是`waiting`与`version`。

## 最后的好价值，和当地人

切片8决定一个投掷`compose`保持最后一个好的组成，所以一个扩展点保持可用，而
它的所有者修复了一个错误。 阿斯特拉发现了这样一个案例：安全带贡献了它的本土化
`H`;一个读者是活的;Harness结束;下一个合成抛出一个不相关的原因;`.value`仍然返回
包含封闭的`H`的组合物。

该模型缩小了规则：`.value`仅在其构建的每个贡献时保留最后一个好的组合
还在桌子上。 当其中一个离开（其贡献者结束或被重新加载）时，最后一个好的值被删除
和`.value`抛出，直到`compose`再次成功。 而`compose`表示一个缺失的贡献者作为一个值
（缺席），从不投掷。

:::review | Review: drop the last good value, or fence the reads
Sol将保留最后一个好的价值，而是要求注册表中的本地人通过他们的
业主，没有保证。 该草案采用了阿斯特拉的狭隘规则，因为它保持了"一个登记处永远不会交出一个
土生土长的贡献者结束了"而没有要求每个贡献者包装它的土生土长。 它缩小了第8片的决定范围,
所以它是所有者的：**所有者**决定5。
:::

# 保持活力，存在，撤销{#housekeeping lede="What a waiting request costs, who counts it, and who may end it."}

一个停放的对象和一个未绑定的请求是资源：它们持有内存，它们可能使一个工作进程保持活动状态，并且
他们代表校长. 该模型说明了每个工作原理，而没有任何约束。

## 保持活力和存在

当`host.activity`显示工作时，worker保持活动状态：通过链接，调用，作业，延迟对象持有的引用。 A
通过链接到达的请求从到达到结束在`host.activity.references`中计数一次，绑定或
未绑定。 如果没有这一点，其选项卡等待未安装的插件的会话将看到其worker停止。
空闲时间（p2中的五分钟），并在下一次重新保持时重新启动，永远（Opus）。 存在是不同的:
`host.references`只列出绑定的引用，所以"谁在看这些笔记"计算观众，而不是等待
请求。

## 撤销

撤销在每个跃点结束已撤销的主体（绑定和未绑定）的请求。 授权被撤销的客人
当他们的选项卡等待丢失的插件时，当插件回来时不会得到引用：请求是
消失了，没有任何东西会恢复已结束的请求（没有发布，没有重试，没有新的授予）。 被拒绝的请求（没有授权）
一开始就不会被索引。

## `gone`

`gone`仍然有一件事：撤销。 关闭的提供程序主机关闭其链接而不发送任何内容（今天的
`#close`）;它的消费者看到一个链接下降，`loading`，并在主机回来时再次保持。 删除a的重新加载
型发送`failed { waiting }`而不是`gone`(第七章)。

## 停放的物体及其工作

与任何对象一样，具有params的停放对象在被引用时仍然存在;当它的最后一个持有者释放它时，它结束
并释放它的请求，所以一个停放的链从上到下。 一个主机生存期对象在其插件为
移除或主机关闭。 停放的主机生存期对象的持久作业运行将加载其文档，之前
它停止;`run`和`finish`仅在它处于活动状态时启动，并且运行计数将对象保持为今天。

# 时钟{#clock lede="Which timers stay, and why each of them has no event to replace it."}

所有者期望模型删除几乎每一个超时，"除了也许`readyTimeout`"。 这就是它的作用
依赖关系。 每个剩余的计时器都限制了没有事件可以结束的东西：调用者的耐心，对象自己的代码，
无声运输，这次可能开始的过程。

| 超时或退避 | 模型之后 | 为什么 |
| --- | --- | --- |
| 尝试的`readyTimeout` | 只有它自己的步骤（原生，跟随，检查，派生）;在停放时暂停 | 一个缓慢的依赖在它运行的地方有界，由它自己的步骤 |
| `readyTimeout`的`host.get`，`ctx.get`，`host.registry` | 保存着 | 呼叫者必须得到答案 |
| 一个停着的电话的`readyTimeout` | 保存着 | 一个动作不能在被要求之后运行很长时间 |
| 身份退避1至60秒 | 仅针对对象自身的`transient`失败（一个`open`，一个follow） | 没有什么告诉Chord一个磁盘或网络回来了 |
| 依赖退避，拒绝保留的轮询 | **删除** | 依赖项的恢复是一个事件 |
| 跨链接等待的依赖期限 | 答案（A）：只保留一个等待远程尝试保持激活的尝试；答案（B）：保留直到探针的测试通过，然后**删除** | 同时循环差距（第八章） |
| 探针重新搜索退避，只有答案（B1） | 新：1到60秒，而停放在远程尝试 | 找到一个搜索被抑制的环；只发送探测，永远不会失败或重新持有 |
| 每个地址的路由退避 | 保存着 | 失败的worker启动没有事件；它避免了fork风暴 |
| 心跳15和30秒 | 保存着 | 无声运输的唯一探测器 |
| `closeTimeout`(土着、排水、例行交接) | 保存着 | 限制其他代码的拆卸 |
| 例程和作业`finish`退避 | 保存着 | 对象自己的代码抛出 |
| `linger` | 保存着 | 暖对象的策略，而不是等待 |
| 推出安装超时（设计，而不是构建） | 只安装在安装上的看门狗 | 永远不要有依赖关系的截止日期 |

所以`readyTimeout`停留，但它的含义缩小到两件事：调用者等待多长时间，以及对象自己的时间
可能采取激活步骤。 等待别人永远不会反对它。

# 一个早晨，一步一步{#morning lede="The preface's Tuesday morning, played through under the model from the first click to the afternoon's rollout."}

前几章的规则在一个故事中相遇. 马里奥在他的手机上打开会话`S1`;服务器S有目录
和搜索馈送；用于`S1`的工作器W未启动。 W的插件集有`core`,`models`,`codemode`,`notes`
和`search`，但不是昨晚删除的`sharing`;notes视图仍然要求它。 当天晚些时候a
推出带来了共享回来，一个新的合同。

:::steps | Session S1 on Tuesday
+++ 1. The tab asks for the notes
T calls `host.hold(Notes, { session: "S1" })`. The address is `Session { id: "S1" }`, not T's own, so the request goes
over T's parent, the server. S has a route for `Session`: it resolves the address by starting W. T's reference shows
`loading`; the request waits on S's path until W's link exists.
+++ 2. W connects before it loads
W connects to S first (W6), then starts `load`. The hold for `Notes` arrives before W has published its facets: it is
unbound `unpublished` and waits, still `loading` for T. Nothing is placed by a half-empty table, so the hold is not
sent back to S.
+++ 3. W publishes
W's setups run, synchronously, and are published in one batch: `Notes`, `NoteStore`, `Harness`, `CodeMode`, `Indexer`
are served; `HarnessModels` and `HarnessExtensions` are served and composed once. After that batch, the waiting hold
for `Notes` is placed and binds; the host-lifetime objects start.
+++ 4. Code mode parks on the harness
`CodeMode` declared `self.get(Harness)`. The harness is still opening Durable, so `CodeMode` parks: `loading`, no timer.
The harness reads `HarnessModels`, which has a value (composed at the publication; the model runtime's contribution may arrive
after), finishes its own steps
and goes live. That state change wakes `CodeMode`, which passes its dependency check, opens its sandbox, goes live and
contributes its tools.
+++ 5. The indexer waits for the server
`Indexer` needs the server's `SearchFeed`. The hold goes over W's parent; S published long ago, so it binds at once,
`SearchFeed` is live, and `Indexer` goes live. Had S been starting at the same moment, the hold would have waited only
for S's publication, never for S's activations: the startup deadlock of chapter I cannot form.
+++ 6. The first pass
With barrier (a), W's `load` resolves once `Harness`, `CodeMode` and `Indexer` had their first outcomes. `CodeMode`
waited for the local harness, so its tools are in the table; base code resumes the harness, and the first turn sees
them. With (b), base code would read `host.startup` and decide the same.
+++ 7. The notes view asks for sharing
`Notes`'s factory declared `self.get(ShareStatus)`, a local type of the sharing plugin. Nobody serves it on W: the
request is unbound `not_served`, indexed under the name. `Notes` parks `failed { waiting, "waiting for ShareStatus: not
served on Session S1" }`. T's reference shows the same; a call from T rejects at once with that cause. No backoff, no
polling, no 60-second wait.
+++ 8. The phone changes networks
T's link to S drops. T's reference goes `loading`: its request stays, its last value stays readable, a call made now
parks. A call that was in flight fails and is not resent. T reconnects; the request is held again on the new link; W
answers as before: `failed { waiting }`.
+++ 9. Sharing comes back, with a new contract
In the afternoon a rollout brings the sharing plugin back at revision R+1, where `Sharing` on the server is v2. S
installs first and serves `Sharing` v2. W's install is queued; nothing on W asks for `Sharing` yet, because the sharing
plugin is not installed there, so nothing changes for W. (Had W still run a sharing facet built against v1 without an
adapter on S, its requests would show `failed { waiting, version }` until W installed: the ordinary window of a
server-first rollout.)
+++ 10. W installs R+1
W's install commits: a publication. It serves `ShareStatus` again: the index wakes `Notes`'s request, which binds.
`ShareStatus` activates, holds the server's `Sharing` at v2 (W's new code bundles v2), goes live, and `Notes` passes its
dependency check, opens what it needs and goes live. T's reference becomes `live` without T having done anything.
:::

没有发生的是重点。 没有任何东西等待截止日期；没有任何东西在计时器上重试；没有引用结束
因为缺少一个插件；没有一个主机等待另一个主机的激活；每个等待的对象都说它是什么
在等待。

# 场景：启动{#sc-startup lede="Twenty startups on p2's real hosts, under the model, with the barrier as (a) and as (b)."}

来自Astra的这些场景遵循p2的真实主机：单独的服务器，由选项卡或其他工作人员启动的工作人员,
web选项卡，TUI，在中间重新启动。 每一行都说模型的作用，两种形状的障碍都在哪里
它们不同，以及今天的代码的作用。 所有这些模式：发布从不等待激活，所以
主机之间的依赖流量总是移动;（a）和（b）之间的不同之处在于只有当基本代码被告知
第一个传球结束了，两个形状都没有承诺第一个回合之前的每个工具。

规则栏引用了工作文件的各节，转载于附录C。

| # | 场景 | 在模型下 | 今天 | 规则 |
| --- | --- | --- | --- | --- |
| 1 | 服务器单独启动。 Catalog，ModelConfig，LoginService和ForwardStore在任何会话工作线程存在之前初始化。 | 它们的本地引用在初始化期间是`loading`，然后是`live`或`failed`。 在（a）下，`load`等待这些第一个结果;在（b）下，它在发布后返回。 公开入场仍然需要明确的安全先决条件;完成的第一次通行证并不能证明每项服务都有效。 | p2启动其HTTP侦听器，但在插件启动（`apps/p2/src/hosts/server.ts`）后关闭请求和升级。 当前下一个等待渴望对象的第一个活/失败结果（`host/host.ts:load`）。 | §§1–3, 6 |
| 2 | 选项卡的请求在其第一个facet发布之前到达服务器。 目录由同一负载中的后续设置声明。 | 请求停留在发布门后面的`loading`。 完整的声明批次放置它;目录激活然后产生`bound`，引用变为`live`。 （A）和（b）都没有延迟，直到无关的急切对象完成。 | Current next的`Hold.start`等待`pendingLoad`，其中包括每个渴望对象的第一个结果（`remote/hold.ts`）。 它等待的时间比声明安全要求的要长。 | §§1, 4, 6 |
| 3 | 几个服务器方面设置成功，但最后一个设置抛出。 一个选项卡已经在等待目录。 | 没有部分声明批次可以激活对象。 加载失败，主机关闭；本地持有的引用变为`ended`，而选项卡看到链接下降并保持`loading`。 替换服务器的成功发布可以满足选项卡的保留请求。 | 当前下一步关闭主机在抛出设置和激活没有对象（`host/host.ts:load`）。 设置失败直接拒绝负载。 | §§1, 6, 10 |
| 4 | 会话工作者的Harness打开缓慢。 它的CodemodeRuntime启动对象声明Harness，只有在自己的沙箱打开后才贡献工具。 | Harness和CodemodeRuntime启动`loading`;CodemodeRuntime在没有依赖性计时器的情况下等待。 Harness变成`live`唤醒了CodemodeRuntime，它打开了它的沙箱，变成了`live`。 在（a）项下，此本地链在加载返回和恢复之前完成;在（b）项下，应用程序必须等待相同的启动结果，否则在没有这些工具的情况下冒着第一次转弯的风险。 | p2在Harness准备就绪后，在`host.ready()`（`apps/p2/src/hosts/worker.ts`）之前恢复;CodemodeRuntime取决于Harness（`plugins/codemode/worker.ts`）。 当前下一个的负载障碍等待两个第一个结果。 | §§3, 6, 11 |
| 5 | 一个选项卡打开已停止会话的聊天。 服务器启动该会话工作线程，其搜索索引器需要服务器SearchFeed。 | 当路由启动worker时，聊天保持`loading`。 Worker在其应用程序屏障之前连接并发布;SearchFeed可以立即在已发布的服务器上绑定。 索引器在其先决条件准备就绪时变为`live`，Chat在其自己的先决条件准备就绪后接收`bound`。 在（a）下，仍然远程启动阻止程序已经可以算作停放的第一个结果;这两个选项都不能保证每个远程支持的功能都先于恢复。 | p2首先连接IPC，但父级只在`control.ready()`之后承认它;Harness在后面的`host.ready()`（`src/hosts/worker.ts`）之前恢复。 当前下一个门进入保持整个主机负载（`remote/hold.ts`）。 | §§1, 3–4, 6 |
| 6 | 正在运行的工作人员在服务器上调用ConversationBroker。 Agent发送到另一个工作线程已停止的会话。 | 只有第二个worker开始新的发布和第一遍序列。 它的PeerConversation引用是`loading`，直到该视图绑定;第一个worker和broker仍然是`live`。 在(a)项下，新工作程序的调度程序等待其首次通过报告；在(b)项下，其应用程序必须提供该准入规则。 此调用不会重新打开第一个worker的启动障碍。 | p2在broker的调用中获取PeerConversation，并通过会话路由（`plugins/conversations/server.ts`，`src/runtime/server.ts`）启动其worker。 生成的worker使用p2的Harness-before-host-ready排序。 | §§3, 6, 8 |
| 7 | 许多选项卡打开相同的已停止会话，而其他选项卡打开多个不同的会话。 | 对一个工作人员的请求共享路由解析和提供程序标识，其中其主体匹配。 每个选项卡的引用开始`loading`并在其自己的绑定上变为`live`。 每个主机都保留了两个障碍选项；一个缓慢的工人不能阻止其他工人的第一回合。 应用程序显示每会话启动状态，而不是一个全局就绪标志。 | 当前下一个共享每个路由地址的分辨率（`host/route.ts`）。 p2的SessionHosts还序列化每个会话（`apps/p2/src/runtime/server.ts`）的启动。 | §§1, 6 |
| 8 | 在服务器启动期间，一个急切的引导对象需要一个worker的Agent。 该worker渴望的FeedOwner需要服务器的独立目录。 | 服务器和工作程序发布独立于它们的首次传递报告。 目录绑定，而Bootstrap仍然是`loading`;即唤醒FeedOwner，然后Agent和Bootstrap可以成为`live`。 （A）和（b）都避免在这个依赖流量上有一个主机就绪的门。 非循环对象图不需要超时来取得进展。 | 当前next可能会使其整个主机负载门死锁，直到激活截止日期失败尝试：Agent保持等待工作程序负载，而目录保持等待服务器负载（`host/host.ts`，`remote/hold.ts`）。 这是一个使用p2风格的服务器/工作者依赖关系的架构示例，而不是声称p2具有引导插件。 | §§1, 4, 6 |
| 9 | Worker具有健康的Harness，但其`p2.subagent-tools`启动对象仍在等待服务器子 Agent。 第一代准备在本地运行。 | `p2.subagent-tools`在其远程引用绑定时保持`loading`，如果该提供程序不可用，则`failed`与`waiting`保持不变。 在（a）项下，远程等待可以在没有贡献的情况下解决其第一个结果;在（b）项下，发布返回甚至更早。 服务器`bound`稍后唤醒`p2.subagent-tools`并为未来阶段发布其工具。 如果第一个回合需要这些工具，应用程序准入必须明确等待。 | p2`p2.subagent-tools`同时声明Harness和服务器子 Agent(`plugins/subagents/worker.ts`)。 它的worker在承认上游相关主机对象(`src/hosts/worker.ts`)之前恢复Harness。 | §§2–4, 6 |
| 10 | 在p3端口中，核心服务于空组成有效的模型注册表。 当worker启动时，可选的models contributor不存在。 | 注册表是可用的，因此仅此缺席不会停放Harness;Harness可以成为`live`。 （A）和（b）都不等待卸载的贡献者。 生成的模型选择或应用程序准入必须报告模型不可用并等待贡献。 注册表发布稍后唤醒该域级等待；它不是缺少提供程序激活失败。 | p2在Harness的Durable开启器（`src/runtime/worker.ts:serveHarness`）内等待`HarnessConfig`默认条目。 没有模型的贡献,开瓶器不能正常完成. | §§3, 6, 9 |
| 11 | 为SSH配置会话。 Harness的执行开启器发现环境无效或无法打开。 | Harness变成`failed`与它自己的`transient`原因，或`broken`，如果打开器标记错误永久。 仍在准备就绪检查之前的受抚养人将成为`failed`和`waiting`。 在（a）下，这是第一个结果，而不是健康的Harness;在（b）下，加载已经返回，但恢复仍然需要可用的Harness。 效果重试或配置触发的重试可以在以后使其成为`live`；不隐含本地执行回退。 | p2在Harness激活期间打开会话机器并失败而不是静默使用本地机器(`src/runtime/worker.ts`)。 工作程序启动失败将显示出来，可能需要显式重试(`src/runtime/server.ts`)。 | §§2–3, 6, 11 |
| 12 | 提示在其初始本地指令文件读取完成之前变为活动状态。 用户立即发送第一条消息。 | Prompt的引用可以是`live`，而其文件加载工作仍在继续。 在（a）下，它的输入门贡献存在于正常的本地第一通完成之前；门仍然控制何时本地输入可以进行。 根据(b)项，申请必须确保在承认投入之前存在贡献。 该模型不会将后台文件加载变成主机范围的障碍。 | p2贡献InputGates并在其提示部分等待初始本地加载;远程指令故意在后台加载（`plugins/prompt/worker.ts`）。 对象准备就绪已经不同于指令准备就绪。 | §§3, 6, 9 |
| 13 | 搜索仅启动存档会话工作程序以重建其历史索引。 索引器需要执行长扫描。 | 一旦SearchFeed和Harness可用，索引器将变为`live`，即使其`scanned`状态为false。 (A)和(b)都将扫描完成留给显式IndexScan操作。 Archived-worker应用程序保持Harness调度暂停，等待扫描结果，然后停止worker。 启动报告不会复盖该恢复策略。 | p2传递`resume:false`用于仅存档索引启动，公开`IndexScan.scanned`，并在重建后停止存档工作线程（`plugins/search/server.ts`，`plugins/search/worker.ts`，`src/hosts/worker.ts`）。 | §§3, 6 |
| 14 | Worker启动后，一个选项卡将打开一个大目录的Workspace。 它的文件系统观察程序初始化速度很慢。 | 按需工作区参考是`loading`，直到后端可用，然后是`live`。 它的背景watch可能仍在启动。 两个barrier选项都不会等待每个未来的工作区视图或目录监视；需要完整初始扫描的组件必须使用显式域就绪。 | p2在安装可能缓慢的观察程序（`plugins/workspace/worker.ts`）之前故意返回工作区后端。 这项工作不是一个通用的worker-start先决条件。 | §§3, 6 |
| 15 | 工人恢复可以立即恢复的持久工作。 没有新的聊天。发送呼叫发生，因此没有呼入-输入门拦截它。 | Harness打开时暂停调度，并且可以在所有启动贡献者之前成为`live`。 在（a）项下，基本代码在第一次通过报告和所需的应用程序检查后恢复;在（b）项下，基本代码必须等待等效结果本身。 新消息上的输入门不保护此重播。 每个阶段引脚的贡献存在时，该阶段开始。 | p2显式调用Harness。`host.ready()`(`src/hosts/worker.ts`)之前恢复。 它的Durable注册表适配器快照每个阶段/版本的扩展表（`src/runtime/durable.ts`）。 | §§6, 9 |
| 16 | 先前加载的web选项卡在服务器脱机时启动。 其本地UI方面可以呈现脱机shell。 | 发布选项卡的本地方面不需要服务器。 远程引用将`loading`保留在不存在的路径上。 在（a）下，远程拦截器可以算作停放的第一个结果;在（b）下，声明发布直接返回。 Shell呈现，后来的连接加上`bound`消息使受影响的视图成为`live`。 | p2在facet安装之前开始重新连接，并在不等待整个主机就绪承诺（`src/hosts/web/main.tsx`）的情况下做出反应。 在加载页面后，它已经支持脱机shell。 | §§1–2, 6 |
| 17 | TUI候选在其发射器激活BridgeLink之前加载。 启动UI对象声明服务器引用，其传出帧被缓冲。 | 引用在远程依赖项上保持`loading`。 在（a）项下，远程等待是停放的第一个结果，因此候选人准备可以完成;在（b）项下，单独发布完成。 启动器激活刷新帧，`bound`唤醒UI对象。 不要将此依赖项声明替换为自己的本机开启器，该开启器无限期地等待启动器激活。 | p2的setupTui等待小平面加载，而BridgeLink缓冲帧直到`activate`(`src/hosts/tui-worker-runtime.ts`)。 在旧的完全就绪加载规则下添加一个渴望的依赖于远程的主机对象可能会使候选者的准备工作延迟到截止日期。 | §§1, 3, 6, 11 |
| 18 | 一个选项卡启动一个worker，但是当Harness仍在打开时，进程崩溃。 服务器启动替换。 | 该选项卡的聊天引用在丢失的路径和替换启动中保持`loading`。 替换有自己的发布和第一次通过队列;成功绑定使聊天`live`。 （A）和（b）都必须保持传输/启动失败与健康的启动报告不同。 进程管理器可能会出现启动错误，并要求用户重试，而不是永远重试。 | p2记录worker启动失败并具有明确的重试路径；它不会将每次失败的启动视为自动修复对象(`src/runtime/server.ts:SessionHosts`)。 当前下一个路由层独立重试失败的分辨率（`host/route.ts`）。 | §§1–2, 6, 11 |
| 19 | 服务器在worker仍在启动时重新启动。 一个分离的终端主机已经拥有正在运行的PTYs. | 标签看到他们的服务器和工作者引用成为`loading`;新的主机发布并再次绑定它们。 该应用程序可能会在父丢失时阻止旧工作人员，而分离的PTY所有者仍然存在。 旧服务器未完成的第一遍等待设置为关闭（其条目结束）。 新的启动报告不能等待分离的PTYs重新启动。 | P2worker在IPC断开时停止，而终端驱动程序在不杀死分离的PTYs（`src/hosts/worker.ts`，`plugins/terminals/detached.ts`）的情况下分离其套接字。 Current next通过其现有的负载结算路径结算已结束的对象。 | §§1, 6, 10 |
| 20 | V2端口中的启动参与者从本地存储读取密钥配置文档。 商店是活的，但第一个要求的钥匙仍然需要水合作用。 | 贡献者保持`loading`，直到该引脚准备就绪;单独的store-live不会使依赖项可用。 在（a）下，这个本地密钥加载工作仍然是第一遍的一部分，然后贡献者可以成为`live`并在恢复之前发布。 在(b)项下，发布返回的时间较早，因此如果第一个回合需要贡献，应用程序必须等待准备就绪。 | Current next在打开消费者的本机之前以及在其已结算的承诺完成之前加载依赖引脚(`host/attempt.ts:pinKeys`)。 它的激活截止日期目前也限制了这个等待。 这是一个v2端口示例，而不是现有的p2键控API。 | §§3, 6, 11 |

# 场景：引用、持有和调用{#sc-refs lede="Getters, holds, calls, link drops, relays, release and revocation, played through."}

寓言的场景使用p2的名称：`Catalog`和`Hosts`（服务器上的会话插件），`Sessions`（服务器上的
服务器，从worker工具调用），`SessionTransfer`（服务器调用fork的worker类型），`Notes { session }`
（worker类型a选项卡持有），`NoteStore`（worker上的本地），`ForwardStore`（worker上的端口）和`Forwards`
（radius，在服务器上）和`Harness`（host-lifetime，在worker上）。 S是服务器，W1会话s1，T的worker
一个web选项卡。 模式：一个请求在有东西正在进行的地方等待，在没有东西的地方回答；没有一个持有者
需要做的是恢复;一个结束的持有者在任何指数中不留下任何东西.

规则栏引用了工作文件的各节，转载于附录C。

| # | 场景 | 在模型下 | 今天 | 规则 |
| --- | --- | --- | --- | --- |
| 1 | `self.get(NoteStore)`在`Notes { S1 }`的工厂在W1;`NoteStore`服务和激活。 | `Notes`发出它的请求，它绑定到`NoteStore`对象，`Notes`和`loading`。 `NoteStore`上线：一个目标状态改变唤醒`Notes`，它打开它的本土化并上线。 没有计时器运行。 | 同样的等待，以`readyTimeout`为界;过去它`Notes`失败`transient`并后退（`attempt.ts` `waitFor`）。 | §3.1, §3.4, §4 |
| 2 | `self.get(Catalog)`来自W1的`ForwardStore`;父链接向上，S已经发布，`Catalog`在那里服务。 | 请求通过父级（`hostAddress: () => Server()`）;s绑定保持;`bound`到达;`ForwardStore`是`loading`，现在继续生活。 | 同样，在S的整个屏障之后（`Hold.start`等待`pendingLoad`)。 | §1, §2 |
| 3 | 一样，但是S上没有安装`Catalog`的插件。 | S索引"p2下的保持`not_served`。目录"并回答`failed { waiting, not_served }`;`ForwardStore`的参考显示`failed { waiting }`，对象为`failed { waiting, "waiting for p2.catalog: not served" }`。 在服务`Catalog`的s上重新加载重新运行保持：`loading`，`bound`;引用生效，依赖唤醒。 没有退避，没有新的保留。 | 保持被拒绝`broken`;`ForwardStore`失败`transient`并且每1-60s重新保持，每次拒绝（`remote/hold.ts` `#refuse`，`object.ts`退避）。 | §1, §3.1, §4, §5 |
| 4 | 在w1上的`self.get(SessionInfo)`当核心方面缺失时（相同的主机，未提供服务）。 | 请求在W1本身上是未绑定的`not_served`;依赖的parks `failed { waiting }`;服务于类型的重新加载将其绑定并唤醒依赖的。 | `#assertRoute`在工厂中抛出：对象是`broken`，直到`retry()`或重新加载（`host.ts` `reference`）。 | §1, §3.1, §4 |
| 5 | 一个标签的`NotesView`声明`Notes { S1 }`;S路由`Session`，`resolve`分叉W1，W1连接并发布。 | 保持在其路径上的T处等待（`no_link`，而S解析：`loading`），被中继到W1，在那里等待`unpublished`直到W1的设置，然后绑定;`bound`通过中继回来。 `NotesView`一直是`loading`，并开始生活。 | 相同的等待链，每个等待链都以`readyTimeout`为界；一个缓慢的工作线程启动通过它失败了选项卡对象`transient`并轮询。 | §1, §6.2 |
| 6 | `host.get(Notes, { session }, ctx)`从一个选项卡的页面代码，而W1正在启动。 | 当引用为`loading`时，getter等待，直到其`readyTimeout`，然后拒绝原因并释放其请求。 它一到`bound`就解决了。 | 还是一样。 | §8 |
| 7 | 当S不服务`Catalog`时，W1上的`host.get(Catalog, {}, ctx)`。 | 引用在第一个答案变为`failed { waiting }`;getter立即拒绝"不在服务器上服务"（推荐;所有者选择等待）。 | 在被拒绝持有的`failed`之后，也立即拒绝（一个破碎的失败）。 | §8 |
| 8 | 在W1的`load`运行之前，W1上的`host.hold(Catalog, {}, ctx)`。 | 引用立即返回，`loading`（`unpublished`）;W1的发布将其放在父级之上;它在整个生命周期中跟随对象：`loading`，`live`，`failed { waiting }`如果S丢弃插件，`live`在它回来时再次 | 一次返回;放置一次`load`解决（`host.ts` `#hold`比赛`load`）;一个去除结束它为好与`gone`。 | §1, §8, §5 |
| 9 | 本地类型的`host.hold(Missing, {}, ctx)`没有人在这里服务。 | `loading`在发布之前，`failed { waiting, not_served }`在它之后;服务于它的重新加载绑定相同的引用。 | 在`load`之后立即抛出`unavailable`;在`load`之前，一旦解析就会失败破坏的引用。 | §8 |
| 10 | 当模型插件丢失时，`await host.registry(HarnessModels, ctx)`按基本代码。 | 使用`unavailable/undeclared`(`waiting`)立即拒绝;想要等待的代码在对象中声明注册表或持有。 第一个`compose`抛出的服务注册表以相同的方式拒绝（`compose`）。 | 一次性拒绝（切片8构建）。 | §8, §9 |
| 11 | 当父链接关闭时，`ctx.get(Sessions, {})`通过`host.root`（`plugins/sessions/worker.ts`）在工作线程工具内。 | 请求在路径（`no_link`，`loading`）上等待;getter等待到`readyTimeout`;链接回来，路径重新持有，`bound`，getter解析。 当工具调用解决时，请求结束。 | 同(`ctx.ts` `CallContext.get`,`path.ts`重新保持)。 | §1, §8 |
| 12 | 对对象为`loading`的引用调用`notes.add(args, ctx)`（W1z）。 | 调用以自己的`readyTimeout`停放在引用的队列中;`bound`按顺序刷新队列;超过它拒绝`unavailable/park_timeout`的截止日期。 | 同(`host/parked.ts`)。 | §8 |
| 13 | 对`failed { waiting }`引用的调用（插件不在那里）。 | 拒绝一次与事业，没有停车：什么都没有进行。 | 一次拒绝（引用失败）。 | §2, §8 |
| 14 | 当IPC链路下降时已经发送到W1的呼叫。 | 调用失败`unavailable`并且永远不会被重新发送（其结果未知）;引用为`loading`;在下降停放之后进行的调用，直到重新持有的`bound`。 | 同（`consumer.ts`链接关闭）。 | §2, §5 |
| 15 | 父链接下降，而`ForwardStore`停放`loading`上`Catalog`（S重新启动）。 | 请求停留在路径上（`no_link`），`ForwardStore`停留在`loading`;重新连接再次保持它，s回答`loading { attempt }`或`bound`;依赖唤醒状态变化。 等待没有截止日期。 | 依赖保持`loading`直到`readyTimeout`，然后`transient`与退避（审计的选择6）。 | §1, §3.3, §4 |
| 16 | 到W1的路由链路下降，而T通过S的中继保持`Notes { S1 }`。 | 中继向下游发送`loading`，在飞行中拒绝中继呼叫`unavailable`，用路由退避重新解析地址，用保持的请求再次保持上行；`bound`被转发。 该选项卡的家属保持`loading`。 | 相同（`relay.ts`）;路由退避保持不变。 | §1, §4, §11 |
| 17 | 当它对`Notes { S1 }`的持有仍然在W1（`not_served`）处未绑定时，T自己的链接会下降。 | S向上游发送`closed { origin }`;W1丢弃具有原点的索引保持：无泄漏。 T重新连接并重新保持。 | 对于拒绝持有（`provider.ts`原点关闭）也是如此。 | §1, §10 |
| 18 | 当`NotesView`停放在`Notes { S1 }`上时，标签关闭。 | 它的最后一个持有者释放：一个停放的对象立即结束（它不是活的，所以没有`linger`）；它的请求结束，中继的持有被释放上游，索引条目去。 没有什么能保住链子。 | 同(`object.ts` `#idle`)。 | §1, §3.5, §10 |
| 19 | `host.revoke({ grant })`当访客在W1上的对象被停放并且其选项卡的持有等待未绑定时。 | 主体的每个请求在每个跳都结束，绑定和未绑定：停放的对象结束`forbidden/revoked`，选项卡为每个保留获取`gone`，子链接关闭。 没有什么能使他们复活;一个新的登录重新举行。 | 绑定对象结束，等待`load`的持有结束（`host.ts` `revokeWaiting`）；拒绝的持有与链接一起释放。 | §10 |
| 20 | 一个没有活的工人：一个标签持有`Notes { S1 }`，但w1上缺少notes插件。 | 未绑定的保持从到达时起在`host.activity.references`中计数，因此supervisor不会在选项卡等待时停止W1;它不在`host.references`中（仅存在列表绑定引用）。 | 拒绝保留不计算在内：工人停止空闲，在下一次保留时重新启动，再次拒绝。 | §10 |
| 21 | S在w1上持有`SessionTransfer` for a fork，而W1的`Harness`停放在模型注册表（未提供服务）上。 | 持有绑定到`SessionTransfer`，其尝试在`Harness`：`loading`，然后是`failed { waiting, "waiting for p2.harness: waiting for registry …" }`，并且消息中的链;S的`ctx.get`立即拒绝它。 在服务于模型插件的W1上重新加载唤醒Harness，然后`SessionTransfer`;后来的`ctx.get`绑定。 | `SessionTransfer`在`readyTimeout`之后失败`transient`，民意调查;S的getter在自己的截止日期拒绝。 | §3.1, §3.4, §8 |
| 22 | `ref.retry()`来自`failed { waiting }`引用上的选项卡重试按钮，其w1上的阻止程序是`broken`（投掷工厂）。 | 重试通过链接（`retry { hold }`）传递到停放的对象，该对象将其传递到其`broken`阻止程序：新尝试;`waiting`阻止程序被传递，`not_served`那些未受影响。 如果拦截器上线，链条就会唤醒。 | `retry`仅到达保持状态的对象；拒绝的保持状态将再次启动。 | §3.7 |
| 23 | 键控引脚：`Notes`引脚`NoteStore`上的`store.drafts.at(key)`;密钥的加载在提供者处失败。 | Pin是一个依赖项：`Notes`和`failed { waiting on p2.note-store.drafts[key] }`;提供者对该成员的重新绑定（重试）唤醒它。 | `dependency_failed`瞬态与退避（`attempt.ts` `pinKeys`）。 | §3, §4 |

# 场景：提供者、版本、注册中心{#sc-providers lede="Plugins missing, added, removed and broken; versions that do not fit; registries and the harness."}

Opus的场景涵盖了提供者方面：缺少的插件，通过重新加载到达的插件，被删除或中断;版本
这符合`accepts`或不符合 accepts；缺少提供者、歪斜版本和最后一个好值的注册表;
`self.follow`在重新启动的Harness上;并重新加载对象自己的代码。 模式：以前是`broken`
或者轮询成为`waiting`，被一个可以修复它的事件唤醒，一个对象自己的代码仍然是唯一的事情
这打破了它。

规则栏引用了工作文件的各节，转载于附录C。

| # | 场景 | 在模型下 | 今天 | 规则 |
| --- | --- | --- | --- | --- |
| 1 | 工人W1没有草稿插件。 聊天（聊天插件，在W1上）声明`self.get(DraftStore)`。 | Chat的请求是未绑定的`not_served`，并在`DraftStore`下建立索引。 聊天是`failed { waiting, "waiting for DraftStore: not served" }`，没有计时器。 一个标签的面板保持聊天显示相同的原因,它的调用立即拒绝. | `#assertRoute`在工厂抛出，所以聊天是`broken`。 只有`ref.retry()`或重新加载恢复它（`host.ts`）。 | §1, §2, §3.1 |
| 2 | 当聊天等待（1）时，重新加载将草稿插件添加到W1。 | 重新加载的提交发布`DraftStore`。 索引唤醒Chat的请求，该请求绑定;DraftStore激活并上线。 聊天离开停车场，打开它的土着人，去生活;面板去`live`。 | 聊天保持`broken`，除非重新加载重试损坏的对象。 | §4, §5 |
| 3 | 服务器S没有模型插件。 在W1上，models插件的host-lifetime ModelRuntime声明`self.get(ModelConfig)`（放置在S上）。 | S保持W1的保持为拒绝，`not_served`。 ModelRuntime是`failed { waiting }`。 W1的`load`将其视为第一个结果（停放在另一台主机上）。 Harness运行，其世代报告"模型不可用"。 | S拒绝`broken`(`remote/hold.ts #refuse`)。 ModelRuntime是`transient`和轮询：每个退避tick（1-60s）使一个新的持有跨越链接，并再次报告，为主机的生活。 | §1, §3, §6.3 |
| 4 | S通过重新加载获取模型插件（3，继续）。 | S的commit重新运行其拒绝的hold并发送`loading { hold, attempt }`，然后发送`bound`。 ModelRuntime唤醒，打开它的本机并为`HarnessModels`做出贡献。 马具的下一代找到了一个模型。 | 下一个退避tick重新持有;恢复等待最多60秒. | §4 |
| 5 | 重新加载从S中删除端口插件。选项卡持有`PortsView`;Radius（live）读取端口贡献的`radius.forwards`注册表。 | PortsView的对象结束，它们的持有变为未绑定的`not_served`：提供程序在绑定的持有上发送`failed`，选项卡显示`failed { waiting }`。 半径得到一个没有端口的表，组成空值并继续工作。 稍后的重新添加会重新运行保留的持有，并再次绑定。 | 持有得到`gone`和引用结束良好（设计§21）。 重新添加无法恢复它们。 | §5, §9 |
| 6 | 重新加载删除W1的文件索引插件。 实时文件对象（文件插件）在本地保存`self.get(FileIndex)`。 | 文件的`Binding`变为未绑定的`not_served`。 文件保持活动状态（R18）。 其成员源保留其最后的值，并通过该引用拒绝与原因调用。 重新添加file-index时，绑定再次绑定，成员按名称（一帧）重新绑定。 | 引用结束`released`;文件永远不能在没有重新启动的情况下再次使用FileIndex。 | §5（本地），§3.10 |
| 7 | Sessions插件更新后，S的目录工厂抛出。 W1的聊天等待目录;选项卡的面板等待聊天。 用户按面板上的重试。 | 目录是`broken`;聊天和面板是`failed { waiting, "waiting for Catalog: …" }`。 重试逐跳传递（T，然后是S的目录，通过W1）并重试目录一次。 如果原因消失（配置是固定的），目录会实时和聊天，然后面板，唤醒。 | 聊天投票通过退避与新的持有. 在面板上重试仅重试仍然被阻止的面板。 | §3.7 |
| 8 | S的EnvManager（envs插件）打开一个SSH连接，因为远程主机离线而失败。 W1的环境对象等待S的env视图，后者等待EnvManager。 | 只有EnvManager后退（`transient`，它自己的`retryAt`）。 它的依赖者是`failed { waiting }`，没有计时器。 当SSH回来时，EnvManager上线，链按顺序唤醒。 一个`host.get`在一个依赖的拒绝一次（它是`waiting`）；一个持有只是显示它。 | 每个级别都运行自己的1-60秒退避，并在每个时间点重新持有整个链接。 | §3.1, §3.3, §8 |
| 9 | 终端插件的重新加载重新启动S的TerminalService（本地：终端主机进程D）。 终端{会话}对象是活的并依赖于它. | 本机重新启动如§21：新的呼叫停放，而它是`loading`;运行呼叫流失;当地人关闭与原因`reload`;工厂运行;当地人重新打开。 它的家属住活（R18）;他们的电话停，而它是`loading`。 | 相同;这是设计§21，不变。 | §5（旧呼叫），§3.10 |
| 10 | 当选项卡通过S查看聊天{S1}时，Worker W1崩溃。 | S的中继保持转到它的路径`no_link`，所以标签的引用是`loading`，它的调用停泊，有界。 路由重新解析（路由退避）；新的W1发布，持有的请求绑定，一个新的`bound`到达标签。 | 同样的,除了一个被激活的依赖者在60秒的截止日期之间失败. | §1, §2 |
| 11 | 聊天v1上的一个选项卡与`accepts[1]`满足W1服务聊天v2。 | 检查接受v1;保持通过映射绑定（切片7）。 标签是`live`。 | 同样一次切片7构建`accepts`。 | §1, §5 |
| 12 | 聊天v1上的选项卡满足W1服务聊天v3没有`accepts[1]`。 | 保持是未绑定的`version`，因此选项卡显示`failed { waiting }`（"更新页面"）及其调用拒绝。 该选项卡自己的重新加载会发出新的v3请求并释放旧的请求。 如果W1回滚到v2，旧的保留将再次绑定到位。 | 拒绝`broken`，或`gone`在重新加载下降v1：结束为好。 | §1, §5 |
| 13 | 重新加载到v2的选项卡在W1安装v2时保持聊天。 | W1保持保持`installing`：标签是`loading`和它的呼叫停泊，有界。 W1的install commit重新评估绑定v2的hold。 如果W1的安装被拒绝，则在该端重新评估保留并变为`failed { waiting, version }`。 | 拒绝`broken`（`contract_mismatch`）;设计§21的`updating`不建。 | §5 |
| 14 | 一个插件改变了聊天的合同，没有碰撞版本：v1上的一个选项卡（指纹A），V1上的W1（指纹B）。 | 未绑定的`version`（在同一版本不同的指纹），所以`failed { waiting }`。 它不是`broken`：消费者没有做错什么，它的下一次重新加载或固定的提供者会治愈它。 | 拒绝`broken`，`contract_mismatch`。 | §1 |
| 15 | 聊天的重新加载使聊天v4接受v3但放弃v2。 选项卡在v2和v3保持聊天。 | 只有v2持有解除绑定（`version`）。 对象，它的v3持有，文件，工作和当地人留下。 | 设计§21：版本以`gone`结束。 | §5 |
| 16 | S没有web-shell插件。 文件、工件和终端为`Http`提供路由；Agent标记读取`Http`。 | 贡献在表中等待。 Proxy-marker的阅读器在发布后立即解除绑定`not_served`：`failed { waiting }`。 添加web-shell的重新加载服务并组成`Http`，索引唤醒读者，并上线。 | Slice8S3：读取器一次失败`transient`（`unavailable/undeclared`），仅在第一个值时被唤醒。 | §9 |
| 17 | Codemode插件使用`HarnessExtensions`token v3单独重新加载;核心Harness服务于v2。 | Codemode的v3贡献被遗漏并报告（`contribution_refused`）。 捆绑v3的阅读器是未绑定的`version`：`failed { waiting }`。 内核重新加载到v3使其可用，从而唤醒读取器。 | 贡献以同样的方式拒绝;读者是`broken`（S2）。 | §9 |
| 18 | Core单独重新加载，以`accepts[2]`（贡献和价值）服务`HarnessExtensions` v3。 | v2贡献每个值调整一次；v2读取器得到每个组合映射一次的组合。 V1（无映射）的阅读器是`failed { waiting, version }`。 | 相同，除了v1阅读器是`broken`（S2）。 | §9 |
| 19 | Harness的`HarnessExtensions` compose抛出第一个组合（所有者错误）。 | 注册表已提供服务，但没有可用的值，因此Harness的请求是未绑定的`compose`:`failed { waiting }`。 障碍计算其第一个结果。 修复compose的重新加载使值可用，Harness唤醒并激活。 | S3：Harness一次失败`transient`，在第一个好值唤醒。 | §1, §9 |
| 20 | Codemode将其沙箱（本机）贡献给`HarnessExtensions`。 后来另一个贡献者的条目使compose throw，然后codemode重新启动。 | 当compose抛出时，`.value`保留了最后一个好的构图。 当codemode的贡献离开时，最后一个好的值被删除（它持有关闭的沙箱），并且`.value`抛出，直到compose再次成功。 没有读者被交给一个封闭的本地。 | 切片8保持最后一个好的值，所以读者可以使用封闭的沙箱。 | §9 |
| 21 | 成绩单（在W1上）通过`Harnesses.value.observeConversation(...)`跟随Harness并声明`retryOn(Harnesses)`。 Harness的Session失败，Harness对象重新启动。 | `self.follow`是成绩单自己的步骤：S1结束观察者`failed`，因此成绩单失败`transient`（自己的退避）。 当新的Harness贡献时，`retryOn`唤醒它，它连接到新的Harness并获得一个新的框架。 | 相同（切片8S1和`retryOn`）;由模型不变。 | §3（后续），§3.8 |
| 22 | 重新加载聊天交换现场聊天(没有当地人). 它的新工厂增加了一个`self.get(Sharing)`，共享插件缺席。 | 业主项目4,推荐:聊天停泊. 它的持有者看到`failed { waiting, "waiting for Sharing: not served" }`，它的调用拒绝，直到共享出现。 替代方案保留旧代码，直到依赖关系解决为止。 | 未构建（切片7）;设计§21交换对象并打开其门。 | §3.9, §13.4 |
| 23 | 聊天停在DraftStore（1）上。 聊天重新加载不再需要DraftStore的代码。 | 一次切换：新尝试的请求首先绑定，然后释放旧的请求。 聊天激活新代码并上线;旧的`not_served`索引条目消失。 | 未构建;今天通过重新加载（slice7计划）重试一个破碎的聊天。 | §3.9 |
| 24 | 当ModelRuntime停靠在S的ModelConfig（3）上时，重新加载将从W1中删除模型插件。 | ModelRuntime（host-lifetime）以其插件结束。 它的请求结束，W1在S的拒绝持有被释放（A `release`）。 没有什么停留等待。 | 类型的对象结束（§21），其退避轮询随之停止。 | §3.5, §1 |

# 场景：推出和循环{#sc-rollout lede="Delayed facets across hosts, rollout windows, chains over three hosts, and the probe at work."}

Sol的场景涵盖了主机运行不同代码的窗口：服务器方面在其工作器方面之前，以及
反向，比服务器更旧或更新的选项卡，排队、暂存或拒绝的安装，一种在主机之间移动的类型
种类；然后链跨三个主机，钻石和戒指，探针自己的角落案件和一个伪造的探针。 第20排是一个
第三轮案件与前一份草案相抵触；修正该草案的规则在第八章中。
不适合是一个等待发布的请求，而不是一个结束它的错误；一个安装只回答它自己的问题
主机;并且通过其边缘关闭它的尝试找到一个循环。

规则栏引用了工作文件的各节，转载于附录C。

| # | 场景 | 在模型下 | 今天 | 规则 |
| --- | --- | --- | --- | --- |
| 1 | 模型插件的服务器方面首先升级。 浏览器和TUI模型选择器仍然使用其旧的模型合同，这是新的提供者接受的。 | 它们的引用仍然可以通过旧版适配器使用。 如果拥有的本机重新启动，受影响的引用将显示`loading`，直到其新绑定准备就绪。 稍后安装新合同的调用者释放其旧请求并发出新请求。 | `host/host.ts:#assertMatch`只接受精确的版本和指纹。 Next中没有构建跨重新加载的Accepted-version服务；p2使用其较旧的集群重新加载运行时。 | §1, §5 |
| 2 | Worker的新搜索方面使SearchIndexer依赖于SearchFeed v2。 服务器仍然服务于v1;它的搜索方面稍后安装。 | SearchFeed的请求是版本不匹配的`failed { waiting }`。 SearchIndexer也是`failed { waiting }`，没有依赖重试计时器。 服务器的稍后发布重新检查请求;SearchFeed变为`live`并唤醒索引器。 | 远程不匹配被拒绝为损坏;其依赖失败瞬态和重试与退避. 请参阅`host/attempt.ts`和`remote/hold.ts`;p2的真正索引器在`plugins/search/worker.ts`中声明此服务器依赖关系。 | §2–5 |
| 3 | 新的web工作区构面在选定工作人员的匹配工作区合同之前到达。 用户在此窗口期间打开工作区面板。 | 面板持有的工作空间引用变为`failed { waiting }`;在推荐的getter规则下，等待的getter拒绝。 旧的worker对象和兼容的读取器不受影响。 安装worker facet会唤醒保留的请求并提供新的绑定。 | 精确匹配拒绝到达客户端；依赖对象可以进入R18退避。 Next还没有安装感知唤醒协议;p2的workspace UI和worker方面位于`plugins/workspace/`中。 | §2, §5, §8 |
| 4 | 当worker升级Workspace并接受其旧版本时，选项卡处于休眠状态。 选项卡重新连接而不更新其代码。 | 保留的请求在其路径关闭时显示`loading`。 重新持有请求选项卡的原始版本，`bound`提供映射的快照，将其返回到`live`。 没有旧的方法索引被解释为新的。 | 路径重新持有在`remote/path.ts`中已经存在，但不相等的版本在`host/host.ts`中仍然失败。 重新加载时间适配器是slice7工作。 | §1, §5 |
| 5 | 服务器发布一个新的模型合同，而不接受旧的TUI版本。 TUI启动器稍后下载其替换捆绑包。 | 旧的TUI请求保持不变，但显示`failed { waiting }`。 旧的运行时会在启动器交换worker时释放它。 替换运行时发出新版本请求，并且可以成为`live`;旧请求不会静默重新标记。 | 在`hosts/tui-client.ts`中，TUI捆绑和交换沙箱工人的p2民意调查。 Next尚未实现重新加载时版本恢复。 | §1, §5, §8 |
| 6 | 当路由从较旧的插件集启动worker时，服务器和选项卡已经使用revision R5。 Worker在加载其当前方面之前进行连接。 | 业务请求保留`loading`直到发布或针对已发布的不兼容代码显示`failed { waiting }`。 加载程序安装所需的代码集，而不等待激活。 发布然后重新检查等待请求和实际对象激活;路由在承认其链接之前不能等待worker的激活屏障。 | p2通过WorkerInit发送选定的worker facets，并使用单独的control-ready序列。 接下来是`host/host.ts:load`和`remote/hold.ts:start`中描述的发布/激活准入死锁。 | §1, §5–6 |
| 7 | 选项卡将在工作人员的匹配安装排队但尚未启动时安装新的工作区代码。 | 老工人回答`failed { waiting }`，而不是`loading`仅仅是因为另一台主机知道计划升级。 持有的引用存活;getter拒绝。 Worker自己的安装和它的完成重新评估请求，因此它以后可以成为`live`。 | Next没有修订/安装状态处理;它返回精确匹配失败。 模型故意接受此rollout-window blip，而不是将修订字段添加到不匹配消息。 | §2, §5, §8 |
| 8 | 工人的搜索方面阶段一个新的合同，因此一个不兼容的请求被认为是安装。 暂存失败，旧的搜索代码仍然发布。 | 在安装过程中，请求是`loading`。 拒绝是一个安装结束事件，即使没有发布，所以请求是检查旧的提供程序，并成为`failed { waiting }`剩余的不匹配。 它的getter拒绝而不是永远等待不会发生的提交。 | Next没有安装程序。 当准备失败时，p2的`hosts/server.ts:performReload`通过不同的重新加载协议保留已发布的代码和捆绑包。 | §4–5, §8 |
| 9 | Worker自己的envs facet安装在需要新代码集功能时被拒绝。 其他地方准备就绪的提供程序无法修复被拒绝的本地安装。 | 由worker自己拒绝的安装阻止的请求会及时失败，并说明原因。 已发布的旧代码不会被半安装的新代码替换。 需要稍后成功的本地安装或显式重试；等待远程激活不是安装策略。 | Next没有自己安装状态。 设计§21指定提示自己-拒绝规则;p2报告重新加载拒绝，同时保留其先前的选择。 | §5 |
| 10 | Worker ports工具构面添加在server ports构面之前。 该工具已成功注册，但第一次调用使用`ctx.get`查找服务器端口。 | 工具所有者仍然是`live`：这是一个调用时查找，而不是一个声明的工厂依赖项。 缺少的端口请求是`failed { waiting }`，因此调用报告不可用，其调用范围请求结束。 在服务器方面发布后，稍后的调用可以获取活动端口对象。 | 这就是`plugins/ports/worker.ts`声明工具的方式：它的回调执行`ctx.get(Ports)`。 Next的远程查找当前收到一个损坏的拒绝;没有构建提供程序-发布恢复。 | §1–3, §5, §8 |
| 11 | 服务器首先删除端口，而旧的工作线程工具代码和旧的浏览器端口工作表保持加载状态。 Worker和浏览器方面随后更新。 | 浏览器持有的请求变为`failed { waiting }`而不会永久结束。 普通的活工人所有者保持`live`；他们的下一个端口查找失败，而提供者不在。 更新这些使用者将删除过时的表面，或者更高版本的提供程序发布可以恢复仍然保留的请求。 | 当外批消费者仍然持有已删除类型（`hosts/server.ts:refuseHeldRemoval`）时，p2通常拒绝删除。 Next的目标设计最初结束了removed-type引用；retained-request行为是新的。 | §3.10, §5 |
| 12 | 注释（会话=7）从服务器方面移动到工作程序方面。 旧的选项卡仍然计算服务器地址;新选项卡计算worker7。 | 旧的请求停留在旧的地址并显示`failed { waiting }`;在worker上发布注释不能在那里唤醒它。 新选项卡路由到worker7，可以成为`live`。 更新旧的使用者会计算一个新地址并创建一个新的请求；模型不会添加重定向。 | 放置已经由调用者计算，并由`host/placement.ts`中的提供者检查。 Next没有重定位重新加载实现。 | §1, §5 |
| 13 | Worker1仍然为其自己的会话提供Notes v1。 它的新代码请求放置在worker2上的Notes v2，它已经为v2服务。 | 分辨率在检查其版本之前选择worker2。 请求可以变成`live`，而无需等待worker1的无关注册升级。 Worker2的`bound`唤醒任何依赖于该请求的等待。 | `host/host.ts:#assertRoute`在`Placement.reference`之前检查一个同名的本地注册，所以worker1的v1可以错误地拒绝这个v2请求。 | §1 |
| 14 | Models插件的服务器方面现在更新，但worker方面几小时后更新。 每个主机都有自己的本机模型注册表和兼容的本地贡献者。 | 每个主机组成自己的表，其本地消费者可以保持`live`。 Worker不会等待服务器的注册表修订：本机注册表是主机本地的。 只有在这些方面之间使用的实际远程对象协定才会创建跨主机版本等待。 | p2还具有独立的服务器ModelConfig和WorkerModels资源（`plugins/models/server.ts`，`worker.ts`）。 Next的注册表适配器已经处理本地阅读器/贡献者版本;原子注册表替换没有构建。 | §5, §9 |
| 15 | 选项卡面板依赖于worker SessionView，它依赖于服务器目录视图。 目录的新方面最后到达。 | 目录的缺失请求是`failed { waiting }`;SessionView和Panel显示与最近的阻止程序和根本原因一起等待。 服务器发布绑定目录并使其成为`live`。 它的状态更改唤醒SessionView;该提供者的`bound`然后唤醒Panel，没有依赖的退避循环。 | R18保留依赖项引用，但暂时失败依赖项并使用身份退避。 `host/object.ts:dependencyLive`已经跳过实时事件的退避；缺少基于注册的恢复。 | §1–4 |
| 16 | 服务器摘要等待两个工作程序的视图。 这两个视图都到达服务器上的共享本地目录库，该目录库不存在自己所需的提供者：钻石，而不是周期。 | CatalogStore是`failed { waiting }`，等待通过视图传播到Summary。 探测到达公共存储，但其不可用请求没有目标尝试，也没有返回汇总的边缘。 它不能报告`invalid/cycle`;稍后添加缺少的提供者会唤醒链。 | 当前的本地等待边遍历和可信激活链将周期与共享依赖关系区分开来。 依赖失败仍然使用R18的瞬态/退避路径（`host/object.ts`，`host/attempt.ts`）。 | §3–4, §7 |
| 17 | 受信任的服务器/工作者链接上的三十三个对象尝试形成一个环并一起开始。 每个引用解析到该环中的下一个尝试。 | 所有参与者保持预激活，显示`loading`或根据他们的阻滞剂等待。 使用答案（A），在`readyTimeout`之后，跨链接等待的尝试超时，用退避重试，以及稍后尝试的激活链找到环。 用答案（B）：边缘关闭环的尝试最后开始搜索;它返回，沿着其记录路径的检查返回，发起者失败`broken invalid/cycle`;传播打破了其他人和依赖者离开环。 探针携带33跳的踪迹;没有盖帽削减它。 | 并发的跨主机周期可以逃避固定的激活链，并依赖于readyTimeout/backoff。 `host/object.ts:assertNoCycle`和design§6记录了该限制;next没有探针。 | §3.1, §7 |
| 18 | 当一个worker重新加载其facet并删除其传出依赖项时，正在确认环，修复环。 一些探测器的返回已经在飞行中. | 随着答案（B）：新的尝试有新的id，过时的目标id被丢弃。 如果检查在修复之前通过，则报告环（检查开始时存在）;如果修复首先出现，则检查在更换的尝试中死亡，并且没有报告任何内容。 因此，未更改的尝试可能成为`broken invalid/cycle`，需要`ref.retry()`或他们自己的插件重新加载;单独的提供者准备状态不会重试损坏的对象。 | Next没有探测或重新加载实现。 中断的循环故障已经需要重试，`host/object.ts:retry`开始另一次尝试。 | §3.6–9, §7 |
| 19 | 恶意选项卡学习工作程序尝试id，并通过服务器中继发送伪造的探测，将该尝试命名为其发起者。 | 使用答案（B）：服务器会丢弃探测器，因为它在任何转发之前到达子链接。 Worker对象和合法引用保持其状态。 子链接永远不会携带周期证据。 | 今天没有探测信息。 `remote/provider.ts`已经将激活链从不受信任的持有中剥离，而不是信任孩子声明祖先。 | §7.2 |
| 20 | A→B→C等待C到A的返回路径断开。 在重新连接使C→a成为已知边缘之前，六十五个不相关的起始轮通过C。 | 答案（B）：在第3轮对第3轮的比赛中找到（C本可以把每一轮都赶出赛场）。 在模型下，重新持有给C一个新的边缘标记，所以C开始自己的搜索;它穿过A和B并返回到C，沿着其路径的检查确认，C失败`broken invalid/cycle`。 外国回合和驱逐不起作用。 | 当前重新保持携带一个激活链（`remote/remote-object.ts:attach`），它可以检测到一个新可达的小环；否则依赖期限仍然是它的回退。 今天不存在探测轮缓存。 | §7.2–3 |

# 开放问题{.epilogue lede="What the owner decides, and what slice 7's spec must still pin down."}

该模型将"提供者不在那里"的五个答案替换为一个：请求停留，依赖的停泊，一个
事件唤醒它。 它用一个只持续同步设置的门结束启动死锁，用一个探针找到周期
而不是一个截止日期（或者，如果所有者愿意，一个缩小的截止日期），并且只在没有事件可以存在的地方保留计时器。 四位评论员演奏了超过300
针对五个草稿的场景;在这一个之前的章节中的目录是一个选择。

## 业主的决定

1. **障碍**（第六章）：（a）Chord的`load`等待主机生存期对象的第一个结果,
   使用local-blocker规则;或(b)`load`在发布后解析，应用程序读取`host.startup`。
   推荐（a）;Astra，Opus和Sol为（a），寓言为（b）。
2. **`waiting`上的Getters**（第九章）：立即拒绝（推荐）或等待`readyTimeout`。
3. **`waiting`作为原因种类**（第三章）：一种新的种类（推荐；作品，寓言），`transient`没有`retryAt`
   (Astra)，或具有诊断(Sol)的`loading`。
4. **一个纯粹的交换，它的新工厂需要一个不存在的依赖：**对象停泊（它的门关闭，它的
   持者看到`loading`或`failed { waiting }`，调用park或reject;recommended），或者它停留在旧代码上，直到
   依赖关系解析（旧代码和新代码将重叠而不绑定，与§21的"主机在R或R−1"相反）。
5. **最后一个好的价值**（第十章）：只有当它的每一个贡献仍然在表中时才保留
   （推荐；阿斯特拉），或按照第8片的决定保存，注册处的当地人通过其所有者查看使用情况
   (溶胶)。
6. **跨主机循环**（第八章）：（B）探测，（B1）只发送探测的重新搜索退避
   （推荐）或（B2）一个没有计时器的完整搜索生命周期；或（A）切片4b决定缩小到一个
   截止日期，它再次轮询跨主机的链，错过了等待尝试的环，并在没有
   找到它的周期。

## 切片7的规格

- 测试列表：启动死锁解决没有`readyTimeout`;一个早期的持有放在这里，而不是通过
  父；删除-然后-服务与一个活的依赖的呼叫恢复；一个1,000持有的发布波在窗口下;
  长环上的探针，钻石，边缘变化，重新加载，继电器，重新连接和锻造探针;停放的GC
  顶部发布后的三级链；每个索引条目在发布、撤销和链接丢失后都消失了。
- `Binding`的本地重新绑定（成员源、键控引脚、停放的呼叫、存在）和活的解除绑定
  保持在流量控制下，两个与他们的比赛测试。
- 电线：`failed`原因模式中的`waiting`，`loading`和`failed`上的尝试id，`probe`消息，
  固定列表;`PROTOCOL_VERSION`保持1直到p3出货。
- 附录A中列出的设计更改，折叠成`design.md`和决策日志，与
  业主的决定。

# {.appendix}有什么变化

| 哪里 | 今天 | 在模型下 |
| --- | --- | --- |
| R18,激活 | 没有在`readyTimeout`内生效的依赖项会使依赖项`transient`失效；退避1到60s | 没有计时器的依赖停泊；当依赖失败时`failed { waiting }`；在依赖的每个状态变化时唤醒；在停靠时暂停截止日期 |
| R18，边界 | "活"意味着每个依赖项在激活结束时都是活的 | 依赖关系检查是边界：在它之后，离开`live`的依赖关系被视为在live之后 |
| 缺失的`local`类型的`self.get` | 投进工厂：`broken` | 未绑定的`not_served`：`failed { waiting }`，由提供它的出版物唤醒 |
| 提供程序无法提供的远程保留 | 拒绝`broken`;通过退避的依赖民意调查 | 拒绝并保存在提供商处，在其发布时重新运行;`failed { waiting }` |
| 设计§3，目的地 | "在这里服务"决定"在这里";`placement`在`remote()`上可选 | 地址决定;每个远程类型声明其`hostAddress`，从`placement`重命名（所有者，2026-10-29） |
| 启动障碍，`pendingLoad` | 等待所有`load` | 只等待发布;障碍是（a）或（b） |
| S2，比其提供程序更新的注册表读取器 | `broken` | `failed { waiting, version }` |
| S3，没有值的注册表 | `transient`，仅在第一个值唤醒 | `failed { waiting }`，每次转换到可用时都会被唤醒 |
| 第8片，最后的好价值 | 每当`compose`抛出 | 只有当它的每一个贡献仍然在表中时，它才被保存下来 |
| 设计§6，循环 | 在一个主机上散步，跨主机链，在截止日期前记录的差距 | 在主机之间同时启动的差距：（A）一个缩小的截止日期，或（B）一个探测：每个边缘变化的搜索，沿着记录的路径的检查，边缘标记，`dead`通知 |
| 设计§7,`host.hold` | 在`load`之后抛出缺失的本地类型 | 始终返回引用 |
| 设计§7，getters | 等待每一个失败到`readyTimeout`，拒绝`broken` | 通过`loading`和`transient`等待；在`waiting`和`broken`上一次性拒绝 |
| 设计§21，移除 | `gone`给每个持有者 | `failed { waiting, not_served }`;当名称被服务时，请求再次绑定 |
| 设计§21，一个下降的版本 | `contract_mismatch`，决赛 | 只有该版本的请求解除绑定；对象保持不变 |
| 设计§21，推出 | 带有修订字段和截止日期的`updating` | 每个主机都知道自己的安装；`installing`在安装结束时重新评估；安装从不等待激活 |
| `FailureCause` | `transient`, `broken` | 添加`waiting` |
| 电线 |  | `failed`;`waiting`;`loading`和`failed`上的尝试id;带（B），一条新消息，`probe`（`search`，`check`，`dead`） |
| 不变 |  | 对象自己的代码重新加载（§21）；r18后活；`retryOn`外停车；`self.follow`的R4；调用窗口和流控制；撤销的语义；没有客户端提供程序 |

# 词汇表{.appendix}

**尝试：**一个尝试激活一个对象：它的工厂，请求，本地；它自己的id自模型。 **绑定：**a
请求指向这里的对象或保持路径. **依赖：**一个请求，一个尝试需要活在它之前
可能会上线（`self.get`，`self.registry`，一个键控引脚）。 **依赖性检查：**所有尝试的时刻
依赖关系是活的;在它之后，尝试运行自己的步骤。 **边缘生成：**一个等待边缘的数字，由其递增
每当请求重新绑定时，源。 **第一个结果：**一个对象是活的，由于它自己的原因失败了，或者没有本地的停放
阻滞剂仍在其第一次尝试。 **持有人：**谁提出了一个要求，独自结束它。 **停放：**尝试
等待依赖，没有计时器。 **探测：**行走的消息等待边找到周期：一个`search`，然后沿着记录的路径一个`check`。 **出版:**
主机使其方面的声明可见：`load`的设置，重新加载的提交，安装的提交。 **拒绝：**a
没有授权或无效参数的请求;从不索引. **请求：**引用代表什么：类型或
注册表，params，主体，版本。 **回合：**一次搜索的数量，每次尝试从一个计数器。 **已看到的集：**最新的圆数a
尝试已转发，每个发起者（最多256）。 **未绑定：**目前没有提供程序的请求，有原因（`unpublished`，`not_served`,
`version`，`compose`，`installing`，无链接）。 **等待：**不是对象自己的失败的原因，由唤醒
一个事件。 **等待边缘：**等待另一次尝试的停放尝试。 **唤醒：**使解析器看起来的事件
应再次请求。

# 工作文件{.appendix}

审稿人检查的提案，`/tmp/model/model.md`，草案4。 它的部分编号是
场景目录引用。

状态：建议业主，没有决定。 内置切片7与重新加载和推出. 资料来源：业主指示
（"停泊直到解决";"本地和远程分辨率之间没有区别：链接就像一个插件
卸载"），评论（`/tmp/dep-mechanism-*.md`，`/tmp/dep-graph-*.md`，`/tmp/barrier-*.md`,
`/tmp/model/review{1,2}-*.md`)，代码在pi `358f7d46a`。 **所有者**标志着一个开放的决定。

草案7（第6轮）：（A）也在没有找到周期的情况下按步重试（寓言）；探测器在
被抑制的搜索成为(B1)仅探针的重新搜索退避(推荐)和(B2)完全之间的选择
搜索生命周期没有计时器，因为`dead`通知单独需要恢复状态，驱逐可能不会下降（Astra，Sol）。
原因按唤醒值（Opus）进行比较。
第7轮：返回的搜索被接受，而它的发起者被停放，无论它的回合（阿斯特拉：重新搜索不能
使正在进行的搜索无效）；检测是最终的，而不是在一个退避期内；本地步行停留（Opus）。

草案6（第5轮）：跨主机的周期成为所有者在（A）所有者的切片4b决定（同时）之间的选择
跨主机开始超时，没有探测消息），缩小到一个截止日期，以及（B）探测，用edge完成
token，没有重新访问，`dead`通知回发起者（阿斯特拉：一个默默死亡的支票可能会失去唯一的
dedupe幸存下来的搜索）。 （A）结果要么再次跨主机轮询链，要么错过`waiting`的环
尝试,因此建议(B),等待其审查。

草案5（第4轮，索尔的幻影周期）：第二轮被沿着记录的轨迹的检查所取代。
`(attempt, edge generation)`跳跃;一个报告的环存在在一个时刻;探针增长与他们的路径。

第4轮后的草案4（仅探测）：每次尝试的圆号，仅在比存储的圆号更新时转发；探测
在父链接和路由链接上被尊重，在子链接上被放弃；在最终稳定的图表下表示的完整性；
修复警告扩大到任何并行边缘删除；新的边缘生成重置确认；有界显示
小径。

草案4更改（第3轮）：探测器在每个新的或更改的等待边缘开始新的一轮（一个环在最后关闭）
edge，其来源找到它），每个发起者保留一个看到的条目，只接受它的当前回合，并声明它的
成本诚实;每个主机从不受信任的链接丢弃探针;本地转发是迭代的;没有放置远程
当主机的第一个父链接连接时，将重新放置请求；在第一个结果之前结束的队列对象
解决了障碍;最后一个好的细化是为业主标记的.

草案3更改（第2轮）：没有放置的远程类型保留今天的后备（这里如果服务，否则父）;
水化停留在停车前；没有复制`retryAt`；依赖`ended`打破依赖；重新加载的切换
在释放旧的请求之前绑定新的请求；重试只传递给`broken`和`transient`阻塞器，每个请求一次
操作；`installing`在每次安装结束时重新评估（提交或拒绝）；注册表的最后一个好值下降了
当它的一个贡献者离开时;具有圆形id的探针，有界看到的集合，边缘生成触发器，尝试
每个非实时应答上的ids和中继从不受信任的链接中删除探测；一个循环机制，本地和远程。

## 0. 问题出在哪里

同样的情况，"我需要的不在那里"，今天有五个结果，只取决于它是如何宣布的:

| 声明为 | 供应商失踪 | 今天 |
| --- | --- | --- |
| `self.get(LocalType)` | 没有任何方面服务它 | `self.get`抛出，工厂抛出：`broken` |
| `self.get(RemoteType)` | 工人不为它服务 | 持有被拒绝`broken`;依赖`transient`，轮询1-60s。 |
| `self.registry(R)` | 没有供应商 | `transient`，只在R的第一个值唤醒 |
| `self.registry(R)`，阅读器更新 |  | `broken` |
| 重新加载删除类型 |  | 持有者获得`gone`：永远结束 |

并且启动屏障在两个主机（Sol，`/tmp/dep-graph-sol-barrier.log`）之间死锁了一个无环图：S's eager
A需要W的B，B需要S的C;W的hold for C等待S的整个`load`，等待A.只有`readyTimeout`结束它。

## 1. 请求和一个解析器

-**请求**是引用所代表的：类型（或注册表）、params、主体、消费者的合同版本。
  它的持有者使它并拥有它：尝试（`self.get`，`self.registry`，键控引脚），呼叫（`ctx.get`），外部
  码(`host.get`,`host.hold`,`host.registry`)，一个链路的对等体(`hold`)。 **只有当它的持有人结束它时，它才结束**（
  尝试结束，调用解决，`release()`，getter放弃，对等体的链接或源关闭，撤销，
  持有主机关闭），永远不会因为它的提供者丢失，消失或不适合。
-**目的地地址**（第1轮）：`local`类型到这里；`remote`类型到其地址
  `hostAddress`（从消费者自己的合同计算）给出：这里如果是这个主机的地址，是否服务
  在这里或没有，其他在路线上的那种或父（设计§3）。 每个`remote`类型声明
  它的`hostAddress`（所有者，2026-10-29：slice3a的可选`placement`被删除并重命名字段，并与它一起回退"here if
  服务，否则父"及其在第一父链接处的重新放置）。 到达非此主机地址的保留将被中继或
  拒绝（`invalid/host_address`）就像今天一样;继电器永远不会捕获保持，因为它提供相同的名称。
-**然后选择的提供者被检查**（服务，版本或接受的版本和指纹，`authorize`，
  提供商自己的主机地址检查）。 版本检查从不查看其他地方的同名注册。
-**出版门：**在主机第一个之前向该主机提出或到达其链接的请求
  出版物（§6）尚未放置;它显示`loading`并由出版物放置。 大门只适用于
  同步设置，从不用于激活，因此它不能死锁。
-**检查结果:**

| 检查发现 | 请求 |
| --- | --- |
| 合适的供应商 | 绑定（到这里的对象，或路径上的保持） |
| 尚未出版 | 未绑定`unpublished`:`loading` |
| 没有人在它的地址上提供这个名字 | 未绑定`not_served`:`failed { waiting }` |
| 没有合适的版本，在同一版本上不同的指纹，提供者在其他地方计算的主机地址（代码歪斜） | 未绑定`version`:`failed { waiting }` |
| 注册表服务，但它的第一个`compose`（或读者的版本映射）抛出 | 未绑定`compose`:`failed { waiting }` |
| 提供程序主机正在安装修订，保留不适合其当前代码 | 在提供者处未绑定的`installing`：`loading` |
| 路径没有链接（一个下降，一个路由解析） | 在路径上：`loading` |
| `authorize`拒绝，无效params | `failed { broken, forbidden \| invalid }`，就像今天一样，从来没有索引过 |

  等待名称的未绑定原因（`unpublished`，`not_served`，`version`，`compose`）在其下编入索引
  决定它们的主机：本地请求的使用者主机；到达的保留的提供者主机
  通过一个链接（它已经保留了拒绝的持有：`remote/hold.ts`）。 `installing`是provider主机自己的,
  在安装结束时重新评估；`no_link`位于路径上，下一个链接再次保存它。 索引删除
  当其请求结束时进入;GC-tested。

## 2. 国家

`ref.state`保持其四种;`FailureCause`获得一种，`waiting`:

```ts
type RefState =
  | { kind: "loading" }
  | { kind: "live" }
  | { kind: "failed"; cause: FailureCause; retryAt: number | undefined }
  | { kind: "ended"; error: ChordError };

type FailureCause =
  | { kind: "transient"; error: ChordError }   // the object's own effect failed (an open, a follow): backoff
  | { kind: "broken"; error: ChordError }      // the object's own code, a cycle, or authority: retry() or a reload
  | { kind: "waiting"; error: ChordError };    // not the object's fault: no provider, no fitting version, a
                                               //   dependency failed; retryAt undefined, woken by an event
```

| 请求是 | `ref.state` | 电话 |
| --- | --- | --- |
| 绑定，其对象激活或停放，没有失败的阻止程序 | `loading` | 停泊，有界 |
| 未绑定的`unpublished`或`installing`，或其路径没有链接 | `loading` | 停泊，有界 |
| 未结合的`not_served`、`version`或`compose` | `failed { waiting }` | 立即拒绝 |
| 绑定，其对象失败 | `failed`与对象的原因，如今天 | 立即拒绝 |
| 绑定，其对象活 | `live` | 跑 |
| 由其持有人终止、撤销或其主机关闭 | `ended` | 拒绝 |

**所有者：**`waiting`作为一种新的原因类型（Opus，寓言;推荐：原因说"不是你的错，一个事件会唤醒
你"和一个UI可以说缺少什么）或没有新的类型：`transient`没有`retryAt`（Astra;今天的电线已经
携带`transient`（没有`retryIn`，`remote-object.ts`），或带有诊断的`loading`（Sol;parks every
为其完整的`readyTimeout`调用缺少的插件）。

## 3. 依赖项：停放，直到它们的依赖项解决

一个**依赖**是一个尝试在上线之前声明和需要的：`self.get`（本地或远程）,
`self.registry`，键控引脚（另一个对象的键控成员上的`at(key)`）。 `self.follow`是尝试自己的步骤（其
attach运行Durable的代码），而不是依赖关系;一个follower在它读取Harness的注册表上声明`retryOn`
通过，或者通过自身的退避恢复。

1. **订单，直到今天为止：**工厂运行；持久的单例水合物（对象的文档，保存）
   跨越尝试）；请求被提出。 尝试是*****而任何依赖不是`live`（水合）:

| 其依赖关系 | 依赖显示 |
| --- | --- |
| 任何`loading`，都没有失败 | `loading` |
| 任何`failed` | `failed { waiting, "waiting for X: <X's cause>" }`,`retryAt` undefined;消息将最近的拦截器和根本原因保留在500个字符的规则内 |
| 一个失败与`invalid/cycle`(一个依赖关闭环) | 具有相同错误的`broken`：它将等待一个永远不会自行愈合的环 |
| 一个`ended`（撤销，或其主机关闭） | 带有该错误的`broken`：请求无法返回;`retry()`或重新加载发出新请求（一个守卫：依赖项仅以其持有者的主体或主机结束，因此依赖项也结束;寓言） |

2. **依赖关系检查是激活边界：**一旦每个依赖关系是`live`，尝试运行它自己的
   步骤（按顺序，跟随附件，成员检查，派生），以自己的`readyTimeout`截止日期为界，以及
   去生活。 在检查后离开`live`的依赖项被视为在live（R18）之后：尝试继续。 这是
   R18的实时对象规则是从检查中应用的，而不是它自己的规则（所有者，2026-10-29：依赖项可以
   在对象生命的任何一点离开;对象保持活动状态，其通过该引用的调用满足其状态）。 所以一个停着的尝试是没有的
   土着人，而打开土着人的尝试永远不会停。
3. **停放时没有计时器：**没有依赖期限，没有退避。 尝试的截止日期在停放时暂停（如
   急切的迁移暂停它）并在预算剩余的情况下恢复。
4. **唤醒，一个规则：**依赖重新评估其任何依赖项的每个状态更改（实时，加载,
   失败，一个新的原因通过价值比较，结束；Opus：否则一个等待尝试的环通过它的原因轮和
   轮），更新它显示的内容;当所有人都活着时，它离开停车场。 这家工厂从不重新运转
   停车时。 唤醒是每个对象合并的，并在导致它们的批处理之后运行；
   尝试自己的步骤或其拆解被记住。
5. **停放时保存：**它的文件（对象的），它的声明和请求，它的印章标记；没有土着人。
   以对象结束（它的最后一个持有者；当它的插件被删除或主机关闭时的主机生存期对象）。
6. **`broken`仅用于对象自己的代码**（一个投掷工厂，一个派生投掷在激活，水合,
   `migrate`，一个文档指纹不匹配，一个`open`（`broken(...)`），**循环**（§7）和**权威**
   （`forbidden`，一个结束的依赖项）。
7. **重试传递：**`failed { waiting }`对象上的`ref.retry()`重试其`broken`和`transient`阻止程序,
   逐跳（现有的`retry`消息通过链接），每次重试操作一次（一个id dedupes钻石）；`waiting`
   阻滞剂传递它;没有别的东西被触及。 `broken`或`transient`对象的重试开始新的尝试，如
   今天。
8. **`retryOn`**根据切片8中的决定唤醒失败的对象（值调用重试`transient`或`broken`对象）;
   当对象被停放`waiting`时，值调用什么也不做：它的依赖性决定。
9. **自己的代码重新加载停放的对象：**其插件的重新加载将停放的尝试替换为新工厂的,
   作为一个切换：新的请求首先发出并绑定，然后释放旧的请求（第2轮，Astra N4：an
   仅由该对象持有的未更改依赖关系不得在两者之间结束;今天的`#activate`之前绑定
   `#releasePrevious`)。
10. **Live后，R18不变：**离开`live`的依赖项离开其依赖项live。

## 4. 唤醒：两个事件

| 活动 | 重新评估 |
| --- | --- |
| **目标更改状态**：依赖项的对象生效、加载、失败、获得新原因或结束；持有的`bound`、`loading`、`failed`也在重新持有新链接后到达 | 与之绑定的请求及其家属（§3.4） |
| **主机上的名称变得可用或安装结束**：发布（`load`的设置、重新加载的提交、安装的提交）服务于类型、注册表、版本；注册表在版本上组合或映射值；安装在没有提交（拒绝）的情况下结束 | 在这些名称下索引的未绑定请求；提供者的`installing`保留；拒绝的保留重新运行其开始并发送`loading`，然后发送`bound`或`failed` |

没有唤醒的新消息类型：`loading`、`bound`、`failed`和`retry`存在。 电线的`failed`承载着新的事业
种`waiting`;`loading`和一个`waiting` `failed`携带探针的提供者尝试id（§7）。

## 5. 删除、版本、推出

-**删除类型的重新加载：**其对象今天结束（本地关闭，原因`end`;调用者立即拒绝;
  （排水）。 它们的请求不会结束：每个请求都成为未绑定的`not_served`，如果以后提交，则再次绑定
  为这个名字服务。
  -**本地：**一个`Binding`，其目标以移除结束，成为未绑定的，并接受第二个`bind`：成员源
    按名称重新绑定（从最后一个值开始的一帧，如重新启动时），键控引脚重新绑定，停放的调用刷新或
    拒绝，存在重新列出。 这是一台新机器。
  -**通过链接：**绑定上的`failed`解除绑定（寓言：一条消息，一条规则；消费者将其应用为
    `#startOver` plus `failed`);提供程序分离持有的源并删除其未发送的待处理操作并排队
    `bound`;已经发送的`bound`/`state`消息的ack插槽一直保持计数，直到它们的`ack`或链接丢失;
    在飞行中的电话被拒绝，并释放他们的插槽一次。
-**停止接受版本的重新加载**仅取消绑定该版本上的请求（`version`）;对象保留
  （它自己的插件的重新加载仍然重新启动它，如果它有本地人，§21）。
-**一个类型移动到另一个主机类型：**请求携带地址它自己的消费者代码计算；旧主机
  回答`not_served`;消费者自己的重新加载发出新请求。 没有重定向。
-**一个消费者，其代码移动到一个新版本**释放其旧的请求，使一个新的（今天）。
-**推出，没有修订字段：**每个主机只知道自己的安装。 安装的提供商主机保持
  持有不适合其当前代码`installing`(`loading`)的代码，并在安装结束时通过其
  承诺或拒绝。 已排队但尚未安装的提供程序主机回答不匹配`failed
  { waiting, version }`直到它的安装提交并唤醒它：最多一个安装的可见昙花一现，接受（Opus）。
  一个安装从不等待激活（一个反向顺序的推出将死锁）；一个主机，它自己的安装是
  拒绝失败其自己的请求一次与原因（设计§21）。 装载机保持自己的职责（所需的
  码集、摘要、序列化安装）。
-**旧调用跨重新加载**遵循§21不变：纯交换允许它们在旧句柄上完成；本机重新启动
  首先排出它们;移除立即拒绝他们的呼叫者并排出处理程序。 电话永远不会怨恨。

## 6. 启动：出版，然后是第一个结果

1. **发布：**`load`运行每个方面的设置，然后在一个批处理中一次发布所有内容（服务类型,
   注册管理机构服务和组成一次，在他们的表中贡献），然后在该批次之后唤醒（§4）。 什么都没有
   在里面激活。
2. **没有超越它的门：**持有和`host.hold`只等待出版，从不等待障碍。 这结束了
   启动死锁：一旦S的设置发布，W对C的持有就会绑定;B上线，然后是A。
3. **障碍**（**所有者：**（a）或（b）;推荐（a），三名四名审稿人）:
   -**(a):**`load`解析此`load`的每个主机生存期对象都有第一个结果:
     `firstOutcome(o) = o.live || o.ownFailure || (o.parked && o.blockers.every((b) => !b.local || firstOutcome(b)))`,
     其中`local`表示在这个主机上执行（这里是一个对象，这里是一个仍在加载的键控引脚），而不是合同的
     善良。 因此，`CodeMode → Harness`等待Harness的结果；在另一个主机或失败的依赖项上等待
     结束第一遍。 每个对象一个`firstOutcome`信号，与依赖项等待的就绪情况分开(Sol),
     计数一次，从不重试重新打开。 队列的一个对象，在其第一个结果（其插件）之前结束
     移除，主机关闭）将其条目设置为已结束；`host.close`将等待的`load`（Astra R3）设置为已结束。
   -**什么（a）承诺：**这个主机上的每个主机生存期对象都进行了第一次尝试，以及这些对象的贡献
     那些活生生的东西在他们的桌子上。 **不是：**将到达的每个工具（停放或缓慢的贡献者，发现的工具
     于`onLive`，MCP;Sol的探针`/tmp/barrier-sol-first-outcome.log`)。 第一回合需要的是p3的显式
     入场检查。
   -**(b):**`load`在发布后解析；Chord增加了`host.startup`，主机生存期的可监视性
     对象的第一个结果及其原因;应用程序决定（寓言）。 同样的跟踪器，等待的应用程序。
   - p2今天恢复其Harness，而无需等待所有主机对象（`apps/p2/src/hosts/worker.ts`），因为其
     需要服务器类型的worker对象只有在`control.ready()`之后才可访问。

## 7. 周期

在一台主机上，循环与今天完全相同：在`self.get`，在激活和停放的等待边缘之后
尝试。 在主机之间，一个持有携带它在（今天）所做的激活链，它找到每个周期。
对象一个接一个地开始。 剩下的是记录的差距（设计§6）：两个主机上的对象，从
同一时刻，需要彼此。 业主于2026-10-24（切片4b评审决定（2））决定这是一个
记录了超时和重试的限制，没有探测消息。 没有超时的依赖期限
更长的存在，所以差距需要两个答案之一（*****）:

-**（A）4b决定，缩小。**一个截止日期停留：一个停留在依赖项上的尝试停留在一个目标链接上
  尝试已被知悉，并且在 `readyTimeout` 之后仍处于激活状态或已暂停，导致 `transient` 失败，并将以回退方式重试；
  它的下一次尝试通常在另一侧和它的链找到循环之后开始。 它的成本决定了
  反对它：目标被*停放*是跨主机链等待丢失插件的常见情况（a
  tab在等待卸载类型的worker对象上的视图），并且这些依赖项将超时并轮询
  同样，就像今天一样，所以"local=remote"不会跨主机持有。 将其缩小到`loading`（不是
  `failed { waiting }`）避免了这一点，但错过了一个真正的环：两台主机上的A和B相互等待，B也在a上
  缺少X;B是`failed { waiting }`，所以A也是;当X出现时，两者彼此保持`failed { waiting }`，具有
  没有最后期限，也没有找到它的链子。 甚至超时也没有找到它的意思（第6轮，寓言）：
  对象的链在创建时是固定的，它的实例id在重试中存活，因此重试尝试发送相同的
  保持相同的链；两个同时启动超时和重试在锁步和永远找不到。
-**（B）探测（推荐）**，下面：没有截止日期，一个新的消息类型，最复杂的规则集
  模特。 五
  审查轮次在前四个草案中的每一个都找到了反例;草案6的版本回答了所有这些，但它
  没有被再次审查，切片7将不得不在截止日期之前用测试来证明它。

### (B)探头

替换holds中的激活链。 在一台主机上，`self.get`行走保持（它是同步和精确的：一个环
在那里没有发现远程边缘，其中（B1）的计时器不运行；Opus，第7轮）；探针服务于
交叉链接。 它也取代了草案1的有界链
草案1的有界链（33的环永远不会被发现，链在32处切割;链保持陈旧的祖先）。 草案5取代
第二轮通过沿记录路径的检查（第4轮，Sol：两轮通过不同的陈旧路径可以报告一个
从未存在过的戒指，`/tmp/model/sol-probe4.log`）。

1. **尝试，边缘，token。**每次尝试都有自己的id（uuidv7每次尝试：重试或重新加载是一个新的
   尝试）。 A**等待边缘**从停放的尝试运行到它等待的停放或激活尝试，通过
   绑定请求（未绑定等待和注册表读取永远不是边缘;它们不是死锁）。 每个边带有一个**边
   token**（第5轮，Astra，Sol）：每次尝试计数器中的一个数字，从不重复使用，在任何一个计数器上用一个新的数字代替
   该边的中断或更改，因此对一个对象的两个请求是两个边：一个新的目标尝试（也是一个
   本地目标的重试，没有重新绑定），绑定或挂起的任何`loading`（中继的上游重新持有）
   包括)、解除绑定、重新绑定、重新连接后重新保持. 一个尝试只停留一个间隔（一个
   通过了它的依赖性检查再也不会（）并且id永远不会被重用。 提供者告诉其消费者他们等待的尝试
   每个非现场答案：`loading { hold, attempt }`和一个`waiting` `failed { hold, cause, attempt }`。
2. **每个边缘变化的搜索。**每当一个停放的尝试得到一个新的边缘或一个新的 token，它开始一个
   搜索：`probe { kind: "search", round, initiator, trail }`沿着它的每个等待边，`round`下一个数字
   尝试保留的计数器，`trail`它跨越的`(attempt, edge token)`跳的列表，从
   发起者自己的。 一个戒指在最后关闭
   边缘，该边缘的源开始搜索找到它。 每批聚结。 在本地调用目标
   尝试，通过队列转发（没有递归）;通过链接消息`probe { hold, to, ... }`，消费者到
   提供程序，通过保持id与来源中继。 **探测在父链路和路由链路上被接受，而在子链路上被丢弃
   链接**（`accept`），无论`trusted`说什么。
3. **转发。**如果`to`不是其当前尝试或未停放，则尝试接收搜索会将其丢弃。 如果
   发起者是自己，搜索返回（4）。 如果尝试已经在跟踪中，它会将其丢弃（不包含启动器的环是
   由其自己的成员搜索发现;Opus）。 否则，它沿着每个等待边缘转发它，附加`(itself, the edge's
   token)`到跟踪，只有当圆号高于它存储的圆号时
   启动器（较旧或相等的轮次被丢弃：启动器取代它们），并存储它。 看到的地图上有一张
   每个发起者的数量，最多256个发起者，并与尝试一起去。
4. **支票。**返回的搜索被接受，而它的发起尝试仍然停留，无论它在哪里
   携带（第7轮，阿斯特拉：重新搜索不能使仍在进行的旧搜索无效）；检查决定。 该
   发起者然后发送`probe { kind: "check", round, trail }`沿着记录的线索：发起者首先验证它自己的跳跃；每个跳跃传递它，只有当它仍然
   该尝试，仍然停放，仍然有记录的边缘 token，指向下一跳的尝试;否则
   检查模具（也适用于`to`不匹配）。 检查按位置跟踪，绕过看到的
   地图。 启动器在检查返回时再次验证其自己的跳。 如果检查返回，启动器失败`broken invalid/cycle`，从跟踪命名为显示的路径,
   今天的传播打破了环上的其他激活对象和依赖者。 5. **没有无声的损失。**Dedupe可以删除一个搜索的副本，而不是一个路径的副本
   后来休息（阿斯特拉，第5轮）;然后支票死亡，没有任何东西可以找到戒指。 第6轮尝试`dead`
   通知返回给发起者；Sol和Astra表明，可靠的通知需要每个搜索的恢复状态
   驱逐可能不会下降，否则一个长期停留的尝试将保留给每一个曾经通过的发起者（
   泄漏），即具有取消的完整搜索生命周期。 两种方式（**所有者**，决定6的一部分）:
   -**（B1）重新搜索与退避（推荐）。**停放在远程尝试上的尝试再次启动新的搜索
     在退避（1s加倍到60s，通过边缘变化重置）后，它是否显示`loading`或`failed { waiting }`;
     当尝试离开停车时，计时器停止。 没有`dead`消息，没有恢复状态，驱逐
     只有成本工作;一个新的搜索在一个退避期内开始，所以跨越链接的每个稳定环都是
     最终发现（没有挂钟限制：交付只是公平的;一个主机上的戒指是步行的）。 只要尝试停留在远程尝试上，计时器就会运行：
     等待丢失的插件每60秒重新搜索一次，直到重新加载（寓言：便宜，但只要它等待）。 定时器只发送探测：它永远不会
     失败对象，重新持有或轮询提供程序。 成本：每个停放的远程依赖每个周期一个探头，
     穿过下游等待图并在其叶子处死亡（未绑定的等待不是边缘）。
   -**(B2)只限活动。**每个搜索都是拥有的，直到它解决：分支报告完成或中止沿着它们的
     跟踪，一个下降的探针回答`dead { initiator, round }`与反向路线，一个边缘记录搜索它
     携带，直到他们解决,和结束或开始新一轮的发起者取消其旧的沿相同
     路线。 没有计时器，以飞行中的搜索和Chord中最复杂的协议为界，没有
     然而，审稿人满意地指出了这一点。
   拒绝：枚举没有dedupe（Sol的正确性参考）的每个简单的跟踪：没有环复制是永远
   压制，但工作是指数的钻石链。
-**为什么有一个报告的戒指存在：**从搜索越过它的那一刻起，线索的每个边缘都保留着它的标记
  到支票越过它的那一刻;在支票开始之前，搜索越过了所有的人，所以此刻
  检查开始了戒指的每一个边缘都同时存在. token 在每次中断时都会更改，并且永远不会重复使用，因此edge不能
  消失，然后不被注意回来。 Sol的反例在检查时失败：`C1`不再是`B`的目标。
-**为什么找到每个环**（在最终稳定的等待图和公平的交付下;无尽的边缘流失可以保持
  使搜索无效；规则5的（B1）或（B2）禁止在一条断裂的路径后面搜索）：一个环被它的最后一条边关闭；当边出现时，它的源开始搜索；每个
  其他边缘存在，然后在环上的每一次尝试都在源上传递等待，所以没有一个在
  搜索和检查返回。 任何长度的环，本地和远程混合。 在一个DAG搜索死在叶子上;在一个
  钻石第二次到达下降。
-**它没有承诺：**（1）检查开始时存在的环可能会被并发重新加载打破,
  之后重试，解除绑定或撤销;它仍然被报告（它确实存在）。 它破碎的物体恢复为每个
  破碎的对象做：`ref.retry()`或重新加载他们的插件。 (2)每个时间表下的线性工作：超过
  256个发起者一次通过一次尝试，一个被驱逐的条目可以让搜索再次被转发，这样工作就可以随着
  简单路径的数量（永远不会无休止地：搜索永远不会重新审视其路径中的尝试）。 （3）恒定的消息大小：一个探测携带它的踪迹，所以它的大小随着
  它穿过的路径（返回搜索的路径与它的环一样长）;没有帽子削减它，因为线索是证明。
-**成本：**每个边缘更改一次搜索，每个下游边缘一次，每个返回搜索一次检查;带（B1）,
  在非循环链等待的同时，每个退避期对远程尝试的每个尝试进行一次搜索
  对于缺少的插件，加上跟踪字节。 有界内存是看到的地图;飞行中的探测器由
  搜索开始了。
-**过渡：**今天跨链接等待激活的依赖期限将持续到探针的测试通过为止
  在slice7（长戒指，钻石，在重新连接未改变的尝试id后关闭的戒指，Sol的幻影时间表,
  300并发启动器，边缘添加和删除，重新加载，中继，伪造探针）;然后它在同一个切片中。

## 8. Getters，holds，calls：一条规则

-**`host.hold`**一次返回一个引用;只有无效的params抛出（也在`load`之前）。 缺少的本地类型
  发布后给出`failed { waiting }`，发布前给出`loading`。
-**`host.get`，`ctx.get`和`host.registry`：**实时解析;等待`loading`或`failed { transient }`
  （它自己的重试正在进行中），直到他们的`readyTimeout`;在`failed { waiting }`或`{ broken }`上立即拒绝。 上
  成功，拒绝或超时他们的临时等待去;`host.registry`返回`RegistryValue`与它
  普通watch所有权（无`release()`）。 **所有者：**推荐（没有人等待60秒的插件不是
  那里;想要等待的代码（而不是），或者也通过`waiting`等待。
-**在`loading`引用停泊调用**，每个引用的`readyTimeout`从创建时开始；
  `failed`一个他们拒绝一次与原因;发送的呼叫永远不会被怨恨。

## 9. 登记处

- 同一个主机上的解析器：读者对r版本的请求是绑定的，而R是服务的，并且有一个可用的
  该版本的值（组合；由`accepts[old].value`映射为较旧的阅读器），否则未绑定
  `not_served`、`version`或`compose`，或`loading`之前公布。 醒来的每一个过渡到可用
  （`#valued`的第一值锁存器去）。 S2的`broken`和S3的退避去。
-**在一个主机内的版本偏差：**重新加载注册表的插件会留下其他插件的贡献者和
  读者在他们的捆绑版本;`accepts[old].contribution`和`.value`保持他们的工作，不支持
  贡献被遗漏并报告，不支持的读者是`waiting`（`version`）。
- 注册表等待一个值，从不等待特定的贡献（空表组成）。 活后，一个后
  `compose`失败对读者没有任何改变：`.value`保留了最后一个好的构图，**但只有在每个
  它的建造贡献仍然在表中**（第2轮，阿斯特拉N2）：当其中一个离开时（它的
  贡献者结束或被重新加载），最后一个好的值被删除，`.value`抛出，直到`compose`成功，所以
  它永远不会交出一个贡献者结束的本地人。 `compose`将缺失的贡献者表示为值。
- 注册管理机构保持主机本地（贡献是进程中的值）。

## 10. 保持活力，存在，撤销，工作

- 通过链接的请求从到达到结束，绑定或未绑定，在`host.activity.references`中计数一次;
  presence(`host.references`)仅列出绑定的引用。
- 撤销在每一跳结束被撤销的主体（绑定和未绑定）的请求;没有任何东西可以恢复它们。
- `gone`只停留在撤销（提供者主机关闭其链接而不发送任何东西；其消费者看到
  下降，`loading`，并在下一个链接上再次保持）。
- 停放的主机生存期对象的持久作业运行加载其文档;`run`和`finish`仅启动
  一旦它是活的;运行计数保持对象今天。

## 11. 模型后的超时

| 超时或退避 | 之后 | 为什么 |
| --- | --- | --- |
| 尝试的`readyTimeout` | 只有自己的步骤;停车时暂停 | 一个缓慢的依赖在它运行的地方是有界的 |
| `readyTimeout`的`host.get`，`ctx.get`，`host.registry` | 保存着 | 呼叫者得到答案 |
| 一个停着的电话的`readyTimeout` | 保存着 | 一个动作不能在被要求之后运行很长时间 |
| 身份退避1-60s | 仅针对对象自身的`transient`故障 | 没有别的说磁盘或网络回来了 |
| 依赖退避，拒绝保留的轮询 | 已删除 | 恢复是一个事件 |
| 跨链接的依赖期限 | （A）：仅适用于远程目标尝试保持激活或停放的停放尝试;（B）：直到探针的测试通过，然后移除 | 同时循环间隙 |
| 探测器重新搜索退避(B1) | 新的，只有（B1）：1s加倍到60s，而停放在远程尝试 | 找到一个搜索被抑制的环；只发送探测，永远不会失败或重新持有 |
| 路由退避，心跳，`closeTimeout`，例程和`finish`退避，`linger` | 保存着 | 不是依赖等待 |
| 推出安装超时（未构建） | 只安装在安装上的看门狗 | 永远不要有依赖关系的截止日期 |

## 12. 设计有什么变化

R18（依赖失败`waiting`，没有退避，在停放时暂停截止日期，依赖检查为边界,
在每次更改时唤醒，结束依赖中断），S2和S3（`waiting`，在每个可用值时唤醒），slice8的
最后一个好规则（当贡献离开时丢弃），§3的目的地表（按地址;出版物门），§6（
同时循环间隙：（A）一个缩小的截止日期或（B）探头），§7（`host.hold`，getters，calls），§21（无`gone`上
删除；删除的版本仅解除其请求的绑定；安装从不等待激活；在没有修改的情况下推出
字段；重新加载切换）、启动屏障（R17、W6）、`FailureCause`（+`waiting`）、`loading`/`failed`与
尝试id，一种消息类型（`probe`，标记为`search`或`check`）。 不变：对象自己的代码重新加载做什么（§21），r18后活,
`retryOn`外停车场，`self.follow`的R4，呼叫窗口和流量控制，撤销，没有客户端提供商。

## 13. 为业主开放

1. 障碍：（a）或（b）（§6.3）。
2. `waiting`上的Getters：立即拒绝（推荐）或等待`readyTimeout`（§8）。
3. `waiting`作为新的原因类型（推荐）或不（§2）。
4. 一个纯交换，其新工厂声明一个不存在的依赖项：对象parks（它的门关闭，持有者
   见`loading`或`failed { waiting }`，调用park或reject;recommended）或停留在旧代码上，直到它
   解析（新旧代码将重叠而不绑定，与§21的"主机在R或R−1"相反）。
5. **最后一个好的价值**（§9）：只有当它所产生的每个贡献仍在表中（草案）时才保留;
   Astra），或者按照slice8的决定保留，注册处的当地人通过其所有者（Sol）查看使用情况。
6. **在主机间循环**（§7）：（b）探测，（B1）重新搜索仅探测（推荐）或（B2）a
   没有任何计时器的完整搜索生命周期;或（A）slice4b决策缩小到一个截止日期，该截止日期轮询链
   再次跨主机，错过`waiting`尝试的环，并在没有找到它的周期的情况下按锁步重试。

