---
title: 服务和产卵：Chordv2中的HTTP和工作者
cover: 服务/和产卵
kicker: 解释者*Chordv2切片10·2026-10-31
subtitle: 请求如何到达插件的路由，它作为谁，以及每个会话的工作进程如何启动，停止和失败
stats:
  - 1 | 注册表插件将路由、包装、套接字和主机贡献给
  - 0 | 自动工人重新启动
  - 5 min | worker停止前空闲（默认）
  - 6 | 默认情况下的安全规则
note: |
  由`slice-10.md`的重新设计会议编写，决策条目"切片10点"，"仅来自
  中继"、"HTTP组件的安全基线"及其在`decisions.md`中的邻居，设计§3和§23，以及
  在其四个修复轮次（安全基线，`fetch`核心，错误边界）之后构建。
colophon: 服务和产卵*第一版·2026-10-31*Chordv2切片10
---

# 开始之前{.preface}

马里奥在他的笔记本电脑上运行一个小型聊天应用程序。 每个会话都是一个**会话**，每个会话都在自己的会话中运行
进程，一个**worker**，所以一个崩溃或吃掉内存的会话不会占用其他任何东西。 浏览器标签与
服务器；服务器与工人交谈。 插件添加功能：一个添加聊天面板，一个添加文件下载，一个
添加终端。 马里奥在应用程序运行时编辑插件，有时Agent会为他编辑插件。

三件事必须不假思索地为他工作。 一个插件增加了一个HTTP路由，它是安全的服务：没有其他
在他的浏览器中打开的网站可以读取他的数据或通过它充当他。 会话的worker恰好存在于
有人用它。 当一个worker崩溃时，没有任何东西会在循环中重新启动它：他看到它失败的原因并做出决定。

Slice10为此构建了两个组件：`chord/http`（服务器的HTTP和WebSocket条目）和
`chord/workers`（每个会话的工作进程）。 两者都是Chord内核之上的节点代码;内核本身
保持便携。

## 要知道的八件事

:::findings
1. **插件贡献路由，Chord为他们服务。**HTTP组件定义了一个注册表`Http`;插件
   贡献路由，包装（中间件），WebSocket处理程序和允许的主机，每次重新加载都会交换它们。
2. **路由返回描述。**JSON、HTML、字节、重定向或错误；组件用范围写入它,
   `HEAD`，下载头和背压为每个插件做一次。
3. **安全是内置的。**请求来自哪里，其他网站是否发送了它，以及每个请求的标题
   响应承载由组件在任何插件代码运行之前决定。 该应用程序只说某人是谁。
4. **Worker在首次使用其会话时启动**，并在空闲五分钟后停止。 服务器对其进行分叉；
   worker连接并加载其插件。
5. **Worker永远不会自己重新启动。**崩溃或启动失败导致会话失败并出现错误，直到
   人按下重试或推出新的代码。
6. **工人从不构建插件。**服务器构建每个插件一次;worker评估它发送的脚本。
7. **推出到达每个主机。**服务器首先重新加载，然后重新加载每个正在运行的worker，每个worker都报告其结果。
8. **除了引导程序之外的所有内容都可以通过插件进行更改。**路由、主机、启动数据、空闲时间：贡献或
   函数在每次使用时读取。
:::

## 贯穿始终使用的单词

一个**路由**是一个插件为方法和路径模式贡献的函数。 A**wrap**绕着路线运行。 A
**socket**是一个插件用自己的协议处理的WebSocket；**link**是Chord在`/chord`自己的WebSocket,
在哪些选项卡上保存对象。 ****是组件在任何插件代码之前检查的内容。 **来源**是
请求来自哪里（本地，允许的主机，中继）。 当浏览器发送请求时，请求是**foreign**
另一个网站。 一个**worker**是一个服务于一个**地址**（`Session({ id })`）的进程。 工人的**开始消息**
携带其启动数据及其插件的**脚本**。 A**rollout**将构建应用于服务器，然后应用于worker。

# 我们构建的应用程序{#app lede="A server, workers, two plugins: the files a reader needs to follow the rest."}

整个应用程序是它自己的四个文件加上它的插件。 服务器创建其主机、HTTP组件和
workers组件，然后加载其插件:

```ts
// server.ts
const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });
const plugins = createPlugins({
	roots: ["./plugins"],
	kinds: {
		server: { platform: "node", hostPackages: ["@earendil-works/chord", "@app/core"] },
		worker: { platform: "node", hostPackages: ["@earendil-works/chord", "@app/core"] },
	},
	onError,
}, ctx);
const http = createHttp(server, { listen: { host: "127.0.0.1", port: 8788 }, onError }, ctx);   // settings are arguments
const workers = await createWorkers(server, Session, {
	kind: "worker", entry: "./worker.ts", plugins, principal: (a) => ({ kind: "worker", session: a.params.id }),
	start: (address, ctx) => ({ id: address.params.id, dir: sessionDir(address) }),
	lock: (address) => `chat:${dataDir}:${address.key}`, authorize: mayReach, onError,
}, ctx);
await plugins.load(server, { kind: "server", core: [core, { name: "chord.http", facet: http.facet }], modules }, ctx);
// `core` contributes the app's authenticator: self.contribute(Authenticators, authenticate)
```

```ts
// worker.ts: one per session
await workerMain(async ({ address, start, parent, plugins, onClose }, ctx) => {
	const store = await openStore(sqliteBackend(await openNodeSqliteDatabase(join(start.dir, "session.sqlite"))), ctx);
	onClose((ctx) => store.close(ctx));
	const worker = createHost<P>({ address, principal: { kind: "worker", session: start.id }, store, onError });
	onClose((ctx) => worker.close(ctx));
	worker.connect(parent, { principal: { kind: "server" }, trusted: true }, ctx);
	await plugins.load(worker, { kind: "worker", core: [workerCore(start)] }, ctx);
	return { busy: { tasks: 0 } };
}, { hostPackages: modules, redact: (error) => ({ message: "worker failed" }), onError });
```

插件是一个带有`package.json`的目录，每个插件需要一个文件。 聊天插件将其消息保存在
worker（每个会话都有自己的），并在服务器上贡献一条路由以导出它们:

```ts
// plugins/chat/server.ts
export default defineFacet((host, self) => {
	self.contribute(Http, {
		routes: {
			"GET /s/:session/export": async (request, ctx) => {
				if (!(await mayView(ctx.principal, request.params.session, ctx))) return { kind: "error", status: 403 };
				const chat = await ctx.get(Chat, { session: request.params.session });   // reaches the session's worker
				return { kind: "json", value: await chat.export(ctx) };
			},
		},
	});
});
```

`ctx.get(Chat, { session })`是连接两半的一行：`Chat`的主机地址是会话的
worker，服务器对`Session`的路由找到（或启动）该worker，并且调用通过其链接。

# 一个请求，开始到结束{#request lede="What happens between a TCP connection and the route's response, in order."}

每个请求都采用相同的路径。 顺序很重要：在组件决定之前，插件编写的任何内容都不会运行
该请求可以运行在所有，并作为谁。

:::flow wide animate | One request through the HTTP component. Everything left of `authenticate` is the component's own; plugins start at the router.
row "Admission" accent
box prov "Provenance" "local, allowed host or relay; else 403"
box foreign "Foreign?" "another website's browser request"
box origin "Origin" "foreign Origin 403; unsafe methods need ours"
row "Who" blue
box auth "authenticate" "the app: cookies, devices"
box anon "anonymous" "foreign or no credential" muted
row "Plugins"
box router "Router" "pattern → route, as of now"
box wraps "Wraps" "observe, headers, transform"
box route "Route" "returns a description"
row "Answer" muted
box write "Write" "headers, ranges, chunks, backpressure"
arrow prov -> foreign
arrow foreign -> origin
arrow origin -> auth
arrow origin -> anon "foreign"
arrow auth -> router
arrow router -> wraps
arrow wraps -> route
arrow route -> write
:::

**出处**回答"从哪里来"。 只有当三件事成立时，请求才是本地的：套接字在环回中到达
地址，`Host`头名称与端口环回，并且不存在Agent头（`Forwarded`，`X-Forwarded-*`）。
其他任何东西都必须将应用程序命名为允许的主机（隧道的公共名称），然后将其视为远程https。 任何东西
else在单个插件行运行之前被拒绝。 安全审计发现，单独检查`Host`头让
任何到达端口的人都声称是本地的：套接字地址是远程客户端无法伪造的部分。

**外国**回答"是另一个网站让浏览器发送这个"。 浏览器在`Sec-Fetch-Site`中这么说。 一个外国人
请求永远不会到达`authenticate`：它运行匿名，无论它携带什么cookie。 这一条规则停止了一页
另一个网站从通过`<img>`或`<script src>`读取马里奥的数据，从通过隐藏驱动他的会话
形式或`fetch`，并从打开他的WebSocket。 唯一的例外是顶级导航（Mario单击链接
到他的邮件中的应用程序）到标记为`page: true`的路线。

**Origin**关闭剩下的内容：拒绝`Origin`标头命名另一个站点的请求，并更改状态
来自浏览器的请求必须命名应用程序自己的来源。 其他网站必须访问的webhook选择退出
（`crossSite: true`），然后总是运行匿名，检查自己的签名。

然后应用程序的`authenticate`说请求是谁。 **路由器**为该方法选择最具体的路由
和路径，从路由器，因为它是当请求开始。 *****绕着它跑，路由返回一个
组件写入的描述。

# 什么路由返回{#responses lede="Five kinds of response, and why routes never touch Node's response object."}

在p2中，每个插件都编写了Node的`ServerResponse`本身，因此每个插件都实现了范围，下载头和`HEAD`
用手，或者忘了。 在Chord中，路由返回数据:

```ts
type HttpResponse = { readonly headers?: Readonly<Record<string, string>> } & (
	| { kind: "json"; value: JsonValue; status?: number }
	| { kind: "html"; body: string; status?: number }
	| { kind: "bytes"; mime: string; size?: number; read(offset: number, length: number, ctx: Ctx): Promise<Uint8Array>;
	    download?: string; ranges?: boolean }
	| { kind: "redirect"; to: string; status?: 302 | 303 | 307 }
	| { kind: "error"; status: number; message?: string });
```

该组件将带有`size`的`bytes`响应转换为`Content-Length`，将范围请求转换为206（或416
不能满足），`HEAD`只进入头文件，`download`进入安全的`Content-Disposition`。 它的读数为64KiB
件和等待，每当客户端速度较慢，所以一个大文件永远不会堆积在内存中，它停止读取
时刻客户端断开连接。 如果没有`size`，它会发送体块，直到`read`返回一个空的部分：一个zip
建立在飞行，或出口从工人一个呼叫每件。

`fileResponse(path, options)`是对文件的`bytes`响应：它仅在第一个字节为
需要并在请求结束时关闭它，因此`HEAD`或断开连接不会留下打开的句柄。 请求机构
以相同的方式反向工作：`await request.json()`读取最多1MiB并解析它;`request.body(limit)`产生
流式传输到磁盘的上传块。 一个超过其极限的身体得到413;没有任何东西被读取，直到一条路线询问。

抛出的路由是一个没有消息的500：错误文本通常包含路径或令牌，因此它会转到服务器的
`onError`，永远不会给客户端。

# 谁在问{#who lede="The app's one security function, and everything the component does so the app does not have to."}

该应用程序编写一个关于身份的函数，并将其贡献给注册表`Authenticators`（插件可能会添加
更多，例如设备配对;第一个主体获胜）:

```ts
const authenticate: Authenticator = async (request, ctx) => {
	const device = readCookie(request, "device", secret);       // signature and expiry checked
	if (device) return { kind: "owner", access: "device", device };
	const guest = readCookie(request, "guest", secret);
	if (guest) return { kind: "guest", grant: guest };
	if (request.provenance.kind === "local") return { kind: "owner", access: "local" };
	return undefined;                                             // anonymous
};
self.contribute(Authenticators, authenticate);                    // in the app's core facet
```

它从不解析`Host`，从不检查`Origin`，也从不看到外部请求：组件已经完成了所有这些。
它可能读`request.provenance`(`local`，`remote`与主机，或者`relayed`通过验证的中继例如
半径）。 Cookie是用`cookie(name, value, { secret, request, maxAge })`写的，它设置了`HttpOnly`,
远程源上的`SameSite`、`Secure`，并在值过期时签名。

每个响应，包括组件自己的404和403，都带有相同的头：没有缓存，没有MIME嗅探，没有
推荐人，没有框架（`X-Frame-Options: DENY`和`frame-ancestors 'none'`，应用程序允许的框架除外），以及
内容安全策略与新的脚本nonce每响应(`request.nonce`)，因此注入的`<script>`不运行。

| 攻击 | 什么阻止它 |
| --- | --- |
| 网站将其域指向127.0.0.1（DNS重新绑定） | 来源：`Host`必须是环回或允许的 |
| 来自LAN或Agent的请求声称是本地的 | 出处：套接字自己的地址，没有Agent头 |
| 另一个站点通过`<img>`，`<script src>`，`fetch`读取私有数据 | 外国请求运行匿名 |
| 另一个网站发布表单或打开WebSocket作为Mario | 国外`Origin`拒绝了；反正匿名 |
| 另一个网站框架应用程序欺骗点击 | `frame-ancestors 'none'`, `X-Frame-Options: DENY` |
| 像`/files/..%2F..%2Fsecret`这样的路径 | 一个路径段中解码的`/`、`.`、`..`、`\`分别为400 |
| 精心设计的请求目标使服务器崩溃 | 目标由组件解析，失败为400 |

核心是一个Web `fetch`处理程序，因此具有自己的服务器（Hono，Express，plain Node with `nodeRequest`）的应用程序会挂载
它并得到相同的检查;没有套接字的地址，挂载的请求永远不会是本地的。

# 套接字和链接{#sockets lede="Chord's own WebSocket for tabs, a plugin's own WebSocket for its protocol, and what closes them."}

一个选项卡包含`/chord`之上的对象，一个**链接**：该组件对升级进行身份验证并调用`host.accept`，参数为
校长。 一个链接有Chord的心跳：沉默30秒，它关闭。

一个具有自己的协议的插件，例如终端，提供一个**套接字**:

```ts
self.contribute(Http, { sockets: { "/terminal": (socket, request, ctx) => terminals.attach(socket, ctx) } });
```

组件在admission和`authenticate`（no principal：在插件看到它之前被拒绝）和hands之后升级
插件是一个现成的WebSocket. 它在15秒的沉默后ping它，并在30秒后终止它，所以一个电话，
消失了几个小时不会让一个终端打开.

被移除的东西立即关闭。 当重新加载更改或删除分发套接字的插件时，套接字
被终止：旧代码不会继续服务它。 当一个允许的主机被删除时，每个链接和套接字都来了
通过它被终止。 "终止"是指立即，而不是一个有礼貌的关闭一个敌对的客户可以忽略。

# 工人的一生{#worker lede="Started by the first use, connected before it loads, stopped when nobody needs it."}

除了使用其会话之外，没有任何东西可以启动worker。 一个选项卡打开会话S1并持有`Chat { session: S1 }`:

:::sequence animate | The first hold of a session starts its worker. The link exists before the worker loads, so it serves while loading.
actor tab "tab"
actor server "server"
actor worker "worker S1" "forked" accent
tab -> server: hold Chat { session: S1 }
server -> server: route Session(S1): resolve
server => worker: fork, start message (start data, scripts)
worker -> worker: take the lock for S1
worker --> server: started (connected)
server -> worker: hold Chat (relayed for the tab)
worker -> worker: load plugins
worker --> server: bound (Chat's state)
server --> tab: bound
worker --> server: ready { idle: false }
:::

`started`在worker连接后立即出现;然后服务器在加载时与它对话。 60秒开始
定时器只复盖fork，lock和connect：具有长迁移的会话只要需要就会加载它的对象
`loading`同时。 `ready`在负载后出现，并让空闲停止开始。

**锁**确保一个活的工作线程提供一个地址，即使在一个老的工作线程仍然在服务器重新启动时也是如此
关闭它的商店：新的等待旧的放手。

**Idle**意味着没有任何东西使用worker：没有持有到达其链接，没有作业，没有挥之不去的对象，也没有
应用程序自己的忙计数（其正在运行的Agent任务）。 工人内部的本地电话不算数，他们是从工作中打来的。
在其他地方计算。 只有在空闲和繁忙之间切换时，工作人员才会报告。 空闲五分钟后，
server发送`shutdown`;worker以打开和退出的相反顺序关闭其主机并存储。

`workers.stop(address)`是存档按钮：它停止worker并保持它停止，而一个选项卡仍然持有
会话（选项卡看到"暂停"）。 随着最后一个持有人走了，下一次使用再次启动它。

# Worker失败时{#failure lede="No automatic restarts: why, and how a failure is shown and cleared."}

Worker崩溃：内存不足杀死，本机插件中的错误。 明显的设计重新启动它。 马里奥拒绝了这一点
on2026-10-30：崩溃通常是有原因的，相同数据上的相同代码再次崩溃，而Agent任务
这导致它被重新启动并再次遇到它。 计时器只会使循环变慢。

:::steps | A crash and its recovery
+++ The crash
Worker S1 exits unasked. The server records the session as failed with the error, and reports the full error and the
end of the worker's stderr to its own `onError`, for Mario's logs.
+++ Holders see it
Every tab holding S1's objects sees `failed { waiting }` with a fixed message ("worker exited (SIGSEGV)"), never the
raw error: it may hold paths or secrets, and guests see it too. A new tab opening S1 sees the same and forks nothing.
+++ Retry
Mario presses Retry (`workers.retry(Session({ id: "S1" }))`). The server starts the worker; the tabs' references bind
to it without reloading the page.
+++ Or a fix
Mario fixes the plugin and rolls out. The rollout clears the failures from before it and starts the failed sessions
that tabs still hold, once, with the new code. A session that fails again stays failed.
:::

Worker可能失败的每种方式都以相同的方式结束：崩溃，worker的`fatal`，抛出或超时的开始，以及
在进程生存期间链接丢失（阻塞事件循环后的心跳），服务器通过杀死
五秒后处理。

# 向工人发送插件{#ship lede="One build on the server, scripts sent to every worker, a result per host."}

构建一个插件需要esbuild每个方面几毫秒，但二十个插件的冷构建需要四分之一的时间。
第二。 在每个启动的worker中执行此操作会减慢每个会话的启动速度，并让worker看到不同的内容
密码。 所以服务器构建每个插件，一次，一个worker只评估。

Worker的启动消息携带完整的当前worker脚本集。 马里奥编辑插件并推出时,
推出按顺序运行其步骤:

```ts
const built = await plugins.build(plugins.state.value.dirty, ctx);
const result = await plugins.rollout([plugins.step("server", server), workers.step("workers")], built, ctx);
// result.steps[1].hosts: [{ host: "session|S1", report }, { host: "session|S2", stopped: true }, { host: "session|S3", error }]
```

Worker步骤将完整的新集并行发送给每个正在运行的worker;每个重新加载每个插件（一个损坏的
插件保持其旧的代码，如在服务器上），并回答其报告。 步中一名工人干净利落地停了下来
列出`stopped`并在下次启动时获取新集。 插件的"脏"标记仅在应用时清除
在每个步骤的每个主机上，因此在任何地方失败的插件都会被标记为下一次尝试。

# 在运行时更改它{#runtime lede="What plugins can change while the app runs, and what needs a restart."}

这个应用程序是为了修改自己，所以每个不需要启动这个过程的选项都可以被插件改变。
路由、包装、套接字、允许的主机和受信任的成帧器是对`Http`的贡献；改变的贡献是
可写，并且路由器在每个更改上重新计算:

```ts
const hosts = self.writable({ hosts: [] as string[] });
self.contribute(Http, hosts);
self.on(tunnel.publicHost, ({ value }) => hosts.set({ hosts: value ? [value] : [] }));
```

验证器、成帧器和额外的CSP源也是贡献；worker组件在每个组件调用函数
使用（worker的启动数据，其空闲时间）可以读取应用程序自己的注册表，插件有助于这些注册表。 需要重新启动的只是
bootstrap：端口、`/chord`路径、worker的入口文件及其节点标志。

# 下一步是什么{.epilogue lede="What the reviews found, and what comes after this slice."}

四个构建审查，三个安全审计和三轮重新检查形成了这一切片。 他们发现了一个错误的请求
崩溃服务器，`Host`-唯一的来源，由一个标签发明的起源（从slice4a开始的一个内核洞，现在在标签上被拒绝了
链接），通过工人错误到达客人的秘密，关闭和关闭竞赛，以及请求范围的泄漏；每个都是
用回归测试固定。 一个路由比普通节点处理程序（加热12个节点）花费大约20个节点，接受
它购买的东西：每个请求的范围，准入和基线标头。

接下来是应用程序工具包（`chord/app`），它将这些组件与Chord的约定连接起来，以便应用程序编写
`startApp`和`startWorker`，然后切片11：浏览器页面和终端UI作为主机。

# API简介{.appendix}

| 打电话 | 它的作用 |
| --- | --- |
| `createHttp(host, { listen?, links?, closeTimeout?, onError }, ctx)` | 组件：`facet`，`fetch`，`upgrade`，`close` |
| `Authenticators`贡献 | `(request, ctx) => P \| undefined`：请求是谁 |
| `nodeRequest(message, res)` | 作为Web `Request`的节点请求，带有侦听器的检查 |
| `http.facet` | 服务`Http`的方面;用插件加载它（在`core`中） |
| `Http`贡献 | `{ routes?, wraps?, sockets?, maxPayload?, hosts?, framers?, relays?, csp? }` |
| 路线 | `(request, ctx) => Promise<HttpResponse>`，或`{ handler, page?, crossSite? }` |
| `fileResponse(path, options)`, `cookie(name, value, options)` | 以字节为单位的文件；安全cookie |
| `createWorkers(host, Kind, { kind, entry, start, lock, principal, authorize, plugins, idleMs?, onError }, ctx)` | 每个地址一名工人 |
| `workers.state`, `stop`, `retry`, `close`, `step(name)` | 每个地址的状态；存档；重试；关闭；推出步骤 |
| `workerMain(fn, { hostPackages, redact, onError })` | 工作进程的一侧 |
| `RouteHandle.retry(address)`, `suspend(address)` | 内核的路由，因为`host.route`返回它 |
