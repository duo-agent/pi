# Slice15：可授予的成员和标志，带有消息的拒绝，提交索引，过时的持有者，懒惰查询

状态：在`chord-core`分支上构建（2026-11-25），从2026-11-24的草稿写成
(`/tmp/primitives/issues/01`至`06`,`/tmp/primitives/chord.md`,决定2026-11-24项1至5);
构建发现是§8，基准`benchmarks.md`"切片15"。 要点未开的草稿由建造者在这里决定并标记**（B）**：所有者审查它们。
每个决定都折叠成`design.md`(§5, §6, §7, §22, §23, §10) 并在`decisions.md`中列出（"切片15"）。

**首先阅读全文：**`design.md`(all)、`slices.md`、根`AGENTS.md`部分"ChordV2代码样式"；
来源：`src/contracts/{declare,contract,history,evolve,accepts,fingerprint,schema}.ts``src/host/{admission,attempt,
members,object,reference,reference-source,reference-events,adapted,staging,named-query}.ts`, `src/remote/{hold,provider,
remote-object,replica}.ts`, `src/link/{message,binary,text}.ts`, `src/react/hooks.ts`, `src/tui/scope.ts`,
`src/store/{reads,read,skip,read-plan}.ts`，`src/host/host.ts`（心跳），`src/link/channel.ts`。

**在§7的每个测试通过时完成，Chord的套件，`npm run check`，apps/p3和apps/p2的检查和套件通过
没有留下变体（`grep -rn variant packages/chord/src apps/p3 apps/p2`只找到历史记录），以及
§6的基准记录在`benchmarks.md`前后。

## 1. 可授予成员和标志替换变体

**的问题。**远程合同列出变体，每个观众一个整体形状;入场或工厂挑选一个。
每个权利组合都需要一个变体（draw×moderate：四个），代码测试一个变体的名称而不是权利
它需要，和一个对对象没有调用的权利（这个Agent可以导出吗？）没有地方。

**规则。**每个人都有一个形状。 标记为`grantable(...)`的成员仅在调用方允许时才存在
授予它;一个普通的成员在那里为每个被接纳的呼叫者. **标志**是不属于成员的权利。 一个名字是一个
成员或标志，永远不要两者兼而有之（类型拒绝它和声明）。

```ts
export const Canvas = remote("canvas.board", {
	version: 1,
	params: { canvas: str() },
	hostAddress: () => Server(),
	state: { shapes: arr(ShapeRow), history: grantable(arr(Change)) },
	events: { motion: Motion, reported: grantable(obj({ shape: str(), by: str() })) },
	methods: { point: method(Point), add: grantable(method(obj({ shapes: arr(Shape) }), arr(str()))), clear: grantable(method()) },
	flags: { export: messages.message("flagExport") },
});
type Names = GrantableName<typeof Canvas>; // "history" | "reported" | "add" | "clear" | "export"
```

### 1.1合约

- `remote(name, { version, params, hostAddress, admission?, state?, events?, methods?, flags? })`。 `variants`不见了。
  `grantable(schema)`在`state`和`events`中，`grantable(method(...))`在`methods`中；`flags: { name: label }`中，
  将消息标记为插件的`defineMessages`的数据（`MessageData`，`messages.message("flagExport")`，其中
  根据目录的类型检查密钥），访问UI以查看器的语言呈现该密钥；声明
  拒绝一个没有消息的标签（`MessageSchema`，只有形状）（决定"标志标签是消息",
  2026-11-26，取代**(B)**的英文文本）。 合同文件可以导入其插件的`messages.ts`
  （`plugin-authoring.md`，"插件可能导入的内容"）。
- `local(...)`不变：本地对象没有受众；`grantable`存在声明错误。
- `granted`被保留（引用有它），`variant`不再是。 标志名称遵循成员名称的规则。
-**指纹**复盖成员，其中哪些是可授予的，以及标志名称，而不是标签:
  `{ kind: "remote", params, members, grantable, flags }`与两个列表排序。 `NORMAL_FORM_VERSION`停留2
  **(B)**：文档的存储指纹携带它（一个碰撞会拒绝每个存储的文档），而远程节点的
  新的形状改变远程指纹本身. 合同版本不会因为更改而被碰撞：每个远程
  指纹变化，所以一个老消费者遇到`contract_mismatch`并重新加载一次。
-**旧的版本被拒绝，不被接受（B）：**用变体声明的版本不能再被声明，以及
  他们的指纹不同，所以一个应用程序的`accepts`为他们（p2绑定11个这样的旧版本）被丢弃。 一个老
  页面，终端客户端或工作人员在其第一次持有时被拒绝`contract_mismatch`，并采取应用程序的陈旧客户端
  路径（p2：页面重新加载，终端客户端说要更新，worker被rollout替换）。
-**`evolve`**：远程编辑器是没有键控成员的本地编辑器（没有变体参数）：`state(member, s)`,
  `addState`,`removeState`,`addMethod`,`args`,`result`,`method`,`removeMethod`,`event`,`addEvent`,
  `removeEvent`，`admission`。 `add…`编辑将`grantable(...)`用于新的可授予成员。 **会员是否
  grantable和标志永远不会在历史记录中改变（B）**，也不会通过删除和重新添加（审查回合
  1）：一个较老的消费者的引用类型说哪些成员总是在那里，以及一个成为可授予的成员
  会在它下面消失;两者的变化都是一个新的基地。
-**`accepts`**对于远程合同是平坦的，作为本地合同：`state: { member: mapping }`，`events`，`methods`。

### 1.2入场交厂`granted`

- 与可授予成员或标志的合同与`admit`一起提供，作为声明`admission`（暂存和
  `serve`否则拒绝）。 它的admission的值是一个对象：`allow({ granted: [...], ...data })`，`granted`
  类型化`readonly GrantableName<C>[]`和可选（无授予），`data`合同的`admission`模式的字段
  宣布。 因此，声明的`admission`架构是没有字段`granted`**(B)**的`obj(...)`。
- Chord在比较之前对`granted`进行排序和dedupes（像以前一样的规范JSON）：在另一个顺序中相同的名称是
  同样的决定，没有重建。
- `granted`中没有可授予成员或合同标志的名称（普通成员也是：**普通成员是
  从未授予**，草案的精益，决定）打破了尝试：`broken`，错误命名合同和
  名，报`activation_failed`一次。 没有无声的下降。
- 工厂以`granted`作为`ReadonlySet<GrantableName<C>>`获取承认值:
  `(params, principal, admitted, self)`;既不保留`admission`也不保留grantables的合同
  `(params, principal, self)`。

### 1.3工厂和尝试

- 工厂返回每个成员。 可授予状态或事件成员是**builder**`() => watchable`(`() =>
  EventMember`), called right after the factory returns, with declarations still open (it may `self.derive`,
  `self.liveQuery`，`self.get`），并且仅在授予时。 可授予方法是一个函数，只有在授予时才公开。
- 一个没有被授予的成员永远不会被建立，从来没有检查过"一个函数"，从来没有发送。
- 成员检查针对授予的形状运行：普通成员和授予的成员。
- 对未授予的可授予方法的调用失败`forbidden`（消息`… has not granted "add"`），从不
  `invalid/member`：成员存在。 在一个链接上，它只能通过一个重新绑定到达（篱笆通过
  旧名）。
-**工厂连接依赖项的可授予成员（B）：**工厂运行时`self.get`引用未绑定;
  在引用首次存在之前，它具有每个可授予的成员（如下所示），因此派生超过一个，或将其重新暴露为
  一个构建器`() => ref.history!`，被声明为任何成员；一旦依赖在没有授予的情况下绑定，
  成员失败`forbidden`（读取抛出，watch得到一个`failed`调用）。

### 1.4参考资料

```ts
type Reference<C> = PlainMembers<C> & { readonly [M in Grantable]?: Member<M> } & {
	readonly granted: ReadonlySet<GrantableName<C>>;
	readonly state: NativeWatchable<RefState>; retry(): void; release(): void;
};
```

- 普通成员总是;可授予成员是成员，而引用的绑定授予它，否则`undefined`;
  在引用首次生效之前，每个可授予的成员都在那里**（B）**（工厂的`self.get`，`host.hold`
  在它绑定之前：调用park，绑定决定，`forbidden`没有授予）;`granted`是一组名称
  给出了绑定（成员和标志）。 每个成员在绑定之间保持其标识（授予时为同一个对象
  再次）。
- `granted`在第一个绑定之前为空，在被拒绝时为空；在加载或失败时，它是最后一个绑定（
  员保持其最后的值，如前）。 **回顾第2轮：**参考的最后一个绑定在
  引用自己的版本（同一主机的旧使用者只有其版本的名称），在加载或等待时保留,
  被拒绝清空；第一个拒绝也删除了加载时显示的可授予成员。
- `Held<C>`和`RefIn<C, V>`不见了：`host.hold`返回`Reference<C>`。 `ref.variant`不见了。
- 通过链接，`bound`消息携带`granted`（索引到保留版本的可授予成员的排序列表中
  名称和标志）代替变体；成员索引指向给定形状的排序名称
  进入一个变体.只有被授予的状态成员被分配和遵循;只有被授予的事件被挖掘.
-**当决定改变**（变体的机制改变，不变）：相等的值什么也不做；另一个
  允许的值密封对象（在飞行中调用`unavailable`），并用新的`granted`重建它；引用
  重新绑定在同一个持有，`granted`和成员在一个批次中变化（新成员的第一个值在
  相同的`bound`）;拒绝在`failed { denied }`结束，没有保留值，调用`forbidden`;再次允许，它来了
  回来，没有新的持有。

### 1.5UI绑定

- `useLive(ref)`（`chord/react`，草案的名称，决定）：`ref`，当它是活的，当它再次加载后
  已经活了（一个重新绑定，一个链接下降：工具停留，调用停泊）**（B：也跨越一个链接下降）**；其他
  `undefined`（没有引用，它的第一个加载，失败，拒绝，结束）。 当它改变时和`granted`时重新渲染
  更改（快照是引用的`granted`集，每个绑定更改它的新集）。
- `useWatch(undefined)`和`useEvents(undefined, …)`什么都不做（已经建成）。
- `TuiScope.live(ref)`为终端客户端（`() => ref | undefined`）返回相同的阅读器，遵循
  参考的状态直到`dispose`。
- `useVariant`，`TuiScope.variant`，`VariantRef`，`VariantOf`，`InVariant`被移除。

## 2. `deny(reason, message?)`

- `deny(reason, message?)`：`reason`英语，用于日志和错误消息;`message`作为数据的消息
  （`{ namespace, key, params }`，`MessageData`），人看到的，由他们的客户呈现。 `MessageData`和
  `MessageSchema`从`surfaces`移动到`data`（两者都重新导出）：内核现在命名它们。
- 被拒绝的对象显示`failed { denied }`和`forbidden(reason, { message })`；对它的调用失败`forbidden`
  使用相同的`details.message`;`forbidden/revoked`用于在密封处运行的呼叫也携带它。
- 消息改变的拒绝是一个新的决定：持有人看到新的失败，没有重建，没有新的持有。
- 不是有效`MessageData`的消息（根据`MessageSchema`检查：入场是插件代码）中断
  这种尝试就像一个没有决定的值，报告一次。
-**该消息作为错误的`details.message`(B)传播：**在故障或线路上没有新字段；`details`
  交叉链接已经，和故障的原因比较其细节（`sameCause`），所以一个改变的消息唤醒
  持有者。 没有超出`MessageSchema`所说的大小限制（无）：消息是一个键和几个参数。

## 3. 实时读取的提交索引

**的问题。**提交后，Chord会针对每个写入行测试每个写入表的每个打开读取
(`store/reads.ts`，`#refresh`)。 第1轮：每轮0.3秒（读取，行），提交3,549行，4,020个读取被阻塞
会话状态变化跳过测试了其他会话的大约20,000次读取。

**规则。**一个纯粹的加速：一个提交测试只读，如果一个写入的行可以在它的结果之前或之后
写;每个候选人仍然像今天一样通过`skips()`。 每个表，一个索引（`store/read-index.ts`，仅由
`reads.ts`)保持:

1. **相等桶：**一个读取，其绑定计划在此表上对一组列具有`column = value`条件
   在`(columns, values)`下归档；`in (…)`最多32个值每个值组合文件一次**（B：总共32个值）
   组合）**;以上，无索引。
2. **保留键：**其最后结果的行的键（跳过测试在写入之前的行），映射到读取
   握着他们。

表上没有相等条件的读取（或没有相等条件的连接端，或超过限制）在那里是无索引的，
永远是候选人。 键控更改的候选项：持有其键的读取与桶与行匹配的读取
写入之后，未索引的读取;`bulk`更改（无键）使表的每次读取都成为候选项。 探头
limit(`PROBES_PER_READ`,8)计算读取的候选行，而不是每个写入行。 一个读取重新文件本身时，它
重新运行（其参数或其保留的键更改）。

-**差异测试：**~~在同一个提交上的一个进程中的两个路径（商店读取的仅测试开关,
  `everyRead`)~~**(b,在构建中更改):**无切换(代码样式没有测试模式);勾选为跳过
  测试的oracle（切片14）：每次提交后，每次读取都等于它的语句的新运行，这两者都是
  路径必须给。 "重新运行的旧路径的每个读取都是一个候选项"并不符合字面意思：旧路径运行了一个读取
  其探测限制在不涉及它的行上用完;结果相等;生成的表，读取（相等，`in`，范围，无，连接，可观察参数）和提交
  （`put`，`update`，`delete`，`bulk`，1到5,000行）在固定的种子列表上;突变检查（跳过的索引
  一个桶查找失败）。

## 4. 持有者在长期阻塞的提交后默默地过时了

首先重现（具有`heartbeat: { ping: 50, close: 100 }`的主机，保持在真实链接上，服务器的循环
在提交步骤中阻塞300毫秒，然后每个持有者都必须看到一个变化）；然后修复复制显示的内容。
不变性，测试：在任何停止之后，每个持有要么具有提供者的当前值，要么不是活的（`loading`）,
或`failed`有原因）。 **一个被阻塞的主机保持其链接（草稿的精益，决定）：**一个心跳计时器，
迟射超过`ping`测量什么，所以摊位永远不会算作同行的沉默。 每个环节
心跳关闭通过`onError`（`link_closed { reason: "heartbeat" }`）报告一次，并计入
具有`reason`属性的`chord.links.closed`。 修复本身被记录在§8一旦发现。

## 5. 引用在首次使用时构建其命名查询

今天，每个`Binding`为其合同的每个`queries`成员的名称构建一个`ReferenceQuery`，每个成员都有一个标签
字符串，在其构造函数中（基准轮2：8.6KiB每个引用到具有23个命名查询的商店;标签被读取
仅在错误路径上）。 现在，引用的`queries`成员是在首次访问时进行命名查询的对象
并由其保存;`ReferenceQuery.label`是在询问时构建的。 堆测试：对23个命名查询的合同的引用,
没有阅读，没有`ReferenceQuery`。

## 6. 基准

前后在同一台机器上，记录在`benchmarks.md`（"切片15"）中：`links`，`shared-holds`，`events`,
`live-query`，`slice-14`，`calls`，`derives`，`state-binding`，`store`;新：`test/bench/commit-index.ts`（一次写
一个会话的行有10,000个其他会话的开放读取：候选、跳过、探测、运行、ms）和一个
存储参考（§5）。

## 7. 测试

1. 合同：一个可授予的状态、事件、方法和一个标志声明；一个成员和标志都失败的名称（类型和
   运行时）;`GrantableName`列出了可授予的成员和标志（类型测试）;指纹与
   可授予性和标志名称，而不是标签；本地合同中的`grantable`失败；`evolve`添加可授予成员。
2. 一个被授予任何东西的调用者只获得普通成员；其他人没有任何东西穿过链接（在电线上断言）。
3. 一个没有被授予的成员的构建者永远不会被调用(计数器保持0).
4. 对未授予的可授予方法的调用在本地和通过链接失败`forbidden`。
5. `granted`命名合同缺少的东西，或者一个普通的成员：尝试中断，错误命名合同
   还有名字。
6. 其他顺序中的相同名称不会导致重建。
7. 类型：可授予方法在引用上是可选的；普通方法不需要检查。
8. 持有画布的页面（反应）：授予`add`出现并消失在同一持有；没有重新计数；没有渲染显示
   `granted.has("history")`，`history`的值未定义；`useLive`在重新绑定加载时保留旧引用;
   拒绝然后允许：`undefined`，然后返回，没有新的`useHold`。
9. 在飞行中跨越重新绑定的调用失败`unavailable`；在重新绑定参考上的相同调用成功。
10. GC：一个释放的持有释放其授予的成员的watch；授予缓存没有合同。
11. 带有消息的`deny`：持有者的失败携带两个；没有一个，没有一个；对被拒绝对象的调用携带
    它;一个改变的消息是一个新的失败没有重建;一个无效的消息打破一次。
12. 提交索引：带有突变检查的差异测试；存储套件不变；对一个的写入
    具有10,000个其他会话的打开读取的会话行不测试任何会话；关闭读取不留下任何条目。
13. 失速：在修复之前复制失败并在修复之后通过（0持有者使用旧值）;一个失速
    短于`close`不关闭任何东西；度量和`onError`每个关闭的链接。 **(B,建造):**
    复制在任何更改之前通过（§8），并且"比`close`短"是"比`close − ping`短"：链接
    当摊位开始时，可能已经安静了`ping`。
14. 懒惰查询：§5的堆测试;第一次使用后通过引用读取的命名查询与以前一样工作。

示例：`77-grantable.ts`（画布：普通，可授予状态，事件，方法，标志，角色更改的重新绑定）
和`78-denial-messages.ts`。

## 8. 构建发现了什么

 第4条，陈旧的持有者：没有持有者以旧的价值生活。**再现（`test/link/channel.test.ts`，"a
  服务器的失速"：一个带有`heartbeat { ping: 50, close: 100 }`的分叉服务器，5个客户端主机，每个主机有10个持有者
  在套接字链接上，服务器的循环阻塞了300毫秒，同一回合的变化）在任何变化之前通过：
  服务器自己的晚点已经将失速计算为没有沉默，没有关闭任何东西（决定"过程的暂停
  是没有沉默"）;每个客户端，这确实运行，发现服务器沉默过去`close`并关闭其链接，其
  我去了`loading`并留在那里。 一个新的链接将每个持有者带回当前值。 第一轮替补席
  "陈旧"的持有者是这样的：两个大约24.7s的提交背靠背运行，它们之间没有I/O，所以服务器是
  无声的49秒，超过了客户的30秒`close`；工作台的负载过程与`host.connect`连接，从不
  重新连接，它的持有者看到了值，而不是`ref.state`，所以他们在`loading`时保留了最后的值;和
  没有报道。 **修复是报告：**通道知道为什么一个链接关闭（`LinkCloseReason`），主机
  计数`chord.links.closed { reason }`中的每一个关闭，并通过`onError`报告一次心跳关闭
  (`link_closed { reason: "heartbeat", role }`)。 重新连接是应用程序的（一个页面的连接，p2的）。
-**§4，一个比`close`短的摊位可以关闭一个链接：**同行的沉默包括摊位前的安静时间
  （最多`ping`，当最后一个ping被回答时），所以只有比`close − ping`短的一个摊位肯定会关闭
  没有（用`close`600和300ms的失速测试）。 没有改变：`close`保持它的意义（沉默，
  包括握手）。
-**§3，无`everyRead`开关：**差异检查是跳过测试的oracle（每次读取等于一次新运行
  每次提交后），与`skip.test.ts`（`test/store/read-world.ts`）共享，超过1到5,000次写入的提交，
  一个突变检查（一个没有桶查找的索引会过时）。 旧的路径也运行读取谁的探测器
  限制在与它们无关的行上用完了;索引没有（`skip.test.ts`'成本案例现在写入
  读的桶）。
-**§5:**一个`queries`成员的对象是一个类的实例，每个合同版本的成员创建一次（缓存）
  弱由其`QueriesData`），其原型上的每个名称的getter;第一次读取使得`ReferenceQuery`和
  把它当作自己的财产。 在任何读取之前，对象没有自己的属性：`Object.keys`没有列出任何内容（`in`和
  `for…in`见名称）。 Heap per reference to a store of23named queries,none read:6.35KiB before,1.30KiB
  后(`test/bench/reference-heap.ts`)。
-**拒绝是静态的每个供应商和版本（B，审查轮次2和3）：**供应商拒绝旧版本，如果
  该版本有任何拒绝的成员，无论调用者被授予什么（主规则）；消费者拒绝
  可授予成员等待发布，即使未授予它。 两个让拒绝跟随赠款的设计
  （3dd0e9f9a：被拒绝的持有者在其州内与拒绝保持约束；243615789：被拒绝的持有者在未绑定的情况下等待,
  由他们的对象保存并在每个决定中再次放置）每个需要修复后修复（通过重新加载门调用,
  键控watch，状态身份，空转，挥之不去，GC，唤醒不相关的服务员，陈旧的电线状态）并被删除。
  保留：一个被拒绝的持有者等待不绑定的主（报告`unbound_long`，没有持有者，不存在）；一个重新启动的旧
  拒绝一个版本的尝试不会同时为它服务（`oldServes`）；在重新加载门等待的调用是
  当新的提供者拒绝其版本时被拒绝；被拒绝的保留使其对象处于空闲状态；再次等待
  相同的原因显示相同的状态；拒绝解除提供程序不再绑定的版本的持有者（F3）。
  最后的检查使该规则在任何一个拒绝被决定的地方都成立：拒绝也解除了版本持有者的束缚
  提供程序拒绝成员(granttest G1)，在被拒绝或失败的对象上重新保留被拒绝的版本等待
  而不是显示否认（阿斯特拉3;主要显示否认，修复删除了行），一个更好的旧工作在一个
  当开放的旧尝试服务于它的版本时，重新启动的耗尽绑定，尽管继任者拒绝它（Astra1，a
  regression against main），并且拒绝版本的实例没有给该版本成员，因此重新启动
  拒绝旧的尝试显示了它的参考，而服务它的继任者等待（Astra2，Sol;main
  用旧值显示它`live`）。 之后的验证：失败的激活也解除了持有者的绑定。
  版本它的提供者拒绝一个成员，就像一个新的持有者一样（Astra;main展示了现有的和新的持有者
  失败，这个分支显示了一个新的等待；它不再绑定的版本的持有者仍然看到失败，如
  on main);打开旧尝试不提供服务的版本的命名查询
  抛出`not_ready`，因为它的状态显示`loading`（Astra，Sol;main分页了拒绝的旧尝试，显示它
  `live`）;每个实例和版本（`AdaptedMembers.refused`）找到一次拒绝，而不是每个成员查找（Sol）。
-**§2：**拒绝消息传播为`forbidden`错误的`details.message`（在故障或
  线）;`sameCause`比较细节，因此更改的消息到达持有者。
