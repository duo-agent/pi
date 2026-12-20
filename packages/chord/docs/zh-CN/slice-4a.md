# 切片4a：链接和继电器（规格，供业主批准）

状态：**已批准（所有者，2026-10-24）**，经过Astra和Fable的规范审查（`/tmp/s4a-review-*.md`）修订;
第4-6节及其比赛修订为"每个产地的继电流量控制"决定（业主，2026-10-24），
替换每跳ack、`reset { holds }`、中继恢复和id重新编号。
指导规则（所有者）：简单，快速，正确。 建筑4a的单一来源，连同在
`slices.md`（分配给4a的条目），`design.md`完整读取（最相关：§3主机，链接，路由，流量控制,
复苏; §4; §7; §18; §22), 决策日志（R1，Q1，Q4和"线协议"，Q13，R20，"流控制：一个
ack-主频窗口"、"状态缓慢消费者的一个待处理队列"、"切片4分割和第一决策"、"切片4a
规格决定"、"切片4a评审决定"、"每个来源的中继流量控制")、结转(L6、L7、4b)、`slice-4.md`(分裂和4b)及
根`AGENTS.md`样式部分。 建立在L1和切片1-3b（`9066b343c`）。

## 这个切片后应用程序可以做什么

```ts
export const Server = hostKind("server");
export const Session = hostKind("session", { id: str() });         // params like a contract's

export const Notes = remote("notes", {
  version: 1,
  params: { session: str() },
  placement: ({ session }) => Session({ id: session }),            // never part of the fingerprint
  variants: { … },
});

// server.ts
const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });
server.route(Session, {
  authorize: (principal, address) => principal.kind === "owner" || (principal.kind === "guest" && principal.session === address.params.id),
  resolve: async (address, context) => {
    const child = fork("worker.ts", [], { serialization: "advanced" });   // no `signal`: see below
    child.send({ id: address.params.id, init: initFor(address.params.id) });   // the app's own start message
    return { link: ipcLink(child), principal: { kind: "worker", session: address.params.id }, trusted: true };
  },
});
await server.load(serverFacets, ctx);
wss.on("connection", (ws, req) => server.accept(webSocketLink(ws), { principal: authenticate(req) }, ctx));

// worker.ts: connect first (W6), then load; start data through the core facet (§18)
const { id, init } = await startMessage(process);
const worker = createHost<P>({ address: Session({ id }), principal: { kind: "worker", session: id }, onError });
worker.connect(ipcLink(process), { principal: { kind: "server" }, trusted: true }, ctx);
await worker.load([{ name: "@app/core", facet: coreWorkerFacet(init) }, ...workerFacets], ctx);   // serves SessionInfo

// a tab
const tab = createHost<P>({ onError });
tab.connect(webSocketLink(new WebSocket("/chord")), { principal: { kind: "server" } }, ctx);
const notes = await tab.get(Notes, { session: "S1" }, ctx);        // tab → server → route(Session) → worker
```

不要将`context.abortSignal`传递给`fork`：`host.close`中止它，这会杀死worker并使Node发出
在没有处理程序的情况下崩溃应用程序的子进程上的`error`事件。 Chord在`host.close`处关闭链接；
worker在其父链接关闭时退出。 `resolve`返回worker加载之前的链接（worker首先连接，W6）：等待的`resolve`
worker的`load`，而worker的facets持有服务器类型将死锁。

## 1. 主机种类、地址、位置(§3)

- `hostKind(name, params?)`声明一种可寻址主机；`params`遵循L1的params策略（
  需要的`str()`，`int()`，`bool()`，`oneOf(...)`），用L1的编译params检查。 `Session({ id: "S1" })`是
  一个**地址**：`{ kind, params, key }`，它的密钥像身份密钥（`session|S1`）一样构建。 两个地址相等
  当他们的钥匙。 应用程序代码中没有主机名字符串。
- `createHost({ address })`：可寻址主机。 如果没有地址，主机就是客户端（§3角色）。 没有一个主机
  主体只服务于本地类型：远程类型的`serve`使`load`抛出（所有者，2026-10-24；远程对象
  由服务主持人的校长拥有）。
- `remote(name, { …, placement })`（一个L1变化）：`placement(params) => Address`，一个类型化函数；不是
  指纹（l1正常形式不变）。 `local`合约没有放置。
-**调用方计算地址**并将其发送到`hold`（第5节）。 中继的主机永远不需要
  合同：它仅按地址路由。
-**引用或到达保留的地方**（第一场比赛）:

| 个案 | 去 |
| --- | --- |
| 类型在这里提供，它的位置（从params计算）是这个主机的地址，或者它没有 | 这里 |
| 这里引用了一个服务类型（`host.get`/`hold`，`self.get`，`ctx.get`），该类型的地址是另一个主机的 | 上，就好像没有在这里服务（下一行）：worker S1通过父级到达`Notes { session: "S2" }` |
| 一种服务类型的到达持有者，其参数将其放置在另一个主机上 | 损坏的`invalid/placement`（错误的；从不转发）；持有名称的地址只路由它 |
| 保留名称此主机具有路由的类型的地址 | 通过该路由的链接（地址的参数检查了该类型；`authorize`首先） |
| 否则（远程类型） | 在父链接上；到达*on*父链接的保留永远不会发送回它：`unavailable` |
| 没有父链接 | `unavailable`(as3a) |

- `placement`或`authorize`抛出失败持有与该错误打破;一个地址，其参数失败的那种
  检查被打破`invalid/placement`。

## 2. 路线(§3)

```ts
host.route(Session, {
  authorize(principal: P, address: Address<typeof Session>): boolean;
  resolve(address: Address<typeof Session>, context: Context): Promise<{ link: Link; principal: P; trusted?: boolean }>;
});
```

- `route`在`load`之前由基代码调用;每种类型一个路由（第二个抛出）。
-**`authorize`**运行在路由上的每个持有，持有的主体（第4节），在任何事情之前
  开始。 `false`失败持有打破`forbidden`。
-**`resolve`**每个地址一次最多运行一次：第一次持有启动它，后来持有等待相同
  我保证。 返回的链接成为地址的链接（第3节，角色`route`）。 `context`被中止，只有当
  主机关闭。 一个解决方案，其持有全部释放，同时完成和它的链接保持（§3）。
-**失败并重新解析：**被拒绝的`resolve`、已关闭的返回链接或地址的链接
  关闭，而持有它存在，开始每个地址退避（1s加倍到60s;一个由键控的退避映射
  地址，与对象的身份退避分开）。 等待时，保持是`loading`（3b）。 只有一个链接
  完成其握手重置退避。 如果没有地址的保留，就不会再解决任何问题。
- 永远不会解决的`resolve`是应用程序的（它有自己的`fork`）;getter仍然会在截止日期前超时。
- Chord从不关闭路由链接本身，除了在`host.close`;停止空闲工人是应用程序的（`host.activity`,
  4b)。

## 3. 链接携带两个方向（§3，§22）

-**每个链接一个链接对象**替换3a的`ProviderLink`/`ConsumerLink`对：一个通道（握手，编解码器,
  检查，心跳），一个**提供者端**（持有并调用它接收；由对等方选择的id），一个**消费者端**
  （持有并调用此主机自己的引用发送;从自己的计数器id）。 提供方是每个一个
  **起源**（第4节）：对等体自己的工作，以及中继的对等体的每个下游链路。 消息种类有
  方向，所以每个都到它的一边。 本地服务保留和中继保留是提供程序中的两种条目
  边的桌子；一个中继的持有永远不会水合成`RemoteObject`。
- 每个链接都有对等体的主体`trusted`和角色:

| 角色 | 制造的 | 一个到达它的持有作为 | 这台主机控制着它 |
| --- | --- | --- | --- |
| 家长/家长 | `connect` | 持有的`principal`/`incarnation`字段存在时，否则链接的主体和对等化身 | 路由到父级的类型（服务器类型的工作人员持有，客户端获得的所有内容） |
| 儿童 | `accept` | 链接的主体和对等化身（忽略字段） | 什么都没有 |
| 路线 | `resolve` | 链接的主体和对等化身（忽略字段） | 地址的对象 |

-**受信任的链接**（`accept`上的`trusted: true`，`connect`和`resolve`的结果;默认不受信任）仅跳过
  `MESSAGE`模式检查（carry-over L6）：成帧，`checkParams`，`checkArgs`和Delta解码仍然运行。 永远不要信任
  授予主体字段：它们在父链接上是只读的。
- `host.close`关闭每个链接（子，路由，父），然后结束对象（3a顺序）。
-**远程对象**（3b的`RemoteObject`）属于**路径**：父级或路由地址。 每个新的链接
  path再次保存该路径的每个远程对象（3b的重新持有）;一个封闭的链接删除它的表，对象去
  `loading`。

## 4. 校长和继电器(§4,§22,R1,Q13,R20)

**校长被搁置。**一个`hold`承载`principal?`和`incarnation?`。 接收器仅在其父级上使用它们
链接；其他任何地方都被忽略，链接的主体和对等化身都适用（标签不能声称是
的所有者）。 呼叫没有主体：呼叫作为其持有的主体运行，并以持有的化身运行
（`ctx.principal`，`ctx.incarnation`），因此不需要单独冲压呼叫（refines R1/Q13"hold and call"）。

**主机在这些字段中发送的内容**当它持有一个路由链接（对一个尊重他们的孩子）:

| 该提述是由 | `principal` | `incarnation` |
| --- | --- | --- |
| `host.get` / `host.hold` | 主人自己的 | 这位主持人的 |
| 处理程序中的`ctx.get` | 处理程序的`ctx.principal`（调用者的） | 处理程序的`ctx.incarnation` |
| 远程对象中的`self.get` | 该对象的主体 | 这位主持人的 |
| 局部对象或平面中的`self.get` | 主人自己的 | 这位主持人的 |
| 中继持有（下图） | 抵港船舱的校长 | 到达的货舱化身 |

因此，来宾对其处理程序`ctx.get`s a worker类型的服务器的调用作为来宾到达worker，并获取
客人的变体。 `RemoteObject`保留其绑定的调用者（今天3b删除它）和两个引用不同
主体是两个远程对象。

**向上是边界。**Worker对服务器类型的保留会越过worker的父链接；服务器忽略
principal字段来自孩子，因此它充当工人，无论工人的处理程序服务于谁。 为
用户向服务器传递用户作为数据和服务器对象决定。 记录下来。

**继电器。**接收保持它不能服务的主机（第1节的表：路由或父）中继它：它保持
它再次在该链接（**上游**链接）与到达持有的主体和化身，并在之间转发
两个没有解析有效载荷（决定"每个原点的中继流控制"）。

-**起源。**中继给每个下行来源(下行链路，并且来源它的消息运载，当
  link本身就是一个中继的）一个数字，每个主机一个计数器，从不重复使用;0是一个主机自己的工作。 每一条信息
  该源的上游携带`origin`（第5节）；提供者键通过（链接）持有、调用、窗口和ack,
  origin，id），其答案携带原点回来。 `origin`在每个链接上被尊重（一个工人可以中继一个
  孩子对父母的持有）；校长和化身只属于父母。
-**Id不重新编号：**上游持有的下游持有的id位于来源号码下；调用
  一样。 一个主体的两个选项卡（两个保持）是两个具有自己的编码器（R1）的上游保持。
-**没有任何东西被解析：**中继按持有的地址路由并授权它；params、参数、结果,
  快照和ops作为不透明部分旅行（第5节）。
-**什么中继保持：**每中继保持，其上行链路和其原始`hold`消息（params复制一次）,
  哪些路由`call`、`cancel`、`retry`和`release`上行一次，并在下一条链路上再次保持；
  下行源，在飞行中每个`bound`/`state`消息的发送者的FIFO（第6节），以及
  它中继到的上游链接。
-**转发：**`hold`，`call`，`cancel`，`retry`，`release`与原点的号码;一个`hold`等待其
  当链路存在时发送路由；在丢弃它之前发送一个`release`。 一个呼叫立即被转发；没有
  上行链路它被回答`unavailable`。
-**向下转发：**来自上游的带有源的消息将转到该源的提供者端，后者将其转发
  有了它自己的起源（无标签），id和部件不变：`bound`，`state`，`failed`，`loading`，`result`,
  `error`，`gone`。 一个上游消息涉及一个源，所以它永远不会被分割。 **一个链接只回答什么是
  通过它传递**（所有者，2026-10-24）：`bound`或`state`的每个条目，`failed`，`loading`和`gone`的每个条目
  它的保持，每个`result`和`error`通过它的呼叫被检查对中继的表：保持（呼叫的保持）
  必须通过链接中继答案来自;否则它被丢弃（Q1：也是一个答案越过发布）。
  留下一些条目的`bound`或`state`与那些一起转发;没有留下，它被确认到该链接
  一次（否则它的窗口将失去插槽）。 来自链接的来源的消息来源没有传递任何信息
  to被整体忽略。 成本：每个条目查找一个表，仅在删除一个条目时才查找条目列表的副本。
-**上行丢弃：**中继发送`loading { hold }`下行为在丢弃的链路的每个中继保持，失败
  他们在飞行中用`unavailable`中继呼叫（永不发怒），重新解析（第2节），并继续上行
  从保留的消息（相同的id，同源）;新的`bound`被转发。 消费者持有的`bound`
  bound已经在一个批处理中替换了它的副本，另一个变体允许（3b的重新持有路径，现在也适用于live
  实时保持的`loading`将其移动到`loading`，而在保持状态下，加载失败了依赖者的等待
  （R18，就像丢弃的链接一样）。
-**下游下降：**来源的提供者端结束：它的服务持有被释放，它的中继持有被遗忘,
  它中继到的每个上游链接都得到一个`closed { origin }`，它释放源的持有并中止其
  那里打电话。 原点的数字永远不会再次使用。
-**`gone`**从上游转发;中继保持被忘记。

## 5. 信息(§22,2b)

对slice3A的`MESSAGE`和两个编解码器的更改:

-**部分是不透明字节：**`params`，`args`，`value`（结果），`bound`成员值和`state`成员ops是
  UTF-8JSON文本作为字节（加上标记为`bytes`的有效负载的字节段）。 二进制编解码器已经写入它们
  长度前缀；解码返回接收缓冲区的视图。 一个零件只在拥有它的地方被解析，就在
  它的消息被处理（因此格式错误的部分仍然是关闭链接的协议错误）：提供程序解析
  `params`（`checkParams`）和`args`（`checkArgs`），消费者解析结果和快照并解码ops。 A
  命名未知id的消息在解析其部分之前被忽略（Q1）。 文本编解码器，调试编解码器,
  在解码时重新序列化部件(接受的成本:每个中继跳每个部件一个解析).
- `hello { protocol, incarnation, calls }`：`calls`是此端接受的并发调用数（第6节）。
-**`origin?`**在`hold`，`release`，`call`，`cancel`，`retry`，`ack`（向提供商）和`bound`，`state`,
  `failed`,`loading`,`result`,`error`,`gone`(返回):下行源的中继编号(整数从
  1;缺席：发件人自己的工作）。 二进制编解码器：类型字节的高位，然后作为varint的原点;文本编解码器:
  `["@", origin, tuple]`。 架构拒绝`hello`、`ping`和`pong`上的源。
- `hold { origin?, hold, type, version, fingerprint, params, address?, principal?, incarnation? }`：`address`是
  地址调用者计算（没有放置的类型不存在）；它路由保持，提供程序将其放置在
  它的params。
-**`bound { holds: [{ hold, variant, members, failed }] }`：**一条消息可以绑定多个持有；消费者适用
  所有这些都是一批。 用于第一次绑定和重新持有。
- `ack { origin? }`：消费者到提供者，每个应用的`bound`或`state`源消息一个。
- `closed { origin }`：中继到提供者，下游来源结束：其持有被释放，其调用中止。
- `ping {}`和`pong {}`：心跳（第7节）。
- `PROTOCOL_VERSION`保持1（没有部署;结转L6）。

## 6. 流量控制（§3，决策日志）

**窗口。**每个链接的来源，最多**K=2**提供商自己的`bound`和`state`消息
unacknowled;只有这两种计数（每个其他消息都是控制，并且永远不会在它们后面排队）。 该
消费者在应用每个（在其批处理之后）后发送`ack`（带有消息的来源）;一个`ack`在链接或
原点关闭，或在飞行中穿越任何东西，被忽略。 提供者保留每个来源的发件人。
消息在飞行中，按顺序：本身或（在中继处）它转发消息的上游链路。 Ack到达
该顺序：一个用于自己的消息释放一个插槽，一个用于中继的消息被发送到与
产地来源的号码。 因此，一个由W工人通过中继提供的标签可能有2w条消息在飞行中（加上中继的
自己的2），每个工人的窗口都有自己的边界。

**窗口已满时的提供者:**

- 每个触摸保持成员保持其ops在其**挂起队列**（原始ops，从未突变：相同的ops饲料其他
  持有和观察；`r`删除它之前的所有东西；叶索引将一个新的追加或原始集合合并到最后一个
  相同路径上的挂起op，任何其他op都会清除它;过去10,000个挂起的op仅"替换为当前值"
  留下）。 上限限制条目，而不是有效负载字节。 当一个`ack`释放一个插槽时，一个`state`消息携带每个
  waiting hold's entry：其成员的挂起ops编码一次（或溢出后的`[["r", value]]`），全部反映
  最新的提交。
- 在窗口满时绑定的保持等待一个插槽；它的快照和订阅是一个
  其`bound`发送时的同步步长(3a race2)。
- 一个对象离开`live`而其`bound`等待的持有返回挂起（没有为它构建`bound`；切片
  7的重新加载）。

**挂起的队列**是共享的Chord代码（`src/delta/`）;共享的watch句柄也使用它，在相同的pi更改中
（结转;pi第一）。

**继电器**折叠，下降和重置什么：它一次转发每个上游`bound`/`state`并返回其
`ack`当下游承认它。 慢选项卡仅在每个待处理队列折叠的worker处停止其来源
它的提交就像它们为直接消费者所做的那样;其他选项卡和中继自己对同一个worker的持有是其他的
起源与自己的窗户。 中继保持每个消息没有状态超出其发送者FIFO。

**电话。**`hello`宣布每个源端接受多少个并发调用（n，默认为256，每个源端都接受相同的调用
主机）；a端在对端`hello`之前不发送呼叫。 主机在飞行中每个链路发送最多N个自己的呼叫;
进一步呼叫等待在链路的**呼叫队列**，一个FIFO，按顺序发送作为答复空闲插槽(它不抢占
呼叫已经运行）。 一个中继一次转发呼叫：每个下游来源的消费者都以自己的N为界,
所以上游看到每个原点最多N。 规则:

- 每个呼叫释放一次插槽：由其`result`或`error`，由其`cancel`（发送时，在呼叫者处;接收时,
  在提供者处），或由其持有的`release`、`gone`、其来源的`closed`或链接关闭;
- 当其保留重新绑定（`loading`，然后`bound`）被拒绝时，仍在排队的调用`unavailable`（它可能会命名一个方法
  旧变体的索引）;
- 一个提供者看到一个来源的超过N个正在运行的调用关闭链接（协议错误）；一个命名保持它的调用
  不知道在被计数之前被忽略（Q1）。

## 7. 运输和心跳（§3）

-**`ipcLink(port)`**通过节点IPC通道（`fork`与`serialization: "advanced"`，或`process`在子节点）,
  结构类型（`send`，`on("message")`，`on("disconnect")`，`disconnect()`），Chord中没有节点导入。 A
  `Uint8Array`交叉作为一个消息。 `send`返回`false`是背压，不是失败；一个抛出的错误，一个错误
  回调或`disconnect`关闭链接一次；关闭后的消息被删除；侦听器在关闭时被删除。
-**`webSocketLink(socket)`**在WebSocket（浏览器节点中的`ws`）上，结构类型：二进制帧,
  `binaryType = "arraybuffer"`；在套接字仍在连接时发送的消息会被缓冲，并在 `open` 上发送；
  一个已经关闭的套接字给出了一个关闭的链接;在`close`和`error`上关闭。 运输的`maxPayload`保持其
  硬帽（代码1009;每个部件的尺寸限制为4b）。
- 两者都按顺序传递整个消息并关闭两端，如`memoryLinkPair`。 他们住在`src/link/`。
-**心跳在每个链接类型**，在通道：每个链接保持一个`lastReceived`时间戳（更新在每个
  接收到的消息；发送不计数）和主机运行一个间隔定时器的所有链接（每个没有定时器
  消息）。 一个静默15秒的链路发送`ping`（一旦握手完成，`hello`是第一个）；对等方回答
  `pong`一次，从不在窗口后面排队。 一个沉默30秒的链接，包括握手，被关闭（它的
  参考文献go `loading`,3b)。 这两个数字都是主机选项;测试使用假计时器。 心跳检测到无声
  传输，而不是一个回答pings但扣留acks的对等体（由窗口和挂起的上限限定）。

## 比赛

路线和解决:

1. 当`resolve`运行时，两个持有一个地址：一个`resolve`，共享。
2. `resolve`拒绝或返回一个关闭的链接：持有停留`loading`；在持有时地址退避后重新解析
   存在;只有完成其握手的链接重置退避。
3. 在`resolve`运行时，每个地址的保留都被释放：它完成;链接被保留。
4. `authorize`拒绝或抛出：保持失败，地址的其他主体仍然解决。
5. 提供商处的放置不匹配：损坏的`invalid/placement`。
6. Worker重新启动：它的链接关闭；下一个链接的`hello`有一个新的化身；重新持有获取新的对象。
7. `host.close`在`resolve`期间：它的上下文被中止;它仍然返回的链接立即关闭。
8. 从父级对此主机不提供服务的类型的保留，并且没有路由：`unavailable`（永远不会返回
   父母）。

校长和继电器:

9. 一个标签发送`principal: { kind: "owner" }`在其持有：忽略（子链接）；持有作为标签的主体。
10. 服务器上的来宾处理程序`ctx.get`s一个worker类型：worker看到来宾（主体和化身）。
11. 服务访客的worker处理程序获取服务器类型：服务器看到worker（向上边界）。
12. 上行链路下降与中继持有：`loading`下行，中继呼叫在飞行`unavailable`,
    重新解析，重新持有相同的id和来源，新的`bound`转发；删除链接的消息的ack
    还在飞行下游无处可去。
13. 越过`loading`通知的tab调用在上游关闭时到达中继：`unavailable`。
14. 标签释放上游持有尚未发送的持有：已丢弃；已发送：已释放上游；消息
    交叉它被转发并被选项卡（Q1）忽略。
15. 标签链接关闭：一个`closed { origin }`到它中继到的每个上游链接（没有`release`或`cancel`）；
    worker释放源的保留并中止其调用；其跨越`closed`的消息将在
    继电器（原点消失了）。
16. 来自上游的`gone`：转发，中继保持忘记。
17. 在一个worker上拥有两个选项卡：两个源，所以永远不会有一条消息;每个选项卡的消息对它来说都是原子的。

流量控制:

18. 一个`ack`跨越一个`release`或一个接近的，或在飞行中没有跨越任何东西：ack计算每个来源的消息；一个
    在飞行中没有任何东西被忽略。
19. 两个工人的消息为一个标签交错在中继：发送者FIFO返回每个`ack`到它的工人。
20. 当选项卡慢时，来自worker的第一个`bound`：一次转发（选项卡源的worker窗口
    有它的空间，或者绑定在那里等待）。
21. 一个提交在一个worker上触摸一个tab的a和B，而这个tab很慢：worker的next中各有一个条目
    标签来源的消息，永远不要分裂。
22. 一个工作人员回答通过另一个工作人员的链接中继的同一来源的保留（或呼叫），或者一个选项卡
    发布：条目、通知或答复被删除；一个`bound`/`state`留空被立即确认给它。 A
    链接源中继什么：它的消息被忽略整个。
23. 挂起队列在窗口已满时溢出：下一个消息为该成员携带`[["r", value]]`。
24. 第一个绑定中的失败成员，常量和空变体：在`bound`（值，失败列表）中携带。
25. 超过N个呼叫：多余的等待在呼叫者的呼叫队列中；一个中继一次转发，所以一个工人计数在
    每个原点的大多数N;还有一个是协议错误。
26. 一个调用通过另一个变体重新绑定排队：拒绝`unavailable`。

链接和心跳:

27. IPC：子在`send`期间退出，或`disconnect`在飞行中显示消息：链接关闭一次。
28. WebSocket：`maxPayload`上面的一个框架关闭连接（1009）：引用去`loading`。
29. 一个仍在连接的WebSocket：`hello`和早期消息被缓冲，直到`open`。
30. 从不发送`hello`的对等体：在30秒后关闭。 双方同时ping：两者
    回答。
31. 被同步处理程序停滞超过30秒的对等体被关闭（记录：处理程序不得阻止该事件
    循环那么长）。

## 每跳成本

| 跳 | 工作 |
| --- | --- |
| 中继，每条消息 | 解码信封，交换原点（消息的一个浅副本），编码信封;复制一次到传出缓冲区（O（字节））的部分，从不解析;每个`bound`/`state`一个FIFO条目 |
| 继电器，每次保持 | 地址的参数检查过一次（路线准入，`authorize`） |
| 供应商，窗口免费 | 作为切片3a：每个触摸的持有成员每个提交一个编码 |
| 提供者，窗口满 | 每个op：一个路径键和一个映射查找（叶索引）；每个空闲插槽每个等待成员一个编码 |
| 供应商，每个来源 | 每个原点的窗口和挂起状态，持有；没有中继 |
| 消费者 | 作为切片3a，每个`bound`/`state`消息加上一个`ack` |
| 产地来源 | 中继上行链路上每条消息两个字节 |
| 心跳 | 每个接收到的消息写一个时间戳；一个主机范围的计时器 |
| 可信链接 | 没有`MESSAGE`架构检查 |

生产者端字符串差异不是4a的：文档通过普通字符串分配增长的提供者支付Delta的
O（长度）每次提交追加检测，直到它通过`appendText`（pi＃9265）写入。

## 基准

扩展`test/bench/`（手工，记录在`benchmarks.md`中）：通过中继提交到帧和字节（tab↔
server↔worker over memory links,and over real IPC and a loopback WebSocket);hold-to-live通过一个中继包括
进程内工作线程的`resolve`；用户节流到64KiB/s，摊位为1、10和60s，接收流
回复到一个500kb的视图（字节，追赶，发送者堆；生产者的提交时间与
编码）;来自一个选项卡的10,000次呼叫，另一个选项卡的延迟（p95）通过中继。

## 这片带走的结转

L6：受信任的链接跳过消息检查；第二个`bound`在绑定持有（现在在4a：上游重新持有）;
`PROTOCOL_VERSION`不变。 L7：`placement`（`invalid/placement`，不在指纹中）。 决定：C12（没有电话
学分；呼叫窗口）。 待处理队列和共享监视句柄更改（pi优先）。 §18的核心刻面图案
（从开始消息开始数据），如实施例13所示。 留给4b：撤销，跨主机周期,
`host.references`，`host.activity`，尺寸限制，压缩（结转部分4b）。 左边是：L6的
`map(bytes())`声明bug。 从4a评论（所有者，2026-10-24）：激活的`readyTimeout`涵盖了等待
以前的实例的拆解也是如此（在那里放弃的尝试没有打开任何东西）。

## 测试

- 主机种类和位置：地址和密钥；`placement`排除在指纹之外；第1节的每一行
  表;`invalid/placement`;投掷`placement`和`authorize`;永远不会回到父母。
- 路由：每个地址一个`resolve`，拒绝和退避（假定时器），一个封闭的返回链接，在
  持有而不是没有持有，`authorize`每主体，`host.close`中止`resolve`。
- 双面链接：服务器持有worker类型，并通过一个路由链接为worker持有的服务器类型提供服务;
  通过服务器从worker到worker；一个应用自己的消息并转发标签源的主机，每个
  得到消费者的认可。
- 委托人：第4节表的每一行（来宾`ctx.get`、远程`self.get`、本地`self.get`、`host.get`）
  通过一条路线），一个伪造的`principal`从一个标签被忽略，向上的边界，两个具有相等本金的起源
  钥匙，但不同的化身。
- 中继：id保持在源下的两种方式，每个下游链接的源永远不会重复使用，一个工人的条目,
  另一个工人持有同一来源的通知和答复被删除（一个与自己的工人转发的混合消息）
  只有条目，一个清空的条目一次确认）；没有在二进制中继（计数器）解析的部分；上游丢弃（`loading`，调用
  `unavailable`，用相同的id和原点重新持有，`bound`与另一个变体）;下游下降（`closed`每
  工作者）;`gone`;混合编解码器（二进制选项卡，文本工作者链接）。
- 流控制:K=2与一个缓慢的消费者;折叠通过叶索引和帽;一个`bound`等待一个插槽,
  当它的对象离开`live`时，返回挂起；每个原点一个窗口（一个停滞的原点折叠，另一个
  继续接收）；`closed` 按源；通过中继：每条消息一次性转发，每条 `ack` 返回其
  工人在两个工人之间的顺序，一个派生超过两个持有一个缓慢的标签永远不会撕裂。
- 呼叫：n窗口，FIFO呼叫队列，释放和`gone`释放插槽一次，一个排队的呼叫跨越
  变体更改重新绑定，每个来源在提供者处N（再一个关闭链接；一个未知的保留首先被忽略）,
  id相等的两个方向的呼叫。
- 传输和心跳：IPC与一个真正的`fork`（一个小测试）和一个假端口（`send`返回false不是一个
  关闭）;WebSocket over `ws` loopback and a fake socket(connecting buffer,already closed);silence before `hello`,
  一个没有ping的繁忙链接,一个半开的链接在30秒关闭,同时ping;定时器和监听器释放.
- 成本保护：没有在二进制中继解析的部分；每个释放的插槽每个等待成员一个编码；没有`MESSAGE`检查
  可信链接；每条消息没有计时器。
- GC：一个释放的中继保持，一个关闭的路由链接，一个下降的下游链接，挂起的`resolve`服务员，呼叫
  队列，一个`closed`之后的挂起队列，接收到的缓冲区在处理后不被部分保留。
- 示例：`12-routes.ts`（服务器路由到进程内worker，访客的`ctx.get`通过它），`13-relay.ts`
  （tab，server，worker over IPC和WebSocket;worker的`SessionInfo`从它的开始消息），`14-flow-control.ts`
  （一个慢标签：在提供者处折叠，并通过中继折叠在每个来源的工作者，而一个快速标签保持
  收）。

## 大小

大约2,500-3,000个已更改或新的源线（双面链路、路由、主体、有源的中继、两个编解码器中的不透明部分、挂起队列和呼叫队列的流控制、两个传输、
心跳），加上待处理队列和监视句柄的pi更改。 测试和例子同样多。
