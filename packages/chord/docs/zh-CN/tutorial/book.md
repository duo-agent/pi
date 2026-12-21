---
title: 一起：用Chord构建一个共享的todo应用程序
cover: 建立它/一起
kicker: 教程*Chordv2及其应用工具包·2026-11-03
subtitle: 一个小应用程序，一次构建一个步骤，从一个空的服务器到两个人，一个页面，一个终端，一个主题，三种语言，一个在连接时应用的编辑，以及一个在其进程中跟踪的点击
stats:
  - 11 | 步骤，一个可运行的例子
  - 4 | 主机类型一个插件运行在
  - 1 | 每个列表的工作进程
  - 0 | 重新启动新主题、语言或编辑
note: |
  该应用程序是`packages/chord/test/examples/61-tutorial/`，可以在其`main.ts`中运行该行。 每个代码块
  下面引用了它的文件，以及它的步骤打印的每个控制台输出:
  当报价或输出漂移时，`test/examples/61-tutorial/tutorial.test.ts`失败。 设计是
  `packages/chord/docs/design.md`;其中本教程说"规则"，design.md 有完整的声明。 最后一个
  这一章是关于p2的，它的代码位于这个存储库之外。
colophon: 一起·第一版*2026-11-03*Chordv2片1-13，应用工具包，例61
---

# 开始之前{.preface}

玛拉把家里的购物清单放在她的笔记本电脑上. 她希望它在浏览器选项卡和终端，住在两者。
Ada，她的室友，应该可以在没有帐户的情况下从她的手机上添加咖啡：选择一个名字然后去。 玛拉想要
要在应用程序运行时更改它：在晚上添加一个黑暗的主题，修复如何添加todos的一个小烦恼，没有
任何被赶出去的人。

这是四种程序（一个服务器，每个列表的进程，一个页面，一个终端客户端）和三种更改（新
数据，一个新的人，新的代码）在一个小应用程序。 手工布线意味着一个web服务器，一个套接字协议，一个
启动和停止进程、会话、页面的捆绑器和每个进程的重新加载故事。 Chord做接线，其
**应用程序工具包**（`@earendil-works/chord/app`）做出应用程序自己做出的决定：数据所在的位置,
人们如何登录，如何找到和推出插件。

本教程构建该应用程序。 每章添加一件事，显示代码，显示运行时会发生什么，以及
说明它背后的规则。 这个应用程序是一个目录，`test/examples/61-tutorial/`；从
`packages/chord`:

```sh
node --conditions=source --experimental-strip-types test/examples/61-tutorial/main.ts
```

使用节点26.5.1或更高版本，第五章的终端客户端也会运行（其沙箱需要该节点）；使用较旧的,
这一步这么说，其余的运行。

## 要知道的十件事

:::findings
1. **应用程序是它的API，它的插件和启动脚本。**`startServer`使数据目录、存储、
   服务器主机，http与登录，工人和插件根；`startWorker`做一个工人的一半。
2. **主持人是一名参与者。**服务器，每个列表的工作人员，每个浏览器选项卡和每个终端都是主机,
   通过链接连接。 标签和终端是客户端：他们连接并询问，没有人问他们。
3. **一个对象是通过其合同达成的。**一个合同命名一个对象类型，它的参数和它的成员；一个`remote`
   合同还说哪个主机为它服务。 任何主机请求`Todos { list: "groceries" }`，Chord路由
   请求该列表的工作人员。
4. **谁的电话是盖章的，永远不会发送。**每个呼叫都带有一个主体，该主体的链接是从登录处盖章的。 工厂
   被递给校长的承认；一个todo记录是谁从校长那里添加的，而不是从校长那里添加的。
   争论。
5. **插件每个主机类型有一个文件。**`server.ts`,`worker.ts`,`web.ts`,`tui.ts`:每个声明什么那种
   主机服务和贡献。 插件只导入应用程序的API。
6. **插件在注册表中相遇。**页面显示`Panels`，终端`Screens`，套件的`Themes` restyle两者;
   插件贡献，一个插件（或条目）组成。
7. **更改适用，当你这样说。**保存文件标记其插件脏;`applyChanges`构建并推出到
   服务器，工人，页面和终端，到位。
8. **文本按查看器呈现。**插件的消息是键入的代码，翻译是一个插件，每个用户选择一个
   语言和服务器存储密钥，而不是句子。
9. **一次点击是一次跟踪。**服务器写入遥测存储（这里是数据目录中的一个SQLite文件）；
   页面和工作人员发送他们的跨度;呼叫头中的运营商加入页面的点击，服务器的中继
   和worker的方法成一个trace，`TelemetryStore`回读。 `ctx.trace`增加了你自己的跨度。
10. **六个陷阱：**在使用前加载；一个引用就像是谁做的；等待你开始的；一个watch从
   当前值；普通的`t`没有自己的语言；跟踪从span开始的地方开始。
:::

## 贯穿始终的单词

一个**主机**是应用程序的一个参与者，如果其他人可以到达它（服务器，`List({ id })`）或
没有一个（一个**客户端**：一个页面，一个终端）。 A**链接**连接两台主机。 **校长**是谁打电话，由
该应用程序，并加盖链接。 一个**对象**是一个身份的状态和方法；它的**合同**（`local`）
host only，`remote` for any host）命名其**params**（哪个实例）和成员。 远程合同的**tick**说
接纳可以给予什么：一个成员的报价给了一个校长，只有当它的接纳给予了该报价。 一个**工厂**声明一个对象的部分：**文档**和**表**
（存储的数据，在**事务**中更改），**实时查询**（表的行Chord保持当前），**派生**
（从其他人计算的值），**natives**（打开和关闭的东西，例如文件或数据库游标）。 一个**引用**是要求一个对象返回的东西。 A**facet**是一个
插件的代码为一个主机类型;一个**注册表**是一个扩展点插件**贡献**。 A**消息**是一个
文本与一个键，一个**目录**一个插件的消息在一种语言，一个**区域设置**一个语言标签（`de`，`pt-BR`）。 A**推出**适用
新的插件代码到主机顺序. A**span**是主机记录的一个定时工作，a**trace**
一个跨主机的请求，由**运营商加入**呼叫携带。

# 一台服务器{#server lede="The API, the principals and a start script: the smallest app the kit runs, and who may come in."}

一个用这个工具包构建的应用程序有一个固定的形状：它的API在`src/api/v<n>/`中，它的内置插件在`plugins/`中，一个开始
脚本和工作人员条目（设计§23，"应用程序包"）。 其他一切都是一个插件。 本章写三
件的基础代码并启动服务器。

## 校长

一个**校长**说谁在打电话。 应用程序定义类型;套件需要服务器的主体，每个主体
它的worker（一个没有worker类型的应用程序将其排除在外）和一个用于所有者的所有者，所有者的登录名称。 待办事项
应用程序为所有者提供了一种自己的`{ kind: "owner" }`;另一个应用程序可以使所有者成为其用户之一:

<!-- quote: src/principals.ts -->
```ts
// The todo app's principals: its server and list workers, its owner, and the users who signed in with a name.

/** Who someone is in the todo app. */
export type TodoPrincipal =
	| { readonly kind: "server" }
	| { readonly kind: "worker"; readonly list: string }
	| { readonly kind: "owner" }
	| { readonly kind: "user"; readonly id: string; readonly name: string };
```

用户类型适用于第七章。主体随每个调用而移动，并且是对象身份的一部分，因此它
保持小：一种和一个id。 如果应用程序有一个用户的配置文件，则用户的配置文件将是由id键入的对象中的数据。

## 空气污染指数

插件永远不会导入Chord。 他们导入应用程序的**API**，一个应用程序名称的模块，其路径中有一个版本
(`@todo/app/v1`)。 它重新导出应用程序支持的Chord部分，并添加应用程序自己的部分:

<!-- quote: src/api/v1/index.ts -->
```ts
export { BACKGROUND_CONTEXT } from "../../../../../../src/context/index.ts";
export {
	allow,
	arr,
	bool,
	type Ctx,
	constant,
	defineDocument,
	defineMessages,
	defineTable,
	eq,
	forbidden,
	int,
	invalid,
	local,
	MessageSchema,
	type MessagesOf,
	method,
	nul,
	num,
	obj,
	PluginError,
	query,
	remote,
	type Static,
	str,
	type Theme,
	Themes,
	type Translation,
	Translations,
	union,
} from "../../../../../../src/index.ts";
export type { TodoPrincipal } from "../../principals.ts";
```

`defineMessages`，`Translations`和消息架构是第八章的。`invalid`和`forbidden`使Chord自己的错误：一个拒绝参数的插件抛出`invalid("args", message)`,
一个拒绝调用者`forbidden(message)`，调用者获得相同的`{ code, reason }` Chord的内置检查
给（第九章）。 `PluginError`是插件自己的代码。

和一个绑定到主体类型的`defineFacet`，所以每个工厂都看到一个`TodoPrincipal`:

<!-- quote: src/api/v1/index.ts -->
```ts
/** Defines a facet of the todo app: its factories get the app's principals. */
export function defineFacet(setup: (host: FacetHost<TodoPrincipal>, self: FacetSelf) => void) {
	return chordFacet<TodoPrincipal>(setup);
}
```

API是一个**主机包**：插件的构建将其排除在外，并且每个进程都将其自己的实例交给插件。
它评估它。 该插件看到非常`Themes`注册表和`List`主机类型的进程，而不是副本。 A
路径中的版本允许应用程序稍后在`v1`旁边发布`v2`;一个方面使用一个版本（设计§21，"插件
模型"）。

API也是一个真正的包：应用程序存储库的**工作区包**，在其`package.json`中以
每个模块的`exports`条目:

<!-- quote: package.json -->
```json
{
	"name": "@todo/app",
	"version": "0.0.1",
	"private": true,
	"description": "The tutorial's todo app: its API (v1 and its per-kind modules), base code and built-in plugins",
	"type": "module",
	"exports": {
		"./v1": "./src/api/v1/index.ts",
		"./v1/server": "./src/api/v1/server.ts",
		"./v1/web": "./src/api/v1/web.ts",
		"./v1/tui": "./src/api/v1/tui.ts"
	}
}
```

存储库的根`package.json`在`workspaces`中列出了它（这里是Chord的存储库列表
`packages/chord/test/examples/61-tutorial`），所以`npm install`将`node_modules/@todo/app`链接到它。 然后节点,
TypeScript，测试和esbuild解决`@todo/app/v1`一样，从基本代码，从插件的文件和测试
导入插件的`contract.ts`;插件构建仍然保留它并传递进程的实例。

## 启动脚本

`startServer`接受应用程序的决定，并完成其余的工作。 `start.ts`用这个进程的模块命名API，
facet类型（插件可能具有哪些文件）和主体:

<!-- quote: start.ts -->
```ts
export const API = {
	name: "@todo/app",
	versions: ["v1"],
	modules: { "@todo/app/v1": v1, "@todo/app/v1/server": v1server },
};

/** The app's facet kinds: a plugin has one file per kind it runs on (`server.ts`, `worker.ts`, `web.ts`, `tui.ts`). */
export const KINDS = {
	server: { platform: "node" },
	worker: { platform: "node" },
	web: { platform: "browser", packages: { react: {}, "react/jsx-runtime": {} } },
	tui: { platform: "node" },
} as const;
```

<!-- quote: start.ts -->
```ts
export function startTodo(
	dataDir: string,
	root: string,
	telemetry: TodoTelemetry,
	context: Context,
): Promise<App<TodoPrincipal>> {
	return startServer<TodoPrincipal>(
		{
			name: "todo",
			dataDir,
			root,
			listen: { host: "127.0.0.1", port: 0 },
			api: API,
			kinds: KINDS,
			principal: {
				server: { kind: "server" },
				worker: (address) => ({ kind: "worker", list: address.key }),
				owner: { kind: "owner" },
			},
			// The store the server writes: its own spans and metrics, and what the workers and recording pages send.
			telemetry: telemetry.store,
			// Who a span was for: a short key and a user's name (each worker's `startWorker` gets the same hook).
			principalAttributes,
			workers: [
				{
					kind: v1.List,
					entry: fileURLToPath(new URL("./worker.ts", import.meta.url)),
					execArgv: ["--conditions=source", "--experimental-strip-types", "--no-warnings"],
					start: () => ({}),
					// Who may reach a list's worker: everyone signed in, and the server itself.
					authorize: (principal) => principal.kind !== "worker",
				},
			],
			// The page, and the owner's trace viewer: the same page, which shows the viewer at `/traces`.
			web: { entry: fileURLToPath(new URL("./src/web/main.ts", import.meta.url)), page, paths: ["/", "/traces"] },
			tui: { entry: fileURLToPath(new URL("./src/tui/main.ts", import.meta.url)) },
			onError: (error) => console.error("todo:", error.kind, error.error),
		},
		context,
	);
}
```

`workers`是第二章，`web`第四章（其第二路径，`/traces`，第十一章），`tui`第五章，`telemetry`和
`principalAttributes`第十一章。`listen`请求环回上的空闲端口，如示例所示;一个真正的应用程序选择一个
港口。 Worker条目是几行（它的`principalAttributes`也是第十一章的）:

<!-- quote: worker.ts -->
```ts
// The todo app's worker entry: one process per list. `startWorker` opens the list's store in its directory, connects
// to the server and loads the plugins' worker facets. The worker records its spans in memory and sends them to the
// server, which stores them: its methods called through the server continue the caller's trace.

import { startWorker } from "../../../src/node/app/index.ts";
import { principalAttributes } from "./src/principals.ts";
import { API, KINDS } from "./start.ts";

startWorker({ api: API, kinds: KINDS, principalAttributes, onError: (error) => console.error("list:", error) });
```

## 运行它

`main.ts`的步骤1启动应用程序，尝试页面而不登录，然后执行浏览器对所有者的操作
连结:

<!-- quote: main.ts -->
```ts
const telemetry = await openTelemetry(telemetryFile(dataDir));
const app = await startTodo(dataDir, root, telemetry, context);
const link = new URL(app.ownerLink());
const url = link.origin;
console.log("1. owner link:", `http://127.0.0.1:<port>${link.pathname}#<token>`);
console.log("   data directory:", (await readdir(dataDir)).sort().join(", "));
console.log("   GET / signed out:", (await fetch(url)).status);
const signIn = await fetch(`${url}/_chord/owner`, {
	method: "POST",
	headers: { "content-type": "application/json" },
	body: JSON.stringify({ token: link.hash.slice(1) }),
});
const cookie = signIn.headers.get("set-cookie")!.split(";")[0]!;
console.log("   the owner signs in:", signIn.status, cookie.replace(/=.*/, "=…"));
console.log("   GET / signed in:", (await fetch(url, { headers: { cookie } })).status);
```

<!-- output: main -->
```text
1. owner link: http://127.0.0.1:<port>/_chord/owner#<token>
   data directory: cache, logs, owner-token, plugins, server, telemetry.sqlite, telemetry.sqlite-shm, telemetry.sqlite-wal, workers
   GET / signed out: 401
   the owner signs in: 200 chord-sign-in=…
   GET / signed in: 200
```

`startServer`制作了数据目录：`server/`（它的存储，cookie秘密，它的文件），`workers/`（一个目录
每个工人），`plugins/`（用户的插件根，旁边的应用程序的内置一个），`cache/`（每个工人的基础，写
再次在每一个开始，和节点的编译缓存的工人），`logs/`和`owner-token`;
`telemetry.sqlite`（带有SQLite的`-shm`和`-wal`文件）是应用程序自己的，在服务器启动之前打开
(第十一章)。 页面
回答401：HTTP**默认情况下拒绝**，在任何插件代码运行之前，除非路由说`public: true`。

**所有者链接**（`/_chord/owner#<token>`）是所有者进入的方式：一次性令牌，有效十分钟，在
每一个开始。 它位于URL的片段中，浏览器从不发送，因此它永远不会到达日志;链接的页面帖子
它并接收一个登录cookie. 同一台机器上的命令行客户端改为读取`owner-token`（模式0600,
第三章）。 没有什么是所有者，因为它来自环回：任何本地进程都可以。

# 自身Worker上的列表{#worker lede="A host kind, a remote contract, a worker facet with a table and a live query, and the principal that adds a todo."}

每个列表都有自己的进程，一个**worker**，有自己的商店：一个行为不端的列表不能把其他人拿下来,
而空闲列表不需要任何费用。 本章声明列表的位置、列表提供的内容以及
保持它的todos。

## 列表的位置

A**host kind**用params声明可寻址主机；`List({ id: "groceries" })`是一个**address**。 应用程序的
主机类型是api中的基本代码:

<!-- quote: src/api/v1/index.ts -->
```ts
/** A todo list: a worker process of its own, with its own store. */
export const List = hostKind("list", { id: str() });
```

一个`remote`合同说，与`hostAddress`，地址它的对象生活。 列表的待办事项的合同是
在它的`contract.ts`中列出了插件，它的各个方面都导入了插件，步骤和测试也是如此:

<!-- quote: plugins/lists/contract.ts -->
```ts
import {
	arr,
	bool,
	int,
	List,
	MessageSchema,
	method,
	nul,
	num,
	obj,
	remote,
	type Static,
	str,
	union,
} from "@todo/app/v1";

/** A todo: its number in the list, its text, whether it is done, who added it and when. */
export const Item = obj({ id: int(), text: str(), done: bool(), by: str(), at: num() });

/** A todo (see `Item`). */
export type Item = Static<typeof Item>;

/** The list's latest notice, as data each viewer renders in its own language; `null` before the first. */
export const Notice = union([MessageSchema, nul()]);

/**
 * A list's todos as one principal sees them: the newest 50 (live) and the list's notice, adding one and ticking one off
 * (or on again); the owner also clears the done ones.
 */
export const Todos = remote("todo.todos", {
	version: 1,
	params: { list: str() },
	hostAddress: ({ list }) => List({ id: list }),
	state: { items: arr(Item), notice: Notice },
	methods: { add: method(str()), tick: method(obj({ id: int(), done: bool() })), clear: method() },
	// `manage` gives `clear`: the list's admission grants it to the owner only.
	ticks: { manage: { gives: ["clear"] } },
});
```

它的`notice`是一个消息作为数据，第八章呈现在每个观众的语言。 `params`选择
实例：`Todos { list: "groceries" }`是每个主体一个对象。 没有人问他的名字
主机：调用者从params计算地址并将请求发送到那里;无法为其提供服务的主机通过
它指向其父级或路由（设计§3，"主机类型和地址"）。 该套件的`workers`选项是该路线:

<!-- quote: start.ts -->
```ts
			workers: [
				{
					kind: v1.List,
					entry: fileURLToPath(new URL("./worker.ts", import.meta.url)),
					execArgv: ["--conditions=source", "--experimental-strip-types", "--no-warnings"],
					start: () => ({}),
					// Who may reach a list's worker: everyone signed in, and the server itself.
					authorize: (principal) => principal.kind !== "worker",
				},
			],
```

`authorize`为每个路由到
在任何事情开始之前列出;地址的第一个请求开始
它的worker，并且一个worker空闲五分钟（默认的`idleMs`）停止。 **可授予**会员是a
调用者只有在类型的允许授予他们时才有：所有者的`Todos`有`clear`，成员没有。

## 工人方面

列表插件是插件根目录的一个文件夹，由它命名（`lists`），每个主机类型运行一个文件；
`package.json`仅持有其依赖项。 `worker.ts`是它的**worker facet**：每个列表的worker服务的内容。 它
将待办事项保存在工人商店的**表**中:

<!-- quote: plugins/lists/worker.ts -->
```ts
/** Every todo of the list, by its number. */
const Items = defineTable("todo.items", {
	version: 1,
	columns: { id: int(), text: str(), done: bool(), by: str(), at: num() },
	key: ["id"],
});

/** The newest todos first. */
const NEWEST = query(Items).orderBy((item) => item.id, "desc");

/** How many todos the live query holds. */
const WINDOW = 50;
```

一个表保存了许多带有查询和页面的记录；它存在于一个对象中，而不是在一个方面中。 持久数据只存在
在具有空参数的`local`对象中（每个主机和类型一个），因此它的地址从不取决于谁问（设计§9,
"终身，坚持"）。 该对象是插件的存储，`Store`，它自己的文件的本地合同:

<!-- quote: plugins/lists/worker.ts -->
```ts
/** The list's todos, once per worker: empty params, so it lives as long as the worker and may keep data in its store. */
const Store = local("todo.store", {
	version: 1,
	params: {},
	members: {
		items: arr(Item),
		notice: Notice,
		add: method(obj({ text: str(), by: str() })),
		tick: method(obj({ id: int(), done: bool() })),
		clear: method(obj({ by: str() })),
	},
});
```

具有空参数的`local`对象与主机一样长：它从worker开始，从不以计数结束
参考书。 其工厂申报其零件并退回其成员:

<!-- quote: plugins/lists/worker.ts -->
```ts
	host.serve(Store, (_params, self) => {
		const items = self.table(Items);
		// The newest todos, live: read before the store goes live, read again after every commit writing the table.
		const newest = self.query(items, NEWEST, WINDOW);
		const notices = self.document(Notices);
		return {
			// Oldest first, as the list shows them.
			items: self.derive([newest], ([rows]) => [...rows].reverse()),
			notice: self.derive([notices], ([value]) => value.notice),
```

A**factory**是同步的，只声明;Chord之后激活对象。 `self.table`声明
表。 `self.query(items, NEWEST, WINDOW)`在上面声明一个**实时查询**：`NEWEST`的行，最多50行，作为一个
对象可以公开或派生的值。 Chord在商店上线之前运行它，并在每次提交后再次运行它
写入`items`的商店，并仅向观察者发送更改的内容。 商店的衍生工具将行转过来,
最古老的第一个，为名单。

一个实时查询只读取它自己的对象的表：只有存储写入它们，所以它自己的提交正是
此时行可以更改，并且使用查询写入任何表的提交不会花费任何费用。 限制是必需的:
每个这样的提交再次运行查询，最多`WINDOW`行。 这对于一个人编辑和错误的列表来说很便宜
对于一张每秒写几百次的表格（设计§11，"可能有龙"）。

写入通过**事务**：`self.tx(fn, ctx)`用`tx`运行`fn`，并且它的阶段一次提交
当`fn`返回，或者根本没有，如果它抛出。 实时查询在同一个提交中遵循;存储不保留任何内容
在内存中，甚至不是下一个todo的数字，它在事务中读取:

<!-- quote: plugins/lists/worker.ts -->
```ts
			add: async ({ text, by }, ctx) => {
				// A span of its own under the method's: a trace shows the check, and why it refused.
				await ctx.trace("todos.validate", { chars: text.length }, async () => {
					// Refused as Chord refuses arguments that fail their schema: the caller gets `invalid/args`.
					if (text === "") throw invalid("args", "a todo needs text");
				});
				await self.tx(async (tx) => {
					// The number after the newest todo's: the store's transactions run one after another.
					const { items: last } = await tx.page(items, NEWEST, 1);
					tx.put(items, { id: (last[0]?.id ?? 0) + 1, text, done: false, by, at: Date.now() });
				}, ctx);
				return null;
```

一个没有文本的todo被拒绝与`invalid("args", …)`，从API：错误跨越每个链接，因为它是，所以一个
页面或终端上的调用者获得`{ code: "invalid", reason: "args" }`，至于失败的参数
合同的模式。 检查在自己的范围内运行（`ctx.trace`），第十一章在跟踪中显示。

## 每个本金的视图

`Todos`是存储的远程面，每个主体一个对象。 它的工厂把链接盖好了
并返回每个成员;它的入场（`admit`）决定每个主体有哪些tick虫，这里`manage`（它给出
`clear`)只供所有者使用，而Chord没有向任何其他人公开任何成员:

<!-- quote: plugins/lists/worker.ts -->
```ts
	host.serve(
		Todos,
		(_params, principal, _admitted, self) => {
			const store = self.get(Store, {});
			// Who adds a todo comes from the principal the link stamped, never from the arguments.
			const by = principal.kind === "user" ? principal.name : principal.kind;
			return {
				items: self.derive([store.items], ([items]) => items),
				notice: self.derive([store.notice], ([notice]) => notice),
				add: (text: string, ctx: Ctx) => store.add({ text, by }, ctx),
				tick: (tick: { id: number; done: boolean }, ctx: Ctx) => store.tick(tick, ctx),
				// Exposed only to a caller granted `manage`: the owner.
				clear: (ctx: Ctx) => store.clear({ by }, ctx),
			};
		},
		{
			admit: (_params, principal) =>
				constant(principal.kind === "owner" ? allow({ granted: ["manage"] }) : allow({})),
		},
	);
```

`self.get(Store, {})`声明了一个依赖项：视图一旦存储就会生效，并持有一个**引用**
为了它的一生。 `by`来自校长。 客户端可以将任何内容放入`add`的参数中;它不能
更改其链接标记的内容。 这是每个插件的规则：来自主体的身份，而不是来自参数。

## 运行它

步骤2从充当所有者的根和服务器本身的根请求杂货列表两次:

<!-- quote: main.ts -->
```ts
const OWNER = { kind: "owner" } as const;
await app.host.root(
	async (ctx) => {
		const todos = await ctx.get(Todos, { list: "groceries" });
		await todos.add("milk", ctx);
		await todos.add("eggs", ctx);
		await todos.tick({ id: 1, done: true }, ctx);
		await until(() => todos.items.value[0]?.done === true);
		console.log("2. as the owner: granted", [...todos.granted], "|", show(todos.items.value));
	},
	context,
	{ principal: OWNER },
);
await app.host.root(async (ctx) => {
	const todos = await ctx.get(Todos, { list: "groceries" });
	await todos.add("bread", ctx);
	await until(() => todos.items.value.length === 3);
	console.log("   as the server: granted", [...todos.granted], "|", show(todos.items.value.slice(-1)));
}, context);
```

<!-- output: main -->
```text
2. as the owner: granted [ 'clear', 'manage' ] | [x] milk (owner), [ ] eggs (owner)
   as the server: granted [] | [ ] bread (server)
   workers: list|groceries
   workers/list/list%7Cgroceries: store.sqlite, store.sqlite-shm, store.sqlite-wal
```

A**root**(`host.root(fn, ctx, { principal })`)是代码外部对象的调用范围;它的`ctx`携带
主体和取消，并且引用`ctx.get`在`fn`结算时结束。 第一个请求启动了
list的worker，`list|groceries`，在`workers/list/list%7Cgroceries/`中有自己的商店。

## 陷阱：谁是参考人

两个根做了相同的调用，得到了不同的todos：`milk (owner)`和`bread (server)`。 **参考作为
是谁做的。**根或方法中的`ctx.get`充当该上下文的主体;`host.get`和`self.get`在
`local`对象，充当主机；远程对象中的`self.get`充当该对象的主体（设计§4）。 所以一条路线
谁的要求来自业主到达工人作为业主（第三章），客人的电话不能借用
服务器的权限。 令人惊讶的是相反的情况：一个服务器方法，它希望作为一个worker的服务器
不得使用其调用方的`ctx.get`; 它在本地服务器对象中获取与`self.get`的引用，或者在
服务器自己的。

## 陷阱：等待你开始什么

上面的每一篇文章都在等待，这不是风格。 从上下文开始的内容以它结束：根的范围密封
当`fn`结算时，方法的上下文以其调用结束。 根内部的`void todos.add(text, ctx)`返回
一旦在提交之前被取消;Chord拒绝它并通过`onError`报告`transaction_cancelled`，因此an
空`catch`无法隐藏从未发生过的写入（设计§8）。 火和忘记只有在一个没有的上下文中
结束，正如第四章中页面对`BACKGROUND_CONTEXT`所做的那样。

# 路线{#routes lede="A server facet: a JSON API for command-line clients, running as whoever sent the request."}

该页面将通过WebSocket讨论Chord。 Mara机器上的脚本使用HTTP更快乐。 A**服务器方面**
为套件的`Http`注册表提供路由，API的服务器模块将其重新导出:

<!-- quote: src/api/v1/server.ts -->
```ts
export { Http } from "../../../../../../src/node/http/index.ts";
```

<!-- quote: plugins/lists/server.ts -->
```ts
// The lists plugin on the server: a JSON API for command-line clients. A route runs as whoever sent the request (the
// kit answered 401 before this code runs when nobody signed in), so its `ctx.get` reaches the list's worker as them.

import { defineFacet } from "@todo/app/v1";
import { Http } from "@todo/app/v1/server";
import { Todos } from "./contract.ts";

export default defineFacet((_host, self) => {
	self.contribute(Http, {
		routes: {
			"GET /api/lists/:list": async (request, ctx) => {
				const todos = await ctx.get(Todos, { list: request.params.list! });
				return { kind: "json", value: todos.items.value };
			},
			"POST /api/lists/:list": async (request, ctx) => {
				const todos = await ctx.get(Todos, { list: request.params.list! });
				await todos.add(String(await request.json()), ctx);
				return { kind: "json", value: "added" };
			},
		},
	});
});
```

一个**注册表**是一个扩展点：一个所有者声明贡献如何组合（这里是套件的HTTP组件
构建一个路由器），插件各贡献一个值。 `self.contribute`在一个方面添加插件的路由，而
插件被加载。 路由在请求主体的根目录中运行，因此`ctx.get(Todos, …)`到达列表的
工人作为谁登录,并得到他们被授予的.

步骤3是带有所有者令牌文件的命令行客户端:

<!-- quote: main.ts -->
```ts
const token = (await readFile(app.ownerTokenFile, "utf8")).trim();
const cli = { authorization: `Bearer ${token}` };
const posted = await fetch(`${url}/api/lists/groceries`, {
	method: "POST",
	headers: { ...cli, "content-type": "application/json" },
	body: JSON.stringify("butter"),
});
console.log("3. POST /api/lists/groceries:", await posted.json());
const listed = (await (await fetch(`${url}/api/lists/groceries`, { headers: cli })).json()) as Item[];
console.log("   GET /api/lists/groceries:", show(listed));
console.log("   GET without a token:", (await fetch(`${url}/api/lists/groceries`)).status);
```

<!-- output: main -->
```text
3. POST /api/lists/groceries: added
   GET /api/lists/groceries: [x] milk (owner), [ ] eggs (owner), [ ] bread (server), [ ] butter (owner)
   GET without a token: 401
```

`butter`是所有者的：路由充当请求的主体。 在没有令牌的情况下，套件在
路线跑了。 另一台机器没有令牌文件;它**配对**相反：它向`POST /_chord/pair`询问代码，所有者
在登录的浏览器中批准代码，客户端的下一次轮询返回其令牌（示例54）。

# A页{#page lede="A web entry, a web facet with React, the panels registry, and why a watch starts at the current value."}

页面是浏览器中的客户端主机。 该工具包构建其**基础包**从应用程序的web条目后，右
服务器侦听（Chord，React，应用程序的web模块;页面的第一个请求等待它），将插件的web方面作为它旁边的小脚本提供，并通过
应用程序的模板（设计§23，"Web和TUI"）。

## 页面的注册表

插件通过API的web模块声明的注册表将面板放在页面上，Chord的反应钩子重新导出
为了他们:

<!-- quote: src/api/v1/web.ts -->
```ts
import type { ComponentType } from "react";
import { defineRegistry } from "../../../../../../src/index.ts";

export { useHold, useHost, useLive, useMessages, usePageState, useWatch } from "../../../../../../src/react/index.ts";

/** A panel of the page: its name (a key, never shown) and its React component, which shows its own title. */
export type Panel = { readonly name: string; readonly Component: ComponentType };

/** The page's panels, one per contributing plugin, in plugin-name order. */
export const Panels = defineRegistry<Panel, readonly Panel[]>("todo.panels", { version: 1 });
```

一个面板显示它自己的标题，在页面的语言;它的`name`只是一个键。 Web条目服务于`Panels`（其
`compose`保持插件名称顺序的贡献），呈现每个面板，并启动页面的连接:

<!-- quote: src/web/main.ts -->
```ts
/** The page's own facet: it serves `Panels`, composing the contributions in plugin-name order. */
const core = defineFacet((host) => host.serve(v1web.Panels, { compose: (table) => table.map(({ value }) => value) }));

function Page() {
	const panels = useRegistry(v1web.Panels) ?? [];
	// The page's one other path (`start.ts` serves the page at `/` and `/traces`).
	if (location.pathname === "/traces") return h("main", { className: "wide" }, h("h1", null, "Todo"), h(TraceViewer));
	return h(
		"main",
		null,
		h("h1", null, "Todo"),
		...panels.map(({ name, Component }) => h("section", { key: name }, h(Component))),
	);
}

void startPage({
	connect: () => new WebSocket(`${location.origin.replace(/^http/, "ws")}/chord`),
	modules: { "@todo/app/v1": v1, "@todo/app/v1/web": v1web, react: React, "react/jsx-runtime": jsx },
	core: [{ name: "@todo/web", facet: core }],
	// The page records its clicks and the calls under them, and sends them to the server every few seconds.
	telemetry: true,
	render: (host) => createRoot(document.getElementById("root")!).render(h(HostProvider, { host }, h(Page))),
});
```

路径`/traces`是所有者的跟踪查看器，它显示的是`telemetry`（第十一章）。 `startPage`创建页面的主机，连接到`/chord`
（丢弃后重新连接），加载当前的插件脚本与条目的核心方面，并使它们保持最新。
`HostProvider`给出了宿主的反应树。

## 网络方面

`plugins/lists/web.ts`贡献一个面板。 它的组件保存列表的`Todos`，而它被挂载和重新呈现
当它的项目改变:

<!-- quote: plugins/lists/web.ts -->
```ts
function TodoList() {
	const { t } = useMessages(messages);
	const host = useHost();
	const list = location.hash.slice(1) || "groceries";
	// Live or nothing: `clear` comes and goes with what the list's admission grants, in the same render.
	const todos = useLive(useHold(Todos, { list }));
	const items = useWatch(todos?.items) ?? [];
	const notice = useWatch(todos?.notice);
	// Kept by the page, not the component: the new code's component finds the half-typed todo.
	const [text, setText] = usePageState(`lists.draft.${list}`, "");
	const add = (event: { preventDefault(): void }) => {
		event.preventDefault();
		// An empty todo too: the list's store refuses it, and the click's trace shows where.
		if (todos === undefined) return;
		// The click is a trace of its own: a root span of the page, the call to the list's worker under it.
		const trace = { name: "page.add", attributes: { chars: text.length } };
		void host.root((ctx) => todos.add(text, ctx), context, { trace }).catch(() => {});
		setText("");
	};
	return h(
		"div",
		{ className: "lists-panel" },
		h("h2", null, t("title")),
		h(
			"ul",
			null,
			...items.map((item) =>
				h(
					"li",
					{
						key: item.id,
						className: item.done ? "lists-done" : undefined,
						onClick: () => void todos?.tick({ id: item.id, done: !item.done }, context),
					},
					item.text,
					h("span", { className: "lists-by" }, item.by),
				),
			),
		),
		h(
			"form",
			{ onSubmit: add },
			h("input", {
				value: text,
				placeholder: t("placeholder"),
				onChange: (event: { target: { value: string } }) => setText(event.target.value),
			}),
		),
		todos?.clear === undefined
			? null
			: h("button", { type: "button", onClick: () => void todos.clear?.(context) }, t("clearDone")),
		notice === undefined || notice === null ? null : h("p", { className: "lists-notice" }, t.render(notice)),
	);
}

export default defineFacet((_host, self) => {
	self.contribute(Translations, messages.translations);
	self.contribute(Panels, { name: "groceries", Component: TodoList });
});
```

`useMessages(messages)`以页面的语言给出插件的文本（第八章；`messages`是插件的
`messages.ts`，并且facet将其目录贡献给页面的`Translations`）。 `useHold`持有一个引用，而
组件已挂载并在卸载时释放它;它在第一个渲染器上是`undefined`。 `useWatch`跟随一个成员。 `usePageState`是`useState`，它的值保存在一个键下，而不是
组件：第九章显示了为什么半类型的todo需要它。 点击用`BACKGROUND_CONTEXT`调用方法，它永远不会结束，所以点击的调用
处理程序返回时不会取消；添加todo在`host.root`中运行（`useHost`给出了页面的主机），
使点击成为自己的痕迹(第十一章). `useLive`给出了引用，而它是活的，`clear`是
只有当列表授予它（所有者的），所以检查是按钮的条件;TypeScript使代码
检查，按钮来去与授予相同的渲染。 面板的外观读取活动主题的CSS变量，并以类名为前缀
通过插件的名称（一个`*.module.css`文件将范围他们代替）:

<!-- quote: plugins/lists/lists.css -->
```css
.lists-panel input { width: 100%; box-sizing: border-box; padding: 0.4rem; background: var(--bg); color: var(--fg);
	border: 1px solid var(--accent); border-radius: var(--radius, 0); }
```

`start.ts`中的模板将工具包制作的资产放入应用程序自己的HTML中:

<!-- quote: start.ts -->
```ts
function page(request: { readonly nonce: string }, assets: PageAssets): string {
	return `<!doctype html><html lang="en"><head><meta charset="utf-8"><title>Todo</title>${pageScripts(assets, request.nonce)}</head><body><div id="root"></div></body></html>`;
}
```

## 运行它

步骤4在浏览器获取页面时读取页面，并从服务器查看列表:

<!-- quote: main.ts -->
```ts
const html = await (await fetch(url, { headers: cli })).text();
console.log("4. the page loads:");
for (const [, asset] of html.matchAll(/(?:src|href)="([^"]+)"/g)) console.log(`   ${hashless(asset!)}`);
const groceries = await app.host.get(Todos, { list: "groceries" }, context);
const watch = await groceries.items.watch(context);
console.log("   watch.value:", done(watch.value), "done");
const changed = Promise.withResolvers<readonly Item[]>();
watch.start(async (call) => {
	if (call.kind === "value") changed.resolve(call.value);
});
await groceries.tick({ id: 2, done: true }, context);
console.log("   the listener's first call:", done(await changed.promise), "done");
await watch.stop();
```

<!-- output: main -->
```text
4. the page loads:
   /_chord/web/base.<hash>.css
   /_chord/web/plugin/lists.<hash>.<hash>.css
   /_chord/web/plugins.<hash>.js
   /_chord/web/base.<hash>.js
   watch.value: 1 done
   the listener's first call: 2 done
```

该页面是模板，基本包（`base.<hash>.js`和`.css`），一个与每个插件的web组合的文件
脚本和一个样式表每个插件与CSS：两个脚本在一个冷加载，永远可缓存他们的哈希。 后
owner在Chromium中打开了owner链接，页面显示列表:

:::figure | The page after the owner signed in: the groceries list, live, each todo with who added it; the owner, granted `clear`, sees "Clear done".
![The todo page](screens/page.png)
:::

## 陷阱：watch从当前值开始

`watch.value`是watch被取走时的值（完成一个todo）；侦听器的第一个调用是之后的更改
它（两个完成）。 **watch的监听器只能获得更改。**仅从侦听器呈现的代码不会绘制任何内容，直到
第一个变化。 首先阅读`handle.value`，然后阅读`start`（design§11，"Watchables"）。 `useWatch`和终端的
`TuiScope.watch`为你做这个;`self.on`，一个对象的例程，是第一个调用是当前的消费者
价值。

# A终端{#terminal lede="The same plugin in a terminal: a terminal facet with TuiScope, run in the launcher's sandbox."}

终端客户端也是一个客户端主机，由一个**启动器**运行：一个登录的受信任节点程序，下载
终端的基本包和插件的终端脚本，并在一个没有文件的子进程**沙箱**中运行它们
自身的系统、网络、进程或终端。 启动器中继其链接并绘制其帧。 代码从
服务器从不直接接触Mara的机器（决定"终端的沙箱是子进程"）。

API的终端模块声明屏幕的部分:

<!-- quote: src/api/v1/tui.ts -->
```ts
export type Screen = {
	readonly name: string;
	readonly open: (scope: TuiScope, theme: TerminalTheme) => () => readonly string[];
};

/** The terminal's parts, in plugin-name order. */
export const Screens = defineRegistry<Screen, readonly Screen[]>("todo.screens", { version: 1 });
```

终端条目服务于`Screens`，并在每次更改时重绘。 A**`TuiScope`**持有引用，遵循值和
注册表，对每个更改调用一个回调，并在处置时释放所有内容;它是终端的
响应钩子的对应物，用于任何终端库:

<!-- quote: src/tui/main.ts -->
```ts
/** The terminal's own facet: it serves `Screens`, composing the contributions in plugin-name order. */
const core = defineFacet((host) => host.serve(v1tui.Screens, { compose: (table) => table.map(({ value }) => value) }));

void startTerminalRuntime({
	modules: { "@todo/app/v1": v1, "@todo/app/v1/tui": v1tui },
	core: [{ name: "@todo/tui", facet: core }],
	render: (runtime) => {
		const { terminal, theme } = runtime;
		const screens = new TuiScope(runtime.host, () => draw()).registry(v1tui.Screens);
		let opened: { screens: readonly v1tui.Screen[]; scope: TuiScope; lines: (() => readonly string[])[] } | undefined;
		const draw = (): void => {
			const current = screens() ?? [];
			if (opened?.screens !== current) {
				opened?.scope.dispose();
				const scope = new TuiScope(runtime.host, () => draw());
				opened = { screens: current, scope, lines: current.map((screen) => screen.open(scope, theme)) };
			}
			const lines = opened.lines.flatMap((read) => read());
			terminal.write(`\x1b[2J\x1b[H${lines.join("\r\n")}\r\n`);
		};
		theme.onChange(draw);
		terminal.onInput((data) => {
			if (data === "q") runtime.exit(0);
		});
		draw();
	},
});
```

当重新加载更改`Screens`时，该条目将处理旧的范围并再次打开屏幕。 列表插件的
终端方面绘制其标题，待办事项和列表的通知;`scope.messages(messages)`是终端的
`useMessages`（第八章）:

<!-- quote: plugins/lists/tui.ts -->
```ts
export default defineFacet((_host, self) => {
	self.contribute(Translations, messages.translations);
	self.contribute(Screens, {
		name: "groceries",
		open: (scope, theme) => {
			const t = scope.messages(messages);
			const todos = scope.hold(Todos, { list: "groceries" });
			const items = scope.watch(todos.items);
			const notice = scope.watch(todos.notice);
			return () => {
				const shown = notice();
				return [
					theme.fg("accent", t("title")),
					...(items() ?? []).map((item) =>
						item.done ? theme.fg("muted", `[x] ${item.text}`) : `[ ] ${item.text} ${theme.fg("muted", item.by)}`,
					),
					...(shown === undefined || shown === null ? [] : [theme.fg("warning", t.render(shown))]),
				];
			};
		},
	});
});
```

`theme.fg("muted", …)`按角色颜色，从不按固定颜色。 步骤5在脚本化终端上运行启动器，其
语言固定（默认情况下，它们是机器的系统区域设置）:

<!-- quote: main.ts -->
```ts
if (sandboxAvailable()) {
	const output = Object.assign(new PassThrough(), { columns: 60, rows: 12 });
	output.on("data", (chunk: Buffer) => frames.push(chunk.toString()));
	terminal = await startTerminal({
		url,
		credentials: { kind: "file", path: app.ownerTokenFile },
		input: new PassThrough(),
		output,
		colors: "truecolor",
		// The machine's languages (its system locale by default), here fixed for the book's output.
		locales: ["en-US"],
	});
	await until(() => screen(frames).includes("butter"));
	console.log("5. the terminal shows:");
	for (const line of screen(frames).trim().split("\r\n")) console.log(`   ${line}`);
} else console.log("5. (the terminal client needs Node 26.5.1 or later for its sandbox)");
```

<!-- output: tui -->
```text
5. the terminal shows:
   Groceries
   [x] milk
   [x] eggs
   [ ] bread server
   [ ] butter owner
```

# A主题{#theme lede="A theme is data in a registry; a plugin added while the app runs restyles the page and the terminal in place."}

玛拉想要一个晚上的样子。 一个主题是数据:颜色按角色,一些网络附加,终端复盖. 套件的`Themes`
注册表收集它们;每个用户选择一个黑暗和一个光明的主题，系统首选项选择（决定"看起来
和主题"）。 港口主题是一个插件，它的数据在一个文件中:

<!-- quote: later/harbor/theme.ts -->
```ts
export const harbor: Theme = {
	id: "harbor",
	name: "Harbor",
	mode: "dark",
	colors: {
		accent: "#f2a65a",
		bg: "#12232e",
		fg: "#d8e2e8",
		muted: "#6b8796",
		error: "#e5676b",
		warning: "#e9c46a",
		success: "#7fb685",
	},
	web: { radius: "6px" },
	tui: { muted: "66" },
};
```

有两个方面贡献它，一个用于页面，一个用于终端（注册表是每个主机，所以每种都得到它的
己的贡献）:

<!-- quote: later/harbor/web.ts -->
```ts
import { defineFacet, Themes } from "@todo/app/v1";
import { harbor } from "./theme.ts";

export default defineFacet((_host, self) => self.contribute(Themes, harbor));
```

该插件在开始时不在应用程序的根目录中。 步骤6在一切运行并应用更改时将其复制进来:

<!-- quote: main.ts -->
```ts
await cp(fileURLToPath(new URL("./later/harbor/", import.meta.url)), join(root, "harbor"), { recursive: true });
await until(() => app.plugins.state.value.set);
const added = await app.applyChanges(context);
console.log("6. harbor added, rolled out to:", added.steps.map(({ name }) => name).join(", "));
const scripts = await app.host.get(WebScripts, {}, context);
const shown = scripts.scripts.value;
console.log(
	"   the page's plugins:",
	shown.kind === "built" ? shown.set.plugins.map(({ name }) => name).join(", ") : "(building)",
);
scripts.release();
```

<!-- output: main -->
```text
6. harbor added, rolled out to: server, list, web, tui
   the page's plugins: french, harbor, lists
```

<!-- output: tui -->
```text
   the terminal redraws its title in Harbor's accent: "\u001b[38;2;242;166;90mGroceries"
```

出现在插件根目录中的目录标记插件集已更改（`app.plugins.state.value.set`）;没有任何反应
直到`applyChanges`，它构建了新的插件并将其推出：服务器，列表工作程序，然后是页面和
终端表面。 页面的宿主通过Chord获知了新的脚本集，获取了Harbor的web脚本并加载
它就位;终端用它的终端脚本做了同样的事情，并用Harbor的口音redrew。 与浏览器
喜欢黑暗:

:::figure | The same page after the Harbor plugin was added and applied: no reload, the CSS variables on `:root` changed.
![The page in the Harbor theme](screens/harbor.png)
:::

# 第二个用户{#user lede="A one-line login plugin, a client host of Ada's, and why a host must load before it asks."}

Ada加入了一个名字。 该工具包作为一个方面发送一个短暂的登录（`POST /_chord/login { name }`以`{ kind:
"user", id, name }`，不存储帐户）;API的服务器模块将其导出为应用程序的主体类型:

<!-- quote: src/api/v1/server.ts -->
```ts
/** The kit's ephemeral login: `POST /_chord/login { name }` signs in as `{ kind: "user", id, name }`. */
export const login = ephemeralLoginFacet<TodoPrincipal>();
```

该应用程序将其添加为**单文件插件**，根目录顶部名为`<name>.<kind>.ts`的文件:

<!-- quote: plugins/login.server.ts -->
```ts
// The kit's pick-a-name login, added to the app as a single-file plugin: a server facet, one line.

import { login } from "@todo/app/v1/server";

export default login;
```

第7步做了Ada的页面所做的事情：登录，然后通过链接端点连接她自己的客户端主机
曲奇饼:

<!-- quote: main.ts -->
```ts
const login = await fetch(`${url}/_chord/login`, {
	method: "POST",
	headers: { "content-type": "application/json" },
	body: JSON.stringify({ name: "ada" }),
});
const adaCookie = login.headers.get("set-cookie")!.split(";")[0]!;
const ada = createHost<TodoPrincipal>({ onError: (error) => console.error("ada:", error.kind) });
try {
	ada.hold(Todos, { list: "groceries" }, context);
} catch (error) {
	console.log("7. ada's hold before load:", (error as Error).message);
}
await ada.load([], context);
const socket = new WebSocket(`${url.replace(/^http/, "ws")}/chord`, { headers: { cookie: adaCookie } });
ada.connect(webSocketLink(socket as unknown as WebSocketLike), { principal: { kind: "server" } }, context);
const adas = await ada.get(Todos, { list: "groceries" }, context);
await adas.add("coffee", context);
console.log("   ada is granted:", [...adas.granted], "| her clear:", adas.clear);
// `clear` is given by a tick: TypeScript makes a caller check for it, and a forged call is refused `forbidden` by the worker.
const unchecked = () =>
	// @ts-expect-error `clear` may not be granted
	adas.clear(context);
void unchecked;
await until(() => groceries.items.value.some(({ by }) => by === "ada"));
console.log("   the server's reference sees:", show(groceries.items.value.slice(-1)));
```

<!-- output: main -->
```text
7. ada's hold before load: todo.todos: the host has not loaded; call host.load first (a host with nothing to load calls load([]))
   ada is granted: [] | her clear: undefined
   the server's reference sees: [ ] coffee (ada)
```

## 陷阱：使用前加载

Ada的第一个`hold`一次性抛出：**一个主机在`load`之前服务和绑定任何东西。**在等待之前提出的请求
对于一个没有人开始的发布，所以Chord用`not_ready`（"先调用`host.load`"）拒绝它们；一个没有
它自己的插件调用`load([])`（设计§3）。 `startPage`，启动器和工具包为你做;代码，使
主机本身不能忘记。

Ada被授予什么：她的参考没有`clear`。 打字稿拒绝没有支票的电话（
`@ts-expect-error`），而伪造的将被工人拒绝`forbidden`：参考提供什么是由决定的
提供者的承认，而不是由调用者的代码。
她的todo是她的：`coffee (ada)`。

# 语言{#languages lede="Messages in code, a French plugin, a language chosen live, and a notice each viewer reads in its own language."}

Mara读德语;Ada宁愿读法语。 两者都看同一个列表，由同一个worker服务，所以它的文本
不能为每个人格式化一次：**人们阅读的文本是每个查看器呈现的，从不由服务器呈现**（决定
"应用程序工具包中的消息和语言"）。 一个插件用代码写它的文本一次；语言是贡献；
语言是每个用户的偏好。

## 代码中的消息

Lists插件将其文本保存在一个文件`messages.ts`中，每个呈现导入的方面（以及worker,
下面）:

<!-- quote: plugins/lists/messages.ts -->
```ts
export const messages = defineMessages("todo.lists", {
	en: {
		title: "Groceries",
		placeholder: "Add a todo",
		clearDone: "Clear done",
		open: (n: number) => (n === 1 ? "1 open" : `${n} open`),
		cleared: (by: string) => `${by} cleared the done todos`,
	},
	de: {
		title: "Einkäufe",
		placeholder: "Neues Todo",
		clearDone: "Erledigte entfernen",
		open: (n) => `${n} offen`,
		cleared: (by) => `${by} hat die erledigten Todos entfernt`,
	},
});
```

第一个目录定义了键及其参数类型，英文目录是真理的来源；
德国的一个从它得到它的函数的参数类型，一个丢失的键，一个未知的或一个错误的参数
（`t("open", "3")`）是类型错误，而不是生产中的空白。 命名空间（`todo.lists`）保留了两个插件的`title`
分开。 函数涵盖复数形式和词序;其中的日期和数字通过`formatTime`和
使用正在呈现的区域设置的`formatNumber`。

面板用`useMessages(messages)`渲染，终端屏幕用`scope.messages(messages)`渲染（第四章
和V）：两者都给出一个绑定到主机语言的`t`，并在更改时重新渲染或重绘。 每个方面
渲染器还将插件自己的目录贡献给主机的`Translations`:

<!-- quote: plugins/lists/web.ts -->
```ts
export default defineFacet((_host, self) => {
	self.contribute(Translations, messages.translations);
	self.contribute(Panels, { name: "groceries", Component: TodoList });
});
```

注册表是每个主机，主机从它们那里学习它的插件提供的语言：页面匹配
浏览器的语言在选择一个之前就反对它们。

## 翻译插件

法语来自自己的插件，由从不接触lists插件的人编写。 它的目录是由
列表插件的消息，在构建时擦除的纯类型导入:

<!-- quote: plugins/french/fr.ts -->
```ts
import type { MessagesOf, Translation } from "@todo/app/v1";
import type { messages } from "../lists/messages.ts";

const lists: MessagesOf<typeof messages> = {
	title: "Courses",
	placeholder: "Nouvelle tâche",
	clearDone: "Retirer les tâches faites",
	open: (n) => `${n} à faire`,
	cleared: (by) => `${by} a retiré les tâches faites`,
};

export const french: readonly Translation[] = [{ namespace: "todo.lists", locale: "fr", messages: lists }];
```

它的web和终端方面贡献了该列表，每个列表中的同一行:

<!-- quote: plugins/french/web.ts -->
```ts
export default defineFacet((_host, self) => self.contribute(Translations, french));
```

贡献是一个列表，因此一个插件可以一次翻译应用程序和每个插件。 目录可能是部分的：
缺少键回退到区域设置的基（`pt-BR`到`pt`），然后回退到命名空间的第一个目录，逐个键和
每个回退报告一次（页面的`onError`，类型`messages`）。 一个命名空间和区域设置的两个目录：
首先通过插件名称获胜，另一个报告;用`override: true`贡献的翻译替换了
插件自己的（一个更好的德语）。

## 选择语言

语言是每个用户在服务器上保留的首选项，`LocaleChoice`，每个主体一个，就像主题选择
第六章.在用户选择之前，设备决定：浏览器在页面上的`navigator.languages`，系统区域设置
在终端（启动器的`locales`）中，与目录提供的语言（其他英语）相匹配。 步骤8具有
当终端运行时，所有者选择德语:

<!-- quote: main.ts -->
```ts
const ownerChooses = (locale: string) =>
	app.host.root(async (ctx) => (await ctx.get(LocaleChoice, {})).choose(locale, ctx), context, { principal: OWNER });
await ownerChooses("de");
```

<!-- output: main -->
```text
8. the owner chooses German
   ada's pick: fr
```

<!-- output: tui -->
```text
   the terminal shows:
   Einkäufe
   [x] milk
   [x] eggs
   [ ] bread server
   [ ] butter owner
   [ ] coffee ada
```

业主的每个客户都持有业主的`LocaleChoice`，因此终端一次性使用德语;没有
重新启动。 Ada的选择（法语）是她的，对所有者没有任何改变。 一个页面做同样的事情，也设置`lang`
和`dir`在其根元素（从右到左阿拉伯语或希伯来语，通过应用程序的逻辑CSS属性）。

## 来自服务器的文本

清除已完成的待办事项应该告诉所有清除它们的人。 如果工人写道"owner hat die erledigten Todos
entfernt"，Ada也会读德语。 所以列表的状态携带一个**消息作为数据**，一个键和它的参数,
使用套件的通用架构声明:

<!-- quote: plugins/lists/contract.ts -->
```ts
/** The list's latest notice, as data each viewer renders in its own language; `null` before the first. */
export const Notice = union([MessageSchema, nul()]);
```

商店用`messages.message`编写它，根据英文目录键入，如`t`（`messages.message("cleared",
42)` does not compile), and each viewer renders it with `t.render`:

<!-- quote: plugins/lists/worker.ts -->
```ts
			clear: async ({ by }, ctx) => {
				await self.tx(async (tx) => tx.deleteWhere(items, (item) => eq(item.done, true)), ctx);
				// The key and its parameters, typed against the English catalog: every viewer renders its own text.
				await notices.change((draft) => {
					draft.notice = messages.message("cleared", by);
				}, ctx);
				return null;
			},
```

<!-- output: main -->
```text
   the notice: { namespace: 'todo.lists', key: 'cleared', params: [ 'owner' ] }
   the server renders it: owner cleared the done todos
```

<!-- output: tui -->
```text
   the terminal renders it: owner hat die erledigten Todos entfernt
```

参数是纯数据（字符串，数字，ISO日期），因此消息像任何状态一样交叉链接。 跨越一个链接
成员是通用模式，因此`t.render`在运行时检查命名空间和键：另一个的消息
命名空间或密钥目录不再显示密钥，报告。 从未翻译过：模型的提示和
答案，日志行，错误代码。

## 陷阱：平原`t`

服务器的`messages.render(…)`打印英文。 **普通的`t`没有自己的语言：**在渲染中
使用正在呈现的语言（一个消息函数调用另一个插件的`t`，`formatTime`），在一个插件之外
第一个目录。 这对于服务器，测试或日志行来说是正确的，并且在组件中是错误的：页面或终端
使用绑定到主机语言的`useMessages(t)`或`scope.messages(t)`渲染。 没有模块范围的电流
语言，因为一个进程运行许多主机，一个服务器为许多人呈现。

在页面上，`screenshots.ts`让所有者选择法语并清除已完成的待办事项，而待办事项是半键入的:

<!-- quote: screenshots.ts -->
```ts
	await app.host.root(
		async (ctx) => {
			await (await ctx.get(LocaleChoice, {})).choose("fr", ctx);
			const todos = await ctx.get(Todos, { list: "groceries" });
			await todos.clear?.(ctx);
		},
		context,
		{ principal: { kind: "owner" } },
	);
```

<!-- output: screenshots -->
```text
wrote docs/tutorial/screens/french.png
after choosing French: lang="fr", "oat mi" still typed
the page did not reload: true
```

:::figure | The page after the owner chose French: the lists plugin's texts from the French plugin, the notice rendered from its key, the half-typed "oat mi" kept; no reload.
![The page in French](screens/french.png)
:::

# 更改代码{#reload lede="An edit while Ada is connected: the watcher marks, applyChanges rolls out, every object takes its fate."}

Ada用空格键入"tea"，空白的todo应该像空的一样被拒绝。 修复是列表中的一行
插件的worker facet：视图在商店看到它之前修剪文本。 步骤9在正在运行的应用程序中进行编辑
插件的副本，如编辑器或Agent，并应用它:

<!-- quote: main.ts -->
```ts
const BEFORE = "add: (text: string, ctx: Ctx) => store.add({ text, by }, ctx),";
const AFTER = "add: (text: string, ctx: Ctx) => store.add({ text: text.trim(), by }, ctx),";
const workerFile = join(root, "lists", "worker.ts");
await writeFile(workerFile, (await readFile(workerFile, "utf8")).replace(BEFORE, AFTER));
await until(() => app.plugins.state.value.dirty.includes("lists"));
const applied = await app.applyChanges(context);
console.log("9. lists changed, rolled out to:", applied.steps.map(({ name }) => name).join(", "));
for (const host of applied.steps.find(({ name }) => name === "list")!.hosts) {
	const fates = host.kind === "reloaded" ? host.report.objects.map(({ object, kind }) => `${object} ${kind}`) : [];
	console.log(`   on ${host.host}:`, [...new Set(fates)].join(", "));
}
await adas.add("  tea  ", context);
await until(() => groceries.items.value.at(-1)?.text === "tea");
console.log("   ada adds '  tea  ':", show(groceries.items.value.slice(-1)));
const refused = await adas.add(" ", context).then(
	() => "added",
	(error: ChordError) => ({ code: error.code, reason: error.reason }),
);
console.log("   ada adds ' ':", refused);
```

<!-- output: main -->
```text
9. lists changed, rolled out to: server, list, web, tui
   on list|groceries: todo.store restarted, todo.todos(groceries) restarted
   ada adds '  tea  ': [ ] tea (ada)
   ada adds ' ': { code: 'invalid', reason: 'args' }
```

当文件更改时，观察者标记`lists`脏;`applyChanges`重建它（每个方面一个esbuild调用）
然后一个一个地把它推出来。 在每个主机上，Chord阶段新代码（它根据记录运行新工厂
`self`看看他们声明的内容），一步提交它，并给出改变的插件的每个对象它的**命运**
（设计§21）:

| 对象 | 命运 |
| --- | --- |
| 生活 | **重新启动**：运行调用在旧代码上完成，新调用等待新代码，相同的文档和表 |
| 不活（失败，停放，激活） | **在新代码上重试** |
| 它的新代码等待依赖项 | **停放**直到依赖项是活的 |
| 它的类型被删除 | **结束**;它的持有者等待，直到东西再次服务它 |

商店和视图都是活的，所以都**重新启动**。 列表的worker上的序列:

1. 旧的尝试保持开放：已经在旧代码上运行的调用完成，他们使用的每个调用也是如此
   他们的`ctx`（**旧工作**：视图的运行`add`到达商店的旧尝试，从不等待新的
   一个）。 现在到达的电话是新的工作：他们在门口等待。
2. 每个旧的尝试被密封，一旦它的电话耗尽和请求它的新工厂在分期准备好（
   view的新代码需要商店，其旧的尝试仍然为它服务）。 这需要和正在运行的电话一样长的时间，在
   大多数`reloadDrainTimeout`（5s）;一个仍然在运行的呼叫被切断。
3. 新的尝试运行它的工厂，它的实时查询再次运行（与第一次激活时的读取相同），并且它
   生效：门打开，引用按名称移动到其成员，每个成员都有一个最后一个值的帧。

Ada的引用保留了`live`，而旧代码耗尽，显示了`loading`一会儿，然后是新代码的值;
她的下一个添加被修剪。 长时间的工作不属于一个方法：一个比drain绑定更长的调用在一个
重新加载，所以它进入一个工作。

Ada的空白todo现在修剪后是空的，所以商店拒绝了它与
`invalid("args", …)`（第二章）：她的客户得到了`{ code: "invalid", reason: "args" }`，Chord自己的错误，这
越过工人的链接和服务器的原样。 如果编辑破坏了插件，这个插件就会保留它的旧代码
报告将命名错误。

一个改变形状的合同需要一个新的`version`；当提供者映射他们的版本时，旧的消费者继续工作
（`accepts`），否则他们用`contract_mismatch`等待，直到他们重新加载。 更改的存储文档或表
形状颠簸自己的版本与迁移。 合同版本保护呼叫者，存储版本保护数据。

## 在页面上

一个web方面的编辑也适用于地方：页面获取一个更改的脚本并重新加载它的主机，没有
页面重新加载。 `screenshots.ts`将打开的待办事项的计数添加到面板（`t("open", n)`，在页面的语言），而半
todo被键入:

<!-- quote: screenshots.ts -->
```ts
const BEFORE = `h(
			"ul",`;
```

<!-- output: screenshots -->
```text
wrote docs/tutorial/screens/page.png
wrote docs/tutorial/screens/harbor.png
wrote docs/tutorial/screens/edited.png
typed "oat mi"; after the edit: "oat mi"
the page did not reload: true
```

:::figure | After the edit of the web facet, applied in place: the count appears, and the half-typed "oat mi" is still in the box: the page kept it under its key while React mounted the new component.
![The page after the edit](screens/edited.png)
:::

页面没有重新加载，并且更改的插件组件之外的所有内容都保持其状态。 更改的面板
它本身是新的代码：它的组件是一个新的函数，它的反应重新安装，所以它自己的`useState`将重新开始
（设计§21）。 插件更新（半类型todo，滚动位置）必须存活的是**页面状态**:
`usePageState(key, initial)`将值保存在页面主机的键下，而不是组件中，因此新的
组件找到它;终端的`TuiScope`与`scope.pageState(key, initial)`具有相同的存储。 页面状态为任意
值，从未发送到任何地方，并与页面一起消失。

# 移动列表{#export lede="Export a worker's data while it runs, import it under another address."}

列表的数据是它的worker创建的：它的store和它的文件。 步骤10在其工人时导出杂货清单
将其作为新列表运行并导入:

<!-- quote: main.ts -->
```ts
const archive = join(base, "groceries.tar");
await app.exportData(List({ id: "groceries" }), archive, context);
console.log("10. exported groceries:", (await readFile(archive)).length > 0 ? "an archive" : "nothing");
await app.importData(archive, List({ id: "picnic" }), context);
const picnic = await app.host.get(Todos, { list: "picnic" }, context);
console.log("   imported as picnic:", show(picnic.items.value));
picnic.release();
await app.importData(archive, List({ id: "groceries" }), context).catch((error: Error) => {
	console.log("   importing over groceries:", error.message.replace(base, "…"));
});
```

<!-- output: main -->
```text
10. exported groceries: an archive
   imported as picnic: [ ] bread (server), [ ] butter (owner), [ ] coffee (ada), [ ] tea (ada)
   importing over groceries: importData: list|groceries has data (its worker runs)
```

`exportData`什么都不停止：正在运行的worker在一个一致的点上写入自己的store（store的export持有
它的提交队列，而它读取）和它的文件，作为一个存档与清单命名应用程序。 没有工人在跑步,
服务器获取worker的进程锁并读取存储本身。 `importData`拒绝有数据的地址;
替换列表是删除，然后是导入（决定"应用程序包命名和导出"）。 在
应用程序的索引，如果它有一个，就是应用程序的索引。

# 看到发生了什么{#telemetry lede="One telemetry store on the server, one trace from a click in the browser to a commit on a worker, a span of your own, whom each span was for, and a small viewer for the owner."}

Ada说，在某些晚上从手机中添加todo感觉很慢。 她的todo跨越三个过程：她的页面，
服务器的中继和列表的工作程序。 每个进程的日志行会说每个进程做了什么，但不是哪些行属于
到她的点击，或者时间去了哪里。 Chord记录**遥测**通过pi-telemetry:**span**(a named,timed
带属性的工作），跨度上的**事件**和**度量**（计数器和直方图）。 每个主机都有一个
**适配器**，默认给`createHost({ telemetry })`和NOOP，它决定他们去哪里。 A**承运人**in
每个调用的标头都会命名调用者的跨度，因此由不同进程记录的一个请求的跨度形成一个
**跟踪**（设计§29）。 Mara希望在不阅读SQL的情况下看到它们：一个小的跟踪查看器会很好。 本章
将遥测数据存储在一个地方，从浏览器单击工作程序后，添加一个跨度，每个跨度的名称
例如，从脚本读取存储，并以查看器结束。

## 一个商店，在服务器上

该应用程序通过Chord的商店将其遥测保存在数据目录中的一个SQLite文件中
（`@earendil-works/chord/telemetry-sqlite`），而服务器是唯一写入它的进程。 应用程序的基本代码打开
它为服务器:

<!-- quote: src/telemetry.ts -->
```ts
/** The telemetry store's file in the data directory `dataDir`. */
export function telemetryFile(dataDir: string): string {
	return join(dataDir, "telemetry.sqlite");
}

/** Opens the telemetry store at `file` for this process (its directory made, private, when missing). */
export async function openTelemetry(file: string): Promise<TodoTelemetry> {
	// Spans carry who called what: the data directory is private before the store's first file appears in it.
	await mkdir(dirname(file), { recursive: true, mode: 0o700 });
	const db = await openNodeSqliteDatabase(file);
	const store = await createSqliteTelemetry(db);
	return {
		store,
		close: async () => {
			await store.close();
			await db.close();
		},
	};
}
```

`createSqliteTelemetry`返回一个**记录器**：一个适配器，它将每个已确定的跨度保存在内存中并将它们写入
每秒一批，每个跨行一行，其事件和链接内联，其开始和结束以微秒为单位（a
单调时钟锚定到挂钟，所以一个进程的跨度保持它们的顺序和间距）;度量求和
每个系列和10秒;在同一批次中删除超过七天的行，并且当10,000个跨度等待时，新
那些被丢弃并计数。 录制从不运行SQL。 同一个对象是商店的**read接口**,
`TelemetryStore`(下)。

第1步在服务器前打开商店（第一章），`startTodo`给`startServer`:

<!-- quote: start.ts -->
```ts
			// The store the server writes: its own spans and metrics, and what the workers and recording pages send.
			telemetry: telemetry.store,
```

有了商店，套件就可以完成剩下的工作。 每个列表的工作线程在内存中记录，并将其完成的跨度和度量发送到
服务器每秒一次，通过它已经拥有的链接;没有任何东西告诉工作人员文件在哪里，而工作人员的
entry没有自己的遥测设置:

<!-- quote: worker.ts -->
```ts
startWorker({ api: API, kinds: KINDS, principalAttributes, onError: (error) => console.error("list:", error) });
```

一个页面记录当应用程序要求它，在其web条目:

<!-- quote: src/web/main.ts -->
```ts
	// The page records its clicks and the calls under them, and sends them to the server every few seconds.
	telemetry: true,
```

页面将其完成的跨度保留在内存中，并每三秒发送一次，并在隐藏时立即发送一次（一个选项卡
转走可能不会回来）。 两者都发送到套件在服务器上服务的对象，`WorkerTelemetry`和
`PageTelemetry`，其`ingest(batch)`将span传递给store;它的调用没有记录自己的span，或者每个span
batch会写一个关于自己的span。 Worker是服务器自己的孩子：它的批处理按原样编写,
标有其宿主。 一个页面是任何人的：登录和链接的限制适用于任何调用，服务器检查
一切（下一节）。

## 来自浏览器的一个跟踪

列表插件的面板开始了一个跟踪Ada的点击开始：在它的形式的`submit`，页面主机的根跨度
下面有一个电话:

<!-- quote: plugins/lists/web.ts -->
```ts
		// The click is a trace of its own: a root span of the page, the call to the list's worker under it.
		const trace = { name: "page.add", attributes: { chars: text.length } };
		void host.root((ctx) => todos.add(text, ctx), context, { trace }).catch(() => {});
```

`host.root(fn, context, { trace })`在主机的适配器的新根跨度中运行`fn`，`ctx.telemetry`该跨度，因此
`add`的调用在它下面启动它的`chord.call`，并将span的载波放在调用的头中（`useHost`给出了一个
组件其页面的主机）。 如果没有录音适配器，它什么也不会启动。 `screenshots.ts`有所有者登录
到铬的真实页面（应用程序的页面从第四章，现在在港口和法语），输入蜂蜜和提交,
然后再次提交，没有键入任何内容:

<!-- quote: screenshots.ts -->
```ts
	await browser.type("honey");
	await shoot("click-before.png");
	const submit = "document.querySelector('.lists-panel form').requestSubmit()";
	await browser.evaluate(submit);
```

<!-- output: screenshots -->
```text
wrote docs/tutorial/screens/click-before.png
wrote docs/tutorial/screens/click-after.png
```

:::figure wide | The click, on the real page: honey typed (left), then submitted (right). The list shows honey once the worker's store committed it and its live query reached the page; the page has recorded `page.add` and the `chord.call` under it, and sends them to the server within three seconds.
<div style="display: flex; gap: 1rem; align-items: flex-start"><img src="screens/click-before.png" alt="The page with honey typed" style="width: 50%; min-width: 0"><img src="screens/click-after.png" alt="The page after the click: honey in the list" style="width: 50%; min-width: 0"></div>
:::

然后它读取商店，直到工人的两次点击的跨度都在那里，并用pi-telemetry打印蜂蜜的痕迹
`renderTrace`（id和时间长度被屏蔽，每次运行都不同），并打开所有者的跟踪查看器（最后一个
节构建它）在相同的跟踪:

<!-- output: screenshots -->
```text
adding honey from the page:
   page.add chord.host="browser" chars=5 chord.principal="owner"
     chord.call chord.host="browser" type="todo.todos" member="add" object="todo.todos(groceries)" address.kind="list" outcome="ok" chord.principal="owner"
       chord.relay chord.host="server" type="todo.todos" member="#0" upstream.kind="list" outcome="ok"
         chord.method chord.host="list|groceries" type="todo.todos" member="add" object="todo.todos(groceries)" principal.kind="owner" chord.principal="owner" outcome="ok"
           chord.method chord.host="list|groceries" type="todo.store" member="add" object="todo.store" principal.kind="worker" chord.principal="worker:list|groceries" outcome="ok"
             · chord.commit documents=0 ops=0 rows=1 duration=<ms>
             todos.validate chord.host="list|groceries" chars=5
```

:::figure wide | The same trace in the owner's trace viewer at `/traces`, in the Harbor theme: the tree `renderTrace` printed above, each span with the host that recorded it (`browser`, `server`, `list|groceries`) and its length as a bar on the trace's time line, all written by the server. Starts are stored to the microsecond, so even bars of a fraction of a millisecond line up. On the left the newest traces: the refused click in red, each with whom it was for; the rest the app's own work (relays, activations, HTTP requests).
![The trace viewer with the click's trace](screens/traces.png)
:::

三个进程记录了这六个span，服务器将它们全部写入。 每个span都说是哪个主机记录的:
`chord.host`是主机的地址密钥（`server`，`list|groceries`），`browser`是页面发送的内容。 页面
记录了`page.add`和`chord.call`，消费者的呼叫直到其回复。 服务器记录了`chord.relay`:it
在不知道成员名称的情况下将调用转发给列表的worker（`#0`是方法的索引）。 工人记录
其余的：`chord.method`为所有者的`Todos`视图，然后是视图对商店的调用，这也是一个方法跨度,
由`worker`，因为商店作为其主机（第二章）。 提交是其事务运行的跨度上的事件
下，渲染器在其子级之前打印span的事件。 它计算它改变的文件，他们的行动和
表行其写入更改：存储将todos保留在表中，因此一行而没有文档。 `chord.principal`
说跨度是给谁的（下图）。

:::sequence animate | One click, one trace: each process starts its spans with its own adapter, the carrier in each call's header names the parent span on the other side, and the page and the worker send their spans to the server, which writes them.
actor page "page" "browser"
actor server "server" "the store"
actor worker "list|groceries" "worker"
page -> page: page.add, chord.call
page => server: call add, carrier of chord.call
server -> server: chord.relay
server => worker: call #0, carrier of chord.relay
worker -> worker: chord.method ×2, todos.validate, commit
worker --> server: reply
server --> page: reply
worker => server: ingest: its spans (every second)
page => server: ingest: its spans (every 3 s, or hidden)
:::

载体是`call`和`hold`标头的字段，最多8个键，每个键最多256个字符。 接收器
用它自己的适配器读取它；一个不存在或格式错误的适配器会给出一个新的根，永远不会出错。 使用NOOP适配器
没有注入任何东西，也没有跨度开始：一个跨度站点花费一个检查（§30）。

页面发送的内容，服务器将其视为不受信任。 批处理由其模式检查：最多100个跨距，每个字段
有界（名称128个字符，最多256个字符的32个属性，16个事件，8个链接，一个500个字符的错误
消息），ids可打印的ASCII和任何地方没有控制字符;它之外的批处理被拒绝整个。 一页的跨度
id是`browser:<its host's incarnation>:<n>`，服务器只需要id、trace和parent携带
调用页面自己的前缀：一个页面既不能写入另一个发送者的跟踪，也不能作为服务器跨度，
存储永远不会替换存储的跨度。 一个页面每分钟可以发送1200个跨距；超过这些跨距被删除并计算在内
`ingest`的回答。 服务器标记每个跨距`chord.host: browser`，并用它来的链接的主体标记它
结束，删除页面自己的`chord.*`属性：页面所说的关于自身的内容毫无意义。

跟踪保持点击，没有别的。 服务于许多请求的工作是它自己的跟踪，**链接**到
首先需要它：一个worker的start（`chord.resolve`），一个object的activation（`chord.activate`）。 链接是对
另一个跟踪的跨度;渲染器打印它，从不跟随它。

## Trap：一个trace从span开始的地方开始

面板在点击（`useHold`）之前引用了`Todos`，在`BACKGROUND_CONTEXT`下，该引用是
在页面的任何痕迹中：**没有记录跨度的上下文不记录任何内容。**它的持有是共享工作（页面的
对同一列表的其他引用也使用它），它自己的`chord.hold`根，当有
一个;但是在这样的上下文下进行的调用开始没有`chord.call`并且发送没有载波，并且提供者的`chord.method`
成为它自己的跟踪的根（服务器对页面保持的中继是一个：`chord.relay`与`member="hold"`）。 所以
服务器在步骤2中的调用：在worker上，每个都是一个根`chord.method`。 在工作开始的地方开始一个跨度，一个
单击处理程序或作业(`host.root(fn, context, { trace })`)，并向下传递其`ctx`。 该套件的HTTP组件做
这对于每个请求：一个`chord.http`跨度（方法，路由模式，状态），其下有路由的`ctx`。 第十一步
从命令行添加蜂蜜，如步骤3所做的;请求是跟踪的根，服务器对worker的调用
它（它对列表的持有是共享工作：它自己的根，链接到请求）:

<!-- output: main -->
```text
11. adding honey from the command line:
   chord.http chord.host="server" method="POST" route="POST /api/lists/:list" status=200
     chord.call chord.host="server" type="todo.todos" member="add" object="todo.todos(groceries)" address.kind="list" chord.principal="owner" outcome="ok"
       chord.method chord.host="list|groceries" type="todo.todos" member="add" object="todo.todos(groceries)" principal.kind="owner" chord.principal="owner" outcome="ok"
         chord.method chord.host="list|groceries" type="todo.store" member="add" object="todo.store" principal.kind="worker" chord.principal="worker:list|groceries" outcome="ok"
           · chord.commit documents=0 ops=0 rows=1 duration=<ms>
           todos.validate chord.host="list|groceries" chars=5
```

## 你自己的跨度

商店的`add`在自己的范围内检查文本:

<!-- quote: plugins/lists/worker.ts -->
```ts
				await ctx.trace("todos.validate", { chars: text.length }, async () => {
					// Refused as Chord refuses arguments that fail their schema: the caller gets `invalid/args`.
					if (text === "") throw invalid("args", "a todo needs text");
				});
```

`ctx.trace(name, attributes, fn)`启动方法span的子项，并给`fn`一个子项`ctx`
principal和`get`，因此内部调用在其下是父项，并将其主机命名为Chord的span。 这是最后一个
以上两条线路：`todos.validate chord.host="list|groceries" chars=5`。 它的属性是小的，平坦的值;
待办事项的文本是数据，并且远离遥测，它的长度就足够了。 当`fn`抛出时，span失败，错误
通过，因为它是：调用者仍然得到`invalid/args`。 这样小的支票不需要自己的跨度；
查找，模型请求或文件读取。

## 一个跨度是为了谁

方法和调用跨度记录它们的对象：默认情况下`chord.principal`，主体的密钥（其规范
JSON）。 一个应用程序可以通过一个钩子来记录其他属性，每个主机都需要（`principalAttributes`）：todo
应用程序会记录一个短密钥，对于用户来说，还会记录她登录时使用的名称:

<!-- quote: src/principals.ts -->
```ts
export function principalAttributes(principal: TodoPrincipal): Readonly<Record<string, string>> {
	let attributes = recorded.get(principal);
	if (attributes === undefined) {
		attributes =
			principal.kind === "user"
				? { "chord.principal": `user:${principal.id}`, "user.name": principal.name }
				: { "chord.principal": principal.kind === "worker" ? `worker:${principal.list}` : principal.kind };
		recorded.set(principal, attributes);
	}
	return attributes;
}
```

Chord为它用主体记录的每个跨度调用钩子，所以它必须是同步的和廉价的;任何缓存都是
钩子自己的（这里是一个`WeakMap`的主体：一个链接在其所有调用上标记一个主体对象）。 `startTodo`给
它到服务器（`principalAttributes`旁边的`telemetry`）和worker到`startWorker`的入口（上图）：每个主机
有自己的，相同的功能。 服务器还用它标记一个页面的跨度，为链接的主体标记批处理
过来了：上面的`page.add`是所有者的，只记录钩子返回的东西，从不记录其他应用程序数据，
属性是为了所有者的眼睛：商店就像下面的查看器一样，是所有者的。

## 阅读

商店通过`TelemetryStore`读取，pi-telemetry的读取接口仿照Jaeger的：`findTraces`（完成
跟踪，最新的第一个，通过它们的第一个跨度的名称，属性，错误或时间窗口过滤，由光标分页）,
`getTrace(id)`和`findMetrics`（度量的行，每个系列一个，10秒，包括计数、总和、最小值和最大值）。
`trace.ts`是一个数据目录的脚本，应用程序是否运行。 它打开与Chord的只读存储文件,
`openTelemetryStore`（`@earendil-works/chord/telemetry-sqlite/node`），它只实现了读接口和
打开SQLite只读：它从不写入服务器写入的文件，从不创建或迁移它，并拒绝文件
没有商店或其他版本的商店。

<!-- quote: trace.ts -->
```ts
// The shared file, read-only: the app's processes may be writing it meanwhile.
const store = await openTelemetryStore(telemetryFile(dataDir));
try {
	if (id !== undefined) {
		const trace = await store.getTrace(id);
		console.log(trace === undefined ? `no trace ${id}` : renderTrace(trace.spans));
	} else {
		// Complete traces, newest first; a trace's first span (its root, by start time) names it, and the app's
		// `principalAttributes` hook named whom each span was for.
		const attributes = values.principal === undefined ? undefined : { "chord.principal": values.principal };
		const { traces } = await store.findTraces({ name: values.name, attributes, limit: 10 });
		for (const { traceId, spans } of traces) {
			const start = Math.min(...spans.map((span) => span.startedMs));
			const length = Math.max(...spans.map((span) => span.endedMs)) - start;
			const failed = spans.some((span) => span.status.status === "error") ? "  error" : "";
			console.log(`${traceId}  ${spans[0]!.name}  ${spans.length} spans  ${length.toFixed(2)} ms${failed}`);
		}
		// Metrics are stored per series and 10 s: a series is one set of attributes, here the direction.
		for (const direction of ["sent", "received"]) {
			const rows = await store.findMetrics({ name: "chord.link.bytes", attributes: { direction } });
			const bytes = rows.reduce((sum, row) => sum + row.sum, 0);
			const messages = rows.reduce((sum, row) => sum + row.count, 0);
			console.log(`chord.link.bytes ${direction}: ${bytes} bytes in ${messages} messages`);
		}
	}
```

当应用程序运行时，`screenshots.ts`从自己的进程运行两次：最新的`page.add`跟踪一个跨度
对于所有者，然后通过其id（id，长度和计数屏蔽）拒绝点击:

<!-- output: screenshots -->
```text
trace.ts <data directory> --name page.add --principal owner:
   <id>  page.add  6 spans  <ms>  error
   <id>  page.add  6 spans  <ms>
   chord.link.bytes sent: <n> bytes in <n> messages
   chord.link.bytes received: <n> bytes in <n> messages
trace.ts <data directory> <the refused one's id>:
   page.add chord.host="browser" chars=0 chord.principal="owner" error trace_failed: a todo needs text
     chord.call chord.host="browser" type="todo.todos" member="add" object="todo.todos(groceries)" address.kind="list" outcome="error" chord.principal="owner" error call_failed: a todo needs text
       chord.relay chord.host="server" type="todo.todos" member="#0" upstream.kind="list" outcome="error" error relay_failed: a todo needs text
         chord.method chord.host="list|groceries" type="todo.todos" member="add" object="todo.todos(groceries)" principal.kind="owner" chord.principal="owner" outcome="error" error method_failed: a todo needs text
           chord.method chord.host="list|groceries" type="todo.store" member="add" object="todo.store" principal.kind="worker" chord.principal="worker:list|groceries" outcome="error" error method_failed: a todo needs text
             todos.validate chord.host="list|groceries" chars=0 error trace_failed: a todo needs text
```

跟踪的id是它的根跨度。拒绝的添加在其路径的每个跨度上失败，每个跨度都有一个固定的类别
（`trace_failed`，`call_failed`，`relay_failed`，`method_failed`）和消息剪切为500个字符;取消的呼叫
不是错误。 它没有提交：没有写任何东西。 `chord.link.bytes`统计服务器的编码消息
和工人的链接（一个页面不发送任何指标），每条消息一次发送到哪里，一次接收到哪里。
一个度量没有id，只有值很少的属性（`direction`），所以它的系列很少。 度量的当前10
只有当秒结束或进程关闭时，才会发送和写入秒。

## 跟踪查看器

两半使查看器：读取商店的服务器上的路由，以及显示他们回答的内容的页面。 服务器
应用程序的代码要么是启动脚本，要么是插件，而路由来自插件（第三章），所以路由是
小插件，`plugins/traces/`。 它的服务器方面提供一个主机生存期对象，它打开存储的文件
只读作为一个本地和贡献的路线，当它是活的:

<!-- quote: plugins/traces/server.ts -->
```ts
	host.serve(Traces, (_params, self) => {
		const info = self.get(AppInfo, {});
		// The server records to the same file with its own recorder; this object only reads it.
		const telemetry = self.open(
			async () => openTelemetryStore(telemetryFile(info.dataDir.value)),
			(store) => store.close(),
		);
		self.contribute(Http, {
			routes: {
				"GET /api/traces": async (request, ctx) => {
					ownerOnly(ctx);
					// `?principal=user:u1`: the traces with a span for that principal (`principalAttributes`).
					const principal = request.query.get("principal");
					const attributes = principal === null ? undefined : { "chord.principal": principal };
					const { traces } = await telemetry.value.findTraces({ limit: RECENT, attributes });
					return { kind: "json", value: traces.map(({ traceId, spans }) => summaryOf(traceId, spans)) };
				},
				"GET /api/traces/:id": async (request, ctx) => {
					ownerOnly(ctx);
					const trace = await telemetry.value.getTrace(request.params.id!);
					if (trace === undefined) return { kind: "error", status: 404 };
					return { kind: "json", value: { id: trace.traceId, spans: rowsOf(clamped(trace.spans)) } };
				},
			},
		});
		return {};
	});
```

该工具包为插件提供了服务器的进程值作为对象：`AppInfo`命名数据目录，API的服务器
模块用`telemetryFile`和Chord的`openTelemetryStore`重新导出它。 `self.open`声明一个native，打开一次
`AppInfo`是活的，当对象结束时关闭;插件的重新加载重新启动对象并重新打开文件。
当一个对象的寿命与它的主机一样长时，它可能会做出贡献（`local`，空params；决定R21）。 谁叫的名字
什么，所以只有所有者阅读它们:

<!-- quote: plugins/traces/server.ts -->
```ts
function ownerOnly(ctx: Ctx): void {
	if (ctx.principal?.kind !== "owner") throw forbidden("the traces are the owner's");
}
```

路由的主体仅在公共路由上是`undefined`，而这些路由不是；登录成员得到403。 名单
筛选跟踪对象（`?principal=`），并显示每个跟踪对象的用户名或主键。 `rowsOf`
命令跟踪的跨度作为一棵树，父母在他们的孩子之前，每行的主机它的跨度的`chord.host`，并旋转
属性，事件和链接到文本。 一个页面的跨度承载着页面的时钟，它可能会以秒为单位关闭。
服务器的，所以页面的一个跨度可以显示在它下面的服务器跨度之后开始。 在绘制之前，`clamped`移动
跟踪的页面跨度是将每个服务器跨度放在其内部的页面跨度下的最小量
（`plugins/traces/clock.ts`，自带测试）:

<!-- quote: plugins/traces/clock.ts -->
```ts
export function clamped(spans: readonly StoredSpan[]): readonly StoredSpan[] {
	const skew = skewOf(spans);
	if (skew === 0) return spans;
	return spans.map((span) =>
		hostOf(span) === "browser" ? { ...span, startedMs: span.startedMs + skew, endedMs: span.endedMs + skew } : span,
	);
}
```

该页面是应用程序在第二个路径上自己的页面：`start.ts`在`/`和`/traces`（第一章）以及web上提供服务
条目按路径选择查看器:

<!-- quote: src/web/main.ts -->
```ts
	// The page's one other path (`start.ts` serves the page at `/` and `/traces`).
	if (location.pathname === "/traces") return h("main", { className: "wide" }, h("h1", null, "Todo"), h(TraceViewer));
```

`TraceViewer`(`src/web/traces.ts`)获取URL片段中选择的列表和跟踪，并绘制每个跨度
它的主机名称，它作为跟踪时间线上的一个条的长度，它的属性和事件，一个失败的跨度在
主题的错误颜色和每个链接作为它引用的id，永远不会被提取。 酒吧是用内联定位的
样式，页面的CSP只允许，因为React通过DOM设置它们:

<!-- quote: src/web/traces.ts -->
```ts
	const bar = {
		left: `${(row.offsetMs / total) * 100}%`,
		width: `${Math.max((row.durationMs / total) * 100, 0.5)}%`,
	};
```

两次点击后，`screenshots.ts`打开了honey's trace上的查看器（"One trace from the browser"中的图）,
然后在其过滤器中键入`user:u1`:

<!-- quote: screenshots.ts -->
```ts
	await browser.open(`${origin}/traces#${encodeURIComponent(trace.traceId)}`);
	await browser.wait("document.querySelectorAll('.traces-tree li').length === 6");
	await shoot("traces.png");
```

<!-- output: screenshots -->
```text
wrote docs/tutorial/screens/traces.png
the viewer shows page.add: 6 spans on 3 hosts
wrote docs/tutorial/screens/traces-ada.png
the viewer for user:u1 lists chord.method for ada
```

:::figure wide | The traces for Ada (`user:u1`): the coffee `screenshots.ts` adds at its start as her (a root of the server acting as her), recorded by the list's worker; the app's hook named her `ada`.
![The trace viewer filtered by principal](screens/traces-ada.png)
:::

该列表主要是应用程序自己的工作：每个HTTP请求，中继保持和激活都是它自己的跟踪，如
上面的陷阱说。 真正的查看器也会按名称（`findTraces({ name })`）或错误（`errors: true`）进行过滤，两者都是
其中读取接口有;这一个是大约330行TypeScript在三个文件和20的CSS，在Chord的
只读存储。

# 测试一个插件{#testing lede="testPlugin builds a plugin as production does and loads it alone on a host of its own."}

上面的步骤测试整个应用程序。 大多数规则在一个插件上检查得更快。 `testPlugin`将插件构建为
生产构建它（相同的esbuild调用，API的导入检查），使用应用程序的真实API模块和
将其加载到具有内存存储的新主机上，此处位于列表的地址，以便它可以为`Todos`提供服务:

<!-- quote: plugins/lists/worker.test.ts -->
```ts
	let t: TestedPlugin<v1.TodoPrincipal>;
	beforeEach(async () => {
		t = await testPlugin<v1.TodoPrincipal>(
			fileURLToPath(new URL("./", import.meta.url)),
			{
				kind: "worker",
				api: { name: "@todo/app", versions: ["v1"] },
				modules: { "@todo/app/v1": v1 },
				address: v1.List({ id: "groceries" }),
				principal: { kind: "worker", list: "list|groceries" },
			},
			context,
		);
	});
	afterEach(() => t.close(context));
```

每个测试使用`t.root`将代码作为其选择的主体运行:

<!-- quote: plugins/lists/worker.test.ts -->
```ts
	it("lets the owner clear the done todos", async () => {
		await t.root(
			async (ctx) => {
				const todos = await ctx.get(Todos, { list: "groceries" });
				const { clear } = todos;
				if (clear === undefined) throw new Error("the owner is granted clear");
				await todos.add("milk", ctx);
				await todos.add("eggs", ctx);
				await todos.tick({ id: 1, done: true }, ctx);
				await clear(ctx);
				expect(todos.items.value.map(({ text }) => text)).toEqual(["eggs"]);
				expect(todos.notice.value).toEqual({ namespace: "todo.lists", key: "cleared", params: ["owner"] });
			},
			context,
			{ principal: OWNER },
		);
		expect(t.unserved()).toEqual([]);
```

插件使用的和没有插件的测试服务将等待未绑定;`t.unserved()`列出了这些名称，因此测试
知道要添加哪些存根方面。 它有助于没有人服务的注册表被收集（`t.contributions(R)`）。
像任何测试一样运行它:

```sh
node ../../node_modules/vitest/dist/cli.js --run test/examples/61-tutorial/plugins/lists/worker.test.ts
```

测试通过其包名导入API，并从插件自己的`contract.ts`导入`Todos`，就像方面一样:

<!-- quote: plugins/lists/worker.test.ts -->
```ts
import * as v1 from "@todo/app/v1";
```

<!-- quote: plugins/lists/worker.test.ts -->
```ts
import { Todos } from "./contract.ts";
```

两者都解决了，因为API是一个工作区包npm链接（第一章）;插件的构建捆绑了自己的
`contract.ts`和两个绑定，因为合同是数据（相同的名称，版本和模式）。 第三次测试检查
第二章的拒绝:

<!-- quote: plugins/lists/worker.test.ts -->
```ts
				const refused = await todos.add("", ctx).catch((error: ChordError) => error);
				expect(refused).toMatchObject({ code: "invalid", reason: "args" });
```

# 编写p2插件{#p2 lede="What is different in p2, and one small plugin: a tool for the agent and a chip for the people."}

p2，编码Agent的服务器及其网页和终端，在ChordV2上运行，但不在应用工具包上运行。 它比
该套件并保持自己的决定：自己的数据目录和SQLite文件，自己的登录，设备和共享,
自己的页面和终端捆绑包。 它直接使用Chord的组件：`createHost`与p2的主体,
`createWorkers`为每个会话一个工作人员，`createPlugins`查找，构建，观看和推出其插件。 什么a
插件作者看到的是相同的模型：合同，工厂，注册表，每个主机类型的方面。

|  | Todo应用程序(套件) | p2 |
| --- | --- | --- |
| 宿主种类 | `Server`, `List({ id })` | `Server`, `Session({ id })` (`serverHost`, `sessionHost`) |
| 校长 | 服务器，工作人员，所有者，用户 | `owner`（带`access`），`guest`（带`sessions`和`revision`），`worker`，`server`，`host` |
| 空气污染指数 | `@todo/app/v1`, `/server`, `/web`, `/tui` | `@p2/app/v1`(浏览器安全),`/node`(服务器和工作者),`/server`,`/worker`,`/web`,`/tui` |
| 其他主机包 | 为web做出反应 | pi-ai,pi-durable,pi-schema,pi-env,pi-tui,`ws`,`yaml`:插件直接导入它们 |
| 插件 | `plugins/<name>/`，由文件夹命名 | `apps/p2/plugins/<name>/`，由文件夹命名 |
| Chord商店 | 套件的，每个主机：持久化文档和表格 | 无：持久数据是Durable的（有对话的文档）或p2自己的文件 |
| 页面和终端 | 套件表面，`Panels`和`Screens` | p2的捆绑；页面的`Slots`注册表，`useObject`，`useReadable` |
| 应用更改 | `app.applyChanges` | 所有者的重新加载按钮，`apps/p2`中的`npm run reload`，`reload_plugins`工具 |

## Scratchpad插件

该示例为Agent提供了一个`scratch_note`工具，并向所有可能看到会话的人显示会话的注释。
它的合同将每个会话的一个对象放在会话的worker上:

<!-- p2: apps/p2/plugins/scratchpad/contract.ts -->
```ts
export const Scratchpad = remote("p2.scratchpad", {
	version: 1,
	params: { session: param.str() },
	hostAddress: sessionHost,
	state: { notes: arr(str()) },
});
```

Worker facet将笔记保存在worker-wide store（一个空参数的本地对象，如第二章所示）中。 它给
Agent它的工具通过p2的`Extensions`注册表，一个Durable扩展的键控注册表，并提供视图到
谁`canView`会话:

<!-- p2: apps/p2/plugins/scratchpad/worker.ts -->
```ts
const Notes = defineDocument("p2.scratchpad.notes", {
	schema: obj({ items: arr(str()) }),
	version: 1,
	initial: () => ({ items: [] }),
});
```
<!-- p2: apps/p2/plugins/scratchpad/worker.ts -->
```ts
export default defineFacet((host) => {
	host.serve(ScratchpadStore, (_params, self) => {
		const notes = self.document(Notes);
		self.contribute(Extensions, {
			scratchpad: defineExtension({
				name: "scratchpad",
				tools: [
					defineTool({
						name: "scratch_note",
						description:
							"Keep a short note for this session (a decision, an open question). Everyone viewing the session sees the notes.",
						parameters: obj({ text: str({ minLength: 1, maxLength: 500 }) }),
						replay: "unsafe",
						execute: async ({ text }, _api, context) => {
							await notes.change((draft) => {
								draft.items.push(text);
							}, context);
							return {
								output: [{ type: "text" as const, text: `Noted (${notes.value.items.length} in all).` }],
							};
						},
					}),
				],
			}),
		});
		return { notes: self.derive([notes], ([value]) => value.items) };
	});
	host.serve(Scratchpad, ({ session }, principal, self) => {
		if (!canView(principal, session)) throw forbidden("viewers only");
		const store = self.get(ScratchpadStore, {});
		return { notes: self.derive([store.notes], ([notes]) => notes) };
	});
});
```

笔记是内存中的文档：p2不打开Chord存储，因此`persist: true`不可用，笔记最后
只要session的worker。 必须超过它的数据进入Durable文档（p2的聊天模式保持其开关
那样）。 该工具在Durable内部运行，具有Durable `Context`，这是Chord自己的上下文类型，因此商店的
句柄接受它，并等待写入。 页面通过`Slots`获取作曲家栏中的芯片:

<!-- p2: apps/p2/plugins/scratchpad/web.tsx -->
```tsx
function NotesChip() {
	const { session } = useRoute();
	const pad = useObject(Scratchpad, session === undefined ? undefined : { session });
	const notes = useReadable(pad?.notes) ?? [];
	if (notes.length === 0) return null;
	return (
		<span className="chip" title={notes.join("\n")}>
			Notes · {notes.length}
		</span>
	);
}

export default defineFacet((_host, self) => self.contribute(Slots, { "composer:scratchpad": NotesChip }));
```

## 在p2中测试

p2的测试用`testHost`（`test/p2/helpers.ts`）在裸主机上加载刻面，存根他们需要的东西，并到达主机
作为`fixture.client(principal)`内存链接上的任何主体:

<!-- p2: apps/p2/test/p2/scratchpad.test.ts -->
```ts
	it("keeps the agent's notes and shows them to the session's viewers", async () => {
		const extensions = await fixture.host.registry(Extensions, BACKGROUND_CONTEXT);
		const tool = extensions.value.get("scratchpad")!.tools![0]!;
		await tool.execute({ text: "ship on friday" }, undefined as never, BACKGROUND_CONTEXT);
		const pad = await fixture.client(OWNER).get(Scratchpad, { session: "s1" }, BACKGROUND_CONTEXT);
		assert.deepEqual(await until(pad.notes, (notes) => notes?.length === 1), ["ship on friday"]);
	});
```

从`apps/p2`与`node --import ./src/source.ts --test test/p2/scratchpad.test.ts`运行。 将插件加载到运行中
p2与所有者的重新加载按钮或`npm run reload -- scratchpad`;一个新的插件目录由相同的拾取
重新装填。 第二章的陷阱适用于p2的名称：一个服务器方法，它必须作为
服务器运行在服务器自己的根目录（`serverOf(self)().root`）中，而不是通过其调用者的`ctx.get`。

# 陷阱和开放问题{.epilogue lede="The six traps once more, and what in Chord v2 was hard to explain while writing this."}

**陷阱。**使用前加载：主机在`load`之前没有绑定任何东西；没有加载的客户端调用`load([])`。 A
引用就像是谁做的：`ctx.get`作为调用者，`host.get`和本地对象的`self.get`作为主机。
等待您开始的内容：以结束的上下文开始的写入被取消并报告`transaction_cancelled`。 A
watch从当前值开始：读取`handle.value`，然后读取`start`;侦听器仅获取更改。 平原`t`
没有自己的语言：组件和屏幕使用`useMessages(t)`和`scope.messages(t)`渲染。 一个痕迹
从span开始的地方开始：在没有记录span的上下文下工作，它的提供者的span是
自己的根。

**在编写示例时发现，并在Chord中修复。**整数表键被键入`string`（一个剩余的
从TypeBox的开关），所以`tx.update(items, { id }, ...)`与数字失败`tsc`;商店现在使用它。 A
重新加载的web插件失去了自己的反应状态（现在`usePageState`,
第九章），插件的`contract.ts`不能在构建之外导入（API现在是一个工作区包,
第一章），插件无法抛出Chord的`invalid`（Chord导出`invalid`和`forbidden`，第二章），以及一个
表上的实时窗口需要在`self.open`中进行一次性读取，这使得商店在每次重新加载时都会重新启动。
插件（现在`self.query`，一个实时查询Chord运行，第二章和第九章）。

**在编写遥测章节时发现，并在Chord中修复。**`chord.commit`计数文件及其
只有ops，所以写表行的提交报告`documents=0 ops=0`（它现在计算`rows`）。 名为no host的span,
查看器通过SQLite存储的id格式将进程分开（现在每个Chord跨度都带有`chord.host`）。 该
存储保持一个跨度的开始在整个毫秒，所以查看器的酒吧移动最多一个（开始是微秒）
现在，商店的版本2，记录器将其文件迁移到该版本）。 阅读需要一个没有记录的录音机
（`openTelemetryStore`读取只读）。 一个页面无法记录，所以章节的点击是节点中的客户端主机
站在页面（`startPage({ telemetry: true })`现在，它的跨度发送到服务器）。 每个过程都写道
一个文件本身，每个工人告诉它的路径（服务器是商店现在唯一的作家，工人和页面
发送他们的span），而span没有说他们是谁（`principalAttributes`）。

# 应用程序的文件{.appendix}

| 档案 | 种 | 它是什么 |
| --- | --- | --- |
| `src/principals.ts` | 基地 | 主体类型`principalAttributes`（span的用途） |
| `package.json` | 基地 | API作为工作区包`@todo/app`，其`exports` |
| `src/api/v1/index.ts` | 基地，每一种 | `@todo/app/v1`：Chord的部分（带有`invalid`，`forbidden`，`defineMessages`，`Translations`），`defineFacet`，`List` |
| `src/api/v1/server.ts` | 基地，服务器 | `Http`,the ephemeral `login`,`AppInfo`,`telemetryFile`,`openTelemetryStore` |
| `src/api/v1/web.ts` | 基础，网络 | `Panels`, `useHold`, `useHost`, `useMessages`, `usePageState`, `useWatch` |
| `src/api/v1/tui.ts` | 图伊基地 | `Screens` |
| `start.ts`, `worker.ts` | 基地 | `startServer`与遥测存储，`startWorker`，每个与`principalAttributes` |
| `src/telemetry.ts` | 基地 | 数据目录中的遥测存储文件`openTelemetry`（服务器的） |
| `src/web/main.ts`, `src/web/style.css` | 基础，web条目 | `startPage`（录音），面板，查看器在`/traces` |
| `src/web/traces.ts` | 基础，web条目 | 所有者的跟踪查看器 |
| `src/tui/main.ts` | 基地，终端入口 | `startTerminalRuntime`，屏幕 |
| `plugins/lists/` | 插件 | 合同（`Item`，`Notice`，`Todos`），消息（英语，德语），worker（表，存储，视图），服务器（路由），web（面板），tui（屏幕），其测试 |
| `plugins/french/` | 插件 | 法语为列表插件，页面和终端 |
| `plugins/login.server.ts` | 单文件插件 | 套件的短暂登录 |
| `plugins/traces/` | 插件 | 跟踪查看器的路由通过遥测存储（服务器），所有者的唯一;页面的时钟移动到服务器的（`clock.ts`，其测试） |
| `later/harbor/` | 插件，在步骤6中添加 | 页面和终端的港口主题 |
| `main.ts`, `screenshots.ts`, `tutorial.test.ts` | 例子： | 步骤，截图（与页面的跟踪点击），检查 |
| `trace.ts` | 例子： | 数据目录的最新跟踪，一个跟踪，一个度量 |

# 参考{.appendix}

| 打电话 | 章 | 它的作用 |
| --- | --- | --- |
| `startServer<P>({ name, dataDir, root, listen, api, kinds, principal, workers, web, tui, onError }, ctx)` | I | 应用程序的服务器，与套件 |
| `startWorker({ api, kinds, principalAttributes, onError })` | 我，希 | 工人的入口 |
| `app.ownerLink()`, `app.ownerTokenFile` | 一、三 | 所有者的登录、浏览器和本地客户端 |
| `hostKind(name, params)`, `remote(name, { version, params, hostAddress, state, methods, events, ticks })`, `local(name, { version, params, members })` | 二 | 主机种类及合约 |
| `host.serve(Type, factory)`;工厂`self`:`table`,`query`,`derive`,`tx`,`get`,`contribute` | 二 | 物体的部分 |
| `host.root(fn, ctx, { principal })`, `ctx.get(Type, params)` | 二 | 代码外部对象，作为主体 |
| `invalid(reason, message, details?)`, `forbidden(message, details?)` | 二、九 | Chord的错误，由插件抛出 |
| `self.contribute(Http, { routes })` | 三 | 默认情况下拒绝路由 |
| `startPage`, `HostProvider`, `useHold`, `useWatch`, `useRegistry` | 四 | 页面 |
| `startTerminalRuntime`, `TuiScope`, `startTerminal` | V | 终端机 |
| `usePageState(key, initial)`, `scope.pageState(key, initial)` | 四、九 | 状态页面保持跨插件重新加载 |
| `self.contribute(Themes, theme)` | 六 | 一个主题 |
| `ephemeralLoginFacet<P>()`, `host.load([], ctx)`, `host.connect(link, { principal }, ctx)` | 七 | 第二用户的客户端 |
| `defineMessages(namespace, catalogs)`, `t.translations`, `self.contribute(Translations, list)` | 四、五、八 | 插件的消息及其目录 |
| `useMessages(t)`, `scope.messages(t)`, `t.message(key, ...args)`, `t.render(message)`, `MessageSchema` | 四、五、八 | 浏览者语言中的文本，信息作为数据 |
| `MessagesOf<typeof t>`, `LocaleChoice` | 八 | 一个翻译插件，用户的语言 |
| `app.plugins.state`, `app.applyChanges(ctx)` | 六、九 | 标记和推出 |
| `app.exportData(address, path, ctx)`, `app.importData(path, address, ctx)` | X | 移动工作人员的数据 |
| `createSqliteTelemetry(db)`, `startServer({ telemetry, principalAttributes })`, `startPage({ telemetry: true })`, `createHost({ telemetry, principalAttributes })` | 十一 | 服务器上的遥测存储，页面和工作人员发送它们的跨度 |
| `host.root(fn, ctx, { trace })`, `ctx.trace(name, attributes, fn)` | 十一 | 你自己的跨度 |
| `openTelemetryStore(path)`, `store.findTraces({ name, attributes, errors, startMin, startMax, limit, cursor })`, `store.getTrace(id)`, `store.findMetrics({ name, attributes })`, `renderTrace(spans)` | 十一 | 读取跟踪和指标 |
| `AppInfo`, `self.open(open, close)` | 十一 | 数据目录，本机（查看器的存储） |
| `testPlugin(dir, { kind, api, modules, address, principal, stubs }, ctx)` | 十二 | 单独一个插件 |
