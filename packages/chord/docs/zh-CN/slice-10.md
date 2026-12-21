# Slice10:HTTP和workers(spec)

状态：**建造**（2026-10-31；由寓言、作品、阿斯特拉和Sol建造评审，由寓言、作品和阿斯特拉进行安全审核，四个修复轮和重新检查；修复轮后的形状在§2、§3和设计§23）。 经业主批准(2026-10-30:"只需建造它";D1-D12,D10b,第1轮的R1-R6和第2轮的Q1-Q6在
决定"切片10点";规范审查圆1由寓言和Opus,`/tmp/s10-spec-review-{fable,opus}.md`,圆2
by Fable,Opus,Astra and Sol,`/tmp/s10-spec-review2-*.md`,folded in)。
Slice10构建应用程序套件的两个节点组件（决定"Slice7b的开放点"（6））：`chord/http`（
服务器的HTTP和WebSocket条目，插件通过注册表贡献的路由，响应作为描述）和
`chord/workers`（每个主机地址的工作进程，按需启动，空闲时停止，其插件从
的服务器）。 两者都住在`packages/chord/src/node/`（仅节点）;内核保持可移植。 网页主机和
图为切片11，遥测切片9。

在编写代码之前阅读全文：this spec;`decisions.md`;`design.md`（§3hosts，routes，`host.activity`，§17,
§18，§21"加载插件和重新加载循环"，§23完整）;`slices.md`;`slice-7c.md`和
`src/node/plugins/README.md`;the7b brief `slice-7b/book.md`(chapters"Assets and Files","HTTP","A Mini P2
从Chord");p2的`src/hosts/server.ts`，`src/runtime/server.ts`，`src/hosts/worker.ts`，`src/hosts/socket-limits.ts`,
`src/hosts/principals.ts`，`plugins/files/server.ts`，`plugins/terminals/server.ts`，`plugins/radius/server.ts`;Chord
v1的`src/manager.ts`（`processLock`，`forkDriver`，`createHostManager`，`childControl`;v1此后被删除）。

## 1. 什么p2有，什么移动到Chord

p2的服务器主机（`src/hosts/server.ts`，742行;`src/runtime/server.ts`，720）除了p2自己的策略之外:

| p2今天 | 移动到 |
| --- | --- |
| 一个节点`http`服务器在环回，请求停放直到`load`解决，升级捕获之前侦听 | `http` |
| `Routes`（`"METHOD /path"`，`/prefix/*`），处理程序编写节点的`ServerResponse`本身（范围，下载头，`HEAD`手工在`files`） | `http`:返回描述的路由 |
| `Upgrades`（用于终端和语音的路径的WebSocket），`/chord`（具有每套接字限制的`acceptWebSockets`） | `http` |
| `Authenticators`，`RequestResolvers`（cookie，设备，Radius中继），获取元数据，CSP和环回cookie | 该应用程序（p3的基本代码），通过`http`的`authenticate`和`headers`（D3） |
| 环回和允许的主机，`Origin`检查升级 | `http`（R4），允许插件贡献的主机 |
| `SessionHosts`：每个会话一个worker，`createHostManager`+`forkDriver`，每个会话一个内核锁，空闲停止报告计数，崩溃通知，粘性失败启动，准备超时 | `workers`（失败一直持续到重试或推出，R2） |
| 工人的搬迁和暂停，目录，`WorkerInitValues` | 该应用程序（建立在`workers`'`stop`和启动数据） |
| `hosts/worker.ts`：孩子的控制通道，锁定，启动数据，连接，加载，报告计数，关机 | `workers`'儿童侧 |
| 开发者在服务器和工作者之间重新加载，工作者插件列表 | `plugins`(7c)加上`workers`'推出步骤(§4) |

每个不是引导程序的选项都可以通过插件进行更改（决定"应用程序包可以通过插件进行延展性"）：
对`Http`或组件每次使用调用的函数的贡献，应用程序用自己的注册表备份;
在启动时，不会从贡献或选项中复制任何内容。 Bootstrap（通过重新启动更改）：侦听地址
和端口，链接路径，worker条目及其`execArgv`和`env`，host kind worker服务。

## 2. `chord/http`

正如在修复轮次之后构建的那样（决定"HTTP核心是一个获取处理程序"，"HTTP服务器是一个本机对象",
"设置是参数，扩展是注册表"、"HTTP组件的安全基线"、"仅允许的主机
通过贡献"，"每个响应的CSP nonce"，"三个小点"，"接受路由的开销"）;设计§23
陈述每个规则，`src/node/http/README.md` API。

```ts
const http = createHttp(server, {
	listen: { host: "127.0.0.1", port: 8788 },                        // settings: arguments, a restart to change
	links: { path: "/chord", options: (request, principal) => ({ limits: linkLimits(principal), maxPayload: 64 * MiB }) },
	closeTimeout: 30_000,
	onError: (error) => log(error),                                   // `HttpError`, below
}, ctx);
const app = defineFacet((_host, self) => {
	self.contribute(Authenticators, (request, ctx) => principalFromCookie(readCookie(request, "session", secret)));
	self.contribute(Http, { hosts: ["notes.example.com"], relays: [radiusRelay] });
});
await plugins.load(server, { kind: "server", core: [{ name: "chord.http", facet: http.facet }, { name: "@app/core", facet: app }], modules }, ctx);
…
await http.close(ctx);   // first: no new requests, sockets closed, running requests waited for up to `closeTimeout`
await workers.close(ctx);
await server.close(ctx);
```

-**核心**是`http.fetch(request, { localAddress?, localPort?, remoteAddress? })`，一个Web `Request`到一个Web
  `Response`;`http.upgrade`是节点的升级适配器;`nodeRequest(message, res)`将节点请求与
  应用程序的侦听器检查（`{ kind: "request", request, connection } | { kind: "refused", status }`，从不抛出）
  挂载在自己的节点服务器上。 Chord自己的监听器（带有`listen`）是`chord.http`的主机生存期对象
  其本机是节点服务器，在跳过Web `Request`的快速路径上，除非路由或身份验证器读取
  它。
-**注册表：**`Http`（`"chord.http"`，版本1：`routes`，`wraps`，`sockets`，`maxPayload`，`hosts`，`framers`,
  `relays`，`csp`;一个值或一个可写）和`Authenticators`（按贡献者顺序，第一个主体获胜）。
  发布之前的请求等待它（503过去`readyTimeout`）。
-**准入，外国请求，来源，默认标头，cookie，下载：**安全基线（设计§23）。
  在任何插件代码之前拒绝：没有允许主机的非环回套接字，没有允许主机的转发头
  已验证的中继、重复或丢失的`Host`、`Host`中的userinfo、绝对形式目标(403)、不可删除目标
  (400)、`TRACE`/`TRACK`/`CONNECT`(501;它们的一条路线在撰写时被拒绝)。
-**请求的范围，`HttpRequest`，模式，包装，响应，`fileResponse`，套接字，链接，撤销,
  `close`：**设计§23. 规范的早期文本（首先侦听的`httpServer`，`allowedHosts`，一个
  `authenticate`和一个`headers`选项，64KiB读取）被这些决定所取代。
-**错误**(`onError`,`HttpError`):`route_failed { pattern, plugin, error }`,`wrap_failed { name, plugin, error }`,
  `socket_failed { pattern, plugin, error }`，`response_failed { pattern, error }``hook_failed { hook, plugin?,
  error }` (`authenticate`, `relay`, `links.options`）。
- `ws`是可选的对等依赖项（D7），仅在此处导入。

## 3. `chord/workers`

```ts
// server.ts
const workers = createWorkers(server, Session, {
	kind: "worker",                                                                   // the facet kind it ships
	entry: "./worker.ts", execArgv: ["--import", resolver], env: { … },              // bootstrap
	authorize: (principal, address) => app.mayReach(principal, address),              // the route's `authorize` (synchronous)
	principal: (address) => ({ kind: "worker", session: address.params.id }),
	start: (address, ctx) => app.startData(address, ctx),                             // JSON, before each start
	lock: (address) => `app:${realpath(dataDir)}:worker:${address.key}`,              // one live worker per address
	idleMs: () => app.idleMs(),
	plugins,                                                                          // the plugins component
	onOutput: (address, stream, chunk) => logs.append(address.key, stream, chunk),
	onError: (error) => log(error),                                                   // `WorkersError`, below
}, ctx);
workers.state                              // JSON watchable (R5)
await workers.stop(Session({ id }), ctx);  // archive: suspended while held (Q3), then stopped
await workers.retry(Session({ id }), ctx); // the Retry button: a failed or suspended address resolves again
await workers.close(ctx);                  // no new starts, every child stopped
```

```ts
// worker.ts
await workerMain(async ({ address, start, parent, plugins, onClose }, ctx) => {
	const store = await openStore(sqliteBackend(await openNodeSqliteDatabase(join(start.dir, "session.sqlite"))), ctx);
	onClose((ctx) => store.close(ctx));                                               // closers run in reverse order
	const worker = createHost<P>({ address, principal: { kind: "worker", session: start.id }, store, onError });
	onClose((ctx) => worker.close(ctx));
	worker.connect(parent, { principal: { kind: "server" }, trusted: true }, ctx);   // `started` goes out now: connect
	                                                                                  // before anything slow (a store opens in ms)
	await plugins.load(worker, { kind: "worker", core: [{ name: "@app/core", facet: coreWorker(start) }] }, ctx);
	return { busy: harness.activeTasks };                                             // extra keep-alive counts
}, {
	hostPackages: { "@earendil-works/chord": chord, "@app/core": appCore },  // the child's own instances
	redact: (error) => ({ message: redactSecrets(String(error)), ...codeOf(error) }), // what crosses as `fatal`
	onError: (error) => log(error),
});
```

-**路由：**`createWorkers`调用`host.route(Kind, { authorize, resolve }, ctx)`本身并保留
  `RouteHandle`(`retry`，`suspend`:D10b，R1)。 `authorize`是同步的（内核的）：一个支持它的插件保持一个
  索引。
-**每个地址，事件和操作：**孩子的事件（其退出，其链接的关闭，`started`，`ready`，`fatal`）
  在他们发生的时候被观察到，并且在那个孩子身上立即记录下来（一个老孩子的晚期事件永远不会改变一个新的事件）
  一个）;操作（开始，停止）在每个地址的一个队列中运行：一个开始等待上一个孩子的退出，一个
  在开始期间停止等待它然后停止，并且在退出后面排队的开始在它之后检查地址的状态
  （同时记录的崩溃使其拒绝与失败）。 停止在`shutdown`之前记录他们的意图，所以
  退出他们造成的是没有崩溃。
-**A start**(`resolve(address)`):调用`start(address, ctx)`(abortable;a throw拒绝启动),检查
  组件未关闭，分叉`entry`（`serialization: "advanced"`，一个分离的进程组，stdout和stderr
  piped：stderr尾部保持，镜像到服务器的，当没有`onOutput`），使`ipcLink(child)`一次
  （所以孩子的`hello`和早期持有排队，永远不会丢失），并发送开始消息`{ address, start,
  scripts, lock }` (`scripts`：worker类型的完整当前集，消息发送时读取）。 孩子需要
  锁（当一个老工人仍然持有它时，它通过连接到锁的套接字等待，然后再试一次
  连接关闭：无轮询），并在应用程序的主机在`parent`上设置其侦听器时发送`started`（`parent`为
  IPC链接的薄包装器，所以`connect`是信号：应用程序在任何慢速之前连接）。 `resolve`然后
  返回`{ link, principal: principal(address), trusted: true }`，以及握手和worker的服务器流量
  其`load`期间运行。 启动计时器（60s）复盖叉，锁定和连接（Q4）：超过它的树是
  被杀死并且启动失败（由ERNDL-1296更改，决定"一个启动计时器复盖应用程序的启动钩子"：计时器
  在应用程序的`start`钩子之前开始，所以一个60s复盖钩子，叉子，锁和连接;一个钩子仍然在运行
  启动失败）。 `ready`（在应用程序的函数返回后，携带空闲状态及其负载报告）将`state`设置为
  `running`并让空闲停止开始;永不结束的`load`显示`starting`直到`stop`。
-**Worker永远不会自己重新启动**（R2）：崩溃（没有人要求退出），`fatal`或失败的启动
  （`start`抛出，启动定时器，一个锁没有及时采取）留下地址`failed`与它的错误
  （`worker_failed`报道过一次）。 一个链接在它的孩子活着的时候丢失了（一个被阻塞的事件循环后的心跳，一个
  协议错误，孩子关闭自己的链接）启动停止：恩典（5s），然后树被杀死。 之后
  `ready`退出没有失败(决定"从丢失的工作链路恢复",2026-11-03):`worker_link_lost`
  被报告并且被保留的路由再次解析，一个新的工人；地址最后一分钟内的一秒钟
  恢复失败（`worker lost its link`），`ready`之前的恢复也是如此。 （由ERNDL-1786更改，决定"a running
  worker's own close of its link is a lost link":一个正在运行的worker's exit0nobody asked is such a lost link,
  不是撞车。）失败地址的`resolve`立即拒绝该错误;它的持有者和新持有者看到`failed {
  waiting }` with it as cause (Q1) and stay on the address's path, nothing forks. `workers.retry(address)`
  （`RouteHandle.retry`）或滚动到达工人清除它（Q2，§4）。 空闲停止不是失败：下一次保持
  按需启动工人。
-**Keep-alive**(D9,R3,Q5):孩子的空闲状态是`host.activity`的所有`references`,`jobs`和`lingering`
  而应用程序的`busy`（一个JSON可监视的数字）为零，而不是`calls`（远程调用在保持状态下运行；本地调用
  来自其他地方计算的例程，工作和任务）。 `ready { idle }`携带第一个状态，然后`{ idle }`打开
  每次翻转;在孩子中应用的推出算作忙碌。 服务器从`idleMs()`（5分钟后停止工作线程空闲
  默认值;每秒检查一次），从未在`ready`之前。 停止（空闲，`stop`，`close`）：`shutdown`；子中止其
  `ctx`，以相反的顺序运行在`onClose`注册的关闭器并退出，在3秒后强制自己退出；
  服务器在5秒后杀死树.
-**`state`**（R5，决定"公共工人错误"）：每个地址键`{ status: "starting" | "running" |
  "stopping", pid, startedAt }` or `{ status: "failed", error: { message, code?, reason? }, at }`带有公共错误
  （一个固定的消息，或孩子的编辑`fatal`）;停止或从未启动时没有条目。 完整的错误和
  stderr尾只到`onError`(`worker_failed`);开始的每个应用程序挂钩(`start`,`principal`,`lock`,
  叉）在那个边界内。
-**`stop(address, ctx)`**（R1，Q3）：`RouteHandle.suspend(address)`，然后停止。 暂停持续，而
  地址有持有者（他们看到`failed { waiting }`，"暂停"）;最后一个持有者它去了，后来持有
  按需启动工人;`retry(address)`立即抬起。 是否可以打开存档的会话是
  应用程序的（`authorize`，它的意见）。
-**`close(ctx)`：**首先取消活动和排队启动（一个`start(address)`等待应用程序的障碍是
  aborted;之后没有分叉），然后停止每个孩子（grace，然后kill），清除计时器;新开始拒绝
  `released/closed`;主叫方的取消只结束自己的等待。 `createWorkers`的`ctx`中止(主机
  关闭中止路由的上下文）也关闭它，从那时起，每个出口都是一个停止，永远不会崩溃（不
  关时的`worker_failed`)。
-**孩子**（`workerMain(fn, { hostPackages, redact, onError })`）：读取开始消息，取锁，使
  `ipcLink(process)`及其包装器`parent`，使用`hostPackages`（孩子自己的模块）创建插件运行时
  实例；函数不能跨IPC），调用`fn({ address, start, parent, plugins, onClose }, ctx)`。 `shutdown`,
  父母的断开连接，`SIGTERM`和`SIGINT`都中止`ctx`并运行到目前为止注册的关闭器，同时
  `fn`仍然运行（它的启动通过`ctx`取消）。 一个未捕获的错误，或`fn`抛出，发送`fatal`与
  `redact(error)`（从不原始消息）并退出;在`started`之后，这是一个像任何其他崩溃。
-**控制消息**（链接的`Uint8Array`框架旁边的JSON；IPC链接跳过它们）：父到子`start`,
  `shutdown`,`reload { scripts }`;子到父`started`,`ready { idle }`,`idle { idle }`,`fatal { error }`,
  `reloaded { report } | { error }`。 一个`reload`每次为每个子级未完成：调用者中止的重新加载
  保持孩子的插槽，直到它的`reloaded`或孩子的出口，下一个等待它。 错误交叉为`{
  message, code?, reason? }`.
-**错误**（`onError`，`WorkersError`，其中包括`BatchError`用于抛出的`state`监视侦听器）：`worker_failed { address, error, stderrTail? }`（私有）,
  `authorize_failed { address, error }`(a投掷`authorize`:持有被拒绝`forbidden`),`worker_exited {
  address, code, signal }`（仅用于没有人要求的退出：不是在停止或启动后组件失败）,
  `worker_link_lost { address, error }`（一个正在运行的工人丢失的链接从恢复）。

### 工人插件(D11)

工人从不建造。 插件组件（7c）得到`scripts(kind, ctx)`：一种完整的当前集（每个
发现了插件的方面，建立在第一次使用，然后更新的每一个推出，船舶那种），每个与它的
插件记录（`name`，`dir`，`chord.external`）。 组件的每主机加载（其加载的映射，`#prepare`，`adopt`,
每个主机的队列）移动到没有esbuild或观察程序的文件中，`createPluginRuntime()`
与`load(host, { kind, core, scripts, modules }, ctx)`（`modules`：主机包的这个进程的模块对象）和`reload(host, scripts, ctx)`（一个完整的集合：删除=加载−
运;相同的消化不变);`createPlugins`使用它，孩子的`plugins`是一个`WorkerPlugins`超过一个
（`load(host, { kind, core })`加载开始消息的脚本；`reload`消息等待，直到`fn`返回）；`import`
`chord/plugins/runtime`没有加载esbuild。 每种类型在`createPlugins({ kinds: { <kind>: {
platform, hostPackages } } })`(decision"Slice11's points",Types)。

## 4. 跨服务器和工作程序的部署

```ts
const built = await plugins.build(plugins.state.value.dirty, ctx);
const result = await plugins.rollout([plugins.step("server", server), workers.step("workers")], built, ctx);
// result.steps: [{ name: "server", hosts: [{ host: "server", report }] },
//                { name: "workers", hosts: [{ host: "session|S1", report }, { host: "session|S2", stopped: true },
//                                           { host: "session|S3", error }] }]
```

`RolloutStep.reload(built, ctx)`返回`{ hosts: readonly ({ host; report } | { host; stopped: true } | { host; error
})[] }` (D12; 7c's in-process step returns a list of one, its `host` the name given to `step`). `workers.step(name)`:

1. 替换worker的当前集（`plugins.scripts(kind)`从`built`更新）;
2. 清除在此推出之前记录的失败，并为具有持有者的地址调用`RouteHandle.retry`
   （Q2）：它们从新的集合开始并被列出；一个未固定的集合从它的下一个持有开始（由ERDL-1293改变）:
   `RouteHandle.recover`，它永远不会结束一个暂停，所以一个失败后停止的地址保持停止；改变
   由ERNDL-1296：这样的开始加载这个推出的集合，它的入口报告）;
3. 将完整的集合发送给每个正在运行或正在启动的工作程序，其开始消息或上次重新加载带有较旧的消息
   （子队列在其`ready`之前到达的重新加载，直到其加载完成）;worker并行重新加载
   （由ERNDL-1296改变：决定在每个工人的回合从它说它运行，在它的`ready`从它的开始之前
   消息的构建，从不等待`ready`；每个地址的推出都按照到达的顺序轮流，一个开始
   另一个推出恢复和一个孩子没有记录它的开始集决定，一旦他们开始）。

工人的进入取决于其`reloaded`或其退出或链路丢失，以先到者为准。 一名工人干净利落地停了下来
在步骤（空闲，`stop`）列出`stopped`和dirties nothing（它的下一个开始获取当前集）;一个
崩溃或未能应用列出了它的错误，并没有停止推出，每个插件的同类在
构建被认为是失败的(保持肮脏);在这个推出过程中失败的工人保持失败. 插件的脏标记
只有当它应用在每个步骤的每个主机上时，才会清除，并且在推出中构建的一种没有步骤发送的保持其
插件脏。

## 5. 不在第10片

网页主机、浏览器对脚本的评估和服务（切片11）；TUI（切片11）；重定位和
工人的暂停（应用程序的：`start(address)`是应用程序等待自己的障碍的地方）；请求解析器和
作为注册中心的身份验证器（应用程序）；作为Chord帮助器的分块传输（所有者模式，设计§23）；
通道分量（D6）;请求的遥测跨度（切片9）。

## 6. 内核更改

- `host.route(Kind, options, ctx)`返回一个`RouteHandle { retry(address), suspend(address) }`(D10b,R1,Q3)。
- 路由没有退避计时器(R2)：被拒绝的`resolve`，或者在其握手完成前关闭的链路失败
  路由的持有者`failed { waiting }`及其错误（它们停留在地址的路径Q1上）并没有解决任何问题
  更多；路由仅在`retry`上或在完成握手的链接后再次解析一次
  当持有存在时被丢弃；一个暂停的地址在拥有持有者时没有解决任何问题，并用
  最后一个（因为ERNDL-1293也：一个`resolve`完成，而它仍然暂停服务没有人，它的链接
  拒绝，`refused()`然后关闭，其拒绝没有失败;`RouteHandle.recover`是`retry`除了a
  挂起的地址保持原样）。
- `host.root(fn, ctx, { principal: undefined })`运行匿名（`ctx.principal`未定义）;只有一个省略
  `principal`采用主机的（`RootOptions`的公共API更改：`"principal" in options`）。
- 仅来自中继（决定，2026-10-31，安全审计）：`origin`仅在父链路和路由链路上读取;
  在子链接上，这是一个协议错误;每个来源记录一旦在飞行中没有保留，呼叫或消息就会消失。
- 匿名`host.root`作用域在其主机（`forbidden`）上没有提供远程对象。
- 设计§3：等待worker的`load`的`resolve`上的段落更新（完成），并且"Chord从不关闭a
  路由链路本身除了在`host.close`"变成"除了在`host.close`，心跳和协议错误"。

## 7. 测试，例子，成本

- 每个源文件一个测试文件。 HTTP：在发布之前侦听（请求等待，然后被服务；503过去
  `readyTimeout`);路由器解析一次;`Host`(loopback form,allowed from the option and from a writable
  （在运行时更改）和`Origin`检查;匿名请求（`ctx.principal`在具有
  a principal);每个请求和升级的身份验证;抛出钩子;模式，解码，优先级，`HEAD`，404;
  报告的冲突；包装（阶段、顺序、范围、丢失的路由、抛出包装）；每种响应类型（范围）
  206/416,多范围,`HEAD`,下载名称,分块没有`size`,短`read`,断开停止`read`,
  header merging);`json`/`body`限制及其状态，未读主体;抛出路由;链接端点
  （`host.accept`，每个套接字的选项，拒绝的套接字，输出帽）；插件套接字（一个超大的框架只关闭
  该套接字；重新加载删除贡献关闭其套接字1012）；删除允许的主机关闭其套接字。
  连接；当请求在旧路由器上运行时重新加载交换路由；`fileResponse`关闭其句柄
  每个路径;`close`（拒绝，等待，然后密封）。 工人：第一次保持的开始；在叉子上建立的链接
  （比心跳的30s绑定更长的负载）；`connect`上的`started`；启动计时器只复盖启动（a）
  慢`load`不被杀死）;锁（一个老工人的锁等待没有轮询）;`start`投掷;崩溃,
  一个`fatal`，一个链接丢失了一个活的孩子（在恩典之后被杀死），一个失败的开始每个停留失败（没有分叉）
  a new hold;holders `failed { waiting }`;changed since:a running worker's lost link,also its own close and an
  退出0，从每分钟恢复一次，决定"从丢失的工人链接恢复"和"正在运行的工人的
  自己关闭它的链接是一个丢失的链接），`retry`和一个推出清除它们并重新绑定持有者；空闲停止,
  一个worker从一开始就空闲，一个保持它的保持；`busy`；1000个连续的本地调用，没有发送消息;
  带支架的`stop`（挂起，然后与最后一个支架一起忘记）;在启动期间停止并在停止期间启动;a
  当解析排队时崩溃；`close`（取消在`start(address)`中的开始等待，没有`worker_failed`在
  关闭）；推出步骤（完整的集合，一个工人在其间启动，一个干净的停止列出`stopped`，一个崩溃期间
  它，一个中止重新加载的迟到回复，一种没有步骤（保持肮脏）;孩子在启动期间的关机,
  断开连接并发出信号；`redact`（原始消息中的秘密既没有到达`fatal`也没有到达`state`）。 内核:
  `RouteHandle.retry`和`suspend`；在握手前关闭链路（没有重新解析循环）；没有
  保持，重试或一个健康链接的一个下降；`host.root`与明确的`undefined`主体。
- GC：请求（它们的作用域，主体，文件句柄）和停止工人的状态收集;没有监听器留在一个封闭的
  套接字;1,000个地址启动和停止不留下`state`条目，没有每个地址队列记录和没有
  暂停。
- 示例（每个文件夹，如7c）：`40-http`（路由，包装，带范围的下载，套接字，允许的主机
  在运行时添加），`41-workers`（一个服务器路由一个会话类型到分叉的工人，空闲停止，崩溃停留失败
  直到重试，一个到达工人并重新启动一个持有失败的推出）。
- 基准：每个请求对普通节点处理程序的路由开销（bar：在保持活动轮次的10%以内）
  trip;Opus测量了2.5µs（54µs）;`bytes`吞吐量针对`pipeline`的100MiB文件;工人的冷启动
  （fork到`started`和`ready`）与附带的脚本;服务器上每个空闲worker的内存。
