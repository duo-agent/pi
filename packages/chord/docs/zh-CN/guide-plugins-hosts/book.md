---
title: 主机和插件：Chordv2教程
cover: 主机/和插件
kicker: 指南*Chordv2·2026-11-02
subtitle: 一步一步地构建一个小笔记应用程序，从一个主机到服务器上和工作程序上的插件，在运行时进行编辑
stats:
  - 3 | 应用程序中的主机类型：服务器、worker、客户端
  - 1 | 插件中每个主机类型的文件
  - 0 | 重新启动以应用插件编辑
  - 1 | 规则：插件只通过对象类型和注册表来说话
note: |
  在Chordv2上构建应用程序的人的教程，由`design.md`，`slice-7c.md`的重新设计会话编写,
  `slice-10.md`、`slice-12.md`、`slice-13.md`、决策日志和`packages/chord/src`中的代码。 空气污染指数名称
  是现在的。 早期的章节通过手工连接主机来显示部件；最后一章显示了应用程序包
  （`chord/app`），它为应用程序做布线。
colophon: 主机和插件*第四版·2026-11-04*Chordv2切片1-13，消息和语言，遥测
---

# 开始之前{.preface}

你想建立一个notes应用程序。 您在浏览器选项卡中键入注释，每个其他选项卡都会立即看到它。 每个项目
在自己的过程中得到自己的笔记，所以一个行为不端的项目不能把其他人拿下来。 还有你，或者是Agent人
您可以在应用程序运行时使用，添加功能：搜索，导出按钮，字数统计，而无需重新启动
任何东西。

Chord给你三件事。 **主机**：应用程序的进程（服务器，每个项目的工作人员，
浏览器选项卡），相互连接。 **对象**：你的应用程序的状态和方法，生活在一个主机和
从任何其他使用。 **插件**：为每种主机声明对象的代码目录，加载和
在应用程序运行时重新加载。

本书按照该顺序构建应用程序。 每章添加一个概念并显示完整的代码。

## 要知道的七件事

:::findings
1. **主持人是一名参与者。**服务器、每个工作人员、每个浏览器选项卡和每个终端UI都是一个主机；主机
   通过链接连接。 选项卡和终端Ui是客户端：没有地址，它们连接到服务器并询问。
2. **一个对象有一个类型，一个类型就是一个契约。**契约命名对象的状态和方法；任何主机都可以
   通过类型和参数请求一个对象，Chord找到它所在的位置。
3. **一个facet声明，一个对象行为。**一个方面是一个插件的代码为一个主机类型：它说哪个对象类型这样
   主持人服务。 对象保持状态并完成工作。
4. **插件是一个目录**（或单个文件）。 一个带有插件名称的`package.json`，每个主机类型一个文件:
   `server.ts`，`worker.ts`，`web.tsx`。 它仅通过应用程序的版本化API（`@app/api/v1`）导入其主机。
5. **服务器构建，每个主机评估。**插件组件将每个方面构建成一个小脚本；
   服务器，工作人员和选项卡加载他们的类型的脚本。
6. **插件通过类型和注册表满足。**一个插件通过其契约使用另一个插件的对象，或者
   贡献给另一个定义的注册表。 没有其他插件之间的交叉。
7. **编辑是一个推出。**更改文件，构建，推出：服务器，然后每个工作人员，重新启动插件的
   对象（运行工作在旧代码上完成）;一个损坏的编辑保持旧代码运行并报告原因。
:::

:::flow wide animate | How it all fits: plugins on disk are built once on the server; each host evaluates the facets of its kind; tabs and the TUI are clients that reach workers' objects through the server.
row "On disk" muted
box disk "plugins/notes/" "`server.ts`, `worker.ts`, `web.tsx`, `tui.ts`, `contract.ts`" muted
box core "src/ (base code)" "`@app/api/v1`: Chord's surface, host kinds, principals" muted
row "Server process" accent
box comp "plugins component" "discover, build every facet, watch, roll out" accent
box server "server host" "server facets; routes Project → workers"
row "Clients and workers"
box tab "client: tab or TUI" "web or tui facets, local UI objects; holds `Notes { p1 }`" blue
box w1 "worker p1" "worker facets; serves `Notes { p1 }`"
arrow disk -> comp "read, build"
arrow core -> comp "host packages"
arrow comp -> server "server scripts"
arrow comp -> tab "web or tui scripts"
arrow tab -> server "hold Notes { p1 }"
arrow server -> w1 "start (worker scripts), relay"
note "Each host loads only its own kind's facets. Plugins meet only through object types and registries."
:::

## 贯穿始终的单词

A**主机**是应用程序的一个参与者，用`createHost`制作。 A**host kind**(`Server`,`Session`)描述
可寻址主机；一个**地址**（`Session({ id: "p1" })`）命名一个。 一个**对象类型**是一个合同：`local`（使用
仅在其自己的主机上）或`remote`（从任何主机使用）。 一个**对象**是一个类型的实例，每个参数。 A
**facet**是一种主机类型的插件声明。 A**plugin**是一个带有`package.json`的目录。 A
**引用**是当你要求一个对象（`host.get`，`self.get`，`ctx.get`）时得到的。 A**文档**是数据一个对象
存储，在**transactions**中更改;a**table**在主机的**store**中保存许多带有查询的记录，而a**live query**保持其某些行是最新的;a**derive**是从其他行计算的值;a**native**是外部
资源对象打开和关闭。 A**注册表**是一个
扩展点：一个插件定义它，其他插件贡献。 A**rollout**按顺序将构建应用于主机。

# 一台主机{#host lede="The smallest app: one process, one object type, one call."}

开始没有插件。 一个主机，一个保存笔记的对象:

```ts
import { createHost, defineFacet, defineDocument, local, method, obj, arr, str } from "@earendil-works/chord";

const NoteList = obj({ items: arr(str()) });          // one schema, used by the contract and the document

// the contract: what a Notes object offers
const Notes = local("notes.store", {
	version: 1,
	params: {},                                        // one object per host: no params
	members: {
		list: NoteList,                               // state anyone can read and watch
		add: method(obj({ text: str() })),            // a method: arguments checked by Chord
	},
});

// the document the object stores (its own version: storage can change without changing the contract)
const NotesDoc = defineDocument("notes", { schema: NoteList, version: 1, initial: () => ({ items: [] }) });

// the facet: which types this host serves, and how to make each object
const facet = defineFacet((host) => {
	host.serve(Notes, (_params, self) => {
		const doc = self.document(NotesDoc);
		return {
			list: doc,
			add: async ({ text }, ctx) => self.tx(async (tx) => { (await tx.draft(doc)).items.push(text); }, ctx),
		};
	});
});

const server = createHost({ onError: console.error });
await server.load([{ name: "@app/notes", facet }], ctx);
const notes = await server.get(Notes, {}, ctx);        // a reference: live, with its state
await notes.add({ text: "buy milk" }, ctx);
console.log(notes.list.value);                          // { items: ["buy milk"] }
```

发生了四件事。 **合同**`Notes`表示对象提供的内容;**文档**表示它存储的内容。
在这里，它们具有相同的形状，因此一个模式服务于两者;它们是分开的，因为它们单独改变（an
对象可以提供计算值或缩短的视图，而不是它存储的内容，存储可以改变它的形状
没有用户注意到）。
**方面**说这个主机服务
`Notes`，有一个**factory**声明对象的部分：一个文档，以及一个在事务中写入它的方法。
`load`发布facet。 `get`返回一个**引用**一旦对象是活的;它的成员是合同的。

工厂只声明：它是同步的，什么也不打开。 Chord激活对象（加载其文档，打开
它要求打开的内容），然后服务呼叫。 这就是为什么同一个工厂可以在代码更改时再次运行。

**`load`是第一位的。**一次未调用`load`的主机上的`get`、`hold`或`registry`抛出`not_ready`
（"先调用`host.load`"）：它将等待没有发布的类型。 没有加载调用的客户端
`load([])`。 否则看起来像缓慢的错误会通过`onError`报告：请求
等待一个没有人服务的类型或注册表（`unbound_long`，5秒后；它一直等到它的`readyTimeout`）,
一个有贡献但没有提供程序的注册表（`registry_undeclared`，当`load`发布时），以及一个插件名称
没有npm名称使`load`抛出。

# 对象的部分{#parts lede="Documents, tables, transactions, computed values, watching, and outside resources: the vocabulary of every factory."}

工厂从少数几个部分构建一个对象，每个部分都在`self`上进行一次调用。 Notes对象增长到
显示所有的人。

**文档**保存对象的数据：`self.document(NotesDoc)`给出一个句柄，其`.value`是当前数据。 数据资料
仅在**事务**中更改：`self.tx(fn, ctx)`以`tx`运行`fn`，`await tx.draft(handle)`给出了一个
文档数据的可变副本;当`fn`返回时，您对其进行的任何更改都将立即提交，或者根本不提交
如果它抛出。

```ts
add: async ({ text }, ctx) => self.tx(async (tx) => {
	const draft = await tx.draft(doc);          // the document's data, writable inside this transaction only
	draft.items.push(text);                      // recorded as a change, committed when the function returns
}, ctx),
```

文档存在于内存中，除非它们被**持久化**：`defineDocument(..., { persist: true, checkpointWhen })`保持
一个在主机的**存储**（应用程序打开并提供给`createHost({ store })`的SQLite文件），在
物激活。 对于许多有查询的记录，一个对象声明一个**表**:

```ts
const NoteRows = defineTable("notes", {
	version: 1,
	columns: { id: str(), text: str(), at: int() },
	key: ["id"],
	indexes: { by_time: ["at"] },
});

host.serve(NoteStore, (_params, self) => {               // a local type with empty params: it may persist
	const rows = self.table(NoteRows);                    // created (or migrated) when the object activates
	const recent = query(NoteRows).orderBy((n) => n.at, "desc");
	return {
		add: async ({ text }, ctx) => self.tx(async (tx) => tx.put(rows, { id: uuid(), text, at: Date.now() }), ctx),
		page: async ({ after }, ctx) => rows.page(recent, 50, ctx, { after }),   // 50 at a time, with a cursor
	};
});
```

持久化数据只存在于具有空参数（每个主机和类型一个）的`local`对象中，因此其地址永远不会依赖
关于谁询问或使用哪个params;具有params的对象（每个项目的视图）从这样的商店读取。 写到
通过与文档相同的事务：注释行和文档可以在一次提交中更改。

桌子没有自己的watch。 若要实时显示行（选项卡中的最新注释），该对象声明**实时查询**
在自己的桌子上，有一个限制:

```ts
const newest = self.query(rows, recent, 50);             // the 50 newest rows, a value like a document's
return { newest, add, page };                            // a member: tabs watch it and get only the changes
```

Chord在对象生效之前运行查询，并在写入`rows`的对象的每个提交中再次运行查询，
发送改变了什么。 只有对象自己的表：它是它们唯一的编写器，所以它的提交正是行的时候
可以改变，并且写入没有这样的表的提交不会花费任何费用。 每次写入提交都会再次运行查询，在
大多数限制的行：对人们编辑的数据来说是正确的，对一个每秒写几百次的表来说是错误的（可能有
龙;保持什么选项卡显示在文档中的对象写入与每个变化，而不是）。 限是必需的。

派生**是从其他值计算的值，每当它们发生变化时都会重新计算。 这是一个对象提供的方式
它不存储的东西:

```ts
const count = self.derive([doc], ([notes]) => notes.items.length);   // 0, 1, 2, … as notes are added
return { list: doc, count, add };                                      // `count` can be a member like `list`
```

**观察**是任何人如何跟随一个值的变化：一个文档句柄，一个派生，一个引用的成员。 `watch`
给出当前值，然后每次更改一次调用:

```ts
const watch = await notes.count.watch(ctx);
watch.start(async (call) => {
	if (call.kind === "value") console.log("notes:", call.value);   // "failed" calls say a value cannot be computed now
});
```

一个**例程**是代表它自己观察的对象：`self.on(source, fn)`用每个新值运行`fn`，如
只要对象活着（一个调和者："每当笔记改变时，重建导出文件"）。

一个**本机**是Chord之外的东西，对象打开并且必须关闭：一个文件观察器，一个数据库连接，一个
子过程。 `self.open(open, close)`在对象激活时打开它，并在对象结束时关闭它:

```ts
const inbox = self.open(async (ctx) => watchDirectory(inboxPath, ctx.abortSignal), (watcher) => watcher.close());
self.onLive(async (ctx) => {                                  // a routine started once the object is live
	for await (const file of inbox.value.files(ctx.abortSignal)) await importNote(file, ctx);
});
```

每个live对象在其插件更改时都会重新启动;然后关闭（`reload`）并使用新代码再次打开，因为
无法将打开的连接移动到新代码。 表的首次读取不需要本机：将其声明为实时查询,
不是用`self.open`。

**等待您在根或处理程序中启动的内容。**以上下文开始的内容以上下文结束。 对象外部代码
从`host.root(fn, ctx)`获取其`ctx`，并且该范围在`fn`返回时密封;处理程序的上下文在其
调用方取消或其对象结束。 上下文结束时仍在等待的更改在提交之前被取消:

```ts
await server.root(async (ctx) => {
	void notes.add({ text: "lost" }, ctx).catch(() => {});   // fn returns, the scope seals: the call's change is cancelled
}, ctx);
await server.root(async (ctx) => notes.add({ text: "kept" }, ctx), ctx);   // awaited: it commits
```

取消的更改会拒绝，并且由于空的`catch`会隐藏它从未发生过，因此Chord也会报告它
通过`onError`作为`transaction_cancelled`，命名对象，并在其错误中，结束的范围。

# 几台主机{#hosts lede="A server, a worker per project, browser tabs: how they find each other's objects."}

现在给每个项目自己的过程。 声明可寻址主机的类型，并记下`remote`类型
靠项目的工人生活:

```ts
export const Server = hostKind("server");
export const Project = hostKind("project", { id: str() });

export const Notes = remote("notes", {
	version: 1,
	params: { project: str() },
	hostAddress: ({ project }) => Project({ id: project }),   // where an object of these params lives
	state: { list: NoteList },
	methods: { add: method(obj({ text: str() })) },
	ticks: { edit: { gives: ["add"] } },   // `add` only for callers whose admission grants `edit`
});
```

有两件事是新的。 一个`remote`类型可以从任何主机中使用，它声明**tick**，它的承认可能是什么
授予：一个成员打勾给了一个调用者，只有当允许该打勾（`edit`，它给出了`add`）的时候,
对于项目的编辑;客人阅读列表没有它）。 而`hostAddress`说它的对象居住的地方;这是整个路由故事。

一个标签要求`Notes { project: "p1" }`。 它的主机计算地址,
`Project(p1)`，并将请求发送到其父服务器。 服务器有一个**路由**为`Project`：它启动（或
找到）`p1`的worker并将请求传递。 工服务`Notes`。 该选项卡获取其状态的引用
遵循工人的文档，每次更改一帧。

:::flow wide animate | A tab holds a project's notes: the server routes by address to the project's worker and relays, without reading the data.
row "Clients" blue
box tab1 "tab A" "holds Notes { project: p1 }"
box tab2 "tab B" "holds Notes { project: p1 }"
row "Server" accent
box server "server" "route Project → worker"
row "Workers" muted
box w1 "worker p1" "serves Notes { p1 }"
box w2 "worker p2" "serves Notes { p2 }"
arrow tab1 -> server "hold"
arrow tab2 -> server "hold"
arrow server -> w1 "relay"
:::

每个主机都以相同的方式创建，它是什么:

```ts
// server.ts
const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });

// worker.ts (started by the server for one project)
const worker = createHost<P>({ address: Project({ id }), principal: { kind: "worker", project: id }, onError });
worker.connect(parentLink, { principal: { kind: "server" }, trusted: true }, ctx);

// a browser tab: no address, it is a client
const tab = createHost<P>({ onError });
tab.connect(webSocketLink(new WebSocket("/chord")), { principal: { kind: "server" } }, ctx);
```

`P`是您的应用程序的**主体**类型，它正在调用：所有者，访客，服务器，工作人员。 链接戳它;
每个主体都有一个`remote`对象，所以客人可以被授予较少的相同注释：没有`add`的列表。

## 谁是参考人？

引用就像是谁做的. `local`对象中的`host.get`和`self.get`充当主机; `self.get`在a
`remote`对象充当该对象的主体;**方法中的`ctx.get`充当方法的调用者**。 这就是
让客人的电话作为客人到达工作人员，并获得客人的入场费，永远不会超过客人
也许会看到。

它让一种情况感到惊讶：一个服务器对象应该作为自己对待一个worker。 业主打电话
`Search.rebuildIndex`，它要求每个项目的工作人员扫描其文件:

```ts
// server.ts: wrong, the worker sees the owner
rebuildIndex: async ({ project }, ctx) => {
	const scan = await ctx.get(IndexScan, { project });   // acts as ctx.principal: the owner, the method's caller
	return scan.run(ctx);
},

// worker.ts: the factory serves only the server
host.serve(IndexScan, (params, principal, self) => {
	if (principal.kind !== "server") throw new Error("IndexScan serves the server only");   // refuses the owner
	…
});
```

工人的工厂得到`{ kind: "owner" }`并拒绝。 要充当服务器，请取服务器所在的引用
是制造商：`self.get(IndexScan, { project })`在它自己的`local`服务器对象（该对象的依赖项,
作为主机），或者，在具有主机的基本代码中，服务器主机的根:

```ts
// base code: a root acts as the host (the server), not as the method's caller
rebuildIndex: async ({ project }, ctx) =>
	server.root(async (own) => (await own.get(IndexScan, { project })).run(own), ctx),
```

## 正在进行的呼叫

每个链接对正在进行的呼叫没有限制。 通过其套接字一次发送200个调用的选项卡可以运行所有200个调用:
最多N个（默认情况下为256个，在握手中宣布）在每个原点飞行，其余的在链接的
呼叫队列，没有人因为太多而被拒绝。 边界是调用窗口，部分限制到达的内容
（大小，不算数）。 必须限制每个调用方的工作的对象在其方法中执行此操作，或将工作作为作业运行。

:::note | The app kit does this wiring
启动worker，将主机类型路由到它们，WebSocket条目和身份验证是slice10的组件
(`createWorkers`，`chord.http`)。 使用app kit构建的应用程序（`chord/app`，最后一章）不会连接它们:
服务器上的`startServer(...)`和worker条目中的`startWorker(...)`做。
:::

# 客户端主机{#clients lede="Browser tabs and terminal UIs are hosts too: what they can do, and what they cannot."}

浏览器选项卡和终端UI是像服务器一样的主机，有一个区别：它们没有地址**。 没有人能
发送一个请求*到*一个选项卡;一个选项卡只连接到服务器并要求东西。 这是一个深思熟虑的规则：一个标签
在服务器无法控制的设备上运行，因此服务器上的任何内容都不会等待或信任选项卡的状态。

```ts
// a browser tab (slice 11's page host will do this wiring for you)
const tab = createHost<P>({ onError });                               // no address, no principal: a client
tab.connect(webSocketLink(new WebSocket("/chord")), { principal: { kind: "server" } }, ctx);
await tab.load([{ name: "@app/web", facet: webCore }, ...webFacets], ctx);

const notes = tab.hold(Notes, { project: "p1" }, ctx);               // a reference at once, live soon
(await notes.list.watch(ctx)).start(async (call) => {
	if (call.kind === "value") render(call.value.items);              // every change, as it commits on the worker
});
await notes.add({ text: "from the tab" }, ctx);                        // a call: tab → server → worker
```

**谁是标签**不是标签的说。 服务器在连接时对WebSocket进行身份验证（cookie，
loopback上的所有者，访客的共享链接）并在选项卡要求的所有内容上盖章。 工人的
`Notes`入场接收它，并可能授予一个客人少（无`add`）。 标签不能声称是所有者。

**一个标签所服务的**只是`local`类型：这个标签的UI的状态，从不共享。 在切换中幸存下来的草稿
面板，一个选择，一个标签本地缓存:

```ts
// plugins/notes/web.tsx: the web facet serves a local type, and contributes a panel
export default defineFacet((host, self) => {
	host.serve(NoteDraft, (_params, self) => ({ text: self.document(DraftDoc) }));   // lives in this tab only
	self.contribute(Panels, { title: "Notes", Component: NotesPanel });
});
```

**当连接断开**（隧道中的电话，服务器重新启动）时，该选项卡保留其引用。 他们的价值观
保持可读性，他们的`state`说`loading`，同时进行的调用等待;在重新连接时，每个引用都被再次保持并
获取一帧中的当前值。 UI显示来自`ref.state`的横幅，仅此而已。

**终端UI**在节点中是相同的：通过WebSocket连接到服务器的客户端主机，加载插件'
`tui`平面，使用应用程序选择的任何终端库进行渲染。 **客户从不做什么**：服务`remote`
键入、路由到或保留其他人依赖的数据。 必须超过选项卡的数据属于服务器上的对象或
工人。

**查看者语言中的文本**也是客户的工作，因为两个人看着同一个对象可能会阅读
不同的语言。 一个插件在一个共享的`messages.ts`中写入它的文本一次；一个客户端将它们呈现在它的主机的
语言（用户的选择，其他设备的）和对象将消息存储为数据，而不是句子（设计§23,
"信息和语言"）:

```ts
// plugins/notes/messages.ts: the first catalog types the others
export const messages = defineMessages("notes", { en: { empty: "No notes yet" }, de: { empty: "Noch keine Notizen" } });
// plugins/notes/web.tsx: the facet contributes its catalogs; a component renders in the page's language
self.contribute(Translations, messages.translations);
const { t } = useMessages(messages);                       // re-renders when the user picks another language
// plugins/notes/worker.ts: a notice as data; every client renders it with t.render(notice)
draft.notice = messages.message("empty");
```

## 乐观UI

用户重命名会话。 调用从选项卡通过服务器到会话的工作程序，该工作程序将其重命名并
将新标题报告给服务器的会话索引，然后回答。 那次往返需要一段时间，而标题
应该立即改变。 React的`useOptimistic`在过渡运行时显示一个值，Chord的引用适合它:

```tsx
// plugins/sessions/web.tsx
function SessionName({ id }: { id: string }) {
	const sessions = useHold(Sessions, {});                       // the server's index, which every list shows
	const session = useHold(SessionTitle, { id });                // on the session's worker
	const title = useWatch(sessions?.titles)?.[id] ?? "";
	const [shown, showOptimistic] = useOptimistic(title);
	const rename = (next: string) =>
		startTransition(async () => {
			showOptimistic(next);                                    // drawn at once
			await session?.rename(next, BACKGROUND_CONTEXT);         // settles once the index has `next`
		});
	return <TitleField value={shown} onRename={rename} />;
}
```

当过渡结束时，React下降乐观值并再次绘制`title`。 这是唯一正确的，如果`title`是
到那时已经是新名字了。 **Chord保证：**只有在每次更改其应答后，呼叫才会在页面中结算
在回答之前提交的主机在那里应用，每个更改一个转发提交的答案的主机也是如此
在它转发之前。 在这里，worker自己的更改在其答案之前传播，并且服务器发送其索引更改
对于此选项卡，在转发worker的答案之前，即使在未确认状态窗口为
全（设计§3）。 如果没有这个，答案可能会超越指数变化，旧标题闪烁回来。

**不包括的内容:**

- 在答案之后提交的更改：一个开始工作并在它落地之前返回的方法（一个`void`调用，一个作业，一个
  例程）首先回答;乐观值去，旧的显示，直到变化到来。
- 既不回答也不中继答案的主机上的更改。 调用worker然后应答的服务器方法
  该选项卡在其答案之前仅命令服务器自己的更改;worker为选项卡更改的内容将在其
  自己的，可能以后再来。

因此，一个方法的规则应该是即时的：它等待自己的变化，推送到其他主机包括（
worker的`rename`等待其向索引的报告），并将它们保留在回答或中继答案的主机上。

终端UI对其组件作用域执行相同的操作：`scope.optimistic(read, reduce?)`包装读取器并返回
它与`add(action, call)`和`pending()`，如React的`useOptimistic`：当呼叫正在飞行时，阅读器显示
`reduce(current, action)`在每个动作上，按顺序（没有减速器的最后一个动作是值），直到每个
呼叫添加结算。 `add`返回调用；拒绝是调用者要处理的。

```ts
const titles = scope.watch(sessions.titles);
const [title, add] = scope.optimistic(() => titles()?.[id]);
await add(next, session.rename(next, ctx));               // title() is `next` at once, the real one when it settles

const [rows, change] = scope.optimistic(() => list() ?? [], (rows, id: string) => rows.filter((row) => row.id !== id));
change(id, store.remove({ id }, ctx)).catch(fail);        // gone at once; back with the error if refused
```

`test/examples/63-optimistic-answers.ts`用一个停滞的终端客户端运行它，并打印每个重绘显示的内容。

# 插件{#plugins lede="Move the code into a directory that can be added, edited and removed while the app runs."}

到目前为止，这些方面是应用程序自己代码的一部分。 一个**plugin**在自己的目录下是相同的代码:

```text
plugins/notes/
  package.json        { "name": "@app/notes" }
  contract.ts         the Notes contract (other plugins import it)
  worker.ts           the facet for workers: serves Notes
  server.ts           the facet for the server: an export route
  web.tsx             the facet for browser tabs: a notes panel
```

该插件的名称是其`package.json`名称。 每个以**主机类型**命名的文件都是该类型的方面，它的
默认导出一个`defineFacet(...)`。 一个插件只有它需要的文件：一个只添加路由的插件有一个
`server.ts`而没有别的。

```ts
// plugins/notes/worker.ts
import { defineFacet } from "@app/api/v1";
import { Notes } from "./contract.ts";

export default defineFacet((host) => {
	host.serve(
		Notes,
		({ project }, principal, admitted, self) => {
			const doc = self.document(NotesDoc);
			return { list: doc, add: async ({ text }, ctx) => /* … */ };   // `add` reaches only callers granted it
		},
		{ admit: (_params, principal) => constant(principal.kind === "guest" ? allow({}) : allow({ granted: ["edit"] })) },
	);
});
```

`@app/api/v1`是你的应用程序的**API**，版本1：它的基本代码插件导入的一部分，作为一个主机包（
插件的构建将其排除在外;每个主机都传递自己的副本）。 它保存插件共享的内容，从不重新加载:
Chord的建设者重新导出（`local`，`remote`，`obj`，`str`，。..)、主机种类、主体类型、`defineFacet`
绑定到它。 插件永远不会导入Chord本身;路径中的版本说明了它所写的内容。

# 加载插件{#loading lede="Two steps in two places: building a plugin into a script happens once, on the server; evaluating it happens in every process that runs it."}

插件是服务器磁盘上的源代码：相互导入的TypeScript文件，导入其他插件'
合同，导入npm包，并导入应用程序本身提供的东西。 没有运行插件的进程
可以按原样使用这些文件。 浏览器选项卡没有文件系统，也没有打字稿；工作人员可以读取文件,
但随后每个worker都会再次编译每个插件，并且相隔一分钟开始的两个worker可以看到两个不同的
版本。 所以加载插件是两个独立的步骤:

1. **构建**：将每个插件方面（`notes/worker.ts`，`notes/web.tsx`）转换为一个自包含的**脚本**。 这
   在服务器上，每个主机类型的每次编辑都会发生一次。
2. **Evaluate**：在一个进程中运行一个脚本，它会返回facet，为`host.load`做好准备。 这发生在
   承载这种类型的每个进程：服务器为它自己的方面，每个工作器为工作器方面，每个选项卡为
   网络方面。

这两个步骤需要不同的东西，这就是为什么API有两个调用。

## 主机包：脚本遗漏的内容

看看`notes/worker.ts`进口什么:

```ts
import { defineFacet, obj, remote, Session, str } from "@app/api/v1";   // the app's API: its own part and Chord's
import { Notes } from "./contract.ts";                                  // the plugin's own file
import slugify from "slugify";                                          // an npm package in its dependencies
```

最后两个进入脚本：插件自己的文件及其npm依赖项被复制进来。 第一个不能。
如果脚本带有自己的API副本，并且带有Chord，工作人员将运行两个Chord：插件的
`ChordError`不会是worker的`ChordError`，而插件的`defineFacet`会使worker的主机成为一个方面
不承认。 插件必须看到非常`Session`主机类型和非常`Panels`注册表的过程
已经有，而不是副本。

进程已经拥有并且每个插件必须共享的包是它的**主机包**。 一个脚本离开他们
出来，并要求他们的名字，当它运行。 因此，构建只需要他们的**名称**："不要复制`@app/api/v1`
入这个剧本"。

## 构建：`createPlugins`，在服务器上

```ts
const plugins = createPlugins({
	roots: [{ path: "./plugins", required: true }],      // where the plugin directories are
	api: { name: "@app/api", versions: ["v1"] },          // the app's API and the versions it provides
	kinds: {
		server: { platform: "node", hostPackages: ["@app/api/v1", "@app/api/v1/server"] },
		worker: { platform: "node", hostPackages: ["@app/api/v1", "@app/api/v1/worker"] },
		web: { platform: "browser", hostPackages: ["@app/api/v1", "@app/api/v1/web", "react", "react/jsx-runtime"] },
	},
	onError,
}, ctx);
```

`createPlugins`是构建器，它为各种类型构建，因为只有服务器才有源。 对于每一种
它需要两个事实。 **平台**说明脚本运行的位置：`node`脚本可以导入`node:fs`，`browser`
脚本可以导入样式表，但不能导入`node:fs`。 **主机包名称**说明要遗漏的内容；它们根据
类，因为一个标签也与其插件共享反应，而一个工人没有，以及API的每类模块
（`/v1/web`）只属于他们的同类。 设置`api`后，构建会检查API的每个导入：应用程序的版本
不列出，另一种的模块，一个方面的两个版本，或直接导入的Chord是一个构建错误命名
的文件和行。 这里没有运行插件。

## 评估：`plugins.load`，在承载的进程中

评价是名称成为事物的地方。 当脚本运行并要求`@app/api/v1`时，有人不得不手
它是实际的模块，这个过程在开始时导入的模块。 只有过程本身才有:

```ts
// server.ts
import * as api from "./api/v1/index.ts";                 // the app's API, the module plugins import as "@app/api/v1"
import * as apiServer from "./api/v1/server.ts";
import { serverFacet } from "./core.ts";

const report = await plugins.load(server, {
	kind: "server",                                          // evaluate the server kind's scripts
	modules: { "@app/api/v1": api, "@app/api/v1/server": apiServer },   // this process's own instances
	core: [{ name: "@app/core", facet: serverFacet }],       // base-code facets, loaded beside the plugins
}, ctx);
```

`modules`是这个进程对每个主机包名称的答案。 服务器传递自己的;一个worker将自己的传入
`workerMain`;一个页面在`startPage`中传递自己的。 每个进程都有不同的实例，这正是重点:
在每个进程中，插件共享该进程的Chord和基本代码。

`core`是平面形式的应用程序的基本代码。 它是一个像插件一样的方面，但它不是一个插件：它是在
进程自己的代码，通常来自只有这个进程具有的值（`core.workerFacet(start)`关闭worker的启动
数据和存储），并且它永远不会重新加载，因为它定义了所有插件共享的内容。 把它传到这里把它装在一起
随着插件，所以他们在一个步骤中发布。

## 为什么`plugins.load(host)`，而不是`host.load`

一个主机有自己的`load`，`plugins.load`调用它。 主机的`load`采用已经存在的方面：函数
在记忆中。 它对目录，构建，脚本或模块一无所知，故意：同一台主机在测试中运行
直接导入facets，或在Cloudflare Durable对象中导入插件，其中插件在部署时捆绑在一起，没有任何内容
在运行时构建或评估。

Plugins组件是了解目录的部分。 它找到插件，构建它们，评估它们
用进程的模块，然后用结果调用`host.load`。 它还记得，每个主机，每个方面
插件运行，以便稍后重新加载可以将其完整的新插件集交给主机，以不变的插件作为
相同的对象。 该内存就是主机传递给它的原因：服务器上的`plugins.load(server, …)`,
`plugins.load(worker, …)`在一个worker（其中`workerMain`给它一个只求值的`plugins`），同样的调用
在每一个过程中。

:::flow wide | Building on the server needs names; evaluating in each process needs that process's modules.
row "Server: build (once per edit)" accent
box src "plugin sources" "`notes/worker.ts`, imports `@app/api/v1`" muted
box build "createPlugins" "copies own files and npm deps; leaves host packages out" accent
box script "worker script" "`require(\"@app/api/v1\")` left as a name"
row "Each worker: evaluate" blue
box mods "the worker's modules" "its own `@app/api/v1`, its own Chord" muted
box load "plugins.load(worker, …)" "runs the script, answers each name" blue
box facet "the facet" "uses the worker's `Session`, the worker's `defineFacet`"
arrow src -> build
arrow build -> script
arrow script -> load "shipped"
arrow mods -> load
arrow load -> facet
:::

## 会发生什么，一步一步

:::steps | `plugins.load(server, { kind: "server", … })`
+++ Discover
The component lists `./plugins` and reads each `package.json`. Its `name` is the plugin's name; the files named after
a kind are its facets. A directory without a `package.json`, or with two `server` files, is reported, not loaded. Files
at the root's top named `<name>.<kind>.ts` (`hello.server.ts`) are single-file plugins, grouped by name.
+++ Build
For each plugin with a `server` facet it builds one script, if no current one exists. A syntax error or an import the
rules do not allow (a path into base code, a package not in the plugin's dependencies) is a failed build with the file
and line, never a crash.
+++ Evaluate
The script runs. Each host package name it asks for is answered from `modules`; anything else it may not have. The
script's default export must be a facet.
+++ Load
`host.load` runs the setups of `core` and of every plugin facet and publishes them together. A plugin whose build,
evaluation or setup failed is left out and listed in `report.failed` with the reason; the others load. Objects that
need it wait until a later edit loads it.
:::

只有服务器构建。 工作人员和客户端（浏览器选项卡，终端Ui）仅评估：服务器构建它们的种类
同样，worker在其开始消息中获取其脚本，tab或TUI通过HTTP从服务器获取它们，并且每个
使用自己的模块（来自`workerMain`的worker，来自其基本包的页面）评估它们。

# 插件使用插件{#together lede="Two ways one plugin uses another, and the one it may not."}

一个搜索插件想要搜索笔记。 它**导入合同**并要求对象:

```ts
// plugins/search/worker.ts
import { Notes } from "../notes/contract.ts";   // a plugin of the same root, by relative path: copied into search's script

host.serve(Search, ({ project }, principal, self) => {
	const notes = self.get(Notes, { project });   // a dependency: Search goes live once Notes is
	const index = self.derive([notes.list], ([list]) => buildIndex(list.items));
	return { find: async ({ q }) => lookup(index.value, q) };
});
```

一个插件导入的文件决定了它声明的合同的哪个版本，所以规则是：**一个插件携带
它被写成反对的合同。**两宗个案:

-**一起改变的插件**（应用程序自己的，在它的存储库中；用户的，在一个根中）通过
  相对路径，`../notes/contract.ts`：同一个提交持有双方。 该文件被复制到导入器的
  脚本，所以只有合同和其他无副作用的文件属于那里（复制的文件可能只导入API和
  自己的插件的文件）。 离开根的相对路径（进入基本代码，进入另一个根）是构建错误。
-**来自另一个存储库的插件**根据包名将合同作为固定版本的依赖项:
  `@bob/notes`（其`contract.ts`，通过包的`exports`），`@bob/notes/web`（其`contract.web.tsx`），pinned
  在`package.json`由npm版本或git ref（`"@bob/notes": "github:bob/notes#<commit>"`）。 建造线
  已安装的版本：当Bob的notes移动到合同版本2时，针对版本1构建的消费者保留
  声明版本1，并且提供者通过`accepts`提供它或消费者等待"合同不匹配"，可见,
  永远不会默默地错了。 存储库中的一个插件，其中包含几个（在自己的`package.json`中列出它们,
  `"chord": { "plugins": ["./notes", "./search"] }`）是对整个存储库的依赖，通过路径导入到其中:
  `@bob/plugins/notes/contract.ts`。

一个合约文件可以是一种：`contract.web.tsx`（一个类型中的反应组件，一个面板的注册表标记）是一个
**web文件**。 从另一种方面直接或通过其他文件导入它是构建错误命名
的链(`server.ts → view.ts → ../notes/contract.web.tsx`)。 共享的`contract.ts`只提到本地的东西
通过`import type`。

工厂中的`self.get`声明了一个依赖关系：Chord使`Search`只活一次`Notes`，如果注意到
插件丢失，`Search`等待一个明确的原因（"等待笔记：不在这里服务"），而不是失败。

另一种方式是**注册表**：一个插件定义的扩展点，其他插件贡献。 应用程序的API
在其web模块中定义`Panels`，每个带有UI的插件都会贡献一个:

```tsx
// plugins/notes/web.tsx
import { Panels } from "@app/api/v1/web";
export default defineFacet((host, self) => self.contribute(Panels, { title: "Notes", Component: NotesPanel }));
```

一个插件可能不会做的是接触到另一个人的数据。 搜索从不读取笔记的文档；它使用`Notes`
物的状态。 这条规则是让notes插件在不破坏搜索的情况下更改其存储空间的原因。

# 更改插件{#reload lede="Edit, build, roll out: how new code takes over while every tab stays connected."}

您更改notes插件：notes现在有一个时间戳。 观察程序看到保存的文件并将插件标记为脏。
您（或Agent）构建并推出:

```ts
const built = await plugins.build(plugins.state.value.dirty, ctx);
const result = await plugins.rollout([plugins.step("server", server), workers.step("workers")], built, ctx);
```

推出将由主机托管，首先是服务器，然后是每个正在运行的worker。 在每个主机上Chord比较新插件
设置加载的工厂，根据记录`self`运行新工厂，以查看每个对象将声明什么，以及
然后给出了改变的插件的每个对象它的命运:

| 对象 | 会发生什么 |
| --- | --- |
| 生活 | **重新启动**：正在运行的调用，以及他们使用`ctx`进行的调用，在旧代码上完成;新调用等待新代码;相同的文档;本地关闭并重新打开 |
| 不活（失败，停放） | **在新代码上重试** |
| 它的类型被删除 | **结束**;它的用户等待，直到东西再次服务它 |

当旧代码耗尽时，选项卡的引用保持有效，显示`loading`一会儿，然后跟随新对象
有一帧差。 没有重新连接。 如果编辑
被破坏（一个语法错误，一个抛出的工厂），该插件将其旧代码保留在该主机上，报告说为什么;
推出的每个其他插件都适用。

一个选项卡以同样的方式应用一个新的web脚本，而不重新加载页面，并且UI保留了生活在
更改插件。 更改后的插件自己的组件是新的功能，所以React重新安装它们和它们的`useState`
重新开始。 更新后必须存活的内容（半键入的注释，滚动位置）进入**页面状态**，由
tab的主机在一个键下：`usePageState(key, initial)`来自`chord/react`而不是`useState`，以及
终端`TuiScope`上的`scope.pageState(key, initial)`（设计§21，"客户端主机上的UI"）。

:::note | Versions
对合约（`Notes`状态下的新字段）的更改将获得新的`version`。 用旧合同建立的标签保留
如果提供程序映射旧版本（`accepts`），则工作;否则它会以"版本不匹配"等待，直到重新加载。
:::

# 基本代码和插件{#base lede="What goes into the app itself, what goes into plugins, and how an app ships plugins of its own."}

每个应用程序都有两种代码，它们之间的界限决定了应用程序运行时可以更改的内容。

**基本代码**是应用程序自己的程序：`src/`，由`node server.ts`启动。 它缩小到三件事：**API**
（版本化模块插件导入），**引导程序**（创建主机，打开存储，组件如
`createHttp`和`createWorkers`）和一个小**启动数据方面**服务进程值（启动数据，打开的
存储）作为核心对象。 基本代码仅在重新启动时更改：如果重新加载，该进程将持有两个`Panels`
注册表，以及旧的和新的插件将不再满足。

**插件**是其他一切：笔记，搜索，导出，终端，Harness，应用程序核心的提供者
登记处。 它们在编辑时重新加载，一个损坏的被单独遗漏，并且Agent可以在应用程序运行时编写一个。

## API，按版本和种类

插件仅通过API（路径中的版本）导入其主机:

```ts
// src/api/v1/index.ts: "@app/api/v1", for every kind
export { defineRegistry, local, obj, remote, str } from "@earendil-works/chord";   // the Chord surface the app supports
export { defineFacet, Project, Server } from "../../core.ts";                           // bound to the app's principal
// src/api/v1/web.ts: "@app/api/v1/web", for pages only
export const Panels = defineRegistry<Panel, readonly Panel[]>("app.panels", { version: 1 });
```

该应用程序列出了它提供的版本，最新的第一（`api: { name: "@app/api", versions: ["v2", "v1"] }`），以及每个
kind在`kinds.<kind>.hostPackages`中的模块。 当应用程序以打破插件的方式更改其API时，它会添加
`/v2`并保持`/v1`作为一个薄层在它一段时间;一旦`/v1`去了，一个插件导入它无法构建
"@app/api/v1不可用：这个应用程序提供了v2"，单独的插件，消息说什么改变。 一个方面
使用一个版本。 合同应用程序承诺其他人在API中重新导出（`export { Notes } from
"../../plugins/notes/contract.ts"`), so a plugin built against `/v1`v1'保存v1的合约文件。

## 插件的应用程序船舶

一个应用程序自带的插件。 它们遵循与任何人相同的规则，在应用程序内的根目录中，在
用户和Agent添加他们的根:

```ts
const plugins = createPlugins({
	roots: [{ path: "./plugins", required: true }, join(dataDir, "plugins")],   // the app's own, then the user's
	api: { name: "@app/api", versions: ["v1"] },
	kinds,
	onError,
}, ctx);
```

它们像任何插件一样在启动时构建（二十秒的四分之一秒），像任何插件一样重新加载，并且被遗漏
在重装时单独破碎。 该应用程序的根是**必需**：它在启动时失败的插件使
`plugins.load`拒绝使用`PluginError`命名它（在负载解决后），因此应用程序停止而不是运行
没有它的核心。 报告用户根目录中的故障，并运行应用程序。 如果两个根有一个插件与
同名，第一根获胜，另一根报告。

## 小插件，安装插件，测试插件

-**根目录顶部的单个文件**是一个插件：`plugins/hello.server.ts`和`plugins/hello.web.tsx`是插件
  具有两个方面的`hello`。 它没有`package.json`，只导入API;当它需要第二个文件或
  包，它成为目录`hello/`，其中一个重新加载视为相同的插件。
-**从git或npm安装**：`plugins.installPlugin({ kind: "git", git: url, ref }, root, ctx)`克隆ref（一个分支，标签）
  或提交）到根，`{ kind: "npm", npm: name, version }`提取包;然后安装其依赖项。 移走
  正在删除目录。
-**测试**单独一个插件：`testPlugin("./plugins/stats", { kind: "worker", api, modules, stubs }, ctx)`构建它
  与生产一样，将其加载到内存中的主机上，存根面旁边为它使用的东西提供服务，收集它的东西
  为没有人服务的注册中心提供服务，并列出它等待的合同（`docs/plugin-authoring.md`）。

# 应用套件{#kit lede="startServer and startWorker: the hosts, stores, sign-in, files and plugin roots every app needs, so an app is its API, its plugins and a start script."}

到目前为止，章节手工连接了一个应用程序：商店，主机，`createHttp`，`createWorkers`，`createPlugins`，an
authenticator，连接到其父级的worker条目。 每个应用程序都需要相同的布线，其中大部分都有一个正确的
回答。 **应用程序工具包**（`chord/app`）就是这个答案，故意自以为是：一个数据目录布局，一个方式
要登录，一个文件的地方。

## 一个完整的应用程序

示例53的notes应用程序是四个基本代码文件和两个插件:

```ts
// start.ts
const app = await startServer<NotesPrincipal>({
	name: "notes",                                  // the data directory: ~/.notes unless dataDir says otherwise
	root: "./plugins",                              // the app's own plugins: a required root
	api: { name: "@notes/app", versions: ["v1"], modules: { "@notes/app/v1": v1, "@notes/app/v1/server": v1server } },
	kinds: { server: { platform: "node" }, worker: { platform: "node" } },
	principal: {
		server: { kind: "server" },
		worker: (address) => ({ kind: "worker", project: address.key }),
		owner: { kind: "owner" },                   // whom the owner link, the token file and pairing sign in
	},
	workers: [{
		kind: Project,                              // one worker per project
		entry: "./worker.ts",
		start: (address) => ({ project: address.key }),
		authorize: (principal) => principal.kind === "owner" || principal.kind === "server",
	}],
	onError: (error) => log(error),
}, ctx);
console.log(`Open ${app.ownerLink()}`);

// worker.ts
startWorker({ api: API, kinds: KINDS, onError: (error) => log(error) });
```

`startServer`创建数据目录(`server/store.sqlite`,`workers/<kind>/<address>/`,`plugins/`,`logs/`,
`owner-token`），打开服务器的存储，创建服务器主机，HTTP，每个工人类型的工人组件和
插件组件有两个根：应用程序的`plugins/`和用户的`<dataDir>/plugins/`。 然后它加载服务器的
插件与工具包自己的方面在他们旁边和解决。 `startWorker`做工人的一半：项目的
目录和存储，主机在项目的地址，链接到服务器首先，工人的插件。

## 插件从套件中获得什么

插件仍然只导入应用程序的API；API重新导出它提供的工具包的对象:

- 服务器上的`AppInfo`（数据目录、应用程序名称、API版本、所有者）和工人上的`WorkerInfo`（地址和
  开始数据`start(address)`制作）：**开始数据对象**。 进程值只能通过它们到达插件。
- `Files`，每个主机一个：小文件的`put`，大文件的`begin`，`append`和`finish`，`read`，`remove`
  和一个可监视的`list`，存储在主机的目录中，每个主机都有上限。
- 服务器上的`SignIns`：`issue`，`revoke`，`list`。

这完成了上一章开始的内容。 基本代码是API、启动脚本和worker的条目。 该
应用程序自己的注册表的提供者位于其必需的根目录中：示例53的API声明了`Sections`注册表，并且
它的home插件为它提供服务并读取`AppInfo`，因此它像任何其他插件一样重新加载。

## 谁可以进来？

HTTP**默认情况下拒绝**：没有主体的请求在任何插件代码运行之前获得401，除非路由说
`public: true`。 某人通过**登录**（以该主体身份登录的浏览器或设备）获取主体：
random token, kept in the store only as a hash, sent as a signed cookie by a browser or as `Authorization: Bearer`由
命令行客户端。

第一个登录是所有者的，`principal.owner`中应用程序名称的主体（一种它自己的，如这里，或
其用户之一）。 在每次启动时，套件都会生成一次性**所有者链接**,
`http://127.0.0.1:8788/_chord/owner#<token>`，十分钟有效；启动脚本打印。 令牌在
片段，浏览器从不发送，所以它永远不会到达日志：页面发布它，工具包消耗它并设置
主人的饼干。 同一台机器上的命令行客户端读取`<dataDir>/owner-token`（模式0600）。 一个接着一个
机器**对**：它要求一个代码，所有者在登录的浏览器中批准代码，以及客户端的下一次轮询
返回其令牌（示例54）。

所有者以外的用户来自应用程序添加的可选插件：`defineUsers(profile)`用于帐户,
`inviteFacet()`用于邀请链接，`ephemeralLoginFacet()`用于"选择一个名字，你就在"。

## 应用更改，移动项目

该套件永远不会自行重新加载。 编辑或安装标记插件脏;`app.plugins.state`驱动应用程序的
"应用更改"按钮，`app.applyChanges(ctx)`构建并推出到服务器，然后是工人。

一个项目的数据是它的工作人员创建的：它的存储和它的文件。 `app.exportData(Project({ id }), path, ctx)`
将它们写入一个存档（清单，存储的导出，文件），并停止任何内容：正在运行的worker写入
在一个一致的点上拥有自己的商店. `app.importData(path, Project({ id: "copy" }), ctx)`从它做一个新的项目和
拒绝一个已经有数据（例55）。

# 跨主机查看请求{#telemetry lede="One trace from a click in a client through the server's relay into a worker's method: adapters, carriers and spans."}

一个标签调用`notes.add(…)`。 调用离开选项卡，服务器中继它，项目的worker运行该方法，
方法提交。 慢的时候，时间去了哪里？ 每个主机是一个不同的进程，所以没有一个日志有
回答。 Chord的遥测使四个步骤成为一个**trace**：一个**span**（命名的，定时的工作片段）的树，每个
主机使用自己的**适配器**录制自己的**适配器**，由**运营商**（命名呼叫者跨度的几个字符串）加入
与每个`hold`和`call`一起骑在电线上。

给服务器一个商店，套件完成其余的工作。 SQLite商店(`@earendil-works/chord/telemetry-sqlite`)
在数据目录中的一个文件中记录已结算的跨度和度量，服务器是其唯一的编写者：每个worker
记录在内存中，并通过其链接每秒向服务器发送一次跨度和度量，以及记录的页面
(`startPage({ telemetry: true })`)每隔几秒和隐藏时发送自己的（例62）:

```ts
// start.ts: the server, its store, and whom spans were for (default: the principal's key)
const telemetry = await createSqliteTelemetry(await openNodeSqliteDatabase(join(dataDir, "telemetry.sqlite")));
await startServer({ ...options, telemetry, principalAttributes: (p) => ({ "chord.principal": p.kind }) }, ctx);
// worker.ts: nothing about telemetry (its own `principalAttributes`, if any)
startWorker({ api, kinds, onError });
// the web entry: the page records
startPage({ ...options, telemetry: true });
```

一个页面是不可信的：服务器检查每个批次的每个字段（大小，没有控制字符，id可打印ASCII）,
只在页面自己的id下保留跨度，每页和每分钟加上限，标记`chord.host: browser`和邮票
他们与他们的联系的主体。 点击是它自己与`host.root(fn, ctx, { trace: { name } })`的痕迹。

插件代码中没有其他更改。 一个方法的`ctx.telemetry`是它的`chord.method`跨度，所以无论它调用或
提交是在它的主机或下一个主机下的父项。 `ctx.trace(name, attributes, fn)`增加了自己的跨度:

```ts
add: async (n, ctx) => {
	await ctx.trace("tally.check", { n }, async () => {
		if (!Number.isSafeInteger(n) || n <= 0) throw new Error("add a positive count");
	});
	return store.add(n, ctx);
},
```

存储在三个主机上呈现单击的跟踪（客户端的跨度、服务器的中继、工作者的
方法和提交，是创建它的方法的事件）；Chord的每个跨度都命名记录它的主机
（`chord.host`：它的地址键，没有地址的`client`），以及它们的方法和调用跨度
（`chord.principal`，主机的`principalAttributes`钩子）:

```
tally.click
  chord.hold chord.host="client" type="tally.counter" object="tally.counter(t1)" address.kind="tally" outcome="bound"
    chord.relay chord.host="server" type="tally.counter" member="hold" upstream.kind="tally" outcome="ok"
      → link to chord.resolve
  chord.call chord.host="client" type="tally.counter" member="add" object="tally.counter(t1)" address.kind="tally" outcome="ok"
    chord.relay chord.host="server" type="tally.counter" member="#0" upstream.kind="tally" outcome="ok"
      chord.method chord.host="tally|t1" type="tally.counter" member="add" object="tally.counter(t1)" principal.kind="owner" chord.principal="{\"kind\":\"owner\"}" outcome="ok"
        tally.check chord.host="tally|t1" n=3
        chord.method chord.host="tally|t1" type="tally.store" member="add" object="tally.store" principal.kind="worker" chord.principal="{\"kind\":\"worker\",\"tally\":\"tally|t1\"}" outcome="ok"
          · chord.commit documents=1 ops=1 rows=0 duration=1.9
```

由多个请求共享的工作是它自己的跟踪，链接而不是嵌套：worker的开始（`chord.resolve`）,
一个对象的激活（`chord.activate`，链接到谁先问）。 例程和工作阶段也是根；工作的
`run`和`finish`保持在其开始存储的载体下，即使重新启动的worker恢复运行也是如此。 量度数据
(`chord.link.bytes`，`chord.commit.duration`，`chord.calls.in_flight`，。..）每10秒聚合；id永远不是它们的
属性。 没有适配器（默认值），Chord没有启动span，也没有发送载波：一个调用会花费它以前做过的费用。
脚本或查看器使用`openTelemetryStore(path)`(`@earendil-works/chord/telemetry-sqlite/node`)读取文件,
它只读打开它，只提供读取接口（`findTraces`，`getTrace`，`findMetrics`）。

# 参考{.appendix}

| 打电话 | 它的作用 |
| --- | --- |
| `createHost<P>({ address?, principal?, store?, onError })` | 主机：可用地址寻址，否则是客户端 |
| `host.load([{ name, facet }], ctx)` / `host.reload(...)` | 发布方面/应用新的插件集 |
| `host.get(Type, params, ctx)` / `host.hold(...)` | 一个实时引用/一次跟随其对象的引用 |
| `local(name, { version, params, members })` / `remote(name, { version, params, hostAddress, state, methods, events, ticks })` | 合约 |
| `ticks: { name: { label?, gives? } }`，`evolve`的刻度线，`tickMapping`;`host.serve(Type, factory, { admit })`与`allow({ granted })`/`deny(reason, message?)` | 每个来电者可能使用的 |
| `defineFacet((host, self) => …)`, `host.serve(Type, factory)`, `self.contribute(R, value)` | 一个方面 |
| 工厂`self`:`document`,`derive`,`get`,`registry`,`open`,`on`,`onLive`,`job`,`tx` | 物体的部分 |
| `createPlugins({ roots, api, kinds, onError }, ctx)` | 插件组件 |
| `plugins.load(host, { kind, core, modules }, ctx)`, `build(names)`, `rollout(steps, built)` | 装载，建造 |
| `plugins.installPlugin(source, root, ctx)`, `testPlugin(dir, options, ctx)` | 安装一个插件，单独测试一个 |
| `hostKind(name, params?)`, `Kind(params)` | 主机类型和地址 |
| `startServer<P>({ name, dataDir?, root?, listen?, api, kinds, principal, workers?, files?, onError }, ctx)` | 一个应用程序的服务器，与套件 |
| `startWorker({ api, kinds, busy?, onError })` | 一个工人的入口，与工具包 |
| `app.ownerLink()`, `app.applyChanges(ctx)`, `app.plugins.install(source, ctx)` | 登录、应用更改、安装 |
| `app.exportData(address, path, ctx)`, `app.importData(path, address, ctx)` | 移动工作人员的数据 |
| `AppInfo`, `WorkerInfo`, `Files`, `SignIns` | 该工具包的对象插件得到 |
