# Chord v2：目标设计

Chord v2（`packages/chord/src`，包的根导出`@earendil-works/chord`）的设计以及应用程序（playground，p3）如何使用它：**每个规则的一个当前语句**（所有者,
2026-10-24). 每个决定都记录在决定日志`packages/chord/docs/decisions.md`（历史记录和
原因，保持完整）并在同一提交中折叠到本文档中。 在构建规则的地方，切片被命名
(`slices.md`);代码遵循本文档。 它取代了`apps/p2/docs/target-design.md`。

标记：一切都决定了，除非标记**需要决定**（问题与一个例子，然后选项;没有在这样的
一个块结算;第26节列出了他们所有）。 **（结转）**标记v2保留的今天Chord的行为
没有新的决定。 API名称是工作名称。

内容：1目标·2概念·3主机和链接·4主体·5对象类型·6对象·7引用·8ctx ·
9文档·10存储和存储·11种状态·12派生·13本土化·14例程·15作业·16面
·17个注册表·18个启动数据和平台绑定·19个状态*20个输入到正在运行的工作·21个重新加载和推出
·22线*23个可选组件·24个Durable集成*25个应用程序：所有权和移植·需要26个决策·27
版本和适配器·28构建：切片·29遥测·30成本模型·31拒绝

---

## 1. 目标和原则

1. **无需重新启动即可重新加载。**插件的新代码在正在运行的应用程序中接管：主机继续运行；数据打开
   连接和正在运行的工作在他们可以的地方生存。 重新加载是明确的（按钮或命令），永远不会保存。
   基代码（Chord，应用程序运行时）重新启动主机。
2. **所有权。**每个事物都有一个拥有的对象，它属于最小的对象。 所有者持有数据,
   在其方法中执行其规则，并提供其他人需要的操作。 没有人能通过它。
3. **工厂申报，Chord激活。**工厂是同步的，只声明;Chord执行激活。
   工厂获取的句柄在对象的整个生命周期中都有效。
4. **只在对象土着。**OS级值由拥有它们的对象打开和关闭，并到达其他
   插件只能通过该所有者的方法，状态或注册表项。
5. **错误看起来像断开连接。**没有请求id框架；消费者处理失败的调用，因为他们处理掉线
   链接。 引用自行重新持有。
6. **标记工会，总是。**国家、结果和结果受到`kind`的歧视；每个国家都准确地携带其
   自己的领域。
7. **可移植内核。**主机是一个逻辑标识加上一个化身；面可以预先导入；值是
   JSON加上独立于传输的字节。 节点优先;Cloudflare Durable对象和类似的停留可能。
8. **上下文最后。**参数是必需的参数，然后是上下文（`ctx`或Durable `Context`），然后
   可选参数：`self.tx(fn, ctx)`,`handle.change(key, fn, ctx)`,`chord(fn, context)``job.start(args, ctx,
   { key })`(业主,2026-10-21)。
9. **几个概念，没有仪式。**没有特殊的目录，没有`defineNative`，没有lints站在设计。
10. **与Durable对齐**（所有者，2026-10-27）：其中Chord和Durable解决相同的问题（提交，行,
   载，存储错误，watch），它们使用相同的规则和机制。

---

## 2. 概念

| 概念 | 它是什么 |
| --- | --- |
| 主机 | 一个参与者（一个进程，一个选项卡，一个执行）：一个逻辑标识加上一个化身 |
| 连结 | 两个主机之间的连接 |
| 主机类型/地址 | 可寻址主机/一种主机的类型描述(`Session({ id })`) |
| 切面,切面 | 插件对一种主机类型的声明：它所服务的类型，它的贡献；没有它自己的状态或行为 |
| 对象类型 | 合同：名称、params（哪个实例）、主机地址、成员、版本 |
| 对象 | 每个实例（类型，params，主键）;`local`：每个（类型，params） |
| 校长 | 谁打电话；由链接盖章，由应用程序输入 |
| 参考资料 | `get`返回的东西;保持它的对象活着;在等待时活着和水合 |
| 活动会员 | 一个对象发出的JSON值（`self.events`），在发出之前传递一次给绑定到它的引用（通过链接，每个线保持：共享一个引用在绑定后得到什么，§7），从不保留；用`ref.member.on(listener, ctx)`阅读，订阅（第11节） |
| 文件 | 对象拥有的命名JSON值，写在事务中 |
| 派生;派生 | 从监视对象计算的值 |
| 命名查询 | 商店在名称下提供的查询，其参数模式在合同中（`queries`，`self.queries`，第11节；切片14） |
| 实时查询 | 通过提交保持最新的行：所有者自己的窗口（`self.query`），或由商店主机（`self.liveQuery`）上的任何对象读取的命名查询（第11节） |
| 名单 | 一个命名的查询或一个有序的成员一个屏幕加载更多的：它的行从订单的开始到一端（`self.list`，第11节；切片14，ERNDL-1317） |
| 订购会员 | 提供者以声明的总顺序在内存中保存的行，其中列出了读取（`ordered(Row, { key, order })`，`self.ordered`，第5,11节；ERDL-1317） |
| 缓存表 | 通过提交步骤保存在内存中的表的行，在声明的索引（`byEq`，`byPrefix`）和有序索引中归档，同步读取（`self.cache`，第10节；ERDL-1354） |
| `cached`会员 | 所有者缓存的记录（行、键、索引读取器可以读取）主机上的其他对象在步骤检查中读取（`cached(cachedFacts(...))`，第5、6节；ERNDL-1354） |
| 步骤检查 | 事务声明的函数，在其提交步骤中在缓存上运行；抛出拒绝提交（第6节；ERDL-1354） |
| 列集 | 它的合同为其他插件的条件和连接声明的表的列（`defineColumns`，第10节；切片14） |
| 探头 | 一个键控语句，在再次运行读取之前，提交询问写入的行是否可以在读取中（第10节;切片14） |
| 入场人次 | 在构建或启动任何东西之前，远程类型或路由的决定：工厂的类型化值，或拒绝（第3、6节；第14节） |
| 土着人 | 用`self.open`打开的操作系统级值；仅在对象中 |
| 例程 | 物体的站立行为：`self.on(source, fn)`，`self.onLive(fn)` |
| 工作 | 拥有的工作调用的启动时间比它长：意图、运行、完成；每个运行的可选状态文档 |
| 登记处 | 所有者的扩展点：每个贡献者一个贡献，由所有者组成 |
| 共享商店 | 在每个主体`remote`视图后面一次保存共享数据的`local`对象 |
| `ctx` | 每个调用：取消、主体、调用范围引用 |
| 修订本 | （服务器化身，序列）：主机运行的完整代码集 |

---

## 3. 主机和链接

### 角色

节点应用程序有一个形状:

```
client client client      browsers, TUIs: not addressable
   └──────┼──────┘
        server            exactly one, addressable
   ┌──────┼──────┐
worker worker worker      addressable by a typed address, started on demand
```

| 角色 | 可寻址 | 校长来自 | 生命周期 |
| --- | --- | --- | --- |
| 客户群 | 非也。 | 其链接的认证 | 自己连接 |
| 服务器 | 是的，一个 | 自己的宣言 | 跑步 |
| 工人 | 是的，很多 | 由家长盖章 | 由应用程序按需启动 |

客户端只服务`local`类型（它们不可寻址）：没有主体或没有地址的主机。
要服务远程类型（声明错误：`load`离开该插件并报告它，重新加载将其保留在其上
旧代码；远程对象由服务它的主机的主体拥有，所有者,
2026-10-24;并由其主机地址，所有者，2026-10-29放置）。 目前没有客户供应商（所有者）,
2026-10-28):客户端功能（相机，WebMCP工具）通过所有者的请求进行客户端回答
（第20节，问题服务）。 客户的本地
调用没有主体；客户端在服务器上调用的内容将加盖客户端经过身份验证的主体。
客户端仅通过中继的服务器到达工作人员；工作人员也通过服务器到达彼此。 A
分离的进程（例如终端主机）将是服务器的另一个子类。 不是主机的东西：一个代码
模式沙箱（worker内部的工作线程），远程环境守护进程（它们自己的协议，由对象拥有）,
其启动器后面的TUI沙箱（启动器仅传递帧）。 Durable对象部署是由
的边缘（第24节和研究说明）。

### 主机种类和地址

```ts
export const Server = hostKind("server");
export const Session = hostKind("session", { id: str() });      // params like a contract's

export const Notes = remote("notes", {
  version: 1,
  params: { session: str() },                                   // flat record of required scalars
  hostAddress: ({ session }) => Session({ id: session }),       // a typed function of the params
  state: { … }, methods: { … },                                 // and ticks, what an admission grants (§5)
});
export const Catalog = remote("catalog", { hostAddress: () => Server(), … });
```

- `hostKind(name, params?)`声明一种可寻址主机；它的params遵循合同的params策略
  （第5节）。 `Session({ id: "S1" })`是一个**地址**：`{ kind, params, key }`，像身份密钥一样构建的密钥
  (`session|S1`);当两个地址的密钥是相等的。 应用程序代码中不显示主机名字符串。
-**`hostAddress`**（所有者，2026-10-21为`placement`，重命名为2026-10-29）是返回的params的类型函数
  服务对象的主机地址，每个`remote`合约都需要（所有者，2026-10-29）；`local`
  合同没有。 它不是合同指纹的一部分;一个改变的规则表面为拒绝（下图）。
-**`params`**(owner,2026-10-21;was `input`)在其类型的对象中选择实例，并且是其类型的一部分
  身份（第5节）。
-**调用方计算地址**并将其发送到`hold`中；一个仅通过该地址中继路由的主机和
  永远不需要合同或解析解析。 **提供者再次计算它**从params：一个保留命名这个
  提供程序的代码放置在其他地方（代码偏斜）的主机等待未绑定的`version`(`failed { waiting }`,
  `invalid/host_address`,dependency model§1;slice7a);命名另一个主机地址的保持被中继，从未被服务
  这里（错误的持有永远不会被提供相同名称的中继捕获）。 这些检查（和继电器的
  `authorize`，以及提供者对其合同和接受版本的承认，§5）在新持有时运行
  加入持有的远程对象的引用（§7）使用持有的远程对象，而没有新的提供者或中继接纳或
  快照，同时旧的尝试在重新加载后耗尽；消费主机仍然放置并承认它（它的
  params，`hostAddress`，路由的`authorize`）在查找之前（决定"引用共享一个线保持"）。
-**每个引用都是一个请求**（依赖模型，切片7a）：它有一个持有者（一个尝试，一个调用，外部代码,
  一个链接的对等体），只有当它的持有者结束它时才结束（释放，呼叫建立，一个getter放弃，对等体的链接
  或源关闭，撤销，主机关闭），从来没有因为它的提供者丢失，消失或不适合。
  连接持有的远程对象的远程引用（§7）是该主机上该对象的持有者；提供程序看到一个
  保持（决定"引用共享一个线保持"）。
-**在主机上的引用，或到达其中一个链接的保留，只按地址（切片4a）去**;
  切片7a：对消费者的主机没有同名检查）:

| 个案 | 去 |
| --- | --- |
| `local`型 | 这里 |
| 一个`remote`类型，其主机地址（从params计算）是这个主机的地址，在这里提供或不提供 | 这里 |
| 一个到达的持有者命名这个主机的地址 | 这里 |
| 地址（计算或由保留命名）是此主机具有路由的类型 | 通过该路由的链接（地址的参数检查了该类型，然后是`authorize`） |
| 否则（远程类型） | 在父链接上；到达*on*父链接的保留永远不会发送回它：`unavailable` |
| 没有父链接：主机从来没有一个 | `unavailable` |
| 没有父链接：它是下降（一滴） | 在父路径`loading`上等待，直到下一个链接（设计审核，2026-10-27） |

  抛出的`hostAddress`或`authorize`失败了与该错误中断的请求;一个参数失败的地址
  种的支票坏了`invalid/host_address`。
-**发布门**（slice7a）：在主机首次发布之前到达其链接的保留（`load`'s
  批声明）还没有放置：它是`loading`，发布放置它（一个worker先连接,
  W6)。 门只持续同步设置，从不持续激活，所以它不能死锁。 **这个主人自己的
  在调用`load`之前的请求**（`get`、`hold`、`registry`、根的`ctx.get`）将等待发布
  没有人开始：他们一次抛出`not_ready`，"先调用`host.load`";一个没有任何加载调用的客户端主机
  `load([])`（决定"等待的错误立即报告"（a），2026-11-03;p2端口的footgun1）。
-**然后选择的提供者被检查**（这里：服务，版本和指纹，参数，提供者的
  自己的主机地址检查;在路径上:在提供者主机). 版本检查从不查看同名注册
  其他地方。 检查发现什么:

| 检查发现 | 的请求 |
| --- | --- |
| 合适的供应商 | 绑定（到这里的对象，或路径上的保持） |
| 尚未出版 | 未绑定`unpublished`:`loading` |
| 没有人在其地址提供名称（或将其作为其他类型） | 未绑定`not_served`：`failed { waiting }`（`unavailable`"x不在这里服务"） |
| 没有合适的版本，在同一版本不同的指纹，提供者在其他地方计算的主机地址 | 未绑定`version`：`failed { waiting }`（`contract_mismatch`，`invalid/host_address`） |
| 一个注册表服务，但它的第一个`compose`（或读者的版本映射）抛出 | 未绑定`compose`：`failed { waiting }`（§17） |
| 路径没有链接（一个下降，一个路由解析） | 在路径上：`loading` |
| `authorize`拒绝，无效params，一个循环 | `failed { broken }`，从不索引 |

  等待名称的未绑定原因在决定它们的主机上编入索引：消费者的主机
  对于在那里提出的请求，提供者的主机请求通过链接到达（在那里被拒绝；`retry`
  重新运行它的开始）。 提供名称的发布（`load`，或重新加载的提交，它只唤醒
  它服务的名称，切片7b）唤醒它的请求，这些请求再次运行它们的检查
  （拒绝保留发送`loading`，然后发送`bound`或`failed`）；没有新的消息类型。 索引条目在请求时执行
  结束（GC测试）。 消费者永远不会自己重新持有请求：没有退避，没有轮询。
-**A request waiting unbound is reported**（决定"等待的错误一次报告"（c），2026-11-03）：一个
  在发布后用一个原因索引（`not_served`，`version`：这里的参考，这里的保留拒绝了一个
  名称）和一个注册表值等待，而它没有（一个停放的`self.registry`，一个`host.registry`：`not_served`,
  `version`，`compose`;每个值一个等待，而不是每个服务员）在5秒后通过`onError`报告一次作为
  `unbound_long { waitingFor, error, since }`(`waitingFor`类型名称或`registry <name>`,`error`原因,
  `since` `Date.now()`时间）;它像以前一样一直等到它的`readyTimeout`。 每台主机一个时钟，一个定时器
  最早的等待尚未报告（每个请求没有计时器）;绑定，结束或被唤醒的等待离开它，并且一个
  醒来，离开再次开始重新绑定。 报告决定它的主机：持有提供者的消费者
  主机拒绝看到`failed { waiting }`，提供者主机报告。 不是`parked_long`，报告尝试
  （一个对象）停在它的`readyTimeout`后面，不管它的阻塞器（包括加载）；一个`self.get`等待未绑定
  获取两者，`unbound_long`用于5s之后的请求，`parked_long`用于稍后的对象。

### 底层主机API

```ts
// server.ts
const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });
server.route(Session, {
  authorize: (p, address) => p.kind === "owner" || p.kind === "server" || (p.kind === "guest" && p.session === address.params.id),
  resolve: async (address, context) => {
    const child = fork("worker.ts", [], { serialization: "advanced" });   // no `signal`: see below
    child.send({ id: address.params.id, init: await initFor(address.params.id) });   // the app's own start message
    return { link: ipcLink(child), principal: { kind: "worker", session: address.params.id }, trusted: true };
  },
});
await server.load([{ name: "@app/core", facet: coreServerFacet(config) }, ...serverPlugins], ctx);

wss.on("connection", (ws, req) => {                     // an entry point: app or adapter code
  const principal = authenticate(req);
  if (!principal) return ws.close(4401);
  server.accept(webSocketLink(ws), { principal }, ctx);
});
radius.onChannel((ws) => server.accept(webSocketLink(ws), { principal: { kind: "owner", access: "relay" } }, ctx));
```

```ts
// worker.ts: connect first (W6), then load; start data through the core facet (section 18)
const { id, init } = await startMessage(process);
const worker = createHost<P>({ address: Session({ id }), principal: { kind: "worker", session: id }, onError });
worker.connect(ipcLink(process), { principal: { kind: "server" }, trusted: true }, ctx);   // stores may reference server types
await worker.load([{ name: "@app/core", facet: coreWorkerFacet(init) }, ...workerPlugins], ctx);   // serves SessionInfo
await (await worker.get(Harness, {}, ctx)).resume(ctx);              // tasks run only after every plugin loaded

// a browser tab
const tab = createHost<P>({ onError });
await tab.load(webPlugins, ctx);
tab.connect(webSocketLink(new WebSocket("/chord")), { principal: { kind: "server" } }, ctx);
const notes = await tab.get(Notes, { session: "S1" }, ctx);   // tab → server → route(Session) → worker
```

```ts
// a test: everything in one process
server.route(Session, {
  authorize: () => true,
  resolve: async (address) => {
    const [up, down] = memoryLinkPair();
    const principal = { kind: "worker", session: address.params.id } as const;
    const worker = createHost<P>({ address, principal, onError });
    worker.connect(up, { principal: { kind: "server" } }, ctx);          // W6: connect, load, resume
    void worker.load([{ name: "@app/core", facet: coreWorkerFacet({ id: address.params.id }) }, ...workerPlugins], ctx);
    return { link: down, principal };
  },
});
```

不要将`context.abortSignal`传递给`fork`：`host.close`中止它，这会杀死worker并使Node发出
在没有处理程序的情况下崩溃应用程序的`error`事件。 Chord关闭`host.close`处的链接；worker在其
父链接关闭。 `resolve`返回worker加载前的链接（worker先连接，W6）：make
稍后，链接将使worker的`hello`未读，并且心跳将在长时间的`load`（切片）期间关闭它
10的规范审查;这里曾经担心的僵局不会发生：7a的障碍在等待另一个障碍时结束了第一次通过
主机）。 Workers组件（§23）执行此操作。

| 打电话 | 意义 |
| --- | --- |
| `createHost<P>({ address?, principal?, ...options })` | 带有地址：可寻址，只服务放置在那里的对象，在自己的主机上充当`principal`;没有：客户端。 `P`是应用程序的主要类型 |
| `load([{ name, facet }], context)` | 带有插件名称的方面（插件根目录中的文件夹路径，`acme-suite/polls`：无效的名称是编程错误，`load`在更改任何内容之前抛出；重复的被拒绝并在`failed`中列出）；运行每个方面的设置，将所有这些都发布在一个批处理中（类型和注册表服务，注册表组成一次，贡献；等待发布的请求放在它之后；有贡献的注册表，没有提供者报告`registry_undeclared`），然后等待启动障碍（第21节：第一节：第一节：第一节：它的主机生存期对象的结果，切片7a）；一个插件，其设置抛出被遗漏并报告（`load`与`{ failed: [{ plugin, error }] }`解析，决定"每个插件在启动和重新加载"）；运行一次。 加载器是适配器；基本代码以相同的方式传递其核心方面 |
| `reload([{ name, facet }], context)` | 在`load`之后的完整新插件集（作为相同对象传递的facet是一个不变的插件）：暂存，然后一次提交，然后更改或删除插件的每个对象都有其命运;用报告解析（新代码失败的插件保留其旧代码，列在`failed`中）;在任何更改之前抛出一个无效的插件名称;一次一个（第21节，切片7b） |
| `connect(link, { principal, trusted?, codec? }, context)` | 指向父级的链接，最多打开一个；一旦它关闭（一个下降），`connect`就会接收下一个，并且父级上的每个远程引用都会再次保存在它上面。 `principal`=父母是谁 |
| `accept(link, { principal, admittedOrigin?, trusted?, codec? }, context)` | 来自孩子的链接；持有和调用它作为`principal`；`admittedOrigin`：入口点承认链接的web来源，其调用读作`ctx.admittedOrigin`（§4） |
| `route(Kind, { authorize, resolve, admit? }, context)` | 如何到达某种类型的主机（下图）；在`load`之前调用，每种调用一次；到达其链接的工作在`context`下运行；返回一个`RouteHandle`：`retry(address)`再次解析地址（D10b），`suspend(address)`停止解析，直到`retry`（R1）并说它是否挂起（持有），`recover(address)`是`retry`，但它留下了一个挂起的地址（ERNDL-1293）） |
| `get(Type, params, context, { readyTimeout? })` | 一个引用，一旦它的对象是活的，通过`loading`，`failed { transient }`和`failed { waiting }`直到它的`readyTimeout`（第7节）;在`load`之前，它立即拒绝`not_ready` |
| `hold(Type, params, context, { readyTimeout? })` | 一次跟随其对象直到释放的引用（第7节）;在`load`之前，它抛出`not_ready` |
| `close(context)` | 关闭链接（子，路由，然后是父），然后一次结束每个对象并将它们撕下来，最后一个首先上线（原因`close`）;拒绝与本机的`AggregateError`关闭抛出 |
| `revoke(r, context)` | 撤销(第4节;第4b片) |
| `root(fn, context, { principal? })` | 对象外部代码的调用范围（Durable钩子、CLI、HTTP请求）：`fn`获取处理程序的`ctx`，在`fn`设置、`context`中止或主机关闭时密封（slice8D3，第8节）；省略的`principal`充当主机，显式`undefined`匿名运行（slice10） |
| `registry(R, context, { readyTimeout? })` | 注册表`R`的代码外部对象的组合值，一旦它是可用的;虽然它没有它等待到它的`readyTimeout`，然后拒绝与最后一个错误（切片8，7a，第17节）;在`load`之前，它一次拒绝`not_ready` |
| `usableRegistry(R)` | 相同的值同步地，当它现在可用时（`registry`在这一刻将解决的问题：一个谓词，一个组合或一个最后一个好的失败），其他`undefined`：在发布之前（也在`load`之前），没有提供者，在第一个好的`compose`之前，一个没有在这里提供的版本，从`close`开始。 它不会等待任何东西，因此组件的第一次渲染或终端的第一次绘制具有值（`useRegistry`，`TuiScope.registry`，§23;ERDL-1744） |

**`createHost`的选项：**`address`，`principal`，`principalKey`（第4节;每个主机上的相同功能）,
`telemetry`(第29节),`onError`,`closeTimeout`,`readyTimeout`,`heartbeat: { ping?, close? }`,`callWindow`(第29节)
调用窗口，它宣布在不受信任的链接，10,000）和`eventWindow`（它自己的`event`消息未确认每个链接
和原点，32;下面，"流控制"）;后来`revokedBy`
（第4节，切片4b）和`store`（第10节，切片6a：商店，由应用程序用`openStore(backend, ctx)`打开
并在`host.close`之后用`store.close(ctx)`关闭应用程序;主机从不关闭它）。 **`onError`**接收在
背景，作为一个标记`HostError`：`listener_error`（一个watch监听器），`delivery_failed`（一个帧传递
扔),`activation_failed { object, failure }`,`close_failed { object, native, error }``close_timeout { object,
native }`, `drain_timeout { object }`, `protocol_error { error }`, `link_closed { reason: "heartbeat", role }`(slice15
§4），`resolve_failed { address, error }`;后来的例程
错误(片5),`derive_failed { object, member?, error }`(a获得的计算扔了，每一次失败的情节，切6a)，登记册'`registry_conflict { registry, message, plugins }`,`registry_failed { registry, error }`,`contribution_failed { registry, plugin, type?, error }`和`contribution_refused { registry, plugin, type?, version }`(每一次每一集，切8),`object_failed { object, failure }`(一个活动对象的失败，切6a，`broken`；重新装载的命运，其开始扔了，或者一个新的主机生物体的启动后重新加载的承诺，`broken`，目的除去和重新装载会；`transient`当`self.follow`源失败的，片6b R4； `failure`其中值是一个`FailureCause`,`error`否则，2026-10-27),`reload_step_failed { step, name, error }`(a步骤的一个重载后，其承诺把对一个项目，一个故障在Chord：报告的未经申报的注册`name`，或者醒来一请求等待`name`，它可以让走的什么了，并且结束的错误；重新装去上，第21),`follow_failed { object, error }`(a `self.follow(over, attach)`源失败的话，生活：成员是失败的，对象；每一次失败的情节，ERNDL-1191; 还有一个有序的来源是失败的，一旦每集的来源，而其列失败悄悄地，ERNDL-1317，报告上一个microtask一次失败的话是适用的，ERNDL-1381),`query_failed { object, query, error }`(a住读的运行失败之后，其对象去住，一旦每个情节；对清单超过一个有序的成员的失败，其路径或`project`，扔，`query`成员的标签，报告上一个microtask一次失败的话加), `job_interrupted { object, job, id, restarts }`(一个持续运行结束时重新启动的限制，切6b D6)，`parked_long { object, waitingFor, state, since }`(试图停放超过其`readyTimeout`，不论其拦截，每一次停车的情节：一个诊断的环跨主机开始在同一时刻或一个漫长的等待,切7a，审计A11,§6)，报告中的错误，否则看起来像缓慢(决定"的错误，等待是报告的一次"，2026-11-03):`registry_undeclared { registry, plugins }`(在一个出版物，出 或者当一个主机生物体的贡献输入登记处提供的捐款并没有提供这里，命名它作出贡献的插件；再次只有一次他们改变)，`unbound_long { waitingFor, error, since }`(请求等待未公布后，下)和`transaction_cancelled { object, error }`(§8)，并`storage_failed { error }`
（切片6a），每个应用程序必须处理：Chord永远不会结束进程,
该应用程序将使用自己的代码退出其主管或重新打开。

**超时**是主机选项；代码中没有固定数字。 两个主机超时(C13,所有者,2026-10-22):

| 超时时间 | 边界 | 主机默认值 | 复盖 |
| --- | --- | --- | --- |
| `closeTimeout` | 本机的`close`（然后报告为可能的泄漏；其余的继续）；结束对象正在运行的处理程序的泄漏（调用者立即被拒绝） | 30 s | 每本机：`self.open(open, close, { closeTimeout })` |
| `readyTimeout` | 激活尝试自己的步骤（包括对前一个实例的拆卸的等待；在尝试停靠在其依赖项上时暂停，切片7a）；getter的整个等待；在引用加载时进行的调用等待多长时间（停泊截止日期） | 60 s | 每`get`/`hold`/`registry`:`{ readyTimeout }` |

停泊截止日期的每个类型复盖没有建立（只有当一个真实的案例需要它）。 后期切片的超时属于
它们的机制：重新启动的旧尝试以`reloadDrainTimeout`为界（默认为5s，最多为`closeTimeout`;
第21节），一个作业`finish`备份1s到60s，提供者侧`linger`是每个类型；重新加载没有安装超时
（它需要应用程序的上下文，切片7b）;只有在案例需要时才会复盖每个类型的漏极（第26节）。 路线的`resolve`由应用程序限定。

-**化身**是由Chord（uuidv7，从pi-ai复制的代码，没有依赖性）生成的，从不传入，并携带
  在链接握手（`hello`）中：另一方将重新启动视为相同身份的新化身;
  引用它重新持有。
-**`uuidv7()`**（根的导出）是相同的生成器，用于应用程序自己的新UUID id（行的键，记录的id）:
  ids一个进程的生成器薄荷糖按照它铸造它们的顺序排序（包括一个时钟返回），所以新的密钥
  在他们的索引中坐在一起，而不是在它的任何地方。 这是局部性，而不是顺序：其他进程的id
  只按毫秒交错，另一种格式的键在它们排序的地方排序，薄荷顺序不提交
  秩序。 从密钥（UUIDv5）派生的id是应用程序的制作：Chord没有帮助它。 Chord自己的随机
  Uuid也是uuidv7：文件索引的文件夹id（存储），遥测记录器的服务器的span-id范围
  存储和worker，以及替换worker数据的导入工具包的备用目录。 Id是不透明的，所以
  在保持原样之前，使用随机（v4）id存储的行。
-**入口点不同**（环回或隧道WebSocket服务器，半径拨号和传送通道，一个DO边缘,
  内存），因此内核没有`listen`;每个入口点进行身份验证并调用`accept`。 半径不再需要
  冒充一个带有秘密头的环回请求。
-**应用程序代码，而不是Chord：**启动进程，初始化数据，身份验证，保持活动决策。 帮手只有在
  应用程序重复相同的代码。
- 与今天的Chord相比：相同的形状（`createHost`，`connect`，`accept`，`route`，`load`）;gone are string host
  名称和前缀解析、应用管理的代、重复的`upstream`选项、`opaque`运行时对象和
  内核内部的loader。
-**工人保持活力**工作在p2：工人计数，应用程序的主管决定。 **`host.activity`**(切片4b;
  所有者，2026-10-24）是`{ references, calls, jobs, lingering }`的JSON `Watchable`：持有通过链接到达,
  方法调用在此主机上运行，运行作业，提供程序端延迟对象。 计数器被保存在工作的地方
  发生；一个变化标记它脏，它最多发布一次每个微掩码与变化。 一个固定装置
  这里从它的到达到它的结束，绑定或不绑定（一个等待丢失的提供者保持工作线程活着;
  切片7a）；保持此主机中继在其目的地计数；同一主机绑定不计数。
  `host.references`(§19)仅列出绑定持有者：同主机绑定和到达线持有者。 A的几个参考文献
  共享一个保留（§7）的消费主机在那里有一个条目，在这里有一个计数，直到该保留结束。 核心代码
  报告它和Durable任务（核心`Harness`）；当所有任务都为零时，服务器的主管将停止工作程序。
  空闲时间（p2：5分钟，每秒检查一次）。 Chord提供计数，无空闲逻辑。

### 路线

```ts
host.route(Session, {
  authorize(principal: P, address: Address<typeof Session>): boolean;
  resolve(address: Address<typeof Session>, context: Context):
    Promise<{ link: Link; principal: P; trusted?: boolean; codec?: Codec; opened?(incarnation: string): void; refused?(): void }>;
  admit?(principal: P, address: Address<typeof Session>, self: AdmitSelf): Watchable<Admission<null>>;   // slice 14
});
```

-**`authorize`**运行在路由上的每个持有，持有的主体（第4节），在任何事情之前
  启动；`false`失败保持中断`forbidden`。
-**`resolve`**每个地址一次最多运行一次：第一次持有启动它，后来持有等待相同
  链接。 返回的主体标记在该链接上;`trusted`和`codec`至于`accept`。 其`context`为
  仅在主机关闭时中止；之后返回的链接被拒绝。 一个`resolve`，它的持有者都是
  同时发布完成并保留其链接（一个产生链接的工人开始，即使它的第一个链接完成
  请求者离开）。 **在其地址仍被暂停时完成的`resolve`没有人服务**（决定"A"）
  在其地址仍然暂停的情况下完成的解决没有人服务"，ERNDL-1293）：在
  worker starts挂起地址，而start的结果，链接或拒绝，就是stop的。
  拒绝：`refused()`，当结果有一个，那么链接关闭;持有人，如果地址仍然暂停
  在那个close之后（它的close listener可能是`retry`，或者释放最后一个holder，它忘记了暂停），等待
  `failed { waiting }`"暂停"。 `refused`是启动器学习它的方式，因此它将该worker停止为停止，而不是
  崩溃（单独关闭是没有迹象的：心跳也会关闭链接，而链接的换行可能会关闭它
  否则）;它永远不会被调用路由所采用的链接，并且它和链接的密切监听器都不会抛出。
  拒绝（启动的worker在返回其链接之前死亡）不是路由失败：未报告
  （`resolve_failed`），由于地址失败而不保留；持有者等待暂停。 启动失败的启动器
  因为它自己的报告本身（工人组件的`worker_failed`）。 "仍然暂停"是在
  时刻`resolve`完成。 同时为一个持有者解除的悬挂（`retry`，或最后一个持有者的释放）
  然后是一个新的保留）像往常一样接收链接，然后拒绝也没有人：地址再次解析
  （D120：这样的电梯要求启动;新的`resolve`在没有悬挂的情况下运行，所以它的拒绝是一个
  失败）。 最后一名持证人的释放被解除，没有人在完成时持有该地址
  没有开始：链接被拒绝，地址去了，拒绝让它去（D131），所以停止暂停它
  仍然停止其工人。 两端的`chord.resolve`跨度`refused`（无错误
  状态；拒绝的消息在其`error`属性中）。 永远不会解决的`resolve`是应用程序的（它限制了自己的`fork`）;getters仍然超时。
  `opened(incarnation)`，当返回时，在链接的握手中调用一次，主机的化身在
  另一端（它的调用'`ctx.incarnation`），在主机发送的任何其他东西被处理之前和这个主机之前
  在链接上发送（worker组件将其记录在其状态中，§23）;永远不要用于在其之前关闭的链接。
  握手。
-**失败并重新解析**（slice10R2，所有者，2026-10-30;替换每个地址退避）：路由没有
  计时器。 一个被拒绝的`resolve`（报告的`resolve_failed`;同步抛出的`resolve`是相同的拒绝,
  在启动它的调用中确定：工人组件对失败地址的解析是这样做的，D176）或
  返回的链接已经关闭，使路由的持有者失败
  它的错误（`failed`，而不是一个无休止的`loading`）;路由再次解析只为一个新的持有（引用
  在这样的地址上加入一个持有的远程对象，§7，算作一个），
  `RouteHandle.retry(address)`，或者在持有存在时地址的链接丢失后（一个健康的链接的丢失）
  立即恢复;崩溃的工人是否回来是`resolve`的答案）。 `RouteHandle.suspend(address)`
  （R1）停止解析地址，而它有持有人，直到`retry`或其最后一个持有人：他们等待`failed {
  waiting }` "suspended" once its link is gone (a `resolve`同时运行没有人，上面）;一个参考
  同时自行持有并失败`unavailable`（它加入没有持有的对象，§7）。 `RouteHandle.recover(address)`是
  `retry`，除了一个挂起的地址保持原样：一个失败的地址现在再次解析如果持有，一个
  挂起的一个保持挂起（滚动清除失败使停止的地址停止）。 要重新连接的网络路由
  在其`resolve`中保持自己的政策。 Worker组件回答失败地址的`resolve`及其存储
  一次失败：工人永远不会自己重新启动（§23）。
-**一个路由的入场**（切片14，`slice-14.md`§2.3;`host/route-admission.ts`）：与`admit`，路由询问
  在一切开始之前。 每个（主键，地址）一个决定，保留路线，后问
  `authorize`，由那些持有者共享，与最后一个发布。 `admit`将读取的内容声明为类型的准入
  （§6：引用、注册、派生、实时查询；它们充当主机）并返回
  `allow(null)`或`deny(reason)`。 在它的第一个允许保持之前是`loading`和**没有解决或
  转发**为其主体（一个`resolve`已经运行另一个主体完成）。 **`deny`：**
  校长对该地址的持有显示`failed { denied }`;中继释放他们上游并拒绝他们的
  飞行中的呼叫和等待中的呼叫`forbidden/revoked`;这个主机自己的保持它的副本作为它的参考'
  最后值（§7，"消失的参考"）。 稍后允许
  一次显示它们`loading`（呼叫者再次访问：不是"没有访问"通过栅栏和主机的
  开始）并再次转发它们（围栏，"继电器"）。 一个决定只有在没有改变的时候才被告知
  当它被解决时（解决是异步的：到达它的拒绝永远不会被允许读取回答
  之前，这将启动一个主机）。 只加载的源保留最后的决定；**失败或结束
  源**（当读取包含时抛出的决定）失败了保留`failed { waiting }`并离开
  单独绑定在地址的链接上的链接，但经常失败。 **一个新的链接失败关闭**(所有者,2026-11-15):
  只有在允许的情况下，才会在新链路上转发保留；当链路下降时，或
  下一个是在它的路上，在最后一个允许转发的持有被收回（`failed { waiting }`在
  源，没有解决他们），直到源恢复。 一个新的链接是地址主机上的新工作,
  也许它的开始。 投掷`admit`失败持有`broken`;持有
  放置在路由本身后面的类型会失败`invalid/cycle`（它会自行等待）。 **它的`admit`只读
  应用程序的API拥有的合同：**路由是基本代码，它永远不会重新加载并保留原来的合同 token
  内置，所以一个插件自己的合同，没有`accepts`碰撞，将失败的每一个决定，直到重新启动;一个
  插件服务合同。 `RouteHandle.retry(address)`解析什么，而地址的每一个持有
  拒绝或未定；路由的新链路仅在其当前决定下转发保持。 路线的决定
  它在路由主机上保持不变，在重新加载中不接受命运；它的引用遵循引用
  规则（§7）。
- Chord仅在`host.close`、检测信号和协议错误时关闭路由链接本身；停止空闲
  workers是应用程序的（`host.activity`，workers组件，§23）。
- 到达路线链接的工作在`host.route(Kind, options, context)`（切片4b）的上下文下运行。

### 连结

-**链接仅传递：**`Uint8Array`消息的有序双向通道；适配器仅移动字节
  并关闭两端。 Session恢复是适配器的策略。 实现（切片3a，4a）:
  - `memoryLinkPair()`：提供`queueMicrotask`（无节点Api）；关闭一端关闭对等体微任务
    后来呢。
  - 节点IPC通道上的`ipcLink(port)`（`fork`与`serialization: "advanced"`，或子节点中的`process`）,
    结构类型化（Chord中没有节点导入）。 一个`Uint8Array`交叉作为一个消息;其他消息在
    通道（应用程序的开始消息）被跳过。 它从制作的那一刻起就开始倾听，排队直到它的
    侦听器已设置。 `send`返回`false`是背压，而不是失败;一个抛出的`send`，一个错误回调或
    `disconnect`关闭链接一次；侦听器在关闭时被删除。
  - 在WebSocket上的`webSocketLink(socket)`（浏览器节点中的`ws`），结构类型：每个二进制帧一个
    message,`binaryType = "arraybuffer"`;套接字连接时发送的消息被缓冲，直到`open`;套接字
    关闭或关闭已经给出了一个关闭的链接;`close`，`error`和文本框架关闭它。 运输工具的
    `maxPayload`保持其硬帽（代码1009关闭连接）。
-**每个链接一个链接对象携带两个方向**（切片4a）：通道（握手，编解码器，检查,
  心跳），每个源提供方**（持有和调用发送的对等体，它自己的或中继下游的对等体
  链接，由对等方的id）和一个**消费者方**（持有并调用这个主机自己发送的引用，由它自己发送
  计数器）。 消息类型是定向的，因此每个类型都有各自的方向。 在等待或呼叫之前，链接不携带任何东西
  (W6)。
-**角色：**`parent`（`connect`制造），`child`（`accept`），`route`（`resolve`）。 角色决定谁的主体a
  持作为（第4节）。 **可信链接**是一个明确的选项（`trusted: true`在`accept`，`connect`和in
  `resolve`的结果；默认不受信任；从不从链接类型推断；所有者，2026-10-23）。 信任决定二
  事情：`MESSAGE`模式检查（跳过;成帧，编解码器的解码，`checkParams`，`checkArgs`和Delta解码
  仍然运行）和调用窗口（没有宣布，下面;决定"仅为不受信任的链接调用windows"）。 永远不要信任
  授予主体字段（它们在父链接上只读）。
-**远程对象属于路径：**父路径或路由地址。 路径的每个新链接都包含每个远程
  该路径的对象再次（具有新的保持id）;一个封闭的链接删除其表，对象转到`loading`。
-**心跳在每个链路类型，在协议层**（所有者，2026-10-23）：每个链路保持一个`lastReceived`
  时间戳（每个接收到的消息；发送不计数）；主机为其所有链接运行一个间隔计时器（每个都没有）
  消息）。 静默15秒的链路发送`ping`（握手后）；对等方立即回答`pong`，从不排队
  窗后。 一个静默30秒的链接（包括握手）被关闭（其引用为`loading`）。 两者兼而有之
  数字是主机选项（`heartbeat`）。 心跳检测无声传输（TCP没有注意到睡眠
  笔记本电脑），而不是一个回答ping的对等体，而是扣留ack（以窗口和挂起的上限为界）。 A
  阻止事件循环超过30秒的处理程序将其链接关闭（记录）。 时间这个过程没有
  运行（至少延迟一个时间间隔：睡眠，阻塞的事件循环）不是沉默：每个链接的沉默保持
  它以前是什么，至少`ping`，所以一个开放的链接ping一次（决定"进程的暂停是没有
  沉默"）。 **报告心跳关闭的链接**（slice15§4）：一旦通过`onError`（`link_closed {
  reason: "heartbeat", role }`), and every closed link is counted in `TickDeclaration<"photo">` (`local`,
  `heartbeat`、`protocol`、`peer`)。 一个停滞不前的主机保持它的链接（它的晚点不是沉默）；它的同行，它做到了
  跑，发现它沉默并关闭他们的过去`close`（比`close − ping`短的摊位肯定不会关闭任何东西）：他们的
  持有者等待`loading`，永远不要使用旧值，直到一个新的链接再次持有它们（一个页面的连接
  重新连接）。
-**流量控制：每个来源一个ack时钟窗口**（所有者，2026-10-23；每个来源2026-10-24；持有的第一个`bound`
  过去，决定"答案经过窗口"，2026-12-03）。 每个（链接，来源），最多**K=2**的提供者
  自己的`bound`和`state`消息是未确认的;过去它只有一个持有的第一个`bound`，一个呼叫的答案和
  它们中的每一个首先发送一个等待状态消息（如下）。 只有这两种才算数（其他一切都是控制,
  消费者的`follow`包括在内，从不在它们后面排队；`event`消息有一个自己的窗口，如下）。 该
  consumer发送`ack`（带有消息的来源）在应用每个之后，在其批处理之后;一个`ack`在
  飞行被忽略。
  -**A hold的第一个`bound`是它的答案。**它回答了消费者发送的`hold`消息，并立即通过
    窗口：在保持的对象为它活的回合结束时（每回合一个微任务，没有计时器），在
    在这一回合中，每次绑定源的一条消息（一个页面的对象持有）
    活已经在一个回合中到达，一个发布唤醒了几个，一个活的对象绑定了它的所有持有
    原点），在原点的等待状态之后（首先一个`state`消息，就像在呼叫应答之前一样）;计数和
    像任何其他消息一样确认（一次，按顺序，其绑定是相同的），因此窗口仅再次打开
    少于K时处于飞行中。 一个命名如下的持有（`hold.follows`，ERDL-1242）得到这些成员的
    其第一`bound`中的值。 绑定是否是先持有决定其`hold`到达并持有的位置
    保持的生命;一个`hold`一个继电器标记`rebind`（"继电器"）有它的答案下游，所以它的绑定是一个
    重新绑定。 中继在其自己的等待状态后转发第一个`bound`，因为它转发了一个呼叫
    答（"继电器"）。
  -**其他一切都在等待插槽：**提交`state`，重新绑定（第一个`bound`之后：重新加载的重新启动,
    失败，入场的变化，继电器的`rebind`重新保持）和成员的第一个值随后（新鲜
    开始，§22）；等待操作折叠在等待队列中，等待重新绑定共享一个`bound`，并重新绑定和
    等待状态在两者等待时轮流。
  -**不变量**，每个固定由测试（`test/remote/provider.test.ts`除非命名）:
    1. **秩序。**没有经过窗口的东西会超过等待状态：第一个`bound`和一个呼叫的应答
       在源的等待状态之后，在提供者和转发它们的每个中继处，所以答案永远不会显示
       一个提交，其对另一个持有的消费者的操作仍然等待。 窗口下的消息保持轮流（a
       有回合的重新绑定可能会在旧的持有的等待状态之前显示提交）。 测试："发送第一个
       绑定在提交的等待状态之后，它显示：没有提交跨越两个持有"，"回答一个持有
       绑定，而窗口一次满，等待状态后"，呼叫的答案测试（"后的答案
       态"），继电器。测试。ts"在中继自己的等待状态之后转发一个工人的第一个绑定"和"转发一个
       rebinding's bound without the relay's waiting state"。
    2. **绑定。**每跳（提供程序和转发的每个中继），经过窗口最多只能进行一次第一次绑定
       `bound`和一个等待状态消息每回合的第一个绑定组，和一个等待状态消息每调用
       答：消费者每`hold`最多发送两条消息，没有标记`rebind`，每条消息在一个组中；调用是
       每个其他`bound`和`state`在K.a保持线输入（params，跟随集，`rebind`）下
       标志）在任何工作之前被检查;答案为每个成员没有添加任何状态，并且没有超过转弯（一组
       进入每个持有，直到它的回合结束）。 继电器标志着第一个`bound`它的保持的每个上游重新保持
       转发，甚至是空的，从它持有的链接或拒绝释放它（一个重新接纳和路径的下一个
       因此，客户端的一个`hold`购买了一个答案；来自另一个链接的一个`bound`回答了早期持有的id。
       测试："答案认为，绑定在五个回合没有ack：每个绑定在一个往返，窗口计数
       他们"，"绑定一个保持一个继电器标记一个重新绑定作为一个推"，"保持重新绑定在窗口下：一个重新加载的
       重新启动的对象等待插槽"，路由-入场。测试。ts"标志着重新持有一个应答持有一个重新绑定,
       并持有一个从来没有再次回答作为第一持有"，"保持第二个重新接纳相同的标签持有下
       窗口"，"花费一个持有的第一个答案，即使中继转发它为空：之后的每个重新接收是一个
       重新绑定"和中继。测试。ts"没有在陈旧的边界上花费替代者的第一个答案：id重新持有另一个
       worker还是先得到waiting状态"。
    3. **公平。**推力保持窗口及其转弯：K=2，折叠，等待重新绑定共享一个`bound`,
       重新绑定和状态轮流；一个答案只算在飞行中，它从不需要等待的推动。
       持有不推回超出其自己的未确认的消息。 Tests：窗口的测试（"最多持有两个
       未确认的绑定和状态消息......"，"忽略没有交叉的ack"，溢出），"让一个重新绑定
       等待轮流与等待状态"，"让跟随者的第一行像任何状态一样在窗口下面等待",
       "当acks到达时，千万不要饿死等待的重新绑定......"。
    4. **线性成本。**每条消息提供者的工作在消息中是线性的，保存它的名称和源的
       挂起的调用：没有步骤走线输入与先前的输入；一个`ack`从发送者FIFO和,
       对于中继的`bound`，无论绑定的持有次数是多少，都要通过挂起的调用一次；
       每个持有一组条目和一个微掩码. 测试："每回合安排一个答案微任务，但经常
       持有来去吧"，持有。测试。ts"检查O(N)是否有两个未绑定的n个成员"及
       "当一个后续添加一个等待重新绑定的成员时，不读取以前的集合"，中继。测试。ts"拒绝
       一个组的等待呼叫在一个通行证时，它的边界被确认"，路线入场。测试。ts"散步
       在重新接纳后，ack上没有任何东西"。

    为什么：窗口保留了一个缓慢的消费者没有从传输缓冲区中读出的内容，在那里它会过时，并且
    折叠等待的提交；保留持有的第一个`bound`不折叠任何东西（消费者等待它）和成本
    每K往返一次：选择一个工作空间等待两个，一个深度链接三个，在100毫秒的回合中451和768毫秒
    旅行。
  - 当窗口已满时，每个触摸的保持成员将其操作保持在其**待处理队列**（第11节：原始，从不
    突变，通过叶子索引折叠，最多10,000个ops，然后只"替换为当前值"）;当一个
    `ack`释放一个插槽，一个`state`消息携带每个等待持有的条目，其成员的待处理操作编码一次
    （或者溢出后的`[["r", value]]`），都反映了最新的提交，仍然是消费者的原子。 这么慢
    消费者得到更粗糙的更新，而不是陈旧的更新（测量：一个`bufferedAmount`帽单独留下了9.4s旧的状态
    内核和Agent缓冲区；ack保持0.0s旧）;
  -**绑定：**当发送其`bound`时，保持的快照和订阅在一个同步步骤中进行；
    重新绑定等待一个插槽（现在当一个空闲时，没有任何等待），等待重新绑定共享一个`bound`，并且它们
    和等待状态轮流当两个等待，所以既不饿死;
  - 一个持有，其对象离开`live`，而其`bound`等待（等待轮到它结束或等待一个插槽）返回挂起
    （所有者，2026-10-24；在slice7b中重新加载，这使得一个活动对象离开`live`）；绑定也是如此
    一，未绑定（§7，§22）;
  -**a call's answer following its state**（决定"a call's answer following its state"，所有者，2026-11-05）：之前
    提供者发送呼叫的`result`或`error`（它自己的，或者它作为中继转发的），它发送源的
    等待状态（每个持有与挂起的操作，一个`state`消息），超过窗口，如果它是满的。 所以当电话
    在消费者处进行结算，在回答之前提交的回答主机的每个更改都在那里应用，并且
    乐观值（React的`useOptimistic`，`TuiScope.optimistic`）被真实的替换，而不是旧的。
    跟踪：窗口完整（`bound`，`state`未确认），调用提交（其操作等待），其`result`：提供程序
    发送`state`（等待操作），然后发送`result`；没有规则，结果超过了它自己的提交和页面
    显示旧值，直到下一个`ack`。 通过窗口的消息像其他消息一样被计数和确认
    （一次，按顺序;窗口仅在少于K再次飞行时打开）;每个答案最多有一个，并且
    它的消费者在发送应答的呼叫之前确认它释放了一个插槽，因此运行呼叫和消息
    过窗口停留在每个原点的N内。 当没有等待时，没有额外的东西会被发送（公共路径：a
    free window已经发送了提交的`state`）。 等待插槽的重新绑定不会通过它发送：他们的`bound`
    在重新启动时携带最新状态（在重新启动的旧尝试结束后保持重新绑定显示其旧值
    直到那时）。
    未涵盖：在答案之后提交的更改（在其效果降落之前返回的方法）或在另一个主机上
    这并不能传达答案。
  未构建，由决定：字节窗口，信用消息，快照准入或债务，适配器`backlog()` API,
  `reset`从任何人。
-**Calls：一个在`hello`中宣布的呼叫窗口N**：一侧接受多少个并发呼叫**每个来源**（决定
  "只为不受信任的链接调用windows"，所有者，2026-11-11）：在一个链接上，它没有被指定为受信任的主机选项
  `callWindow`（默认值为10,000）;在受信任的链接上无（`hello.calls`缺席），因此应用程序自己的主机从不排队调用
  在对方身后。 一方在对等方的`hello`之前不发送呼叫（"还没有你好"是它自己的状态，除了
  "no window");其对等方宣布no window一次发送其呼叫的一侧。 主机最多发送N个自己的呼叫
  每个链路在飞行中；进一步的呼叫等待在链路的**呼叫队列**，一个先进先出，发送顺序作为答复空闲插槽;
  没有什么被拒绝为"太多"（K16）。 窗口限制飞行中的呼叫，而不是等待发送的呼叫：a
  呼叫者队列是呼叫者的队列（应用程序的最新仅限motion发件箱，`events/spec.md`§7）。 一个插槽被释放一次
  每个呼叫：由其`result`或`error`，其`abort`（当发送时，在呼叫方;当接收时，在提供者处），其
  持有的`release`，`gone`，其起源的`closed`或链接关闭。 呼叫在保留重新绑定时仍在排队
  （`loading`）被拒绝`unavailable`（它可以命名旧绑定的方法）;已经发送的一个由
  提供者（一个`loading`解除绑定保持它，下面）。 一个提供程序看到一个源的超过N个正在运行的调用关闭
  链接（协议错误），一个宣布none永远不会关闭它的运行调用；一个命名保持它的调用不会
  知在被计数之前被忽略(Q1)。 **没有限制
  每个链接正在进行的呼叫**（所有者，2026-11-03；ChordV1的`maxCalls`没有对应对象）：每个来源的呼叫窗口N
  部分限制（第22节）是边界；一个套接字上的200个并发调用全部运行，一次运行N个
  飞行。 如果需要，每个链路N也必须绑定中继的转发（中继遵守每个上游窗口：下面）。
-**事件：每个来源的事件窗口**（决定"事件：fire-and-forget成员"，所有者，2026-11-11）。 每（链接,
  源）发射主机最多留下它自己的`event`消息的`eventWindow`（默认32）未确认；一个
  在事件刷新时发现它已满（第11节）**删除**源的刷新条目（计数）
  `chord.events.dropped { reason: "window" }`)，当它们被访问时，在值被编码或为
  它们（窗口在刷新过程中不能改变；为另一个源或链接输入的值被编码一次，其
  部分重复使用）；没有任何东西会排队等待以后，所以提供者不会因为缓慢而积压工作
  consumer（已经发送的内容可能仍然位于传输和Agent缓冲区中：路径跨越w worker的consumer
  和服务器可能有（W+1）×`eventWindow`在飞行中）。 消费者发送`ack { events: n }`（n至少1：
  `event`消息的来源它**消耗**因为它的最后一个这样的ack：膨胀，浏览器的异步膨胀
  包括，解析，其条目交付或故意丢弃;从不在运输收据上），每个最多一个
  每个入站的来源（在它消耗的第一条消息之后合并在一个微掩码中，所以在事件刷新之后
  交付了它）。 带有`events`的`ack`仅承认事件，从不与状态ack组合：状态的窗口和
  它的绑定围栏未被触及，并且事件在状态窗口已满时流动，相反。 **活动门票:**
  每个链接和来源，提供者端保留它发送的、尚未确认的`event`消息的FIFO,
  每个都有它的发送者，`local`（这个主机的发射）或一个中继转发它的上游链路；`ack { events: n }`
  完全消耗第一个n：一个`local`一个释放事件窗口的一个插槽，一个中继的一个返回到它的
  上游链路作为`ack { origin, events }`（每个链路求和）；一个关闭的上游链路的票被消耗和
  无处可去。 只有当提供者方的记录没有保留、没有呼叫、没有状态消息和没有状态消息时，它才会被停用
  航班上的活动门票（或其链接或始发地关闭）。 后期样本是应用程序的丢弃它自己的时间表.
- 持有不受计数限制（授权和params检查保护它们）;大小限制是一个单独的检查
  （第22节）。 字节密集的流量（终端）使用单独的信道（第23节），所以一个大的状态消息永远不会
  保持击键。

### Relays(slice4a;decision"Relay flow control per origin",owner,2026-10-24)

接收保持它不能服务的主机（上表：路由或父级）**中继**它：它保持
它再次在该链接（上游）与到达持有的主体和化身，并在两者之间转发
没有解析有效载荷。 提供程序保留窗口、挂起的队列和每个源的调用；中继从不
滴、折叠或复位。

-**起源：**中继给每个下游起源（一个下游链接，当它的消息携带时，它的起源
  link本身就是一个中继的）一个数字，每个主机一个计数器，从不重复使用;0是一个主机自己的工作。 每一条信息
  该源的上游携带`origin`；提供程序密钥通过（链接、源、id）持有、调用、窗口和ack，以及
  它的答案带回了起源。 `origin`是只读的父和路由链接，其中一个中继的消息
  到达（一个工人可以将一个孩子的持有传递给它的父母）；在一个子链接上，这是一个协议错误（决定"起源"）
  只有来自继电器"，2026-10-31）；每个来源的记录一旦在飞行中没有保留、呼叫或消息就会消失;
  校长和化身只做父母。
-**Id不重新编号：**上游持有在源号码下有下游持有的id；调用相同的id。
  一个主体的两个选项卡（两个保持）是两个上游保持，每个都有自己的编码器（R1）。 **释放暂停
  通过路由的拒绝被再次转发，在它的id下，只有在栅栏后面**（第14片）：在允许中继上
  发送一个`ping`并在该ping的`pong`之后转发保持。 一个链接是有序的，一个对等体在之后回答一个`ping`
  它在它之前发送的所有内容，所以释放的保留的每个回复都已经到达，并且被丢弃（状态消息
  仍然承认，一个`event`消息转发与它剩下的），在保留再次存在之前。 该
  通道计数pings和pongs，所以一个活跃的`pong`在运输过程中没有围栏结束；在`pong`结束之前拒绝
  它，和一个丢失的链接转发下一个当前决定。 **围栏依靠`resolve`
  返回链接到提供地址的最终提供者，**作为路由合同要求：
  中间中继将在最终提供者的旧回复耗尽之前回答`ping`。
  **重新持有被标记为重新绑定**（决定"答案越过窗口"）：一旦`bound`的中继持有来了
  从它所持有的链接，或拒绝释放它的链接（它的围栏记录），并被转发到下游,
  即使是空的（它的条目被过滤：在`bound`旅行时，持有被拒绝，并且它的提供者花费了答案
  都是一样的），它的每个后来的上游`hold`（一条再次承认它的路由，该路径的下一条链路）携带
  `rebind`，并且提供程序将其绑定为重新绑定，在其窗口下。 从另一个链接命名id的`bound`
  回答先前持有的id，释放（下游在其他地方重新持有id），并没有标记任何东西。 该
  继电器不保留任何东西，并保持一个布尔值每中继保持在它的围栏旁边；它转发一个`rebind`自己
  下游发送。
-**没有任何东西被解析：**中继按持有的地址路由并授权它；params、参数、结果,
  快照和ops作为不透明部分旅行。 每条消息的成本：解码信封，交换原点，编码
  信封;复制一次到传出缓冲区的部分。
-**什么中继保持：**每中继保持，其上行链路和其原始`hold`消息（params复制一次）,
  其中路由`call`，`abort`，`retry`和`release`上行一次，并在下一条链路上再次保持;每
  下行源，飞行中每个`bound`/`state`消息的发送者的FIFO，其事件票证，集合
  它中继到的上游链接，每个上游链接其中继呼叫的队列经过该链接的窗口；
  中继持有是否回答它的`bound`被转发到下游，甚至是空的（它的重新持有被标记为
  `rebind`)。
-**转发：**`hold`，`call`，`abort`，`retry`，`release`，源号；等待其
  当链路存在时发送路由；在丢弃它之前发送一个`release`。 没有上行链路，呼叫被应答
  `unavailable`（它越过了`loading`通知）。 **继电器尊重每个上游窗口**（决定"只呼叫窗口
  对于不受信任的链接"）：下游来源的呼叫在该来源下上行；当上游链接宣布
  窗口，源的中继呼叫经过它等待在一个先进先出每（上游链接，源）和作为答案免费插槽
  （消费者方的窗口逻辑），一个新的调用永远不会超过原点的队列（没有宣布：一次）。 排队
  中继呼叫遵循中继自己的排队呼叫的生命周期：当中继保持获得`loading`时，它的未发送呼叫
  被拒绝`unavailable`（它们携带旧绑定的方法索引），其转发的索引被保留；
  `failed`或`gone`其未发送的呼叫被拒绝与该原因;在中继转发下游的`ack`之前
  一个新的`bound`上游（通过旧索引结束提供者的解码），它拒绝该保留的每个调用
  仍然在其队列中`unavailable`（越过`loading`通知的队列携带旧索引;之后到达的呼叫
  该ack是用新的绑定生成的，消费者的ack先于此绑定：它在其之前承认`bound`。
  reference在其反弹时发送呼叫（）。 `abort`接收未发送的等待呼叫（转发的呼叫被中止
  上游，然后它的插槽释放），`release`首先被转发到上游，然后保持的等待呼叫被丢弃和
  它的转发者释放他们的插槽（另一个持有者的呼叫在释放后到达上游,
  它结束了转发的：否则一个诚实的有限窗口上游计数一个调用太多，并关闭
  链路），`closed`和一个上游丢弃结束它们作为中继自己的；一个队列条目在其插槽被计数之前被删除
  免费。
-**向下转发：**来自上游的带有源的消息将转到该源的提供者端，后者将其转发
  有了它自己的起源（标签没有），id和部件不变。 **一个链接只回答通过它传递的内容**
  （所有者，2026-10-24）：每个`bound`或`state`的条目，每个`failed`，`loading`和`gone`的持有，每个
  `result`和`error`通过它的呼叫被检查对中继的表;一个保留或呼叫的答复没有被中继
  它来自的链接被删除（Q1：也有一个跨越发布）。 一个`bound`或`state`与条目一起转发
  左，也没有，它的发送者保留在FIFO中（决定"答案通过窗口"，如下面的事件）：
  `ack`一次为它发送的中继将归功于上游最早的来源消息，另一个发送者的时间
  上游本身是一个中继（其提供者将推过其窗口），因此下游的ack，顺序,
  留唯一的功劳。 一个来源的消息来自一个来源的链接，该来源没有传递任何东西被整个忽略。 一`result`
  或者转发的`error`，以及携带其下游持有的第一个绑定的`bound`，在中继自己的等待之后
  该源的状态（上面的规则：一个worker的答案，其效果是worker推送到服务器后到达的
  该服务器状态）；上游主机在其答案之前发送了自己的等待状态，并且中继在
  有一次。 仅重新绑定的`bound`（持有已回答，或其`hold`被标记为`rebind`）被转发为
  它来了。
-**Events**(decision"Events:fire-and-forget members"):中继一次转发上游`event`消息，从不
  因为交通堵塞而放弃它。 一个链接只回答通过它传递的内容：持有的条目没有通过
  他们来自的链接（释放，反弹，从一个旧的上游链接）被过滤掉，消息被转发
  剩下的，也没有条目，它的票命名它的上游链接。 继电器从不承认`event`
  消息本身：过滤消息的早期ack将消耗早期消息的上游票证。
  未消耗的下游（上游中继后面的两个发送者），因此下游的acks，为了，保持唯一的信用。
-**Ack：**中继一次转发每个上游`bound`/`state`，并将其`ack`返回到
  在下游确认它时发送它（发送者FIFO）。 一个由W工人服务的标签在飞行中可能有2W推
  （加上继电器自己的2）和其持有的第一个`bound`s，每个工人的窗口都有自己的边界。 一个缓慢的标签摊位
  只有它在每个工人的起源;其他标签是其他起源。 测量：一个缓慢的标签通过继电器赶上像一个
  直接一个（一个60秒失速：0.38秒，23.7KiB在64KiB/s;返工前，24秒和三个完整快照）。
-**上行丢弃：**中继发送`loading { hold }`下行为在丢弃的链路的每个中继保持，失败
  他们的中继呼叫在飞行中或等待其窗口`unavailable`（永不怨恨），重新解析并从保持上游再次保持
  消息（id相同，来源相同）；将新的`bound`转发。 仍在飞行中的已删除链接的消息的ack
  下游无处可去。
-**下游下降：**来源的提供者端结束：它的服务持有被释放，它的中继持有被遗忘,
  它中继到的每个上游链接都得到一个`closed { origin }`，它释放源的持有并中止其
  在那里调用；源的号码永远不会再被使用；跨越源的消息会被删除。
-**`gone`**从上游转发;中继保持被忘记。 继电器永远不会做一个`gone`。

### 恢复

- 在丢弃后，消费者重新持有新链接上的路径，并接收快照（a `bound`
  bound hold在一个批次中替换其副本，允许另一个批次）;飞行中的呼叫失败，就像断开连接一样;
  停泊（第7节）期间拨打的电话。
- 一个缓慢的连接永远不会结束一个对象：没有任何东西会释放一个落后的持有（引用计数是不变的）。
- 链接下降是离开（第19节）。

### 价值观

-**JSON加上`Uint8Array`离开**，具有字节模式类型，独立于传输定义。 每个环节
  通过其编解码器携带相同的`Message`（第22节）;部分在其原点编码;字节段旅行
  生，从不base64。 同主机调用（无链接）通过引用传递值。
- 模式是用`@earendil-works/pi-schema`构建的纯JSON模式（决定"模式切换"），必须
  描述数据（没有回调，没有本机类型，没有运行时编解码器）;`format`是一个注释，从未检查过。 方法参数是
  在提供程序中验证每个调用者对封闭模式的验证（第5、R7、Q12、Q15节）；结果和状态为
  从未验证过（第30节）。 值是不可变的约定，一旦移交（三角洲的规则）：没有人改变一个
  它得到了价值，没有任何东西被复制或冻结来执行它。 没有开发模式（R9）：一个行为
  到处都是。

---

## 4. 校长

- 应用程序定义其主体类型`P`：JSON，每个具有`kind`的联合成员，类型别名（不是接口）,
  unversioned（所有者，2026-10-22）：Chord从不持久化主体，基代码一次更改每个主机，链接戳
  他们。 对象使用自己的模式保留投影，而不是主体（p2：chat的`Author { kind, id, name }`）。
  p2：`owner`（`access: "local" | "relay" | "device"`），`guest`（`session`，`mode`，grant revision），`server`,
  `worker`(`session`)。 p3：`owner`，`person`，`worker`，`server`（p3的决定"主体仅限身份"和"人员，客人
  和链接"：没有客人类型;一个人可能达到的是数据，由招生阅读）。
-**链接邮票校长。**调用者自己的数据从不设置其主体。
-**主体键**将主体映射到其对象标识（`principalKey`，默认规范JSON；缓存
  主体对象;每个主机上的相同函数;一个方面将其读取为`host.principalKey`，§16）。 它应该包括
  连接来源和授予修订，因此已撤销的授予的对象与新授予的**（携带）不同
  过）**。
-**持有**（切片4a;所有者，2026-10-23）：一个`hold`携带`principal?`和`incarnation?`。 接收器
  仅在其父链接上使用它们**;在其他任何地方，它们都被忽略，链接的主体和对等体
  化身应用（标签不能声称是所有者;中继复盖客户端发送的内容）。 电话既不携带：a
  调用作为其持有的主体运行，并以持有的化身运行（精炼R1/Q13，它也标记了调用）。 什么a
  主机在这些字段中发送，当它持有一个路由链接（对一个尊重他们的孩子）:

| 该提述是由 | `principal` | `incarnation` |
| --- | --- | --- |
| `host.get` / `host.hold` | 主人自己的 | 这位主持人的 |
| 处理程序中的`ctx.get` | 处理程序的`ctx.principal`（调用者的） | 处理程序的`ctx.incarnation` |
| 远程对象中的`self.get` | 该对象的主体 | 这位主持人的 |
| 局部对象或平面中的`self.get` | 主人自己的 | 这位主持人的 |
| 中继持有 | 抵港船舱的校长 | 到达的货舱化身 |

  因此，guest对其处理程序`ctx.get`s a worker类型的服务器的调用作为guest到达worker并获得什么
  授予客户机；具有不同主体的两个引用是两个远程对象。 充当的服务器对象
  本身对worker的引用在其自己的对象或服务器根目录（`host.root`）中使用`self.get`,
  充当主机），从不与方法的`ctx.get`（所有者，2026-11-03;p2的footgun7）：所有者调用
  `Search.rebuildIndex`，其`ctx.get(IndexScan, { session })`到达作为所有者的worker，和一个worker
  工厂检查`principal.kind === "server"`拒绝它。
-**向上是一个边界：**一个服务器类型的工人持有超过其父链接，服务器忽略
  principal字段来自孩子，因此它充当工人，无论工人的处理程序服务于谁。 为......工作的工人
  向服务器的用户将用户作为数据传递，服务器对象决定。
-**呼叫者的化身**(R20,Q13):`ctx.incarnation`是呼叫开始的主机的化身
  （从握手，或从父链接上的持有字段），在`ctx.principal`旁边，不是主体的一部分
  或者它的密钥，从不被应用程序作为数据发送;它是这个主机自己的本地呼叫（第25节使用它作为围栏）。
-**承认来源**（所有者，2026-12-14）：一个承认来自网络来源的子链接的入口点是这样说的
  （`accept`的`admittedOrigin`;HTTP链接端点给出了升级的`request.origin`，§23），并且每个调用
  到达该链接的hold会将其读取为`ctx.admittedOrigin`，因此服务器代码会了解页面的位置（是否是浏览器
  可以在这台机器的环回或允许的https主机上返回Pi）从Chord的承认，从不从
  页的输入。 它是链接的，像主体一样盖章，在它旁边：不是主体的一部分或它的密钥（一个
  两个源上的人的标签共享他们的对象；每个调用都看到自己的链接），而不是在引用的共享键中,
  不被`ctx.get`携带（在处理程序中所做的引用只与主体和化身一起作用），并且永远不会发送:
  中继到另一个主机（worker）的保留在那里没有，服务器代码将其作为worker需要的数据传递
  它（"向上是边界"，上面）。 没有任何其他调用：这个主机自己的，一个本地对象的处理程序（它作为
  主机），通过父或路由链接，根，例程，作业。 链接上下文上的上下文值被拒绝:
  持有激活的对象保留该上下文，因此它自己的工作将看到它的第一个持有者的起源。
-**撤销**（slice4b）是一个类型化的应用程序功能，而不是字段匹配:

  ```ts
  type Revocation = { grant: string } | { device: string } | { session: string };
  const server = createHost<P, Revocation>({
    address: Server(), principal: { kind: "server" }, onError,
    revokedBy: (p): Revocation[] =>
      p.kind === "guest" ? [{ grant: p.grant }, { session: p.session }]
      : p.kind === "owner" && p.access === "device" ? [{ device: p.device }]
      : [],
  });
  server.revoke({ grant: "g1" }, ctx);
  ```

  `host.revoke(r)`结束每个对象并关闭其主体`p`在`revokedBy(p)`中具有`r`的每个子链接（比较
  每个值`revokedBy`返回的规范JSON，每个主体计算一次；从不是主机自己的主体），并将`r`作为其路由链接上的`revoke`消息传播给子级,
  仅在孩子的父链接上使用，其中每个链接都应用自己的`revokedBy`（相同的应用程序代码;没有任何内容
  重播给稍后连接的孩子）。 撤销对象的持有者通过`forbidden/revoked`（所有者）获得`gone`,
  它自己的一个原因，所以UI可以说"访问被撤销"）；等待`load`的持有也结束了。
  顺序：在撤销的子链接关闭之前，`revoke`消息在路由链接上发出，因此worker的对象
  结束`forbidden/revoked`，而不是`released`由标签的`closed`。 撤销结束主体的对象
  一旦，任何引用或作业仍然存在（R11）;他们的作业得到中止信号和正常的`closeTimeout`。
  没有重新盖章：更改的授予（模式`write`→`read`）是旧的撤销；客户端
  重新连接并重新进行身份验证，并且其引用重新保持。 重新连接永远不会恢复已撤销的权限。 工作
  代表共享存储中的已撤销主体启动，当其协调例程运行时停止（R10的窗口,
  接受;第25节）;没有撤销挂钩。
- `local`对象的标识没有主体；它们的处理程序和引用充当主机（第5节）。

---

## 5. 对象类型

```ts
export const Notes = remote("notes", { version, hostAddress, params, state, methods, events, ticks });
export const NoteStore = local("notes.store", { version, params, members });
```

|  | `remote` | `local` |
| --- | --- | --- |
| 可从 | 任何主机，跨链接 | 它自己的主机只 |
| 身份认同 | (类型、参数、主键) | (类型、参数) |
| 校长，蜱 | 是的 | 非也。 |
| 工厂 | `(params, principal, self)`返回每个成员；`(params, principal, admitted, self)`表示一个带有入口的类型（声明为`admission`或蜱） | `(params, self)`返回会员 |
| 争论 | 在提供程序中为每个调用者验证一次（编译的封闭模式，R7，Q12）；未知字段被拒绝；在同一主机上通过引用传递 | 以相同的方式验证（Q15），从未复制 |
| 结果 | 未验证；在同一主机上通过引用传递 | 未验证，未复制 |
| 成员名单 | 状态(JSON)、方法(JSON加上字节)和事件(JSON) | 纯数据状态、方法和事件(`event(schema)`)、键控、`queries`、有序和`cached`成员；没有`opaque`，没有回调 |
| 方法中的`ctx.principal` | 呼叫者 | 主机的主体（客户端上无）；引用本地对象以充当主机 |

```ts
// One shape for every caller (slice 15 §1, D149): a member a tick gives exists for a caller only if a granted tick
// gives it; a tick may give other ticks; a tick that gives nothing is a right of its own.
state: { notes: arr(PublicNote), authored: arr(Note) },
methods: { add: method(AddArgs, NoteId), remove: method(RemoveArgs), read: method() },
ticks: {
  write:  { label: messages.message("tickWrite"), gives: ["authored", "add", "remove"] },
  export: { label: messages.message("tickExport") },              // a right that is no member
  manage: { gives: ["write", "export"] },                          // granting it grants both
},
host.serve(Notes, ({ session }, principal, admitted, self) => ({
  notes, authored: () => authoredNotes, add, remove, read,   // given state and events are builders
}), { admit: (params, principal) => constant(principal.kind === "owner" ? allow({ granted: ["manage"] }) : allow({})) });
```

-**蜱**(取代切片15的`grantable(...)`和`flags`;决定"蜱取代可授予的成员和
  flags","Ticks across versions"):远程合约为每个调用者声明一个形状，并且`ticks: { name: {
  label?, gives? } }`, what an admission may grant. `gives`的名称成员（状态、事件或方法）和
  相同的合同；只有在以下情况下，才存在调用者的成员（**给定**，或可授予的成员）
  授予蜱给它，直接或通过蜱给它；一个成员没有蜱给是简单的，每个人都有
  承认；一个不给任何东西的蜱是它自己的权利（一个不是成员的许可或贡献，如注释'
  出口）。 Chord采取关闭：授予`manage`以上授予`write`和`export`和他们给的成员;a
  到达自身的蜱虫被拒绝（`notes.ticks.b.gives: a cycle of ticks (a → b → a)`，在蜱虫处命名）
  关闭它），作为一个未知的名字或两次给出的名字。 标签是作为数据的消息（`MessageData`，§23:
  插件的`defineMessages`的`messages.message("tickWrite")`，按其目录键入），可选在Chord中，其
  访问UI以查看器的语言呈现（决定"标志标签是消息"，2026-11-26）；声明
  拒绝没有消息的标签（`MessageSchema`，仅形状）。 合同文件可以导入其插件的
  `messages.ts`（`plugin-authoring.md`，"插件可能导入的内容"）。 一个名字是一个成员或一个蜱，绝不是两者兼而有之,
  在整个历史（类型和声明）中：旧版本的名称是按名称读取的。 `TickName<C>`是
  合同蜱虫的联合，其蜱虫的`GrantedName<C>`和它们给出的成员，以及`CurrentTicks<C>`（类型）
  只有）当前版本的刻度与每个给出的内容，对于一个用刻度缩小引用的助手（p4的
  `withTicks`)。 `ticksOf(contract)`列出了当前版本的蜱虫和它们的标签以及它们给出的东西
  layer's Who may table读取它们）。 与蜱的合同需要承认（`admit`需要，§6）。 `local`
  合同没有。 **类型完全读取`gives`**：它不存在，`undefined`或字面元组（inline，`as
  const`, or `as const satisfies TickDeclaration<...>`); an optional or widened one (a `changeTick`
  变量，`"photo"[]`）可以在运行时保存它的任何名称，而提供程序返回一个构建器，用于
  成员一个tick给出，所以它被拒绝，它的`gives`类型为消息`"declare gives as a literal tuple: inline,
  as const, or as const satisfies TickDeclaration<...>"`; `evolve`'s `addTick`, `splitTick` and `… reaches followed member "rows" of app.feed: …`取
  相同，并且一个联合拒绝（一个插槽，可以是名称，`[choose(flag)] as const`，元组的联合，
  声明，也可以将一个备选方案分配给另一个备选方案，或整个报价表：每个备选方案可以
  给其他成员）。 一个为其调用者声明合同的通用包装器（p4的`defineThing`）传递他们的
  通过`const`类型参数打勾，因此文字达到`remote()`，并将该参数类型为`remote`
  检查输入（`Parameters<typeof remote<…, { show: D }>>[1]["ticks"]`，`test/contracts/declare.test.ts`中的示例
  "让一个通用的包装。.."），因此支票到达其呼叫者。
-**遵循成员国**（ERNDL-1242;第138,141号决定）：`listOf(Row)`声明列表成员（其值
  `{ rows: Row[], moreAfter: boolean }`;`moreAfter`对于一个完整的列表（第11节）和
  `whileFollowed(schema)`任何其他维持生命成本高昂的成员国；两者都标记成员*跟随*：持有者
  有它的价值，提供者在它后面运行读取，只有在它后面有东西（手表，`self.on`，持有）
  that follow it,a derive someone following;第11节，"跟随成员"）。 没有标记的成员后面是他们的
  对象，只要它的生活，像以前一样。 这两种国家的成员都有标记（远程`state`，本地公寓）
  成员），也由一个刻度给出（一个刻度给出的`mine: listOf(Note)`）；其他地方（方法、事件、键控成员）,
  嵌套在模式中）声明拒绝它们。 一个版本列出其跟随成员(`VersionData.followed`);一
  正常形式的成员节点是`{ state, followed: true }`，所以没有一个的合同保留其
  指纹。 **列表规则**（第138号决定）：普通成员不得阅读列表或
  一个跟随的成员。 一个`self.list`值只能返回一个跟随的成员，而引用的跟随的成员可以提供
  只有followed成员：其值到达列表或引用的followed成员（直接,
  通过派生，通过读者的参数）打破了尝试命名两个（`state member "count" reaches list
  "notes": …`, `ref.bump(ctx)`），并且重新加载的分期拒绝这样的代码（其
  录`self.get`手出其随后的成员，如散步）。 没有它一个普通的成员，其
  对象遵循其生命，将保持列表为每个持有者运行。
-**Admission**（slice14;slice15§1.2）：远程合同可以声明`admission: obj(...)`，其工厂的数据
  除了`granted`（`AdmittedOf<C>`：数据和`granted: ReadonlySet<GrantedName<C>>`）之外，还有一个调用者;
  声明的模式是没有字段`granted`的对象。 它不是指纹的一部分，永远不会被验证
  在运行时（它自己的指纹，与合同的蜱虫和他们给出的，是一个重新加载的阶段比较）。
  `evolve`的`admission(schema)`替换它（一个版本的最后编辑）。 `local`类型没有。 第六节。
-**名称**(所有者,2026-10-27):对象类型名称、主机类型名称、文档(`defineDocument`)和作业(`defineJob`)
  名称使用`[a-z0-9@/._-]`，小写，在声明时检查（它们成为存储中的SQL表名称，与`:`连接;
  没有`~`，所以一个应用程序可能会用它来分隔名称和由它们组成的id：（"名称丢失`~`"）。 插件自己的名字
  没有声明名称：它是其根目录中的文件夹路径（段`[A-Za-z0-9._-]`），插件的主机密钥,
  从不存储；插件声明的名称是应用程序要做的（决定"插件是存储库的文件夹"）。
-**键控成员国**（所有者，2026-10-26;`local`仅合同）：`members: { notes: keyed(NoteSchema) }`;
  提供者返回一个键控文档句柄；同一主机上的使用者在其工厂中接受`ref.notes.at(key)`（a
  计数引脚：密钥在消费者居住时保持加载）或`ref.notes.watch(key, ctx)`/`get(key, ctx)`任何地方;
  一个不存在的键读取`initial()`，一个退休到达作为`retired`标志（派生在它上面携带标志）。
  跨链接，每个实体的视图（`NoteView { session, id }`）被保存为普通远程对象。 **命名查询**
  (slice14;`local` contracts only):`members: { sessions: queries(SessionRow, { visible: argsSchema, one: argsSchema
  }) }`; the provider returns what `ref.bump(ctx)` gave, or, as a facade, a reference's `queries` member (`persons:
  store.persons`，列出一个子集与所有者的模式：第11节）;同一主机上的消费者读取一个与
  `self.liveQuery`、`self.count`或`page`(第11节)。 **订购会员**(ERNDL-1317,D231,D232;`local`合约
  只有，在远程一个人的状态和事件中拒绝）：`members: { rows: ordered(ThingRow, { key: ["thing"], order:
  ["hidden", "name"] }) }` declares rows a provider keeps in memory in a total order: the `order` fields, then the `key`
  字段不在其中（作为查询的顺序），一个`direction`（默认为`"asc"`）。 关键和订单字段是必需的
  `str()`、`int()`、`num()`、`bool()`或`oneOf(...)`的行的字段（一个`obj(...)`）；字符串比较
  按UTF-16编码单位，按值编号，`false`在`true`之前。 声明的`compare(a, b)`是该顺序，为
  要排序的提供者。 正常形式的成员节点为`{ ordered: { item, key, order, direction } }`
  （没有一个的合同保留他们的指纹）;`evolve`携带它保持不变（它的编辑和`accepts`映射
  被延迟与`queries`成员'，[ERNDL-1318Chord：进化并接受对有序和查询的编辑
  成员](https://linear.app/earendil/issue/ERNDL-1318))。 提供者返回`self.ordered(attach)`
  在变化的输入上给出或`self.ordered(over, attach)`（第11节，"在有序源上列出"）；消费者
  在同一主机上，仅使用`self.list(name, ref.rows, { first })`（或整体，`self.list(name, ref.rows)`）读取它:
  引用的成员是一个手柄，没有可观察的。 **限制**(由订购会员决定，ERNDL-1317)：订购
  成员是工厂自己的`self.ordered`返回的，所以一个门面重新暴露一个引用的有序成员是
  拒绝在成员检查;和列表通过引用读取有序成员，所以`self.list`在对象的
  自己的`self.ordered`源被拒绝（也在重新加载的阶段）。 **`cached`会员**(ERNDL-1354;`local`
  仅限合同，在远程状态和事件中被拒绝）：`AccessFacts = cachedFacts({ lines: { row: LineRow, key:
  ["workspace"], indexes: { under: byPrefix("pathText") }, ordered: { … } }, members: { … } })`声明
  命名缓存：每个缓存的行模式（快照），它的键，它保留的行（`where?`，ERDL-1390：名称和标量
  值，而不是检查行的字段，因为条件是在表的列上）和索引形式和
  有序索引读取器可以读取（所有者自己的表单，根据行的字段检查）;`members: { facts:
  cached(AccessFacts) }` the member. Its node in the normal form is `{ cached: { <name>: { row, key, where?, indexes,
  ordered } } }` (`where` only when declared), so an index renamed or changed, or a `where`添加，是另一个合同
  （合同没有一个保持他们的指纹）;`evolve`携带它不变。 业主
  返回`{ lines, members }`：它自己的`self.cache`按名称处理；成员检查拒绝缺少或额外的名称,
  除了这个尝试自己的缓存（一个引用的读取句柄重新暴露包括：没有门面），以及一个缓存
  行（按类型缓存的列，没有默认值；由`schema`映射的缓存记录，其`map`随附，以及
  一个没有模式的人被拒绝，错误是这样说的），key，`where`（完全是事实，没有一个），或者任何
  声明的索引或有序索引（按名称，其形式：种类，列，`eq`，`where`，顺序，方向）不是
  事实';缓存可能有更多自己的索引。 也在重新加载的阶段。 持有者的引用有一个读句柄
  按名称（`ref.facts.lines`），由声明键入;它不保存缓存，也没有自己的读取（调用是
  `TypeError`，它缺少的属性）：步骤检查的`read`（第6节）是它唯一的读取器，它的读取类型（`get(key)`
  按键，`index(name).get(...)`按声明的形式，`rows()`按行）。 每个读取通过解析
  引用绑定到对象现在服务的实例的缓存，因此所有者的重新启动会移动每个读取器
  到它的继任者的藏匿处。 **主持人键控成员**（决定"文件和表格
  行可以属于主机"，2026-11-09；规范`host-keyed/spec.md`§1）：`keyed(schema, Session)`通过
  主机类型的地址；它的实现是由该类型键入的定义的句柄（`keyed: Session`；另一个
  密钥类型无法激活），引用的成员需要地址（`ref.meta.at(Session({ id }))`，检查和
  编码到规范键），并且种类的名称加入成员的正常形式（`{ keyed, key }`;string-keyed
  员保留指纹）。 更改的键类型是更改`accepts`只能拒绝（值映射不能
  映射键）。
-**方法：**`method()`（无参数，无结果），`method(args)`，`method(args, result)`，`method(undefined,
  result)`. A method without arguments omits them in the API (`c = ? AND (rest) > (…)`, implemented as `bump: async (ctx) =>
  …`); `null`是他们的内部和电线形式（所有者，2026-10-22）。
-**Implements**(owner,2026-10-22):状态成员是工厂返回的JSON `Watchable`(文档句柄,
  一个派生，一个引用成员，`constant(...)`），而不是一个getter；一个方法是一个函数`(args, ctx)`或`(ctx)`；一个
  事件成员是尝试自己的`EventSource<T>`（`self.events<T>()`）或引用的`EventMember<T>`
  （重新暴露）;`queries`成员是`self.queries`返回的或引用的`queries`成员（重新暴露：a
  facade，第11节）;一个有序的成员是尝试自己的`self.ordered`返回的;一个`cached`成员一个对象
  尝试自己的`self.cache`处理它的事实名称。 激活检查
  工厂返回（插件代码）：它为授予的内容（普通的和授予的）公开的成员
  一个给定的状态或事件成员是在工厂之后调用的构建器`() => …`，声明打开,
  仅当授予;slice15§1.3），方法作为函数，状态成员作为JSON监视对象（A `NativeWatchable`或
  其他任何东西都失败了对象`broken`命名成员，Q14），事件成员作为Chord创建的值之一
  （其他任何东西，包括另一个尝试的源，失败它`broken`命名成员），一个重新暴露的`queries`成员
  反对其来源的阴谋。
-**Event members**(decision"Events:fire-and-forget members",owner,2026-11-11):第三种成员类型，一个JSON值
  一个对象发出，传递一次给在发出之前绑定到该对象的每个引用，并且仍然是
  事件被发送，从不折叠，从不保存，从不发送到后来的持有者，下降为一个无法跟上的持有者。 结束
  提供者的持有者是电线持有者：共享它的一个主机的引用（§7）得到到达他们的主机的东西
  在每个绑定之后，也是在它之前发出的仍在传输中的事件（决定"引用共享一条线
  持"）。 远程合约在`events`下列出它们（`events: { paddle: Paddle, reported: Report }`，`reported`
  由打勾给出），一个
  本地合同用`event(schema)`在其平面成员中标记它们，因为`keyed(schema)`标记了一个键控成员。 他们的
  模式只描述JSON（没有`bytes()`）；编辑值是它自己的成员（普通值和给定值）
  与更多）。 类型：`EventMember<T>`（读
  侧，`on(listener, ctx): Promise<EventSubscription>`;引用只公开它，从不`emit`），`EventSource<T>`
  （所有者的，添加`emit(value)`），`EventSubscription`（`stop()`）;侦听器获取`{ value, at }`。 送货、电汇及
  版本：第11、22和27节。
-**保留名称：**`then`、`release`、`state`、`retry`及`granted`拒绝作为会员及蜱虫名称
  声明（引用有它们;`then`将使一个等待的引用thenable）。
-**兼容性（严格，如文档;R6）：**持有只携带消费者的合同`version`和
  指纹，从来不是描述。 提供程序绑定时，两者都等于其当前的，或（切片7b），当
  版本是它接受的版本，指纹等于从它自己的历史计算的版本（第27节）。 每个
  合同变更，包括添加剂，颠簸`version`。 其他任何离开请求未绑定`version`:
  `failed { waiting }`与`contract_mismatch`（切片7a：不是消费者的错;适合它的出版物,
  §3). 指纹复盖params，成员和蜱（正常形式`{ kind: "remote", params, members, ticks }`,
  `ticks`按`{ name, gives }`的名称排序的列表，`gives`排序;D149)，不是主机地址，也不是蜱虫
  标签：更改的刻度（添加，删除，重命名，拆分，另一个`gives`）需要一个新版本，作为成员更改
  确实如此。 合同没有的消费者
  fit等待自己的请求；提供程序对象及其其他绑定不受影响。
-**每个名称都有一种：**成员名称有一种（状态，键控，方法，事件，`queries`或有序）
  历史，一个名字是一个成员或一个蜱，从来没有两者，在整个历史。 在类型级别强制执行
  `remote(...)`并在运行时声明。 远程工厂返回每个成员；引用具有普通成员
  总是和给定的，而授予（§7）。 对未授予的给定方法的调用失败`forbidden`（成员
  存在），另一个未知的`invalid/member`。
-**Params**（所有者，2026-10-21/22）：所需字段的平面记录，每个`str()`，`int()`，`bool()`或`oneOf(...)`
  对于字符串字面量，允许约束（`str({ pattern })`，`int({ min: 0 })`）;没有默认值，可选，嵌套或
  未知领域。 使用一个编译的封闭对象pi-schema检查（缺少或额外的字段）检查每个调用者
  (`invalid/params`)。 标识键是按声明顺序的字段值，每个值都转义，并与`|`连接。
  Params永远不会被复制或冻结：对象保持调用者的对象，按照约定是不可变的。 品牌领域
  （`str<WorkspaceId>()`，任何字符串或数字子类型，§27"模式助手"）在各方面都是`str()`，但它的
  类型：`ParamsOf`给出了品牌，所以交换id是类型错误，指纹是普通字段的。
-**Arguments(R7,Q12,Q15):**始终使用提供者的模式进行验证，无论调用者是谁（受信任的代码是
  不是类型检查的代码：插件是捆绑的，没有类型检查），永远不会与对等发送的模式一起发送；对象模式是
  关闭（`obj()`设置`additionalProperties: false`），因此未知字段失败`invalid/args`而不是
  剥离;没有任何东西被复制或变异;参数没有默认值（可选字段是`opt()`，处理程序写入
  `args.limit ?? 50`)。 不检查普通数据的相同主机参数（没有原型或getter检查）：调用者传递
  按惯例的普通数据。 提供程序模式在第一次使用时会延迟编译，缓存在由模式键控的`WeakMap`s中
  所有者；接受版本的验证器也在首次使用时。 字节为叶子（`instanceof Uint8Array`，可选长度
  绑定），从未走过。 结果和状态未经验证。
-**Providers**(`bindProvider(Type, accepts)`,L1):每加载一次运行`checkAccepts`并重新加载并保持
  验证映射；每次调用`checkArgs(provider, method, raw, boundVersion, context)`返回标记值,
  `{ kind: "method"; args; result? }`（当前形状参数，对于旧版本调用者，结果映射回来）
  或者`{ kind: "call"; args; call }`（提供者自己替换被删除的方法，由Chord调用，切片7b，如
  `call(args, ctx, current)`与对象的当前成员，§27）。 绑定记录映射是否替换
  方法，所以只有这样才会尝试保留其工厂的成员。 该
  绑定仅由服务类型的注册和飞行中的调用持有（GC测试；没有全局强缓存）。
-**错误**（L1，切片3a）：`ChordError`与一个代码，对于某些代码，一个原因，一个封闭的联合是
  链接协议（在协议版本中添加一个;一个接收器拒绝未知原因;一个测试引脚列表）:
  `invalid`(`args`,`params`,`member`,`host_address`,`reentrant`,`read_after_bulk`,`cycle`),`contract_mismatch`
  (`updating`),`forbidden`(`revoked`),`gone`,`not_ready`,`released`(`ended`,`closed`,`settled`,`version`,`discarded`;none for a holder's own release),`too_large`(`part`)、`unavailable`(`locked`,
  `park_timeout`，`busy`，`storage_failed`，`undeclared`：一个注册表没有插件在这里服务，（8），`aborted`。 一个失败的检查命名pi-schema的JSON指针路径（"未知字段"，"缺失"，其他
  pi-schema的消息;键中的`~`和`/`转义为`~0`，`~1`）。 插件抛出`PluginError(code, message,
  details?)` for codes of their own; anything else crosses a link as the plugin code `internal`用它的消息，从来没有
  堆栈或原因;插件错误从不使用Chord的代码。 从电线重建的错误不会被复制，只有它的
  信封被检查；格式错误的信封是协议错误。 Chord的root导出`invalid`和`forbidden`，其中
  应用程序的API重新导出，所以一个插件抛出一个决定的`ChordError`（决定"教程间隙"（4））。
  **A keep error keep no code**（决定"a keep error and an object's creator keep no code"，"Keep failures are
  惰性拷贝"）。 一个错误保持很长时间将保持引发它的代码：V8保持每个错误的函数和接收器。
  堆栈的帧，直到它被读取为文本（一个退休的插件生成，主机的`load`加载的每个方面），以及
  插件自己的类的错误保留了该类（它的方法，它们关闭的内容），就像闭包的原因一样。
  所以Chord以两种方式传递错误并保持错误（`data/kept.ts`）。 **原件只发给被递给
  在那一刻错误;存储，排队或稍后读取的所有内容都是保留的副本。**
  -**此刻递上**（一个呼叫的拒绝，一个上下文的中止原因，报告给`onError`，读其
    计算错误）：原始错误，其堆栈及其原因'（`cause`，一个`AggregateError`的`errors`）制作文本
    第一(`handedOut`)。 一个应用程序保留它（一个`onError`的报告日志，一个调用在页面状态下的失败）是它的
    自己的选择。
  -**存储、排队或稍后读取**（每个手表的失败调用，排队与否，以及一个手表的打开失败；稍后
    读取；对象、引用、保留、路由或源的失败、拒绝或结束状态和最后失败;
    企图放弃和停放的原因，其工作印章；准备拒绝；登记处的组成或地图
    失败；挂起的附件失败；作业运行结果；报告`load`和`reload`返回）：惰性副本
    （`keptError`），在存储它的地方进行一次：平台类的错误（ChordError、PluginError或
    它派生自的内置类），它的名称，消息和堆栈作为文本，ChordError或PluginError的代码，原因
    和详细信息，它自己的其他可枚举数据字段作为JSON数据（它的名称，消息和堆栈被读取一次，;
    所有其他字段，其原因和聚合的条目都被读取为自己的数据字段，从不运行访问器;什么
    不是JSON被遗漏），它的原因复制一样，只读的步行。 原因链在没有递归的情况下进行,
    循环或共享原因一次;复制和格式化都不会抛出（它无法读取的错误变成
    是这样说的）。 没有堆栈或原因的错误Chord是惰性的。 保持没有错误的抛出值
    作为原始数据时的本身，其他作为它的JSON数据，没有原型，它没有（所以一个消息从
    复制将其命名为从原始文件中读取的名称："[一个不可打印的对象]"）。
  尝试的第一次依赖性检查仅在其停放持续时保留其原因。 什么停放或破碎的尝试显示
  依赖项的失败是这样一个副本，而不是依赖项的错误：它的原因是按值比较的，所以它保持
  第一个失败一样，这将是第一个退休的提供者。描述状态的错误（"等待
  X"，"X正在加载"）和从电线重建的错误是在没有堆栈的情况下进行的。
-**方法返回数据，**从不对象;一个对象作为其地址分发，接收器执行`ctx.get`。
-**没有回调作为参数，**在任何一种上：行为通过注册表，多步工作通过作业,
  通过流输入，通过核心对象运行时服务。 真正的模式，而不是`Type.Unsafe`。

---

## 6. 对象

### 生命周期

```
(get) → [admitting] → activating (parked on its dependencies → own steps) → live → ending → ended
              │              └→ failed (backoff) → activating …
              └→ failed (denied): parked until its admission allows
                     live → failed (a runtime failure of the owner, slice 6a: broken, by reload or retry only)
                     live → admitting (its admission changed: sealed at once, slice 14)
```

-**每个身份一个对象。**第一个`get`运行工厂;后来得到共享对象。
-**Lifetime遵循kind和params（q-A，所有者，2026-10-21）：**没有`lifetime`选项，也没有懒惰标志。
  具有空参数的`local`类型与主机一样长：在主机开始时急切地开始，从不以引用结束
  计数（它可能保存持久数据，P3，并向注册管理机构贡献，R21）。 每个其他`local`类型和每个
  `remote`类型在引用时存活（`linger`在上次引用后短暂保留它）。 没有远程对象有主机
  生存期：其标识包括主体，而长寿命的部件属于本地共享存储。 下面,
  "主机生存期对象"是指具有空参数的`local`对象。 运行和完成作业运行保持他们的
  对象作为计数活着，而不是作为引用，而尝试是活的或激活的（"切片6a小项目"（12））;当
  计数达到零，没有持有人，对象结束（§15）。
-**激活**（每次一个新的尝试，以`readyTimeout`为界，等待前一个实例的
  teardown included):一个承认类型的尝试首先运行它的`admit`(下面的"承认");工厂运行;单例文档采取`initial()`和,在对象的第一次激活,
  持久化文档加载及其表的定义被检查和迁移（切片6a；截止日期在
  急切的迁移工作）;它的请求被提出（`self.get`，`self.registry`，键控引脚），并且尝试是
  **停放**直到每一个都是活的和水合的（下面;截止日期暂停）;然后它自己的步骤在
  截止日期：土人陆续开放，随附后，返回的成员被检查（第5节）,
  派生计算;例程开始(切片5). 当所有这些都成功时，对象就会生效。 激活时运行的内容
  它的普通成员读取的是什么（ERDL-1242）：在具有跟随成员的版本中，对象遵循其普通状态
  成员和每个读者（和自己的`self.query`）没有跟随成员单独读取（一个a方法通过
  derive的`value`包括在内），对于尝试的生活;读者只跟随成员阅读时打开的东西
  跟随他们，激活后，不要停放它。 无论对象运行什么尝试（活的，重新启动的
  激活后继者）也跟随每个被跟随的成员其持有者的需求（第11节，"对象级别的需求"），所以一个
  继承者打开它的持有者所读到的东西，他们在一帧中移动到一个值；一个读者，他的最后一个跟随者离开了。
  等待它的尝试没有等待。 一个没有跟随成员的版本没有支付这一切：没有跟随，没有
  读者武装，没有步行（D134）。 电话在它的后面等待
  **门**直到那时。
-**Seal fence**（所有者，2026-10-26）：每次尝试都有一个seal token（作业运行调用自己的，为其状态
  变化和结果）。 密封后，通过尝试的手柄的新工作在使用时被拒绝（`self.tx`，`ctx.get`,
  作业或例程开始）;提交在进入商店的提交步骤时被检查（密封：拒绝`released`,
  没有写任何东西）和采用（在SQL：持久性期间密封，在对象的文档中采用，它的阶段作业
  对象也被采用的变化：决定"第二个规范审查：多数"（3））；在密封时，一个尚未进入步骤的事务被中止，行被释放，一个开始的步骤
  在拆卸完成之前完成;清理(引用、存在、活动计数)仍然运行. 一个变化
  对另一个值的承认也是密封的，但是通过承诺的调用（"承认"，"承诺的调用
  答案"）。
-**Ending**(slice1,2):新的呼叫被拒绝;每个正在运行的呼叫的呼叫者一次获得`released`;
  处理程序在中止的上下文下在后台运行，它的`self.tx`抛出`released`（一个正在运行的
  方法可以在结束后改变任何东西）。 每个调用都在一个上下文中运行，该上下文由其调用者和对象的
  结束（链接，直到调用解决：到尝试的一个控制器，或在一个承认的尝试通过中止
  它自己的尝试中止，所以它的承认的改变可以通过一个承诺的调用；一个调用者的
  取消只中止它自己的调用）；调用方上下文已经中止的调用在其调用方上下文之前被拒绝。
  处理程序运行。 然后**排水**等待
  处理程序自己的承诺，以`closeTimeout`（`drain_timeout`报告）为界，以相反的顺序关闭,
  文档被删除，派生分离和引用最后释放（关闭可能使用它们）。 例程停止和作业
  遵循他们的规则（切片5）。
-**一个活动对象可以失败**（所有者，2026-10-26）：所有者的运行时失败（`migrate`在访问时失败，a
  存储的版本比代码更新）密封实时尝试并使对象`failed`（`broken`）：调用拒绝
  随着原因，成员国保持他们的最后价值，当地人接近，文件留在对象上;恢复由
  reload或`ref.retry()`;活的家属保持活着。 它的引用一直遵循每个成员（它自己的和
  重新暴露的），直到印章之前承认的提交通过并发布一次，然后取其最后的值
  （审计A10，2026-10-30：一个规则，重新启动），重试的工厂等待。
-**停放在其依赖项上**（依赖模型§3，切片7a;取代R18的依赖期限和退避）：a
  依赖是尝试在上线之前声明和需要的内容：`self.get`（本地或远程），`self.registry`,
  键控引脚（另一个对象的键控成员上的`at(key)`）;`self.follow`是尝试自己的步骤，而不是依赖项。
  当任何依赖项都不是活的（和水合的）时，尝试被停放并且它的对象显示:

| 其依赖关系 | 对象显示 |
| --- | --- |
| 任何`loading`，都没有失败 | `loading` |
| 任何`failed` | `failed { waiting }`,`retryAt` undefined,error `unavailable`"waiting for X:<root cause>"(x按声明顺序第一个失败的，通过它的消息"waiting for...:"找到的根本原因；总是这两个，所以一个轮次的等待尝试结束；在500个字 |
| 一个失败的`invalid/cycle`（一个依赖环）或`forbidden`（一个拒绝它的`authorize`：权威，M§3.6） | 带有该错误的`broken`：除了`ref.retry()`或重新加载之外，没有任何东西可以治愈它 |
| 一个`ended`（撤销，其主机关闭） | 带有该错误的`broken`：请求无法返回 |
  | 一个被录取拒绝（第14片；在`forbidden`行之前检查） | 带有该错误的`failed { denied }`：当依赖项被承认时，它会停留并继续；没有`parked_long` |

  **停放时没有超时：**没有依赖期限，没有退避（下面只有`parked_long`的诊断报告）；尝试的`readyTimeout`期限暂停
  （当急切的迁移暂停时），并在预算剩余的情况下恢复；身份退避保留为对象自己的
  仅限`transient`故障。 **唤醒：**停放的尝试再次检查依赖项的每一个变化（活,
  loading,failed,a new cause compared by value,ended,and its first output,below),在
  导致它们的批处理（检查或加载固定键时的更改会被记住）;它永远不会重新运行它的工厂。
  停放的尝试保留其文档，声明，请求和密封 token，并且不持有本机。 **依赖关系
  检查是边界：**一旦所有的都是活的（和固定的键加载），自己的步骤运行；一个离开的依赖项
  `live`之后什么也不改变（r18在live之后：对象生效；它通过该引用的调用满足它的
  状态）。 **重试传递：**`ref.retry()`（或`retry`消息）在`failed { waiting }`传递的对象上
  对其失败的依赖关系（审计A5，2026-10-30）：在一个主机上，重试的步行保持一个访问集，所以一个钻石
  重试一次共享依赖项；跨链接，`retry`消息携带一个跳预算（`hops`，从第一个跳预算16
  主机，每个主机少一个，降为0），因此主机之间的等待环会传递它，直到预算耗尽
  （不开始尝试）和跨主机的钻石可能会重试共享依赖项两次（无害）。 一个`broken`或
  `transient`一个开始尝试，一个停放的一个传递它，一个在索引中等待未绑定的请求保持原样
  （一个事件唤醒它），一个被拒绝的持有链接重新运行它的开始。 停放时`retryOn`唤醒什么也不做。 何时
  一个停放的对象的最后一个引用去了，它立即结束（它不是活的：没有`linger`）并释放它的请求。
  `broken`仅用于对象自己的代码，周期和权限;没有失败保留引用（R18重试触发器
  消失了：停车取代了它）。
-**依赖周期被拒绝（Q5）：**每个对象实例都有一个uuidv7实例id，在其第一个实例时生成
  尝试;重新启动的对象得到一个新的，所以旧的链永远不会匹配（切片4b，第一个用户;D4,
  所有者，2026-10-24）。 在一台主机上，在
  `self.get(B)`在A的激活期间Chord跟随从B激活对象的等待边缘;到达A是a
  循环。 在主机中，激活期间进行的保留会在其标头中携带实例id的激活链
  （有界;从不受信任的链接中忽略）：当正在激活的实例处于
  链（切片4b;在一个主机切片1上;最多32个条目;本地创建的对象继承激活链）。 A
  循环失败激活`broken invalid/cycle`以循环为原因（"A→B→A"），每个其他激活
  以相同的方式对其进行对象;不保留引用。 与`invalid/cycle`失败的依赖使其依赖
  **破碎**具有相同的错误（所有者，2026-10-24：它将等待一个永远不会愈合的环）;没有的家属
  在循环中断上，重新加载或`ref.retry()`恢复它们。 一台主机上的步行遵循等待边缘
  激活和停放的尝试（确切）。 重新加载后再次检查。 成本：每个声明的参考O（链）,
  仅在激活期间。
  **差距：跨主机的环在同一时刻启动**（所有者，2026-10-29：没有探测）：当它的链被固定时，它就被固定了。
  创建对象，因此不会检测到进入已经激活的对象的循环。 示例：服务器上的A和B
  在同一时刻开始的worker上，A声明B，B声明A;持有携带`[A]`和`[B]`，两者都没有找到
  另一个，没有依赖期限都停留在那里。 它是可见的：一个尝试停在比它更长的时间。
  `readyTimeout`，无论它的拦截器（审计A11，2026-10-30），每个停车事件报告一次
  `parked_long { object, waitingFor, state, since }`（`waitingFor`拦截器的标签，`state` `loading`或`failed`）;没有失败或重试。 一个循环是一个插件错误;**指南的四个
  规则**对于插件作者和代理（host README）：（1）工厂只声明对象需要的东西，而不是类型
  这需要它回来;（2）反向引用和偶尔的查找进入方法和例程（`ctx.get`）;（3）数据
  通过状态和注册表向上流动，而不是相互的`self.get`;（4）服务器上的主机生存期对象从不声明
  工人类型在他们的工厂。
-**失败：**一个破碎的部分失败整个对象：一个投掷工厂，文件水合或`migrate`，一个失败
  open，一个在激活期间引发其第一次计算的派生。 在对象是活的之后，一个投掷。
  只失败它自己的成员（`broken`，W1）。 原因被标记，并由Chord从失败的地方决定:

  ```ts
  cause: { kind: "transient"; error: ChordError }   // the object's own effect failed (an open, a follow): backoff
       | { kind: "broken"; error: ChordError }      // its own code (factory, derive, hydration, migrate), a cycle, authority
       | { kind: "waiting"; error: ChordError }     // not its fault (slice 7a): no provider, no fitting version, a
                                                    //   dependency failed; retryAt undefined, woken by an event
       | { kind: "denied"; error: ChordError }      // its admission, a dependency's or a route's refused the caller
                                                    //   (slice 14): no backoff, woken by the decision
  ```

  只有`open`可以选择`broken`本身（`throw broken(error)`，例如无效配置）。 **短暂**原因
  获得每个身份**的退避（1s加倍到60s；一个没有对象的地图，所以一个失败的对象在之后被收集
  它的窗口运行时的最后一个引用;并发获取共享一次尝试;成功重置）。 **破碎**的是
  只通过触发器重试。 触发器（两者）：`ref.retry()`，插件重新加载（slice7b，§21）和唤醒信号工厂
  用`self.retryOn(...readables)`声明（slice8;工厂中的任何地方：工厂指定，Chord安装
  的watch之前打开，所以一个失败的开放仍然有他们）。 每个触发器都像`ref.retry()`一样工作：
  退避窗口被跳过，尝试现在开始，持有者被告知`loading`。 `retryOn`源必须独立于
  尝试(注册表值);引用的成员是类型错误. 一个方面不能失败
  在`load`之后：它的设置只声明（抛出的设置将其插件从`load`中删除，在`load`的
  `failed`;decision"per plugin at startup and reload";owner,2026-10-26,2026-10-30)。 对象显示的失败是
  保留为惰性副本（第5节，"保留的错误不保留代码"）。
-**一个对象保留它的创建者**（决定"一个保留的错误和一个对象的创建者不保留代码"）：一个对象
  是在它的第一个getter的上下文（一个方法的`ctx.get`，一个工厂的`self.get`在它的尝试
  激活，根，持有），没有上下文的取消（一个getter的取消不会结束共享对象）。
  它只在第一次激活运行时保留其余部分：激活是它的创建者的工作（在
  a reload，§21;它的开门红等待;入场要求它的路线）。 一旦激活结束（活,
  失败，放弃）或对象结束，它只保留创建者的遥测（跨其后期工作的父级
  使，和工作的指标计数），以及从它做的每个上下文（它的尝试"，他们的开放者"，例程",
  如下'，documents'）看到剪切：在短暂调用下进行的长寿命对象既不保留该调用，也不保留
  尝试或对象，使它，也不是他们的代码。 **限制：**第一个保持停放的激活保持其
  创建者的链，直到它继续或结束：停放在它的依赖项上它显示`loading`或`failed { waiting }`和
  报告`parked_long`;停放在其第一次入场的否认它显示`failed { denied }`（没有`parked_long`，作为
  对于任何否认），直到它被允许。

### 入场（切片14;`slice-14.md`§2;`host/admission.ts`）

工厂是同步的：在构建调用者的对象之前，它无法读取有关其调用者的数据。 一个遥控器
类型的**入场**做。

```ts
export const Transcript = remote("transcript", { version: 1, params: { session: str() },
  hostAddress: ({ session }) => Session({ id: session }),
  admission: obj({ mode: oneOf("read", "write") }),          // the data's schema: not in the wire fingerprint
  state: { title: str() }, methods: { say: method(str(), str()) }, ticks: { speak: { gives: ["say"] } } });
host.serve(Transcript, (params, principal, { mode, granted }, self) => ({ title, say }),
  { admit: ({ session }, principal, self) =>
      self.derive([self.get(SessionAnswer, { session, person: principal.id }).mode], ([mode]) =>
        mode === "none" ? deny("no access") : allow({ mode, granted: mode === "write" ? ["speak"] : [] })) });
```

-**仅限远程类型。**声明`admission`或tick虫的合约与`admit`一起提供
  （类型需要它）;`admit`对于任何其他类型或`local`类型，都是声明错误。 `admit`的`self`（`AdmitSelf`）有`get`（和`at(key)`在它得到什么），`registry`，`derive`和
  `liveQuery`，没有别的：入场决定，什么都不拥有。 该值是纯JSON，很小，很少
  改变（一个模式，一个角色）：一个对象，`allow({ granted: [...], ...data })`。 **`deny(reason, message?)`**
  （切片15§2）：`reason`是英文的，对于日志，`forbidden`错误的消息;`message`是作为数据的消息
  （`MessageData`，`{ namespace, key, params }`，§23），人所看到的，由他们的客户以他们的语言呈现。
  它作为错误的`details.message`传播：在被拒绝对象的`failed { denied }`中，在调用的`forbidden`中
  它和在`forbidden/revoked`的调用拒绝削减。 消息改变的拒绝是一个新的决定（a
  持有者的新失败，没有重建）;没有`MessageSchema`的消息打破了尝试。
-**授予**（切片15§1.2，D149）：`granted`名称tick。 合同中没有勾选的名称（成员的名称）
  包括：成员是通过给他们的tick授予的）打破尝试，命名合同和
  名(`its admission granted "add": no tick of its contract`)。 Chord通过列出的关闭来比较决策
  tick（D153Q8）：相同的tick按另一个顺序，重复，或与tick列出的一个给出的是相同的决定,
  没有重建（当`manage`给出`export`时，`["manage"]`是`["manage", "export"]`）;闭包被读取为
  版本的报价索引（每个报价的收盘价预计为两个30位字，一个最多60个报价的合同），
  上面排序的名称。 工厂得到`granted`作为一组闭包的tick虫和他们给出的成员，每个一组
  版本和关闭，而一个决定持有它（弱），所以`granted.has("export")`和`granted.has("add")`读取
  同样;Chord仅构建和公开授予的给定成员。
-**承认。**承认类型的尝试在其工厂之前运行`admit`，在其开始后运行一个微掩码，并且
  停泊在其要求与现有的停车场。 入场阶段不等待前一次尝试的
  拆毁，只有工厂才拆。
-**决定。**随着每一个请求的生活和水合的决定被读取：`deny`停泊的尝试和对象
  显示`failed { kind: "denied", error: forbidden(reason, { message }) }`;`allow(value)`以`value`（`granted`一组）运行工厂。 A
  值既不打破尝试。
-**观看。**从其允许的尝试遵循决定及其来源通过主机的出版物：a
  改变在改变它的批次的冲洗中生效，同时尝试打开它的本地和上
  一个老的尝试，耗尽重新加载。

| 会发生什么 | 的尝试 | 在上面运行的呼叫 | 持有者 |
| --- | --- | --- | --- |
| 相等的值（规范JSON） | 什么都没有 |  |  |
| 源正在加载：其提供程序重新启动，链接关闭 | **保留最后的决定** | 走吧 | 不变 |
| 另一个允许的值 | 密封，新的尝试承认 | 拒绝`unavailable`;一个承诺的答案与它的结果 | `loading`，则`bound` |
| `deny` | 封，新的尝试被否认 | 拒绝`forbidden/revoked`;一个承诺的答案与它的结果 | `failed { denied }`，在那个冲洗 |
| 源失败或结束;阅读决定抛出 | 密封，新的尝试停在源头上 | 至于另一个值 | `failed { waiting }` |

  密封上没有排水：没有提交的调用的调用者立即被拒绝，密封的尝试发布
  仅此而已（在剪切保持持久性之前承认的提交）。 它的拆解在后台运行，因为任何
  结束的;下一个工厂等待它。 一个在电线上划过封条的电话在门口等着，然后在
  下其值的下一次尝试。
  **两个限制，接受：**一个源，其继任者失败或在重新加载后停车密封每个读取的对象
  它;读者版本不适合的新合同（`contract_mismatch`）的源失败，未加载,
  因此，在部署中，服务器优先，worker上的每个承认的对象都被密封，直到该worker的步骤。 **入场
  来源`accept`他们以前的版本。**
-**承诺答案的电话**（ERNDL-1721）。 问题：一个打电话的人自己写了一个被承认的打勾
  （它可能做的最后一件事，它自己的一个较低的角色）被拒绝了`unavailable`的写入
  通过，重试做了第二件事。
  -**Committed:**一个调用一旦它下面的一个commit通过了seal fence就被committed:它进入了商店的步骤，或者
    它在内存中采用（一个什么都没有改变的事务什么都没有提交）。 进入步骤的提交计数
    即使它的步骤检查然后拒绝它：呼叫回答拒绝，就像没有印章一样。 A
    它在这个主机上所做的调用的提交算作它自己的调用：调用链将它承载起来（`CallNode.commit`，通过
    `DocumentsOwner.committed`）;在另一台主机上为它制作的一台没有（链在链接处停止）。
  -**幸免：**不改变其承认削减一个承诺的电话，拒绝包括（decisions.md，"一个电话，
    committed answers through a denial"）：其调用者获得其处理程序返回的内容，并且新的承认从
    下一个调用；没有提交的调用被拒绝，`forbidden/revoked`表示拒绝，`unavailable`
    否则。 它的ctx保持不变，所以它的调用等待应答；它自己的对象的事务在密封后
    被拒绝`released`，就像任何密封的尝试一样;拆卸的排水管等待它（所以下一次尝试的工厂
    也等待它，直到`closeTimeout`），并且它的调用者仍然可以通过该漏极取消它。 通过链接
    相同：另一个值显示`loading`，它使持有的呼叫保持在飞行中，每个呼叫都由它运行的实例应答
    on;失败，包括拒绝，取消绑定保留，并且提供程序将提交的调用留给其实例
    （`unboundByFailure`：一个被服务的调用是调用链的一个节点，所以它下面的一个提交标记它）。
  -**直到它的答案解决，两个转换结束它**，因为它们结束当前尝试的调用;例外是
    这是唯一的再接纳，对象保持密封的尝试，直到那时。 对象的末端（其上的`released`
    主机；在一个链接上，删除它的类型立即回答调用`unavailable`"...不在这里"，§21）。 A
    重新加载的提交（`released`）：新的代码替换了调用，并且一旦其密封的尝试耗尽，调用就结束了
    结束，当它是（总是重新启动：一个活动对象的尝试运行它的工厂只有在耗尽之后），所以
    一个在排水沟内完成的仍然回答。 退出调用将不再等待重新加载提交。 重试
    报告仍然等待它的依赖性检查，这可以遵循旧的流失。 漏等待没有继任者
    (§21). 一个调用饶恕了重新加载已经替换的代码，被重新加载的命运中的应用程序代码重新接纳
    使（例程的停止，开瓶器的中止），是退休的，因为它是幸免。 一个调用一个重新授权在重新启动时备用
    排水旧尝试与它一起排水，并以其密封结束。 拒绝（无论哪条路径显示）和
    继任者（它的工厂，一个活的失败）没有结束它：电话回答。
  -**一个限制：**一个等待自己的对象（调用它，`ctx.get`s它并等待它的生存，或等待
    在一个需要它的对象上）等待后继者，它等待这个drain：它停止，直到`closeTimeout`
    然后失败`released`。 在写入可能改变其自己的访问之后，处理程序无需等待其
    自己的对象。
  -**成本：**§30（"承认的对象"，"通过印章围栏的提交"）。
-**重建保留入场的要求**，直到后来的尝试入场约束自己：一个来源只持有
  在重建过程中，招生永远不会结束。
-**拒绝保留什么**（ERNDL-1536;decisions.md，"一个消失的引用保持其最后的状态";它
  替换为"拒绝不保留价值"）。 撤回的访问是一个失败像任何其他拒绝对象的
  引用：他们的同步读取保持最后一个状态（成员值，`ref.granted`及其给定成员，最后一个
  grant），一个watch得到一个`failed`调用并保持打开状态，一个成员派生计算它的最后一个值，并调用
  拒绝（`forbidden`，`forbidden/revoked`对于那些在飞行中，除了一个承诺：它与它的结果回答,
  "承诺答案的电话"）。 通过链接，消费者保持其副本，不绑定。
  下一个允许再次绑定：新的值（watch的下一个值整体）和新的授予。 没有新的东西来了
  拒绝（提供者释放了保留）;无论如何到达的东西都出来了。 一个UI隐藏`ref.state`所说的被拒绝。
-**一个失败的承认对象跟随它的承认**（代码审查1）：一个工厂破裂或失败的对象
  活，仍然表现出一次否认，`failed { denied }`代替其失败，其引用保持他们的最后
  价值和它的持有者不在存在；它的失败工厂不是为此而运行的。 另一个允许的值重试它，作为
  唤醒信号可以;同时失败的源不会改变任何东西。
-**被拒绝对象的依赖项**显示`denied`并用它治愈（上面的停放表）。 `ref.retry()`在一个
  拒绝对象只传递给入场失败的依赖项。
-**在一个承认的对象中没有作业**（`self.job`也有一个声明错误）。 为一个人工作
  住在`local`商店，携带该人在其参数中，并在每次运行时再次询问该人的访问权限。
-**流连忘返：**一个挥之不去的对象，没有持有人的决定改变结束。 存在：§19。 分期：§21。

### 步骤检查(ERNDL-1354)

问题：权限和它允许的写入必须是一个决定。 在交易之前检查，撤销可以
在检查和写入之间着陆;所以插件在每个这样的写入周围保留了自己的队列（p4的`commitIf`）。
事务改为声明检查，Chord在提交步骤中运行它:

```ts
self.tx(async (tx) => {
  tx.check((read) => mayLink(read(access.facts), caller, workspace, thing) || refuse(messages.mayNotLink));
  tx.put(t.links, { workspace, thing, of: kind });
}, ctx);
```

-**它运行的地方：**在提交的第一阶段（`"check"`，在退休之前，创作和写入），反对
  采用的缓存加上其组早期步骤的复盖（第10节"缓存表"）；因此撤销
  在检查的步骤被看到之前提交，也是同一组中的一个。 检查是什么同步纯函数
  它写道：一个回滚的组在其提交单独运行时再次运行它。
-**它读取的内容：**仅通过`read`：`read(cache)`用于对象自己的缓存之一，`read(ref.facts)`或
  另一个所有者的`read(ref.facts.links)`（一个`cached`成员，第5节，按其事实键入），每个视图通过
  的步骤。 `read`和
  它的视图仅在检查运行时有效（`invalid/args`之后）。 一个自己的缓存读取直接显示所采用的
  状态，没有组的前面的步骤：里面一个检查，通过`read`阅读。 拥有者没有的`cached`会员
  live实例拒绝提交`unavailable`。
-**同步：**检查在步骤中运行到其结束。 返回promise的函数是类型错误（`tx.check`的
  回调返回`CheckResult`，没有promise），并且从无类型代码中它的promise拒绝提交
  `invalid/args`（自身结果忽略，无未处理拒绝）。
-**拒绝**是任何抛出：提交拒绝该错误不变，没有任何内容被编写或采用，并且
  对象保持活动状态（没有`broken`，不像商店拒绝的步骤）。 Chord没有`refuse`助手：插件抛出
  它自己的错误（p4的携带消息作为数据）。
-**没有写入的检查**仍然提交（seq，元数据，没有写入的发件箱提交），就像任何带有
  暂存写入：Chord没有只读提交步骤，事务外部的普通读取回答了这样的检查
  如果没有一个决定，就会做出一个决定。

### 工厂原则

```ts
host.serve(NoteStore, ({ session }, self) => {
  const notes = self.document(NoteDoc);                                    // section 9
  const index = self.document(Index);
  const count = self.derive([index], ([i]) => i.ids.length);           // section 12
  const watcher = self.open(async (context) => watch(dir, { signal: context.abortSignal }), (w) => w.close());   // section 13
  self.onLive(async (ctx) => { for (;;) { await sleep(HOUR, ctx); await cleanup(ctx); } });   // section 14
  const imports = self.job(ImportJob, { run, finish });                 // section 15
  self.contribute(Http, { routes: { … } });                             // section 17
  const info = self.get(SessionInfo, {});                               // start data, section 18
  const catalog = self.get(Catalog, {});                                // section 7
  return { index, count, add: …, startImport: … };
});
```

- 同步和声明性：没有等待，没有副作用；异步工作发生在激活（打开），调用，
  例程和工作。 在调用者运行之前必须阅读的是调用者的（上图）;`self.job`是
  没有在承认类型的工厂申报。
-**`self.events<T>()`**（决定"事件：fire-and-forget members"）声明尝试的事件源，在任何
  工厂（本地或远程，任何参数：事件永远不会持久化）；在暂存中，它返回一个惰性句柄。 它属于
  到尝试：一个`emit`后，尝试的印章抛出`released`（印章围栏）。 重新启动的对象是旧的
  尝试发射直到其密封（第21节）。
- 句柄在其尝试的生命中保持有效（所有者，2026-10-26：文档和行属于对象;每个
  尝试的句柄携带其印章标记和定义版本）;没有任何东西是"在使用时读取"或重新获取的。
- 在重新加载时，工厂再次运行：在暂存记录`self`（仅声明）中，然后是真实的;每个
  活对象重新启动（相同的文档；它正在运行的调用和它们引起的调用在旧的尝试上完成，新的
  工厂运行一旦耗尽），被删除类型的对象结束和他们的持有者等待（第21节）。

### 模式：共享存储，每个主体视图

```
NoteStore {S1}          local shared store: the stored notes, once
   ▲ self.get                 ▲
Notes {S1} as owner      Notes {S1} as read-only guest
 granted "authored", "add"   granted nothing: its plain members only
```

重型或共享部件（一个Durablewatch，一个提示观察器，一个沙箱，一个商店）在一个`local`共享商店里生活一次;
per-principal `remote` views获取它并公开其主体可能看到的内容。 权威是视图的;商店是
信任并为主机服务。 视图从商店中读取一个值（每个商店计算一次，而不是每个客人计算一次；第12节）。 任何插件都使用这种模式与相同的原语;基本代码并不特别。

**Worker-wide native owners：**facet不能`self.get`它所服务的类型，因此每个会话本机的所有者（
收件箱观察器，沙箱）是一个具有空参数（主机生存期）的`local`对象，它从核心的开始读取其会话
数据（`self.get(SessionInfo, {})`，在其开瓶器中读取）。 路径是由插件从通用的开始数据（
数据目录），从来没有提供每个插件。
这样的对象不能在其工厂中`self.get`会话作用域的对象（会话只有在激活后才知道）:
它得到一个与`ctx.get`在例程或方法（R22）。 只添加激活后计算params的`get`
如果一个真实的案例需要它。

**本机是一个稳定的经理（`self.open`一次）；会话中的一个例程
位置切换其内部资源（被监视的目录）和颠簸的一代，所以从旧的后期事件
位置被丢弃。

---

## 7. 参考资料

| 哪里 | 空气污染指数 | 已发布 |
| --- | --- | --- |
| 工厂 | `self.get(Type, params)` | 对象结束时 |
| 一个电话 | `await ctx.get(Type, params, { readyTimeout? })` | 当处理程序解决时 |
| 外面 | `await host.get(Type, params, context, { readyTimeout? })` / `host.hold(Type, params, context, { readyTimeout? })` | `release()` |

-**`host.get`**（和`ctx.get`，`host.registry`）解析与引用，一旦它的对象是活的和**水合**
  （其绑定的每个成员国都有一个值）。 它等待，而参考是`loading`，`failed { transient }`
  或者`failed { waiting }`，直到它的`readyTimeout`（默认60s，呼叫者的选择），然后拒绝最后一个
  原因;只有`failed { broken }`和`failed { denied }`（切片14）一次性拒绝（所有者，2026-10-29，决定
  "Getters通过`waiting`等待"）。 A
  放弃的getter释放其引用。 **`host.hold`**一次返回跟随其对象的引用
  直到释放（加载，活，失败和重试，因为它的对象，再次加载，而它的链接关闭），永远不会
  拒绝；只有无效的params抛出（一次检查：设计审计7，2026-10-27），以及`load`之前的使用（`not_ready`,
  §3). 它去的地方没有服务的类型是`failed { waiting }`（§3;slice7a），在5秒后报告`unbound_long`。它的`granted`在第一次绑定之前是空的（slice3b，slice15）。 UI保存并显示
  `ref.state`;需要对象的代码现在得到它，它通过的耐心。 没有`state: false`选项
  (C8)且没有`optional`标志。
-**给定引用上的成员**（slice15§1.4）：远程引用始终具有其普通成员和`granted`，
  它的绑定给出了一组名称（它的tick和他们给出的成员）。 给定的成员是成员（相同
  对象每次），而绑定授予它，否则`undefined`;直到引用第一次生活或拒绝每
  给定的成员在那里，所以工厂连接一个尚未绑定的`self.get`依赖项（其读取和调用失败
  `forbidden`一旦在没有授予的情况下绑定）。 `granted`是引用自己的：它看到的最后一个绑定的授予
  现场，在参考的版本（审查轮2）;保持，而它加载，等待，失败或被拒绝，一旦它结束
  （它的最后一个状态，下面），第一个之前是空的。 **旧消费者的补助金**（决定"跨版本滴答";
  ERNDL-1358)是它的版本名称，有一条规则：**只有当它的每个成员被授予时，它的版本的一个刻度才算作授予
  给予有；一个成员被删除，因为当给予它的tick被授予时，它被视为授予。**全文：
  版本时，它成为（`tickMapping`，§27）的每一个tick被授予（重命名读回其旧名称，分裂
  只有当它的所有目标都被授予时，一个删除的勾号永远不会）和它在该版本中给出的每个成员（通过
  它也给出了tick虫）是被授予的，所以一个成员移动到另一个tick虫从持有者手中拿走tick虫而没有该tick虫
  （v1的`work`给了`exec`，v2的`run`给了它：单独授予`work`的v1持有者都没有）；它的版本给了
  根据当前授予的名称的成员；以及从授予的版本的刻痕中删除的给定成员
  这给了它（它没有当前的授予;提供者的替换或映射为它服务，§27）。 `grantedAt`在
  `contracts/contract.ts`，每个版本和授权一组，保持弱；在这个主机和一个链接上也是一样的，
  提供者发送它（`bound.granted`）并通过它解码持有的调用，调用自己的授予检查读取它。
  较旧的使用者的成员可用性是按名称设置的。 在类型中，给定的成员是可选的
  (`if (ref.add) await ref.add(args, ctx)`)。 UI通过其绑定读取持有的引用(`useLive`,
  `TuiScope.live`，§23），它遵循引用的状态及其`granted`。
-**引用是唯一的间接**（所有者，2026-10-29；取代6a的每个对象的成员源和7b的
  hand-over）：消费者的watch和派生物通过引用的成员`ref.member` attach，它通过
  直接订阅到对象自己的文档或派生（没有额外的跳跃，没有复制：提交的值
  和ops通过引用）。 当引用指向的内容发生变化时（工厂重新运行后的新对象实例:
  reload,retry,restart;a new object after its type was removed and served again;another grant),the reference
  将其订阅移动到新的订阅，并发送一个帧，一个与最后一个值的差异（消费者的派生重新计算,
  失败的一个治愈;新绑定缺少的成员失败：未授予时`forbidden`，否则`invalid/member`）。 虽然它毫无意义，但它的成员
  保留它们的最后一个值（指针，没有副本）：加载时（重新启动的后继者还没有存活，重试）它的watch
  get no call(`ref.state` says `loading`);while failed(a live failure,its version refused,its type
  删除，一个失败的依赖）他们得到一个`failed`调用与原因的错误，并保持打开（决定"失败是
  watch calls");从未有值的引用在加载时读取`not_ready`及其失败时的错误，以及其
  watch等待它的第一个值。 新绑定缺少的成员不是失败的引用：它失败（`forbidden` for a
  给定一个;读取抛出它，watch得到一个`failed`调用），直到后来的绑定将它带回来。 键控watch及别针
  以相同的方式重新固定每个新实例（一个键保持它的最后一个值，直到新实例加载它）；
  依赖的工厂引脚在依赖的生效之前仍然被加载. 水合后，引用具有最后的值
  对于其具有约束力的每个成员国，读或不读（一个被跟随的成员国；一个被保留的成员国宣布，为其
  life）：当它分离时，它会将它们从传出实例的版本中获取（通过该实例的映射
  一个较旧的版本），不保留它的节点。 在`failed`调用之后，下一个好的值以`[["r", value]]`的形式到达
  不变时；当失败时打开的watch从最后一个值开始，并得到一次失败。 没有来源，映射,
  实例的文档句柄或引脚通过引用比它更长：分离的引用只保留最后一个
  值和它的失败；结束的一个删除它的绑定并保留这样的普通值（下面是"一个引用
  停止一只有钥匙的watch会掉它的针。 A的主机键控成员
  参考（§5）采用同类地址，在读取和引脚之前检查并转换为规范密钥。 派生一个失败的引用成员，计算它的最后一个值（一个建立在它上面的贡献仍然存在）；只有
  会员自己的watch得到`failed`调用，`ref.state`显示失败（所有者，2026-10-29）。 一个重新暴露的构件是
  重新暴露对象的引用成员，遵循相同的方式。 在链接上有同样的规则：副本保持它的
  保留失败时可读的最后一个值。 没有比它的对象实例更长的时间，也没有传递任何东西
  物体。 加入共享远程对象的引用（如下所示）不会获取另一个引用的最后一个值："已看到"
  表示此引用在活动时收到的值。 加入一个不是活的对象（加载，失败），它有
  没有看到任何成员；加入一个活的，它没有看到成员失败或从绑定丢失。 直到一个
  值到达这样一个成员在连接后（读或不读，而它的watch存在或不存在），成员显示没有
  最后一个值（读取抛出它的错误，并且它上的监视等待该值，就像在新的失败快照上一样，第11节
  "一个没有任何东西可以开始观察的来源"；持有和消失都不保留）;
  从那时起，它自己的最后一个值规则适用于以后的失败，重新绑定和私人重试。
-**References across a reload**（slice7b§6）：引用永远不会因代码更改而结束。 它的对象重新启动：它
  在提供其版本的同时遵循旧实例，然后新实例（上图;对链接的保留获得新的`bound`，§22）。 它的版本不再被接受，或者它的一个成员拒绝了（`contract_mismatch`）：它离开对象并等待
  未绑定（`failed { waiting }`），其最后值;对象及其其他持有者保留。 它的类型被删除：它
  等待未绑定的`not_served`及其最后一个值;再次提供名称的发布将其绑定到下一个
  对象（一个新对象：它的内存文档从`initial()`重新开始，持久的文件再次加载）。 在搬迁
  引用在密封处取它们的最后一个值：在那一刻承认的提交被下一个存储和加载
  对象，但不是在它们等待时显示的最后一个值中（接受：推迟它将需要在
  等待路径，所有者，2026-10-29）（一个框架，watch和派生治疗，键控针重新针，停放的呼叫刷新或拒绝，存在列出它
  再次）。 提供程序接受的旧版本的引用通过对象实例读取其状态成员
  其版本的共享映射（以及每个键的键成员），其调用被映射转发及其结果
  返回，或运行提供程序用它运行的实例的成员替换已删除的方法(`checkArgs`
  on（§27：正如处理程序所做的那样，在旧实例的重新启动完成之前开始替换）。 一个参考
  知道它的版本从
  使用它创建的合同 token；由外部代码创建的 token 保持其调用者传递的 token（Chord重新加载没有调用者
  码）。
-**成员：**引用的每个州成员都是提供者成员的监视（链接上的副本）;
  通过引用拍摄的watch属于它，并在发布时结束。 方法是函数(`ref.add(args,
  ctx)`, `{ seq, writes }[]`). Event members are `EventMember<T>`的(决定"事件:消防和忘记成员"):
  `ref.paddle.on(listener, ctx)`一次安装订阅，绑定与否，并解析（它拒绝`released`为
  已释放引用的引用计数和已中止引用的上下文中止原因）；它将存在至 `stop()`，即上下文中止
  或引用的发布。 当引用绑定到具有该成员的实例时，它接收事件
  （授予它）并实时显示它：`loading`或失败时没有，没有绑定到没有它的实例时没有（没有失败调用:
  一个事件没有失败的值），并且当以后的绑定有它时再次发生。 引用移动到新实例时
  （上图）它的订阅随它移动，从该绑定的计数器值（第11节）：没有错过的内容被重播。
  事件不需要水合作用（仅限事件的合同绑定现场）。 事件成员不是`Watchable`：没有派生或
  `on`来源，无成员国。
-**在引用上跟随成员**(ERNDL-1242):引用的跟随成员的成员只有在
  一些东西通过该引用跟随它（一个watch，一个派生的人跟随，一个持有重新暴露它）;否则它
  读取抛出`not_ready`（它的开始是`none`），它不保留最后的值，也不保留失败的值（分离，拒绝和
  结束取随后成员的最后一个值；一个没有价值但什么也不保留）。 它不算数
  水合作用，除非持有声明它（`follow`，下面）：`host.get`在没有它的情况下解析。 `watch`在它跟随它和
  一旦它的值到达就解析（`openWhenValued`：在这个主机上运行它后面的读取，在一个
  链接），永远不要在两者之间放弃它；在该值被等待通过之前失败（成员重试或治愈）
  只有当引用结束或其上下文中止时，watch才会拒绝（ERNDL-1797，第11节"A"
  源，没有什么可以开始一个watch在"）。 通过它获得或失去它的价值。
  追随者单独标记它的派生物（在他们自己的一批中）。 在这个主机上，参考的下面是
  提供者成员的跟随（派生的源，读者恢复），它的对象计数它（第11节，"对象级别
  需求"）。 在一个链接上，消费者的`RemoteObject`计数，每个跟随的成员，跟随它的引用；集合
  （索引到版本的排序状态成员）由每个`hold`（`follows`，带有集合的编号）和,
  更改后，通过`follow`消息，当微掩码与上次发送的集合不同时（取消关注和
  按照一个回合发送什么）;每个发送的集合都有下一个数字（围栏，第22节）。 版本的参考
  它有成员平原，而它的对象的版本有它遵循（§27）是版本的承诺：它的对象
  跟随成员为参考的寿命，并且参考被水合（`live`，`get`）一旦成员具有其
  第一个结果。 部分22具有所述导线。
-**A hold's follow set**(ERDL-1476):`host.hold(Type, params, context, { follow })`和`host.get`(`HoldOptions<C>`)
  命名后面的成员（`listOf`，`whileFollowed`）持有人读取，`FollowedName<C>`或`"all"`。 问题:
  `watch`在一个尚未生效的引用上，在它跟随之前等待它的第一个值，所以一个包含笔记本的页面
  看着它的列表发送了`hold`，等待`bound`，然后发送了`follow`并再次等待;并采取了租赁权
  在hold仍然将其`follow`作为自己的帧发送后，有序链接可能会在提供者之后交付
  回答了等待，所以参考没有名单就上线了。 声明的成员将通过
  从它被放置之前的生命周期参考，作为租约（下文）将遵循它们：`hold`命名它们
  （`hold.follows`）及其对象将它们作为任何跟随的成员计数（第11节）。 **当持有人绑定对象的
  对象自己的版本和指纹的实时实例**（常见情况：没有重新启动耗尽，没有旧版本
  通过一个映射阅读），它的第一个答案等待他们：引用水合（`ref.state` live，getters，其
  受养人）只有在每个被宣布的成员有其第一个结果（一个值或一个失败；一个成员其授予缺乏
  计数），所以它的第一个活状态携带它们，并且在一个链接上，提供者的`bound`以同样的方式等待并携带
  他们。 **否则**（重新启动的旧实例耗尽，回滚，旧版本通过映射读取）它绑定
  因为没有跟随集：成员跟随它绑定的实例，并由他们自己的开始。 在对象自己
  主机引用然后立即生效，其声明的成员读取`not_ready`直到它们开始。 通过链接他们
  以后来一个往返（在`bound`之后的一个新的开始），并且有一个跟随集的参考仍然永远不会存在
  没有其声明的成员：一个消费者的参考，其`bound`缺乏一个声明的成员，它被授予（和一个
  加入绑定的共享持有，它将其集发送为`follow`）显示`loading`，直到该成员的副本具有
  第一个结果，其他参考继续存在。 ERNDL-1490接受普通案件以外的持有人. 等待
  观察成员作为一个依赖者，并在他们的第一个结果结束，或者当他们的实例分离（一个点）时结束
  退出实例的每条路径都要经过：重新启动、失败的继任者、活动失败、拒绝或重新接纳,
  对象的结束；持有者再次询问当它被密封或切割时所显示的内容）：没有任何东西可以订阅或计算
  对于它;一旦水合，状态读取再次检查没有成员，直到另一个实例或绑定（重新启动，重新绑定;
  另一个持有者在同一个上的第一个结果不会改变任何东西）。 声明成员的源在以下情况下保留其最后一个值
  参考脱离。 一个没有跟随合同成员的名称立即抛出`invalid/member`，持有
  虚无。 没有任何东西派生一个集合：持有者声明它读取的内容。
-**后续添加**(ERNDL-1476):`followMembers(ref, members | "all")`采用租约以下更多后续
  按名称持有的引用的成员，直到返回的调用（一次）或引用的释放，一次，也在之前
  它的绑定（它的名字然后加入持有）。 添加到实时引用的成员通过自己的新开始到达;
  参考同时保持有效. 租约很弱地到达它的来源：在发布后保留，它什么也不保留
  活着，它的召唤什么也改变不了。 这些名称是无类型的（不能从`Reference<C>`推断出`C`）:
  `FollowedName<C>`在已知合约的地方键入它们，并且抛出一个没有跟随成员的名称
  `invalid/member`;一个结束的引用抛出它的结束（它不再跟随任何东西）。 一个页面的持有对象需要一个
  稍后持有者添加到使用较小集合持有的引用的名称。
-**以下是哪些成员**(ERNDL-1744):`followedNames(contract)`回答以下国家的成员
  合同的当前版本（`listOf`，`whileFollowed`），因为`memberNames`回答其成员：对于命名的代码
  它读取的成员和跟随其中的成员（一个页面的持有，其`read`也命名普通成员）。
-**一个主机的远程引用共享一个保留**（决定"引用共享一个线持有"，所有者，2026-11-09和
  （2026-11-12）：对此主机持有的相同类型、版本、指纹的远程对象的合格引用,
  params，地址（其放置计算的地址）和调用者（其主体的JSON作为导线携带它，以及它的
  化身）连接持有的远程对象，没有消息：如果它是活的（来自它的值）
  副本），否则加载或失败。 每个都有自己的发布、状态、watch、订阅、停靠呼叫
  并调用；保留以最后一个引用结束（没有停留，D8：在它重新持有后的引用，也在同一个引用中
  转）。 释放其中一个会取消它自己的调用：它的排队的未发送，它的发送的被中止
  （最新的第一个，所以一个中继下降一个稍后的呼叫仍然等待上游之前，一个较早的中止释放一个插槽为它）；
  提供者看到`aborted`，调用者`released`。 `self.get`引用（它们的持有携带依赖链，Q5）
  和中继持有（R1）保持分开；一个暂停的路由地址的引用自行持有；一个发现
  密钥的对象在链接上失败了`waiting`（在那里被拒绝：一个新的持有是一个新的请求，和一个中继失败的路由
  一个损坏的远程对象永远离开索引（也在它恢复之后）；
  在`too_large/part`（下图）之后的私有重试永远不会被索引。 在一个提交中，几个提交的观察回调
  共享副本的引用按订阅顺序运行，而不是按保留顺序运行。 没有保留在最后一个引用中存活. **
  共享对象保留数据的键名，而不是消费者的合同**（决定"共享远程对象不保留
  consumer's contract"）：其类型的名称和合同的当前版本作为数据（成员，授予，指纹）;
  它的引用可能持有一个合同的不同副本（每个插件生成捆绑自己的，其`hostAddress`
  是该代的代码），并且共享对象保留的副本将在重新加载后使其生成保持活力。
  只要船舱还活着。 一个私人重试的地方与重试参考自己的合同（如下）。
-**`ref.state`**是标记值的`NativeWatchable`（切片3b）;watch获取每个新状态:

  ```ts
  | { kind: "loading" } | { kind: "live" }
  | { kind: "failed"; cause: FailureCause; retryAt: number | undefined }   // retryAt: a transient cause's backoff;
                                                                         //   undefined for broken and waiting
  | { kind: "ended"; error: ChordError }                                   // released by its holder, or its object ended
  ```

| 情况 | 电话 | 价值 |
| --- | --- | --- |
| 链接下降 | 停车直到重新连接 | 可读(`loading`) |
| 对象加载或重新启动 | 停到活 | 可读(`loading`) |
| 未绑定（未服务，另一个版本）或停放在失败的依赖项上 | 用原因立即拒绝 | `failed { waiting }`(切片7a) |
| 对象`failed` | 用原因立即拒绝 | `failed`与原因和`retryAt` |
| 拒绝(第14片) | 立即拒绝`forbidden`（`forbidden/revoked`对于那些在飞行中，除了一个承诺，§6） | 最后一个状态：值和最后一个授予（一个`failed`调用手表），直到下一个允许再次绑定 |
| ended（释放，其对象结束，撤销，`gone`，其主机关闭） | 用结束的错误立即拒绝 | 最后一个状态，永远（下） |

-**消失的引用保持其最后的状态**（ERNDL-1536;decisions.md，"一个消失的参考保持它的
  最后一个状态"）。 问题：一个被删除、取消链接或不再共享的东西，一个发布，一个主机关闭，每个都进行了每次同步
  读一个引用抛出，所以一个消失的东西失败了整个渲染或代理的回合。 规则，否认和
  每个结束都一样：**同步读取保持最后一个状态，异步工作拒绝，事件停止，`ref.state`说为什么**，以及
  持有人的代码决定何时放手。 `ref.member.value`，`ref.granted`，给定成员getter（由最后一次授予）和
  `at(key).value`回答当引用被拒绝或结束时read给出了什么：其绑定的每个成员国，read
  之前或没有，因为它的绑定当时有它（指针，没有副本;已经计算的派生不会再次计算）。 A
  从未有过值的成员（引用从未存在过；跟随的成员没有跟随任何东西）抛出结束的
  错误，一个成员自己失败了（没有授予，它的派生抛出）它自己的错误，也是当它看到的最后一个授予时
  live缺少它（在授予之前采取的句柄和在其上派生的句柄，读起来一样;早期授予的任何价值都不是
  递出来;一个参考从来没有生活没有授予缺乏它）。 在一个结束参考`watch`，`on`，`followMembers`,
  调用，键控`get`/`watch`和成员的源（派生，例程或重新暴露之后的内容）获取，而不是读取:
  他们拒绝或抛出结束的错误（在被拒绝的错误上，手表在最后一个值打开并得到一次拒绝,
  呼叫拒绝`forbidden`)。 一个结束的引用保留这些值和它的授予，而不是它的目标（没有）
  source,instance,replica,contract or batch）：它的绑定在结束时，在它放手之前，将它们带一次，并且它的
  源保持这些相同的值的派生仍然在读取它们，永远不会再读取（一个版本在它之前获取它们）。
  对象可以以它结束；链接上的对象在删除副本（它们读取的副本）之前结束其引用
  通过它所显示的，因为它的主机上的引用读取它的密封实例；持有的键在它们之前以它们结尾。
  `at(key)`引脚去）。 内存：只要保留引用对象，每个成员（和每个固定键）就有一个映射条目。
  一个活动对象在一个依赖项上的派生，该依赖项结束了依赖项的最后一个值的计算，如在一个链接上，以及
  对象保持活动状态（r18后的活动）；通过这样的重新曝光的手表以依赖性（和以前一样）结束，一个新的
  一个在最后一个值打开，从不移动。 结束的引用的入场失败关闭：结束标志着什么
  读取它，并且依赖性检查发现它结束。

- 一个失败的参考保持活着：当保持，Chord重试一次`transient`失败每退避和唤醒
  `waiting`一个在它等待的事件;`ref.retry()`尝试一次（重试按钮;在链接上的`retry
  { hold, hops }`消息，该消息还会重新运行拒绝的hold's start：主机地址，绑定；设计审计2026-10-27;
  在停放的对象上，它传递给失败的依赖项，§6）;成功是`loading`，然后是`live`。 一个重试
  共享持有提供程序拒绝为每个共享它的引用重新启动它;在`too_large/part`之后重试
  引用单独移动到一个新的私有远程对象，由它自己的契约重新放置（它自己的`hostAddress`：它的
  路径和地址它的持有名称从一个放置；一个抛出失败的只有它，损坏；一个引用
  释放，而它的位置运行不持有任何东西），保持自己的手表，订阅，调用和最后的值（
  其他人留失败，直到他们重试）。 供应商
  告诉一个挂起的持有的消费者每个失败（`failed`，其退避窗口的其余部分为一个短暂的）,
  对象停放在失败的依赖项上的每个新原因，以及下一次尝试（`loading`）。
-**Parked calls**（slice3b）：在引用加载时进行的调用按顺序排队，每个调用最多等待
  reference的`readyTimeout`从制作的那一刻起（从未更新），然后失败`unavailable/park_timeout`;他们
  按顺序发送，当它上线（一个新的呼叫永远不会超过他们），并拒绝与原因，当它失败。
  否则，呼叫仅通过其呼叫者的信号结束;没有每个呼叫截止日期。
- 当链接下降时已经发送的调用失败`unavailable`并且没有重新发送;在结束的实例上运行的调用
  失败，不怨恨。 **释放引用拒绝通过它发出的调用**(`released`)，本地和以上
  链接（切片3a）；释放共享持有的多个引用中的一个会中止其发送的调用（`abort`，提供程序）
  看到`aborted`）并删除其排队的，最后一个版本像以前一样发送`release`。 接收`gone(h)`的消费者
  拒绝自身对`h`(Q1)的挂起调用。
- 引用生存链接下降：主机的远程引用的一个所有者在其每个新链接上再次持有它们。
  路径;重新持有可能会绑定另一个授予（切片3b）。
-**消费者**处理失败的呼叫，因为他们处理断开连接（显示错误，用户重试）;聊天自己的提交
  `requestId`仍然是一个应用程序的关注点。

-**可选依赖项**是依赖项拥有的注册表，而不是可选引用：端口贡献其
  转发到`radius.forwards`；没有端口，表为空，半径工作。

-**权威**是在工厂之前由类型的承认决定的，它依赖于数据（§6，第14条），
  主体单独决定的工厂，在一个依赖于调用参数的方法中，由
  路线的`authorize`和到达主机之前的入场（§3）。 承载权限的地址的对象
  （`LoginFlow { id }`）可能存在;调用者可以看到和做什么由其视图决定。

---

## 8. `ctx`

每个处理程序都会得到一个`ctx`（一个`Context`）：`telemetry`（当前跨度，第29节），`abortSignal`（调用者
取消或对象结束;没有每个呼叫截止日期），`principal`（呼叫者作为其链接加盖它;在一个
本地对象的处理程序主机的主体，客户端上没有），`incarnation`（调用主机的，第4节）,
`admittedOrigin`（网络来源，入口点从第4节承认呼叫的链接；否则无），以及
`get(Type, params, { readyTimeout? })`（调用者看到的引用，在处理程序解决时释放；a
`get`之后抛出`released`），并且`trace(name, attributes, fn)`：`fn`在`ctx.telemetry`的子span中带有一个
子`ctx`（相同的主体，化身，承认的起源，信号和`get`，它引用处理程序的），所以里面的调用是
在它下面的parented;抛出标记span失败（`trace_failed`）并重新抛出;没有记录的适配器,
`fn`获取`ctx`本身（切片9;圆形-3切割C11保留，正如本节已经说明的那样）;在作业的`run`中也是`jobId`
和`state`(切片5)。 将`ctx`传递给您等待的一切
上。 对象外部的代码从`host.root`（切片8）获得`ctx`。 Durable的`Context`是同一个模块
(`../context`);桥接是显式的。 没有代码版本，没有请求id。 方法的`ctx`也是其**调用的节点
链**（方法运行的尝试，然后调用它的链）：在重新加载过程中，它告诉旧的工作
从new（第21节），所以在方法内部打开的根取方法的`ctx`（`withoutAbortSignal(ctx)`），从不
新的背景。 `ctx.get`创建的对象仅在其第一次激活时保留该链，然后仅保留`ctx`的
遥测（第6节，"一个对象保留其创建者的内容"）：它自己的后期工作（例程，如下，它的本土派'
呼叫）是它自己的，而不是呼叫者的。

**等待您在根或处理程序中启动的内容**（决定"等待的错误立即报告"（e），所有者,
2026-11-03;p2端口的footgun10）。 从上下文开始的内容以它结束：当`fn`时，根的作用域密封
settles，处理程序的上下文在其调用者取消或其对象结束时中止，尝试在其密封。 一份文件
由于其上下文而未提交的更改或事务（`handle.change`、`retire`、`self.tx`、`job.start`）
首先结束（它等待对象的行，或者在提交之前返回`fn`）拒绝该上下文的中止
原因，并且也通过`onError`报告为`transaction_cancelled { object, error }`(`error` the abort
原因，命名结束的范围）：一个空的`catch`无法隐藏从未发生过的更改。 未报告：一个它的
自己的对象的结束被取消(ERNDL-1190;决定(e)由所有者更改,2026-11-27)。 检查比较
起源，而不是原因：Chord的链接信号（一个呼叫的上下文，链接到它的呼叫者和它的尝试）记住
哪个来源首先中止它们（`context/abort-origin.ts`），尝试的seal token 会记住它中止的信号
要结束自己的工作（尝试的任何结束，重新加载停止其例程，作业运行其密封切断），以及
失败必须是取消（拒绝或削减印章，或中止的原因本身；
交易自己的仍然报告）。 结束的对象在结束引用之前中止其尝试的上下文，因此
调用的上下文首先找到尝试的结束。 这种损失是对象的结束，作为一个崩溃，它的继任者开始
从提交的内容中；一个确定的根，一个调用者的取消和一个调用者对象的结束（在被调用者上）仍然报告。
`host.root(async (ctx) => { void handle.change(fn, ctx).catch(() => {}); }, context)`丢失更改并报告;
`fn`里面的`await handle.change(fn, ctx)`提交它。 只有取消的路径支付（支票在
事务失败）；Chord自己的事务在永不中止的上下文下运行。

**上下文是必需的**（所有者，2026-10-22）：每个接受上下文的函数都需要它，作为后面的参数
必需的（上下文最后）；仅在错误报告路径上可选。 一个不能取一个的getter（一个懒惰的派生
读）使用其所有者的。

**Call-scoped natives**（一个和一个call一样长的native：一个目录的临时SSH会话
listing,a file handle for a download)用`try/finally`在方法内部打开和关闭；没有
`ctx.open`:

```ts
list: async ({ path }, ctx) => {
  const session = await ssh.open(config, ctx.abortSignal);
  try { return await session.readDir(path, ctx.abortSignal); }
  finally { session.close(); }
},
```

---

## 9. 文件

### 定义和句柄

```ts
const Settings = defineDocument("settings", {
  schema: SettingsSchema,
  version: 1,
  initial: () => ({ theme: "dark" }),
  persist: true,                                   // default: in memory
  checkpointWhen: () => true,                      // required for persisted documents; small: a base per write
});
const Draft = defineDocument("draft", {
  schema: DraftSchema,
  version: 2,
  migrate: (old, from) => ({ body: old.text }),    // pure
  initial: () => ({ body: "" }),
  keyed: true,                                     // many per object
  persist: true,
  checkpointWhen: (value, ops, info) => info.deltasSinceBase > 50,
});

host.serve(DraftStore, (_, self) => {               // local, empty params: may persist (P3)
  const settings = self.document(Settings);          // THE settings document
  const drafts = self.document(Draft);               // all Draft documents of this object
  return {
    settings,                                      // a singleton handle is an exposable Watchable
    get: ({ conversation }, ctx) => drafts.get(conversation, ctx),
    save: ({ conversation, body }, ctx) =>
      self.tx(async (tx) => {
        const d = await tx.draft(drafts, conversation);
        d.body = body;
        return d.body.length;
      }, ctx),
    drop: ({ conversation }, ctx) => self.tx(async (tx) => tx.retire(drafts, conversation), ctx),
  };
});
```

-**所有权：**一个文档只属于一个对象标识，它的行也是如此（所有者，2026-10-26：跨越
  对象的尝试、重试、失败和本机重新启动；尝试只保留其本机、例程、派生和
  密封 token）（重启时持久的；内存中的
  对象的生命，跨重新加载和本机重新启动）。 方面没有文件（所有者，2026-10-26：C16）。
  其他人只能通过暴露的成员看到它。 对其他对象的引用存储为数据（地址）。
-**Singleton**(no `keyed`)：激活时加载，对象存活时保存在内存中；`handle.value`为
  同步；所述句柄为可公开的`Watchable`。
-**Keyed：**由对象本地的短键寻址，按需加载;`await handle.get(key, ctx)`读取（创建
  nothing）;`for await (const key of handle.keys(ctx))` pages键（两者都采用上下文，所有者，2026-10-26）（按所有者和定义索引，也在内存中）。 非也。
  实时密钥列表:密钥文件是按密钥读取的. 实时显示的集合是一个具有命名查询的表，读作
  一个列表（第11节;切片14）;一个小的可能仍然是一个单例（一个持有列表或映射的对象）。 方法
  返回页面停留在作业和脚本上；屏幕不会将它们链接起来。
-**主机键控文档**（决定"文档和表行可以属于主机"，2026-11-09；规范
  `host-keyed/spec.md`):`keyed: Session` keys documents by address of a host kind:`KeyedHandle<T, Address<K>>`,
  `tx.draft(meta, Session({ id }))`;`keys()`产生地址。 只有类型的地址被采取（一个字符串，
  空一个包括，是`invalid/args`）。 **规范密钥**是`str()`文本规则下的地址密钥（a
  lone surrogate replaced，nul refused）;对于一个插件手中的地址（一个密钥，一个单元格，一个成员密钥），它被计算出来
  从params，从来没有从它的`.key`，而主机数据调用采取`address.key`。 这是文件的
  密钥、记录的`host`、`host(...)`单元和主机数据选择。 **鉴别器：**一个持久的主机键控文档的记录有`host = key`，每个其他记录
  `host` NULL;记录不适合定义键的查找或加载失败对象`broken`（无隐式
  转换；转换是显式的存储迁移）。 别针（`at(address)`），手表和退休工作由
  规范键作为字符串键;访问时的迁移是不变的. **存储维护**（主机数据导入或
  删除，§10）是对象的文档在其事务之外的一个变化：它保存对象的行,
  读取对象在其提交步骤中持有的地址，并在一个批处理中采用它（§10）。
-**值按照约定不可变**（Chord Delta的规则，如Durable）：`handle.value`和已发布的值
  是共享的，从不被读者变异，也从不复制或冻结；草稿只属于它的交易。

### 写入和交易

-**只有`tx.draft`**（作为Durable的`tx.doc`）：`await tx.draft(handle, key?)`内`self.tx(fn, ctx)`
  返回当前文档的草稿，如果不存在，则返回`initial()`的草稿。 阅读正在起草（德尔塔的
  复盖：没有副本）。 未更改的草稿（空操作）不提交任何内容，因此不存在的文档永远不会被存储
  讀！. `tx.retire(handle, key?)`删除文档。 `keyed`使密钥在类型级别是强制性的。 没有
  用于文档的`tx.get`（表格有一个，第10节）。
- Drafts record ops(assignment,`push`,`Object.assign`);同一份文件在一个内返回相同的草稿
  交易。 **草稿在事务结算时被撤销（R12，如Durable）：**事务写入和
  返回大多数普通值（id，计数），从不从草稿中获取任何内容。 要返回数据，请在
  从文档（`handle.value`，`handle.get`）提交，然后保存已提交的修订；稍后的提交
  可能会在两者之间滑倒，读者会得到更新的值。
-**事务内部没有存在检查（R13，如Durable）：**缺席文档的`tx.retire`是no-op（它
  从不创建）;`tx.draft(handle, key)`在草稿更改时创建丢失的文档;
  键控文档是否存在是在事务外部读取的（`handle.get(key, ctx)`给出`undefined`表示缺席
  一个）。 **单例总是有一个值（Q11）：**`handle.value`是写入的值或`initial()`，从不
  `undefined`，所以一个暴露的单例类型为`T`;单例存在没有API（不像Durable的`snapshot()`）。

  模式:

  ```ts
  // Return data: write in the transaction, read after the commit.
  await self.tx(async (tx) => { (await tx.draft(notes)).items.push(note); }, ctx);
  return notes.value.items;                       // the committed revision (or a newer one)

  // Remove if present: retire is a no-op for an absent document.
  await self.tx((tx) => tx.retire(drafts, conversation), ctx);

  // Create if missing: the draft creates it (only if it changes).
  await self.tx(async (tx) => {
    (await tx.draft(drafts, conversation)).text = text;
  }, ctx);

  // Branch on existence (keyed documents): read first, outside the transaction.
  if ((await drafts.get(conversation, ctx)) === undefined) { … }
  ```
- 文档根是`JsonObject`（如Durable;列表存在于字段中）;文档仅保存JSON（字节是一个值
  和导线类型）。 一个还不存在的单例通过其句柄读取`initial()`;然后将其重置为
  `initial()`。 句柄只能在它们自己的对象的事务中使用。
-**提交序列**（Durable's）：等待对象的行（每个对象，从不跨对象；在a之外读取
  事务不要独占它）;运行回调;在存储写入丢弃之前发生错误或中止
  一切;准备每个草稿（增量复制并仅检查放置的值）;在一个中编写持久化文档
  存储批处理通过存储的提交步骤，`await store.commit(writes, adopt, ctx)`没有调用者的中止
  当`checkpointWhen`这样说时，信号（deltas，或一个基地）；该行一直保持到步骤返回，就像Durable的
  `#runCommit`，owner，2026-10-26）;通过指针交换和标记步骤中的依赖项，持久化和内存中
  在一个`host.batch.commit`（错误为Durable的Storage，所有者，2026-10-27：
  在`COMMIT`回滚并拒绝只提交之前失败，没有采用，商店继续;插件错误是
  在写入暂存时被拒绝；一个受密封保护的提交在 `BEGIN` 之前被拒绝 `released`）；然后，所有者的同步刷新重新计算脏派生，发送一条消息
  每个链接和队列观察回调（W1）;如果触及，草稿则抛出。 只在内存中提交不接受存储seq，也从不接受
  入提交队列(W12)。 非也。
  重新验证整个文件，没有副本，没有冻结。
-**在提交之前没有任何东西离开事务（S2）：**只有在提交之后，id和数据才能到达其他所有者;
  引用已提交的内容（对在其间停止的每个副本上挂起的稍后提交的引用）。
-**Durable的规则：**内部回调只有`await tx.*`：没有其他对象，模型，进程或网络，没有第二个
  `self.tx`，没有读过`tx`（否则是挂起，而不是错误）。 先取;决定并写在里面。
-**发出没有事务工作**（决定"事件：消防和忘记成员"）：`source.emit`既不等待
  对象的行也没有加入提交；`self.tx`回调中的发出在上面的规则之外（即使
  事务失败），未选中。 图案：`await self.tx(...); source.emit(...)`。
- 一个事务只复盖它自己的对象的文档和表：一行，没有跨所有者的事务（facet）
  文档被删除，所有者，2026-10-26；共享插件状态是一个`local`存储对象，通过方法到达）。
-**Shorthands:**`handle.change(fn, ctx)`(keyed:`handle.change(key, fn, ctx)`)(一个文档，在同步`fn`之前加载),
  `handle.retire(ctx)`（键控：`handle.retire(key, ctx)`）;原子上的几个步骤：`self.tx`。

### 版本

- 一个形状或意义的变化提出`version`与纯`migrate(old, from)`。 文档在访问时迁移
  新定义（也在内存中）;迁移的基础在下一次提交时保持不变。
-**模式指纹而不是值验证：**`defineDocument`计算其结构模式的指纹
  一次（描述和标题被忽略）并将其保留在 token 上;每个文档记录都存储它的指纹
  用（创建时，用`migrate`后的新基地）编写。 在访问Chord比较 token 的指纹
  随着记录的：具有不同指纹的相同版本失败对象`broken`（"模式更改而没有
  个版本凹凸"）。 总是开着，O(1)。 每个结构模式的变化都需要一个版本凸点（一个附加的变化得到一个
  琐`migrate`)。 在生产环境中，值不会与模式相对走，但有两个例外（R8）:
  - `migrate`的结果在生成时（每个版本的每个文档）会根据新模式验证一次
    更改，离开提交路径）;失败拒绝访问，保留旧数据并使对象失败（切片6）;
  - `initial()`每个定义检查一次，在其第一个值（D3，所有者，2026-10-24：`initial()`不接受输入,
    所以一个错误的形状在第一次调用时是错误的;检查每个调用将花费一个验证每个创建的文档
    并抓住没有更多）。 失败的单例`initial()`失败其对象的激活（`broken`）;失败
    keyed one只会失败起草缺席文档的事务，命名定义（切片1）。
-**相同的指纹应用程序自己的形状：**`schemaFingerprint(schema, name)`是任何指纹
  模式（它的正常形式：注释被遗漏，键被排序；一个错误命名`name`的模式外部
  词汇）。 一个存储它在文档外部声明的形状值的应用程序（p4的每种行摘要）保留
  形状的版本和指纹，并在下次声明时比较它们，就像文档一样：相同的形状
  通过重新加载的代码重新构建具有相同的指纹，在相同的版本中更改了另一个指纹。
- 定义比文档在访问时抛出的旧代码。 没有`migrate`访问被拒绝和
  保存的数据。 无法检测到没有凹凸的变化的含义。
- 单例文档在激活期间和重新加载后迁移（水合算作访问）。 水化或
  迁移失败保留存储的数据，并使整个拥有对象失败，而不仅仅是暴露的成员。 键控
  文档在下次访问时迁移；迁移失败也会使其所有者失败。 已迁移的基被写入
  返回到更改文档的下一个提交（所有者，2026-10-27）；直到负载再次迁移（每个提交一次）
  对象，因为文档停留在对象上）。

### 一生，坚持

-**无标签（所有者，2026-10-21）：**删除会话将删除其存储和目录。 服务器上的实例数据
  这是指一个会话，必须与它旅行（出口，进口，删除）是主机键控（决定"文件和
  表行可以属于主机"，2026-11-09）：由`Session`键控的文档或具有`host(Session)`列的行;
  商店按地址找到它们（§10）。 仅引用会话的数据由其所有者清理
  （`deleteWhere`，从目录中调和）。
-**内存中的文档是实例状态（P2，所有者，2026-10-21）：**附加到活动对象，没有存储，没有
  地址，没有seq，从不在发件箱中;他们的提交是准备和采用（在商店的提交步骤中，当
  事务也写入持久化数据）。
-**生存期：**内存中的文档以它们的对象结束（最后一个引用被释放，linger过期，一个参数更改
  reload）和生存重新加载和活动对象的本机重新启动;创建许多键控内存文档的长寿命对象退休
  他们自己。 持久性文件保留到退休。
-**仅在具有空参数的`local`对象中持久化数据（p3，所有者，2026-10-21）：**持久化文档和表
  住在`local`对象与空参数（每个主机和类型一个）;他们的地址是（对象类型，名称，键），从来没有一个
  主机实例，如会话id（W7;自slice6b R2以来没有主机类型：商店属于一个主机）,
  所以一个参数变化永远不会丢失数据。 每个实体的数据是有键的文档或表行，有一个应用程序选择
  key;具有params的对象只保留内存状态，并通过key读取持久化数据。 重命名持久存储的类型或
  定义或更改键的形成方式是存储中的明确一次性迁移。
  为什么不在其他地方：一个`remote`对象的标识包含主键（来源，授予修订），所以它的
  持久化文档将分散在访问路径中，并在重新连接后成为孤立文档；共享存储密钥
  （`storeKey`）将在一个文档上放置两个带有两行的对象，因此它不存在;params将孤立数据
  换个参数。 在类型级别强制执行（`self.document(…, persist)`和`self.table`仅在工厂
  具有空参数的`local`类型）和运行时的声明错误（"坚持需要一个稳定的标识：把
  文档到本地共享存储"）。
-**Durable插件状态：**任何必须在主机拆解（崩溃，重新启动，执行驱逐）中幸存下来的东西都是持久的
  文档；其他一切都是在激活时重建的（内存中的文档、本地文件、派生文件、例程、存在）,
  客户端重新持有的引用;作业运行结束`lost`，除非它们的记录持续存在）。

### 跨业主规则

-**没有插件读取或写入另一个插件的文档**（Chord或Durable）。 数据只通过插件
  态和方法。 数据核心以核心拥有的格式执行生命，并在数据被传递给核心时通过其API
  创建（`createConversation`与`init`），从未直接写入core的文档。
-**列集（第14条）：**插件的合同可以声明它的一个表的列集（第10条）;
  另一个插件的条件或连接只能在查询中读取这些列。 没有人通过一个写。
-**跨所有者的固定条件**由依赖数据的所有者强制执行，该数据与其他数据进行协调
  所有者的状态与幂等例程。 没有跨所有者事务，没有"通知其他所有者"调用，可以
  迷失:

  ```ts
  // ports' ForwardStore: "a forward of an archived session is closed"
  const catalog = self.get(Catalog, {});
  self.on(catalog.sessions, async ({ value: sessions }, ctx) => {
    for (const f of forwards.value.list) if (sessions[f.session]?.archived) await close(f.id, ctx);   // idempotent
  });
  ```

  崩溃后，例程以当前值再次运行；会话不知道端口存在。

---

## 10. 储存及储存

>**Superseded(owner,2026-10-21):**持久化数据存储在每个会话的一个事务存储中，设计于
>`packages/chord/docs/store/book.md`并在日志中决定（"商店"，S1-S17，W1-W14，P2-P4，"平列",
>"查询运行器"，"索引定义被记录"，"Blob和派生数据"）。 简而言之：后端SQLite(Node,Durable
>对象，浏览器中的sqlite-wasm;SQLite `:memory:`上的测试，没有手写内存后端，所有者，2026-10-27）;具有空params的对象拥有的真实表（P3），flat
>列（标量，每个`str()`以纯UTF-8`TEXT`的代码点顺序替换单独的代理并拒绝NUL（所有者，2026-10-26，取代W8），`json(...)`有自己的版本和访问迁移），一个小
>查询语言，编写`put`/`update`/`delete`/`updateWhere`/`deleteWhere`；一个Durable文档引擎
>(`StoreStorage`)和Chord;每个存储一个提交队列，写入，采用和标记（S1，W1），带有`Storage.commit(
> writes, adopt, context)`；同一事务中有序操作的发件箱（一开始没有压缩）;
>通过扫描行`v`进行急切迁移，仅针对急切步骤。 内存中的文档是没有存储的实例状态
>(P2)。 下面的文本描述了每个对象行，增量跟踪器和提交序列，它们保留;它的存储
>界面被商店取代。

-**什么停留从Durable的商店设计**（`durable/src/session/transaction.ts`，`session.ts`）：一个Delta跟踪器
  每个对象持有的文档，通过指针交换准备和采用，每个提交的操作，每个对象的行，迁移
  访问、`checkpointWhen`（持久化文档所需，R14）、退休和文档引擎的不变量（在更改之前创建，没有
  退休后更改，每个地址一个活化身，`deltasSinceBase`）。
-**持久化文档所在的位置：**存储的文档引擎（S13）的行，地址为`(namespace: "chord",
  owner: "<object type>", kind: <definition>, key)` (key `""`为单例),never a host instance(W7);ids from the store's
  计数器(S10)。 Chord没有自己的存储：没有`DocumentStorage`接口，没有Chord SQLite或内存文档
  存储和无Chord存储一致性套件（商店的一致性套件复盖引擎）；冻结的`next/`
  仓库没有移植。 存储通过基本代码传递给会话的主机（所有者，2026-10-26）:

  ```ts
  const store = await openStore(sqliteBackend(await openNodeSqliteDatabase(join(dir, "session.sqlite"))), ctx);
  const worker = createHost<P>({ address: Session({ id }), principal, store, onError });   // tests: SQLite :memory:
  …
  await worker.close(ctx);
  await store.close(ctx);                  // the app owns the store; in 6b the Durable Session shares it
  ```

  `openStore`运行商店自己的迁移，检查文件是UTF-8，并读取`lastSeq`、定义和
  id计数器一次；`sqliteBackend(db)`接受任何`SqliteDatabase`（节点，Durable对象，sqlite-wasm稍后）；
  后端接口是内部的；`importStore(backend, archive, ctx)`采用相同的后端。 没有`openNodeStore`。
-**激活时加载（所有者，2026-10-26）：**工厂后持续的单例加载，顺序,
  对象的所有单例具有普通读取（所有者，2026-10-27：对象保留其行，因此没有读取事务
  是需要的），每个对象一次，在其引用绑定之前：find，load（base plus
  deltas），指纹检查，`migrate`，其结果验证一次（R8）。 存储错误是`storage_failed`;a
  指纹不匹配、抛出`migrate`或无效迁移结果使对象`broken`失败。
-**每个提交的语句（所有者，2026-10-26）：**存储将`lastSeq`（上次提交的seq）保存在内存中（打开时读取,
  在每个提交（S9）中持久化，并将文档引擎的检查折叠到写入（唯一键，部分）中
  live地址上的唯一索引（`UPDATE … WHERE id = ? AND version = ?`）：一个增量提交大约是三个
  语句（修订版，记录的计数条件`UPDATE`，`lastSeq`），加上一个带有发件箱的`INSERT`。 Durable在商店中的id（slice6b D3）：每个商店一个id分配器
  对于每个id（Durable的`mintId`和Chord的文档id;它从2开始，在`Number.MAX_SAFE_INTEGER`饱和，每个
  commit持久化它，发件箱提交和存档携带它作为`nextId`）;`StoreStorage`的`record_ids`表只检查
  id的记录类型。 存储中的每个表和文档命名空间都声明一次（切片6b"所有者名称和
  声明"）：一个表，其SQL名称为`"<owner>:<table>"`，文档由`(owner, namespace)`；一个对象在其下声明
  类型，`owner`下的`StoreStorage.open(store, owner, ctx)`（两个名称下的一个商店上的两个Harness可以）。
-**事务中的表（所有者，2026-10-26）：**表首先处理键，键作为对象与键完全相同
  列，每个类型为其列（`KeyOf`：保留品牌，`host(...)`列的地址），因此交换或普通
  品牌键列所属的值是`tx.get`、`update`、`delete`、`table.get`和缓存中的类型错误
  查找（ERNDL-1537）；读取异步，写入同步和缓冲，就像草稿的操作（检查和暂存，没有I/O；写在
  commit step or dropped on failure);句柄上没有写短符:

  ```ts
  self.tx(async (tx) => {
    const old = await tx.get(edits, { id });                       // overlays own put/update/delete (W10 after bulk)
    const { items, next } = await tx.page(edits, q, 50, { after }); // committed rows, stable for the transaction
    tx.put(edits, row);
    tx.update(edits, { id }, { at: now });
    tx.delete(edits, { id });
    tx.updateWhere(edits, (e) => prefix(e.path, from), (e) => ({ path: replacePrefix(e.path, from, to) }));
    tx.deleteWhere(edits, (e) => lt(e.at, cutoff));
  }, ctx);
  await edits.get({ id }, ctx);                                    // outside: committed state, ctx last
  ```
-**在提交步骤中读取（所有者，2026-11-03；切片14；第11节）：**存储保留读取哪个
  表（`store.reads`：所有者的`self.query`窗口，用`self.liveQuery`读取的命名查询，计数）,
  不管是谁拥有他们。 写入表的事务在自己的表之后再进行一步写入。 提交内部
  步骤它从索引中读取这些表（当提交等待时打开读取
  队列由它刷新），为每个运行跳过测试，并在步骤的后端再次运行其他测试
  事务（每个`SELECT`，`chord.query.runs`）；它在发件箱中不写任何东西，也不记录任何东西；行
  与提交批次中的文件一起采用。 一个被拒绝的步骤什么都没有。
-**提交索引（slice15§3）：**提交跳过-测试只有其写入可以关注的读取，这是一个纯粹的加速。 每
  表存储文件一个读取，其条件用`eq`或`inArray`（顶级）修复自己的表的列
  `and` 项）在这些值之下（其桶；一个 `inArray` 每个值一次，最多 32 个组合，一列过去
  这被遗漏了），并在其最后一个结果的行的键下。 一个键控写的候选者是持有的读
  它的键（行在他们的结果中），写入后的行的桶匹配的读取（它可能是现在；
  行在步骤中由键读回，只有当存储桶修复键之外的列时）和未索引的读取（否
  相等，一个计数，它的表使用了两次，还没有结果）;批量写入是它的表的每次读取。 阅读的
  探测限制对其候选行进行计数。 一次写入一个会话的行，并对其他会话进行10,000次打开读取
  测试一个读数（`benchmarks.md`，"切片15"）。
-**跳过测试（slice14§3.3）：**跳过证明写入前行的结果不变（键和
  匹配的值上次运行的读取，超过其绑定的行包括在内）和它之后的行（
  **probe**：读取自己的语句，其条件和范围，仅限于写入行对的行,
  要求一行;`chord.query.probes`，每次读取和步骤最多八个：超过读取运行）。 安`update`
  该分配没有读取的列依赖于没有探针的跳过。 如果前面的值是未知的并且很重要（集合键之外的匹配列），则读取
  奔跑。 没有第二个评估器：数据库以真实条件决定。 商店的后端界面
  没有获得SQL特定的东西。 `deleteWhere`、读取所依赖的列的`updateWhere`和主机数据导入
  或删除运行表的每个读取。
-**一个绑定的限制是`LIMIT +?`(D83,ERNDL-1297):**一个语句，其限制是一个参数(一个读取的范围，一个页面,
  引擎和发件箱的页面）将其写为`BOUND_LIMIT`（`@earendil-works/chord/sqlite`）。 SQLite的规划器
  读取裸`LIMIT ?`的值，因此每个绑定都会过期准备好的语句，并且每次运行都会再次编译它（5到
  运行18µs，对于带有`exists`的第一页，大约15µs）；一元加每个文本保留一个准备好的语句，无论什么
  限制，而规划者计划没有限制的价值。 每个这样的声明Chord的和Durable的套件和
  长凳运行具有与其限制相同的计划作为文字（`benchmarks.md`，"绑定限制，编译一次"）。 A
  limit是其语句的常量（探针的`LIMIT 1`，窗口的键控查找的`PAIRED_ROWS`）是
  在其文本中字面。
-**按列表命名列表页的读取（ERNDL-1403）：**语句将`inArray`的值绑定为一个JSON数组,
  SQLite在每次运行时解析它并构建和排序它的`IN`列表，因此分页读取的每个页面都会绑定整个
  再次列出：p页上的n个键花费n×p（100页中3行的1,000个键：30页，30,000个值;4,000
  钥匙：480,000）。 因此，`rows()`（表句柄和`tx.rows`）读取`max(100, listed)`行的页面，`listed`
  作为其条件绑定在其列表中的值（每个`inArray`，也在`exists`内部）：列表最多绑定
  ⌈rows/n times次，至少一次，所以在整个读取中最多n+行值。 这限制了绑定的值，而不是
  语句的时间：价格是预取，一个页面读取最多`max(100, n) + 1`行（最多`max(100, n)`
  解码）在其第一行被产生之前，并且其中列出的列没有索引SQLite可能会对它们进行远扫描
  （128个列出的键，其匹配项位于许多不相关的行之前：第一页129访问16,512行，其中100行之一
  访问101;阅读的总工作没有更糟）。 想要较小页面的调用者读取`page(q, limit)`，它读取
  它选择的限制并绑定每个调用的列表（作为命名查询的`page`）：一个很小的限制分页的长列表
  每页支付n. 调用者将整个列表交给一个读取（其中的块将放弃查询的顺序）。
  如何编写每个页面的绑定，以便SQLite寻求它是下一个项目符号。
-**一个绑定的SQLite寻求（ERDL-1406）：**一个范围的边界（一个页面的光标，一个窗口的结束）是在
  订单的主要列，`(c1, c2) > (?, ?)`。 SQLite只在它是索引范围之后的行值
  索引的相等性，所以有三种情况逐行测试绑定，然后在每页、每行的键上重新读取
  在光标之前（100页中3000行的一个键：访问了46529行；一个窗口运行到第50行
  阅读全部3,000）。 语句是这样写的：在条件的范围内，一行访问，一行访问或
  一页再来两页。 位于条件自身范围之前的另一个`where`（切片6a的规则17）的绑定是
  SQLite的范围也是如此：它和该范围之间的行被测试一次，然后读取范围。
  1. **条件修复的列离开绑定。**条件将订单列固定为一个值（a
     顶级`eq`，或一个值的`inArray`）并且绑定在那里保存该值，该列被排除在
     行值：在结果的每一行都是相等的，所以其余的比较相同（`workspace = ? AND thing >
     ?`). A bound from another `where`在那里持有另一个值保持它，就像以前一样。 没有列的边界左
     不匹配任何行(`after`)或每行(`through`)。 只看前30个位置：超过它们一个边界
     保持每一列，精确的任何宽度的顺序。
  2. **边界位于条件之前。**SQLite将索引列的第一个可用范围项作为其
     范围，因此光标在该列上赢得条件自己的范围（世界还原：`archivedAt = ?`,
     `pathText`上的一个`prefix`，由`pathText`订购）。
  3. **在列出的密钥内继续的页面读取武器。**其中未固定为一个值的第一顺序列是
     通过一个列表（顶级`inArray`）修复，一个`select`，其边界在其内继续是一个arms语句
     在订单和限制下，`WITH l0(value) AS MATERIALIZED (SELECT value FROM json_each(?)), … SELECT * FROM
     (… UNION ALL …) ORDER BY … LIMIT +?`: the cursor's key past the cursor (`store.outbox.trim(throughSeq, ctx)`，只有当
     列表名称键），列出的键严格在边界之间（`c IN (SELECT value FROM l0 WHERE value > ?)`）,
     和结束的键到结束;每个手臂保持到另一个绑定，并携带没有其列表的条件
     任期。 条件的每个列表都绑定并解析一次语句，在具体化的cte中，arms读取一个
     每个呈现顺序的列表项，无论这些项持有什么数组（ERNDL-1403的计数持有：最多n+行值）。
     一个命名查询的计划只在它们呈现相同的地方共享它们的语句文本：条件的文本，
     边界的布局（一个计数没有），列出的铅，和武器的休息和列表。 SQLite将arms读取为
     limit需要行（在3,000的一个键旁边有3行的1,000个键，6,000行：183,059次访问之前,
     后的6,087)。
  探测和窗口的键控查找取1和2（它们按写入行的列搜索：没有武器）；计数有
  没有束缚。 列表的文本值在读取和写入条件下与存储的文本进行比较(`updateWhere`,
  `deleteWhere`）类似：一个单独的代理是JSON中的U+FFFD（`json_each`读取转义的代码单元）,
  就像在绑定的`eq`值和存储中一样，这样的值与U+FFFD存储的行匹配（之前，它匹配
  没有）。 插件的索引仍然决定其余部分：没有索引在每个页面上提供排序的顺序。
-**发件箱（所有者，2026-10-26）：**可选，`openStore(backend, ctx, { outbox: true })`（省略的选项保留
  持久设置;切换需要明确的`true`或`false`），在商店的
  元数据（打开它从当前`lastSeq`的存档开始同步）；商店后端的一个表,
  写在提交步骤的事务中（一个`INSERT`的原子）；暴露为`store.outbox.read(afterSeq, limit,
  ctx)` -> `query(Table).join(Set, (row) => ({ keyColumn: row.column, … }))` and `byPrefix(column, { eq?, where? })`,没有可插拔编码;由商店的版本控制
  架构迁移（其布局）和每个发件箱提交的`format`（写入词汇表，存档的`format`;更旧
  格式挺身而出阅读，较新的拒绝）。
-**写入，提交，批次，归档（所有者，2026-10-26）：**a*写入*（`StoreWrite`，由`kind`标记）是一个变化
  存储（`put`，`update`，`updateWhere`，`table`，`index`，`document.create`，...）;a*commit*一个的写入
  发件箱中的seq；a*批处理*同步上传和副本应用的提交`from..to`；a*存档*清单,
  从0写入到`lastSeq`和一个`end`。 `lastSeq`是商店最后一次提交的seq。
-**导出和导入（所有者，2026-10-26）：**`store.export(ctx)`产生档案的部分，其后的状态
  `lastSeq`作为写入（manifest，`table`，`index`，`put`，`document.create`，`end`），持有提交队列
  直到迭代结束或`ctx`中止；`importStore(backend, parts, ctx)`将它们应用到一个空的后端
  与副本的applier的一个事务。 无损（所有者，2026-10-26）：每个`put`写入都携带其版本（`$v`,
  每个`json(...)`列）在发件箱和存档中，`table`写入其状态，`latest`记录其当前
  值；applier从不推断一个版本。 编码是可插入的;普通JSONL首先发货。 同步不导出:
  它在提交发生时发送发件箱批次。
-**组提交（s18，所有者，2026-11-04）：**在正在运行的提交步骤后面排队的提交形成一个组，写在
  队列下一个回合的一个后端事务：每个事务都保留自己的步骤，seq和发件箱提交，内存如下
  在`COMMIT`之后按队列顺序提交。 组中的拒绝将其全部回滚，并再次运行其提交
  一个接一个，所以只有拒绝提交被拒绝（`store/book.md`）。
-**`store.onCommitted(listener, onError)`**（与p2的备份协调器一起构建，2026-11-11;没有决定）：呼叫
  `listener`与新的`lastSeq`一旦提交是持久的和采用（一个提交，一个组，一个系列，一个应用
  batch），在一个自己的微任务中，永远不会在一个提交中，无论它复盖了多少个提交，一次都不会在一个提交中；
  抛出被删除，它的错误传递给`onError`，永远不会提交。 返回其移除。
-**Session同步**（`@earendil-works/chord/sync`，实验）：将商店的发件箱批次上传到远程，拉
  应用于`applyBatch`（每个块一个事务），从存档恢复。 批次与主机一起应用
  stopped(决定"Sync applies batch with the host stopped",2026-11-02):`applyBatch`拒绝(`invalid/args`)
  当店主对商店提出索赔时.
-**`json(schema, { version, migrate? })`列（所有者，2026-10-26）：**需要架构和版本，`migrate`
  可选的和纯的，在访问（W11），其结果检查一次（R8）;没有它（或失败）读取被拒绝和
  所有者失败`broken`;每列的版本和模式指纹都记录在表定义和
  在激活时比较（相同版本，其他指纹：`broken`，D9）;读取永远不会写回。
-**表版本：`evolveTable`（2026-10-27，第二个规格审查的多数）：**表的历史是一个基础
  （`defineTable`）和每个版本一个`evolveTable(prev, (t) => t.rename(…).add(…).rows(…).drop(…).index(…))`，每个
  物化和指纹的声明，作为合同的`evolve`;商店重播记录的版本
  按顺序（DDL和`migrating`，数据步骤，`ready`）;键列在`set`中是不可变的。
-**急切迁移和地址（所有者，2026-10-26）：**激活尝试的`readyTimeout`截止日期没有
  当一个急切的迁移步骤运行时运行（getter仍然会自己超时）。 存储名称不带主机类型（切片
  6b R2,owner,2026-10-27)：表格为`"<object type>:<table>"`，文档所有者为`"<object type>"`。
-**渴望`rows`迁移**以100行的块提交（所有者，2026-10-26；一个固定常数：大约1毫秒的提交
  每个块的步骤，总时间对于较大的块是相同的，并且每个其他所有者的提交都等待该步骤）。
  块之间的迁移产生一个宏掩码没有`setTimeout`的1毫秒钳位：`setImmediate`其中
  运行时有它，否则一个`MessageChannel`消息（2026-10-27，切片6a构建评论）。
-**驱逐如Durable，**仅适用于键控持久化文档（持久化单例和`at(key)`文档保留
  在内存中，而他们的对象生活：`handle.value`是同步读取;所有者，2026-10-26）：一个不读取，写入或监视保留
  时间段（默认为10分钟）会留下内存并在下次访问时重新加载。 **商店错误（所有者，2026-10-27;部分取代"商店错误：Durable的规则"）：**商店有Durable的
  `Storage`语义，其所有者的反应就像Durable的Session一样。 在`COMMIT`回滚之前失败的一个步骤：即
  提交拒绝，没有任何东西被采用，商店继续。 商店停止(`storage_failed`:later calls reject
  `unavailable/storage_failed`，主机关闭，`onError`接收`{ kind: "storage_failed" }`，app决定,
  第3节）只有当结果未知（`COMMIT`或`ROLLBACK`失败）或`adopt`抛出，并在后端
  `ctx`未中止的读取错误。 一个Chord对象，其提交步骤被拒绝（内存和磁盘不同意:
  计数的条件`UPDATE`，live-address index）失败live（`object_failed`，`broken`）;一个`int`结果
  范围(`CHECK`)仅失败该事务(`invalid/args`)。 Durable的Session在任何提交错误时都失败
  (`GuardedStorage`)，与今天一样。

### 属于主机的数据（决定"文档和表行可以属于主机"，2026-11-09）

规格`host-keyed/spec.md`§2至§5。

-**模式3：**`chord_documents.host`（主机键控文档主机的规范地址键，否则为NULL）
  部分索引。 档案保持`format: 1`;记录携带`host`，列`host`，主机数据存档的清单
  `host`。
-**`host(Kind)`列：**持有规范地址键的非`opt` `str`列（`{ type: "str", host: "<kind>" }`）
  目录和指纹中），每个表最多一个，读作地址。 定义添加索引`host`
  在它上面，除非密钥以它开头;`evolveTable`不能添加主机列（没有默认值）。 查询将其与
  仅限`eq`、`ne`、`inArray`，并将其在`exists`和`join`中匹配为集合键或声明索引的任何列。
-**列集（切片14）：**合同文件中的`defineColumns(name, { columns, key, indexes? })`命名标量
  其他人可能使用的表的列、其键以及其他人可能匹配的索引。 表展开
  `...Set.columns`到其列中并声明`exposes: Set`(`evolveTable(previous, edit, { exposes })` for a
  更高版本）;`defineTable`在声明时检查两者。 没有版本：读取使用的列按名称进行检查
  并在打开时键入，并在绑定更改时再次键入：已连接集的密钥必须仍然是读取的密钥
  匹配整体，`exists`比较的列必须仍然有它们的类型。 商店的名称与表的绑定遵循
  提交代码：当所有者的尝试已经准备好表，由其继任者移动或删除时，删除
  当对象结束时;两个表暴露一个名称失败第二个所有者的激活，命名两者。 A阅读a
  set nobody serves失败`unavailable`并在出现时运行;在绑定之前运行提交的步骤
  当提交采用时，更改被删除（它是一个不再读取的语句）。 在创建或迁移绑定表时，其他
  所有者对它的读取被保留（不运行，他们的行被保留）；当它准备好时，他们再次编译并运行一次。
-**`exists`和`join`（切片14）：**`exists(Set, { setColumn: column, … }, (t) => condition)`对于一行为真
  当集合的表在满足条件的匹配列中有一行相等时`existsNode(Set, match,
  node)` takes the condition as data. `ordered(name).rows(...values)`对每个
  行与该键的一行，作为从查询自己的表驱动的内部连接;伙伴的列可以
  进行比较，排序并交给映射。 **两个表只与集合的键相等或
  到其声明的索引之一**（`exists`的前导前缀，`join`的整个键）。 一个匹配的`NULL`
  列不匹配。 `updateWhere`，`deleteWhere`和一个`when`都不取。
-**条件作为数据（切片14）：**`compile(Set, condition)`给出了一个条件作为普通数据;构建器需要一个
  使用`query(Table).whereNode(Set, node)`，查询自己的集合或连接的集合，它检查整个节点
  在呈现任何内容之前（每个节点一个已知类型，操作数类型，每列，深度绑定）。 条件是
  由服务器代码构建，从不从客户端获取。 没有子字符串过滤器：在键入时进行过滤
  通过搜索插件的方法。
-**过滤存档：**`exportHostData(store, address)`在存档中写入地址的记录和行
  格式（具有主机列的表，只有它的行；它的记录），持有提交队列。
-**Import**（主机的`importHostData(parts, ctx, { address?, existing? })`，一次提交）：存档为
  检查为不受信任（清单`host`，它的每一行和记录，Chord只记录；它的表元数据不是
  比较：指纹是没有安全边界）;
  目标的现有数据被拒绝，或者在同一提交中使用`existing: "replace"`退休和删除；
  此处未记录的表是从存档中创建的；每行都必须将目标保存在记录的表自己的主机中
  列；旧的或`migrating`归档表的行迁移到
  通过所有者的`evolveTable`历史记录（编辑，`rows`和`update`步骤，`$v`和`json(...)`单元格
  版本精确；所有者为它激活）；一个较新的被拒绝。 记录获得新的id和提交的seq,
  它们的值作为其版本的基础（它们在访问时迁移）;行永远不会替换另一个地址的行。 副本
  在另一个地址的那种重写宿主细胞和密钥只。 提交的写入是普通的发件箱
  写入（`document.create`，`put`，`document.retire`，`deleteWhere`）。
-**删除**（`deleteHostData(address, ctx, { plugin? })`）：一个提交退出地址的记录并删除
  它的行;与`plugin`（切片14§6）只有该插件的对象拥有的，类型的文档和表格
  它现在在主机上服务（移动到另一个应用程序的会话会删除旧应用程序的数据；类型下的数据
  之前服务的插件，不再服务）;没有加载的插件有`invalid/args`。
-**Live claims：**import和delete是主机的唯一功能（商店级功能是内部的）。 一种主机数据门
  序列化它们并保持激活的加载阶段，而一个是独占的；操作保存
  每个活的所有者（主机键控文档的类型，带有主机列的表，存档的和
  存储的记录），读取他们持有的地址在其提交步骤（文档通过步骤，活
  查询重新运行：在写入后在步骤中选择，因此当提交在队列中等待运行时打开读取
  太），并在`COMMIT`之后的一个`host.batch.commit`中全部采用，作为普通提交（W1）。 承诺
  仅在调用方的上下文处于活动状态时才被允许；一个无法读取导入的对象
  文档单独失败。

### 缓存表（ERNDL-1354，ERNDL-1380，ERNDL-1389，ERNDL-1390，ERNDL-1395）

问题：一个规则在几个小表（谁看到什么：工作区，链接，成员，蜱）必须回答现场，为
每一个屏幕和入场，从记忆。 手工构建缓存意味着一个有自己队列的加载器，一个重新读取
工作区在每次提交后，从一组触摸键每次写填充手工，和一个驱逐策略；一个写
那忘了它的触摸集到达任何人。 所以Chord将表的行保存在内存中，每次提交后都是当前的，并且
没有人报告写入发生了什么变化。

```ts
const links = self.cache(t.links, {                        // in the table owner's factory
  indexes: {
    here: byEq("workspace"),                                // the links in one workspace
    byThing: byEq("thing"),                                 // where one thing is linked
    under: byPrefix("path"),                                // every link under a path, its own included
  },
  ordered: { inOrder: { by: byEq("workspace"), order: ["sort"] } },
});
links.get({ workspace: "family", thing: "groceries" });     // the row, or undefined; synchronous
links.index("here").get("family");                          // every link in Family: a ReadonlyMap by row key, complete
links.ordered("inOrder").rows("family");                    // in the order (the live array: read it now)
for (const link of links.rows()) count(link);               // every link, each once, in no stated order
self.tx(async (tx) => tx.put(t.links, { workspace: "shop", thing: "groceries", path: "pi/shop/", sort: 1 }), ctx);
// after the commit: links.index("here").get("shop") holds the new row; nothing else was told by hand

// members by path and party: a prefix within equal values of `eq` (table index `under_for: ["partyKey", "pathText"]`)
const members = self.cache(t.members, { indexes: { underFor: byPrefix("pathText", { eq: ["partyKey"] }) } });
members.index("underFor").get("pi/family/", "person/ann");  // Ann's rows under Family: a prefix, then the eq values
```

-**规范**（`store/cache.ts`，在工厂检查一次，并通过重新加载的暂存）：`columns`列出缓存
  列（默认：每个标量列；`json(...)`列仅在列出时：缓存保存元数据，而不是内容；
  `host(...)`列从不：它的行将每个保存一个地址对象;键总是）。 索引是一个声明
  行自己的缓存列，从不是函数（形式：`contracts/cache-forms.ts`）`byEq(...columns, { where?
  })` (rows sharing these values) or `more(ctx)` (a row under every prefix of a `str`列
  以`/`结束，它自己的值包括：`pi/a/s/`在`pi/`、`pi/a/`和`pi/a/s/`中；与`eq`相等
  这些列的值，作为前缀读取，然后是它们的值）；`where`只保留自己的列持有
  给定值（以其存储的形式：SQLite保留它的文本）。 索引列是非`opt` `str`、`int`或`bool`。
  所以索引永远不依赖于另一个表，它可以通过一个SQL索引读取从磁盘读取。 有序索引是`{
  by: byEq(...), order: [...columns], direction? }`: per `byEq`按顺序将其行输入为一个平面数组，然后
  键（总），一个方向。 没有有序的`byPrefix`：SQLite不能服务于另一列的前缀范围
  顺序（它的计划在一个临时的B树中排序）；前缀下的步行是有序`byEq`条目的合并。 `intern`
  列出更多缓存的`str`列，其值被占用（下面的"内存"）：小枚举和人的id
  数千行重复。
-**保留行(`where`,ERNDL-1390):**标记行而不是移动行的表(存档的`archivedAt`,0
  当活着的时候，每个标记的行都会永远留在记忆中。 `where`只保留其存储值持有的行
  给定值:
  ```ts
  const Links = defineTable("links", {
    version: 1,
    columns: { workspace: str(), thing: str(), path: str(), archivedAt: int() },
    key: ["workspace", "thing"],
    indexes: { live: ["archivedAt"] },                          // what the load reads by: the where's columns, the key
  });
  const links = self.cache(self.table(Links), {
    where: { archivedAt: 0 },                                   // only live rows; the flag itself is not cached
    columns: ["workspace", "thing", "path"],
    indexes: { here: byEq("workspace") },
  });
  tx.updateWhere(table, (l) => eq(l.workspace, "family"), { archivedAt: now });   // Family's links leave the cache
  ```
  它的列是表的非`opt` `str`，`int`或`bool`列（never a `host(...)` one:an address），缓存
  或者不：在加载中选择一个未缓存的，而回读只用于检查，从不解码或保持；
  缓存的`str`一个被interned（每行一个字符串；一个记录只在它自己的字段保存它的地方共享它
  值）。 它的值以其存储的形式（SQLite保留它的文本），并在存储的行上进行检查,
  在解码之前和`map`之前，所以`map`永远不会看到它之外的一行。 每个索引和有序索引文件只
  它保留的行（它们自己的`where`进一步缩小）。 负载通过表索引按键顺序读取保留的行
  其前导列是`where`的（任意顺序），后跟键的其他列（键列`where`
  修复什么都没有命令），作为一个有序索引的规则（计划测试：搜索，没有临时的B树；每个页面都在寻找过去
  最后由这些列）;**所有者声明索引**（`live: ["archivedAt"]`：每个索引以
  键；一个`where`上的一个前导部分由主键加载），一个没有一个的`where`被拒绝，命名
  它需要的列。 在提交步骤中，读回发现缓存没有条件之外的一行：一个
  在保留之前将其保留为删除（`{ before: row, after: undefined }`，其内部值发布），一个
  进入它是一个插入，一个外两次是没有变化;变化饲料和`subscribeCommit`这么说，和一个
  步骤检查的`read`发现一行的一个较早的步骤取出缺席。 只分配`where`的写入
  列是缓存表的写入（其键被读回）。 未分配`where`列的批量写入（a
  `deleteWhere`，其他列的`updateWhere`，主机数据删除）只选择缓存保留的行：一行
  它留在外面，删除一个不改变缓存；条件被添加为`+"c" = ?`，所以选择
  通过写入自己的条件进行搜索，而不是通过`where`的索引进行搜索。 一个分配`where`列选择每一行
  其条件匹配（行输入）。 一个`cached`成员的事实声明`where`（下文）。 记忆：什么都没有保留
  外面一排。
-**记录（`map`，ERNDL-1380）：**表行为SQL（每行长路径，毫秒时间戳超过
  small-integer range，所有者读取一个字段的JSON摘要）。 使用`map`，缓存保存所有者的
  每行的紧凑记录:
  ```ts
  const ws = self.cache(t.workspaces, {
    columns: ["workspace", "parent", "pathText", "kind", "attention", "touchedAt", "summary"], // read back, typed
    map: (row) => ({
      workspace: row.workspace, parent: row.parent, pathText: row.pathText, kind: row.kind, attention: row.attention,
      touched: Math.floor(row.touchedAt / 1000),   // seconds: a small integer, held in the slot
      turns: row.summary.turns,                     // the one field of the summary the owner reads
    }),
    intern: ["kind", "attention"],
    indexes: { children: byEq("parent"), underOf: byPrefix("pathText", { eq: ["kind"] }) },
  });
  ws.get({ workspace: id });                        // the record, typed by map's result; the feed carries records
  ```
  `map`获取每行回读（`columns`，默认情况下每个标量列，类型化和只读：`columns`和`map`是
  单独的类型参数，因此行的类型来自列出的列）并返回一个新的纯对象，其
  顶级字段是可写的；它是纯的和同步的，每个加载和读回行调用一次；记录是
  缓存的值（按照约定不变）：缓存首先将其内部字段的字符串交换为所有者的
  共享的，就位）。 记录保持键，每列索引或有序索引读取（其列，前缀,
  `eq`,`where`,order)和列名下的每个`intern`列以及行的值：索引镜像表
  索引和它们的SQL读取是oracle，因此它们必须将SQL找到的内容归档;和一个`intern`列重命名或
  转换后的价值将不被分享，没有说什么。 类型说明索引可以命名哪些字段（表
  记录具有的索引列）；每条记录的值都与返回的值SQLite进行检查（解码为
  比较，从来没有行`map`被递给：改变其参数的映射器也被捕获），几个比较，并
  打破规则的记录抛出命名字段（在加载时激活失败`broken`，在回读
  提交被拒绝，至于代码无法读取的单元格）。 字段无法写入的记录也是如此（冻结
  一），实习开始撤消。 所有其他字段都是所有者的重命名，转换或删除。 记录是显而易见的
  数据：没有其他记录（记录在其行的每个变化中都是一个新对象，因此引用将过时，并保留
  它当前将在提交路径中为其依赖者重新运行所有者的代码）;一个id，interned，成本相同
  指针和一个键控`get`跟随它。 它可以共享不可变常量（所有的一个空摘要）。 改变它
  记录离开等于JSON（`sameJson`：它自己的字段，一个持有`undefined`的字段，而不是一个丢失的字段）是没有的
  改变。 在`map`旁边的`schema`是检查`cached`成员的事实的内容；这些类型将记录保存到
  在每个深度精确地显示模式的字段及其类型（`FitsExactly`：记录是从`map`推断出来的；每个
  联合记录的成员同样适用于模式的某些成员、嵌套对象和数组元素；
  记录可能认为模式缺少被拒绝，模式要求记录可能缺少的字段也是如此；
  可选模式字段记录从不持有是好的，记录只持有`undefined`持有的字段
  没有），并且Chord不会针对它检查每个记录。 它是对`map`的推断类型的静态检查：映射器
  类型化的`any`，或通过较窄类型的可变别名更改的值，在它之外，并且没有运行时
  验证。
-**每个索引镜像一个表索引**（`mirroredIndex`，拒绝没有一个）：主键或声明的索引，其
  前导列是`byEq`列（任意顺序），或`byPrefix`的`eq`列（任意顺序），然后是其列;
  对于有序索引，`by`列，然后顺序和键顺序。 每个索引都有其SQL读取
  (`statement(values)`)：`WHERE a = ? AND b = ?`和`where`术语，它自己的和缓存的，每个写`+"c" = ?`
  （`where`列永远不会导致镜像，并且随着缓存的`where`加载，表索引为1，否则将获胜
  镜像索引上的规划器）；一个`/`结尾的前缀为`>= p AND < next(p)`（`next`增加最后一个代码
  点：`str`是代码点顺序，从不是`'\uffff'`），任何其他前缀相等（没有行有它作为`/`结尾
  前缀）;一个有序的，其顺序为`ORDER BY`（当`by`列将条目固定为一行时为none）。 Chord的计划
  测试检查`EXPLAIN`使用没有临时B树的镜像索引；精确性测试使用这些读取作为
  甲骨文。
-**读取**是同步的，在主机上的任何地方，截至上次采用的提交：`get(key)`，`index(name).get(...
  values)` (a `ReadonlyMap` by row key: every row of the entry, never a part), `["p", [], from + 1, 1, []]`（在
  令)、`size`和`rows()`(下)。 两个条目读取（`index(name).get`，`ordered(name).rows`）给活
  结构，而不是副本：条目的映射或数组，在每次提交时发生变化（从不在
  同步读取）;一行的条目是一个小的一行映射，一个增长到两行或缩小到一个是一个新的
  映射，一个清空的条目被删除，后面的一个是一个新的映射或数组，没有一个条目给出共享的空的。 所以
  现在阅读它，不要让它轮流：再次调用`index(...).get`，`ordered(...).rows`或`rows()`。 缓存
  从不显示一半提交；拒绝或回滚步骤不会改变任何内容。 它的企图结束了，把它从......
  store的缓存及其读取会引发对象的错误。 一步检查通过`read`读取缓存（`CachedRead`：
  读，没有饲料）。
-**每一行：`rows()`**（ERDL-1395）：缓存保存的每一行，每行一次，没有规定的顺序，一个`IterableIterator`
  行本身（没有副本，也没有为它保留索引：每个人的目录在列上不需要索引
  很少的值）。 它是活的，因为条目读取是：一个迭代器保持过去的提交的采用，走行映射，因为它
  变化。 在所有者的句柄上，它是行映射自己的迭代器O（行），每行只分配`Map`的
  `values()`做（对一个计数）;一个步骤检查的视图没有其组的复盖给出了相同的。 通过
  复盖（它只存在于检查组的一个早期步骤改变了这个缓存）它是一个生成器
  每个采用的键和复盖持有的每个键，它删除的一个键包括：它产生复盖所采用的行
  未更改，则叠加的当前行（先前步骤删除或从`where`中删除的行）跳过,
  一个它放或更新一次给出，如后）。 该步行是O（采用键+复盖键），而不是O（产生行），并且
  每个键步行和每个行产生一个迭代器结果（计数：当组时，每个通过的行大约两个
  更改了几行，每行更新三行，每行删除两行，就像批量归档步骤之后一样,
  不屈服）。
-**更改提要：**所有者句柄上的`subscribe(listener)`每次通过提交调用`listener(changes)`一次
  这改变了缓存，`changes`是每行提交的`{ key, before, after }`（作为缓存类型的行,
  `undefined`:absent;侦听器可能保留的数组），并返回其移除。 它在提交的内部被调用
  发布（它的批处理），在提交更改的每个缓存之后，在提交的监视帧熄灭之前:
  侦听器读取任何缓存并找到整个提交。 它可能不会改变那里的任何东西：里面有一个`self.tx`
  拒绝`invalid/reentrant`（批处理拒绝重新输入），因此必须写入的侦听器在批处理之后执行此操作
  (`queueMicrotask`)。 抛出的侦听器被删除并报告给主机的`onError`（`listener_error`），作为
  观察监听器;提交站立。 负载什么也不说（它是没有提交）：在工厂中订阅的侦听器
  从加载后的第一个提交中听到。 提要以尝试结束：它的听众被删除，并且
  结束缓存上的`subscribe`引发对象的错误;重新启动的后继者在其工厂中订阅自己的错误。
  ```ts
  const links = self.cache(t.links, { indexes: { here: byEq("workspace") } });
  links.subscribe((changes) => {                            // once per commit that changed a link
    for (const { before, after } of changes) moved(before?.workspace, after?.workspace);
  });
  ```
-**提交提要**（`store/cache-commit.ts`，ERDL-1389）：一个所有者，他的备忘录读取了它的几个表必须
  在所有提交的表之后，每个提交更新一次：每个表侦听器运行，而
  同样的提交仍然需要被告知，并缓冲其调用，直到微任务依赖于在一个表中被告知的表
  同步循环，一个定时，而不是边界。 所以`self.subscribeCommit(listener)`，在工厂声明，调用
  `listener(commit)`每通过一次提交，更改了对象的任何缓存（其记录的更改等于
  没有变化），每个都有`commit.changes(cache)`：提交对对象缓存之一的更改，由
  缓存，侦听器可能保留的数组（提交保持不变的缓存的共享空数组；
  另一个对象被拒绝，`invalid/args`，命名它：类型不能告诉一个尝试的缓存从另一个）。
  在提交的每个缓存都采用它并且它们的每个表侦听器在提交的
  在事务解析之前发布（它的批处理：它导致的帧与提交一起出去）；每个调用一次
  按队列顺序提交组；更改多个对象缓存的主机数据操作调用每个对象的
  听众一次。 拒绝或回滚步骤什么也不叫。 至于每张桌子的饲料，里面有一个`self.tx`
  拒绝`invalid/reentrant`，抛出的一个被删除并报告（`listener_error`），提交站着。
  在声明它们读取的缓存之前或之后，按照声明顺序告诉几个侦听器;
  它们的第一个改变的高速缓存的顺序。 他们以尝试结束，也是在一个声明没有缓存（继任者）的工厂中
  声明它自己的），并且重新加载的暂存（不加载缓存）声明它们是惰性的。 一个没有监听的承诺拥有者
  hears不会为feed分配任何内容（dispatch会遍历其更改的缓存一次，并仅使其所有者的存储桶
  在遇到一个倾听的人时）。
  ```ts
  const members = self.cache(t.members, {});
  const ticks = self.cache(t.ticks, { indexes: { of: byEq("workspace", "person") } });
  self.subscribeCommit((commit) => {                        // once per commit, after both caches adopted it
    world.apply(commit.changes(members), commit.changes(ticks));
  });
  ```
-**激活：**表准备好后，在主机数据门内，在对象生效之前，缓存
  按键顺序加载每一行，每个语句的页面为1,000行（负载的瞬态内存上的一个绑定：每行都是
  读取），所有这些都在提交队列（`ChordStore.inLine`）的一个回合中，因此在读取和采用之间没有提交。
  有序条目是批量构建的：行附加未排序，每个条目在末尾排序一次（键顺序不是
  条目的顺序：拼接每个将移位O（n2）插槽）。 然后它在`store.caches`中占有一席之地
  （`store/caches.ts`），在同一个同步部分中，作为其尝试结束的最后一次检查：结束的尝试
  在轮到读取什么之前，一个在页面读取文件期间结束的文件没有更多，并且都没有注册。
  失败的加载（代码无法读取的行）会使激活`broken`失败，就像实时查询的第一次运行一样。 A
  restart的后继者重新加载自己的。
-**提交步骤**（`store/cache-step.ts`），对于每个表，提交写入缓存保持当前;a
  事务仅在缓存使其写入的表保持当前状态时才进行回读（表的缓存是其写入的表）。
  所有者的，在所有者上线之前加载：它在所有者写入时存在）。 批量密钥选择决定在
  步骤:
  1. **更改的键。**键控写入命名其键（不分配缓存或`where`列名的`update`
     无）。 批量写入（`updateWhere`分配缓存或`where`列，`deleteWhere`）前面有`SELECT key
     FROM t WHERE <its condition>`在步骤的事务中，以其搜索的代价，写入的条件相同
     使用缓存的`where`（`+"c" = ?`），除非它分配了`where`列；主机数据删除选择
     保存的键保存地址,一个导入命名它放置的键.
  2. **写入**像以前一样运行。
  3. **回读**，在提交写入（`CacheRefresh`）之后暂存：每个更改的键的最后一行（无论
     缓存的`where`）通过每个表的一个语句，键绑定为一个JSON数组（`json_each(?)`连接在键的
     列，因为`inArray`绑定其值;SQLite每个键搜索一次主键）：一个文本无论计数,
     所以每个表准备一次，一个绑定值，所以没有适配器对绑定变量的限制适用（A Durable
     Object的SQLite拒绝了早期形式的128到256个绑定变量，128个键一个语句）。 一个声明和
     每个密钥等待时间大约为2μs（ERNDL-1382的配置文件，`benchmarks.md`）。 数据库评估每个
     表达式(`concat`,`replacePrefix`,`add`)：没有第二个赋值器。 一个不存在的行，或一个`where`
     遗漏，是删除；在每个缓存列中与其之前的行相等的行（记录：与JSON相等）是否
     改变。 它的文本值一次被interned;每次更改都在刷新时注册，因此a
     中途读回失败（代码无法读取的单元格）会在步骤失败时释放所采取的操作。
  4. **叠加**（`store/cache-overlay.ts`）：`{ key, before, after }`的变化，之前取自组的
     较早的步骤或采用的行，记录在组后端下的每行键和每个索引条目
     交易。 该组的后一步和一步检查通过它读取（一个索引条目作为采用的一个与
     组的行放在它上面，没有复制；一个有序的条目复制，通过二进制搜索放置的更改行）；
     另一个事务发现它陈旧（组回滚）并将其丢弃。
  5. ****，在`COMMIT`之后，按队列顺序提交，在提交的批处理中。 每个更改和索引：a
     路由不变的行（`where`，相等列和前缀列；对于有序索引，它也位于
     顺序）占据了它的旧行的位置，没有移动；在它的有序条目中移动的只移动插槽
     在它的新旧地方之间；任何其他的都是从以前的条目中删除的，在以后的条目中存档的。
     Before的interned值被释放;复盖与第一次采用一起进行（组的每个步骤都运行，并且
     每个变化携带其行）。 一旦提交的每个缓存被采用，更改提要就会告诉每个缓存的
     侦听器（`subscribe`，上图：提交对该缓存的更改，在提交的发布中；侦听器读取
     另一个缓存发现它也被采用），然后每个所有者的提交侦听器一次（`subscribeCommit`，上面）。 A
     拒绝的步骤，单独或在其组回滚后单独重播，什么都不采取，也不告诉任何人。
  **成本：**更改的行，批量写入的键搜索，每个缓存表更改一个回读语句；提交
  写入没有缓存的表阶段没有缓存刷新（`chord.cache.read_back`计算读回的键；批量写入仍然
  阶段它的键选择，在未缓存的表上什么也不选择）。
-**内存：**键，每个索引的相等性和前缀文本值，`intern`的列和缓存的`str`列
  `where`是每个所有者（`store/interner.ts`，一个用于尝试的缓存：一个由
  它的几个表是一个字符串），计数，释放与它的最后一个持有者；一个`byPrefix`条目保存它的前缀
  当它存在时；除非列出顺序列，否则不会被占用（它们没有键，所以共享字符串只会保存
  它们的重复文本）；一个`opt(...)`列由它的行自己的属性读取（一个不存在的`constructor`是没有的
  继承的成员）。 一行的索引条目（按事物、按方或按行索引的大多数条目）是`OneRow`,
  它的键和行，该行的只读映射（`Map`保存哈希表的两个字段;测量，77B一行与
  它在索引中对261b的插槽作为每个`Map`，`benchmarks.md`"缓存表"）;仅从第二个`Map`
  行。 它不需要每次读取分配：规则读取热路径上的条目，以及稳定的年轻一代垃圾成本
  停顿。 一个在一行和两行之间不断变化的条目每次都会创建一个新的映射，最多两行的`Map`。 A
  几个列的键和几个列的输入键是值的数字（以36为基数，整数）的短文本
  作为数字，布尔值`t`或`f`，由`.`连接），从不连接值；数字只增长，因此释放的键
  值不再命名行。 一个清空的条目和一个清空的有序数组被释放。 有序数组的拼接
  通过普通循环移动O（n）个槽（`copyWithin`在V8的通用路径上运行，逐槽：有序索引的份额
  长凳的重新排序更新从9.2下降到2.1个连续的循环，ERDL-1382）：每次采用计数
  发生的拼接和它们移动的字节（`chord.cache.splices`，`chord.cache.bytes_moved`，每个插槽8;一行
  `where`漏出是没有接头)。 一个interned值是一个`Interned`（它的字符串，数字和持有者计数）。
  保持它；保持一个值保持一次，因为它的数量单独被测量而不是被取：它为这样的值节省了48b，但是
  使一个共享的一个两个字符串（一个映射没有返回键），并且缓存实习生的值大部分是共享的（一个
  workspace的id是其行的键及其子项的父项）。
-**什么缓存行和更新成本，逐部分**（`test/bench/cache.ts`的`parts`和`costs`，在a上测量
  两个键列，三个列和四个索引的行;`benchmarks.md`，"缓存表"，ERDL-1382）。
  目标是这些部分，每个部分都有它所持有的内容;每行一个目标（300B）或每个更新行（5μs）说
  没有关于形状和索引变化的行:
  - 两列的键，一个仅由该行持有的id：264b一行（行对象，id的文本，键的
    行映射中的短文本及其插槽，id的`Interned`）;
  - 每个进一步的列：它的插槽和它的值（文本列自己的字符串，除非interned）;
  - 由多行共享的索引条目：29B一行（条目的`Map`中的一个插槽）;一行条目：77B（A `OneRow`:
    每读没有分配）;一个有序索引：11B一行（一个数组槽）;
  - 前缀索引：每个前缀下的行，一个共享条目（29b）中的插槽，或一行条目（77b），其中
    前缀是行的唯一；插入其列只保存行自己的副本，其中行共享值（
    bench的路径，由1,000行共享：+10B a row net）;
  - 在更新中保持缓存当前：5.9μs具有三个索引的行（派生：密钥选择，
    回读、解码、交互、记录组的复盖、归档；整个未缓存的提交，一行1.45,
    外）。 即使组的后续步骤没有读取它，也会记录复盖图；只记录一个复盖图。
    考虑和不采取（最多约0.7μs一行，估计），因为它改变时，复盖被建立;
  - 有序指数在更新中的份额：每行约2.1秒，每个槽移动8.4ns，在板凳的移动中摊销
    （行的新旧位置之间的插槽，以及索引的路由和搜索它们）。
  引起一个部分的变化是对板凳名称的回归. 2M行的负载：6.9s，487b一行（约974
  MB)，`benchmarks.md`。
-**步骤检查**（第6节）通过复盖读取缓存;**`cached`成员**（第5节）让其他对象上
  主机读取所有者的缓存。

---

## 11. 种状态

| 种 | 为 | 空气污染指数 |
| --- | --- | --- |
| 文件 | 对象拥有的数据 | `self.document`, `self.tx` |
| 派生;派生 | 计算值 | `self.derive(sources, fn)` |
| Durable的意见 | 对话视图、任务图和Durable文档 | `self.follow(attach)`在Durable的观察者上，`self.follow(over, attach)`在注册表给出的每个运行时上（§24）;feed派生和状态成员 |
| 分页方法 | 大型或可查询的集合 | 返回页面（聊天记录）的方法 |
| 表 | 一个插件自己的记录与查询(所有者,2026-10-21) | `self.table`，商店的查询DSL |
| 实时查询（自己） | 业主自己的有界窗口,现场(业主,2026-11-03) | `self.query(table, q, limit)` |
| 命名查询 | 当其他人阅读商店记录时（第14片） | `queries(Item, { name: argsSchema })`,`self.queries`;一个facade重新暴露一个引用的 |
| 实时查询（命名） | 命名查询的第一个`n`行，live | `self.liveQuery(namedQuery, args, { first })` |
| 计数 | 命名查询的确切行数：每次运行时读取的每个匹配行 | `self.count(namedQuery, args)` |
| 名单 | 一个命名查询一个屏幕加载更多，或读取整个；支持一个`listOf`成员，只在跟随时运行 | `self.list(name, [[namedQuery, args]], { first })`;整体:`self.list(name, [[namedQuery, args]])` |
| 订购会员 | 另一个运行时以声明的顺序（访问索引）在内存中保存的行，在列表读取它们时附加;在更改的输入（搜索）上，为每个 | `ordered(Row, { key, order })`, `self.ordered(attach)`, `self.ordered(over, attach)` |
| 列出已订购的成员 | 成员的行一个屏幕加载更多，或读取整个;没有存储读取 | `self.list(name, ref.rows, { first })`;整体:`self.list(name, ref.rows)` |
| 缓存表 | 一个表的行在内存中，在每个通过的提交之后，在声明的索引中，同步读取（元数据，而不是内容；第10节） | `self.cache(table, { columns?, indexes, ordered })` |
| `cached`会员 | 所有者的缓存，由主机上的其他对象在步骤检查中读取（第5、6节） | `cached(cachedFacts({ ... }))`; `tx.check((read) => read(ref.facts))` |
| 插件数据库 | 仅派生数据：全文搜索，缓存（重建，从不同步） | 主人开的土着人 |

应用状态存在于Chord文档中；只有成绩单绑定的数据（条目，用
对话）住在Durable。

**Live queries**(decision"Live queries over an object's own tables",owner,2026-11-03)`self.query(table, q,
limit)` in the factory of the table's owner returns a `Watchable` of `q`'s rows (at most `limit`，按其顺序）：a
态成员，一个派生源，一个`on`源。 Chord在对象生效之前运行它（连同它的文档和
表，第10节，在主机数据门内；在具有跟随成员的版本中，只有
当有什么东西跟随它，然后，作为一个命名的读者的第一个阅读是：它的阅读是在商店的
索引为任何读取，因此在主机数据操作再次运行后，它再次运行它；第11节，"跟随成员和需求"），并在每个可以更改它的提交步骤中再次（跳过测试，第10节）;
这些行在提交的批处理中被采用，并发布为`diffRevisions` ops(W1)，未更改的行保持不变
对象，所以diff通过身份比较它们。 规则：它自己的未命名读取（其他对象读取命名查询）；
查询是固定的尝试（params决定它）;**需要一个限制**（`invalid/args`在声明;商店的查询语言保持限制
跑步者的一个参数，正如`page`所拥有的那样）。 失败的运行（代码无法读取的行）是失败的成员，如
抛出派生（一个失败调用，`query_failed`每集一次，`[["r", rows]]`在下一个良好运行）；对象
活下来。 它不是本地的：重新启动的后继者在激活时再次运行其实时查询（第21节）。 主机
数据导入或删除（§10）是对象表的另一个编写器：它在一个表上运行每个读取
在其提交步骤中再次托管同类列（包括join和`exists`表），并在其
批次。 成本：绑定限制了运行返回的行；它读取的内容取决于它的顺序和条件可以
使用，并且每次运行都会阻止其主机（商店的后端是同步的）。 100行：约60µs未修补，80µs
观看(`benchmarks.md`)。 **可能有龙**一张每秒写几百次的桌子，有很多活的
查询跳过测试不能跳过。 从写入的行中维护一个页面，而不是再次运行它。
当案件需要时。

**相同的实时阅读共享一个来源**（同名决定，2026-11-26）：同一提供者的读者
实例的命名查询具有相同的参数（规范JSON，每次读取一次）和形状（`{ first }`窗口,
或计数）共享一个打开的读取（`store/shared-read.ts`），引用-由读者计数：商店中的一个条目
索引和提交索引，一个跳过测试，一个运行，一个解码和每个写入一个值，每个读者都需要（他们的
帧diff它一次在提交）。 稍后的读取器立即获取读取的当前值，而不运行。 争论
该更改将读取器移动到其新密钥的读取;提供者的重新启动将每个读取器移动到其新密钥的一个读取
继任者;最后一个离开的读者关闭阅读。 一个共享的阅读没有保留任何使它（它）的读者。
站点，它的上下文，它的信号）：每个负载都有它自己的信号，并且超过或关闭的读取的负载被中止。 所以
相等的参数是一个键，**查询的参数仅为JSON**（拒绝其模式中的`bytes()`叶
在声明时，一个在键被创建时不是严格JSON的值）和**一个构建器像规范JSON那样读取它们**：对象键的顺序不是它们的一部分
（重要的顺序是数组），`-0`是`0`。 列表尚未共享其窗口（`slices.md`，"结转"）。

**命名查询**（切片14，`slice-14.md`§3）：`local`合同列出它们，`members: { sessions:
queries(SessionRow, { visible: argsSchema, one: argsSchema }) }`，参数架构指纹的一部分。 该
表的所有者返回`self.queries(table, { map, reads?, partnerReads? }, { name: builder })`给出的：一个
生成器每个列出的查询，其参数的纯函数返回表的查询（连接或不连接）；查询
未列出的合同对其所有者是私有的，并带来其模式（`name: [argsSchema, builder]`）。 `map`
仅获取列`reads`（和`partnerReads`）列表：另一列的更改不是项的更改。 任何
商店主机上的对象在其工厂（其成员）中声明`self.liveQuery(ref.sessions.one, args, { first })`
是`{ rows, more }`），`self.count(…)`（确切的数字，昂贵：每次运行读取每个匹配行，每个
写入它的表再次运行它，除了一个`update`没有分配它的条件的列），或调用
`ref.sessions.visible.page(args, n, ctx, { after })`任何地方（不活）。 引用使命名查询的句柄位于
它的第一次使用并保留它（slice15§5）：对23个命名查询的存储的引用，没有读取，成本为1.3kib，而不是
6.4. `args`可能是
参数：成员显示以前的行，直到新参数的读取运行，然后切换到一个
框架。 读者在激活打开那里，在成员检查之后，在其本地之前（a
等待尝试不存在；从`self.follow`源或本机计算的参数在那里没有值，并且失败
尝试`broken`）;在具有跟随成员的版本中，其他人在跟随他们时打开，之后
激活，以及读取没有值的跟随成员的参数等待它（第11节"跟随成员
和需求"）。 一个在激活时打开的，其第一次运行失败（没有人服务的列集）将其对象停放
`failed { waiting }`直到以后的运行成功；模式拒绝的参数和抛出的构建器失败
`broken`。 `queries`成员仅存在于`local`合约中。 每个调用的错误形式引发命名其他
（`self.query`给定一个命名查询，`self.liveQuery`给定一个表）。 索引规则：一个命名的查询名称，在
注释，索引其顺序和条件的选择性部分运行；一列上的`inArray`，顺序为
另一个遍历订单的索引（测量：2.3ms而不是10,000行的0.07ms），因此每个命名查询都会得到一个
计划测试。

**一个facade**（决定"一个facade重新暴露一个引用的命名查询"，ERNDL-1290）：一个`local`对象提供了一个持有的
引用的命名查询作为它自己的`queries`成员，因此在存储上的窄视图不需要它自己的表（
表保持一个所有者）:

```ts
const People = local("things.people", { version: 1, params: {}, members: {
  persons: queries(PersonName, { ofIds: obj({ persons: arr(str()) }) }),   // a subset of the store's member
} });
host.serve(People, (_params, self) => ({ persons: self.get(ThingsStore, {}).persons }));
self.liveQuery(self.get(People, {}).persons.ofIds, { persons: ids }, { first: 50 });   // a reader holds People only
```

-**它列出的内容：**它的契约列出了源成员查询的子集，每个查询都具有相同的参数模式,
  和相同的项目模式；成员检查比较它们的正常形式一次，并失败尝试`broken`为一个
  缺少名称或其他模式（结果未验证：另一个项目模式将使合同说谎）。 其
  引用单独列出的名称有getter。 一个门面可能会重新暴露另一个门面的成员。
-**读者阅读的内容：**业主声明，通过每个门面（`Attempt.queryMember`）解决：
  所有者的参数检查，构建器，映射，分页和计划。 门面的读者和业主的直接读者
  相同的参数和形状共享一个阅读;每个变化的工作是相同的，每个读者没有更多的保留。 其
  读者单独依赖于立面（他们停放在它上面，所有者上的立面）。 本地类型没有入场：什么
  门面暴露是它列出的。
-**读者被告知**（D115）：读者遵循其引用的命名查询，这些查询告诉它三个查询中的一个
  变化。 `instance`：引用的对象有另一个活动实例（每个查询都会读取另一个声明）。
  `moved { members }`：这些`queries`成员读取另一个声明（源的继承者是live）。 `gone {
  members }`：这些成员停止服务（他们的路径上的门面结束）。 读者只需要改变它的
  成员。 Facade的尝试遵循它重新公开的每个成员的引用（`host/query-facade.ts`，而不是per
  读者），并将其来源的更改作为该成员的更改传递给其持有者，因此读者被告知一次
  每个更改，也有两个成员或两个引用在一个存储（一个结束的尝试不跟随任何东西；一个继任者
  还没有生活，通过改变离开它的读者等待他们的道路，下面）。 链条组成：立面
  在立面上是内部的一个固定器。
-**当立面结束时**（在排水沟开放部分后，在重新装填时密封；故障；拆除；
  对象），它的跟随端和它的持有者被告知`gone`为它的重新暴露成员。 通读它的读者
  退休它的阅读，作为直接读者的阅读退休与它的提供者：一个实时查询或计数结束它的订阅和
  保持它的最后一个值（没有失败调用），一个列表让它的窗口（他们的查询，行和解码：一个运行
  之前计算成nothing），并保持它的行，它的保持结束和它的请求，所以一个`more`在间隙中询问
  是继任者的（正如提供者重新启动时所要求的那样），除非没有人同时遵循列表：暂停结束
  间隙，它的等待和后来的`more`调用回答`null`，它在再次跟随时打开第一页（D3）。 当
  后继者是活的读者被告知（`instance`通过他们自己的参考，`moved`从重新启动的内立面）
  并阅读新路径：一个列表从它的保持结束与请求同时要求。 一个被移除的门面的读者
  保持他们的行。 所有者告诉no `gone`：它的阅读随着它的尝试而退休，对于直接和门面读者都是如此。
  **重新启动成本：**门面的重新启动成本读者提供商的重新启动成本直接读者：每个活
  查询或单独计算它，并在后继者上再次运行（一次读取直接读取器保持打开），每个
  列表通过其保持端重新打开;相等的行不发送帧。 业主在现场门面下重新启动成本门面
  读者它的成本直接的。 通过一个门面的列表保持它的末端由门面的路径（门面，它的成员,
  的名称）。
-**路径中的一个缺口是没有失败的**（D125）：一个读取器再次读取（一个移动，或它的参数改变），而
  解析其路径会发现其上的引用或对象尚未存在（按其状态：未绑定，等待没有失败,
  或激活没有旧的尝试服务;决议回答`loading`，`failed`或声明，之前
  任何构建器运行，从不由错误的代码判断）保持其最后一个值和它的请求，并在
  下一步，该对象的上线告诉（它后面是它之前的链接：读者自己的参考
  或门面的转发器）。 所以一个外立面活在它的中间立面之前，或者一个立面的争论发生了变化。
  继任者打开，等待;直接读取器，其参数更改，而其提供程序重新启动以相同的方式等待。 A
  路径上失败或结束的提供程序、合同不匹配、模式拒绝的参数和抛出的构建器
  （不管它的错误是什么，`not_ready`也是）使读取器失败；失败结束了间隙（列表的`more`是失败的
  列表的，如上所述：一个没有结束拒绝一次）。

**Lists**(slice14,`slice-14.md`§4;decision"a list is its query's rows through one end",ERNDL-1177):
`self.list(name, [[namedQuery, args]], { first })`返回`{ value, more }`：`value`是`Watchable`的`{ rows,
moreAfter }` (a state member), `self.queries`'一个方法的主体。 列表是**查询从其顺序开始的行
通过一端**（一个位置：订单列的值），或者所有这些都没有；`moreAfter`是"它有一个
end"（true可能是陈旧的：加载nothing的`more`将其变为false;false never is）。 每次提交后，值为
正是提交离开的那些行，每个提交一个帧改变了它。 所以一个加载的行只有在它离开的时候才会离开
离开查询（删除，不再匹配，它的连接行消失），移动到末尾后面，或者参数改变；从不
因为行到达，从来没有计数，从来没有一帧和后面。 一个列表只支持一个跟随的成员（`listOf`）
成员，第5节）;没有人跟随它，它没有窗口（列表设计D3）：它的读取离开商店的索引，它的行,
请求并保持结束，然后再次打开第一页;`more`然后回答`null`，什么也不问。 A
名单
这表明一切都需要到达的每一行，前面，之间或后面;提交带来的每一行
范围在该提交的框架中（没有上限：提交读取的内容跟随它写入的内容）。
-**结束**由第一次运行（超过`first`行：`first`-th行的位置；否则为none）和
  `more`（后面的下一个`first`行，结束移动到最后一行，或者没有跟随时消失）;删除或
  移动它被从改变什么行。
-**一个列表读取整个**（ERDL-1411）：`self.list(name, source)`没有选项，在一个命名的查询或一个有序的成员
  （下图），返回`WholeList<T>`，`{ value }`：一个永远没有结束的列表，所以从它的第一个值开始的每一行,
  `moreAfter`总是错误的，没有`more`（它背后没有任何东西；类型没有，所以没有任何东西可以要求一个页面）。
  写成一个数字（`{ first: Number.MAX_SAFE_INTEGER }`）相同的列表将携带一个页面大小，意味着"没有页面",
  而SQL窗口的页面算术将留下安全的整数。 给出的选项必须持有`first`，一个正整数:
  `{}`被拒绝命名两种形式（`{ first: n } is a positive integer; omit the options for a whole list`），在一个
  重新装弹也在上演。 其他一切都是列表的：它的值是一个`listOf`成员的，它只支持一个跟随的成员,
  仅在跟随时运行，按照它写入的行跟随每个提交，通过失败保持其行并治愈，以及
  跨重新启动移动。 它的对象从它的声明中没有结束它，这两种方式（无论下面是什么：没有值
  然而，从来没有跟随，一个失败的第一次读取）：它总是打开整个（一个由分页代码保存的结束，一个从
  整个`{ first }`被遗忘了，因为通过它打开只会显示通过该端的行）和分页
  继任者（重新加载到`{ first }`）打开第一页，而不是通过"没有结束"的每一行：要求的页面大小是
  示。 **它对命名查询的开销**是在`more`加载每一行之后的分页列表，任何列表都可能达到的状态:
  它的第一次运行读取每个匹配的行（`LIMIT -1`，就像运行到结束一样）；提交跟随其写入的行
  by key（每个写入行一个键控语句，从不包括列表的长度）；一个不命名行或更多写入行的写入
  在一个比下面需要的步骤（`max(8, rows / 8)`，"一个读取，一个窗口"下面），运行它整个，因为它运行任何
  窗户穿过它的末端。 它的内存是它保存的每一行（存储，键控和解码）：大约0.5kib一行两个或
  三列读取（`benchmarks.md`，"有序源上的列表"：479.5KiB1,000行的列表，106.8KiB150
  行），更多的是更宽的行;它的命名查询有一个计划测试，就像每个命名查询一样（第10节）。 在订购
  成员它保存对提供程序行的引用（或者，使用`project`，它自己的投影）。 实时查询保留其
  必需的`first`：它在每个可以改变它的提交上再次运行，而绑定是保持这种便宜的原因。
-**一个读取，一个窗口**（`store/window.ts`）：它的第一次运行读取`first + 1`行。 写入表的提交
  查询使用遵循其写入的行：每个写入的行，查询自己的语句仅限于它对的行
  使用（`ReadPlan.paired`：`t.key = ?`，或连接的列，通过结束，没有顺序），应用于
  窗口有拼接；没有删除或更新窗口外没有使用的列，没有一行
  另一个桶。 在事务中写入两次的密钥被问一次：数据库说写入留下了什么。 成本
  每写入行：一个键控语句返回其配对行，而不是列表的长度。 没有行的写
  （`updateWhere`，`deleteWhere`，主机数据），一个没有键或不稳定的配对，一个与
  超过8行（语句读取最多9，`PAIRED_ROWS`），或更多的写入行在一个步骤比
  `max(8, rows / 8)`运行窗口通过它的结束，而不是（它的所有行，没有限制）。 这两个数字没有上限
  （经过他们的窗口是完整的，正确的）：他们是下面停止支付的地方。 键控报表成本
  关于商店中3到5行的运行成本（每行6列为0.73到0.77）,
  `bound-limit.ts`，ERNDL-1297;2.0μs对约0.4μs一行较窄的表，ERNDL-1177第7轮，少
  语句的编译它的运行然后支付），并且一个列表的运行也解码和扩散它的每一行;所以一个步骤
  跟随窗口的八分之一行，以及与许多行配对的写入行（许多行连接的伙伴行）
  没有几行的键控变化。
-**只触摸更改的行(D61,ERNDL-1177)**(`store/window-rows.ts`):
  -**行和拼接。**窗口按查询的顺序、按键和每个与in对的值保持其行
    另一张桌子。 写入行更改的行是通过键（它的键的行，或与它的对）找到的，它们的
    按顺序进行二进制搜索，更改是一个拼接列表（在一个地方：取出的行，
    行放入）。 一个运行（第一页，一个还原，一个回退）读取整个，列表解码和扩散整个；
    `more`的负载将其行追加为一个拼接。
  -**什么拼接改变。**采用的行映射（通过键，在采用时）；提交索引文件的键
    窗口（放入的键被归档；被采用的接头取出的键被取消，除非视图仍然保留,
    该小组还没有被采纳，有他们;当该小组被采纳或被采纳时，一个小组自己对它所触及的钥匙的看法就会消失。
    删除）;列表的解码行（只有放入的行被解码;取出的行离开它们）;和
    列表的框架：在拼接中，它取出并放回的键行保持相对于每个键的顺序
    其他停留在他们所处的位置（最多这样的行：最长的增加运行，拼接的k行为O（k log k）），每个
    在`["rows", i]`作为自己的diff发送（当它解码到同一行时没有任何内容）;其他行取出并放入
    在（行走了，新行，移动过去的那些停留的行）是拼接，`["p", ["rows"], at, removed,
    rows]`。 没有全值差异。
  -**一个O(n)项(D70)。**每个列表和提交批处理运行的行数组和值的行数组是每个
    新数组的一个平面副本（从不每行：无论拼接如何，一个副本）。 值是一个JSON数组。
    读者保留（按照惯例不可变：手表的`before`，持有旧值的读者）;删除副本将
    更改列表的值类型，API更改。 测量（`test/bench/list-heap.ts`，`benchmarks.md`"通过
    一端"）：每个列表和提交每1,000个加载行3到4.5个（一个列表：每10,000个加载行63个消息,
    50时34μs;10,000的35列表：1.7ms）。
  -**提交组。**组的后一步在组的前一步离开时读取窗口：它们的更改
    放置在组之前的行上，与组的后端事务保持一致，因此所采用的行只会更改
    当一个运行被采用（按提交顺序）时，一个回滚组的更改被删除，一个被拒绝的步骤
    运行一次释放。
  -**什么名单保持。**它的值，当它有一个窗口时，它的值来自的行：一个失败的列表
    或者切换让它从窗口（它的行，它们的解码，它的提供者的查询），并保持它的
    最后一个值。
-**`more`**要求窗口在其末尾后面的`first`行，并在列表显示它所要求的行（或
  切换到其他参数或结束）。
  -**谁的要求。**当`more`被调用时，请求列表读取（或即将读取）的窗口，而不是当
    一个较早的调用的负载完成：a上的两个调用是a的，无论列表读取到什么。 它属于阅读它
    被问及（`host/list-requests.ts`），并居住在读取的注册和窗口（一个绑定
    更改，在迁移运行时保存的表：下一个窗口与它一起打开）：相同的新窗口
    读取（更改的绑定，以相同的查询和顺序重新启动的提供程序）接管它并首次运行
    每个这样的请求读取一个第一页和一个页面，另一个读取的窗口将其删除，并且在提供程序时询问
    重新启动（没有继承者绑定）是继承者的，无论它读取什么。 请求显示的窗口
    当它显示它的行时，一切都被采取（没有加载：队列中没有转弯）。
  -**它在写作中的地位是它的呼唤。**在商店的提交队列中，提交之间的负载
    （`ChordStore.inLine`），把它，排队在它被要求的点。 最后排队的窗口的负载需要它。
    在该加载（提交，系列，导出，重播，发件箱开关，另一个加载）之后没有任何东西排队。
    转弯还没有到来;否则它自己的负载就排队了。 所以两个没有排队的电话共享一个
    加载和一个帧；在提交排队后询问的请求在提交后读取；在加载时询问
    读取是在任何提交排队之前读取的。 加载在每个提交在被采用之前排队之后运行，所以它
    扩展数据库的行，在读取和采用之间没有提交（它作为提交等待
    does，也在持有队列的导出后面）;它只读取它所接受的请求的末尾后面的行,
    和一个见证，附加到窗口的行。 提交的步骤只接受没有排队加载的请求
    （在窗口的第一个加载读取时询问，或者在列表失败时运行的加载留下）：一个带有
    排队的负载是负载的，在其位置读取（步骤跟随窗口，或通过之前的请求运行它
    那个负载的）。 加载和提交在保持顺序后排队：一个回合开始一个新的提交组。
    一个例外：一个请求携带到一个新窗口（一个绑定更改，一个提供程序重新启动与相同的查询和
    顺序）在该窗口的第一次运行中被读取，无论它落在哪里（在请求之前的新窗口的提交运行
    负载包括）：交换机再次读取目标，从列表的末尾保留。
  -**第一次加载。**窗口的第一次加载（第一页，通过保持端进行还原）不会扩展任何内容并在外面运行
    队列，就像其他读取一样：直到它有一个结果，窗口表上的每个提交都会运行窗口，并且
    run的采用会丢弃在它之前读取的负载;在它读取时询问的请求在它之后加载。
  -**当列表失败**当调用等待时（失败的运行或加载，映射无法读取的行，一个新的目标
    失败的第一次运行，（提供者拒绝），调用拒绝与失败和它的请求停留。 该
    为失败拒绝的调用排队的加载在列表保持失败时不采取任何措施，并且仍然复盖它们的
    请求；一个提交的运行，在轮到他们之前治愈列表，让他们在他们的地方阅读（所以失败和它的
    治疗提交在一个提交组或两个提交组中给出相同的列表：一个组的后一步不能知道前一步的
    采用将失败）。 当这些负载被挂起时询问的请求会得到自己的负载（它从不加入
    暂停一个）;一旦一个heal恢复它们，最后排队的负载再次接受下一个请求（D77的规则）。 一个请求
    没有排队的负载复盖是下一个提交的运行，或者在失败后询问的请求的负载，这需要它
    也是（一个`more`在一个被拒绝后加载两个页面）。 对具有结束的失败列表的调用也要求（拒绝
    只有当列表仍然失败时，它的页面才会显示）；一个没有结束的失败列表上的一个立即拒绝
    什么也不问。
  -**检查点。**对象保持的结尾和它所服务的请求是一个检查点，一旦列表就被取走
    显示行（无法映射行的页面也不会移动）。 一个窗口的负载与它结束，也当它
    提供程序退出（其查询的关闭）：延迟失败的负载被中止，存储没有失败。
-**参数并重新启动：**其他参数（规范JSON）或其他顺序打开第一页；持有者看到
  旧值，直到它运行，然后一帧。 该对象在其尝试中按其名称保留每个列表的结尾
  （`ChordObject.listMemory`，带有表，顺序和参数，它是一个位置）：列表对象的重新启动,
  它的提供程序，或更改列集的绑定查询名称通过保持结束打开窗口,
  确切地说，并在一个帧中切换（在这样的切换挂起或提供程序重新启动时调用的`more`）。
  并在列表接下来显示的行后面加载）。 保留的结尾按列表读取器获得的路径命名命名查询
  它通过，三个字段逐一比较：提供程序对象，引用的`queries`成员（none for an
  对象自己的查询在那里读取）和查询的名称;通过一个facade，facade及其成员。 的另一个查询
  相同的表，顺序和参数，另一个成员暴露相同的声明（门面和所有者的
  包含），打开第一页;声明重新排序保留它。 失败的运行会使列表失败，直到运行成功，并且
  该运行读取最后一个良好运行离开窗口的位置（它的结束和它采取的请求）：没有加载行
  留下失败;参数构建器拒绝失败，直到参数再次构建。
- 每个屏幕一个列表对象（一个远程对象与屏幕自己的id在其params）；一个重新持有发送它的一切
  上膛了。 键控文档的键仍然没有实时列表。 多个命名查询的列表合并为一个,
  和同一目标（ERNDL-1176）的读者共享的窗口结转
  (`slices.md`)。

**列表在一个有序的来源**(ERNDL-1317;decisions.md "有序源列表";`host/ordered-source.ts`,
`ordered-member.ts`，`ordered-window.ts`，`ordered-list.ts`，`sorted-splices.ts`;读整：ERDL-1411)。 问题:
内存中的行（事物层的访问索引：谁看到什么，在那里计算）不能是命名查询，并且
通过SQL对索引的id进行分页会在可见集的每次更改时重新启动每个窗口（x-lists'bench：150
在一次读取授予后，将行加载回50个；30个SQL重新启动30个屏幕），而列表的第二个实现
在索引中会复制下面的每个规则。 所以Chord列表读取有序成员（分页或整体:
`self.list("things", rows)`):

```ts
export const ThingRows = ordered(ThingRow, { key: ["thing"], order: ["hidden", "name"] });
export const ThingsSource = local("things.things-source", { version: 1, params: { workspace: str(), caller: str() },
  members: { rows: ThingRows } });
host.serve(ThingsSource, (params, self) => ({
  rows: self.ordered((observer, ctx) => index.source(params, observer, ctx)),
}));
// the index: after a change, the new sorted array and the ops on the one before
observer.advance({ kind: "value", value: after, ops: sortedSplices(before, after, ThingRows), retired: false }, ctx);
host.serve(ThingsList, ({ workspace, view }, principal, _admitted, self) => {
  const list = self.list("things", self.get(ThingsSource, { workspace, caller: keyOf(principal) }).rows, { first: 50 });
  return { list: list.value, more: (ctx) => list.more(ctx) };
});
```

-**来源**（`self.ordered(attach)`）：`attach`有`self.follow`的形状，一个`FollowAttach`与
  附件`{ value, detach }`（`undefined`：缺席），它的值在成员的顺序中的每一行（不可变的
  约定，或拼接到位：下面），每个改变一个`WatchCall`，其ops是该数组上的Chord ops（其
  `retired`标志被忽略：有序成员是没有文档）。 **需求**（作为ERNDL-1242的读者）：它附加在
  第一个列表窗口打开后的微掩码（一个列表只在随后读取；在窗口的批处理之外，由于
  运行时可能会调用Chord），当一个窗口仍然读取它时（一个窗口在一个回合中打开和关闭。
  什么都没有，并且源再次空闲：稍后打开一个窗口附加它），并在最后一个之后分离一个微掩码
  窗口关闭,如果没有打开,同时;分离它保持没有行. 一个提供程序对象成员上的每个列表
  （具有相等参数的屏幕）共享一个附件;每个列表都有自己的窗口。 正在运行的批处理内的调用（a
  提供者（在商店的提交步骤中）在那里应用，在下一个微掩码上的一个批处理之外的调用
  （作为`self.follow`的）;应用它会告诉该批处理的采用阶段中的每个窗口，因此每个列表的框架都在
  承诺。 **每个源一个规则，在其声明中决定：**一个普通源（`self.ordered(attach)`）如上:
  不可变数组，在批处理之外进行的调用一起应用在下一个微掩码上，没有拼接到位。 A
  源在所有者的值（`self.ordered(attach, { project })`，下面）适用**每次**调用一次：
  运行批处理，或在自己的提交（`batch.within`）之外运行批处理，从不排队。 所以每个调用都是针对
  数组和投影在调用时：它的所有者可以将它的数组拼接在适当的位置，递一个新的数组（
  重建，整体，脱离提交路径），然后将一个拼接在适当的位置，并在后一批中告诉一个标记是
  永远不要读入先前的电话。 从缓存提要中可以看出，在提交的批处理中，它的帧是提交的;
  一个外部的呼叫是它自己的一个框架. 无论哪种方式，所有者都不会更改它作为op的值传递的数组
  （窗户保持它们给定）。 附件的呼叫不算数；附件前的呼叫
  仅解决最后一个计数，并且一旦附件解决，失败或被放弃，就被放弃。 **失败：**a
  `failed`调用失败源（windows列表的最后一行失败，等待的`more`调用拒绝）,
  每个失败事件报告一次`follow_failed { object, error }`;它的下一个值治愈它，整体。 **报告
  一旦应用了失败的调用：**有序源的`follow_failed`，以及列表的`query_failed`
  成员，在微掩码上到达`onError`，在失败的调用应用于每个窗口之后。 报告的处理程序可以
  立即更正运行时（删除投影无法读取的记录，提供回退值，再次失败）：
  然后调用是普通的调用，每个调用都以自己的权利应用于数组和它的调用发现的投影
  他们，从来没有在失败的中间，这将复盖他们;他们之间的每一个失败事件都是
  报告。 成本是每个报告一个微任务，每个值没有。 在附件解析之前进行的`failed`调用是
  留的附件的相同失败（其下一个值治愈它）。 抛出、拒绝或回答的附件
  `undefined`，以及一个结束观察者`failed`的运行时，以同样的方式失败，并在跟进后再次附加
  当窗口打开时，退避（1s加倍到60S，`nextDelay`）；成员失败，对象保持活动状态。 `end({
  kind: "ended" })`是该附件的最终结果：当列表读取它们时，它的行会保留，一旦没有源
  让他们走，下一个窗口再次连接。 这次尝试的结束使它分离并关闭了它的窗户. 一个
  附件的观察者及其未决结算仅通过附件的 token 到达源，该 token
  当它让附件离开时，源会削减：一个保持旧观察者的运行时，或者一个仍然挂起的附加，保持没有
  源（被取代的提供程序的源在其附加时被收集），并且延迟的附件被分离一次,
  报告了它的错误。 抛出的`detach`也在微掩码上报告（`follow_failed`），因此在失败后
  这结束了它的依恋。
-**窗口遵循的操作：**顶层按升序拼接`["p", [], at, removed, rows]`（每个在或之后
  之前放入的行）是便宜的路径，由源读取一次作为之前行的拼接
  （`ascendingSplices`：一个通过ops，无论窗口的数量如何）：触摸的拼接（一个从哪里开始
  前行中停止的那个）被读取为一个，当一个op时，其放入的行是op自己的数组
  带来了他们，其他新行的一个切片（他们站在一起，一旦整个变化读作拼接,
  所以一个回退到整行的变化复制none），一个没有改变任何东西的拼接被丢弃;所以两个拼接a
  窗口视图在它们之间有一个不变的行，运行单行操作需要花费一个拼接。 任何其他ops`["r",
  value]`, a move, `s`一整行，行内操作，拼接乱序）使每个窗口从新的
  值（通过它的结尾的行：一个二进制搜索和一个切片，然后列表的框架它的行的差异：O（窗口））。
  没有检查提供者的顺序：乱序的行是提供者的错误，因为任何值都是其提供者的。
  **`sortedSplices(before, after, ordered)`**给出了一个提供程序，它通过合并步行在这些ops中重新计算其行,
  O(before+after):一个键在同一个地方的行等于它的行before(`sameJson`)被放回`after`作为
  `before`的对象（`after`是调用者的新数组，交给），所以它什么也不发送；一个改变的是
  一排，一排。 知道更改内容（索引的增量源）的提供程序会写入拼接
  本身。
-**在所有者的值**(ERNDL-1381):`self.ordered(attach, { project })`. 数组保存任何值（所有者的
  缓存的记录，视图对它们的引用），`project(value)`使成员的一行（其声明的模式）:
  订单字段和密钥）。 读者看到的成员如初（`self.list`，`more`，保持结束，`moreAfter`）。 Ops接头
  值；windows项目。 所有者的规则：数组按其值当前投影的顺序排列（
  成员声明的顺序），以及任何改变值的投影（标记，字段）的东西都被告知为
  同一批次中的值（输出，并返回其位置）：Chord永远不会再次投射未被告知的值。 一招
  被认为是上升的拼接：一个向上移动的值首先在它的新位置进入，然后在它的后面（`["p", [], to, 0,
  [value]]`, `applying`), 一个先向下移动，然后在;"出，然后在"对于向上移动是没有的
  升序拼接，每个窗口都读取整个数组（示例92：8个投影，用于花费1的移动）。 该
  观察者的调用是由值（`OrderedValueCall<V>`：`V`s的拼接和整个替换；JSON）键入的
  投影后），勾选：`V`来自附件的声明类型，内联写的附件注释
  它的返回类型或`project`的参数（观察者的`V`不是从它的使用中推断出来的）。 没有`compare`的
  两个值：一个窗口比较一个值和它的结尾，一个成员的订单字段的位置（在重新启动时保持为
  数据，背后没有价值），而价值与价值的比较不能服务于一个持续的结束，将比较一个旧的
  用现在的标记记录. 所以一个窗口在进入窗口时投射一个值（它的第一个值，一个
  变化，一个`more`），除了只比较一个和它的末端：第一个值超过它，用于拼接到达过去
  它的最后一行，以及通过保持结束（一个完整的值：第一个值，一个值后的值）进行二进制搜索的探针
  失败，重新启动，没有拼接的ops），O（log n）。 计算为每个被制造（一个也抛出）:
  `chord.ordered.projected`。 每个值都没有缓存任何内容：一个窗口保存其自己行的投影，每个窗口都列出其
  own（一个视图的两个屏幕投影其第一行两次）;进行比较的投影一次比较。 A
  没有函数或抛出的`project`是列表自己的行生成代码失败，作为SQL列表的映射，
  抛出一个加载的行：窗口没有任何变化，它的列表在最后一行失败并报告它
  （`query_failed`，每个失败事件一次，在一个微任务上：上面），一个它填充的`more`拒绝（它的请求
  保持），而下一个值治愈它，采取整体。 源自身的故障保持源的：报告一次
  `follow_failed`，它的列表安静。
-**在一个变化的输入**(ERDL-1399):`self.ordered(over, attach)`和`self.ordered(over, attach, { project })`.
  问题：搜索列表（人员选择器，搜索要链接的事物）是每个打开的选择器的一个列表对象。
  行取决于键入的内容;每次击键的列表对象将重新打开每次保持，并手动切换
  附件（缓冲新源的调用，删除旧源的调用，重叠搜索的守卫，页面
  窗口旁边的计数器）是对手工重建的不断变化的源的跟踪，其窗口永远不会重新启动（之后
  加载了72行，搜索的51行被判断为旧结束：`moreAfter`假，其余不可达）。 所以
  输入是源的：`over`是尝试的可写，`attach(input, observer, ctx)`附加值
  它成立，一个方法设置它。
  ```ts
  host.serve(PickerRows, (params, self) => {
    const typed = self.writable("");
    return {
      rows: self.ordered(typed, (query, observer, ctx) => directory.attach(params, query, observer, ctx)),
      search: async (query) => { typed.set(query); return null; },
    };
  });
  // the list object is unchanged: self.list("rows", self.get(PickerRows, params).rows, { first: 50 })
  ```
  每个新值（按标识）是另一个输入，其他行。 源是其尝试的可写入的依赖
  生命：一个改变它的批处理标记了源，它将稍后的微掩码与其值（a，B，a in one）进行协调
  批处理不改变任何内容），并且在该批处理中读取当前附件的调用或结算值（a
  移动的输入首先重新启动源：该调用不算数），就像在
  和解（或抛出它的调用），和一个`more`（在搜索后立即询问，在同一回合中，它读取新的
  输入）。 重新启动让附件消失（它的 token 削减：它的调用和延迟的结算没有达到任何效果；分离
  在微掩码上，在下一个附加开始之前;一个仍然附加在解析时被分离，从未显示），下降
  行，失败，排队的调用和退避，告诉一个批处理中的每个窗口再次启动
  （`sourceRestarted`），并在下一个微掩码上附加新的输入，同时一个窗口读取它（`chord.ordered.attaches
  { reason: "input" }`;空闲，直到窗口打开为止没有任何附加）。 再次开始的窗口是在一个窗口上打开的窗口。
  第一页：没有行，没有结束，没有失败;它的列表将其移动到新的读取（`OrderedRead.input`：每个输入的 token
  源，在其声明和每次更改时进行，不捕获任何值），因此请求
  在drop之前输入（他们的调用继续进行，作为SQL列表的其他参数），同时询问的`more`是
  新输入的第一个值。 列表显示其行，直到那时，并在一个帧中切换，一个替换;
  新输入的附件失败了它的最后一行（作为一个失败的第一次运行与新的参数），它的重试治愈它
  在第一页。 一个保持的结束是它的输入的一个位置：列表的对象的后继者通过它打开，而
  源的输入是相同的，否则第一页。 **输入是提供者尝试的**（可写）：提供者的
  重新启动使另一个输入，无论它的值是什么，所以它的列表打开可写的初始值的第一页（a）
  搜索的页面在保持状态时再次发送搜索）；没有输入的源保持其列表的结束
  跨越提供商的重新启动。 一个暂停的列表会删除它的请求，并且不保留它所读取的内容（没有旧的输入是
  别针）。 `over`是一个仅可写的，在声明和暂存时检查（插件代码捆绑而没有类型
  检查）：注册表值的新值主要是相同行的新运行时，它应该保持列表的结尾，而不是
  而不是重新开始。 实施例96.
-**窗口**（每个列表一个，`ordered-window.ts`）：从订单开始到结束的源行，a
  位置（有效顺序的结束行的值，`OrderedEnd`），或没有的所有行。 一整份名单
  窗口（`self.list(name, ref.rows)`，上面的"列表"）是后者的第一个值：它的第一页是每一行
  源有，它永远不会设置一个结束，每个拼接到达它，所以行在前面，之间和后面连接;它是
  要求没有页面。 否则，第一个值是第一页（`first`行，当更多行时，它们的最后一页结束
  跟随）或者，通过一个保持端打开，通过它的行完全（二进制搜索；保持端是窗口的端
  从一开始，也是当它的第一个值没有出现或失败时）；然后请求的页面继续进行，所有的
  一次（通过它们计数，一个切片：一个复制任何页数；每个请求服务，也通过
  源的结束）。 **一个变化：**源的拼接被走到新的行，排序，仍然可以到达
  窗口：步行停止在窗口行后面没有剪接的一个不变的行（以后的每一行排序）
  在它之后，经过结束），或者在一个放在结束之后的行中，一旦没有以后的拼接可以取出一个窗口行（一个删除
  穿过末端的拼接可以让它停止的地方仍然到达窗口：`b, c`从`a b | c d`和`aa`进入
  其中加入了`c`)。 每个拼接被剪切到窗口（它在窗口长度之前取出的行；行
  它放在结束时或之前，一个排序的运行，所以它的前面;窗口行后面的拼接将它们放在它的
  在一个拼接中，它取出并放回一个键的行，以保持它们的顺序发送它们自己的差异
  `["rows", i]`（SQL列表的规则，`list-ops.ts`）;当拼接到达窗口时，窗口的行是一个平面副本（
  一个O（n）术语，上面的"列表"），否则：窗口外的变化不会走任何窗口行，最多花费两个
  拼接访问和最多一行比较：无操作，单次运行或完全落后于
  窗口（两个在它的长度上运行，另一个在它后面），什么也不复制，什么也不发送（最多`["s",
  ["moreAfter"], v]`). **`moreAfter` is exact:** rows follow the window's rows in the source now. **`more`**取
  `first`行结束后从源的当前行在其调用，在一批自己的（`batch.within`），
  结束移动到最后一个，或者当没有跟随时消失（也没有后面的行：稍后到达的行然后连接）;
  没有负载，所以它在提交中的位置是它的调用（对于SQL列表的`more`，上面的"列表"）
  建设，一转两个电话是两页。
-**列表**（`ordered-list.ts`）在读取器读取时读取（`query-reader.ts`的`Reader`，通用于它读取的内容:
  命名查询的`GivenQuery`，有序成员的`GivenOrdered`，没有参数）：在激活时需要
  一些东西跟随它，武装，暂停并恢复为命名查询的列表，在其尝试结束时关闭。 其参考的
  成员（`ReferenceOrdered`）通过绑定到服务实例的源（`resolveOrdered`，D125的
  状态：源，一个没有服务的间隙，一个失败），以及它的对象的另一个活实例（一个提供者的
  重新启动）移动它：列表读取继任者的来源。 列表读取的内容（提供程序对象，成员，其
  order）在成员解析时命名，其引用绑定。 **生命周期**（它读取的内容失败，
  退休，暂停，尝试结束，等待`more`，保持结束）是每个列表的，`list-lifecycle.ts`的
  `ListLifecycle`，与SQL列表（D241）共享。 当其源的尝试结束时，列表就会离开该窗口，并且
  所以来源和它的提供者，保持它的价值，它的保持结束和它的请求：一个`more`在差距中问的是
  继任者的;暂停结束间隙（其`more`回答`null`）。 **请求**（`ListRequests`，其`ReadKey` an
  `OrderedRead`:provider,member,effective order,the source's input):a `more` asked while no window can read it
  （窗口的源附加或重新开始一个新的输入，提供程序重新启动的间隙）是下一个窗口的
  相同的读取，当它有行时，每个请求一页。
  **Failure**（它的源代码，或为其中一行抛出的`project`）：列表在最后一行失败;一个`more`
  在它与一个结束拒绝与失败和它的页面被读取在治疗它的值，一个没有结束（或
  没有窗口：它的路径失败）立即拒绝，什么也不问，因为SQL列表的;暂停列表的`more`回答
  `null`（没有人跟随的列表没有窗口）。 **保持结束：**`ChordObject.listMemory`保持`{ read, end }`由
  列表的名称（标记的`KeptEnd`）；列表的对象的后继者，以及读取提供者后继者的列表，打开
  完全通过它;另一个提供者，成员，订单或输入打开第一页;暂停列表将其删除（没有任何内容
  跟随它，所以它不保留它所读的内容）。 提供者的继任者在列表移动到它时附加，一旦它
  是活的(没有对象级预附加):列表同时显示它们的行,并在一个帧中切换.
-**成本：**每次更改一次在源处传递其操作，每次运行几个操作带来的新行的一个切片
  （一旦更改读取为拼接：回退到整行的更改不会复制任何;每个窗口共享）;
  每个列表，到达它的窗口的拼接，最多两个，一个在它的长度和第一个过去它（一个
  每行的比较放在最后，第一行的比较超过它），当一个比较时，它的行的一个平面副本;
  对于外部的更改，最多两次拼接访问和最多一行比较：没有一个没有操作，一个单一的
  完全在窗口后面运行或更改；每个`more`一个窗口的行副本和一个源的切片；每个
  打开列出其窗口的行（对源行的引用，与提供程序共享；在所有者的值上，
  它的行的投影，它自己的）和它的末端。 整个列表的窗口包含源的每一行和每一个更改
  到达它：每更改源的行，它的行的一个平面副本（上面的一个O（n）术语，"列表"，大约3到
  每1000行4.5μs）。 使用`project`，每个值进入一个窗口的投影，每个与结束的比较（
  首先在一个剪接处通过它到达窗口的最后一行）和每个通过一个保持端搜索的探针。 没有商店,
  没有SQL，没有键的索引。 测量：`benchmarks.md`，"在有序源上列出"。

### 跟随成员和需求(ERNDL-1242;决定138,141;ERNDL-1180的选择C)

问题：列表成员及其后面的读取运行并跨越了引用的每个持有者的链接，也是一个
这从来都不看。 例子：一个Agent人拿着一个笔记本只打电话给`add`；安娜的页面打开了，1000个笔记
written ran在服务器上运行了2,000个列表，向Agent的主机发送了大约296KB，并将其未读列表增长到1,049行。
规则：跟随成员（`listOf`，`whileFollowed`，第5节）仅在跟随它的时候运行。

-**追随者。**每个JSON源都会计算它之后的内容：它的watch，它的订阅者（对链接的保留，
  引用的成员传递一个watch），一个持有的声明跟随集和一个引用的跟随租约（`follow`,
  `followMembers`，第7节）以及代表某人遵循它的来源。 每个JSON后面都有一个派生函数
  它读取的源（它释放了它们，并且在失败时打开的watch的最后一个好的价值将从什么时候开始
  没有任何东西跟随它）;引用的成员跟随它绑定到的实例成员（移动移动跟随）;a
  读者在阅读时遵循其论点的来源；承认遵循其决定的生命（a）
  对一个没有价值的后续成员的决定，保留最后的决定）。 只需0元1元更改行程(一
  admission的决定只有当它得到了一个参考与跟随成员的合同遵循:任何其他如下
  没有）。 在具有followed成员的版本中，对象遵循其普通成员和读者（自己的查询
  包括在内）没有跟随成员单独读取尝试的生命（第6节），所以所有没有标记的东西都像以前一样运行。 A
  没有跟随成员的版本什么也不跟随，没有读者（决定"跟随成员"，支付没有
  根据第138号决定的规则（下文），它的任何内容都不能达到一个列表或一个被遵循的
  成员。
-**可用性是源状态的一部分。**源的开始是一个值，一个失败（它的最后一个好值）或
  `none`：没有值，因为没有任何东西跟随它或者它还没有运行（`valueless`要求`none`，没有任何东西被抛出到
  找出）。 框架来源，派生和参考成员保留他们的watch没有，价值或失败
  他们被告知：第一个失败（none→failed）到达每个等待第一个结果的订阅者（watch等待
  要打开唤醒并继续等待：没有最后一个值的失败是什么开始），一个值后的失败是
  告诉一次，失败后的失败不是;下一个值是`[["r", value]]`。 一个派生
  在一个没有值的源上是`none`本身（没有报告）；一个引用成员，其后面的成员得到或
  仅由它的追随者失去它的价值就标志着它的派生。
-**读者暂停。**一个读者的来源（一个`self.liveQuery`，一个`self.count`，一个`self.list`，并在一个版本与
  跟随（所有者自己的`self.query`）通过其激活后的尝试武装：在其激活后的微掩码
  追随者改变了（在改变他们的批次或交付之外），它在跟随它的东西时读取（一次运行,
  它的第一个值`[["r", value]]`到它的watch），否则它在自己的一批中暂停：它的共享读取让
  它（最后一个读者关闭读取，这留下了商店的索引和提交索引），一个列表关闭其窗口,
  删除其请求（等待的`more`回答`null`）和其对象的保持结束（密封尝试的列表离开结束
  到它的继任者），并且源回到`none`，它的值或失败消失了，并且在它上面标记了派生物。 A
  暂停的读者既不遵循也不计算其参数（其来源不再标记它），并忘记
  它读取的参数;它在恢复时重新读取它们。 读取在计算之前忘记最后读取的参数
  他们，所以失败的论点和回来的一样是一个举动。 一个取消关注和一个跟随在一个回合保持阅读. 一个读者
  是`declared`，`opening`（它的尝试等待它），`reading`，`paused`，`waiting`（其次，它还不能读取:
  读取一个没有值的跟随成员的参数，一个尚未绑定的路径，一个失败的目标；一个移动尝试
  再次）或`closed`;从读取，等待或打开暂停总是腾出其源。 无论是等待还是失败
  是由它停止的地方决定的（D125：只有一个未解析的路径是一个缺口），而不是由错误的代码决定的：一个活的提供者的
  抛出或提供程序拒绝的参数的构建器，使其成员失败（或者，在激活时打开，打破
  尝试）它抛出的任何东西；读取一个没有值的跟随成员的参数（一个引用的成员，
  在激活和入场时（它们的第一个值会移动读者）都在等待
  并唤醒其尝试）。 无法计算的参数由失败的来源决定，然后返回
  通过传递它的派生，从不通过它的类：依赖的失败（引用的成员，更早的
  read，一个注册表值）被等待，参数一旦愈合就会移动;参数自己的派生抛出，或
  在附加之前遵循源读取（`invalid`，命名规则：尝试等待时它将没有值）,
  是读者自己的代码。 拥有者自己的`self.query`
  当有东西跟随它时，版本在读取器步骤加载（第一个加载失败失败
  激活`broken`，如前），否则当遵循。
-**对象级需求。**一个对象按其当前版本的跟随成员计算要求它的持有者：
  引用其成员源跟随的东西，持有其消费者跟随它（绑定或等待发送其
  `bound`），每个拥有成员平原的旧版本的持有者（§27：该版本的承诺，为持有者的
  生命），以及每一个持有声明成员的引用（第7节，"持有的跟随集"：它跟随它的
  生）。 对象运行的任何尝试都遵循成员的源，而其计数高于0：重新启动的后继者
  打开它的持有者在移动之前读取的内容（等待窗口插槽保持列表的加载结束），然后放手
  当最后一个持有者离开时，也在它激活的时候：一个没有任何跟随的读取不再被等待，一个自己的查询
  包括第一个负载（报告它仍然遇到的故障），以及它的持有者在读取步骤中放弃的读取器
  让我们也放弃它的参数，所以一个只有那些参数阅读的读者会放弃它;一个检查被放弃
  在drop本身（而不是当drop到达其等待时），然后打开没有进一步的阅读器并安装没有唤醒（呼叫
  门后面继续）。 该等较旧版本的持有人，以及在第7条的一般情况下，其持有声明的持有人
  成员，是水合一旦这些成员有他们的第一个结果：直到那时它的参考显示`loading`
  （`ref.state`，getters，声明它的对象的依赖关系）和保持不发送`bound`;它的事件
  成员在实例上线时点击实例，然后从计数器（之前发出的任何内容都不会重播）。 等待
  该结果观察成员（作为依赖者）并没有遵循任何内容，因此取消的getter同时离开
  没有跟随者的成员。
-**一个没有任何东西可以在**开始watch的来源(ERDL-1797;decisions.md "watch等待通过第一次失败"）。
  问题：第一次运行失败的列表使`watch`拒绝，UI绑定接受了"不再更改"的拒绝:
  它从未显示列表的恢复或之后的任何更改，并且，当它是列表的唯一追随者时，列表
  停顿了一下，从未重试过。 拒绝不能告诉故障源从结束恢复，所以等待是
  `watch`'s.`watch`在一个开始是`none`的源上（一个暂停的阅读器，一个派生的，一个引用的或副本的
  跟随成员）或没有最后一个好值的失败（第一次运行失败，成员失败或未授予
  参考之前看到一个值）跟随它，直到一个watch可以开始：一个值，或一个值后的失败，然后打开
  有(`openWhenValued`)。 在等待通过之前的失败，因为引用的第一个值是
  （`firstValues`）：源在跟随时自行恢复（派生重新计算，列表的源再次附加
  在退避之后，稍后的绑定将成员带回来），而等待的跟随是保持它跟随的东西。
  -**什么唤醒它：**源的每一帧（一个值，一个失败），它的结束，和`Subscriber.recheck`。 失败
    失败后不发送任何调用，所以当它的订阅者被告知没有最后一个值的失败时，批处理给出了
    它是一个（一个批次中的一个值和一个失败，一个派生读取中间批次，一个值后重新绑定到一个成员失败）,
    或者引用成员的移动使其结束（重新绑定到已结束的重新暴露的引用），源告诉其
    订阅者再次检查，只有等待的一个行动。 源的帧标记说哪种故障
    它的订户被告知，因此重复的失败，有最后一个值或没有，走没有订户。 什么都没有
    轮询：每个通道等待其中一个；当解析时，每个挂起的watch将删除一个等待订阅者,
    拒绝或中止。
  -**什么拒绝它：**上下文的中止，或源的结束，与结束的错误（`Source.ended`，每个
    可以从自己的状态结束答案的来源：其所有者，引用或尝试消失）。 参考人的成员
    拒绝引用结束（watch等待时发布的`released`），而不是成员自己的失败
    一个读保持;一个直接转发到结束引用的成员（重新曝光，也是链）拒绝与
    该引用立即结束，而具有保持值的引用仍然在其上打开（第7节）。 一个结束的派生
    来源是没有尽头的:它停留在它计算的东西上. 在提交或计算抛出中请求的watch
    `invalid/reentrant`在它等待之前。 一个`self.follow`源在附加之前监视它的`not_ready`在
    一次：附件之前的使用是激活顺序错误，而不是等待失败。
  -**什么一个UI显示同时：**一个UI绑定（`useWatch`，`watchStore`，`TuiScope.watch`）保持它的watch，而它的
    组件被安装（D5），并显示一旦它愈合的成员。 当它等待它的快照是`undefined`：只有一个
    成员的读取显示其失败（它抛出它）;`ref.state`是对象的状态，在这些情况下是`live`。 A
    在等待期间到达的失败不会推送到它，因为watch从一个值（`WatchHandle.value`是
    `T`)。 读取`.value`什么都不遵循：它抛出`not_ready`或失败。 可写的或注册表值的
    商店在没有watch的情况下跟踪它（决定"注册机构放弃重新加载的内容"）：在微任务中通知
    在给它的追随者打电话的批次之后（在它运行之前的批次折叠成一个通知：商店
    读取最新的），并在源结束时再次附加;同时注册表没有值（因此存储
    它失去了它的值后订阅（恢复），保持没有值：快照读取源
    （一旦值丢失，`undefined`），因此一个已退役的注册表值不被存储保存。 停止、中止或结束,
    订阅不保留任何内容，其返回的停止包括在内。
  -**本机源拒绝：**一个`NativeWatchable`的`watch`（一个可写的，一个注册表值）失败，没有最后一次
    值（其第一个`compose`抛出的注册表）与失败（所有者的决定）拒绝。 土生土长的人没有
    跟随它后面的成员，一个watch的跟随将运行，一个注册表的读者等待一个可用的值
    通过`host.registry`（正如`useRegistry`所做的那样）在他们观看之前。
  -**直接键控也打开拒绝：**`ref.member.watch(key, ctx)`和`ref.member.at(key).watch(ctx)`打开
    密钥的源立即（`openWatch`），并在没有任何开始时拒绝，就像文档句柄一样。 一个关键是
    在观看之前加载，但是通过版本映射读取较旧的读取器密钥，这可能会失败，没有
    最后一个值;作为成员重新公开的相同键是成员并等待。
-**激活计算源具有值的派生**；一个在跟随的成员上没有人跟随
  (`none`)在该成员具有值时进行计算。

### Watchables(owner,2026-10-21;log"Watchable and one watch API",W1-W4)

V2中没有`replicatedState`。 所有可观察的东西都是两种，共享一个生命周期:

```ts
interface Watchable<T extends JsonValue> {   // JSON only (no bytes); documents, derives, reference members, constant(v), Durable's views
  readonly value: T;
  watch(ctx: Context): Promise<WatchHandle<T>>;          // listener (call, ctx), call: WatchCall<T> (below)
}
interface NativeWatchable<T> {               // self.writable(initial) with set(), composed registry values
  readonly value: T;
  watch(ctx: Context): Promise<NativeWatchHandle<T>>;    // listener (call, ctx), call: NativeWatchCall<T>; a change is a new value (!==)
}
type WatchCall<T> =                          // owner, 2026-10-27: a recoverable failure is a call, the watch stays open
  | { kind: "value"; value: T; ops: Op[]; retired: boolean }
  | { kind: "failed"; error: unknown };
type NativeWatchCall<T> = { kind: "value"; value: T } | { kind: "failed"; error: unknown };
// const w = await notes.watch(ctx); send(w.value);
// w.start(async (call, ctx) => { if (call.kind === "failed") return showError(call.error); render(call.value); });
// … await w.stop();
```

-**失败是电话，watch只会永远结束（所有者，2026-10-27）：**失败并可以恢复的源（a
  派生谁的计算抛出，一个副本成员一个保留列表为失败，一个新绑定缺少的成员，一个注册表
  `compose`抛出，切片8）给它的watch一个`{ kind: "failed", error }`调用并保持它们打开;它的下一个好
  值以`[["r", value]]`的形式到达（与繁忙侦听器的失败折叠）。 **一个失去它的本地源
  值**后，它的追随者有一个（一个注册表，其供应商去了，或其最后一个好的组成退休,
  §17）给他们一个`failed`调用，也是在一个保持最后一个好值的失败之后，永远不会给一个永远不会的追随者
  有一个，而没有一个；它的下一个价值是交付任何它的身份。 本地watch
  `value`仍然保留它给出的最后一个值（它的类型是`T`）：一个必须不保留任何东西的追随者（UI存储）
  跟随没有watch（下面，"UI同时显示什么"）。 一个失败的派生重新计算每个
  后来它的来源的改变和重新绑定（自我修复）。 可恢复的失败也不会拒绝JSON源的
  `watch`：在源的第一个值等待它之前要求它（第11节，"一个没有任何东西可以启动的源
  观看"，这也说明了为什么当地人和直接键控打开拒绝）。 watch只有在什么都不能来的时候才会结束
  返回：它的所有者结束（`ended`），`stop()`或取消的上下文，抛出侦听器（`listener_error`）,
  `storage_failed`。 `self.on`
  不为失败调用处理程序：例程等待下一个好值（失败报告在哪里
  发生：用户的所有者每个故障事件报告`derive_failed { object, member?, error }`一次，第一个
  值后或创建后失败，而不是因为源失败而导致派生失败）。 `ref.state`留下
  对象的可达性（`loading | live | failed | ended`）的单独监视，具有相同的单词。 A
  随着绑定而消失的副本成员被保留，并以稍后的绑定返回；失败时它接受
  只有`[["r", value]]`。
-**watch手柄是Durable的，移入Chord**（Durable导入它们）：`watch()`原子地取电流
  值和缓冲区稍后提交;`start(listener)`安装一个侦听器;提交按顺序交付，异步
  侦听器等待；侦听器仍然忙于处理较早的帧，从
  **待处理队列**（所有者，2026-10-23）：ops保持原始状态，并通过叶索引（从路径到
  最后一个挂起的追加或原语集；该路径上的一个新的合并到它中；任何结构操作都会清除
  地图;`r`下降之前的一切）;过去10,000挂起的ops只保留"替换为当前值"（没有
  大小，文本或时间上限;没有折叠列表追加或修剪;ops仅来自Chord的跟踪器和
  `diffRevisions`，所以没有对手写ops的防御）。 `PendingOps`是Chord的共享增量代码。 该
  同一队列在其窗口已满时保存链接保持的操作(第3节). 本地：每个值按顺序，过去100个挂起的值与最新的（W4）调用。 Durable的
  事件流保持自己的队列（事件不是状态）;`stop()`是幂等的，丢弃挂起的帧，从不中止或等待正在运行的调用;`stop()`和
  `closed`返回结束，标记为`kind`(所有者,2026-10-27):`stopped`,`aborted`(其上下文中止),`ended`,
  `listener_error { error }`，`failed { error }`（最终失败;可恢复的是呼叫）。 Durable的同步
  观察者采取相同的形状：`advance(call, ctx)`，`end(end)`。
  **退休（所有者，2026-10-26，选项A;替换W2a的`[["r", null]]`框架和结束`retired`）：**一个
  Chord和Durable文档的机制，单例和键控。 watch跟随其文件的地址；
  退休是最后一个调用与`retired`标志（一个Chord文档：`initial()`与`[["r", initial()]]`，其中一个
  线副本适用;一个Durable文档：最后一个好的价值，没有ops）;watch继续，后来
  write提供新的化身为`[["r", value]]`。 watch以其所有者（Chord的对象）结束`ended`
  文档；对于Durable，任务文档的任务，在其退休调用之后，或Session）。 听众采取
  上下文前的一个对象（所有者，2026-10-26；自2026-10-27起标记）：`(call, ctx)`、`WatchCall`或
  `NativeWatchCall`。
  退休调用在退休后携带地址的值：`initial()`对于Chord文档，最后一个值
  （没有ops）对于一个Durable一个，它没有，而缺席。 看一个缺席的地址给出了`undefined`。 在电线上a
  `state`条目像失败的成员一样列出退休成员。 工厂中的每个密钥源`handle.at(key)`是每个密钥的单例：在激活时加载，`initial()`在不存在时可用作状态成员，派生源和`on`源（所有者，2026-10-26）。 A
  停止watch释放它持有的每个参考（W3）。
-**只有一个`Watchable<Json>`可以是一个合同状态成员**，按类型和当对象被服务时的一种检查
  （Q14）;一个`NativeWatchable`永远不能，即使持有JSON。 改变本机值不会通知任何人。 (活动
  成员也上了线:下面.)
-**发布（W1）：**提交步骤写入，采用（指针交换，Durable的触摸视图由id调度）和
  标记（脏派生；通过引用附加到每个触摸持有的批次和每个watch的队列）。 之后
  步骤，同步地，所有者的flush重新计算某人持有或观看的dirty（依赖顺序）,
  将每个触摸保留的一个条目编码为每个链接和源的一个`state`消息，队列监视回调。 A
  抛出派生只失败其成员;重入`self.tx`/`watch`/`release`/`get`/`hold`/`load`/`close`抛出
  `invalid/reentrant`;抛出的交付或刷新报告（`delivery_failed`），其他仍然运行。 该
  同样的边界运行没有存储seq的内存提交，`writable.set`，注册表更改和入站线
  批处理（`bound`或`state`消息在侦听器运行之前作为一个批处理应用）。 每台主机有**一个批次**,
  传递给它的源（没有模块级的单例）；一个肮脏的派生，没有人持有或监视它的懒散地重新计算
  下次阅读。
-**消费者：**watch和电线使用内部冲洗;应用程序代码使用watch;`self.on`是由
  对象（首先调用当前值，然后每次提交；Chord等待重新加载时正在运行的调用）；客户端
  在链接上获得有序的操作，当它们落后时，由提供者的待处理队列折叠（第3节）；重新持有
  获取新快照。

### 事件(决定"事件:消防和忘记会员",业主,2026-11-11)

折叠和窗口是正确的状态（一个缓慢的页面得到最新的值，从来没有积压）和错误的运动:
桨位置是时间上的样本，稍晚一点，插值需要时间周围的样本
它画画。 事件是第三种成员类型（第5节）：从不折叠，从不保存。 **一个规则：事件是
收集到事件刷新之前，第一个发出队列的微掩码;刷新在每个`state`消息之后发送它们
运行之前发布。**

-**列表和计数器**一个emit递增主机的emit计数器并追加`{ source, value, at, n }`(`n`
  计数器的新值，`at`（发射主机的`Date.now()`）到主机的事件列表;第一个条目排队
  冲水。 提交在其末尾（W1）保持同步刷新，因此在首次发送刷新之前发布状态:
  `emit(A); commit; emit(B)` 在一次同步运行中是提交的 `state` 消息，然后是一条带有 A 的 `event` 消息
  和B.发布等待稍后微掩码（`emit(A); queueMicrotask(commit)`）的提交可能会跟随A。
-**谁得到一个事件：**每个绑定记录计数器的值，当它被做：一个保持在一个链接时，它的`bound`
  被发送（一个被状态窗口保留的窗口在它之前什么也得不到），当它绑定到
  实例，类似地重新公开引用;当它绑定时加入共享远程对象（§7）的引用（它获取
  在绑定后到达主机的事件，也是在传输之前发出的事件；提供者的
  资格是每个电线保持）。 计数器值是每个主机自己的：通过链接到达的事件需要
  接收主机到达时的下一个值，以及该主机的绑定由它来判断。 绑定只获取条目
  具有更高的`n`，并且只有当它保持绑定时：在刷新时，每个条目都转到其绑定
  源的对象实例，通过此测试，并通过重新暴露于重新暴露对象的绑定
  同样的测试。 在刷新之前结束的绑定（已释放、`loading`、失败、结束或未绑定和绑定
  同样，即使是同一个实例）也不会得到任何东西;在emit之后创建的一个永远不会继承它。 对象为no的绑定
  更长的时间显示它的生活停止在任何地方立即得到事件：一个链接的持有解开它的事件成员，然后,
  虽然它的状态仍然遵循实例的承认提交，直到它们发布（第7节）;旧的尝试仍然
  在重新加载期间显示的实时排水保持交付，直到它的持有离开它。
-**发送，然后侦听器：**每个链接和源与条目，一个`event`消息（第22节），除非该源的
  事件窗口已满（第3节：已删除）。 然后在发布的可重入性围栏之外的同一主机侦听器
  （作为观察回调）：按输入顺序，然后按订阅顺序。 侦听器可以释放、订阅、启动事务
  并发出（进入下一个刷新，一个新列表）；一个在其调用被跳过之前停止、中止或释放；一个
  抛出报告（`listener_error`）和它的订阅结束，其他的被调用。 消费者申请
  以相同的方式接收`event`消息。
-**重新曝光：**一个对象实现其事件成员与引用的（`paddle: store.paddle`）转发每个
  事件不变，值和`at`；一个转换事件的对象从自己的源发出，重新标记
  （应用程序需要的示例时间属于值）。 Per-principal过滤是一个常规的重新发射（第14节）。
-**没有后面状态的顺序：**被完整状态窗口保留的`state`消息被后面的事件所取代。 A
  必须遵循每个持有者的状态变化的事实进入状态。

---

## 12. 衍生品

`self.derive(sources, (values) => value)`：一个同步纯函数，当一个源发生变化时重新计算
扩散到电线的行动中。 来源是`Watchable`s和`NativeWatchable`s（文档，其他派生，参考
成员，Durable的视图，注册表值）;结果总是JSON（状态仅为JSON;仅在方法参数和结果中的字节）。 派生在
提交步骤并在它之后的所有者的刷新中重新计算，因此它的更改与它的
源（W1）;一个肮脏的派生没有人在它的下一个读取中持有重新计算。 一个提交是派生的一个框架，它的
提交结束时的值与之前的值不同，但是它的源经常在提交和
不管是谁在中间读的。 抛出派生只失败其成员（`broken`）。 没有`previous`（W14）：`mapShared`保持不变的元素相同。

-**建立在存在的东西上：**派生坐在Chord的内部发布原语（不是今天的`cell.ts`或
  `replicatedState`);所述diff为
  Delta的`diffRevisions`直接调用（身份短路：未更改的共享子树花费一个`===`;字节为
  原子叶子通过身份比较;平等从不通过stringify）。
-**容器宽度（R24）：**结构共享是沿着路径的O（更改），而不是跨越容器的宽度：更改
  平面数组的一个项目复制数组的插槽，`mapShared`访问每个元素（一个身份比较
  中的每一个）。 大型集合是键控文档或有界窗口；长数组（分配、元素）的基准
  每次更改的访问量）设置记录的限制。
-**Footgun：**为未更改的数据构建新对象的派生使每次提交成本为O（值的大小）,
  每个视图，因为差异必须比较内容。 未更改的部件必须是与上次相同的对象。
-**`mapShared(f)`**（从`@earendil-works/chord`状态;它在v2上行时移动到Delta）：每个源元素的身份缓存：`f`仅为新的或
  更改的源元素，未更改的返回其以前的结果对象。 有了它一个列表派生成本指针
  比较，而不是内容比较:

  ```ts
  const strip = mapShared((n: Note) => ({ text: n.text, at: n.at }));   // a mapper over the whole array
  self.derive([notes], ([n]) => ({ list: strip(n.list) }));
  // one appended note: one new object, 2,000 identical references, diffRevisions emits one insert
  ```

-**Cookbook**（每个案例包含示例的文档）：选择一个字段，按键查找，小聚合（只是计算;
  值较小）；过滤或映射列表（`mapShared`）；修订（最好是每个可见性单独的文档,
  否则`mapShared`;在共享存储中计算一次，而不是每个视图）;跨两个源连接（`mapShared` plus
  查找源的修订）；一个大列表上的窗口（取源元素的一部分没有
  重建它们，按标识缓存每个元素的测量，保持窗口的启动稳定，以便更改到达
  附属物）。 来自多个源的大组合视图重新路径源的操作（如Durable的`ConversationView`）;
  应用程序代码从不解释ops。

---

## 13. 土着人

```ts
const watcher = self.open(async (context) => watchDir(path, { signal: context.abortSignal }), (w) => w.close());
self.onLive(async (ctx) => { for await (const f of watcher.value.files(ctx.abortSignal)) await importFile(f, ctx); });
```

- `self.open(open, close, { closeTimeout? })`(slice2):`open(context)`获取一个context aborted when the attempt is
  放弃（一个超时，一个循环，它的结束）；`close(value, reason, context)`在关闭超时后得到一个中止
  报告了可能的泄漏（`close_timeout`），其余的继续。 它返回一个带有`.value`的句柄，而不是一个
  代理：在其打开解析之前读取它抛出`not_ready`，在其关闭启动`released`之后。 一个价值，
  到达后，它的尝试被放弃是立即关闭。
  本地在激活期间打开（对象在所有打开后生效），并在结束时以相反的顺序关闭。
  打开的值在尝试期间永远不会更改：没有`self.resource`、版本、`replace`、`deps`或过时
  把手。 要更改实时本机，对象将重新启动。 部分失败的激活关闭了已经打开的本地
  有理由`end`;后来的尝试重新打开它们。 `retryOn`可能出现在同步工厂的任何地方。
  类型名称：`Native<T>`（句柄），`NativeCloseReason`。
-**顺序：**土着人按声明顺序依次打开（较晚的开瓶器可能使用较早的句柄
  `.value`)并反向关闭。 抛出`close`不会停止其他错误：在`host.close()`上，所有错误都是
  收集并与它们一起拒绝;在后台结束的对象将它们报告给`onError`。
- 围绕当地人的行为进入例行公事;禁止在例行公事之外监听当地人。
- 小面可能无法打开。
- 旧本机在其所有者重新启动后所做的是其所有者的`close`（模型运行时一直工作到
  收集;一个封闭的SSH连接失败其飞行中的`exec`）。
- 失败的打开使对象`failed`（`transient`与退避，或`broken`，如果它这样说）。

-**`close`得到一个理由：**`reason: { kind: "reload" } | { kind: "close" } |
  { kind: "end" }`（插件被重新加载并且对象是本机的/主机关闭/最后一个引用结束或
  型被移除）。 Chord仅中止对象自己的调用和作业；其他使用本机（Durable工具）的工作
  代码模式沙箱上的执行）是所有者的：`close`可能会耗尽而不是拆除，例如密封沙箱
  （没有新的脚本），并在运行的脚本完成或达到截止日期时结束它。
-**重新启动保持顺序（R16）：**关闭旧的本机，然后打开新的本机。 当地人的两种模式
  资源在飞行中发挥作用:
  -**在后台引流：**`close`分离旧资源，一次返回，工作时处理
    已经完成或之后`closeTimeout`（最多30s，Q7：一个更长的脚本被中止）;Chord然后打开新的
    马上。 代码模式的沙盒做
    this;它的工具条目在`execute()`查找当前沙箱。
  -**通过注册表替换：**资源是注册表贡献;读者总是找到当前的一个，和一个
    读者必须等待一个使用一个可取消的"等到现在"与公园截止日期。

---

## 14. 例程

两种，在工厂申报（业主，2026-10-24;C4决定;切片5）:

```ts
self.on(catalog.sessions, async ({ value: sessions }, ctx) => {   // reacts to a value: first the current one, then every change
  for (const f of forwards.value.list) if (sessions[f.session]?.archived) await close(f.id, ctx);   // idempotent
});
self.onLive(async (ctx) => {                                    // called once when the object goes live
  for await (const file of watcher.value.files(ctx.abortSignal)) await importFile(file, ctx);
});
self.onLive(async (ctx) => {                                    // periodic: a loop with sleep
  for (;;) { await sleep(HOUR, ctx); await dropOld(ctx); }
});
self.onLive(async (ctx) => {                                    // set up, wait for the end, clean up
  const timer = setInterval(tick, 1000);
  try { await untilAborted(ctx); } finally { clearInterval(timer); }
});
```

-**生命周期（两种）：**在对象中声明，从不在方面声明（所有者，2026-10-26：一切都通过
  对象）;它们在对象上线时开始（在同一回合中）
  并在结束时停止（它们的`ctx`被中止，则
  引流等待运行调用，以`closeTimeout`为界）。 每个调用都有自己的`ctx`（对象的主体）
  对于远程类型，主机为本地类型；主机的化身；调用解决时释放的`ctx.get`）。
-**在重新加载**旧例程的`ctx`在重新启动时被中止；它们的调用随着旧的尝试而耗尽，并且
  新的例程开始时，继任者去生活，在旧的尝试的印章：例程不需要名字。 举例说明
  防止：在`restart(W1)`中途的旧处理程序和一个新处理程序看到W1仍然挂起并重新启动它。
  Bound是reload drain bound(`reloadDrainTimeout`);然后报告仍在运行的调用`drain_timeout`
  并且整个旧尝试被密封（审计A12：每次尝试一个密封 token）。
-**`on(source, fn)`：**任何可监视的（文档，派生，引用成员，注册表值，`ref.state`）。 该
  第一次调用获取当前值（`[["r", value]]`，W2b），然后每次更改一次调用;调用永不重叠（S8）;
  在调用过程中所做的更改到达折叠在下一个（最新值，折叠操作）；正在运行的调用不会被
  更改（本机源也是如此：一个繁忙的呼叫后跟一个具有最新值的呼叫）。 一个投掷电话是
  在退避（1秒加倍到60秒）后，用当前值报告并再次调用;
  一次退避调用期间的更改;成功将其重置）。 源结束（一个释放的引用，它的对象的
  结束）结束例程没有报告;一个退休的文档不会结束它（调用有`retired: true`）。
-**一个还没有值的源**（ERNDL-1851）：一个源在它的第一个值之前失败，或者在某个值之前没有
  跟随它（引用的`listOf`或`whileFollowed`成员，派生于一个：第11节），等待
  `watch`等待（`openWhenValued`，第11节），它的第一个值是第一次调用（在它调用之前失败
  没有）。 例程在任何东西观察它之前跟随源，直到它的手表跟随它，为代价：一个派生
  几个跟随的成员，先跟着，一个一个地跟着他们，什么也没看，然后计算一次;
  如果是一个等待它的第一个追随者，每个成员的到来将重新计算它，阅读每个成员到
  下一个没有值（n个成员：大约n2/2在开始时读取）。 它在它开始跟随的回合中询问源
  它，所以下面一次给出的值（一个成员在这个主机的文档上）是它的手表打开的地方；否则
  它把它的手表轮流等待发现一个值（或一个后的失败：手表然后在失败时打开
  它的第一次调用等待下一个值），在其他任何东西都可以改变它之前。 结束的来源（在
  例程开始了，或者在它等待的时候）立刻悄悄地结束了它：手表会随着结束而拒绝，或者在结束时打开。
  值结束引用保留（第7节），并且具有该值的调用将作用于消失的源。 安`on`
  但是，在例程启动之前发布的引用的成员上：引用抛出其结束
  例程获取其来源的地方（第7节）。
-**`onLive(fn)`:**对象上线时调用一次。 返回结束它，直到下一次重新加载或激活;
  抛出报告，并在相同的退避后重新启动它（在运行至少一分钟后重置）;中止是
  没有错误。
-**幂等调和器：**例程从当前值进行调和，不写入"正在进行"标志并启动
  长时间工作的工作。 Chord在重新加载或重新启动时不为例程保持任何状态;必须生存的是
  对象（例如`lastCleanup`时间，它也在崩溃中存活）。
-**助手：**`sleep(ms, ctx)`（当`ctx`中止时拒绝，不留下计时器或侦听器）和`untilAborted(ctx)`。
  例程和处理程序仅通过接受`ctx`的调用等待;否则Chord无法停止它们，并且耗尽
  报告他们被困住了。
-**重新发射事件**（决定"事件：消防和忘记成员"）：一个事件成员是没有`on`源;一个
  每主体视图使用`onLive`过滤商店的事件，该 onLive 订阅并重新从其自己的源发出:
  `self.onLive(async (ctx) => { const s = await store.paddle.on((e) => mine.emit(redact(e.value)), ctx); try { await
  untilAborted(ctx); } finally { s.stop(); } })`。
-**错误：**`onError`获取`routine_failed { object, routine, error }`，`routine` a `Position`（`{ kind: "on" |
  "onLive", position }`;当地人使用相同的类型）;从不未被捕获。
-**Keep-alive：**例程不计入`host.activity`（一个`onLive`永远运行）。
- 没有裸露的定时器或回调，接触例程，作业或调用之外的状态。 走了（C4）：`every`（一个`onLive`与
  `sleep`），`custom`及其`run(fn)`（带有`try`/`finally`的`onLive`;一次必须运行一个的回调
  通过一个小队列或源的异步迭代器），名称，在重新加载期间保持的适当时间。

---

## 15. 工作机会

拥有的工作一个调用开始比调用（一个shell命令，一个会话克隆，一个对等发送，一个登录的工作），在
Durable的三明治：**intent**（一个事务），**run**（任何效果），**finish**（当前代码上的事务）。
决定与业主在2026-10-24（决定日志"例程和作业开放点"，"作业保持接受"，"作业崩溃
处理";C3这样解决）;slice5在内存中构建作业，slice6持久性，slice7它们的重新加载规则。

```ts
const ShellState = defineDocument("chat.shell.state", {
  schema: obj({ output: str() }), version: 1, initial: () => ({ output: "" }),
});
const ShellJob = defineJob("chat.shell", {
  version: 1,
  args: obj({ command: str(), author: Author }),
  result: obj({ exit: int(), output: str() }),
  state: ShellState,                          // optional: one document per run
  concurrency: 1,                             // optional: at most one active run per object
});

host.serve(ChatStore, ({ conversation }, self) => {          // local: no principals; views filter (below)
  const entries = self.document(ChatEntries);
  const shell = self.job(ShellJob, {
    run: async ({ command }, ctx) => {
      const out = new OutputBuffer({ maxLines: 2000, retain: "tail" });
      const progress = throttle(100, () => ctx.state.change((d) => { d.output = out.snapshot().text; }, ctx));
      try {
        const r = await runProcess(command, ctx.abortSignal, (chunk) => { out.push(chunk); progress.schedule(); });
        return { exit: r.code, output: out.snapshot().text };
      } finally {
        await progress.flush();                       // the last output reaches outcome.state, also after an abort
      }
    },
    finish: async (outcome, tx) => {
      const list = (await tx.draft(entries)).list;
      list.push(outcome.kind === "done"
        ? shellEntry(outcome.args, outcome.result)
        : shellEntry(outcome.args, { interrupted: outcome.error.kind, output: outcome.state.output }));
    },                                                      // the run's state document is retired in this commit
  });
  return {
    shells: shell.running,
    runShell: async ({ command, author, requestId }, ctx) =>
      ({ id: (await shell.start({ command, author }, ctx, { key: requestId })).id }),
    abortShell: async ({ id }) => shell.abort(id),
  };
});
```

-**定义：**`defineJob(name, { version, args, result, state?, concurrency?, accepts?, persist? })`。 `args`和
  `result`是schema;`state`是文档定义（单例，每次运行一个文档）;`persist`到达
  切片6。 `self.job(Job, { run, finish? })`在对象的工厂（而不是平面）中声明，并返回作业
  句柄：`start(args, ctx, { key? })`（提交后的一个`Run { id, outcome(ctx) }`），`tx.start(job, args, { key? })`
  在`self.tx`（一次一个`Run`句柄，如果事务被丢弃，其`outcome`拒绝）内部，`outcome(id, ctx)`
  （仅unettled运行），`abort(id, ctx)`（`"marked" | "terminal"`，作为Durable的`abortTask`：存储，在`run`结算后解析;切片6b）和`running`。
- **1. 意图：**所有者线上的一笔交易。 参数根据`args`（封闭模式，如
  方法参数）。 Dedupe first：具有相同`key`且未结算的运行将按原样返回（其运行
  `finish`此事务从不计数，因此`finish`可以使用相同的密钥再次启动相同的作业）。 然后将
  `concurrency`检查：在极限`start`拒绝与`unavailable/busy`（队列是所有者的，从一个
  文档和例程）。 否则运行记录`{ id: uuidv7, version, args, key }`及其状态文档
  （`initial()`）写入提交中，与事务写入的任何其他内容（`tx.start`：请求条目和
  的运行，两者或两者都没有）。 `run`在提交后启动。
- **2. 运行：**`run(args, ctx)`可以做任何事情，外部事务。 `ctx`是一个`Ctx`（对象的主体
  远程类型，主机为本地类型）加上`jobId`和`state`：`ctx.state.value`（同步）和
  `ctx.state.change(fn, ctx)`（运行文档上所有者行上的事务，没有运行的中止信号）。
  状态变化被接受，直到`run`建立，也是在中止之后（所以在停止时写入的输出仍然到达`outcome.state`），并且是
  之后拒绝（`released`），永远不会重新创建一个退休的文档。 每一个变化都是一个承诺，而某人
  手表，一个信息：作者自己限制频繁的变化（Chord不会合并它们）；等待或
  捕捉每个变化是作者的（未处理的拒绝是作者的错误）。 外部写入携带密钥
  从`ctx.jobId`。 在其信号触发后抛出的`run`结束`aborted`，否则`threw`（报告为
  `job_failed`)。
- **3. 完成：**当`run`结算时，Chord记录运行结果（`phase: "finishing"`），然后调用
  当前代码在事务中的`finish(outcome, tx)`（Durable的规则：只有`await tx.*`）。 在同一个提交Chord
  删除运行记录及其密钥（Q9：dedupe仅复盖未解决的运行）并退出运行的状态文档。 A
  抛出什么都不改变的`finish`：用退避重试（1秒加倍到60秒），每次失败都报告
  (`job_finish_failed`);连续五次失败后运行为`blocked { finish_failed }`，其结果，状态
  并保留密钥，在下次重新加载时重试。 `finish`是可选的（然后提交只清理）。

  ```ts
  type Outcome<Args, Result, State> = { readonly id: string; readonly args: Args; readonly state: State } & (
    | { readonly kind: "done"; readonly result: Result }
    | { readonly kind: "failed"; readonly error: JobError }
  );
  type JobError =
    | { readonly kind: "threw"; readonly error: ChordError | PluginError }   // run threw (reported)
    | { readonly kind: "aborted"; readonly reason: "abort" | "reload" | "restart" }
    | { readonly kind: "restart_limit"; readonly restarts: number };       // persisted runs (slice 6b)
    // abort(id); a native restart on reload, in-memory runs (slice 7b); "restart": a persisted run abandoned after a crash (slice 6b),
    // or a run cut off by its attempt's seal while the object continues (slice 6a)
  ```
-**Abort是一个请求：**`abort(id)`触发`run`的`ctx.abortSignal`;`run`决定它返回什么（结果是
  已经到达保持成功）;忽略信号的运行保持其插槽。 结束运行的中止什么也不做;
  阻止运行的中止会使其下降（no `finish`，其记录，密钥和状态文档go，报告;所有者，2026-10-24）。
-**等待：**一旦`finish`提交，`run.outcome(ctx)`就会解析结果；调用者的中止只结束其
  等等！. 在一个链接上没有人等待长时间的呼叫:UIs监视状态.
-**`running`：**一个JSON可监视，每个未解决的运行一个条目，按阶段标记:
  `{ id, version, key?, args, state, phase: "running" | "finishing" } | { id, version, phase: "blocked", reason }`。 A
  阻塞运行不携带`args`或`state`（它可能是代码以外的另一个版本）；视图过滤它，因为它们
  过滤任何东西。 每个主体视图派生出每个主体可能看到的内容（§6，共享存储）：没有
  输出，一个客人只有自己的运行。
-**并发和保持活动：**`concurrency`计算正在运行或完成的运行；阻塞的运行不计算在内。
  **运行属于对象**（所有者，2026-10-26）：记录，键，活动计数，`running`，运行状态文档
  挂起的操作是对象的，跨尝试和本机重新启动；尝试具有实现和
  它的运行调用；运行的状态变化和结果由运行自己的调用来控制；`finish`运行
  在当前的现场尝试。 **作业保持其对象活着**（D4）：运行和完成运行是对对象的计数，而不是引用（它们）
  永远不会出现在`host.references`中）;当计数高于零时，最后引用的对象仍然存在，并且
  结束（在其类型的`linger`之后），当它达到零时，删除阻塞的运行与报告。 `host.activity.jobs`
  数数他们。
-**对象结束：**撤销（R11），`host.close`和删除类型的重新加载一次结束对象：运行get
  中止信号，漏极以`closeTimeout`为界；内存中运行的结果和状态与对象一起
  （没有`finish`）。 `local`商店中的作业永远不会被撤销（没有主体）：为主体运行工作的商店。
  授予作为数据并与例程协调（§25）。
-**版本（`accepts`，slice7b§8）：**一个作业和其他任何东西一样是版本化的；`accepts`映射旧版本的args
  转发及其结果转发（`{ 1: { args: (old) => current, result: (old) => current } }`;一个生产者的
  方向，不像合同的）。 它的记录保持每次运行的版本：新尝试的`self.job(Def, impl)`在
  另一个版本接管记录（同一个版本与另一个指纹，在args，结果和状态，是
  在申报时被拒绝，作为文件）。 重新加载会重新启动作业的对象：正在运行的内存中运行结束`aborted
  { reload }` at the old attempt's seal (a persisted one is stopped and resumed per `resume`, R3); `finish`运行在
  具有结果的args和结果映射转发的新代码（每个运行一次，从不每个发布一次）；未调用的运行
  然而，它的args映射在新代码上运行，它的状态文档通过它自己的`migrate`迁移。 没有适配器，对于比代码（回滚）更新的版本的运行，或者对于新的作业
  代码不再声明，运行是`blocked { version }`（保留，不调用），直到重新加载带来匹配的代码;
  阻塞的运行（`finish_failed`也是）在每次重新加载对象的插件时都会重试;
  另一个版本或指纹将保留其记录作为存储，直到重新加载带来其版本
  恢复它。 本机重新启动中止运行内存中运行（`aborted { reason: "reload" }`）和`finish`上运行
  新代码；持久运行将根据其`resume`（6b R3，所有者，2026-10-29）停止和恢复。 飞行中的`finish`
  通过重新加载完成它开始的代码;下一个在新代码上运行。 版本更改中止
  什么也不丢弃什么。
-**Persistence(slice6):**`persist: { resume: "rerun" | "abandon" }`保留运行记录及其状态文档
  在所有者的商店中（所有者：具有空params的`local`对象，P3）。 需要崩溃后如何恢复运行，否
  默认值：重新运行（当前
  `run`，args映射转发，状态迁移;只有工作，因为最后一次状态更改重复，所以它必须是
  幂等）或放弃（`finish`获得`failed { aborted, reason: "restart" }`）;措辞与Durable对齐
  （重播安全，重新启动时放弃）。 记录的结果只恢复`finish`，从不恢复`run`；中止请求是
  坚持了下来。 作为Durable的重新启动限制（所有者，2026-10-27，切片6bd6）：在激活时，记录的运行`running`是
  被崩溃切断：`restarts + 1`，存储，然后它恢复（重新运行或放弃）；一个干净的关闭写入它停止的运行
  返回，所以下一次激活什么都不算；一个`ctx.state.change`（进度）重置计数；在连续五个
  运行以`failed { kind: "restart_limit", restarts }`结束，`finish`运行，`job_interrupted`报告（否
  停车，作为Durable自#11139）。 持久状态文档可能会延迟存储更改
  （`ctx.state.change(fn, ctx, { persistence: { kind: "deferred", withinMs? } })`，Durable的形状，默认1,000ms;
  结果记录之前存储；切片6b D8)。
-**链接：**`finish`可以`tx.start`下一个作业，原子与结果（单独的步骤，分支）。
-**不在承认的对象**（切片14）：`self.job`在那里被拒绝。 工作一个人住在一个`local`
  存储，携带该人在其参数中，并在每次运行时再次询问该人的访问权限。
-**不是工作：**请求/响应工作（方法），站立行为（例程），输入运行工作（流程,
  §20：所有者的文档加上方法），多步持久工作与睡眠，等待或所有权树在主机上
  带Harness（一个Durable任务）。 作为对象的作业（#9）被拒绝：第三个生存期，每次运行两个对象
  校长，一个`finish`跨业主。

---

## 16. 方面

```ts
import { defineFacet } from "@app/core";             // base code's defineFacet, bound to the app's P

export default defineFacet((host, self) => {         // `self` (contributions) arrives with slice 8
  self.contribute(Http, { routes: { "GET /notes/export": exportNotes } });
  host.serve(Notes, (params, principal, self) => …);
  host.serve(NoteStore, (params, self) => …);
});
```

-**Facets由应用程序的主体（所有者，2026-10-21）键入：**基本代码导出`defineFacet`已经绑定到其
  `P`（`export const defineFacet = bindFacet<P>()`，主联合旁边），以及每个方面（服务器，工作者,
  web，TUI）从那里导入它;`host.load`只接受为主机的`P`类型的facets，因此工厂的`principal`
  阅读它被授予的内容。 运行时不检查任何内容：工厂接收的主体是链接标记的主体。
- 插件的每主机设置，**仅声明**（所有者，2026-10-26）：`host.serve`，`self.contribute`（切片8）,
  `host.references`，`host.principalKey(principal, context)`（主机的密钥功能，§4，用于按主体保存的数据
  作为远程对象是：有效的主机的生活，在工厂太;ERNDL-1320）;没有当地人，没有文件（C16
  接受），没有例程，没有工作。 插件在运行时所做的一切都是通过对象完成的：共享或持久化
  状态和站立行为存在于具有空参数的`local`存储对象中（主机生存期，它自己的失败域）;
  它的依赖者在它失败的时候停车，在它恢复的时候继续），就像p2一样（它的63个方面只需要`host`）。 A
  facet在`load`之后不能失效。
- `host.serve(Type, factory, { linger?, accepts?, admit? })`（`admit`：§6，"入场"）：`linger`（毫秒，0
  默认情况下;slice3b)保留一个带有
  params在最后一个引用之后很长一段时间仍然存在，所以在那段时间内一个新的引用将其与它的文档重用
  和依赖关系;它从不适用于不是活动的对象。
- `host.serve`和贡献仅在安装程序运行时有效。 面从不`self.get`s它所服务的类型
  本身。
- 仅在插件之间：对象类型和注册表。 除了通过注册表项外，插件之间没有本地插件。

---

## 17. 登记处

```ts
export const Http = defineRegistry<HttpContribution, Router>("chord.http", { version: 2 });   // shared: identity only
host.serve(Http, {                                             // the defining plugin's facet: the one provider (slice 8 D1)
  compose: (table, { report }) => buildRouter(table, report),  // pure; always delivers a value; reports conflicts
  accepts: { 1: { contribution: (old: HttpContributionV1) => upgrade(old), value: (router) => routerV1(router) } },
});
self.contribute(Http, { routes: { … }, wraps: [ … ] });
const router = self.registry(Http);           // a declared dependency; read router.value at use (await host.registry(Http, ctx) outside objects)
host.usableRegistry(Http)?.value;             // outside objects, synchronously: the value if usable now, else undefined
```

- 每个贡献者（一个方面或一个对象）贡献**每个注册表最多一个值**;该表是不可变的,
  `(contributor, value)`的有序列表。 贡献者顺序按插件名称排序（从不加载顺序）：确定性
  在每个主机上和跨重新加载，并且故意无意义;有意义的顺序来自所有者的组成
  （例如HTTP阶段）。 重新加载将贡献替换为
  整个。
-**`compose`是一个运行时组合，而不是一个暂存检查：**贡献可以是动态的（只知道一次本机
  是开放的，或者在运行时改变；贡献可能是可读的），所以在暂存中没有冲突检查可以完成。
  `compose(table, { report })`是纯粹的，每当表发生变化时（在提交之后，当贡献者去
  活或结束，当动态贡献改变时）。 它总是提供一个内置回退的值（例如
  首先通过插件名称wins）并通过`report`（所有者通知和遥测事件）报告冲突;读者获得
  一个简单的值，从不处理冲突。 如果`compose`抛出，则报告失败并报告其
  watch得到一个`failed`调用，而`.value`保持最后一个好的组成（切片8），**但只有当每个
  它构建的贡献仍然在表中，它的提供者仍然服务**（依赖模型决策5）,
  slice7a;决定"Registry drop what a reload retired"）：当一个人离开时（其贡献者结束，失败或
  重新启动），最后一个好的值被删除，`.value`抛出，直到`compose`成功，所以它永远不会发出一个
  本机的贡献者结束了;只有在任何好的作文之前，或者在这样的下降之后，读者才会得到错误。
  较早开始的工作保留其读取的值（固定的Durable阶段保留其旧表）。 佣工:
  `keyedEntries(table, entriesOf, report)`（一个地图，第一个按插件名称获胜，重复报告）,
  `orderedEntries(table, itemsOf, orderOf?)`;两者都保留每个项目的插件（在合同旁边命名为`keyed`,
  切片8构建）。
-**从输入中派生的注册表在输入离开的批次中进行什么**（决定"注册表删除什么
  reload retired"），永远不会在以后读取，因此reload的退役代码不会被任何人再次读取。 每张桌子
  built记录其输入：为其构建的提供程序，其条目的贡献以及表的输入。
  从注册表值条目中读取（扁平化，因此每个深度都有一个测试答案）。 什么是从表派生的
  保持该表：组成，从它组成的失败，旧读者的映射和映射失败，以及
  值组成的另一个注册表项。 离开的供款或被替换或移除的提供者退休
  从使用它的表派生的所有东西，在这里和沿着注册表，它的值都被贡献给了（每个
  走了一次，所以一个环结束），也是在最新的组成离开输入之前得出的。 **一个新的
  已安装的提供程序在任何版本**（组合、映射、适应）中退出其前身的计算值:
  新代码的第一个失败的`compose`或映射没有回退到已停用的代码（其读取器像以前一样等待或失败
  第一个组合）;失败的分期保留旧的提供者，它仍然服务。 没有什么能急切地创作：a
  删除某些内容的注册表会被弄脏，并在下次读取或传递时进行组合，以及动态写入（
  writable set）什么都没有。 没有使用输入的表保持其值并持续良好的组合（a
  贡献离开它留下什么都没有改变）。 存储的故障保留为其堆栈文本（无活帧）和
  与它的输入一起进行;它的报告每集停留一次，服务员在输入离开后再次被告知它
  它读取相同的，所以没有等待保留一个错误的退休代码。
-**谁贡献（R21）：**只有facets和host-lifetime对象（`local`，空params）;他们工厂的`self`有`contribute`，a
  引用对象的`self`没有（类型错误）。 读取注册表的组合值对每个对象保持开放状态。
-**一个贡献就在表中，而它的贡献者是活的：**一个方面的，而它的插件被加载；
  对象从`live`直到它结束，失败或重新启动。
-**所有者决定**冲突，顺序和选择（哪些贡献适用于哪里）。
-**一个权威声明（Q8）：**只有定义注册表的插件的方面向主机声明它
  （`compose`，版本，`accepts`）；其他插件的 token 只能通过名称和类型（贡献和读取）来识别它,
  切勿自带`compose`）。 定义插件的重新加载以原子方式替换声明(`serve`
  替换;一个删除的定义插件的提供者去，它的读者等待`not_served`），旧的提供者计算的
  转到（上图），表重新组合。 没有声明（定义插件未加载）注册表具有
  没有组合值：读者等待`failed { waiting }`（`unavailable/undeclared`），就像对类型的请求一样。
  服务，5s后报告`unbound_long`（§3）;贡献在表中等待，注册表报告
  `registry_undeclared { registry, plugins }`在出版物（决定"等待的错误立即报告"
  (b))。
-**版本（Q8，所有者适配器模式）：**贡献携带其插件构建的注册表版本
  反对;旧的是与定义方面的纯`accepts`调整时，建立表。 一个贡献
  没有匹配的版本或适配器（较旧的没有适配器，或较新的）将被排除在表之外并报告（
  所有者通知命名插件，注册表和版本）;它的插件继续工作。 贡献是过程中的价值
  （通常是函数），并且不进行模式检查。
-**使用sites guard贡献：**贡献是不可信的代码（第三方插件是p3的目标）。 每个
  使用站点在调用条目时捕获同步抛出和拒绝，报告命名贡献者（
  组合表保留每个条目的插件名称），并继续其他条目。 Durable已经这样做了
  extensions（`extension_error`;一个投掷工具变成错误结果）;`compose`通过`report`报告。
-**Slice8的规则**（决定"Slice8D1"到"Slice8S3"，`slice-8.md`;S2的`broken`和S3的退避取代
  由切片7a）：token 是共享的，提供者为其提供服务（`host.serve(R, { compose, accepts })`）;`self.registry(R)`
  在工厂中是一个声明的依赖项：尝试停止，直到注册表在其版本中具有可用值
  （组成;由`accepts[old].value`映射为较旧的阅读器），否则它显示`failed { waiting }`命名
  注册表（`not_served`：`unavailable/undeclared`；`version`：比提供程序更新或没有映射的读取器,
  `contract_mismatch`;`compose`:a first `compose` or the mapping(;`loading` before the publication),woken at
  值是否可用的每一个变化;`host.registry`以相同的方式等待到它的`readyTimeout`，并且
  `host.usableRegistry`由同一谓词同步回答（可用时的值，否则`undefined`）;
  贡献永远不会使注册表失败（失败的注册表被遗漏并报告）;抛出`compose`保留最后一个
  良好的组合，而它的提供者服务（上图）;`retryOn`仅在值调用上重试;`host.root(fn, context,
  { principal? })` seals its context at settle, abort and `readCookie(request, name, secret)`。
-**登记处可载有当地人。**一个条目的寿命和它的贡献者一样长；消费者查看每个使用
  或者遵循组合的值，并从一个使用之外的条目中不保留任何内容。
-**更改的贡献（所有者，2026-10-19；W4）：**注册处是主机本地的，所以贡献通常是
  进程内值（函数、运行时、句柄）。 一个贡献是固定的，它的贡献者的生命（动态部分）
  在使用时读取的句柄后面;更改意味着重新启动或重新加载），`Watchable`或`NativeWatchable`;Chord如下
  后两者通过内部刷新：在每次更改时，它都会替换该条目（一个新的不可变表）并运行
  `compose`再次，在所有者的刷新中，永远不会进入另一个所有者的提交步骤。 组成的值本身是一个
  `NativeWatchable`;使用站点观看它或读取它的当前值。 对于更改的进程内值,
  `self.writable(initial)`是一个`NativeWatchable`与`set`（身份比较，从不ops，从不是成员国）。 一个
  事件成员没有跟随的贡献（它是不可观察的）：贡献，它是一个普通的值像任何其他
  进程内价值:

  ```ts
  const ext = self.writable(mcpExtension([]));                  // e.g. MCP: tools known only at runtime
  self.contribute(HarnessExtensions, ext);
  self.on(mcp.tools, ({ value: tools }) => ext.set(mcpExtension(tools)));
  ```

  工具，部分，钩子，包装和任务到达线束作为一个Durable `Extension`每个插件贡献
  p3的核心注册表；`compose`构建Durable的注册表快照（Durable应用选择和包装，并引脚a
  每个任务阶段的快照）。 技能和其他列表的工作方式相同。
-**贡献可能是另一个注册表的值**（后面是：它的更改重新计算）。 由它制成的条目保持
  该值派生自的表;当该表的输入离开（上图）时，该条目将消失，并且随之而来的是什么
  这个注册表是从它建立的，沿着它们到达的边缘；每个注册表都走了一次，所以一个环结束。 A
  当一个组成（审计A2）时，会捕获相互读取的注册表环：一个组成时读取的注册表抛出
  `invalid/cycle`，读取它的贡献被遗漏并报告`contribution_failed`，其余的
  登记处工作。
-**删除贡献：**没有删除调用（`contribute`是声明性的，在工厂中）。 一个条目离开
  该表在其贡献者结束时，或在重新加载其新代码不再贡献之后。 一个活生生的贡献者
  现在没有提供任何东西将其可读性设置为注册表的空值（没有工具的扩展，空
  路由）；该表为每个实时贡献者保留一个条目。
- 注册表添加行为（工具，路由，渲染器，命令，输入门）;他们永远不会取代所有者的检查。
  条目中没有生命周期：任何需要清理的东西都是贡献对象的本机。

---

## 18. 启动数据和平台绑定

没有主机值。 启动数据（会话id，init，数据目录）是一个空params（主机生存期）的`local`对象
和常量状态（`constant(value)`：永不更改的可读性，R23），由基代码的核心面从开始消息提供服务:

```ts
export const SessionInfo = local("app.session-info", { version: 1, params: {}, members: { init: InitSchema } });

// base code (apps/<app>/src): the core facet, passed to load() like any facet
export const coreWorkerFacet = (init: Init) => defineFacet((host) => {   // base code's own bound defineFacet
  host.serve(SessionInfo, () => ({ init: constant(init) }));             // local, empty params: host lifetime
});

// any plugin
host.serve(NoteInbox, (_, self) => {
  const info = self.get(SessionInfo, {});
  const watcher = self.open(async (context) =>
    watchDir(join(info.init.value.dataDir, info.init.value.id, "inbox"), { signal: context.abortSignal }), (w) => w.close());
  return {};
});                                                   // NoteInbox: local, empty params → host lifetime
```

插件在激活后（在openers，derives，例程和方法中）通过引用读取开始数据;没有
个工厂同步读取。 主机拥有的平台绑定（Durable对象的`state`和`env`）是核心
`self.open`返回绑定且`close`不执行任何操作的对象。 来自宿主的长寿本地人是
核心层面中的主机生存期对象（Durable线束，第24节）。

**核心与插件是由代码所在的位置决定的：**基本代码（`src/`，由a下的开始代码静态导入
固定名称，如`@app/core`，不可切换，更改重新启动主机）或插件文件夹（通过列表找到，加载
通过加载器D，由其根目录中的文件夹路径命名，可切换，一个更改重新加载它）。 核心是什么应用程序始终
需求和一切都建立在（线束，目录，访问，会话位置）;可选功能是插件（代码模式是
个插件）。 两者都使用完全相同的基元。

---

## 19. 在场

```ts
const viewers = self.derive([host.references(Notes)], ([refs]) => refs.length);
```

`host.references(Type)`(slice4b)是对此主机上类型对象的引用的JSON `Watchable`:
`{ params, principal?, incarnation }[]`（命名为`origin`直到2026-10-27）。 这是一个规则（所有者，2026-10-24）：主机的化身。
作为其调用者的引用会看到它，因此两个选项卡是两个源，并且访客的`ctx.get`显示访客的选项卡。 一个
在引用绑定时添加条目，并在引用结束时在该批处理中删除条目；在批处理时发现离开
正在发送下一批的土地（所以一个提交停留一个消息每个链接）。 由一个主机的引用共享的保留
（§7）是一个条目，直到保持结束：非最终版本在这里没有删除任何东西;本地，`self.get`,
私有重试、其他密钥和单独的下游保留不会被删除. 主机保持一个类型的列表从它的
首先打开`host.references(Type)`（每个询问类型一个小对象;条目来来去去与引用）。 **链接下降是离开**
（准确和简单）;平滑（电话交换网络）是UI的工作，例如取消查看器计数。 计数
每个人或起源是由应用程序从校长和起源。 没有消费者方面的流连忘返
（一个关闭的选项卡关闭它的链接）;提供者端`linger`保持一个刚刚关闭的对象温暖并保持worker活动
（第3节）。 取代存在，查看器和登录-放弃租赁。 "离开"永远不会从卸载中派生出来
（第21节）。 承认对象（第14片）的持有人从其第一个允许直到拒绝或其
结束。 事件订阅不添加存在条目、计数或主体（也不添加到`host.activity`，也不添加
revocation）：引用一次列出，订阅与否。

---

## 20. 投入运行工作

### 由其所有者保存的流量

```ts
start({ provider }, ctx)          → { id }                                  // uuidv7
LoginFlow {id}: state | { kind: "running"; step?: { id, … }; notices } | { kind: "done" | "failed" | "cancelled"; notices }
answer({ id, step, value }, ctx)  → ok | "step no longer active"
cancel({ id }, ctx)
```

UI监视状态；对一个已经消失的步骤的延迟或第二个答案被拒绝；基于承诺的回调（pi-ai的
`prompt`）留在所有者内部（其作业保留解析器）。 命令式消费者（测试、脚本、CLI、代理
工具）在相同的状态下使用通用客户端帮助程序，而不是第二个协议:

```ts
async function* steps(flow, ctx) {
  let last = 0;
  for (;;) {
    const s = await until(flow.state, (v) => v.kind !== "running" || (v.step && v.step.id > last), ctx);
    if (s.kind !== "running") return s.kind;
    last = s.step.id;
    yield s.step;
  }
}
for await (const step of steps(await ctx.get(LoginFlow, { id }), ctx))
  await login.answer({ id, step: step.id, value: answerFor(step) }, ctx);
```

不使用长期持有的服务器`step()`调用：链接丢弃失败，消费者无法判断它是否错过了
步骤；状态自身重新保持，`last`保持步骤不丢失或重复。

### 问题服务

另一种模式（`apps/p2/docs/questions.md`）：具有每个主体视图的共享存储（asker：`ask`;viewer：`open`,
`answer`)、类型问题(`text`、`select`、`confirm`)、现场观众策略(`first`、`quorum`、`all`),
重新附加`key`，截止日期，每个问题的授权，秘密编辑。 适合工具批准和一个问题
特工问在场的每个人。 它的存储必须存在于一个对象中（它早于"仅在对象中存在"）。

>**需要决定：流动的地方。**选项：(a)其所有者的键控文档；(b)对象`LoginFlow {id}`
 活到结束。 （作为对象的作业被拒绝，§15;作为其所有者的文档保存的流加上作业是可能的
>回答。)

---

## 21. 重新加载和推出

### 每个主机

`host.reload(facets, context)`(slice7b;decision"Slice7b's open points,as recommended"(1))取主机的
**完整的新插件集**在`load`之后：添加了一个没有加载的插件；一个加载了另一个facet值的插件是
更改（Chord比较没有代码）;一个作为非常相同的facet对象传递的是不变的和不变的（所有者,
2026-10-29：基代码每次传递其核心facet值）;一个加载而不是在其中被删除。 它解决了一个
一旦提交发生并且每个对象都接受了它的命运，就报告它的继任者记录了什么
一次找到的请求，重试其新尝试的第一次依赖性检查；它不等待对象上线）；
新代码失败的插件保留其旧代码，并在报告的`failed`中列出（每个插件，下面）。
重新加载每个主机一个接一个地运行;在`load`解决它抛出之前，一个无效的插件集也是如此
名称（在任何更改之前）;在`close`之后它拒绝`released/closed`;
`context`限制它（决定4：没有安装看门狗）：它在提交之前的中止拒绝`aborted`和更改
没有什么，提交后它只结束等待：它拒绝`aborted`与`details.committed`，一个`CommittedReload`
`{ added, changed, removed, failed }`命名提交应用的内容（插件组件采用它，所以稍后
重新加载永远不会传递一个提交的插件的旧方面；所有者，2026-10-30）。

```ts
type ReloadReport = {
  readonly plugins: { readonly added: readonly string[]; readonly changed: readonly string[]; readonly removed: readonly string[] };
  readonly failed: readonly { readonly plugin: string; readonly error: unknown }[];   // new code failed: old code kept, an added one left out
  readonly objects: readonly ({ readonly object: string } & (
    | { readonly kind: "restarted" } | { readonly kind: "ended" } | { readonly kind: "retried" }
    | { readonly kind: "parked"; readonly cause: FailureCause }))[];   // ended: its type removed, it ended before its fate started, or its fate's start threw (removed)
};
```

```
1. load      new bundles (the app's or loader's: a facet arrives evaluated); a plugin whose build or evaluation
             fails keeps its loaded facet (`reload(facets, context, { failed })`)
2. staging   every new setup into a staged table, and every affected object's new factory against a recording
             `self` (declarations only, nothing activated, bound or opened); a plugin whose new code throws keeps its
             old code, staging runs again without it, then the closure rule (below)
3. commit    one batch: the host switches to the new code atomically, a publication (7a)
4. after     each object takes its fate (below)
```

-**每个插件，从不全有或全无**（所有者，2026-10-30，决定"每个插件在启动和重新加载";取代7b的
  每个主机的回滚）：一个插件，其新代码在重新加载时失败（其构建或评估，设置或工厂的抛出
  在暂存中，声明错误，`checkAccepts`，两次服务的类型或注册表，主机上的远程类型没有
  主体或地址）保持其旧代码（其加载的方面，不变），并在重新加载的报告中报告
  （`failed: [{ plugin, error }]`，相同的列表`load`的报告有;一个添加的插件失败被遗漏）;staging再次运行没有它，重新加载的每个其他插件都适用。 **
  关闭规则：**更改的插件，其记录的请求不会绑定，因为他们需要的插件保持旧（或
  丢失）也保持旧，所以一个消费者与一个损坏的提供者一起编辑，继续处理它的旧代码。 在
  启动同样成立：`load`留下一个失败的插件，并与`{ failed: [{ plugin, error }] }`解决;它
  消费者等待`failed { waiting }`;`load`从不关闭插件的主机（基本代码决定其核心是否
  失败是致命的）。 一个加载器，它将插件保留在其加载的方面，因为它的新代码在暂存之前失败（其
  构建，它的评估）告诉主机与`reload(facets, context, { failed })`：主机列出它并应用
  关闭规则，它作为一个插件，其登台失败。 没有规则检测到的：消费者依赖于合同没有被保留的提供者的新行为
  更改（如在跨主机的部署中）。 运行时状态（注册表冲突、打开失败、迁移）按对象保留
  提交后（`onError`一如既往）。
-**Staging**运行每个新的设置（每个插件到自己的表中，合并;一个未更改或保留的插件加载
  条目被重用，其设置不会再次运行）到活动表旁边的暂存表中（类型与它们的工厂,
  `linger`和提供者，`bindProvider(contract, options.accepts)`；注册机构提供者；
  插件），那么，对于
  每个活的，激活的，停放的或失败的对象，一个改变或删除的插件的类型仍然服务，它的新的
  工厂与对象的params（和主体）对一个记录`self`：它记录文档，表格
  它用它们的版本、贡献和请求声明的作业运行检查
  尝试没有效果（声明两次；在稳定身份之外的持久数据；在
  主机生存期对象；一个文档或作业在一个较旧的版本，或在它的版本与另一个模式），并分发
  惰性句柄（`self.queries`，`self.liveQuery`和`self.count`其中：一个记录的`exposes`作出或改变
  没有列集绑定；当读取打开时检查列集，而不是由闭包规则检查）。 引用的句柄
  知道它的跟随成员（列表规则），它的有序成员（列表）和它的`queries`成员的名字
  声明（读者的）;列表，实时查询或计数只需要这样一个命名查询或对象自己的一个
  （`self.queries`），所以一个给出了其他任何东西（引用本身，一个没有名字的`queries`成员，一个名字
  未声明，方法，状态，键控，有序或跟随成员，表）在暂存中被拒绝作为尝试
  拒绝它，`self.query`也给出了一个命名查询。 **承认类型**
  （slice14§2.5）：它的新`admit`与录取声明的记录`self`运行;它的新
  只有当该值是在一个
  新的指纹的`admission`模式。 否则（另一个指纹；被拒绝的对象、停放的对象或
  失败）工厂没有排练，接受了限制：它的声明错误（`self.job`之间的拒绝
  它们）出现在其激活时，其请求在关闭规则之外。 分期是
  同步，所以没有请求或到达保持满足它一半完成（审计a1：模型§1的`installing`被削减）。
-**提交**（一批）：服务的类型成为暂存的类型（一个不变的插件的条目保持不变
  一个被删除的插件的注册表提供程序去（它的读者等待`not_served`），一个重新加载的插件替换了旧的
  （`RegistryRecord.serve`替换），重新加载的插件的facet贡献被插件（对象）替换
  贡献遵循它们的对象），每个已发布插件服务的注册表都组成一次（替换或替换的内容）
  移除的提供者和离开的贡献在批处理中被删除，§17）；移除的类型的存在
  不胜枚举。
  在批处理之后，每个对象都有它的命运，新类型的主机生存期对象开始（没有障碍），并且
  发布唤醒在重新加载服务的名称下索引的请求（从每个名称的索引中取出,
  `UnboundIndex.take(names)`，然后每个自己醒来，它的旧等待关闭时钟第一），拒绝持有这些名字重新运行他们的开始。 **重新加载
  不要在提交后中途拒绝：**批处理后的每个步骤都包含在每个项目中，就像命运一样
  （下图）：每个未声明的注册表的报告，每个新的主机生存期对象的开始，每个
  请求。 一个抛出达到一个（Chord中的一个错误：里面的应用程序代码，一个主键或一个绑定，是后面的
  Chord自己的catch）转到`onError`，下一个项目运行：`object_failed { broken }`用于新的主机生存期
  对象，至于一个包含的命运，`reload_step_failed { step, name, error }`为其他人。 它所触及的是留下的
  在一个状态下，主机继续从：一个新的主机生存期对象在抛出被删除之前（它可能没有
  尝试），并且由于没有任何请求主机生存期对象，它的贡献和例程保持不存在，直到一个
  请求重新启动它，下一次重新加载启动它，或者进程重新启动;一个wake抛出的请求放弃了
  它采取并以错误结束的任何对象（在索引之外，它不会等待任何人;一次保持发送`gone`）;
  注册表的错过报告只是一个错过的诊断，一个结束的请求的等待离开时钟，所以它永远不会
  报道`unbound_long`。 第一次尝试抛出的任何对象一次离开（在调用者之前创建的实例
  获取错误；抛出该删除是分开报告的，永远不会代替它），所以没有对象等待没有一个
  尝试，然而它首先被问到
  为（重新启动的准备就绪在其急切启动之前绑定新的主机生存期对象）。 一个`onError`可能会关闭主机
  同时：重新加载然后启动没有进一步的对象。
  **不包含`load`：**发布后的抛出拒绝`load`并使主机卸载(`reload`)
  拒绝运行），失败的启动：基本代码关闭主机，进程再次启动。 什么都不跑
  一半发布，这就是重新加载的遏制存在的目的。
-**命运**（分期计划它们：一个对象的类型被删除的结束，一个重新加载其新工厂的记录
  对任何其他请求；重新加载是重新启动还是重试是在启动时决定的，从对象的位置开始
  然后;不在重新加载中的插件的对象不变;决定"重新加载重新启动每个受影响的对象;
  旧工作在旧代码上完成"，它取代了纯交换）:

| 对象 | 命运 |
| --- | --- |
| 它的类型被删除 | **ended**：作为结束（本地关闭`end`，运行调用的调用者拒绝`released`，处理程序耗尽，内存文档消失，持久保留）;其持有者的请求没有结束：他们等待未绑定的`not_served`（§7） |
| 失败，停放，激活或等待其退避 | **重试**在新代码上（`ref.retry()`的规则，无论破坏它）;激活尝试被密封，其本地关闭`reload` |
| 活(土着或不) | **restarted**（下图）：它的旧尝试服务于旧的工作，直到耗尽并且它的继任者的请求准备就绪，以reload drain绑定为界;然后它被密封（in-memory job runs end `aborted { reload }`，persisted ons are stopped and restarted，R3），natives close `reload`，并且后继者运行其工厂并激活（documents stay;eager table migrations run as at activation） |
| 继任者的记录请求发现失败的重新启动，或新尝试等待依赖项的重试 | *****（决定4）：与原因一起报告;一旦依赖项存在，继任者就会激活 |
| 在它的命运开始之前结束（在它移动它之前的命运，下面） | **ended**:nothing starts;其标识的下一个对象从新代码开始 |

  重新启动的对象获得一个新的实例id（旧的激活链永远不会与之匹配）;重试的对象将其保留为
  任何重试都可以。 一个承认的对象重新启动为任何（切片14）：它的继任者运行新的`admit`，而旧的
  尝试排水，然后是新工厂；排水期间的决定改变立即密封了旧的尝试。 A
  路线的录取不需要命运. 再次检查新尝试的周期；`parked_long`不变。 实时查询没有
  土着人(第11节):继任者在激活时奔跑.
-**通过重新启动读取（切片14 §3.2, §5):** 已重新启动的命名查询提供程序不会重新启动其
  读者：当它的旧尝试结束时（在继任者准备表格之前，它承认的工作已经解决），
  对其查询的读取会离开商店的索引，读者会保留其最后的值;当继承者处于活动状态时,
  每个读取器读取其对当前参数的查询，并给出一个帧，或者当行相等时给出一个帧。 而
  继任者创建或迁移一个表，每次读取它都被保留。 具有`exposes`的表的重新启动所有者在其表再次绑定集
  准备：当它创建或迁移表时，其他所有者对它的读取被保存，然后再次编译和
  运行一次;一个读取使用的列已经消失或重新键入完全失败该读取（`invalid/args`），并且一组公开
  没有更多的失败它的读取`unavailable`，直到一个服务它。 在同一重新加载中重新启动的读取器打开其读取
  当表格准备就绪时，同时显示`loading`。 列表的结尾是它的对象，按列表的名称:
  后继者通过它打开行，另一个顺序或其他参数的结尾再次启动它。
-**命运从计划的顺序开始**，首先移除;重新启动的准备和继任者在每个命运开始一次
  启动，所以它们绑定的请求只满足新的服务类型。 **每个命运都是在它开始时决定的**:
  在它之前的命运可能已经移动了它的对象，因为分期。 删除源的`end`命运
  承认对象的承认读取重建该对象（`activating`：重试），或者，当它徘徊时，结束它
  (`ended`);一个对象是活的，当它的命运开始重新启动，任何其他重试。 应用程序代码在一个
  命运也开始了：当重新启动停止例程时，例程的中止侦听器，当重试密封例程时，打开器
  激活尝试，持有者被告知。 当它结束对象（它释放了最后一次保持）或失败时,
  命运从物体所在的地方再次被夺走，永远不会超过它：一个结束的物体什么也不开始，它的结束
  关闭它所拥有的。 每个拆卸在每个步骤（下图）都有一个所有者，由移动对象的任何东西接管;
  在运行应用程序代码的每个步骤之后，命运检查对象仍然有它在它之前执行的尝试
  替换它或注册拆解。
-**谁拥有跨越命运的旧企图**（排水沟：等待它的召唤；关闭：它的印章和它的土着人
  关闭；它的引用和重新启动的准备绑定：为继任者举行，*移交*）:

| 步骤（它运行的应用程序代码） | 排水沟 | 关闭 | 参考资料，准备就绪 | 如果应用程序代码移动对象 |
| --- | --- | --- | --- | --- |
| 重新启动：其例程停止（其中止侦听器） | 活对象的 | 活对象的 | 活对象的 | end或failure拥有所有的东西，就像任何活动对象一样（它的end的drain等待正在运行的调用，然后关闭本机）;命运再次被采取（ended：nothing;failed：retried） |
| 重新启动：排水开始（旧的工作路线到它），后继安装，`#endOld`和切换注册 | `#endOld`（`drainCalls`，以重新加载耗尽绑定为界;只有这样它的关闭才会跳过调用） | `#endOld`（密封，`close(reload)`） | 移交 | 无：没有应用程序代码在这里运行 |
| 重启：持有者告诉（他们的回调） | `#endOld` | `#endOld` | 移交 | 结束密封旧尝试（呼叫者拒绝），释放准备就绪（因此`#endOld`继续），关闭后继者（从不运行），并标记所采取的切换;没有任何开始 |
| 重新启动：准备和继任者开始（每次命运之后） | `#endOld` | `#endOld` | 移交 |  |
| 重试：激活尝试被密封（其打开者的中止侦听器） | 尝试的结束 | 移动状态：结束的拆卸，或重新接纳的重建（`close(end)`） | 同样 | 命运再次被采取：重新构建的尝试在新代码上运行，并且是重试;没有任何东西被注册两次 |
  | 重试：新的尝试安装，关闭注册，持有人告诉（他们的回调） | 接近尾声 | 一次重试（`close(reload)`，然后分离）：身份的结束；一个尝试在自己的步骤等待新的，一个停着的（它什么也没有打开）不是 | 随着关闭尝试在自己的步骤;一个停放的移交（在关闭后） | 结束放弃新的尝试，它永远不会运行;重试的关闭停留 |

  **移交**一旦它属于的东西结束（旧的尝试结束，停放的尝试一次）和
  对象的*当前*尝试接受它自己的请求（它的工厂的请求绑定，或者它被拒绝或失败，在它的
  准备超时也是如此），或者对象结束了；而不是在它的第一次依赖性检查时，一个准入停在加载上
  源在工厂绑定任何东西之前定居。 一个继任者在它绑定之前被替换（第二次重新加载，而
  第一个旧的尝试仍然会耗尽）将它传递给下一个，所以只有旧的尝试所持有的依赖永远不会
  之间结束（F-a，M§3.9）。 在运行之前放弃的尝试解决了对等待它的人的第一次检查（a
  reload的报告），但不需要任何东西。 **没有身份结束等待移交或继任者**：尝试等待
  它的身份在工厂之前就已经结束了，所以需要尝试接受它的请求的结局将等待
  本身。 交接等待结局，而不是相反的结局；结局（`#endOld`，被替换的尝试）
  关闭，结束或失败的拆卸）只等待旧的尝试自己的排水和当地人，有界（重新加载
  drain bound，`closeTimeout`），并为其承认的存储提交结算，其中没有主机超时限制，但
  等待没有继任者或交接。
-**一个命运永远不会停止另一个命运：**一个投掷到达命运的开始或重新启动的继任者开始是一个错误
  Chord（没有工厂或安装程序在那里运行，并且这样做的应用程序代码在Chord自己的捕获后面），以及提交
  站立;开始的重新启动已经关闭了新呼叫的大门，所以在它之后跳过继任者的抛出会
  保持他们的呼叫，直到进程重新启动。 每个步骤都包含：抛出报告给`onError`
  （`object_failed`，`broken`）和命运报告`ended`;重新启动或重试的对象被删除（其持有者
  等待并在提交后将其标识的下一个对象绑定在新代码上），同时结束命运的移除,
  抛出的步骤，不会再次运行;每一个其他的命运开始，每一个开始的重新启动都得到它的继任者。 什么
  在该对象上完成的左掷一半没有撤消，并且也报告了其移除的投掷：保证是
  其他命运和他们的继任者，而不是一个干净的失败对象。 在它开始之前发布的准备就绪（其
  object ended first）等待什么都没有，所以旧的尝试的结束立即进行。
-**旧工作**（决定"重新加载重新启动每个受影响的对象;旧工作在旧代码上完成"，规则2）：调用
  在提交和它们引起的每个调用时在对象上运行。 在一个主机上，他们通过`ctx`找到：一个方法的
  `ctx`是它的调用链的一个节点（它运行的尝试，然后是调用的链），所以一个调用,
  `ctx.get`或根范围给定的方法的`ctx`（`withoutAbortSignal(ctx)`为根）是旧的工作，而任何
  尝试在其链排水重新启动。 旧工作创建的对象在该工作时运行其第一个激活（
  opener的调用，给定其opener上下文的根，绑定打开的旧尝试，就像工作自己的调用一样）;它的后面
  工作是它自己的（第6节，"一个物体保留了它的创造者"）。 主机计数其排水尝试和旧
  调用它为其他主机运行，因此外部重新加载不走链。 跨主机消费者标记这样的调用`old`（§22）;一个
  提供者只从受信任的链接授予标记，并将调用作为旧工作运行，在调用运行时计数；中继
  将其从不受信任的链接中删除（页面不能声明旧工作）。
-**旧工作在旧尝试上运行：**旧工作在旧尝试打开的对象上的调用在那里运行，其
  句柄有效;旧工作的getter绑定它所服务的任何版本的尝试。 一个版本的吸气剂
  代码丢弃绑定打开的旧尝试或一次失败（`contract_mismatch`，从不等待代码更新）。 一个
  不存在的对象从新代码开始；它的请求像任何请求一样绑定打开的旧尝试（规则5
  下面）。 **新工作**（其他任何东西）在门口等待并在新代码上运行（以`readyTimeout`为界,
  `unavailable/park_timeout`）;显示`failed { waiting }`的停放后继者以该原因拒绝它。 一个电话
  永远不会在那里得到`not_ready`：当旧的尝试打开时，对链接的保持保持绑定，因此它的消费者看到
  `live`并发送;当持有然后离开旧实例时，它告诉消费者`loading`并保留调用
  仍在飞行中：他们继续在登机口等待（§22，决定"飞行中的呼叫在`loading`解除绑定后存活"）。
-**印章**（规则3）：旧的尝试被密封，一旦它自己的呼叫和旧的工作路由到它耗尽（一个呼叫
  在排水开始加入它之后路由）和它的**准备就绪**保持：其继任者的工厂在
  登台，一旦每个命运开始，每个都是活的，结束的或失败的原因，而不是另一个主机的
  版本偏斜（`contract_mismatch`或`unavailable/version`从远程提供程序，保持在`waiting`导致沿
  链;当该主机的重新加载降落时它会愈合）。 注册表请求不会等待（旧尝试的
  贡献保持它们）。 所有这些都由**reload drain bound**`reloadDrainTimeout`（主机选项）限定,
  默认5s，最多`closeTimeout`;应用程序套件将`timeouts.reloadDrainTimeout`传递给服务器和每个
  worker）：一个还在运行的方法被剪切`released`并报告`drain_timeout`;长时间工作属于作业。
  只有在印章之后，继任者的工厂才会运行，所以没有新的声明符合旧的工作：旧的工作写着
  文档和表格在他们的旧版本，和继任者迁移它写的东西。 准备就绪的绑定和
  旧尝试的引用只有在继承者自己的请求绑定后才被释放（一个仅由
  它们永远不会结束，M§3.9）;存在列表（§19）永远不会显示就绪绑定（它们不是自己的消费者）。
  继任者在请求持续时显示失败的请求（新调用获取原因，旧尝试的消费者
  看到失败），不再恢复；从旧的尝试结束，继任者自己的依赖
  检查决定它显示什么。 版本可以停留在由印章切割的呼叫（R15：其版本的文档或表格
  罗斯在那里抛出`released/version`）。
-**消费者同时**（规则5）：一个相同的主机消费者，其版本的开放旧尝试绑定看到对象
  `live`并遵循旧实例（其新代码可能会读取提供者的旧状态直到耗尽）;a
  引用或保留一个版本只有新的代码服务显示`loading`，直到继任者是活的。 在印章处
  旧的尝试不再是其持有者绑定的实例（`loading`;等待窗口插槽解除绑定的保持）;
  一旦它的承认提交发布，它就会停止更改，并且引用会从中获取最后的值。 当
  继任者上线他们按名称移动到其成员（从最后一个值的一帧;新绑定的成员
  lacks失败`invalid/member`;§7）;内部派生被重建;内存中的文档通过`migrate`迁移时
  新代码声明更高版本;`self.writable`从其新的初始值开始（决定2）;`retryOn`
  源重新声明。
-**贡献：**与当地人的旧尝试撤回其在印章（F-b）的贡献;一个没有保留
  它们直到它的继任者是活的，这在一个批次中替换它们，或者当继任者失败或停车时丢弃它们
  (F-c)。 **例程**在重新启动时停止;他们的调用与旧的尝试一起耗尽;继任者的开始时
  去生活。
-**Events**(decision"Events:fire-and-forget members"):一个重新启动的对象的旧尝试发出，直到它的密封,和
  绑定到它的持有者得到这些事件；它的继承者的事件去绑定到继承者的持有者（从
  他们的绑定的计数器值：没有重播）。 一个重新暴露的对象在其源的重新启动之后没有
  重新启动：其引用移动。
-**针对正在运行的主机数据操作**（决定"文档和表行可以属于主机"；规范
  `host-keyed/spec.md`§5）：重新启动的对象的后继者（在每次激活时）运行其加载阶段（水合作用,
  持久加载，表准备，实时查询加载）通过主机数据门：而导入或删除是
  独占它等待，因此它加载操作提交的内容；操作等待正在进行的加载阶段。 一个
  所有者为其表历史记录激活的正在运行的导入在导入成为独占之前通过门。
-**Reload cycles**（规则6）：在激活等待的对象上等待旧工作，通过其停放
  依赖关系或它的开启者等待的大门，在旧的尝试中，工作运行一次失败。
  `unavailable/reload_cycle`，命名链（`app.f(fresh) → app.p`：创建新代码的对象的旧工作
  需要提出的提供者）。 检查等待何时开始以及尝试停车或开瓶器何时开始等待
  在大门口。 什么留下Chord（根打开没有方法的`ctx`，Durable任务，应用程序的锁）和循环
  跨主机结束在重新加载漏绑定。
-**本机不保留跨重装按名称：**本机没有行，事务或模式，所以旧的和新的代码
  不受检查地交错。 在实践中，重新启动成本很低（Durable线束是基本代码，终端PTYs live
  在他们自己的过程中，模型运行时，沙盒和搜索索引以毫秒为单位重建）;重新加载插件
  拥有SSH连接或中继套接字伤害。
-**客户端主机上的UI**（决定"Slice11，P4"，由"教程间隙"（1）细化）：页面或终端应用新的
  插件脚本与`host.reload`，作为任何主机;UI从其注册表重新呈现并保留外部的内容
  更改的插件。 一个重新加载的插件的组件是一个新的函数，所以反应（或一个终端范围重新打开
  应用程序）重新安装它，它自己的状态（`useState`）重新开始。 什么必须生存一个插件更新（半类型
  消息，滚动位置）是**页面状态**：客户端主机按键保存的值（`usePageState(key, initial)` in
  `chord/react`，`scope.pageState(key, initial)`在`TuiScope`上，每个主机一个存储），任何相同的主机值，从不在
  线，未被重新加载并随页面一起消失（页面重新加载，终端的新基本包）。 拒绝：反应
  快速刷新（在每个web构建中进行Babel或SWC转换，当钩子更改时很脆弱）。
  **一个退休一代的代码被释放**（决定"在客户端重新加载后收集的退休一代"）：一个
  被替换的插件脚本的关闭保留了该脚本的整个模块范围，因此客户端保留的任何内容都可能包含一个
  通过申请。 客户端将其页面开始的脚本从引导程序中取出一次(`chordPage.queued`
  清空，没有副本保留在它的选项，循环或更新;静态客户端保留none）并仅保留插件的脚本
  当它运行的时候。 其主机的**重新加载状态**为页面状态(`reloadState(host)`,key `chord.reloads`:`{ revision,
  applying }`): the revision moves when the client starts applying a set and again once the reload settled, `request.origin`
  在两者之间;应用程序读取并遵循它（`read`，`subscribe`;应用程序的持有引用，p4，每次移动都会耗尽）;只有
  客户端移动它（`applying(host, apply)`来自`chord/surfaces`，也用于自己重新加载页面主机的测试）。
  React保留组件之前的渲染（它的备用光纤：钩子状态，效果，它删除的子级），直到
  组件渲染了两次，因此持有替换的注册表值或语言的读取器保留旧代码：每个
  Chord阅读器（`useWatch`，`useRegistry`，`useMessages`，`usePageState`;一个应用程序自己通过`useSettled(value)`,
  给定稳定的快照，从来没有一个包装每个渲染）提交一个新的值（由`Object.is`，作为反应
  比较快照）当一个应用程序正在进行时，或者在一个应用程序结束后首先渲染自己两次，每次在
  它自己的提交，由它自己的被动效应驱动（没有定时器，没有全局的；一个从不提交和
  StrictMode的第二次运行没有改变什么;一个读者移动到另一个主机重新开始）。 外部的值更改适用
  仅此而已。 `t`和`t.render`在每次调用时读取主机的语言（`t.reading`），因此翻译器保持过去
  更改（挂载的回调）不保留`Language`。 **不包括：**申请结束后读者的更改
  重新启动对象的继任者带来（它的贡献取代旧的尝试，一旦它是活的）只有当它
  是读者自申请以来的第一个变化;在同一读者的不相关的变化之后，以前的值保持不变
  在它的交替，直到它呈现两次更多。 它的兄弟姐妹：UI旧的尝试在重新加载后仍然有贡献
  解决（直到它的继任者是活的）是从退休的一代中提取的，并且可以在
  应用程序的最后一步;一个应用程序的徘徊保持那些，只要它保持任何发布的参考（p4的持有商店：最多30
  s），然后让我们走：有界，没有增长。 记忆化的子树是应用程序的：它呈现的另一个插件的内容被解析
  在读取它的组件内部的id，而不是保存在道具中；在反应的`<Activity mode="hidden">`下的组件运行
  没有影响，所以它在显示时定居。
-**暂存期间无工厂试用、无迁移试运行、无消费者合同检查：**暂存记录声明;
  不兼容的使用者在绑定处等待（`failed { waiting }`，`contract_mismatch`）；加入持有远程的引用
  对象（§7）不会根据提供者的新合同进行检查，而旧的尝试仍然服务于其保留。 该
  一个例外是关闭
  上面的规则：当重新加载的插件失败时，更改的插件的记录请求将被检查为绑定。
  检查一下，让它变老。
-**启动屏障**（主机启动和第一次加载;依赖关系模型§6，决策（a），切片7a）：`load`运行facets'
  设置（其中包含启动数据的核心方面）和**在一个批处理中发布**它们（提供的类型）,
  登记处服务和组成一次，表格中的贡献）；等待出版的请求是
  放置在该批次之后（持有和`host.hold`只等待发布，从不等待屏障：两个主机
  谁的对象需要彼此的类型开始没有死锁）。 然后它激活主机生存期对象和
  解决当每个都有它的**第一个结果**：生活，失败了自己的原因，或停在没有阻止者是一个
  本地对象仍然没有它的第一个结果（`local`：在这个主机上执行，一个键控引脚仍然加载在这里
  包括；在另一个主机上或在失败的依赖项上的等待结束了第一次通过），或结束了（`host.close`解决了一个
  等待`load`)。 每个对象一个第一结果信号，与依赖者等待的准备情况分开，计数一次,
  从未重试过。 所以`CodeMode → Harness`等待线束的结果。 **它的承诺：**每一个
  host-lifetime对象在这里进行了第一次尝试，并且那些上线的人的贡献在他们的表中;
  **不是**每个将到达的工具（一个停放或缓慢的贡献者，在`onLive`，MCP中发现的工具）：什么是第一个回合
  需要是p3的明确入学检查。 基本代码在`load`之后调用`harness.resume()`（线束是一个普通的
  打开Durable的host-lifetime对象在屏障期间暂停；owner,2026-10-21,refines R17)。 没有什么等待
  对于具体贡献：缺少的内容显示它的使用位置（第24节）。 失败的插件报告与
  他们的错误。 重装不需要障碍。

### 跨主机推出

-**推出是应用程序的**（决定"切片7b的开放点"（3））：它按顺序在每个主机上调用`host.reload`,
  服务器，然后是工人，然后是客户端；Chord保证每个主机（暂存，提交，一个失败的插件保留在其旧的
  码）。 插件组件的`rollout`（slice7c）运行这样的步骤。 安装从不等待激活（逆序推出将
  死锁）。
-**每个主机只知道它自己的安装**（模型§5）：直到它的重新加载提交（而应用程序捆绑，之前
  `host.reload`），一个不符合其运行代码的持有被回答`failed { waiting, version }`和提交
  唤醒它（最多一次安装的昙花一现;登台本身是同步的，审计A1）。 什么是消费者
  另一个主机看到以下§7：保留并新鲜绑定，而其版本被接受`failed
  { waiting }` (`version`, `not_served`)否则，由服务它的安装再次绑定;一个消费者，其自己的
  代码移动到一个新版本释放其旧的请求，并使一个新的。
-**在一次推出中主机之间的合同更改会留下空白**（决定"推出顺序不变；没有`loading`
  grace"）：较早步骤的使用者，其较晚步骤的提供者移动到新版本等待
  提供者的步骤（服务器优先：worker类型的服务器消费者）。 重新启动的消费者准备就绪等待
  其他主机的版本拒绝，所以它的旧尝试同时继续服务，直到重新加载耗尽绑定;过去它，或
  对于同时创建的使用者，引用等待`failed { waiting }`及其最后值。 `accepts`不能
  在一次推出中缩小差距（旧的提供商从不提供新版本）。 食谱：两个适用，
  提供者首先（服务新版本并接受旧版本），然后是其消费者。 入学来源
  `accept`他们以前的版本（§6）：拒绝的版本是一个失败的来源，它密封了它的读者。
-**应用程序的加载程序保持自己的职责：**所需的代码集，在facet捆绑包的内容哈希（一个
  未更改的服务器重新启动不会重新安装任何东西）、序列化安装、启动或重新连接安装
  当前设置在任何东西被路由到它之前，一个被拒绝的自己的安装失败了它自己的请求的原因。

### 用户在重新加载过程中看到的内容（所有者，2026-11-04）

Reload和使用应用程序的人之间的契约：通过一个真实的页面和一个
工作者（重新加载套件），不仅仅是通过单元测试。 "页面"是通过链接（浏览器页面，终端）的任何客户端;
"调用"是从中调用的方法。

| 零钱推出 | 什么停留在屏幕上 | 电话 | 国家 |
| --- | --- | --- | --- |
| 新构建、评估或暂存失败的插件 | 一切;插件保留其旧代码，错误报告给应用程序（在该页面中报告一个页面自己的评估失败） | 未受影响 | 未受影响 |
| 服务器上的纯代码（没有本地代码）或工作程序（重新启动） | `live`与最后的值（以及旧代码仍然提交的内容），而旧代码耗尽，直到`reloadDrainTimeout`;然后简单地`loading`;然后从新代码中获得一个新的快照 | 正在运行的调用，以及它们在任何主机上引起的调用，在旧代码上完成（最多 `reloadDrainTimeout`，则 `released`到达的呼叫同时等待（提供者主机的 `readyTimeout`）并在新代码上运行;从不 `not_ready` | 文档和表不变；`self.writable`值重新开始；内存作业运行结束`aborted { reload }`，它们的`finish`在新代码上 |
| 代码持有本地（重新启动） | 作为纯代码；旧代码的本机在印章处关闭（`reload`），新代码在新快照之前打开 | 作为纯代码 | 作为纯粹的代码;当地人重新开放 |
| 合同更改新代码仍然是`accepts` | 旧页面通过映射继续工作 | 通过映射回答 | 不变 |
| 服务于接纳源的代码(第14片) | 没有任何东西，而源只重新加载（最后的决定被保留）;失败或停车的继任者，或读者版本不适合的合同，密封读取它的对象，直到它愈合 | 在印章上拒绝了`unavailable`，但承诺的呼叫除外（§6，"承诺应答的呼叫"） | 不变 |
| 不接受合同更改或删除类型 | 引用使用其最后一个值(`failed { waiting }`)等待，直到页面的代码更新或类型返回 | 调用一次失败，原因（`contract_mismatch`，`unavailable`未服务；§7） | 不变 |
| web或终端插件 | 其他插件不变，滚动保持；重新加载插件的组件重新加载；一个页面在重新加载之前获取插件的新样式表不活动（在旧样式表旁边，最多10秒），用新代码应用它，并在重新加载后一帧（一个新脚本失败的插件用旧代码保留旧样式表，新样式表从不应用）；重新加载的引用如果加入一个已经存在的合格远程对象（§7），则立即生效，否则它会看到该对象的加载或失败，或重新保留；限制：一个对象贡献的ui会一直保持到它的后继者是活的，并且在重新启动期间可以显示unstyled | 重新加载的插件的调用如上所述 | 组件状态重新开始;`usePageState`/`scope.pageState`。 |
| 基本代码（应用程序的客户端和worker条目，Chord，React） | 通过重新启动服务器来应用：应用程序回答"需要重新启动"与更改的文件（套件的`applyChanges`，`restartNeeded`）并重建任何东西（套件在服务器侦听后立即构建基础捆绑包和每个工作者类型的工作者基础;没有重新加载应用它们，并且一个工作者分叉同时运行服务器的启动代码）;页面重新连接到一个新的基础并重新加载（终端重新启动其沙箱）：唯一的情况是丢失屏幕上的内容 | 飞行中的呼叫以链接结束 | 页面状态丢失；内存服务器和工作线程状态丢失；存储不变 |

顺序：服务器，然后是每个运行的worker，然后是客户端的脚本。

### 加载插件和重新加载循环(slice7c)

-**没有开发/prod拆分**（所有者，2026-10-30）：Chord应用程序是自我修改的（所有者或代理编辑插件，而
  它运行），所以寻找，构建，加载，观察和推出插件是核心机器：一个组件,
  `chord/plugins`(`src/node/plugins/`,Node-side;内核保持可移植性，并采取切面，但他们
  进行了：测试中的静态导入和Durable对象的工作原理相同）。 重新加载保持明确：观察者标记,
  永远不适用。
-**插件**是应用程序根目录中的存储库的文件夹，每个方面都有一个文件，用于应用程序名称
  （决定"插件是存储库的文件夹"）。 自己的`package.json`有`chord.plugins`的根是一个
  存储库；否则顶部的每个文件夹都是一个（顶部文件夹`@scope`保存存储库，就像`node_modules`一样）；
  自己的`package.json`无法读取的root被报告，它的文件夹都没有在另一条规则下。 存储库是
  它的`chord.plugins`列出的文件夹（一个glob下面的链接在它里面），或者，没有列表，一个插件，其方面
  文件位于其顶部或`src/`;每个插件没有`package.json`。 Chord按插件内的文件夹路径命名插件。
  根（`notes`，`acme-suite/polls`）：构建，标记，重新加载报告和安装知道它;通过目录找到
  列出（没有源解析；第一个根赢得一个路径，一个堆栈中的根更具体的一个："发现"
  下面）。 插件如何命名它们声明的是应用程序的（p4:
  `plugin("<name>")`);插件之间的依赖关系在运行时通过合约名称解析。 一个插件携带合同
  它是针对（决定"合同来自插件代码的来源"）编写的：一个根导入的插件
  彼此的文件按相对路径（复制到导入器的脚本中）；其他人将合同作为npm依赖项
  一个固定的版本（内置于slice12中，它通过插件名称删除了slice10的导入）。
-**选择插件文件夹：**`{ path, only: ["notes", "suite/polls"] }`通过确切的插件发现这些文件夹
  名字在那个根。 没有`only`发现采取一切如上;`only: []`采取什么。 一个不是
  插件文件夹（也是单文件插件）是一个发现问题。 其他文件夹既没有插件也没有问题,
  即使在一个必需的根。 根的合并规则适用于选定的插件（第一个根，或更具体的
  一个堆栈的根目录）；一个被遗漏的文件夹没有名称，并且在它的堆栈中没有声明（一个损坏的存储库的声明涵盖了
  其中只有选定的名称；为选定的名称访问的存储库作为一个整体进行检查：无效或空
  上市，或没有插件，是它的问题，并声称这些名称）。 一个存储库的根只访问一个
  带有名称的选择：使用`only: []`，它的列表不会被读取，所以即使是一个损坏的列表也不会报告任何内容；一个选择
  访问一个损坏的报告根的问题，它声称所选的名称，并且只有在必需的情况下才是致命的
  根。 选择既不改变根，也不改变它的插件可能导入的内容。 守望者仍然扫描树，但
  文件夹中的条目`only`遗漏不提高`set`或标记插件只是在那里。 从一个复制的文件
  通过一个正在运行的方面（通过相对路径或通过应用程序的API）仍然计数：对它的编辑或对它的更改
  目录的列表弄脏了读者。
-**Loader D：**每个方面一个esbuild脚本（它自己的文件，其他插件的复制文件，它的npm `dependencies`
  内联；主机包、`chord.external`包和外部节点内置，在评估时传入；
  应用程序提供其主机包的名称（`hostExports`，读取主机加载它们的位置），主机包的ES导入
  这是一个ES模块通过一个存根重新导出它们，所以它缺少的名称的导入失败了构建，命名
  文件和名称：决定"插件导入其主机包缺少的名称失败构建"）;每个方面
  种定义一次，`kinds: { <kind>: { platform: "node" | "browser", hostPackages } }`(切片11);用
  `vm.Script`在一个稳定的文件名下（插件，种类，摘要）；没有模块映射：旧的世代被GC回收
  一旦没有任何东西持有他们的关闭（页面的："客户端主机上的UI"，§21）;v8的编译缓存在
  组件被创建；使用应用程序的代码缓存（`codeCache`，目录上的`CodeCache`），平面编译
  从插件保存在那里的编译代码，种类和摘要（决定"一个方面的编译代码保存在
  盘"）。 `pluginFile(path)`解析调用facet自己插件的文件，因此facet绑定到
  它的插件目录：在主机（`createPluginRuntime`，一个工人的）上加载附带脚本的运行时保持一个
  仅当插件的脚本具有相同的摘要并来自同一目录时，才在重新加载时加载facet
  （`plugin.dir`;决定"一个方面绑定到它的插件的目录"）：从另一个根发送的相同脚本（
  根赢得了插件的路径失去了它的副本）再次评估，一个改变的插件，所以`pluginFile`命名新的
  目录。 内容摘要保持脚本自己的（其中没有检出路径）。 运行时报告主机运行的内容,
  `runs(host)`：每个加载的插件的脚本摘要和目录，从上次确定的加载或重新加载开始，从不重新加载
  仍然悬而未决（§23，决定"工人说它运行什么"）。 插件的依赖关系是最近的依赖关系
  `package.json`在其存储库中的平面文件或以上，在其安装顶部安装一次
  （`installDependencies`，如coding-agent所做的那样：`--omit=dev --legacy-peer-deps --ignore-scripts`;安装顶部是
  工作区顶部列出`package.json`，匹配为npm匹配`workspaces`，否则它自己的文件夹），所以插件
  共享一个`package.json`共享一个安装。 为插件安装的是它的包的哈希（它的字节，与它的
  当这是另一个文件时安装top's）：每个发现都会比较它，所以其他字节（第一个`package.json`也是）询问
  对于一个没有事件的安装，并且一个安装计数它自己的发现读取的字节，一个稍后的编辑再次询问；
  安装重新构建其构建从该顶部捆绑包的每个方面。 esbuild是一个可选的对等依赖项。
  一个新的存储库来自git（一个ref的浅获取）或npm（打包的包，它的脚本不运行,
  提取）：`installPlugin`将其放置在根的隐藏文件夹中，在发现看到它时检查它，将其重命名为
  放置并安装它的依赖项；`fetchPlugin(source, dir, ctx, { npmCommand, maxUnpackedBytes })`是它的获取
  单独而言，对于在读取存储库之前检查存储库的应用程序（惰性预览）：它将存储库写入
  `dir`（制造：一个现有的被拒绝），没有其他的（没有发现，没有命名，没有依赖），拒绝一个npm
  其存档包含超过绑定解压缩的包（其条目及其tar头，从
  gzip流：最提取它可以写，无论标题声称）在提取它之前，拒绝与
  `FetchRefused`（`reason: "unpacked_too_large"`，`max`）：应用程序用自己的话告诉拒绝，除了一个
  失败的命令。 每个命令
  安装（git，npm，tar）在自己的进程组中运行（`command.ts`;通过`taskkill`的进程树上
  Windows），无论它开始和等待的是什么，它的杀手也是如此，当上下文中止时（用它的
  原因），它的输出在失败的消息中有界到它的最后64kib。
-**重新加载循环：**标记说明应用程序会发生什么变化，通过比较磁盘和运行的结果（决定）来计算
  "One file watcher:changed is what different from what runs"），从不从文件事件锁存：读取（Windows报告
  一个作为事件），一个`touch`，一个`chmod`，一个签出或保存相同的字节标记什么都没有，一个变化和它的
  恢复不留痕迹. 一个文件观察器（`src/node/files/`;应用程序从`@earendil-works/chord/files`制作自己的文件）
  将磁盘上的内容保存在根目录（但已安装的目录）、基本目录和链接的插件存储库下
  从文件的根目录和目录之外运行的内容读取：每个条目的种类和邮票（设备，inode）,
  大小，修改时间），每个链接的目标，每个目录的名称以及某人比较的每个文件的哈希值。 一个
  `fs.watch`事件，任何类型和任何名称
  或者没有（溢出），只要求它再次查看：对它所关心的树或目录进行删除的重新扫描，
  列出和统计信息，并读取比较的文件，只有当它的邮票改变或当它是活泼的（在5秒内修改
  刻它的散列被采取：相同大小的快速重写可以保持邮票）。 Windows和macOS用
  一个递归监视（在Windows上，一个目录上的监视可以防止它的祖先被重命名：一个在树的顶部
  离开插件文件夹可重命名）;Linux和Android每个目录一个手表，在扫描列出它之前制作（节点的
  递归观察那里（`node_modules`）;每个目标的祖先都是单独观察的，所以一个目标被移除或制作
  再次被看到。 每个手表一个目标的第一次扫描需要是在扫描列出它所服务的（它的祖先）之前进行的
  和一个递归手表第一，每个目录在它的其他地方列出之前）：一个变化之前的手表在
  列表，一个在它之后是一个事件，所以服务器的开始扫描每棵树一次（一个稍后制作的手表，一个事件或一个
  替换的目录，仍然要求重新扫描它所服务的内容）。 重新扫描要求一些路径扫描这些路径，而不是
  复盖它们的树：构建的视图其文件夹的子树，其复制文件所在的目录的条目
  和它的链接；重读和新想要的文件他们自己的条目（决定"一个扫描服务器的开始"）。 什么都没有
  在`node_modules`或`.git`下被监视、列出或读取；依赖项被安装更改；两个名称都不在任何
  清单。 也不是一个发现的目录插件的`test/`文件夹监视一旦发现发现插件（没有构建读取
  一个插件的测试）：它保持它的父项，但没有树列出它，它下面的事件不涉及树；一个构建
  从一个读取它从那时起观看，并再次与它列出。 重新扫描的部分保持它的
  目录的列表与它找到的内容一致（一个新的目录在它的路上被整个扫描），所以名字永远不会不同意
  参赛作品。 只有当应用程序标记它时，才会安装根（`{ path, installed: true }`：随应用程序一起发布，已更改
  只有通过升级，重新启动）;Chord从路径中推断任何内容，并且每个其他根都是source。 已安装的
  根的插件，以及它链接的插件，被发现一次并构建，从来没有看过或比较。
  -**一个方面运行**的是它的运行记录：该类型的第一组（首次使用：主机加载的内容），然后
    什么推出运送到每个步骤的每个主机（`rollout`）：其构建读取的文件与字节的散列
    它读取（它自己的和复制的），它的导入和它的facet文件通过的链接的目标（每个链接
    在一个链中，一个目录也像系统跟随它们一样，从esbuild选择的路径中：它的分辨率保持不变
    链接，并且每个文件都通过它的真实路径交还给它，所以模块是没有链接保持的）,
    插件文件夹外的每个目录的名称，其中一个文件位于（以及该目录的父目录）。
    一个`index.*`文件：`shared/foo.ts`（`shared/foo/index.ts`更改`../shared/foo`解析为的内容），其
    插件文件夹的文件，但它的`test/`文件夹的（从不是文件夹视图的一部分;从它读取的构建列出了
    文件夹和它下面的每个目录代替），这三个文件观察器的布局在构建时显示了它们
    开始并在结束时重新扫描它们后仍然显示（其视图）。 一个开始没有显示的部分（一个目录没有
    列出了，一个链接还没有读到）或者在构建运行时发生了变化，也是一个回来的链接（
    链接切换和恢复：布局保持每个名称设置和每个链接目标作为一个对象，直到它改变，所以
    开始和结束通过身份进行比较）：最多一次额外的重建，从来没有一个决议祝福构建所做的
    不做（一个`foo.ts`删除，而esbuild采取`foo/index.ts`，在推出之前）。 限制：改变撤消
    再次在两次扫描之间，由esbuild单独看到，没有看到。 `node_modules`或`.git`中的任何内容都不是视图的一部分
    （从未观看：链接到`node_modules`的插件永远不会比较）。 插件文件夹永远不会嵌套（发现拒绝
    重叠的插件），所以一个文件夹的文件是它的插件单独。
  -**一个插件是脏的**而一个方面的记录不同于磁盘（一个文件的字节，消失了，一个链接的目标，一个列表，一个
    文件在其文件夹中的任何位置添加或删除，资产也是如此），被构建为另一个插件记录（`samePlugin`：其
    文件移动，另一个根赢得它），或者一旦它的第一个集合存在就丢失了（一个插件发现了，
    失败的第一次构建；在一个类的第一次设置之前，它没有任何东西运行，所以没有任何东西是脏的）；虽然它仍然运行
    发现不再有它，在一个种类的当前集或运行记录（删除交付：每个构建名称
    它被移除，每次推出都会再次运送移除，直到一个人将其交付给每个种类的主机，一个主机
    如果一个步骤的重新加载不提供该步骤的任何类型，它的记录只有在那时才会发生）；或者当它持有一个
    锁存标记，磁盘无法显示的东西：失败的构建（直到它的成功构建到处运行，它的第一个
    构建），一个方面，一个更新的构建在推出时被取代，一个插件目录发现的文件的副本
    更长的时间（一个删除的插件的读者，标记在发现目录消失，一个构建或一个
    安装，或者当一个在目录之前复制它的构建在之后开始运行，并由每个构建构建
    虽然未命名，直到他们的标记清除），安装它的依赖项（它的插件，每个正在运行的方面
    从该顶部捆绑一个包，并在安装之前启动一个构建，然后运行它）。 锁住的标记清除
    一旦它的插件的每个方面运行，每个类型的集合存在，来自一个在标记之后开始的构建
    （一个计数器，仅用于锁定标记：构建运行时的标记集在构建的推出中存活，还有一种
    第一组永远不会清除另一种方面仍然需要的标记）。 一个插件，其较新的构建已发布，但没有
    已知到处运行是肮脏的（一个从不到处运行的方面，当主机拿走它时：它的插件可能会运行
    在那里，所以它的移除正在等待，直到交付；没有一个主机没有跑到任何地方），并保持这样，直到推出船
    在任何地方都有一个已知的构建：在主机上失败，一个没有步骤的构建类型，一个步骤后停止的推出
    运它，一个构建的副本推出（没有构建观察者知道），一个主机重新加载单独（`reload`）。 编辑
    在构建过程中不需要规则：对文件的编辑，构建读取后读取的文件与构建的记录不同
    推出带来了恢复到构建读取与之匹配的内容。
  -**安装**也计算：一个插件要求一个，而它的`package.json`的字节（与它的安装顶部的
    当这是另一个文件时）不是安装的文件（第一次找到，或者最后一次安装读取它们）；恢复
    清除。 安装的内容按物理插件（其名称和目录）保存：在另一个目录中找到的插件
    在它的名字下（一个链接翻转到一个新的副本，另一个根的副本赢得了这个名字）是一个新的副本，它的包
    按找到的方式安装（无，当它没有时）；第一个`package.json`添加到位要求安装；安装
    只有当它仍然在它运行的目录中时，插件才会结束。 字节是最后一个发现的
    （当发现读取链接时，每个文件都被观看），直到发现时要求扫描
    读过他们的任何邮票（一个它无法到达或阅读保留他们，直到下一个发现）；链接是
    接着是一个组件,一个链接的目录也是. 一个安装计算它的发现读取的安装在
    一旦，无论它的调用者下一步做什么，然后验证：它运行时所做的编辑再次询问;它弄脏了插件
    然后在其顶部安装（而不是同时赢得名称的副本）以及那些运行代码捆绑的代码。
    **`set`**（再次发现）被锁存：当一个条目来或去发现所看到的地方（在每个
    插件：根目录下的任何东西或从外部链接到一个存储库下的任何东西，仅限于所选的`only`
    文件夹和条目和清单在途中;插件的文件夹或其`src/`，顶部的facet文件
    或者在它的`src/`中，一个单文件插件的文件）或一个`package.json`插件从其存储库安装,
    通过其链接保存其他字节（每个组一起编辑；它链接到的文件的编辑或链接
    切换到其他字节）;由读取每个根并在其之后启动的发现清除。 安装顶部没有
    发现的插件有任何更多的被遗忘（在上次安装之前启动的构建在运行时被视为过时）。
  -**`base`**名称更改基本代码（应用程序重新启动其主机），文件，按顺序（空时无），
    与正在运行的基本工件读取的字节不同（每个基本包都对其加载器手中的esbuild进行哈希运算；
    服务器自己的代码在启动后通过捆绑其条目来记录，没有写入或运行），都没有了，或者是
    基本目录中新的源文件（start的清单缺少的文件，无论基本包的记录名称如何）,
    每个命名一次。 它是一个数组，一直保存到文件进入或离开它：插件标记的更改只发布
    具有相同`base`的标记，并且将标记保留为没有任何内容的更改。 身份持有
    在观察者的主机上;一个链接上的跟随者每帧都会得到一个新的数组。 跟随标记什么也不读。
    一个基本读取的文件和一个插件同时使用标记(一个API重新导出插件文件). 一个例外，锁存：一个文件
    在进程启动后，时间戳显示编辑的服务器自己的代码被记录为不同的代码
    它的字节，因为节点可能加载了扫描读取之外的其他字节;`base`将其命名，直到下一次重新启动，甚至
    当它的字节恢复（确切的规则：`src/node/app/README.md`，"插件"）。
  -**应用前的每个保存计数：**应用（`Plugins.apply`）首先验证：每个目标都被扫描，每个
    文件a记录名称（运行面、基本记录、包）被读取并散列（以64kib为单位）
    步骤，所以事件循环在一个大文件的步骤之间切换），所以一个事件尚未传递的保存，或者是
    丢失，或一个保持文件的邮票计数。 一个申请是罕见的，是一个小姐将船舶陈旧的代码的一个时刻;
    在应用之间，扫描信任邮票，除非它是活泼的。 `changedBase(context)`验证相同的方式和名称
    文件：应用程序回答"需要重新启动"（决定"基本更改回答需要重新启动"：没有基本是
    重建或重新启动，任何基本更改都通过重新启动应用），与标记的`base`持有的数组相同；
    也应用答案（`restartNeeded`，经过自己的验证）。 每个观察器读取一个限制器，最多8个
    一次打开（读取在libuv的threadpool上运行，默认情况下为4个线程：更多的线程在飞行中增加没有吞吐量，而每个线程
    保存一个描述符；每个路径仍然被读取，每次8个），每个路径打开而不阻塞，并检查为
    它的描述符上的常规文件（一个管道放在文件不同的地方）。 没有找到描述符的调用（进程
    没有答案：在那里看到的东西会留下来，下一次扫描会再次出现，每条这样的路径都会出现
    一个扫描报告在一个报告（`PluginsError` `compare_failed`）中。 扫描运行时关闭，验证或
    `changedBase`以关闭的原因拒绝；一旦关闭，`changedBase`就会回答观察者所知道的
    很近，什么也没读。 应用程序在其推出之前关闭，不运行任何步骤；构建或发现在
    关闭什么也不留下。 一个无法观看（系统限制）的观察者报告`watch_failed`一次;它的手表
    停止，它的扫描在验证仍然看到每一个保存。
  -**发现**不看它读什么：每个构建（应用程序，重新加载）再次完全运行发现
    在根上，但安装的根（每个列出一次，它的第一个完整的列表保留），在根的第一个之后
    扫描并获取其结果：无论发现什么，构建都会找到任何布局。 构建的插件
    否则，现在用它的新记录再次构建：它的文件移动，或者另一个根用相同的文件赢得它（它的
    导入规则是根的），或者它的要求被改变（应用程序的选择，否则它的根的）;一个目录插件
    谁的`package.json`有其他字节要求安装（每个插件使用该`package.json`），以及一个
    成为一个单文件插件失去了它的安装标记（它没有清单安装）。 **根在堆栈**(`{
    path, stack }`，ERNDL-1839：Pi自己的插件根在家庭共享的插件上，因为技能和提示最重要
    具体副本）：在一个堆栈的根中，较早的是更具体的，而一个插件的名称是
    它的堆栈持有，或声明有一个损坏的文件夹，是阴影：列出分开（`shadowed`，与持有的路径
    的名称），没问题，从来没有建成。 没有插件的存储库文件夹（无效的`package.json`或
    `chord.plugins`，没有facet文件）声称它的名字和它下面的每个名字（`suite`涵盖`suite/polls`，`@acme/polls`
    never `@acme/polls2`);一个列出的文件夹或一个没有插件的单文件组声称它的名字;一个根的
    声明只计算堆栈的后面的根，最早的声明涵盖了命名它的阴影的名称。 所以一个
    更具体的副本保留名称：在发现时没有加载任何内容，并且它的问题显示（与构建不同
    这在重新加载时失败，这会保留插件的加载方面：保留旧代码，而不是发现采取其他副本
    再次）。 在不同堆栈的根之间或没有一个被取的名字仍然是一个问题;重叠是一个问题之前
    任何阴影，所以一个物理路径有一个所有者（通过根到达的单个文件和指向它的链接）。 A
    shadowed plugin仍然拥有它的路径：它里面的编辑什么都不要求，一个facet文件来或去引发`set`,
    它的一个文件的副本仍然是它的根。一个问题命名了它的列表报告它的根，并且在
    存储库，它来自的顶级`entry`（存储库文件夹或链接，`acme-polls`;合并的问题
    丢失插件），所以一个应用程序通过列出来归因于一个问题，而不是通过真正的路径。 名称下更改的记录
    （另一个副本赢得了它，或者它移动了）在该发现中删除了名称的构建，这些构建也在任何发现之前进行
    kind的第一组读取它们。 发现遵循文件观察器的读取规则：它的每个调用都有一个描述符
    在构建的上下文和组件的关闭下观察器的限制器（关闭后没有调用开始，并且
    等待发现的调用者立即停止）；没有找到描述符的调用是没有答案的，永远不会缺少条目
    或者一个无效的清单：它列出的根保留了它最后一个完整的清单（它的路径进入
    `compare_failed`报告）和`set`停留，直到发现读取每个根（它所代表的变化可能在
    根），并且没有完整列表的根的发现失败（下一次使用再次尝试）;一个facet文件消失了
    由于保持列表失败其构建，插件保持其加载的方面。 第一次使用一次共享一个
    发现。 每个插件根19个插件的成本约为2毫秒，48个插件的成本为4毫秒，100个插件的成本为8毫秒
    (`benchmarks.md`)。
  -**一个选择**（ERNDL-1839）：应用程序的`select(found, ctx)`钩子在每次发现后运行（每次构建，第一次
    使用，安装），合并的发现只读（`found.plugins`候选，`found.shadowed`,
    `found.problems`与`root`，`entry`和`claim`），并根据Chord名称`load { required }`或`exclude {
    reason }`（显示文本）;一个插件，它不命名加载作为它的根说。 一个被排除的插件是一个发现
    在每个主机上找不到：从未构建，没有加载插件的方面，没有设置，被下一个应用程序删除
    当它运行时（现有的删除路径：`Built.removed`，每个没有它重新加载的主机，它的记录
    退役），并且没有失败或问题;它在`discovery.excluded`中列出了它的原因，并且`discovery.choices`
    是钩子回答的地图（通过身份），所以应用程序将自己的判断与安装的发现配对。 它
    仍然拥有它的路径（它的文件夹在磁盘上）：它里面的编辑不需要任何东西，它的一个文件的副本仍然存在
    它的根（并在导入器的脚本中评估，就像任何副本一样），它的链接存储库保持监视，
    `package.json`保持按名称跟踪（在关闭时所做的编辑在选择后要求安装），以及
    安装一个插件共享其安装顶部信用它也. 这使它与文件夹`PluginRoot.only`区别开来
    遗漏，根本没有发现（没有行，没有路径所有者，没有名称持有者）。 要求是每个插件：
    答案的`required`被写入`Plugin`记录（只有当它不同时才是一个新的记录），它发送到每个
    主机与脚本，所以服务器和每个工作人员拒绝`load`在同一个答案（运行时检查每个
    运`Plugin.required`）;一个根的`required`标志仍然使自己的发现问题（缺失，无效
    包）致命。 一个requiredness更改重新构建插件一次（记录不同）。 钩拒绝只有当它
    没有答案或必须停止应用程序的内容（缺少所需的插件）：该发现失败（第一次使用的
    `load`拒绝与它，一个应用（什么都没有）和下一个使用再次询问。 钩子只读取`found`：
    组件从中发现方法等待自己。 发现按照开始的顺序一次运行一个,
    所以钩子的答案是按照他们被问到的顺序安装的：一个停滞的安装的发现永远不会发布
    一个后来的开关。下一个开始，一旦一个之前安装，失败或被取消（其呼叫者的中止结束
    主动发现，其迟到的答案被删除;第一次使用的发现在组件自己的上下文中运行，因此
    第一次使用呼叫者的中止只结束它的等待），或在结束。 一种类型的第一个集合，它的构建在更新的时候运行
    发布的发现是从该发现中再次进行的（构建仍然有效重用），因此读取较新的应用程序
    发现找到它所选择的集合。 一个选择的插件，具有一个制作类型的方面，其当前集缺少它是
    脏：它的移除运入集合，主机失败的步骤，所以它的记录停留，它被再次选择；
    接下来，接受它的船舶，所以新的主机得到它。 一个集合也是如此，它不再拥有它的一个方面
    失败的构建，一个添加没有主机采取）：下一个应用程序采取它下降的方面。 主机重新加载同类的
    完整的设置，所以一个脚本报告它添加或更改，一个应用程序的构建或不（一个之前发布的，没有
    从那时起算作运行，就像一个主机的负载和一个抛出的步骤或重新加载一样
    给定（它可能已经承诺）：稍后删除它被命名并交付。 构建与发现相比较为
    它的调用（应用程序的标记是从什么计算出来的），所以同时发布的发现不会隐藏它的变化,
    并且在等待它的发现（从两者之间的发现中做出）时制作了一种第一组：一个插件，
    set持有，否则也会生成。 一个`Built`反映了它的发现：一个应用程序序列化它的直接
    `build`、`rollout`和`reload`使用其应用程序调用，并且在以后的发现排除后从不发送`Built`
    它的一个插件（它会把它带回来，直到下一个应用程序需要它）。 成本：每次发现一次钩子,
    分一通。
  -**作用域应用**（ERDL-1839）：`applyOnly(which, steps, ctx)`是`apply`限制为Chord名称`which`
    需要（交换机的一个名称，源的链接名称及其下面的名称）：在`apply`的队列中，其验证和
    发现（钩子再次询问），它构建了被占用的插件，这些插件是脏的，新的或构建的，否则现在并删除
    仍然运行并且不再被选择或发现的被取的名字（一个流浪者，只用运行的东西命名，包括在内）；每个
    其他插件保留其标记为下一个应用程序。 另一个赢得一个已取名的根在每个主机上替换它；而不是
    采取，旧的代码运行和名称保持脏。 一个限制：一种的第一组是在第一次使用时（
    第一个worker，或者一个scoped应用程序的一个尚未使用的步骤）与它的每个选择的插件从最新
    发现：没有设置的类型没有早期的构建可以保留。 一个早期构建的方面（一个在
    kind's set）被重用，它的编辑仍然悬而未决;一个从未构建的是现在从磁盘构建的。
  - 构建是每个插件（失败的插件保留其旧代码）;`rollout`按顺序运行应用程序的步骤（服务器，工作人员,
    客户端;决定"切片7b的开放点"（3））。 重新加载控件（一个按钮，一个CLI，一个代理工具）是应用程序的.One
    每个表面的基本包（主机包和应用程序运行时）是一个应用程序的启动优化，web的切片
    11. 成本（重新扫描1,663个文件约10毫秒，应用程序验证每个文件读取约20毫秒）:
    `benchmarks.md`。
-**A test harness的facet build cache**（决定"a facet build cache for test harness"）：`FacetCache`，传递给
  `createPlugins`和`testPlugin`作为`cache`仅通过测试线束，保持测试运行的进程构建的方面
  运行的签出（`under`）在运行自己的目录中，在生成备忘录的合同下，签出不
  运行过程中发生变化。 只有一个插件的根，文件夹，存储库，链接的存储库和API文件位于那里
  通过它的绝对路径和构建选项的关键，插件的记录和节点和esbuild的
  版本；测试的副本每次都会生成。 命中需要构建读取的每个文件都是常规文件，通过否
  链接，用它读取的字节（一个绊线，而不是解析的验证）；一个失败的构建，一个通过一个链接和一个
  捆绑包永远不会保留。 生产构建每一个方面。
- 项目插件、信任、快照、范围和npm/git软件包安装：`apps/p2/docs/plugin-loading.md`（仍然是
  那些的参考;不在7c）。

### 插件模型(2026-11-01;切片12)

决定"合同来自插件代码的来源"，"插件只导入应用程序的版本化API",
"插件模型，第3、4、5和8点，导入和构建"，"单文件插件"，"单独测试插件"。 该
下面的规则：一个插件携带它所写的内容，而不是正在运行的应用程序的最新文件；
应用程序的API发布是API的，因此插件会复制正在运行的应用程序，因为它使用正在运行的API。

-**什么插件可能会导入：**自己的文件;应用程序的版本化API（`@acme/app/v3`，从来没有Chord直接：Chord是
  不是主机包插件可能会命名;API重新导出应用程序支持的Chord表面）;的npm `dependencies`
  导入文件在其存储库中最近的`package.json`（在已安装的版本中捆绑）；任何其他文件
  它的根按相对路径（另一个插件的合同，一个存储库的`shared/`，另一个相同的存储库）
  根，也是一个从其他地方链接到根的根，其文件算作根的：副本；路上的链接
  指向其他地方重建导入器）；应用程序的API发布的文件（`@acme/app/v3/notes`：a的子路径
  列出的版本不是API自己的模块，给定`AppApi.files`），通过API包解析
  它的`exports`和复制像根的文件，所以每个根的每个插件复制正在运行的应用程序的文件和一个
  它的编辑重建他们所有;另一个存储库的文件通过npm（`@bob/notes`，`@bob/notes/web`,
  由npm版本或git ref `github:bob/notes#<commit>`固定;通过
  依赖于整个存储库，通过路径进入它或它的`exports`）。 存储库在
  `chord.plugins`（作为pi的清单）。 一个方面只导入一个API版本. 插件导入的所有内容都是自己的
  复制，但主机包（决定"插件是存储库的文件夹"）。
-**构建保持当前**（ERNDL-1292，ERNDL-1781）：构建记录它读取和复制的文件，一旦它运行
  它们保存其他字节的文件会弄脏插件（与上面运行的内容相比："重新加载循环"）;下一个应用
  在每个主机上重建它。 对复制的合同的编辑会弄脏每个导入器，并删除或替换目录
  把脏东西放在它下面的文件消失或保存其他字节的每个方面。 在构建文件期间所做的更改
  构建读取与其推出带来的记录不同。 当一个插件被删除时，复制一个文件的插件
  它（通过相对路径导入的合同）再次构建，尽管没有人命名它们，并且命名文件失败;构建
  针对同时更改的发现进行的检查与新发现相同，对于插件
  去的目录。 只有一个方面的最新版本开始发布其结果：一个较晚的，较旧的，或一个
  同时，facet发现忘记了，只返回它的结果，并且应用程序从不在新的方面提供这样的方面
  （它的插件保持肮脏，如果没有重试标记）;构建是每个方面退休的，记录与方面。 **一个
  构建失败的插件保持其加载的方面，并保持肮脏，直到一个应用交付一个成功的构建**，它的第一个
  构建以及主机是否报告了它。 插件永远不会重叠：一个插件内部或周围的另一个目录
  （另一个根的插件内的根）是一个发现问题，所以每个路径都有一个所有者。 **没有身份
  插件：**每个导入器都运行自己导入的合同文件的副本（按相对路径复制，或从
  固定依赖：每个插件脚本一个模块实例，每次重建一个新的），所以没有什么比较
  通过跨插件的对象标识在其中声明（合同、注册表、列集、应用程序的种类）：Chord
  按名称，版本和指纹匹配它们，应用程序上方的图层也会执行相同的操作。
-**版本：**应用程序列出了它提供的API版本;一个未列出的是一个构建错误，命名可用的版本。
  这个过程运行一个Chord：一个旧的API版本是今天的一个层，重新导出Chord的兼容性模块
  对于它以前的API，而Chord保留一个；无论Chord运行什么，合同都通过`accepts`绑定。
-**按主机类型拆分：**API具有共享模块和每种模块（`/v3/web`，`/v3/tui`，`/v3/server`,
  `/v3/worker`);插件的合约文件按照约定镜像它(`contract.ts`,`contract.web.tsx`,
  `contract.tui.ts`，。..). 一个合约文件只通过`import type`提到原生的东西。 构建检查API
  按类型划分的模块（仅针对其类型方面的每种模块）和浏览器构建拒绝节点构建；文件名
  没有规则（主机类型导入检查被删除：决定"插件是存储库的文件夹"）。 token 或
  一种合同使用的`local`合同存在于该合同的文件中。 插件之间的共享UI：导入的文件（内联,
  冻结在导入程序的构建）或注册表项（一个活动实例）。
-**基本代码**是API模块，引导（主机，存储，组件，如`createHttp`和`createWorkers`，
  以设置和过程值和返回方面）和一个以过程值为核心的开始数据方面
  物体。 每个实现，包括线束和核心注册表提供程序，都是一个插件；应用程序说哪个
  插件是必需的（启动时失败会停止应用程序：`select`），默认情况下它自己的根。
-**单文件插件：**`<name>.<kind>.ts(x)`在没有存储库的根的顶部，按名称分组，没有
  `package.json`，只导入API;同名文件夹将其替换为相同的插件。
-**从git（克隆到`<root>/<repository>`中的分支，标签或提交）或npm（`<root>/<name>`）安装**,
  `<root>/@scope/name`）：一个包含所有插件的存储库，作为发现检查项之一（包括重叠项）进行检查，其
  每个安装顶部依赖一次；永远不要进入一个存储库的根（它自己的`package.json`列出了它的
  插件：一个文件夹放在那里将没有插件）。 **构建**是每个方面的一个esbuild调用
  从源代码（TS，TSX，JS，JSON，CSS，assets和WASM通过URL）;插件没有构建钩子。
-**`testPlugin(dir, { kind, modules, stubs, start?, principal? }, ctx)`：**在生产中构建的插件
  内存中的主机和存储，它的依赖性由存根面提供，对为
  测试，没有人服务的合同列出。

-**UI重新加载与离开：**"离开"永远不会从卸载中派生，只能从显式导航或存在（a
  dropped reference);通过重新加载卸载的组件未离开。

>**需要决定：项目插件。**每个目录插件与信任和快照（`plugin-loading.md`）需要他们的
>自己通过这个设计。

---

## 22. 电线；电线

公开的文档、派生和可读性是状态成员：当持有绑定时，`bound`中的快照，每个提交操作
（草稿记录的ops，没有差异），来自派生差异的ops，作业状态文档的ops（第5片），以及失败
携带它们的消息的条目中的成员。 **提交对于消费者来说是原子的：**在本地，订阅者是
在提交的每个文档被采用后通知一次；远程，每个链接每个提交一个`state`消息和
origin在每个触摸的保留中携带一个条目，在侦听器运行之前（也在一个Durable提交时）应用于一个批处理
触摸几个持有），所以远程消费者永远不会看到一个撕裂的提交。 消费者使用`applyImmutable`应用ops：否
验证，没有快照或操作的克隆。

-**协议版本**在`hello`中旅行;不同版本的主机相互拒绝（一个网页重新加载
  较新的服务器）。 错误原因和消息类型是其中的一部分。 `PROTOCOL_VERSION`是5自ERNDL-1477
  （`hold.rebind`：继电器的重新保持，绑定为推送），4因为`bound`的`granted`索引了一个版本的刻度和
  给定成员，3个自ERDL-1242（`follow`消息，`hold.follows`，一个`state`条目的`fresh`），2个自slice
  15（所有者，2026-11-26：p2已部署，并且变体时代主机必须在其`hello`处被拒绝，而不是在其第一次失败
  `bound`)。 每个消息或原因的变化，以及索引的含义的变化，都会使它颠簸。
-**一个类型的`Message`**（所有者，2026-10-22，"有线协议"）：一个pi模式模式`MESSAGE`，一个标记的联合
  协议类型派生的`kind`；每个解码的消息都要根据它进行检查（编译一次），除非
  链接是可信的（第3节）。 种类:

| 种 | 方向感 | 字段 |
| --- | --- | --- |
  | `hello` | 两者兼而有之，首先 | `protocol`，`incarnation`，`calls?`（调用窗口N;缺席：无，可信链路的;二进制编解码器写0） |
| `hold` | 给供应商 | `origin?`,`hold`,`type`,`version`,`fingerprint`,`params`(part),`address`,`principal?`,`incarnation?`,`chain?`(activation chain,Q5),`limit?`(decoded size limit,4b),`follows?`(`{ members, n }`:其consumer跟随的成员，索引到版本的排序状态成员和集合的编号；ERDL-1242），`rebind?`（`true`：中继重新持有一个持有者，该持有者的第一个`bound`向下游转发，甚至是空的，提供者将其绑定为窗口下的推送，第3节；erdl-1477；取自任何链接：从子节点只使持有者自己的绑定成为推送） |
| `follow` | 给供应商 | `origin?`，`hold`，`members`：整套`follows`名称，现在，和`n`，其编号（ERDL-1242）;控制，窗外;中继转发它，并保持它重新保持 |
| `revoke` | 家长至子女(路线连结) | 撤销值(4b) |
| `release` | 给供应商 | `origin?`, `hold` |
| `retry` | 给供应商 | `origin?`，`hold`，`hops`（重试的跳数预算，从第一台主机开始1-16:16，每台主机少一台，0时不发送；审计A5）；中继转发它不变 |
| `call` | 给供应商 | `origin?`,`call`,`hold`,`method`(索引),`args?`(部分;缺席:无参数),`segments?`,`old?`(`true`:重新加载的旧工作,§21) |
| `abort` | 给供应商 | `origin?`,`call`(命名为`cancel`至2026-10-27) |
| `ack` | 给供应商 | `origin?`,`events?`：每个应用的`bound`/`state`消息中没有一个`events`；使用`events`（至少1个），自上次这样的ack以来消耗的源的`event`消息，永远不会与状态ack合并 |
| `closed` | 中继到供应商 | `origin`：下游原点结束 |
| `bound` | 致消费者 | `origin?`,`holds: [{ hold, granted, members: [{ member, value }], failed, follows? }]`;`granted`索引到保留版本的排序蜱和给定成员（D149,D153Q1：提供程序计算旧版本的名称，消费者不展开任何内容；消费者共享一组每个授予的组合，一个版本最多30个这样的名称，一个小整数的索引位，每个绑定都有一个）；`follows`：快照之前应用的后续集合的数量（ERNDL-1242；缺席：0）；一批 |
| `state` | 致消费者 | `origin?`,`holds: [{ hold, members: [{ member, ops }], failed, retired, fresh }]`;一批(`retired`:自最后一条消息后退出的成员,切片6a;`fresh`:`[{ member, n }]`,跟随在编码器在此条目中开始的成员以及每个条目开始的跟随集的编号,ERNDL-1242) |
| `failed` | 致消费者 | `origin?`,`hold`,`cause { kind, error }`(`kind`:`transient`,`broken`,`waiting`(slice7a)或`denied`(slice14)),`retryIn?`(暂态原因退避;缺席:中断,等待);停放对象的每个新原因都是它自己的消息 |
| `loading` | 致消费者 | `origin?`，`hold`：故障后的新尝试，或中继的上行丢弃 |
| `result` | 致消费者 | `origin?`，`call`，`value?`（部分;缺席：`null`），`segments?` |
| `error` | 致消费者 | `origin?`，`call`，`error`（一个ChordError的JSON或插件的代码，消息，详细信息） |
| `gone` | 致消费者 | `origin?`,`hold`,`error`:保持的对象结束(撤销4b;重新加载永远不会结束保持,它与`failed`解除绑定,切片7b;中继永远不会使一个) |
| `ping`, `pong` | 两者兼而有之 | 心跳 |
  | `event` | 致消费者 | `origin?`,`events: [{ hold, member, at, value }]`(decision"Events:fire-and-forget members"):`member`绑定的事件成员的索引(排序,作为状态成员和方法),`at`整数,`value`部分;每个链接和源每个事件刷新一个,可能为空( |

  一个`bound`在一个批次中已经替换了它的副本，另一个批次允许（重新持有）,
  切片7b的重新启动对象，包括另一个授予）。
-**编解码器是每个链接可插拔**（两端使用相同）：`binaryCodec`（默认：一个带有标志的类型字节
  继origin varint，varints，raw化身和指纹，长度前缀的字符串和部分;约23B
  对于流式词元）和`textCodec`（不带字段名称的增量式JSON元组，包含源包装的消息
  as `["@", origin, tuple]`;用于调试;`describeMessage`打印任何消息so）。 测量：2,000词元回复
  约46KiB而不是196KiB。 没有CBOR（仅当基准将编码显示为瓶颈时才重新访问）。 活动：
  二进制编解码器将`event`（一个计数，然后每个条目持有，成员和`at`作为varints和值作为一个部分:
  67b表示一个桨样本），并在类字节（`0x20`，其计数跟随，因此状态ack）中标记一个事件`ack`
  保持一个字节）;文本编解码器写入`["E", [[hold, member, at, value]…]]`（以其原点作为任何消息包装）
  和`["a", events]`。 每个绑定持有接收其所有授予的事件（没有订阅消息）；一个使用者
  没有听众在到达时丢弃它们，未解析。 一个持有的`rebind`是它的可选字段字节的位在
  二进制编解码器（没有字节更多）和一个尾随`true`后，其后续设置在文本编解码器（ERNDL-1477）。
-**部分是不透明的**（切片4a）：`params`，`args`，`value`，快照值和ops是`Part`（JSON文本在
  原点，它的UTF-8字节一旦一个二进制编解码器收到它）。 一个零件只在它拥有的地方被解析，就在它拥有的时候。
  消息被处理（提供者解析解析解析和参数，消费者结果，快照和操作），因此中继
  转发它未被解析，并且格式错误的部分仍然是协议错误。 命名未知id的消息将被忽略
  在其部分被解析之前。 文本编解码器在解码时重新序列化部分（每个部分每跳一个解析，接受
  个调试编解码器）。
-**名称作为索引**进入持有的绑定版本（绑定的状态成员、方法和事件成员）,
  每个排序;排序的授予名称）。 不再接受该版本的重新加载首先取消绑定其持有
  (`failed { waiting }`，切片7b)。 **每份确认书均设有绑定**(第14片：入场人士可重新绑定
  在第一个`ack`之前保持几次）：保持每个未确认的`bound`保持一个栅栏，并通过
  它的消费者在发送它时应用了什么，它没有承认的最古老的`bound`之前的名字;一个电话
  发送后，消费者被告知一个失败被拒绝与它。 一个围栏去与它的`bound`的`ack`，所以一个
  仅读取状态的consumer保留none。 接收`failed { denied }`的消费者将持有的副本保留为
  它的引用的最后值（§7，"一个消失的引用"），直到后来的`bound`解除绑定。 **每个电话
  在它的来电者得知拒绝之前被回答`forbidden/revoked`**（所有者，2026-11-15）：在飞行中，还在等待
  对于呼叫窗口插槽（在消费者处，或在其上游窗口的继电器处），或穿过电线上的`failed`;
  它是否有一个插槽是拥塞，而不是访问。 一个例外是提交的调用（所有者，2026-12-11）:
  它用它的结果来回答，就像在它的主机上一样（§6，"承诺答案的呼叫"）。 在
  拒绝满足被拒绝的引用并获得其简单的`forbidden`。 `PROTOCOL_VERSION`保持1。
-**按层检查：**编解码器的结构解码，`MESSAGE`信封（在受信任的链接上跳过），绑定
  版本（id，索引，顺序），然后是所有者（`checkParams`，`checkArgs`，Delta的解码器）。
-**未知的id在两侧被忽略（Q1）：**它们是正常的种族（一个`result`，一个`abort`，一个`call`
  crossing `gone`,a state part crossing a `release`);结束持有或调用的一侧结算自己的挂起工作
  （接收`gone(h)`的消费者拒绝其对`h`的挂起调用；每个方向的订单对`h`没有任何其他保证
  如下）。 协议错误关闭链接并报告（`protocol_error`）：失败模式或
  编解码器，一个格式错误的部分，一个重复使用的活id，一个来源的超过N个正在运行的调用，一个破碎的握手（第一个
  链路的编解码器的no `hello`、第二`hello`、另一协议版本）的消息。
-**字节段：**一个有效负载（参数，结果），其方法的模式有一个`bytes()`叶承载每个
  `Uint8Array`作为`{"$bytes": i}`引用的原始段，并作为接收消息的视图回读；`$bytes`
  是那里的一个保留密钥（`invalid/args`）。 永远不要base64。 状态仅为JSON。
-**编码器：**保持的每个成员都有自己的增量编码器和解码器（路径交互端到端）
  提供者和消费者），每个快照都重新启动。 同一主体的两个持有（两个选项卡）编码相同
  分别ops（o（改变）每个）。 一个部件在其原点被编码一次；中继永远不会重新编码它。
-**发送：**当窗口有一个插槽时，每个链接和源提交一个`state`消息；否则操作等待
  当`ack`释放插槽时，或在呼叫的`result`或
  该原点的`error`，经过窗口（第3节，"呼叫的答案跟随其状态";中继在之前发送自己的
  每个答案转发）。 持有的第一个`bound`在转弯结束时进入，在
  origin的等待状态，与该回合的origin的其他第一个绑定一起;重新绑定是当插槽空闲时
  （第3节，"持有的第一个`bound`是它的答案"）。 事件发生在事件刷新（第11节），在源的
  事件窗口（第3节）；一旦消费者的部分被膨胀和解析，消费者就会消耗一个`event`消息。
  提交或故意丢弃的条目（没有侦听器，未知或释放的保留，超过限制的部分）和
  然后确认它（`ack { events }`）;绑定版本之外的索引是协议错误。 没有价值
  监听（一个未知的持有，一个不活的，一个没有订阅的成员）被删除未打开：既不膨胀（
  consumer在调度异步膨胀之前解析索引和利息）或解析。
-**继电器**仅读取和重写信封（第3节，"继电器"）。
-**在电线上跟随成员**(ERDL-1242):持有者只在其版本的跟随成员时订阅其版本的跟随成员。
  消费者遵循它（它的`hold.follows`，然后每个`follow`），一个普通的总是（一个成员是普通的版本
  保持它的订阅，并且保持的`bound`等待，直到这样的成员，在实例的版本中，有它的
  第一个结果：第27节）。 持有跟随集的引用（第7节"持有的跟随集"）将其命名为
  首先是`hold`，在第7节的常见情况下（保持在其对象自己的版本和
  指纹）持有的`bound`同样等待，直到其消费者跟随的每个成员绑定时（从持有，或
  通过在等待时到达的`follow`，它重新评估等待：丢弃成员的一个可能会让它绑定）和
  被授予有它的第一个结果，所以`bound`携带它们；当实例分离时，对实例的等待结束
  （第7节）。 在它之外，保持立即绑定，这些成员在`bound`之后重新开始（往返之后）,
  消费者的参考停留`loading`，直到每个都有一个。 持有绑定的实例是`binds`规则,
  版本和指纹：重新启动的开放旧尝试，而它绑定它们，否则对象自己的提供者，当它
  确实;一个`follow`的索引，在持有和更高版本，被读出一个版本（绑定持有自己的），它发送
  对于该实例的`memberAt(member, version)`成员，它在耗尽时也会映射旧版本。 A
  在等待时被告知的失败不会再次被告知（它的对象在印章处告诉它的持有者，并在它的时候再次告诉它
  停止改变）。 消费者的引用只有在每个引用都有一个时才有效（绑定持有的木匠：它的副本）。
  `bound`仅在followed和value then时携带followed成员;一个followed还没有值（暂停列表
  现在运行），并且在绑定后跟随一个，开始*fresh*：它的第一个条目（当它有一个`[["r", value]]`时
  值，否则它的第一帧或失败）在`fresh`中列出它，由新编码器编码。 取消关注取消订阅它和
  删除其排队的操作、失败、退休和编码器（没有任何保留的状态不会被发送）。 该
  当离开它的`follow`被发送时，消费者丢弃副本的值和解码器，从那时起丢弃
  成员的操作和失败未打开（一个瘪的部分永远不会膨胀），直到一个条目开始它新鲜的一套
  下面跟着它；`bound`中缺少一个跟随的成员没有协议错误。 **围栏按数字精确:**
  消费者编号每持有它的跟随集（`hold.follows { members, n }`，每个`follow`下一个`n`）;
  提供者为每个新成员回显它在启动它时应用的集的数量(`fresh: [{ member, n }]`),
  在`bound`中，它在快照之前最后应用的集合的数量（`follows`）。 消费者保持，每跟随
  成员，启动它的集合的数量（`startedAt`），并采取一个新的开始，或一个`bound`快照
  成员，只有当回显的数字是一个或更高的：提供者已经应用了启动它的集合，并且
  从那以后，会员一直在跟踪。 一个开始为一个较早的集合（成员被取消关注，并再次跟随同时:
  A的第一个答案（在B的跟随之后），在集合之前制作的快照，以及旧的新失败被删除。 A
  继电器保持最新的`{ members, n }`与它的保持保持，因此上游重新保持携带消费者自己的号码
  它的回声仍然命名消费者的集合（这就是为什么规则是"那个集合或更高版本"，而不是"完全那个集合"）。
  跟随没有改变的成员继续解码，因为他们是。 为什么篱笆而不是"下一个`r`"：每个成员的
  编码器实习生跨消息路径，因此跳过操作的消费者会错误地解码后面的消息，一个较旧的`r`
  仍然在飞行中会显示一个陈旧的值，而取消的跟随的第一个答案可能会在
  错误的值。 新鲜值像任何状态一样在窗口下骑着成员的挂起队列。 下面的索引是
  检查它们到达的位置，一旦已知持有的对象（绑定之前或之后的`hold.follows`，`follow`）:
  一个命名没有跟随成员持有的版本是协议错误（报告，链接关闭）。
-**每个部分的大小限制（R2，Q2;切片4b）：**限制适用于每个部分（事件的值也是：超大的是
  丢弃在它被解析和计数的地方，它的持有保持绑定），可配置为
  链接，在解析或膨胀之前从部件的长度检查；解码的限制在一个
  解码功能。 一个超大的部分只失败了它自己的持有或调用（`too_large/part`）；消息的其他部分
  应用；超过限制的快照无法保持，没有自动重新保持。 连接共享远程对象的引用
  （§7）不接收快照，不检查（一个超过小增量限制的值不会失败）；
  快照或状态部分失败共享对象及其所有引用;只有重试的引用移动
  到一个新的私人持有。 没有消息，编解码器或协议版本更改;每保持编码器和双标签规则保留。 解码的限制与中继一起传播
  工作：继电器检查接入链路的线限制本身，并将其解码的限制标记在上游`hold`上
  （仅在父链接上执行，从不从客户端获取；调用继承它们的保留），以及
  在零件的所有者和id为
  已知（未知id的部件永远不会膨胀，Q1）。 继电器只检查从下游到达的东西；答案
  从上游（应用程序自己的worker）转发未检查和未解析，解析它们的结束检查它们
  根据自己的链路限制（所有者，2026-10-24：每个端检查它解析的内容；中继检查需要重新保持
  使用相同的id，飞行中的旧消息可能会误认为是新的保留）。 所以IPC没有自己的限制。
  引用失败的`too_large/part`永远不会自动保存：它离开了它的路径，所以重新连接不会
  持有它;只有`ref.retry()`把它放回去（一个新的持有）。 这只存在于消费者的记忆中，只要
  参考。 该
  WebSocket的`maxPayload`仅保留传输的硬上限（例如64MiB;代码1009关闭连接）。
  客户端WebSockets的默认值：线路上有16MiB，每个部分解码64MiB；IPC上没有。
-**在原点压缩**（所有者，2026-10-19;slice4b）：高于阈值（例如16KiB）的JSON部分被压缩
  一旦由具有同步压缩器的主机进行编码时（`createHost({ compression })`，节点的zlib适配器
  一个仅节点的子路径），无论链路是什么（包括IPC），只有当它收缩（事件的值也是，每个编码一次
  表示每个保持和链接）；保持参数永远不会被压缩；字节段保持原始；编解码器在
  部分的信封（文本编解码器标记每个部分，因此没有保留JSON值）;中继转发它压缩;结束
  拥有它的人会膨胀它。 选项（b）（所有者，2026-10-24）：没有压缩器的主机（浏览器）发送未压缩和
  异步膨胀（`DecompressionStream`），按顺序保存该链接的后续消息（以窗口为界，N
  和主机自己的第一个`bound`s持有;应用后ack出去）。 **子链接拒绝压缩部件**
  （协议错误）：诚实的客户端从不发送它们，并且65KB的部分可能会在服务器上膨胀到64MiB;所以
  异步膨胀只发生在从其父或路由接收的主机上。 因为主机无法判断是否
  它的父级将其视为子级（选项卡）或路由（工作者），发送父级链接的调用参数永远不会
  压缩;结果和状态上升是。 压缩保持参数是每个链路上的协议错误. 该
  异步膨胀一次运行一个部分；它后面的队列由发送对等体的窗口n和
  这个主机自己的第一个`bound`s持有，所以只有行为不端的父级或路由对等体才能增长它（接受：这些是
  应用程序自己的主机）。 适配器报告"太大"和"损坏"作为标记的结果。 限制和阈值计数
  字节。 没有每个链接压缩。
-**Trace carriers(R5;slice9)**是`call`和`hold`的可选字段`trace`：at的适配器字符串记录
  最多8个键，键和值最多256个字符的可打印ASCII（键没有空格;W3C的标题和
  Chord's adapters fit);越过边界，使用控制字符或不使用字符串记录，消息失败`MESSAGE`
  当任何格式错误的标头和链接关闭时（受信任的链接跳过检查;适配器的`extract`然后检查它）。
  载体名称存储跟踪和父id，因此没有控制字符到达渲染器（和`renderTrace`转义
  他们反正）。 未解析的中继记录的名称以相同的方式限定：持有的`type`及其地址的`kind`具有
  最多256个字符。 该
  二进制编解码器在类字节（`0x40`，在源的`0x80`旁边）标记它，并在源之后将其写为JSON;
  文本编解码器将其写为最后一个元素（在`limit`之后保持，在`null`之前不存在；在
  有效载荷，其两个字段然后是位置的，当不存在时`null`）。 继电器从信封中读取并转发
  他们自己的跨度的载波（一个中继记录没有转发它，因为它来了）。 `PROTOCOL_VERSION`保持1。
-**跨主机的旧工作**（决定"重新加载重新启动每个受影响的对象;旧工作在旧代码上完成"）：a
  消费者标记`call` `old: true`当它的调用者是旧的工作在其主机上重新加载（§21）;提供者荣誉
  标记仅来自受信任的链接（它在打开的旧尝试上运行调用，作为它自己的主机的旧工作，而它
  运行），否则忽略它；中继将它从不受信任的下游链路中删除。 二进制编解码器标志
  它在调用的类型字节中（`0x20`;在任何其他类型的位使未知类型）;文本编解码器将其写为
  呼叫的第七个元素，在跟踪载波之后（不存在时`null`）。 `PROTOCOL_VERSION`保持1。
-**适应的绑定获得差异**（切片7b;决定"引用是唯一的间接"（5））：消费者绑定
  通过`accepts`附加到对象实例的版本共享映射：每个成员一个派生
  实例的成员通过`(current) => old`（已更改的成员），其整个状态（已删除的成员）或
  成员本身（不变），在第一次使用时，当没有留下该版本的引用时，它就会被删除。
  实例；每个版本每个提交一个映射和一个差异，无论旧引用的数量如何，每个都保持编码
  自己的操作，所以一个旧的标签永远不会在每次提交时收到一个大的状态整体。 一个新的实例（重新加载）有它自己的
  映射；引用移动到任何新实例（一个帧，从不应用于旧的新映射）
  实例的值）。 实例不接受的版本不提供成员：引用等待与它的
  最后的值。
-**绑定持有的`failed`解除绑定**（切片7b，模型§5）：消费者将其作为重新开始加上
  失败（它的呼叫等待一个插槽拒绝与它；提供者拒绝其在飞行中的呼叫一次，除了一个呼叫
  承诺的，拒绝包括：它的实例回答它，§6"承诺答案的调用"）；
  提供者分离持有的源，删除其未发送的待处理操作和排队的`bound`，并保留
  `bound`和`state`消息已经发送，直到它们的`ack`或链接丢失。 当对象的
  类型被删除（`not_served`），它的版本不再被接受（`version`），或者重新启动的后继者在
  失败的依赖关系；重新启动（一旦它的旧尝试不再服务于持有的版本）或已经存在的实时故障
  重试发送`loading`;当对象再次活动时，两者都跟着一个新的`bound`（应用为
  重新绑定；一个标签的观察者可能会得到一个未改变成员的框架）。
-**一个`loading`解绑保持通话在飞行中**(决定"通话在飞行中生存`loading`解绑"):
  提供者解除上述持有的绑定，但不拒绝任何调用，而消费者保留它们（只有它的调用仍然存在）
  等待时隙(`unavailable`)。 每个保留的呼叫从它已经等待的内容中得到一个答案：
  它运行的实例（它的结果在排水沟内，否则`released`在密封处）或门（新实例的结果，停放的
  原因，`unavailable`在`readyTimeout`之后，对象的结束）;一个`abort`，一个`release`，`gone`或链接的关闭
  以任何电话结束。 在其新的`bound`被发送之前，hold会按其绑定的名称（之前发送）接收呼叫
  它的消费者了解到`loading`）：他们也在门口等待，从来没有`not_ready`;在`failed`之后，它不需要任何东西。
  保持的调用按名称运行：新绑定缺少的方法失败（未授予时为`forbidden`，否则
  `invalid/member`);一个版本的新代码不再
  绑定解除绑定保持（`failed`，`contract_mismatch`），它在门允许它们运行之前拒绝其调用。 保存着
  呼叫同时保持他们的呼叫窗口插槽. 中继转发`loading`并保持其转发的呼叫（它自己的）
  `loading`在上游丢弃后首先拒绝它们）。

---

## 23. 可选组件

该应用程序套件的节点组件（切片10，`slice-10.md`，决定"切片10的点"）：`chord/http`和
`src/node/`中的`chord/workers`;所述网页主机和所述TUI为slice11. 每个都是Chord上的普通代码
公共API;内核中没有任何东西依赖于它们。

### HTTP(`@earendil-works/chord/http`)

核心是一个从注册表`Http`构建的Web标准处理程序（决定"HTTP核心是一个提取处理程序"）:

```ts
const http = createHttp(server, {                    // settings are arguments, fixed for the component's life
	listen: { host: "127.0.0.1", port: 8788 },        // Chord's own Node listener; none: the app mounts `fetch`
	links: { path: "/chord", options: (request, principal) => ({ limits, maxPayload }), opened: (request, principal) => onClosed },
	closeTimeout: 30_000,
	onError,                                          // HttpError
}, ctx);
await plugins.load(server, { kind: "server", core: [{ name: "chord.http", facet: http.facet }, appCore], modules }, ctx);
// an app with its own server: hono.all("/*", (c) => http.fetch(c.req.raw, { localAddress, localPort, remoteAddress }))
// plain Node: nodeRequest(message, res) converts with the listener's checks; server.on("upgrade", http.upgrade)
await http.close(ctx);                                // before host.close: drains running requests
```

-**Facet**（插件`chord.http`，在每次重新加载时作为相同的对象传递）服务于注册表`Http`
  （`compose`构建路由器）和`Authenticators`，以及`listen`的侦听器：一个主机生存期对象，其
  本机是Chord的节点服务器，在`load`发布后立即打开，因此重新加载永远不会关闭它（决定"
  HTTP server是本机对象"，"设置是参数，扩展是注册表"）。 `fetch`解决了
  registry once;host的`load`之前的请求一次回答503（`host.registry`然后抛出`not_ready`）。
-**对`Http`的贡献：**`{ routes?, wraps?, sockets?, maxPayload?, hosts?, framers?, relays?, csp? }`，一个值
  或可写（更改重新构建路由器）。 请求使用路由器，因为它是当它开始时。
-**安全基线**（决定"HTTP组件的安全基线"，对每个请求和升级
  任何插件代码之前）：（1）**provenance**：local仅当连接的本地地址是loopback时，`Host`是
  带有端口且没有`Forwarded`/`X-Forwarded-*`标头的环回名称；仅在环回时转发的请求
  通过一个贡献的继电器，其`verify`命名其起源（`{ kind: "relayed", relay, origin }`）;否则只有一个
  贡献主机（https）;重复或丢失`Host`，其中的userinfo，absolute-form targets：403;一个不可原谅的
  目标400;`TRACE`，`TRACK`，`CONNECT`501(针对它们的一条路由在撰写时被拒绝)。 没有安装的处理程序
  `localAddress`和`localPort`从不是本地的。 (2)**Foreign requests**(Fetch Metadata)never reach the
  验证者：匿名，除了顶级`GET`导航到`page: true`路由。 （3）国外`Origin`为
  403;来自浏览器的不安全方法需要应用程序自己的`Origin`;`crossSite: true`路由选择退出并始终
  运行匿名。 （4）**默认标题**在每个答案上，组件自己包括：`no-store`，`nosniff`,
  `no-referrer`，`X-Frame-Options: DENY`（无成帧器），一个CSP（`default-src 'none'`，脚本`'self'`和一个
  每个响应nonce `request.nonce`，`connect-src` self及其WebSocket，`frame-ancestors`成帧器或
  `'none'`，加上贡献的`csp`源）；响应自己的头替换同名的头。 (5)`cookie(name,
  value, { secret, request, sameSite?, maxAge? })` and `host.close`: `HttpOnly`, `Path=/`,
  远程源上的`SameSite=Strict`或`Lax`、`Secure`、值和过期签名。 (6)`bytes`拒绝外国
  请求，是附件，除非`inline`（然后与`sandbox` CSP），下载名称剥离控制和
  双向字符。
-**谁：**`Authenticators`注册表，按贡献者顺序（一个需要优先级的应用程序贡献一个
  决定）;第一个校长获胜，一个投掷一个报告并跳过，none：anonymous。 他们赛跑
  请求的信号，一旦中止就停止。 谁是应用程序策略（D3）;注册表替换D3的
  单一功能，因此插件（设备配对，共享）可以添加凭据。
-**请求的作用域：**一个`host.root`及其主体（一个明确的`undefined`：匿名；一个匿名作用域
  这里没有提供远程对象，`forbidden`→403）跨越匹配、包装、路由和响应，直到它
  体被写入或放弃；其信号在断开时中止。 `HttpRequest`：`method`，`path`，`params`，`query`,
  `headers`,`origin`,`provenance`,`framer`(允许帧其页面的原点,中继的外壳),`nonce`,
  `json(limit?)`（1MiB;400，413），`body(limit?)`。
-**模式**（D8）：精确段，`:name`，尾随`/*`;解码段与`/`，`\`，NUL，`.`或`..`是
  400;最具体的比赛逐段获胜;来自两个贡献的模式是报告的冲突，该
  首先通过插件名称获胜;`HEAD`回退到`GET`;没有路由：404。 路由是函数或`{ handler, page?,
  crossSite? }`. 包装(D2)如下。

```ts
type HttpResponse = { readonly headers?: Readonly<Record<string, string | readonly string[]>> } & (    // D5
  | { kind: "json"; value: JsonValue; status?: number } | { kind: "html"; body: string; status?: number }
  | { kind: "bytes"; mime: string; size?: number; read(offset, length, ctx): Promise<Uint8Array>; download?: string; inline?: true; ranges?: boolean }
  | { kind: "redirect"; to: string; status?: 302 | 303 | 307 } | { kind: "error"; status: number; message?: string });
```

当使用者读取时，`bytes`被拉入256kib读取（范围206/416，`HEAD`，没有`size`，R6）；没有
一旦请求的范围被密封，读取就开始了；一个短的或抛出的读取就会破坏连接。 204、205及304
没有尸体。 `fileResponse(path, { download?, inline?, ranges?, mime?, root? })`一次统计（缺失：404;与
`root`，它外部的一个真实路径：403），在第一次读取时打开它的句柄，在作用域密封时关闭它。 投掷
route或wrap是一个没有其消息的500。

```ts
type Wrap = {
  name: string;
  phase: "observe" | "headers" | "transform";   // the component's phases, outermost first
  scope?: "own" | "all";                         // default "own": only this contributor's routes
  route?: string;                                // only this route; a missing route is a reported conflict
  wrap: (req, next, ctx) => Promise<HttpResponse>;
};
```

包装（D2）按贡献者顺序在一个阶段内运行（没有数字优先级：插件没有单一注册
顺序;Fastify的生命周期阶段和封装是模型）。 包装可以在一个
路线的检查，从来没有代替他们。

-**套接字**(D6):`sockets: { "/terminal/:id": (socket, request, ctx) => … }`,入场后的`ws` WebSocket
  和验证器（没有主体：插件代码之前的403），每个贡献（1MiB）的`maxPayload`，之后ping
  15秒的沉默，15秒后终止。 **链接：**`links.path`升级到`host.accept(webSocketLink(socket), {
  principal, admittedOrigin, limits })` (`admittedOrigin`: the upgrade's `plugins.scripts(kind)`，链接的调用读作
  `ctx.admittedOrigin`，§4）;停止读取的客户端被切断超过4MiB等待;`links.opened(request, principal, close)`,
  当给定时，听到每个链接打开（`close()`立即终止它，就像撤销一样），并可能返回什么
  当它关闭时打电话（工具包计算一个短暂的登录
  与它的链接;抛出报告为钩子`links.opened`）。 **删除的内容在
  一旦**（决定Q6，"仅通过贡献允许主机"）：主机，中继或套接字的链接或套接字
  处理程序离开路由器被终止，其范围被密封；升级被再次检查针对当前路由器
  在它的认证者回答之后。
-**`close(ctx)`：**新的请求和升级被拒绝（503），套接字和链接关闭（1001，终止于
  `closeTimeout`），运行请求等待最多`closeTimeout`，然后密封;之前`host.close`。
-**成本**（决定"接受路由的开销"）：通过普通节点处理程序（标准工作台），每个请求+20-21μs,
  + 12-13μs升温。 `ws`是可选的对等依赖项（D7）。

### 工人(`@earendil-works/chord/workers`)

`await createWorkers(host, Kind, { kind, entry, execArgv?, env?, authorize, admit?, principal, start, lock, idleMs?,
store, plugins, onOutput?, onError }, ctx)` (`admit`:路由的准入,通过,slice14:无worker启动
对于主体，它不允许;`store`：服务器主机的，必需的，只有`undefined`没有一个，请参阅"A
worker's exit"下面）捆绑了kind的worker base，然后路由`Kind`本身（`host.route`，保留其
（`RouteHandle`）：IPC上每个地址的一个分叉工人，在分叉处建立的链接，一个开始消息`{ address, start,
scripts, lock }` with the app's start data and the kind's complete current scripts (`.filename`;a开始a
推出恢复，该推出的设置）;60s启动计时器涵盖了应用程序的`start`挂钩，叉子，锁定和连接,
永远不要在`started`之后加载（Q4，由决定"一个启动计时器复盖应用程序的启动钩子"修改）。 `workers.state`（每个地址键的JSON可监视），`inputs`,
`stop`，`retry`，`step(name)`，`close`;`workerMain(fn, { hostPackages, redact, onError })`是孩子的一面
(`fn({ address, start, parent, plugins, onClose }, ctx)`,`plugins` a `WorkerPlugins`评估已发布的脚本,
关闭顺序相反）。 每个地址一个活的工作者（`processLock`：Linux上的抽象套接字，一个命名的管道
Windows，macOS和BSDs上每个名称的目录上的独占群，每个目录在持有者时由内核释放
退出，决定"进程锁是macOS和BSDs上的内核锁"；开始等待耗尽旧持有者
没有轮询）。

-**工作者基础**（决定"工作者从服务器启动的基本代码开始"）：`entry`和它的基本代码
  导入由esbuild在`workers.build()`捆绑一次（套件：在服务器侦听之后，当它构建
  surfaces'base bundles;a start等待它;`built.inputs`：读取的文件），并且该类型的每个worker都被分叉
  从该快照：生成（更改中途的代理）后对应用程序源的编辑达到no
  工作器；服务器重新启动应用它（该工具包给出了输入，每个输入都有其字节的哈希作为构建读取它，到
  watcher的`base`标记）。 不构建的基础每次启动都会失败（该工具包将其报告为`base_build`;
  服务器上运行）。 它持有什么：应用程序的文件和工作区包链接到`node_modules`（由他们的真实
  路径）；外部的，在构建解析它们的每个分叉处按节点加载：节点构建和每个包
  在`node_modules`目录下解决（读取自己的文件的本机插件和包按安装的方式工作；它们
  仅通过安装进行更改，无论如何都需要重新启动）。 分辨率作为孩子的节点做它（它的`execArgv`
  `--conditions`,`main` only,`tsconfig.json` paths as esbuild read them);每个导入的模块都运行(`sideEffects:
  false` drops nothing); `import.meta.url`, `.dirname`, `timeStyle: "short"`, `__dirname` and `__filename`命名每个模块的
  源文件。 在每个动态`import()`上用文字说明符分割：条目和它静态导入的块
  在每个分支加载一个懒导入的模块和它导入的包，只有当worker第一次导入它时（
  应用程序的懒加载提供程序保持懒惰;一个模块仍然在其导入后运行，但不导入每个模块
  其他可能以非捆绑的其他顺序运行）;变量说明符导入在运行时根据其模块的
  源文件，快照之外。 ES模块，每个模块都有其源映射（`<name>.mjs.map`，链接），分叉
  如果没有`--enable-source-maps`：节点将在第一个堆栈中解析整个地图（Chord使一个保留
  error's stack text at once），大约1M个位置和50MiB的一个p2会话worker's heap for its life;stack traces
  命名捆绑包的文件和函数，并且希望它们映射的应用程序在`execArgv`中传递标志，为此代价。
  `execArgv`和`env`和以前一样适用于每个分支（模块`--import`名称在每个分支从磁盘加载）。 该
  文件存在于一个私人临时目录中（0700，当清洁工删除其中一个时，再次写入一个新目录）,
  在`close`处除去。 测试工具的构建备忘录（`createWorkers({ memo })`，决定"用于测试的构建备忘录"
  线束"）将流程中的每个工人组件都交给相同的条目，并对第一个束进行条件处理
  根据备忘录的线束合同，在重复使用之前没有检查，为过程的生命而建造
  目录不会同时改变;只有一个绝对的，标准化的条目命名一个文件，其真实路径位于它们之下
  被保存，任何其他每次都被建造。 每个组件将文件写入自己的目录，只删除该目录,
  它的`inputs`是构建的记录。 生产传递无：服务器每次启动一次构建每种类型的基础。 该
  工人的一面是`@earendil-works/chord/workers/child`（`workerMain`，`processLock`，`processLockState`和
  应用程序自己的运行器使用什么来像组件一样工作：错误和报告在控件上的交叉
  通道，`crossed`，`uncrossed`，`crossedReport`，`uncrossedReport`，以及对worker的比较
  运行一个集合，`startSetOf`，`sameStart`（一个由它的开始集合，D144开始的工人）和`runsAll`（一个准备好的
  它说什么）;这样一个跑步者的过程链接是根的`TellingLink`，它告诉谁关闭了它，ERNDL-1309）：a
  worker条目导入它不会加载esbuild。 插件不受影响：worker评估服务器构建的脚本。 成本:
  开始时构建（套件的测试工作线程55-100ms，p2的会话工作线程215-250ms，4.2MB代码）；然后加载fork
  条目及其静态块（该套件的测试工作60ms而不是来自源的360ms，p2的350ms而不是760
  ms;在手机上，拆分和子条目将p2的分叉从690加载到301加载模块，没有提供商SDK或
  esbuild其中，约300ms少至`workerMain`)。
-**Keep-alive**（D9，R3，Q5）：当`host.activity`的引用，作业和延迟对象以及
  应用程序的`busy`计数在所有零和不之间翻转（本地调用不计数；第一个状态与`ready`，
  也携带负载报告）；服务器停止`idleMs`的一个worker空闲（5分钟）。
-**从不重新启动本身**（R2）：崩溃，`fatal`或失败的启动离开地址失败;它的持有者看到
  `failed { waiting }`并保持在路径上（Q1）；`retry(address)`或一个到达工人的滚动清除它并开始
  保持的（Q2）；推出恢复（`RouteHandle.recover`），所以一个地址在失败后停止
  直到`retry`。 `stop`挂起地址，而它有持有人（R1，Q3）。 **在开始运行时询问停止是
  start's stop**(ERNDL-1293)：路由拒绝start返回的链接，而地址仍然
  暂停，一个孩子在返回之前失去了联系（也在停止之前被问到：恩典
  决定什么时候结束）是在恩典和它的开始的拒绝没有人服务之后收获的;要么作为停止而结束
  （没有失败，没有`worker_failed`，没有`resolve_failed`），从来没有作为一个失败的开始。 工人们不停地说
  路线未决定（D131）：只有一个停靠站，其暂停路线持有标志着开始，每个排队的停靠站
  知道它自己的。 一个持有人在开始时解除的悬挂（`retry`，最后一个持有人的释放，然后是
  一个新的保持；D120）当路由采取开始的链接时停止，并清除它设置的标记，因此保持
  孩子后来的崩溃或丢失的链接计数，因为它是;一个孩子在它的链接之前死亡，然后是一个新的开始（
  路线再次解决，§3以上）。 最后一个持有者的释放单独保持停止：路线拒绝链接，并且
  `stop`解析时worker不见了。 一个没有人持有的地址的停止不会暂停任何东西（`RouteHandle.suspend`）
  这样说），标记没有开始的孩子（一个死亡之前，它的链接是一个失败的推出恢复），并停止，在
  轮到工人开始了。 正在运行的工人丢失的链接（由
  这一边，工人在5秒宽限期后被杀；或者被工人本身杀死，然后退出0：决定"A"
  运行工人自己关闭它的链接是一个丢失的链接"；运行工人的任何出口0都没有要求计数,
  一个（`SIGTERM`）也是一个停止，它的持有者在（`worker_link_lost`）之后开始一个新的工人；
  最后一次恢复的分钟失败的地址（`worker lost its link`），也没有人持有它之间
  （决定"从丢失的工人链接中恢复"）。
-**工人退出**(决定"工人退出在其链接工作结束后公布",2026-11-15):当
  工作进程退出，它的链接首先关闭（它发送的和尚未处理的内容被删除；它所做的调用
  被中止，因此调用的`ctx`下的事务尚未提交被拒绝），然后提交这些调用
  已经在服务器的商店中排队结算（`store`，一个必需的选项;该套件通过它自己的），并且只有
  然后出口显示在
  `state`和地址的下一个开始继续。 在`state`之后，没有任何被报告的退出工人被处理或降落
  说它已经消失了：**一个插件不需要自己的陈旧工人检查。**未涵盖：服务器中继到的呼叫
  另一个主机（取消到达时在那里取消）并且在呼叫的`ctx`之外开始工作。 跑步
  worker的`state`条目从其链接携带其`incarnation`（其主机的，其调用的`ctx.incarnation`）
  握手，所以在它的第一次调用被处理之前，它的启动在`ready`（路由的
  `opened`，§3）：跨worker runs保存报告的商店使用`ctx.incarnation`标记并比较它们。
-**公共和私人的错误**（决定"公共的工人错误"）：`state`和持有者得到一个固定的消息
  （`worker failed to start`，`worker exited (SIGSEGV)`）或孩子的编辑`fatal`;完整错误和stderr
  尾只去`onError`（`worker_failed`）。 开始的每个应用程序挂钩（`start`，`principal`，`lock`，叉）是
  在该边界内;一个投掷`authorize`拒绝持有并报告`authorize_failed`。 `worker_exited`是
  只报告了一个没有人要求的出口。
-**Worker never build**（D11）：服务器的plugins组件构建每个插件;worker评估。
  完整的套件（`createPluginRuntime`，没有esbuild）；`workers.step(name)`向每个工人提供一个推出的套件。
  不运行它（D12`{ kind: "reloaded", host, report } | { kind: "stopped", host } | { kind: "failed", host,
  error }`每个工人运送到）。 **一个工人运行什么决定**（决定"一个工人说它运行什么;推出
  在轮到它时决定"，ERNDL-1296）：运行时的`runs(host)`是每个加载插件的名称和脚本的方面
  来自，它的摘要和插件目录它的评估绑定（ERNDL-1548），截至其最后确定的加载或
  重新加载（一个新代码失败的插件保持其加载的脚本，一个从未加载的脚本没有，一个重新加载中止超过它的
  commit给出了提交应用的内容;一个仍然挂起的重新加载显示了早期的集合，决定"一个worker说它是什么
  运行"）;`workerMain`与`ready`，`reloaded`和`reload_failed`一起发送它，因此在重新加载后也知道
  扔了。 每个地址的推出都按照它们到达的顺序轮流进行，无论其开始的阶段是什么（推出储备）
  它到达时轮到它），一次一个重新加载未完成;在它的回合中，除非工人，否则一个推出运送集合
  运行完全正确。 从`ready`开始，这就是工人所说的（相同的插件在相同的消化
  目录：来自另一个根的相同脚本，其`pluginFile`绑定另一个目录;一个插件，其构建
  failed永远不会运行，所以在`ready`之后，每次都有一个failed build的集合）：一个它仅部分运行的集合（a
  在开始或重新加载时失败的插件）再次发布，在部分重新加载后重新推出到早期的集合
  船舶它，和一组它运行船舶没有列出任何东西。 推出从不等待起始工人的`ready`（它）
  在没有`ready`的情况下决定，一旦worker连接就没有边界）：在`ready`之前，worker是从
  它的开始消息的构建（相同的插件，每个脚本在其目录的摘要中，每个失败的构建相同
  构建，所以一个未改变的集合不会传递任何东西，也会包含一个失败的构建；否则重新加载会立即进行，而worker
  在`ready`之后应用它，与此更改之前一样），因此部分启动的worker将在之后的下一次推出中重试
  其`ready`。 一个开始还没有记录它的集合的工作者（它的读取可能包含一个比
  rollout's）一旦开始就决定了。 一个重新加载一个开始的工作人员在回答结束之前失去了它的链接
  （`failed`，"它的链接消失了"），而不是在它的出口处，重试地址的条目保持它的开始自己的错误，也是在
  服务器在`ready`之前丢弃了链接。 一个开始一个推出恢复加载的推出的集合，所以它的入口报告
  那个负载；一个稍后的推出，在它的叉子立即轮到它之前找到它，并决定一旦开始,
  从它的开始消息（开始计时器限制等待）;在它的分叉之前的任何其他开始都没有列出，因为它有
  还没有读取它的集合，并在分叉时读取最新的。 启动仍未启动的故障（在
  路线解决，开始的拒绝）被恢复，一旦开始解决，一个新的开始，从未加入；一个新的
  hold对失败地址的解析会同步引发其失败，因此不会拒绝它以恢复到
  降落。 在`ready`之前，启动worker只保留其开始集的摘要及其目录和失败的构建,
  永远不要构建源。

### 应用工具包(`chord/app`;切片13)

决定"应用程序包，第1点"到"第5点"。 服务器上的`startServer(options)`，worker中的`startWorker(options)`
进入。 自以为是的小：一个应用程序是它的API，它的内置插件和一个启动脚本。

-**形状：**应用程序的布局是固定的：`src/api/v<n>/`（共享和每种模块）和内置插件根
  `plugins/`。 API是一个真正的包（决定"教程间隙"（3））：应用程序存储库的工作区包
  （`"name": "@acme/app"`，`"exports": { "./v1": ..., "./v1/web": ... }`）npm链接，所以节点，TypeScript，测试和
  插件构建解决它（测试导入插件的`contract.ts`）。 数据目录是一个`startServer`选项（没有环境变量），默认一个点目录以
  主目录中的应用程序。 一个服务器；worker类型是应用程序定义的列表，每个列表都有自己的主机类型
  params（分片是应用程序的）以及它如何启动（入口，启动数据，主体，空闲时间）;零种类是服务器
  只与客户。
-**主体和用户：**主体是微小的（一种和id）和应用程序的类型;该套件只需要服务器的
  主体，每个工人的（与工人的种类）和所有者的，该类型的应用程序选择的值（决定"工具包的
  所有者是应用程序选择的主体"：所有者可能是应用程序的用户之一；该工具包没有添加任何自己的）。 业主是
  严格的JSON，绝不是服务器的主体（启动时拒绝）；该工具包将其作为启动数据（`AppInfo.owner`）。
  用户数据存在于由用户id键入的对象中。 可选工具包插件：用户（具有应用程序提供的配置文件的帐户
  架构），身份验证器（设备配对，邀请链接，临时选择名称登录）。
-**身份验证：**单靠环回没有所有者：启动脚本打印一个带有一次性令牌的链接，该令牌设置
  所有者登录的签名cookie；所有者链接、所有者令牌文件和设备配对作为应用程序的
  所有者主体和仅所有者路由（配对的批准，邀请）通过规范JSON识别它，每个
  每个主体对象计算一次主体的密钥；在开始之间更改所有者将替换所有者令牌文件
  并撤销其旧的登录;默认情况下拒绝（HTTP组件拒绝没有主体的请求，除非路由
  或套接字是公共的）；`SignIns`发出并撤销登录（一个浏览器或设备作为主体登录：其
  cookie或令牌，它的过期，它的撤销；决定"登录，而不是会话"）；命令行客户端在标头中发送令牌（
  所有者令牌文件仅由应用程序的操作系统用户可读；来自其他机器的设备配对流）。 令牌是
  `<id>.<secret>`，只保留秘密的散列;浏览器在签名的cookie `chord-sign-in`中携带它。 浏览器和
  设备登录将保留在服务器的存储中，并在400天后结束未使用（浏览器的cookie一旦更新
  一天大的）；短暂的（选择一个名字的登录）只存在于内存中，最多`limits.ephemeralSignIns`（1,000）;
  通过它最古老的结束），每个结束与它的客户端的连接（它的最后一个链接关闭，没有打开一个
  分钟），并与服务器的运行。
-**Storage：**服务器的一个存储，每个worker在其类型下的目录和其存储的地址;插件
  永远不要使用数据目录路径。 `Files`，每个主机一个（决定"文件v2"），是默认的文件存储：其
  字节作为不可变的blob在主机的`files/`中，它在主机存储的表中的索引；每个文件在
  路径，文件夹作为索引条目并仅在索引中移动，每次写入的版本和共享blob（blob）的副本
  goes once nothing reference it），小写入和分块传输，幂等密钥，固定索引元数据
  （`source`，`ref`，`key`，`mime`，...）加上免费的`meta`，按文件夹查询，路径，`ref`和`key`，live文件夹
  列表（`FilesFolder`），工作人员推送到其服务器索引的每个空间的摘要，每个主机的上限，以及
  `copyFiles`用于从现有地址创建的新地址。 仅在需要真正路径的地方拥有原始目录
  由一个对象，在工人的目录下。 导出和导入主机创建的数据（`exportData`，`importData`）：商店的存档加上它的
  文件；导出什么都不会停止（一个正在运行的worker打包自己的存储；没有一个，服务器就会在
  worker's lock），import拒绝一个有数据的地址（决定"App kit命名和导出"）。
-**属于地址的数据**（决定"文档和表格行可以属于主机"；规范
  `host-keyed/spec.md`§6）：套件的存档格式2增加了`server.archive`，服务器的记录和行。
  到地址（`exportHostData`，JSONL)。 服务器的部分和工作人员的部分在两个时间点采取
  （没有交易跨越两个商店）。 `importData(archive, address, ctx, { existing })`拒绝带有数据的地址
  （一个目录，或服务器记录或行），将其替换为`existing: "replace"`，并复制到另一个地址下
  类型（主机单元和密钥重写）;`deleteData(address, ctx)`（在worker运行时拒绝）删除
  目录和服务器的数据。 **订购，没有耐久性承诺**（所有者，在三角洲审查之后：没有期刊）:
  在worker的锁下，导入将整个解压缩到暂存（尚未更改），移动现有目录
  撇开（替换），重命名暂存到位，并在服务器上提交最后一个，一个提交;在它之前失败，或
  一个明确的拒绝，撤消重命名和拒绝;一个未知的结果（`storage_failed`）撤消任何东西，并且是
  在拒绝中报告;aside目录只有在提交之后才会出现。 删除首先在服务器上提交,
  然后删除该目录。 崩溃窗口：放置目录和服务器提交之间的导入（修复:
  使用`existing: "replace"`再次导入）;服务器提交后的删除（无人引用的孤立目录,
  被重复的`deleteData`删除）；剩余的暂存目录。
-**插件：**应用程序的根（必需）和数据目录中的用户根;从git或npm安装;一个
  "应用更改"调用构建并推出到服务器，然后是每个正在运行的worker。 该套件将其提供给所有者
  作为服务器上的远程对象，`AppChanges`(`chord.app.changes`,params `{}`;decision"the kit serves the reload
  control",owner,2026-11-11;not built yet):state `marks`(插件组件的状态:`dirty`,`install`,`set`,
  `base`，更改的基本文件）和`apply()`，它运行`applyChanges`并回答每个步骤的主机，插件
  其新代码失败并保留旧代码，以及重新启动的基本文件将适用（`restartNeeded`）;任何其他
  校长被拒绝`forbidden`。 页面、终端和代理工具使用一个对象。
-**Restart needed**（决定"a base change answers restart needed"）：`plugins.state.base`命名基本文件
  与运行的内容不同（§21，重新加载循环，有一个锁存的异常）：应用程序的`base`
  文件和目录在开始时散列，服务器自己的代码（对其条目的最大努力静态扫描,
  `process.argv[1]`，由esbuild与服务器的条件捆绑在一起，只记录它读取的内容，在基子项中,
  在结束时被杀死：开始脚本的图形的字面导入，包括懒惰的，从来没有计算的`import(x)`
  或加载器的模块；未解析的文件的静态导入记录为消失，任何其他未解析的导入
  遗漏，报告失败的扫描），以及每个基本读取的字节（页面，终端，每个工人类型）,
  当套件观察它们和每次变化时进行一次比较。 没有建造的基地被记录为从未建造（其
  带有哈希的条目没有字节），所以`base`命名它，直到重新启动构建它。 `applyChanges`回答推出的问题
  结果和`restartNeeded`，基本文件更改（按顺序，在应用程序验证后：每个保存在
  呼叫计数）;没有重建或重新启动现场。 在开始录音期间申请（`app.baseWatched`之前）
  settled）等待它，以它的上下文和关闭为界，所以它的答案涵盖了开始记录的代码;一旦它
  rollout运行它从不拒绝（它的基本答案是它自己的验证发现的）。 基地'
  记录和扫描在开始后添加，离开其路径（`app.baseWatched`;直到它解决`base`不知道,
  空列表可能意味着"尚未比较";关闭不等待它）：服务器同时回答。 被锁住的
  异常复盖了加载服务器模块的节点和读取它们的扫描之间的窗口；
  时间戳不会显示它（粗糙或倾斜的文件系统时钟）在那里看不见。 页面和终端的基础
  使用服务器进程的条件（其标志的`--conditions`/`-C`和`NODE_OPTIONS`）解析包，或
  应用程序的`web.conditions`/`tui.conditions`;一个有自己的`execArgv`的工人类。
-**启动成本：**一旦服务器侦听，`startServer`就会解析;它构建的任何内容都不会在启动（所有者）之间保留
  决定"A"）。 Web和终端基础包以及每个工人类型的工人基础是在侦听之后立即构建的,
  一次，从文件中（`app.basesBuilt`在每次构建结束后都进行结算）：一个页面请求（页面,
  表面的文件，它的`base`哈希，一个启动器的启动）等待它的表面的构建，一个工作器的启动。
  一个无法构建的基础被报告（`AppError` `base_build`），并且只会失败需要它的东西：页面和
  表面的文件回答503，这种工人失败他们的启动；服务器运行，并重新启动。
  当上下文中止时，应用程序在表面的步骤等待其初始构建停止（构建继续：它
  被共享）。 该工具包的关闭首先结束了它自己的工作，它的表面是用上下文制作的，它的扫描运行在：
  surface的构建正在进行，扫描停止，他们的孩子在HTTP耗尽请求之前被杀死，所以一个请求
  等待停滞的构建回答503和关闭不等待它。 服务器自己的代码的扫描在生成后运行。 工人们被叉着
  `NODE_COMPILE_CACHE=<dataDir>/cache/node`，并且每种的worker base写入到
  `<dataDir>/cache/workers/<kind>/`在它的第一个叉（先清空，在关闭删除），只有当开始持有
  数据目录的锁:在开始关闭后结束的构建不写任何东西. 路径保持不变，所以Node的compile
  缓存知道文件（第一个worker启动的大约18毫秒）。 服务器自己的进程必须得到
  `NODE_COMPILE_CACHE`来自其supervisor或start命令（其模块在套件运行之前加载）。 一个最小的服务器
  `startServer`大约需要30ms;示例53的大约40ms，其第一个worker在启动后回答大约320ms
  开始（在开始路径上的构建大约为560毫秒）；节点在开始脚本之前加载Chord的源
  （大约390毫秒，大约110毫秒与温暖编译缓存）是剩余的成本。

### Web和TUI(第11片)

决定"切片11的点"，"切片11，P3"到"P9"和"教程间隙"（1）（页面状态）。

- `chord/surfaces`从服务器服务于客户端表面（web和终端）;`chord/web`是页面的客户端主机
  通过它的连接循环（p2的`keepConnected`），加载和应用插件的web方面。 每个基本捆
  客户端类型从应用程序的条目（内容哈希；用服务器进程解析的包）构建在服务器上
  条件，除非应用程序给自己的，所以一个页面运行服务器运行的Chord源;字体，图像和
  WebAssembly它的样式表名称是`assets/`下的文件，由它们的内容命名；一个页面是一个ES模块，每个
  字面上的`import("…")`在它的内容命名的`lazy/`下的一个懒惰的块，在第一次调用和
  通过共享块共享脚本的模块页面预加载，其输入与其余部分记录（编辑是
  基本代码：需要重新启动），一个完全动态的`import(x)`或一个无法解决构建错误的文件之一。
  它的文件，在一个包的基础也导入，一个模板或条件目标它匹配的每个文件（决定"懒惰"）
  页面模块"）；建立在基础子项中，表面的`close()`或其上下文的中止杀死该子项，或从
  线束的构建备忘录：决定"测试线束的构建备忘录"，一个为测试过程的生命保留的基础。
  请求，根据线束的合同，结帐不会同时改变;相同的备忘录保持工人基地）;在页面加载该类型的
  当前插件集为一个由哈希命名的组合文件，后来更改了插件每个一个脚本，每个脚本
  注册本身（没有eval）;新脚本应用到位（页面中的`host.reload`），他们的样式表（由他们的
  内容）之前加载，每个插件都留下了它运行的代码的样式表;页面通过一个
  web组件服务的对象（`WebScripts`，版本2;`TuiScripts`用于终端），其状态表示
  脚本站：`{ kind: "building" }`直到表面的第一个集合，然后是`{ kind: "built", set }`；表面的
  本地对象遵循构建的状态（`self.follow`），因此在构建期间不会推送任何内容，并且客户端持有它
  当它登陆时获取第一个集合;当它看到另一个基础时（在服务器重新启动后），页面会重新加载。 客户端启动时没有其
  服务器（一个页面脱机呈现，一个服务工作者的保存页面）：它在后台跟随脚本对象和
  应用以下开始时显示的集以及以后的集。 Web表面回答页面的位置
  最后几组已发布文件中的堆栈名称位于其插件的源文件中（`pagePosition`，只读：a
  插件自己的脚本通过它的内联映射，组合文件通过持有行的部分;决定"页面
  发布脚本中的位置"），因此应用程序在其插件的文件和行中报告页面的错误。
-**连接循环**（`surfaces/connection.ts`，决定"Slice11，P6";页面和终端的相同循环
  沙箱，它的时钟，定时器和唤醒给出）：下降后，它在250毫秒加倍到5秒后重新连接（由
  连接打开10秒；设备脱机时最长的暂停），一次唤醒（再次可见，重新联机,
  从后/前缓存恢复，网络更改）和唤醒后的第一个下降（
  在唤醒时，它取代了一个开放的套接字，一旦它的下一个ping过期（在
  至少1秒，对于冻结时持有的帧）；它放弃了一个在20秒后没有打开的套接字。
  `canRetry`旁边的下一个尝试，从来没有在它之前（一个页面的检查询问服务器的基础在HTTP：秒
  网络刚刚醒来），一次一个问题（关闭而一个是开放的，不要再问了）；一个"不"停止循环，
  它结束的尝试报告`waiting`。 一个客户端在那里询问服务器的基地：另一个停止循环，然后
  调用`outdated`（重新加载页面）。 状态：`connecting`，`connected`（插座打开），`waiting`。
- 具有自己的HTTP堆栈（p2）的应用程序服务于surface的文件本身（`webSurface({ routes: false, ... }, context)`:
  表面没有贡献`Http`路线，并给出`file`，`pageAssets`和`base`）;页面样式本身会打开
  kit的主题关闭（`startPage({ themes: false })`：没有`Themes`提供者，没有写在`:root`上）；一个页面构建
  离线并在其他地方服务（p2的云脑页面）
  是静态的（`startPage({ follow: false })`：它的组合插件，没有更新，永远不会过时）；
  加载程序通过tsconfig的`paths`（没有`dist/`的源签出）将其命名为（`tsconfig`）来解析包，并且
  基地也通过它们解决。 决定"具有自己的HTTP堆栈和样式的应用程序的表面"。
-**外观和主题**（决定"外观和主题"，2026-11-02;`src/surfaces/`）：主题是一个注册表中的数据,
  `Themes`（版本1;`Theme`：`{ id, name, mode, colors, web?, tui? }`），与基础角色`accent`，`bg`，`fg`,
  `muted`，`error`，`warning`，`success`（应用程序添加角色;后来的角色是从映射旧条目的版本
  后备主题）；插件贡献主题，而不是应用程序的基本CSS或组件。 一个校长选择一个黑暗的和一个
  轻主题（`ThemeChoice`，远程服务器上，按主机主键保存的首选项，如区域设置
  选择），系统首选项在它们之间进行选择;一个页面将活动主题写入`:root`上的CSS变量
  （`--<role>`，它的`web`附加），终端看起来是一个角色（`terminalColor`：真彩色或最近的256）。
  插件使用CSS模块限定其CSS范围。 Facet的样式表按其路径命名其源映射中的每个CSS模块
  相对于插件，作为脚本的映射命名它的文件，所以相同的文件构建相同的样式表，并且相同
  内容哈希名称，在任何签出。
- `chord/react`:`HostProvider`,`useHold`,`useWatch`,`useRegistry(R)`(`R`可能是`undefined`:no value;a value
  当组件在其第一个渲染中呈现时可用，使用`host.usableRegistry`读取，一次提交;否则
  它一旦可用，通过`host.registry`;读取另一个注册表或主机的值永远不会显示在`R`或
  主机更改;稍后丢失的值显示`undefined`及其恢复重新呈现，§11），`useRefState`，`useEvents(member, listener)`（挂载时订阅的事件成员，如下所示
  "Channels"），以及`usePageState(key, initial)`：`useState`的对由页面的主机保存在密钥下，因此是一个组件
  通过插件重新加载（一个新函数）保留它（§21，"客户端主机上的UI"）和`useSettled(value)`：
  解决每个Chord读取器在客户端重新加载（§21）后运行，为应用程序自己的读取器提供可能携带的主机值
  插件代码。 已结束或被拒绝引用的成员的`useWatch`给出了它的最后一个值（§7，"一个引用
  走"）；`useLive`说走了。 `useLive(ref)`（slice15§1.5）：引用，而它是活的，而它加载
  在它最后一次安顿下来之后（另一个`granted`的重新绑定，一个链接下降：工具停留，调用公园；
  引用自己的历史记录，而不是渲染读取的内容），`undefined`否则（没有引用，它的第一次加载，失败或
  拒绝，结束）；当它改变时，当它的`granted`改变时，它会重新呈现，所以给定的成员来来去去
  与授予相同的渲染（一个持有的引用在第一次渲染后绑定，一个允许的其他值重新绑定它
  当组件安装时，§6）。 终端是`TuiScope.live(ref)`，一个阅读器。 `useWatch(undefined)`和
  `useEvents(undefined, …)`什么都不做。
- `chord/tui/launcher`：一个节点客户端连接一个令牌，始终运行下载的代码（应用程序的终端）
  在`chord/tui`上的条目）在沙箱中（决定"终端的沙箱是子进程"：管道上的子进程
  在一个空的环境中，`--permission`什么都不授予，也不授予SQLite；内建的allowlist和一个冻结的
  内部替换`process`;一个网桥终端;外部的可信启动器，确认复制，打开并附加在其上
  自己的提示）;一个组件范围（`hold`，`watch`，`registry`（一个阅读器：一个现在可用的值被一次读取，所以
  首先绘制有它），`on`（一个事件成员的监听器），在dispose上发布,
  一个`changed`回调
  app的重绘；`pageState(key, initial)`，主机与`usePageState`共享的页面状态；`optimistic(read, reduce?)`,
  一个读者显示乐观的行动，而他们的电话挂起，与`add`和`pending`，反应的`useOptimistic`,
  §3），没有pi-tui依赖性。

### 消息和语言（在slice11之后构建）

决定"应用程序工具包中的消息和语言"，在构建中完善（2026-11-03）。 人们阅读的文本是按
查看器，从不由服务器。 共享的部分在Chord的根（`src/surfaces/`，便携式），`useMessages`在
`chord/react`、`scope.messages`、`chord/tui`、`lang`和`dir`、`chord/web`；该套件适用于`Translations`
服务器，工作人员，页面和终端和服务器上的`LocaleChoice`。 应用程序重新导出插件使用的内容。

```ts
// plugins/notes/messages.ts: one shared file every facet that renders imports
export const messages = defineMessages("notes", {
	en: { newNote: "New note", count: (n: number) => (n === 1 ? "1 note" : `${n} notes`), saved: (title: string, at: string) => `Saved "${title}" at ${formatTime(at)}` },
	de: { newNote: "Neue Notiz", count: (n) => `${n} Notizen`, saved: (title, at) => `„${title}“ um ${formatTime(at)} gespeichert` },
});
// plugins/notes/web.tsx
const { t, locale } = useMessages(messages);                 // re-renders on a locale or translation change
self.contribute(Translations, messages.translations);        // in the facet: the plugin's own catalogs
// plugins/notes/worker.ts: a message as data (state member `notice: union([MessageSchema, nul()])`)
draft.notice = messages.message("saved", note.title, note.at);   // { namespace: "notes", key: "saved", params }
// any client: t.render(notes.notice.value)
```

-**代码中的消息：**`defineMessages(namespace, catalogs)`（命名空间是一个类似类型的名称；目录键是
  语言标签，规范化）返回`t`，由第一个目录键入：其他人接受他们的函数的参数
  其中的类型、缺少的键、未知的键或错误的参数是类型错误（当只有字符串不同时）,
  TypeScript可能会在第一个目录的行报告缺少键）。 值是字符串或函数`formatTime(at,
  options?)` (a `Date`, milliseconds or an ISO string; `args: (old) => current` by default) and `formatNumber(value,
  options?)` use `Intl`随着语言环境被渲染，平台在渲染之外。 一种语言保留一个格式化程序
  按选项对象（ERNDL-1320；`WeakMap`内的选项对象按语言确定的`WeakMap`，默认值
  常量保持不变）：格式化程序的成本约为34μs，格式约为1μs，因此调用者声明其选项
  一次作为一个常数（`const WRITTEN = { dateStyle: "medium", timeStyle: "short" }`），以及随
  消息的参数（货币）作为每个变体的一个常量；内联文字是每个调用的新格式化程序，收集
  与字面量（约7μs比缓存之前：其`WeakMap`条目，接受）。 在渲染之外，什么都不是
  保持（没有热路径，并且平台的默认区域设置可以更改，浏览器的）。
-**`t`是每个主机**（细化（3））：`useMessages(t)`返回绑定到`HostProvider`主机的`{ t, locale }`,
  `scope.messages(t)` a `t`绑定到作用域的：在每次调用时都读取主机的语言（`t.reading(read)`，A `t`
  读取语言`read`返回），所以一个保持过去的变化呈现当前语言并保持none（§21，"UI
  在客户端主机上"）;`useMessages`给出了一个新的`t`与每种语言（记忆的孩子看到变化）,
  `scope.messages`调用`changed`;`t.in(language)`绑定到任何`Language`。 简单的`t(key, ...args)`呈现在
  正在进行的渲染语言(a**render scope**:synchronous,set while a bound `t` calls a message function,so
  一个嵌套的普通`t`或`formatTime`跟随它），并在第一个目录（服务器，测试，日志）之外。 非也。
  模块级当前语言：一个进程运行多个主机，一个服务器呈现每个收件人。
-**呈现一个键：**沿着语言链（`pt-BR`，`pt`）：主机的命名空间的`Translations`目录
  和locale，否则是插件自己的;否则是第一个目录。 进一步向下发现的每个密钥都报告（`fallback`），a
  抛出的消息被报告（`failed`，命名它的插件）和链继续（使用站点守卫
  贡献，§17）。
-**任何命名空间的消息**（ERNDL-1320）：一个页面呈现其他插件的消息（拒绝，蜱的标签，一个
  作者行）与`renderMessage(message, language)`：绑定的`t.render`在声明命名空间的
  `defineMessages`制作了（它自己的目录和它的第一个，`MessagesSource`），这是它在`t.translations`中的第一个条目
  承载（`declaration`）和主机的索引保持（`TranslationIndex.own`）。 具有相同对象的相同函数,
  所以它的渲染完全像插件的`t.in(language).render`一样（链，回退，只有自己的键，每个
  语言的渲染范围内的功能，报告）。 主机没有声明的命名空间显示键,
  报告的`unknown`：一个插件，其其他人显示的消息（拒绝，蜱的标签，状态中的数据）贡献
  `t.translations`来自每个客户端类型的一个方面，显示它们，甚至一个没有其他东西的客户端。
  `renderMessage`取一个`Language`：在它的主机跟随一个之前（`hostLanguage`是`undefined`直到跟随者
  starts)调用方显示密钥。
-**翻译**（改进（1），（2））：一个注册表（`chord.translations`，版本1），其贡献是
  `{ namespace, locale, messages, override?, declaration? }`（一个贡献者为每个注册表贡献一次，一个
  翻译插件翻译几个命名空间）。 插件自己的目录是它的内置贡献。:
  每个呈现方面贡献`t.translations`，因此注册表知道提供的每个区域设置（对于设备默认值
  和设置列表），并且第一个条目携带命名空间的声明（`declaration`，由`defineMessages`设置
  在第一个目录的条目按位置，从不通过翻译）;`t`仍然呈现自己的目录，如果一个方面
  忘了。 组成的`TranslationIndex`每个命名空间和规范区域设置保留一个目录：第一个按插件名称
  胜利和另一个报告（`registry_conflict`），`override: true`赢得没有它的目录;无效
  locale被遗漏，报告;`own`保留每个命名空间的声明及其插件，正如条目携带的那样，在
  一个通过表（第一个通过插件名称;第二个报告`registry_conflict`;一个复盖，也是一个
  在插件自己的贡献中，永远不要触及它）;`locales`列出了提供的每个语言环境。 目录可能是部分的
  （`MessagesOf<typeof t>`是翻译填充的完整形状）;贡献是每个主机，所以翻译插件
  将它们保存在共享文件中，并从呈现的每个方面贡献它们。 目录从不交叉链接。
-**语言环境：**`LocaleChoice`（服务器上的远程，params `{}`，每个主体：`pick`，最多35个语言标签
  字符或`null`，和`choose`），保持像主题选择：两者都是**首选项**（`preferenceContract`,
  `preferenceFacet`：由服务主机的主密钥`host.principalKey`，最后一个选择的持久文档
  10,000个选择者；ERDL-1320：一个应用程序，它的钥匙留下了校长的登录，每个人都可以选择一个选择。
  设备，在一个插槽中）。 一个pick存储在`~`下，键：没有存储的键是一个数组索引，一个对象将
  首先列出，所以无论年龄如何，首先驱逐（`"42"`）。 之前存储的Picks（在裸规范JSON下）永远不会
  再次阅读，所以每个应用程序的选择重置一次与此更改，并在绑定下老化。 客户的
  `followActiveLanguage(host, preferred, changed, report, ctx)`解析区域设置：目录提供时的选择
  （或其语言的基础或其他区域），否则设备提供的第一种语言（`navigator.languages`）
  在页面上，然后是`languagechange`；终端中的系统区域设置：启动器的`locales`，默认情况下
  `LANGUAGE`，`LC_ALL`，`LC_MESSAGES`，`LANG`，然后`Intl`的，在桥的开始传递），其他英语（
  真相），否则第一个提供。 结果，一个`Language`(`{ locale, dir, chain, translations, report }`;`dir`从
  语言环境的可能脚本），是主机在`chord.language`下的页面状态，即`useMessages`和`scope.messages`
  跟随;它仅在区域设置或索引时更改，没有任何内容重新加载。 追随者不保留自己的索引:
  当`Translations`失去它的价值（它的提供者去了，或者重新加载退出了它的组合，下一个抛出）
  语言回退到没有翻译，直到注册中心再次有一个（§17）。 一个页面写入`lang`和`dir`
  在其根元素上。 报告各转到客户端的`onError`一次(`{ kind: "messages", report }`)。
-**消息作为数据：**`t.message(key, ...args)`返回`MessageData<"notes", "saved">`（`{ namespace, key, params }`;
  `Message`是链接协议的），仅适用于参数为JSON标量（`MessageParam`）的键，因此`Date`
  参数不编译。 合约成员使用`MessageSchema`（任何命名空间和密钥）。 两者都住在内核的
  `data`自切片15（拒绝携带一个，§6），由`surfaces`重新导出。 `t.render(message)`
  在类型级别拒绝另一个字面名称空间，并在运行时检查跨越链接的内容：另一个名称空间，一个
  键第一个目录缺少或没有列表的参数显示键（报告的`unknown`），这是一条抛出的消息
  它的参数显示密钥（报告`failed`）。 不会翻译提示、模型输出、日志和错误代码。

### 频道

带有确认窗口的WebSocket字节通道，与对象链接分开，在
终端（切片10d6）；它们将建立在插件套接字的顶部。 游戏般的流量（位置，光标，样本
由他们自己的时间线插值）是事件（第11节，决定"事件：fire-and-forget成员"）：有损JSON
对象链接上的值，在`useEvents(member, listener)`响应中订阅（在安装时订阅，
最新提交的侦听器调用：在布局效果中更新，因此在渲染的提交和它的提交之间传递的事件
被动效果到达渲染器的侦听器），并在具有`TuiScope.on(member, listener)`的终端中（在dispose上停止）;输入上升为
通过客户端自己的最新发件箱调用。 WebSocket是TCP：一个丢失的数据包会阻止后面的所有内容
对于往返;WebTransport数据报是后面的路径。

### 分块转移

大字节传输由拥有对象分块：`begin`，`append({ upload, offset, bytes })`，`finish`,
`read({ id, offset, length })`，每块约1MiB。 期待的`append`是背压;下降后
writer询问存储的偏移量并恢复;未完成的上传过期（所有者的例程）。 帮助者包装
循环。 Chord没有流类型（它需要自己的丢弃、取消、中继和重新启动规则）。

---

## 24. Durable集成和可移植性

### Durable

- Durable不断导入今天的Chord的`context`，`delta`，`json`，`output`和`sqlite`;`next/`导入相同
  模块，所以`Context`、`Draft`和`JsonValue`是一种类型。 Durable的对话视图、任务图和文档
  是`Watchable`s通过Durable的手表（Durable的`WatchHandle`现在住在Chord）;Durable采用和调度
  它们在存储的提交（S1，W1;`StoreStorage`是存储的提交步骤）中同步进行，因此在Durable视图上派生它。 这需要Durable在采用提交时发布提交（owner,2026-10-26;a pi change,upstream first;explainer `durable-observers/`）：在`adopt`内部，它的跟踪器，遥测事件和内部观察者（视图挂载，任务图，调度器，提交）运行，并且主机`observeCommits`观察者在观察者之前排队的一个微任务中调度，因此它们在提交解析和每次中止队列之前运行，但是在存储的同步步骤之后，永远不要在Chord的批处理中；主机侦听器和监视侦听器之间没有顺序（所有者，2026-10-26）。 Durable的public primitive for adapters是一个同步观察者，`observeConversation`，`observeTaskGraph`，`observeDoc`（它的`advance(call, ctx)`获取一个`WatchCall`并在`adopt`内部运行：仅记录，没有等待，没有Session调用，没有抛出）;`watchXXX`建 Chord的`self.follow(attach)`（切片6b D9）是它的一个来源。 否则，派生两个Durable视图在一个提交的帧之间进行计算。 使用`StoreStorage`，Durable的`adopt`在主机的批处理中运行;商店对Durable一无所知（没有特殊情况），只需要它的step和flush来保持同步。 Durable的
  状态获取器（`documentState`，`viewState`，`taskGraph()`）和`replicatedState`家族被移除（W14）。 只有
  纯数据在Durable和v2对象之间交叉。
-**线束是核心方面的一个对象**（基本代码）：一个带有空参数的`Harness` `local`对象，所以主机生存期（它运行在工人的整个生命期）,
  无论是否有人持有）在障碍期间打开Durable与`self.open`暂停并获取模型
  从注册表项访问和执行环境，查看每个使用:

  ```ts
  const models = self.registry(HarnessModels);              // declared dependencies (slice 8 S3): activation waits
  const envs = self.registry(HarnessEnvironments);
  const extensions = self.registry(HarnessExtensions);
  const harness = self.open(async (context) => Harness.open(await StoreStorage.open(store, Harness.name, context), {
    models: () => models.value,                              // read at use
    env: (target) => envs.value(target.cwd),
    settings: () => currentSettings(),
    registry: registryReader(extensions, context),           // Durable's RegistryReader over the composed value (slice 8)
  }, context), (h, _reason, context) => h.close(context));
  ```

  Durable的`models`和`settings`接受函数（pi `7ec1f648e`）。 Durable打开时暂停调度；基本代码
  在`await host.load(...)`之后调用`harness.resume()`;worker首先连接到其父级（W6），因此host-lifetime
  商店可以在屏障期间引用服务器类型；在`load`停泊期间到达的请求，就像对
  加载对象（refines R17）。 一个缺失的工具给它的调用一个模型看到的错误结果；一个缺失的模型使生成
  报告"模型不可用"并等待（不失败），直到出现模型贡献；缺少定义的任务
  保持阻塞（`missing_task`），直到插件安装或任务中止，就像Durable一样。
-**Durable从其他对象的视图**（切片8§5）：Harness对象将其`Native<Harness>`贡献给a
  p3的注册表;另一个对象声明注册表（`self.registry`），唤醒它（`self.retryOn`）并遵循
  对其价值（`self.follow(harness, (open, observer, ctx) => open.durable.observeConversation(id,
  observer, ctx))`，决定"a follow re-attaches over a changing source"，ERNDL-1191)。 A Session收尾
  Durable的同步观察者`failed`（"会话关闭";决定"Slice8S1";appwatch仍然结束`ended`）;
  重新加载首先撤回旧的Harness，因此该结束是旧的附件并被忽略，而下一个Harness的
  视图作为一个替换（`[["r", view]]`，在它附加时提交的内容之后）到达：没有任何失败。 A
  仍然给出的Harness的失败将使成员(`follow_failed`)失败，在退避后重试或与下一个成员一起重试
  Harness;对象保持活动状态。 虽然没有给出Harness，但成员保留其最后一个视图。 先失败了
  附件将对象`transient`作为任何激活失败：`self.retryOn(harness)`在下一个Harness上唤醒它
  （没有它，它等待它的退避）。 `registryReader`的监听器在Chord的批处理中运行：它只唤醒
  Durable的调度程序（`invalid/reentrant`那里的Chord调用）。 只保留附件的后续来源
  它的`detach`（`FollowAttachment.detach: (this: void) => void`，自己调用），从来没有附件：它的第一个
  一旦后来的一个替换它，它的价值就会消失，在这两种形式中（决定"一个跟随的来源只保留它的附件
  detach"，ERNDL-1289)。 运行时也不保留：Durable的挂载只保留每个观察者的最新版本，并且
  它们之间的适配器（p3的转录跟随器）只保留Durable的分离。
- `HarnessModels`和`HarnessEnvironments`从模型和envs插件的一个贡献开始
  拥有本土派的对象;几个提供者或环境类型是他们的`compose`。 模型重新加载后
  下一个请求使用新的运行时；正在运行的流在旧的运行时上完成。
-**Chord从Durable代码（Q6）：**工具，钩子和部分得到Durable的`ToolExecutionApi`和一个`Context`，从来没有一个
  Chord `ctx`。 p3的核心打开了一个基本上下文，在一个键入的键下持有主机
  (`withContextValue(ChordHostKey, host, …)`);每个阶段上下文都继承它。 核心帮助程序从
  任何Durable上下文：`chord(async (ctx) => …, context)`=`host.root(fn, context)`（主机主体；归因为
  数据；`fn`沉降时释放的引用；切片8D3)。 没有包装
  工具和没有p3`defineTool`. 客户端永远无法以这种方式访问（它们不可寻址）：一个需要
  用户经历所有者的状态，例如问题服务（`apps/p2/docs/questions.md`）：面向模型
  `ask_user`工具和任何其他工具调用`Questions.ask`/`wait`，选项卡呈现打开的问题和`answer`它们。
  用这个例子记录。
-**代码模式**（一个插件）保持拥有其`pi-codemode`沙箱;它的工具条目查找当前沙箱时
  `execute()`启动，因此在重新加载（例如在批准挂钩中等待）之前由阶段固定的调用在新的
  在`reload`和`close`上，它的`close`分离了旧的沙箱，立即返回并在它的
  脚本完成或在`closeTimeout`（最多30s，R16，Q7）之后；在工人停止后，Durable像今天一样重播。
-**遥测：**`HarnessOptions.telemetry`;提交和任务存储可选载波（第29节）。

### 可移植性

在内核中采用：主机=身份加化身；加载器是一个适配器；值独立于
运输;持久状态仅在持久化文档中。 一个Durable对象部署
（`apps/p2/docs/research/chord-on-durable-objects.md`）将逻辑主机映射到DO，在构建时编写插件
（Worker forbid `eval`），用边缘路由替换中继树，并对例程使用警报。

>**需要决定：一个Durable对象配置文件。**问题：当客户端保持连接时，DO可能会丢失内存
>（休眠）;例程需要唤醒（每个DO一个警报）;DOs之间的链接是RPC存根。 不需要热装
>那里;插件组成是。 以后再说吧。

---

## 25. 应用程序：所有权和移植

-**每个事物都有一个所有者，它所属的最小对象;**所有权巢;在创建时设置的规则被编写
  在创建提交（Durable `createConversation`与`init`）。
-**核心所有者始终存在;**插件所有者可能会丢失（可选依赖项是由
  依赖，第7节）。 避免一个核心上帝对象：每个核心所有者只拥有属于它的东西。
-**撤销共享商店中的工作**代表主体运行工作的商店存储授予（或设备）
  作为与工作的数据，并与赠款所有者的实时赠款进行协调（例行公事中止工作，撤回问题,
  drops queued input which grant不再存在）；no revocation hook。 撤销与
  例程的运行被接受（R10）：在其中启动的步骤仍然运行;总是有一些窗口。
-**在不启动worker的情况下阅读**是普通插件中的普通pub/sub：其worker方面的主机生存期对象
  在本地记录摘要并将其发布到插件的服务器对象（来自源上例程的方法调用）；客户端读取
  服务器对象，从不启动一个worker；它保留每个会话的最新值（如果必须的话，一个文档）
  生存服务器重新启动），并忽略来自较旧的工作者化身的报告。 **呼叫者的化身是
  由Chord(R20)标记：**通过链路到达的呼叫从链路握手中携带呼叫主机的化身
  （`ctx.incarnation`，在`ctx.principal`旁边，不是主体或其密钥的一部分，因此对象标识不
  随着重新启动而改变）;没有人将其作为数据发送，并且无法伪造。 在中继的呼叫中，它是**源**主机的
  化身（Q13，所有者，2026-10-21）：中继从保持进入的链接中获取它并将其发送到
  上游`hold`（客户端的值被忽略，就像它的主体一样）；调用继承它们的持有（第4节）。 Session列表，状态，孩子，未读和
  工件列表遵循这一点。
-**移植指南：**核心在数据上执行的内容以核心拥有的格式存在，由创建的插件编写
  数据;插件的私有文档仅由该插件读取。 示例：子标记一杆和
  cwd-在核心每会话策略文档中跟踪子会话(`readOnly`,`followsSessionCwd`);
  聊天，然后阅读它;`ReadOnlyConversations`和`SessionCwdFollowers`走开。
-**p3建在p2旁边，**完全隔离（`apps/p3`，自有数据目录），无需迁移p2数据；插件为
  从功能映射（`apps/p2/docs/p3-functions/`）派生，而不是一对一移植。
-**Session生命周期：**archive retires nothing（停止worker，结束访客访问，关闭转发）;一个会话
  删除删除整个会话（标记的文档，工作人员的数据库，文件，目录条目）。

---

## 26. 需要的决定

打开，用命名的切片或具体的案例来决定（数字保持稳定；其他的一切都被决定并折叠成
本文件）:

| # | 题目 | 部分 | 何时 |
| --- | --- | --- | --- |
| 11 | 流动的地方 | 20 | 移植登录时 |
| 14 | 项目插件 | 21 | 自己通过`plugin-loading.md` |
| 16 | 一个Durable对象配置文件 | 24 | 当DO目标变得具体时 |
| 24 | 每种类型的漏极复盖：主机选项或固定（无安装看门狗: `reload` 采取应用程序的上下文，决定"切片7b的开放点"（4）;重新启动的旧尝试是由 `reloadDrainTimeout` 失败的工作 `finish` 后退1-60s和块后五次失败,决定) | 3 | 如果一个真实的案例需要它 |
| 28 | 阿斯特拉的断路器（一个硬的运输缓冲帽加上一个失速截止日期）；心跳是建立的，上限从未决定过 | 3 | 如果一个真实的案例需要它 |

应用程序（p3），从功能图，决定每个域时，p3设计:

| # | 题目 | 问题和选项 |
| --- | --- | --- |
| 17 | 会话文件 | 服务器上的一个所有者`SessionFiles {session}`用于上传，发送文件快照和工件版本（每种类型的上限，索引可读，没有工作者，复制克隆/叉，会话删除）；建议的子点：一个预览限制，叉子的工件列表，将附件复制到远程环境中 |
| 18 | 会话删除 | 每个会话对象加上`SessionTag`加上一个会话目录，或所有者通过注册表挂钩；每个会话或全局搜索索引加上一个挂钩 |
| 20 | 连接池 | 到一个环境的SSH连接存在四次：一个拥有池的所有者，或每个使用的连接 |
| 21 | 使用单个编写器配置文件 | 设置、模型和身份验证由每个进程监视，并由两个进程编写：服务器上的一个所有者，其他所有者遵循其状态 |
| 22 | 文件格式作为版本化接口 | `envs.json`，下载，上传没有版本：版本他们像文件，或保持每个内部给一个所有者 |
| 23 | 终端主机进程 | 具有自己代码的分离进程：修订的一部分（重新加载或重新启动）或故意在外部 |

---

## 27. 版本和适配器

| 表面 | 版本 | 关于变化 |
| --- | --- | --- |
| 对象类型 | `version`加合同指纹 | 每个变化颠簸;正向进化和`checkAccepts`（Q10）;否则`contract_mismatch` |
| 登记处 | `version` | `accepts`适配器上的贡献 |
| 文件 | `version`+模式指纹 | 纯`migrate`，在访问时；没有凹凸的模式更改失败对象`broken` |
| 工作 | `version` | `accepts`映射旧的args和结果转发（`finish`，`running`）;状态文档自己的`migrate`;`blocked`没有适配器或更新版本 |
| 土着人 | 无 | 对象在重新加载时重新启动 |
| 列集(第14片) | 无 | 在读取打开时按列名称和类型检查，并在其绑定更改时再次检查 |
| 命名查询（切片14） | 它的合同（参数模式在指纹中） | 作为任何成员；命名查询的编辑和`accepts`是结转的 |
| 订购会员(ERNDL-1317) | 它的合同（行模式，密钥，指纹中的有效顺序和方向） | 作为任何成员;编辑和`accepts`延迟与命名查询'（[ERNDL-1318Chord：进化和接受对有序和查询的编辑members](https://linear.app/earendil/issue/ERNDL-1318)） |
| `cached`会员(ERNDL-1354) | 它的契约（每个缓存的行模式，密钥和指纹中声明的形式） | 作为任何成员;`evolve`携带它不变 |
| 入场(第14片) | 电线上没有 | `evolve`的`admission(schema)`;重新加载的分期比较其指纹 |
| Durable任务和文档 | `version` | Durable's `migrate` |
| 链路协议 | 协议版本 | 拒绝；主机一起更新 |
| UI组件、Chord和应用程序Api | 还没有 | 公开它们；稍后使用SDK进行版本控制 |

**代码中的合约演变（Q10;在`packages/chord/src/contracts/`中实现，请参阅其自述文件）:**

```ts
export const NotesV1 = remote("notes", { version: 1, params, hostAddress,
  state: { notes: arr(NoteV1) }, methods: { add: method(NoteV1, Id) }, ticks: { write: { gives: ["add"] } } });
export const NotesV2 = evolve(NotesV1, (e) =>
  e.state("notes", arr(NoteV2)).args("add", NoteV2).renameTick("write", "edit"));
tickMapping(NotesV2, 1);   // Map { "write" => ["edit"] }: a grant row written at v1 reads as today's tick

const accepted = checkAccepts(NotesV2, {
  1: { state: { notes: (current) => current.map(toV1) }, methods: { add: { args: (old) => toV2(old) } } },
});
```

- 历史记录从一个完整的基础开始，并有一个明确的版本（`remote()`/`local()`；`local`有平坦的版本）
  `members`)。 `evolve(prev, (e) => …)`总是用结构化编辑来继续它，这两种编辑都是一样的：`state`,
  `addState`,`removeState`,`args`,`result`,`method(name, args, result)`,`addMethod`,`removeMethod`(a)
  成员离开每个tick虫的`gives`；一个新的成员通过在同一版本的tick虫编辑中命名给出），
  远程合约的tick虫(D149,D153Q3,Q4,Q7)`addTick(name, { label?, gives? })`,`removeTick(name)`(它离开
  每个`gives`），`renameTick(from, to)`（相同的标签和给出;给它的tick给新名称）,
  `changeTick(name, { label?, gives? })`（单独一个标签保持指纹）和`splitTick(from, { to: { label?,
  gives? }, … })` (new names only, at least two; ticks that gave `from`give all of them),对于本地合约的keyed
  成员`keyed`，`addKeyed`，`removeKeyed`（切片7b;所有者,
  2026-10-26：键控成员的版本按键映射），对于事件成员`event`，`addEvent`，`removeEvent`
  （决定"事件：fire-and-forget members"），以及`addMembers({ state?, methods?, events? })`，一组新的
  成员一次，每个添加和键入作为其单个添加将是（一组插件传播到一个新的声明,
  如p4的共享文本，添加到现有文本中;决定"一次添加一组成员"）。 每个版本都在声明时具体化，并在第一次阅读时进行指纹识别（决定"一个版本的指纹"）
  在它的第一次阅读"），所以一个旧的插件自己的v1副本计算相同的指纹;没有构建步骤，没有生成的文件，没有手工复制的指纹。 编辑撰写
  顺序，每个都根据当前的草稿进行检查；在版本的末尾，它的tick虫是根据它的
  成员（每个名称都存在，没有循环）和历史记录中的名称（名称是成员或tick，绝不是两者）。
-**成为followed或plain**的成员（`e.state("list", listOf(Note))`，`e.state("list", arr(Note))`;
  ERNDL-1242）是一个编辑，具有像任何更改的状态成员（形状保持时的身份）一样的映射：提供者
  从其保留中读取每个使用者的版本，并且成员是普通的版本保持订阅。 那个
  版本的承诺是成员的价值：它的对象跟随成员为每个这样的持有者的生命（持有，绑定或
  等待，或提供者主机上的引用;第11节，"对象级需求"），并且持有者水合（a
  持有的`bound`，引用的`live`）只有当成员有它的第一个结果时，也当它加入一个对象时。
  员暂停。 持有的声明跟随集（第7节）仅在其常见情况下（活的）以相同的方式等待
  在对象自己的版本和指纹上的实例）；在流失、回滚或通过映射将其绑定为
  平原跟随(ERNDL-1490采取这些)。 没有新的基础：与赠款不同，following没有每个版本的拒绝。
-**跨版本的刻度**（D149，D153;`contracts/ticks.ts`）：`tickMapping(contract, fromVersion)`映射刻度名称
  写在旧版本（存储的授予行，事物层）到当前版本的：每个刻度
  版本到tick它成为（本身，它的新名称，分裂的目标，`[]`删除时）;地图缺少的名称是
  在该版本上没有打勾（保留并被读者忽略）;`undefined`对于历史记录缺少的版本（更新于
  的代码，或者在一个新的基之前）。 一个版本记录从它之前的版本开始的步骤(`VersionData.tickStep`,
  当它添加、删除、重命名和拆分时没有刻度）；旧版本的地图是由第一个步骤组成的
  使用，从最近的更新版本已经组成，并保持与历史（`contracts/images.ts`;每个历史
  它自己的，随之而来），所以声明一个历史不会构成任何东西，一个没有步骤的版本共享下一个地图,
  后来的查找不会计算任何东西。 旧消费者的`granted`通过它们读回（§7）。
  刻度编辑不需要`accepts`映射。
-**一个新的历史基础**（一个参数的变化，一个被赋予或普通的成员，也通过删除和重新添加:
  slice15§1.1，D153Q2，因为一个较旧的消费者的引用类型说哪些成员总是在那里）是一个新的
  `remote()`/`local()`有一个明确的版本，不接受旧版本：旧插件得到`contract_mismatch`
  并且必须更新。 移动一个成员从一个tick到另一个保持它给定和不需要基地. 历史记录了
  每个成员的已发布版本（`ContractData.given`）的答案：一个成员只有一个未发布的草稿（添加）
  并在一个`evolve`中删除）是新的，当更高版本添加它。 在第15片之前用变体声明的合同
  继续作为这样的基地。
-**映射与提供者共存，**永远不会在合同中：纯`checkAccepts(contract, accepts)`（由
  对象层）需要，在类型级别，并再次在运行时，在旧的存在的每个成员的映射
  版本和更改或被删除，因为：更改状态`(currentMember) => oldMember`，删除状态`(current
  state) => oldMember` or `result: (current) => old` (the state the instance's caller was granted), `"refuse"`, `"refuse"`,removed methods
  `{ call }`或`"refuse"`（一个改变的也可以采用`{ call }`；下面），改变的键成员`(current document) => old document`或`"refuse"`（每个键映射
  对于较旧的本地消费者），删除键控成员`"refuse"`，更改事件成员`(current value) => old
  value` or `"refuse"` (section `events`, flat as every section: `{ 1: {
  events: { paddle: (current) => old } } }`; `chord.links.closed { reason }`拒绝该版本的绑定，作为拒绝状态
  员做）。 **拒绝是静态的每个供应商和版本（切片15§8，（B））：**与任何拒绝成员的版本
  被拒绝给每个消费者，无论它的调用者被授予什么；一个消费者拒绝为一个给定的成员等待一个
  出版，即使没有授予它。 被拒绝的持有者等待未绑定(`failed { waiting, contract_mismatch }`,
  报告`unbound_long`，没有持有人，不在存在），直到一个出版物适合它，如切片15之前。 重新启动旧的
  尝试拒绝一个版本不服务它同时，等待在重新加载门的调用运行，只有当新的
  提供者不拒绝其版本，并且拒绝解除提供者不再绑定的版本的持有者的绑定,
  正如going live所做的那样）;添加的成员不需要任何东西，并且删除的事件成员也不需要（上面规则的例外:
  一个较老的消费者绑定并没有接收到它；一个事件没有水合的价值）。 无操作编辑需要身份
  映射。 无类型的JavaScript提供程序在声明命名成员时失败；未知的键和错误的形状是
  被拒绝了。 较旧的使用者获取其版本映射映射的每个事件，每个绑定较旧的每个发射运行一次
  版本（实例每个版本保留一个映射，而它的引用被绑定，与最后一个和
  在实例结束时）；一个映射，它抛出仅针对该版本发出的丢弃，每个失败报告一次
  集(`event_mapping_failed { object, member, version, error }`)，并在下一次发射时再次尝试。
-**替换**（`{ call }`）通过当前API在提供商的主机上提供旧版本的方法
  任何主机上的调用者授予旧方法（授予持有者的方法：§7，"旧消费者的授予"；
  删除一个打勾：通过给它的持有者版本的打勾；没有打勾的呼叫者被拒绝
  `forbidden`在替换运行之前）：`call(args, ctx, current)`获取旧参数（根据旧参数进行检查
  schema）并返回旧的结果;`current`是对象的当前方法和状态成员作为其工厂
  为调用者返回它们（给定的调用者被授予；尝试自己的成员，因此每个对象替换
  到达它自己的对象），由当前版本键入，给定成员可选:

  ```ts
  const MachineV2 = evolve(MachineV1, (e) => e.removeMethod("exec").addMethod("run", RunArgs, str()));
  host.serve(MachineV2, ({ id }) => ({ name: constant(id), run: (args, ctx) => runOn(id, args, ctx) }), {
    accepts: { 1: { methods: { exec: { call: (args, ctx, current) => current.run({ ...args, cwd: "~" }, ctx) } } } },
  });
  ```

  替换的是提供者自己的代码：`current.run`是工厂的函数，直接调用，没有
  它自己的承认，参数检查或调用计数（调用自己的授予检查，旧方法，首先运行）。 所以
  替换传递它自己的`ctx`，工厂方法运行的处理程序上下文：`current`的方法
  完全取那个`ctx`的类型（它自己的上下文`withCancel(ctx).context`是一个类型错误）。 的尝试
  保持它暴露的成员只有当它的提供者有一个替代品;他们去尝试。 非会员
  授予是不存在的（`undefined`），也是一个像`Object.prototype`的命名：授予的投影继承no
  `Object.prototype`字段（它的原型是共享的，冻结的，没有成员）。
-**指纹**是模式感知，仅限数据的正常形式的哈希（`hash64`，可移植，而不是安全边界
  (`NORMAL_FORM_VERSION`，绑定协议；每个成员一个同类节点：`{ state }`(`{ state, followed: true }`
  对于后面的一个），`{ args, result }`，`{ keyed }`，`{ event }`，所以没有keyed，event或followed的合约
  成员保留其指纹）：注释仅在模式节点上丢弃，`required`/`enum`排序,
  联合和交集顺序保持（它的意思是：默认值），JSON模式关键字的白名单，可执行特性
  拒绝;字节是一个`{ type: "bytes" }`数据标记。 模式被深入复制到私人历史中（从不冻结;按照惯例不可变）。
-**模式助手：**`str num int bool nul lit oneOf union obj arr map opt bytes unknown`和`type Static`;状态
  成员标记`listOf(Row)`和`whileFollowed(schema)`（第5节）。
-**品牌**(ERNDL-1537):`Brand<B, N>`是`B`(`string`或`number`)，仅在类型中以`N`的名称区分，以及
  `str<T>()`,`int<T>()`,`num<T>()`取`string`或`number`的任意子类型`T`:a `Brand`(`type WorkspaceId =
  Brand<string, "workspace">; const WorkspaceId = str<WorkspaceId>()`')，另一个图书馆的品牌（Durable的ids:
  `int<EntryId>()`），或者一个字面的联合，这是作者的承诺，而不是一个检查（`oneOf`检查）。 该模式是
  简单的一个：相同的JSON，相同的检查（边界，模式和默认值保持），相同的正常形式，所以一个合同，一个
  表，一个`json(...)`列或一个文档，与普通助手一样，并添加或更改一个品牌。
  没有版本。 `Static`通过参数、状态、方法、事件、列表、列、行和查询来承载类型
  条件，所以一个品牌的值属于另一个品牌是一个类型错误：一个关键对象采取每个关键列的
  自己的类型，并且`eq`，`ne`，`lt`，`lte`，`gt`，`gte`和`inArray`单独从列推断（值上的`NoInfer`）,
  因此，一个父品牌，另一个品牌或一个普通的字符串，其中一个品牌的列被比较被拒绝和一个子品牌
  passes;通过命名它（`inArray<ThingId>(r.machine, things)`）作为更宽的类型进行比较。 品牌的
  名称是一个类型级标记记录的键，因此brands stack:`WorkspaceId & Brand<string, "session">`是两者（a
  子品牌：它作为`WorkspaceId`传递，而不是相反）。 一个品牌是一个承诺，而不是一张支票：没有什么能告诉一个品牌
  价值在运行时分开，所以一个应用程序使每个品牌的价值在一个地方，一个演员，并读取其余的
  通过其模式键入。 品牌重载是每个助手的最后一个，所以`ReturnType<typeof str>`命名它：名称
  `StringSchema`、`IntegerSchema`或`NumberSchema`代替（每个都有一个可选的类型参数）。
- Chord将状态映射包装为每个对象和版本的派生和差异（第22节）；旧消费者不知道的成员
  没有出现。
---

## 28. 建筑：切片

ChordV2是建立在垂直切片；计划，特征图（分配给切片的文档的每个特征）
即构建它）和递延债务的结转在`slices.md`中。 切片规格（`slice-N.md`）保持为
如何指定每个切片的历史记录;本文档陈述了当前的规则。 第一个分层构建（内核步骤
1-6）在2026-10-22上被删除，仅在git历史记录中存活。 在pi中完成：`pi-telemetry`（传播，链接,
metrics,the store interface,the renderer)、`chord/context`(`Context.telemetry`)、pi-ai和Durable遥测,
`chord/telemetry-sqlite`（第29节），Chord的共享`Watch`/`NativeWatch`/`PendingOps`，Delta的`appendText`。

**每个切片的规则**（所有者，2026-10-22）：代码遵循根`AGENTS.md`部分"Chord v2代码样式";
每个源文件一个测试文件，每个机制一个`describe`，规范的测试列表逐案；成本保护通过
内存遥测适配器（第30节）；每个缓存和绑定的GC测试；一个或多个可运行的示例
(`packages/chord/test/examples/NN-topic.ts`);热路径切片添加light benchmark脚本
（`test/bench/`，手工），结果在`benchmarks.md`；`npm run check`和切片报告前的测试。
缓存是由其所有者键入的`WeakMap`s；没有模块级强缓存；没有热路径工作，没有要求的决定。 该
函数做计数的工作通过它的上下文来计算它；调用站点从不计算其他站点；简单的总计没有
网站标签。

**测试核心：**每个切片规范都包含一个明确的测试列表，每个机制有一个组和它的边缘案例,
单独和详尽地测试：激活和停放的依赖关系（依赖关系模型：未绑定的请求，没有计时器的等待，在每个
更改，重试传递，依赖项在活动时失败，循环，启动障碍的第一个结果），对正在运行的作业的撤销（R11），兼容性（R6），params
和每个调用者的参数（R7），迁移结果和迁移文档上的旧调用（R8，R15），流控制
（每个原点的窗口，折叠，中继转发和返回ack），化身围栏（R20），线束启动
障（R17）、原生重启模式（R16）、W1的发布列表（a抛出）、a链A→B→C
在B抛出的地方，两个所有者交替使用a派生，重入，一个手表在150帧后开始，停止
在一个正在运行的调用中，一个在它上面派生的退休，一个在一个常规调用中重新加载，GC计数保留
修订）。

---

## 29. 遥测技术

Chord通过`@earendil-works/pi-telemetry`报告跟踪、事件和指标；每个主机一个适配器
（默认为`createHost({ telemetry })`，NOOP）决定采样，缓冲，导出和过滤。

-**类型：**适配器是`TelemetryContext`（`startSpan`加上可选的只读`metrics`和`propagation`）
  能力）;只有主机持有它，以启动根。 `Context.telemetry`总是一个`TelemetrySpan`（NOOP跨度由
  默认值）;每个span都携带其适配器的`metrics`和`propagation`，因此具有上下文的代码可以记录度量
  并注入载流子。 `withTelemetry(span, context)`，`traceIn(options, fn, context)`（上下文最后;pi与S1一起改变）;`value()`和密钥保持不变。
  `Ctx`扩展了`Context`，所以`ctx.telemetry`是当前跨度；应用程序值（如主体）不受影响
  Durable的上下文。 `ctx.trace(name, attributes, fn)`创建子span，并给`fn`子`ctx`。
-**适配器信任类型输入：**没有验证格式错误的调用者值，也没有尝试/捕获记录；只有
  来自另一个进程的载体被检查（键存在，字符串），否则根。 来电者从不保护自己
  针对损坏的适配器。
-**跨链接：**`call`和`hold`携带呼叫者的载波作为有界头域（第22节）；提供者
  提取它并运行它下面的方法;继电器添加一个`chord.relay`跨度。

  ```
  chord.call Notes.add            [tab A]
  └─ chord.relay                  [server]
     └─ chord.method Notes.add    [session:S1] principal=guest
        · event chord.commit docs=2 ops=5
  ```

-**共享工作**（一个激活多个getter，一个worker启动，一个远程对象的持有由引用共享,
  §7）是它自己的根跨度链接到它的第一个触发器;每个等待跨度链接到它。 常规运行、作业运行、驱逐、退避重试和后台关闭是
  根跨度链接到其触发器，其中一个存在。
-**层：**跨越调用，方法，中继，保持，激活，打开，关闭，加载，撤销，解析，例程
  运行和作业运行；方法内部提交的事件、重试和停车；状态消息的度量，WebSocket
  字节，提交持续时间，飞行中呼叫，活动保持，开放链接，停车持续时间和背压等待。 Id是
  跨度的属性，而不是度量的属性。
-**没有测量或走遥测：**只有尺寸的代码已经有。 错误带有固定类别和
  截断为500个字符的消息；取消不是错误。
-**类型化遥测模式**随Chord随附，如pi-ai(`AI_TELEMETRY_SCHEMA`)和Durable
  (`DURABLE_TELEMETRY_SCHEMA`)have;只有上下文的调用站点使用通用的`addEvent`。
-**Storage和阅读：**`@earendil-works/chord/telemetry-sqlite` over `chord/sqlite`（Node和Cloudflare）：一个
  每个固定跨度的行（事件和链接内联），每个系列每10秒聚合的度量，一个1秒的批量刷新
  保留（7天），有界队列（丢弃和计数）。 共享读取接口`TelemetryStore`(Jaeger
  样式）：`findTraces`（名称，属性，错误，时间窗口，限制，光标）返回完整的跟踪，`getTrace`,
  `findMetrics`。 Span携带全局id和跟踪id；链接携带跟踪id和span id。 一个渲染器
  （`pi-telemetry/render`）打印链接，从不跟随它们。 Playground中的web跟踪查看器读取存储。
-**Durable**（完成）：提交和阶段跨度，在提交和任务上存储载体（`TaskOptions.trace`，创建
  链接），提交后的事件，报告事件；pi-ai从一个观察者发出`pi.ai.request`/`pi.ai.poll`
  `lazyStream`。 持久的Chord作业存储他们的开始载体。 一个worker的Harness获取它的主机的适配器
  (`HarnessOptions.telemetry`)和提交输入的方法传递其`ctx`(其`telemetry`和`chord.method`
  span），所以`pi.durable.submit`链接到它并启动它自己的跟踪，如所决定的。

**建成(切片9,`slice-9.md`;`src/telemetry.ts`):**

-**模式：**`CHORD_TELEMETRY_SCHEMA`（根导出，`defineTelemetrySchema`）声明每个跨度，事件和度量
  Chord记录及其属性；成本计数器（`chord.data.*`、`chord.link.*`、`chord.store.*`）,
  `chord.query.runs`，`chord.query.probes`，`chord.query.skips`，`chord.query.rows`（返回到Chord的行：输出,
  不是后端扫描的），`chord.cache.loaded`，`chord.cache.read_back`，`chord.cache.splices`,
  `chord.cache.bytes_moved`（缓存表，ERDL-1354），`chord.cycle.visits`，`chord.follow.attaches`,
  `chord.derive.*`,`chord.registry.*`,`chord.contract.adapts`)录录脢玫脰搂鲁脰
  通过它（`chordMetrics(metrics)`：每个适配器的度量对象和名称制作一次的类型化仪器，一个`WeakMap`;
  NOOP度量共享一个集合）。 Id（对象标签、运行id、地址键）仅为span属性。
-**Span：**`chord.call`（一个远程成员的消费者调用，直到它的回复），`chord.method`（一个运行
  方法：在一个链路上呼叫的载波下，呼叫者的跨度在同一个主机上；在`Attempt.call`中，所以本地和
  远程呼叫一样），`chord.relay`（中继保持直到它被保持在上游，中继呼叫直到它的答复是
  转发；成员是`hold`或`#<index>`：中继永远不知道名字），`chord.hold`（远程对象的持有
  直到它的第一个`bound`或失败：共享工作，主机适配器上的根，无论它的第一个getter的上下文,
  跟踪时链接到该getter的跨度；一个连接的getter在它打开的时候链接到它；它的载体只骑在引用的第一个持有上：在重新连接后重新持有
  是一个新的`chord.hold`根主机的适配器链接到第一个，和一个中继的重新保持上游后下降a
  新鲜的`chord.relay`根链接到它的第一个，所以一个页面保持打开几天永远不会增加一个跨度长的孩子
  结束），`chord.activate`,
  `chord.open`(激活下),`chord.close`(根),`chord.load`,`chord.reload`(A `chord.reload.fate`
  每个对象的事件），`chord.resolve`，`chord.revoke`（同步撤销后记录，其`count`）,
  `chord.routine`（每次调用一个根），`chord.job`（启动器下的`intent`，启动器下的`run`和`finish`
  载体），`chord.http`。 每个span Chord启动，`ctx.trace`也命名记录它的主机：`chord.host`，
  主机的地址键（`list|groceries`，`server`），`client`没有地址，像其他属性（a
  查看器通过它告诉主机，从不通过商店的跨度id）。 结果是属性；失败是具有固定类别的`status: "error"`(`call_failed`,
  `method_failed`,`relay_failed`,`hold_failed`,`activation_failed`,`open_failed`,`close_failed`,`load_failed`,
  `reload_failed`,`resolve_failed`,`routine_failed`,`job_failed`,`http_failed`为500以上的状态,
  `trace_failed`）和消息剪切在500个字符;一个取消（呼叫者的信号，`aborted`，一个打开它的尝试
  废弃）显式设置状态ok（适配器在回调抛出时标记span失败）。 字符串属性a
  对等选择（一个对象的标签及其params键，一个地址键，一个主体的种类，来自电线的名字）被切割
  在256个字符：商店保持他们几天。
-**招生**（第14片）：一个决定是被录取的事件`chord.admit { outcome }`（`allow`，`deny`）
  尝试的激活跨度，其持有的`chord.relay`（或`chord.hold`）跨度的路由。
-**激活：**在主机的适配器上每次尝试一个跨度，链接到对象的第一个触发器（
  创建它，或持有的载体），对它之前的尝试进行重试;它结束`live`，`failed`（瞬态故障
  退避一个`chord.retry`事件）或`ended`，或`parked`与一个`chord.park { cause }`事件，和一个停放的尝试自己的
  步骤恢复在一个新的跨度连接到停放的一个（跨度保持短）；一个失败或结束，同时仍然停放
  记录它在一个短的跨度链接到停放的一个。 一个getter绑定到一个对象，而它
  activates将其跨度链接到激活（共享工作）；路由的第一个保留指向其解析和返回的链接。
-**跨进程的父母是载体，而不是跨度：**一个固定的跨度开始没有记录的孩子，所以无论运行
  在工作结束后（作业的运行和完成，重新保持）通过与主机的
  适配器。 每个作业运行都保持其开始的载体（一个持久的存储它）：一个运行在一个新的尝试或
  过程停留在它的跟踪。
-**`ctx.trace`**给`fn`一个同类的孩子（作业运行保持`jobId`和`state`），并同步抛出
  `fn`拒绝是否有任何记录：记录改变什么`fn`看到，但它的跨度。
-**例程：**每个调用的跨度链接到提交的跨度，该跨度在监视帧的
  上下文命名一个（最新的折叠帧的；具有当前值的第一个调用没有），以及一个调用
  投掷携带其退避作为`chord.retry`事件。
-**成本（§30）：**一个span站点检查`untraced(parent)`（父级开始span作为NOOP上下文做：没有适配器可以
  录）然后
  不启动跨度，不构建属性对象，不注入载体；使用NOOP适配器，对链接的调用在
  片9(`benchmarks.md`)之前的码的噪声。 录音主机的呼叫花费其跨度（`OpenSpan`，一个跨度保持
  开，直到其工作的承诺解决）。
-**事件和度量：**`chord.commit { documents, ops, rows, duration }`在上下文事务的范围内
  在（方法，例程，作业阶段，HTTP请求）下运行，仅用于更改某些内容的提交;`rows`是
  表行的写入发生了变化，因为提交步骤已经对它们进行了计数（一个`put`，一个更新或删除它的行）
  语句改变了；没有为它测量任何东西）；主机范围
  指标转到主机的适配器（`host.metrics`），而不是上下文：`chord.link.bytes { direction }`（每个编码
  主机链接的消息），`chord.link.state_messages`，`chord.commit.duration`，`chord.calls.in_flight`,
  `chord.holds.active`,`chord.links.open`,`chord.links.closed { reason }`,`chord.park.duration`,`chord.backpressure.wait`,和事件'(决定
  "Events:fire-and-forget members";一个emit不需要上下文）：`chord.events.emitted`（发出的值）,
  `chord.events.sent`（发送条目，每次保持一个），`chord.events.dropped { reason: "window" | "too_large" | "mapping" }`
  （条目被删除；每个发射和版本一个映射）和`chord.events.encodes`（值编码），没有测量
  或者为他们走。 成本计数器仍然
  通过工作的上下文计数;具有适配器的主机在应用程序时提供其链接"和根范围"工作
  传递了一个没有跨度的上下文（`BACKGROUND_CONTEXT`，如工具包所做的那样），一个只记录
  适配器的指标（`countingOnly`），因此它们也会到达应用程序中的适配器。
-**组件：**`createHttp({ telemetry })`使每个路由请求成为`chord.http`根（方法，路由模式）,
  状态；从不路径），其作用域的`ctx`在其下；一个W3C `traceparent`（与它的`tracestate`）被提取（作为
  载波`{ traceparent, tracestate }`)只从一个请求中验证了一个贡献的中继，每个报头最多256个和
  512个字符的可打印ASCII（否则忽略）。 经过验证的中继为代理提供担保，而不是代理背后的浏览器:
  应用程序的代理必须从浏览器的请求（或设置自己的请求）或浏览器中删除`traceparent`和`tracestate`
  选择跟踪其请求加入。 `startServer({ telemetry })`将商店传递给它的主机和HTTP并提供服务
  摄取对象；工作人员和记录页面将它们的跨度发送给它（如下）。 SQLite商店订单跨越一个
  微秒作为他们的记录器开始他们（由开始时间，然后id长度和id）。
-**跨度时间（切片9后）：**一个跨度的开始是`telemetryNow()`（pi-遥测）：挂钟毫秒
  `performance.now()`的微秒分辨率锚定在挂钟上，当两部分更多时重新锚定
  超过10毫秒（一个时钟集，一个睡眠的单调时钟不算在内）；它的结束和它的事件的时间是单调的
  钟从那里开始。 内存适配器和SQLite存储共享它，`renderTrace`将长度打印到
  微秒。 SQLite存储保持整个微秒的跨度时间（`started_us`，`ended_us`）：存储版本2，以
  哪个记录器将版本1文件迁移到位（其行的毫秒乘以），因为几个进程
  共享一个文件，一个新的存储版本将把已经在那里的行串起来。
-**服务器是存储遥测的一个地方**（"Telemetry from browser pages"，"服务器是
  one place telemetry is storage","Who a span was for";`src/telemetry-ingest/`,导出为
  `@earendil-works/chord/telemetry-ingest`对于一个有自己主机的应用程序）：服务器的商店是唯一的
  其文件的编写者。 页面和工人记录与Chord的内存`TelemetryRecorder`（SQLite存储记录）
  它也是：一个载波格式，一个有界队列的固定跨度和度量聚合每10秒）和发送完成
  批量跨越他们已经拥有的服务器`PageTelemetry`和`WorkerTelemetry`的链接
  （`ingest(batch)`），当`startServer`有一个遥测商店（`TelemetryContext`与商店的
  `ingest`)。 Worker每秒发送一次（以及它关闭时的最后一个跨度和部分度量），按原样编写,
  加盖其主机（`chord.host`：它的地址键，从主其链接邮票知道）。 一页记录
  当`startPage({ telemetry: true })`和发送跨度只，每3秒和隐藏时，如果应用程序承认其
  主体（`telemetryIngestFacet({ admit(principal) })`，拒绝页面的保留失败`forbidden`：每页预算
  （一个页面，而不是一个主体，可能会打开许多;套件承认每个登录页面）;服务器将其视为
  不可信：批处理模式限制所有内容（100个跨距；名称128个字符；32个属性、键64、值256
  字符或数字或布尔值；16个事件；8个链接；错误消息500；id可打印ASCII；无控制
  任何地方的字符），span仅在其id，trace和parent位于页面自己的前缀下时才算数
  （`browser:<its host's incarnation>:`，所以它既不写入另一个发件人的跟踪，也不构成服务器跨度）,
  每页和每分钟1,200个跨度（超过它下降，计算在答案中），每个标记为`chord.host: browser`和
  标记其链接的主要属性（每个跨度调用的钩子），页面自己的`chord.*`属性
  丢弃，因此页面永远不会声明主机或主体。 商店写入摄取的跨距
  使用`INSERT OR IGNORE`：存储的跨度永远不会被替换。 摄取对象的调用从`chord.method`开始
  （`ServeOptions.untraced`）：每批次的跨度将是关于遥测的遥测。 一个页面自己的痕迹开始于
  `host.root(fn, ctx, { trace: { name, attributes } })`，主机适配器的根跨度（抛出`trace_failed`）。
  查看器将页面的跨距与服务器跨距夹在一起（页面的时钟可能关闭）。
-**Span是谁的：**`chord.method`和`chord.call`记录它们的主体属性：默认情况下
  `chord.principal`，它的主键（上限）；主机的`principalAttributes(principal)`钩子替换它们（无,
  密钥，更多：应用程序解析的用户名;`{}`没有记录任何内容）。 Chord为它记录的每个跨度调用它
  一个主体，从不当没有任何记录（NOOP适配器），所以它是同步和便宜的;Chord缓存没有任何
  它的结果，任何缓存都是钩子自己的;该套件将`startServer`和`startWorker`传递给它们的主机，并且
  服务器会用它为链接的主体标记页面的span元素。`Host`会暴露`principalAttributes`，
  用于套件和页面记录器的`incarnation`和`address`。
-**读取共享文件：**`openTelemetryStore(path)`(`@earendil-works/chord/telemetry-sqlite/node`)实现
  仅限`TelemetryStore`，在只读SQLite连接上（`openNodeSqliteDatabase(path, { mode: "read-only" })`:
  延迟事务，没有配置或检查点）：它从不写入，创建或迁移文件，并且
  拒绝一个没有商店或另一个版本的商店。

## 30. 成本模型

尽可能少的计算和内存，同时保持正确;Delta就是为此而构建的（它自己的原语是
几乎免费：共享子树上的`diffRevisions`0.018ms，`applyImmutable`每小变化0.004ms）。 测得的
每跳前/后：`apps/p2/docs/p3-reviews/v2-cost-model.md`。

| 跳 | 工作 |
| --- | --- |
| 承诺 | Delta的`prepare`（只复制和检查放置的值），通过指针交换采用；存储写入delta |
| 在事务中读取 | 草稿复盖，没有复制；不变=没有写 |
| 同一主机上的订阅者 | 相同的值和ops通过引用 |
| 衍生品 | 计算加`diffRevisions`;不变的部分保持相同的对象（`mapShared`，cookbook） |
| 发送 | 在窗口已满时，每个op一个路径键和一个映射查找（叶索引），每个等待成员每个释放的插槽一个编码 |
| 中继，每条消息 | 解码信封，交换原点（一个浅副本），编码信封;复制一次到传出缓冲区的部分，从不解析;每个`bound`/`state`一个FIFO条目;每个消息上游两个字节的原点 |
| 继电器，每次保持 | 地址的参数检查过一次（路线准入，`authorize`） |
| 接收 | 编译后的`MESSAGE`检查不受信任的链接；参数在提供程序（编译后的封闭模式）验证一次，params检查；每个`bound`/`state`消息一个`ack`；每个服务调用它的记录，这也是它的调用链节点和处理程序的上下文 |
| 心跳 | 每个接收到的消息写一个时间戳；每个主机一个计时器 |
| 申请 | `applyImmutable`，结构共享 |
| 新持有 | 编码一次的值（不可避免） |
| 一台主机的远程引用（§7） | 每个引用：一个键（它的类型、params和地址部分以及它的主体的JSON，每个主体对象缓存）和一个表查找，它自己的监视、订阅和调用，没有消息；每个共享的远程对象：一个持有、快照和编码器在提供者处，一个解码器和副本在这里（测量，`benchmarks.md`：一个连接引用13μs得到和释放，一个提交到10个引用1个编码和23b） |
| 发出 | 主机列表上的一个条目，没有增量编码器，挂起队列或差异；在刷新每个JSON编码的值（并压缩到阈值以上），每个表示发送一次（当前版本，每个映射版本），该部分重复用于每个持有和链接；每个`event`信封然后写入它，每个接收者（测量，`benchmarks.md`：13个传送到一个客户端，64个编码到10个，任何一种编码） |
| 中继，每个事件消息 | 与任何消息（仅限信封，部分从不解析）一样，每条消息一张票;从不有自己的ack |
| 没有事件的合约 | 每个绑定都没有：引用上没有事件记录，远程绑定上没有事件节点，保持上没有水龙头，共享空事件名称（根据事件之前的提交来衡量，`benchmarks.md`：相等的时间，每个绑定添加的字段有几十个字节） |
| 写一个表的提交没有活读 | 每个写入表一个地图查找 |
| 写入带有读取的表的提交（第14片） | 每次读取跳过测试：一组查找，然后最多一个键控探针（通过Chord，`benchmarks.md`约4μs）;每次读取一次运行不会跳过。 在读取中线性分配的列不能排除 |
| 提交列表的窗口如下（D61，D70） | 每个写入的行一个键控语句（`ReadPlan.paired`）;每个更改的行一个二进制搜索其位置，一个地图更新，一个解码（放入行）和一个op;每个列表一个其行数组及其值行的平 |
| 更改有序源(ERNDL-1317) | 一次在源处传递它的操作，每次运行一个新行的切片（当更改回落到整行时没有）；在它上面的每个列表，到达它的窗口的拼接，最多两个，一个在它的长度和第一个过去（每行放入，到它的末尾，一个在它的第一个过去），当一个完成时，它的行的一个平面副本；在它的窗口之外的更改，最多两个拼接访问，最多一行比较：没有一个用于无操作，一个用于单次运行或完全落后的更改窗口；任何其他操作：二进制搜索和新行的一个切片，然后是窗口的差异 |
| 写入缓存表的提交(ERNDL-1354) | 每个批量写入一个键选择，每个更改的键一个键回读；每个更改的行和索引：当它的路由不变时，它的条目被替换（有序的索引：二进制搜索，它的插槽写入），当它在有序的条目内移动时，它的位置之间的插槽被移动，否则未被整理和归档（拼接和在，O（条目）插槽）；计数；没有缓存列的`update`；提交写入没有缓存表阶段没有缓存刷新（每个写表一个映射查找；批量写入的键选择，暂存），在未缓存的表中选择任何内容） |
| `exists` | 每行测试一个索引探针 |
| a加入 | 自己的行自己的条件承认，每个键查找一个排序，当订单使用合作伙伴列（300：0.3ms的团队页面一次运行） |
| 一个计数 | 在每次运行中，匹配其条件的每行 |
| 被接纳的物体(第14片) | 它的入口的引用和派生；每个源的更改一个决定的读取（允许值的规范JSON）；每个更改的值再尝试一次；每个调用一个`AbortController`和一个它自己的映射条目，直到它的答案解决，它与调用者的链接然后释放（"一个提交答案的调用"）；每个保存的尝试在它的对象上调用一个条目，直到它们的答案解决 |
| 一个通过海豹篱笆的承诺 | 它的调用链的一个上下文查找;向上走在已经标记的第一个调用时停止（大多数提交在没有调用或在一个调用下运行） |
| 路线入场(第14片) | 每个（主密钥，地址）一个决定与持有；每个拒绝一个`release`，每个允许后一个`ping` |
| 记忆 | 每个主机每个文档一个权威值；副本和派生值共享结构；每个适应的成员、对象实例和版本一个缓存值（而版本的引用保存它）；事件：主机的列表直到刷新，每个链接和源票FIFO（每个`event`消息在飞行中一个条目），每个映射版本绑定时一个映射 |

**成本保护：**Chord报告全值遍历、深度副本、编码、模式验证和具体化为
普通的遥测指标，总是打开（没有测试模式；使用NOOP适配器，它们在这样的工作中花费一个空的调用
发生）。 测试使用内存适配器并每跳断言它们（例如，在500kb文档中附加一个注释
10个查看器：没有行走，没有副本，每个保持部分在其原始处进行一次编码，在中继处没有编码，没有验证）；`vitest bench`套件测量跳数。

---

## 31. 被拒绝

`replicatedState`及其源族作为公共API；一个单独的IndexedDB后端；通用JSON行和
存储维护的索引条目；每行最后写入压缩；记录原始SQL语句或SQLite变更集;
插件自己的数据库保存源数据；丢失驱动程序角色后回滚；批量JSON字段操作数
更新（直到需要）；一个懒惰生存期标志；一个`lifetime`选项；派生`previous`。 基于流失的切换；没有事务的版本围栏；状态更改的对象重新启动（一个例外，切片
14：一个被承认的对象在其被承认的值改变时重新启动，调用者的站立，按规则保持小）；Durable的Session作为
对象存储；易失性文档；每组行；通用调用或请求id；乐观事务；
临时交付错误；撤销`.value`上的代理；替换到位的资源（`replace`、`deps`、陈旧
句柄）；在运行时创建的注册表和通过可变间接解决的条目（改变的贡献）
与他们的贡献者，可读的贡献和读者在使用时查找当前值是好的，R25）;通用
带有`conflict`标志的注册表项;
`restart_required`;分离引用计数到存在;从正在运行的应用程序中获取的合同;仪式
(`native/`目录,`defineNative`,lints);弱化类型检查;"魔术"输入字段匹配删除;a
工厂试验；迁移干运行；主要字段模式和撤销的重新冲压；`storeKey`；在暂存期间的消费者合同检查；重新加载投票；`defaultProjectTrust: "always"`；加载器变体a和B；主机API上方的拓扑层；
用于字节和背压流的Chord（事件，第11节，是无背压、重放或
restart rules:no stream type either);callbacks as method arguments;`opaque` members;numeric middleware priorities;host addresses as data naming an
输入字段；应用程序代码中的主机名字符串；主机值（启动数据和平台绑定是核心对象）;
消费者端徘徊；注册表组合作为暂存检查；JSONL文档存储；文档的`tx.get`；在提交或读取时验证状态和文档（迁移结果验证一次，R8）；在同一主机调用上复制值；操作重写预测和
查看代数；按名称在重新加载期间保持本地；Chord在存储失败时结束进程；`optional`
参考标志；交叉中继复位协调；拒绝呼叫或保持的计数限制；中继每跳acing，中继复位
（`reset { hold }`，`reset { holds }`），继电器恢复和继电器id重新编号（由流量控制替换为
来源）；字节窗口、信用消息、快照准入和债务；来自消费者的`reset`；
中继呼叫；`state: false` on references(C8)；`inVariant`/`expectVariant`(C15)；每次呼叫截止日期；UI之间共享的引用
跨重新安装的组件（决定"重新加载的UI部件显示其加载状态"）：在同一时间持有的引用
共享他们的主机持有（决定"引用共享一个线持有"），但没有持有保持超过其最后一个版本，并且
没有借来的参考资料或租约。
