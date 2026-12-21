# 编写Chord插件

对于Agent和人编写插件的应用程序建立在ChordV2。 自包含：插件作者需要的一切
在这里。 在示例中，应用程序是"Acme"，它的API包`@acme/app`;将其替换为您的应用程序（其文档名称为
包及其提供的版本）。

## 什么是插件

插件是正在运行的应用程序的一个特性：它为对象（状态加方法）提供服务，并为应用程序的
注册表（路由，面板，工具）。 该应用程序将其加载到其主机上（服务器，其工作人员，浏览器页面，终端
客户端），在编辑时重新加载它，当它被破坏时将其单独留下。 插件只互相交谈
通过对象合同和注册管理机构。

## 布局

一个应用程序的插件根保存**存储库**：它顶部的每个文件夹都是一个（一个文件夹`@scope`保存存储库，如
`node_modules`确实如此）。 存储库是一个插件，或在其`package.json`中列出的几个插件。 插件是一个文件夹
每个主机类型运行一个平面文件:

```text
plugins/stats/                one repository, one plugin (its facet files at the top)
  package.json                { "dependencies": { ... } }       optional: only for dependencies
  server.ts                   the server facet           one file per host kind the app has, each optional:
  worker.ts                   the worker facet           <kind>.ts, .tsx, .js or .mjs; default export: a facet
  web.tsx                     the web (page) facet
  tui.ts                      the terminal client facet
  contract.ts                 contracts every kind may import (data only)
  contract.web.tsx            contracts and tokens for web facets only (`contract.<kind>.ts(x)` by convention)
  *.ts, *.css, assets/        plain files of the plugin

plugins/weather/              one plugin, its facet files in src/ (a top with none of its own)
  package.json  src/server.ts  src/web.tsx  test/

plugins/acme-suite/           several plugins, one package.json
  package.json                { "dependencies": { "zod": "3.23.8" }, "chord": { "plugins": ["polls", "stats"] } }
  polls/server.ts  polls/contract.ts
  stats/server.ts             imports ../polls/contract.ts and ../shared/vote.ts (copies)
  shared/vote.ts              no plugin: any plugin of the root may import it
```

-**它在应用程序中的名称**是它的文件夹在根目录中的路径：`stats`，`weather`，`acme-suite/polls`,
  一个scope文件夹下的`@acme/polls`。 字母，数字，`.`，`_`和`-`的段;其他任何内容都报告
  （"重命名文件夹"）。 重新加载，标记和错误将其命名为。 一个`package.json`的`name`起不到任何作用;你的插件是什么
  它被命名为应用程序的方式（它的文档说如何）。
-**`chord.plugins`**列出存储库的插件文件夹`"chord": { "plugins": ["./notes", "plugins/*",
  "!plugins/draft"] }` (paths, globs and `!` exclusions; `.`是存储库本身;另一个里面列出的文件夹
  列出一个或一个没有facet文件的报告;glob遵循存储库内的链接）。 没有它
  repository是一个插件：它的facet文件在其顶部，其他在`src/`中;两者都没有报告（"没有找到插件：列表
  你的Chord插件。插件"）。 一个自己的`package.json`有`chord.plugins`的根本身就是一个存储库（
  应用程序的内置插件）;一个`package.json`无法读取的报告，并没有列出任何内容。
-**依赖关系：**插件是在其平面文件或其上方最近的`package.json`的插件。
  repository：npm workspaces中的存储库或其自己的文件夹（工作区顶部在`workspaces`中列出它）。 他们
  每个`package.json`安装一次（在工作区的工作区顶部，`workspaces`与npm匹配）,
  因此，共享一个插件共享一个安装;它的编辑（或工作区顶部）要求安装。 `"chord": {
  "external": ["better-sqlite3"] }`在节点平面（本机插件）中保持命名包的外部。 没有一个插件
  它上面的`package.json`没有依赖关系。
-**任何插件之外的根文件**（存储库的`shared/`）都是普通文件：导入一个插件的插件得到一个
  复制，当它改变时重建。 从其他地方链接到根的存储库算作根的存储库。
- 一个**单文件插件**是一个根（一个本身没有存储库）顶部的文件，名为`<name>.<kind>.ts`
  （或`.tsx`，`.js`，`.mjs`）：`hello.server.ts`和`hello.web.tsx`是插件`hello`有两个方面。 非也。
  `package.json`，所以没有依赖关系；它只导入应用程序的API并内联定义其合同。 当它需要
  更多，使其文件夹`hello/`：应用程序将其视为相同的插件。

## 一个方面

```ts
// plugins/stats/worker.ts
import { defineFacet, int, local, str } from "@acme/app/v3";
import { Indexers } from "@acme/app/v3/worker";
import { Notes } from "../notes/contract.ts";

const Stats = local("bob.stats", { version: 1, params: { project: str() }, members: { words: int() } });

export default defineFacet((host, self) => {
	self.contribute(Indexers, { name: "word count" });                 // a registry entry while the plugin is loaded
	host.serve(Stats, ({ project }, self) => {                          // a factory, run per object
		const notes = self.get(Notes, { project });                      // a dependency: Stats waits until Notes is live
		return { words: self.derive([notes.text], ([text]) => text.split(/\s+/).filter(Boolean).length) };
	});
});
```

一个facet只声明（`host.serve`，`self.contribute`，`host.references`），同步。 运行时的一切
发生在对象中：文档和表中的状态，在具有空参数的`local`对象中站立行为（它存在
只要主机）。 名称以插件(`bob.stats`)为前缀。

## 你交给Chord的值

你手中的所有东西Chord都是纯数据（JSON加上字节），你以后永远不会改变：一个状态值，一个
入场的值，引用的参数，方法的参数和结果，条件。 Chord保留你给的对象
它没有复制它，并首先通过身份进行比较：相同的对象是"不变的"。

```ts
// Wrong: one kept object, changed in place. The second decision is the same object: Chord sees no change, the
// person's object is not rebuilt, and nothing reports it.
const decision = { granted: [] as string[] };
admit: (params, principal, self) => self.derive([role], ([r]) => {
	decision.granted.length = 0;
	if (r === "editor") decision.granted.push("edit");
	return allow(decision);
});

// Right: a new value every time.
admit: (params, principal, self) => self.derive([role], ([r]) => allow({ granted: r === "editor" ? ["edit"] : [] }));
```

对于可写：`items.set([...items.value, item])`，从不`items.value.push(item); items.set(items.value)`。
没有冻结值或检查它;一个突变的值根本不会到达。

Id是和任何一样的值：给每种id一个品牌，这样TypeScript就可以把它们区分开来，在电线上或在
商店(`test/examples/101-branded-ids.ts`):

```ts
type WorkspaceId = Brand<string, "workspace">;
const WorkspaceId = str<WorkspaceId>();                    // the same JSON, check and fingerprint as str()
const newWorkspace = () => crypto.randomUUID() as WorkspaceId;   // the one place its values are made
params: { workspace: WorkspaceId, note: NoteId }            // a swapped id in a get, a row or a query: a type error
```

键和条件按品牌检查:`tx.get(rows, { notebook, note })`拒绝两个交换,和
`eq(r.workspace, thing)` 一个事物的 ID，其中包含工作区的归属（条件仅从其列中推断；命名一个
更宽的类型进行比较，因为它：`inArray<ThingId>(r.machine, things)`）。

助手采用`string`或`number`的任何子类型，因此另一个库的id适合它们（Durable的
`int<EntryId>()`）;一个字面的联合（`str<"on" | "off">()`）是你的承诺，而不是检查：`oneOf`检查它。

## 现场显示的表格

桌子没有watch。 为了实时显示其行，拥有它的对象声明了一个具有限制的实时查询:

```ts
host.serve(Store, (_params, self) => {                 // a local type with empty params: it may have tables
	const items = self.table(Items);
	const newest = self.query(items, query(Items).orderBy((i) => i.id, "desc"), 50);
	return { items: newest, add: async (row, ctx) => self.tx(async (tx) => tx.put(items, row), ctx) };
});
```

- Chord在对象上线之前运行它，并在写入表的对象的每个提交中再次运行;观察者得到
  只是改变了什么。 没有这样的表的提交不会运行任何东西。
- 只有对象自己的表，对象尝试的查询固定（从params决定），所需的限制
  （`invalid/args`没有一个）。
- 每个写入提交一个查询，最多`limit`行（对于100行，每个提交多60个字节，观察时80个字节;
  `benchmarks.md`）：一个一秒写几百次的表可能会有问题。 为那些保留一份文件。
- 永远不要读取`self.open`中的表来填充窗口：每次提交后，实时查询都会自动重新运行
  reload的重新启动;`self.open`中的读取是一次性快照。

## 查询其他对象读取

`self.query`是为您自己的windows。 其他对象读取的内容，商店在名称下提供（切片14）:

```ts
// contract: the queries, each with the schema of its arguments (part of the fingerprint)
sessions: queries(SessionRow, { visible: obj({ app: str(), condition: unknown() }), one: obj({ id: str() }) }),

// the table's owner: one builder per listed query; `reads` are the columns the mapping gets
const sessions = self.queries(rows, { map: rowOf, reads: ["id", "title", "state", "lastTouch"] }, {
	visible: ({ app, condition }) => query(Rows).where((s) => eq(s.app, app))      // index by_app (app, lastTouch)
		.whereNode(SessionColumns, condition).orderBy((s) => s.lastTouch, "desc"),
	one: ({ id }) => query(Rows).where((s) => eq(s.id, id)),
});

// any object on the store's host
const store = self.get(SessionsStore, {});
self.liveQuery(store.sessions.visible, args, { first: 50 })     // Watchable<{ rows, more }>; `args` may be a watchable
self.count(store.sessions.visible, args)                        // Watchable<number>: read the rule below first
await store.sessions.visible.page(args, 100, ctx, { after })    // not live: for jobs and scripts
```

-**命名索引。**每个构建器在注释中说，该注释索引其顺序及其条件的选择性部分运行
  上，并得到一个计划测试。 一列上的`inArray`与另一列上的订单一起走顺序的索引：顺序
  首先是`inArray`列。
-**A写出它所改变的名字。**`tx.update(table, key, { lastTouch })`告诉每个读者哪些栏目
  更改：那些依赖于没有一个的人免费跳过，其他人在运行之前询问一个键控探针。 A
  `put`什么也不告诉他们。 触摸是一个`update`。
-**`reads`是一个投影。**映射未列出的列不存在（也是查询顺序或匹配的列
  通过），而它的变化重新运行什么。 `partnerReads`对于连接集的行是相同的。
-**多行的事务在其表上运行读取。**每个提交最多要求八个探测；过去
  它运行。 导入和批量写入每个打开的读取花费一个运行，而不是每行一个探测。
-**读者的论点来自对象激活时存在的内容：**params，references，registry,
  可写的。 读取在本机之前打开并跟随源，因此等待读取的对象不持有本机;
  从一个计算的参数失败对象`broken`，消息中有此规则。
-**计数是准确和昂贵的。**每次运行都会读取每个匹配的行，没有任何限制，每次写入
  表再次运行它，除非它是没有条件列的`update`。 计算键或索引的边界（a
  团队的会议），永远不会落后于热条件列。 加载的行数是免费的：`rows.length`，具有
  "+"而`more`。
-**另一个插件的行：列集。**它的合同声明您可能使用的列（`defineColumns`），其
  表`exposes`它们。 测试`exists(Set, { setColumn: column }, (t) => condition)`，或通过其键连接一行:
  `query(Mine).join(Set, (row) => ({ id: row.session }))`。 表只与集合的键或键相等地匹配
  声明的索引。
-**司机发现，条件决定。**从人员拥有的行（他们的团队，他们的股份）中驱动列表,
  他们创建的）并将其整个条件应用于行指向的内容。 `exists`绝不是选择性的
  列表的一部分：它为一个看到很多行中的很少的人走表。
-**条件由服务器代码**（`compile(Set, condition)`，`whereNode`，`existsNode`）构建。 客户发送
  值（一个应用程序id，一个团队），而不是一个条件。
-**无子字符串过滤器。**唯一的文本运算符是`prefix`。 在您键入时进行筛选
  插件的方法，它的命中用一个命名的查询读取;永远不要读取所有内容并在派生中过滤。
-**一个屏幕的列表是`self.list`。**`self.list("sessions", [[store.sessions.visible, args]], { first: 50 })`
  返回`{ value, more }`：`value`(`{ rows, moreAfter }`)是状态成员，`more`是方法的主体。 一个
  每个屏幕的远程对象，在其参数中有屏幕自己的id（一个新的id是一个新的列表）。 永远不要锁链
  `liveQuery`调用或页面方法来构建一个列表，并且永远不会读取"第一个n"与一个不断增长的n：移动的行
  会留下一个缺口。 `moreAfter`在删除后可能会过时：没有加载任何内容的`more`会将其变为false。
-**一个列表屏幕显示整个是`self.list`没有选项。**`self.list("notes", [[store.notes.of, { notebook
  }]])` returns `{ value }`: every row from the first value, `moreAfter` always false, no `more`。 它是一个列表
  其他所有内容（仅在观看时跟随，每个更改为行差异）。 每个打开的一个保存它显示的每一行（a
  SQL列表存储，键和解码每一个），所以阅读整个屏幕显示的整体（树的级别，笔记本的
  笔记），并页什么可以不受限制地增长。 永远不要把"整体"写成一个巨大的`first`。
-**访问源失败关闭。**决定某人可能看到的内容的读取在具有`more`行时抛出
  比它读。

## 保存在内存中的行：有序成员

当另一个运行时将列表的行保留在内存中时，按顺序（访问索引，缓存记录的视图），它
提供他们作为一个有序的成员：`rows: ordered(Row, { key: ["id"], order: ["hidden", "name"] })`在`local`
合同，由`self.ordered(attach)`实现，然后用`self.list("rows", ref.rows, { first })`列出,
或全部与`self.list("rows", ref.rows)`。

```ts
rows: self.ordered(async (observer) => {
	view.observers.add(observer);
	return { value: view.records, detach: () => view.observers.delete(observer) };
}, { project: (record: Session) => ({ id: record.id, name: record.name, hidden: marks.hidden(record.id) }) }),

// after a commit, inside its batch: splice the array in place, then tell it
view.records.splice(at, 1);
observer.advance({ kind: "value", value: view.records, ops: [["p", [], at, 1, []]], retired: false }, ctx);
```

-**持有自己的价值观，项目在窗口。**使用`{ project }`，数组保存任何内容（缓存的记录,
  一个有方法的类）和`project`使成员的行成为一个；Chord只为窗口的值调用它
  显示，第一个经过一个窗口的结束，以及通过一个保持的结束（`chord.ordered.projected`）搜索的探测。
  没有它，数组保存行本身。
-**按您的值键入。**观察者的调用携带它们（`OrderedValueCall<V>`），检查：键入附件
  （`OrderedValueAttach<Session>`），或者，内联编写，注释其返回类型或`project`的参数，如上所述。
-**保持投影的顺序。**数组按其值行的成员顺序排列，因为它们现在投影。
  无论什么改变了一个值的行（一个标记，一个字段），你都可以作为该值的拼接，在它的位置，
  同一批次：Chord永远不会自己再次投射一个值。
-**告诉上升拼接的举动。**行向上移动的值首先在其新位置进入，然后在后面退出
  它：`["p", [], to, 0, [value]]`，然后`["p", [], from + 1, 1, []]`;一个向下移动先出去，然后进去。
  "Out,then in"对于向上移动不是升序的，并且每个窗口再次读取整个数组：在示例92,8中
  预计一个移动成本为1。
-**每次调用一次应用。**使用`{ project }`，Chord在您发出的每个调用（在批处理内）应用它
  运行，否则在自己的提交中），永远不要晚：将你的数组拼接在适当的位置，或者递一个新的数组（重建，如
  `["r", values]`），并在任何时候立即将其拼接到位。 从里面的缓存饲料告诉每个变化
  提交的批处理使其成为提交框架的一部分;永远不要更改作为op值传递的数组。
  Ops是按升序排列的顶级拼接`["p", [], at, removed, values]`，或`["r", values]`。 一个平原
  `self.ordered(attach)`保持原样：每次都是一个新的不可变数组，在批处理之外进行的调用一起应用
  在下一个微任务上，`sortedSplices(before, after, Rows)`使其对整个行的操作重新计算。
-**失败。**抛出的`project`失败了它正在为其创建行的列表（`query_failed`，它们的最后一行保留）
  直到下一个值；失败的调用或运行时的失败结束使源失败(`follow_failed`)。 两者都达到
  `onError`一个微任务，一旦应用了失败的调用：一个处理程序，在那里纠正你的运行时（删除
  记录它无法读取，提供回退）进行普通调用，每个调用都应用于自己的权利。
-**输入内容的行：输入。**搜索（选择器，"链接事物"）是每个打开屏幕的一个列表对象，其
  行取决于查询。 使查询成为源的可写，并为其附加：`self.ordered(typed, (query,
  observer, ctx) => attach(query, observer, ctx))`, with a method that sets it (`search: async (q) => { typed.set(q);
  return null; }`）。 每个新值都放开附件，成员上的每个列表都从第一页开始
  在新行中（同时问`more`，也在同一轮搜索之后，是其中的一页），以及
  持有者看到一个替换，一旦新的行来了；一个输入超过，而它连接永远不会显示。 不要
  手动切换附件，并且不要在每次击键时创建列表对象。 输入是源的尝试：其
  重新启动是另一个输入（它的列表打开可写初始值的第一页），因此一个页面重新发送它的
  当它的持有变成活的时候进行搜索。 实施例96.

## 内存中的表：缓存表

从SQL开始：实时查询或命名查询回答一个表上的条件。 当一个规则在几行
小表决定了某人看到的内容（访问，树，存在），并且它必须为每个屏幕同步回答
和录取，缓存那些表:

```ts
host.serve(Store, (_params, self) => {
	const links = self.table(Links); // indexes: { by_thing: ["thing"], by_path: ["path"], by_sort: ["workspace", "sort"] }
	const cache = self.cache(links, {
		indexes: { here: byEq("workspace"), byThing: byEq("thing"), under: byPrefix("path") },
		ordered: { inOrder: { by: byEq("workspace"), order: ["sort"] } },
	});
	// cache.index("here").get("family"): every link in Family, synchronous, complete, anywhere on the host (live: read
	// it now, call `get` again later)
	return { facts: { links: cache }, link: async (row, ctx) => self.tx(async (tx) => tx.put(links, row), ctx) };
});
```

-**仅限元数据。**缓存将其表的每一行保存在内存中：一个由两个键列组成的链接行，另外三个和
  四个索引测量518B，每个部分的成本列在`benchmarks.md`，"缓存表"（每行约29B
  共享索引条目，每行条目77B）。
  内容（文本，JSON）保留在磁盘上：`json(...)`列仅在列出时缓存，`host(...)`列从不缓存。
-**只保留你阅读的内容：`map`。**缓存可以保存您自己的每行紧凑记录，而不是该行:
  ```ts
  const sessions = self.cache(t.sessions, {
  	columns: ["id", "parent", "pathText", "kind", "attention", "touchedAt", "summary"], // what map gets, typed
  	map: (row) => ({
  		id: row.id, parent: row.parent, pathText: row.pathText, kind: row.kind, attention: row.attention,
  		touched: Math.floor(row.touchedAt / 1000), // seconds: a small integer
  		turns: row.summary.turns, // the one field of the summary you show
  	}),
  	intern: ["kind", "attention"], // one shared string per value, however many rows repeat it
  	indexes: { children: byEq("parent"), underOf: byPrefix("pathText", { eq: ["kind"] }) },
  });
  ```
  读取，索引条目和更改提要给出您的记录，由`map`键入。 保持键，每列一个索引
  用行的值读取列名下的每个`intern`列（Chord检查每条记录并拒绝
  一个没有，命名字段）;其他一切都是你的转换或遗漏。 离开行`map`获取为
  它是，并返回一个新的平原对象与可写字段（不冻结：Chord实习他们到位）;引用
  其他记录按其id，从不按对象（记录在其行的每次更改时都会被替换）。 公开映射的
  缓存通过一个`cached(...)`成员，给`map`一个`schema`确切记录的字段，在每个深度（每个
  个联合体的成员，嵌套对象，数组元素）。 对于`str()`列，`intern`也可以在没有`map`的情况下工作。
-**只保留活动行：`where`。**标记行的表（存档，实时为0）不需要保留标记的行
  在记忆中。 声明加载读取的表索引，`where`的列（键在每个索引后面）:
  ```ts
  const Links = defineTable("links", {
  	version: 1,
  	columns: { workspace: str(), thing: str(), path: str(), archivedAt: int() },
  	key: ["workspace", "thing"],
  	indexes: { live: ["archivedAt"] }, // the load's index: without it the cache is refused
  });
  const links = self.cache(self.table(Links), {
  	where: { archivedAt: 0 }, // only live rows
  	columns: ["workspace", "thing", "path"], // the flag need not be cached
  	indexes: { here: byEq("workspace") },
  });
  ```
  设置标志的写入（整个项目的一个批量`updateWhere`）将其行取出：提要将每个行视为
  删除，它的内存去;设置它回来带来他们作为插入。 其他批量写入只读回保留的
  行，所以存档不会花费任何费用。 `map`永远不会看到`where`之外的一行。 `cached(...)`会员的事实
  声明相同的`where`。 键的前导部分上的`where`不需要自己的索引：主键服务。
-**没有报告。**一如既往地写入;提交步骤将每个更改的行读回，缓存在之后采用它
  `COMMIT`，散装`updateWhere`或`deleteWhere`包括。 一个`update`的列缓存既不缓存也不命名
  在它的`where`成本它没有。
-**索引是在行自己缓存的列上的声明**：`byEq(...columns, { where? })`，`byPrefix(column, {
  eq?, where? })` (paths: a row under every `/`-ending prefix, its own included; with `eq`，在等于
  那些列，读取`get(prefix, ...values)`），排序`{ by: byEq(...), order }`。 没有函数，没有其他表
  列。 每个都需要一个它镜像的表索引（Chord拒绝一个没有;`eq`内的前缀：`eq`列，然后
  前缀列;有序：`by`列，然后是顺序）。
-**条目读取是实时的：**`index(...).get(...)`给出了条目自己的地图，`ordered(...).rows(...)`给出了自己的地图
  数组，在每次提交时改变（一个条目从一行增长到两行，或者后退，是一个新的映射；一个清空的条目
  被丢弃，稍后的是新的；没有条目给出共享的空的）。 现在阅读它们，不要让它们跨越转弯:
  再次调用`index(...).get`或`ordered(...).rows`。
-**每一行：`rows()`。**`cache.rows()`迭代缓存保存的每一行，每行一次，没有规定的顺序，没有
  复制：每个人的目录不需要保留索引，只需要走它（`for (const person of persons.rows())`）。 它
  就像条目写的那样：现在迭代它。 在一个步骤检查，`read(cache).rows()`包括组的早期
  步骤，但它会遍历提交步骤中的每一行，该步骤保存存储的提交队列（并且，当较早的步骤
  改变了这个缓存，它也改变了每个键，分配每个键）：在检查中，由`get`读取并索引它们的位置
  答，并保留`rows()`供车主自己读取。
-**使用`cache.subscribe((changes) => …)`跟踪缓存的提交**：每个更改它的提交一次，每个提交一次
  行的`{ key, before, after }`类型为缓存的行（`undefined`：缺席），在提交的每个缓存之后
  采用它（阅读其中任何一个：它们显示整个提交）;它返回删除。 它在提交的内部运行
  发布：在那里读取缓存，但不要写入：它内部的`self.tx`拒绝`invalid/reentrant`。 一个听众
  抛出被删除并报告（`listener_error`）。 它以尝试结束：重新启动的工厂再次订阅。
-**跟随一个完整的提交**与`self.subscribeCommit((commit) => …)`在工厂当你的备忘录阅读几个
  你的缓存：每个提交一次，改变了其中的任何一个，之后所有的人都采用了它和他们的每个表监听器
  运行，每个缓存都有`commit.changes(cache)`（当提交保持不变时为空）。 更新备忘录
  在那里，不是在每个表侦听器中，该侦听器运行，而同一个提交的后续表仍然被告知。 声明它
  缓存之前或之后。 同样的规则也是如此：读，不写;抛出删除它;它以尝试结束。
  ```ts
  const members = self.cache(t.members, {});
  const ticks = self.cache(t.ticks, { indexes: { of: byEq("workspace", "person") } });
  self.subscribeCommit((commit) => world.apply(commit.changes(members), commit.changes(ticks)));
  ```
-**权限及其写入作为一个决定：**`tx.check((read) => …)`在写入之前在提交步骤中运行,
  在提交找到缓存时，抛出拒绝（对象保持活动状态）。 检查是同步的：它可能
  不回承诺。 里面一个check通过`read`(`read(cache)`,`read(ref.facts)`)读取;一个cache直接读取
  只显示所采用的内容。
-**其他插件通过一个`cached(...)`成员读取你的缓存**，该成员声明他们可能读取的内容：`cachedFacts({
  links: { row: LinkRow, key: ["workspace", "thing"], indexes: { here: byEq("workspace") } } })`. 您的缓存必须具有
  该键和那些索引的形式相同（它可能有更多自己的）;重命名一个是一个新的合同。 持有者
  获取一个没有自己读取的读句柄，由声明键入：只有一个步骤检查的`read`读取它（`get`，
  声明的索引，`rows()`）。

## 谁可以做什么：入场

工厂是同步的：在构建调用者的对象之前，它无法读取有关其调用者的行。 远程类型
其访问取决于数据声明**准入**（第14片）：合同命名值，`admit`读取
数据和决定，工厂被赋予价值。 呼叫者可能做的是由**蜱**（D149）说：一个形状
对于每个人和`ticks`，每个给予成员和其他蜱（或没有：一个没有成员的权利）;一个成员一些
打勾是只有一个被授予打勾的呼叫者，一个成员没有打勾给所有被承认的人。

```ts
// contract.ts (`import { messages } from "./messages.ts"`: see "What a plugin may import")
export const Transcript = remote("notes.transcript", { version: 1, params: { session: str() },
	hostAddress: ({ session }) => Session({ id: session }),
	admission: obj({ mode: oneOf("read", "write") }),
	state: { title: str(), history: arr(Change) },
	methods: { say: method(str(), str()) },
	ticks: {                                              // a tick's label: a message of the plugin's catalog
		write: { label: messages.message("tickWrite"), gives: ["history", "say"] },   // only for writers
		export: { label: messages.message("tickExport") },                          // a right that is no member
	} });
// worker.ts: `PersonHere` is a local object on the worker that follows the server's answer for this person (it
// holds a remote object of the server, in a contract the app's API owns)
host.serve(Transcript, (params, principal, { mode, granted }, self) => ({
	title, history: () => self.liveQuery(...), say,                  // a given state member is a builder
}), { admit: ({ session }, principal, self) =>
		self.derive([self.get(PersonHere, { session, person: principal.id }).mode], ([mode]) =>
			mode === "none" ? deny("no access")
				: mode === "read" ? allow({ mode }) : allow({ mode, granted: ["write", "export"] })) });
```

- `admit`只声明`self.get`（和`at(key)`），`self.registry`，`self.derive`和`self.liveQuery`，并返回
  `allow(value)`或`deny(reason, message?)`的一组。 它在每一次尝试中都是第一个。 原因是英语,
  对于日志;消息是人看到的，消息作为数据（`t.message("notShared", owner)`）他们的客户端
  以他们的语言呈现：它以`forbidden`错误的`details.message`（示例
  `test/examples/78-denial-messages.ts`)。
-**值很小，变化很少**（一个模式，一个角色，它授予的蜱虫）。 `granted`持有授予的蜱虫,
  他们给的蜱虫和那些给的成员（`granted.has("export")`，`granted.has("say")`）。 Chord构建和
  只发送授予的给定成员；对未授予的成员的调用失败`forbidden`。 在稍后重命名或拆分的蜱
  版本（`evolve`的刻度编辑）被读回一个较旧的消费者，`tickMapping(contract, version)`映射刻度
  命名存储在旧版本的插件。 另一个值
  重建人的对象;平等的对象不会改变任何东西。 列表显示的内容不在其中：列表的条件是
  其命名查询的参数。
- 拒绝显示`failed { denied }`;正在运行的调用拒绝`forbidden/revoked`（除了已经写入的调用
  承诺：它与它的结果回答），后来的`forbidden`。 在写了一篇可能会让你自己访问的文章后，回答
  无需等待自己的对象（设计§6，"承诺答案的调用"）。 同步读取保持最后一个状态
  （值，`ref.granted`及其给定成员），就像引用结束（释放，其对象结束，消失）一样,
  它的主机关闭）：一个消失的东西永远不会失败整个渲染或转弯。 看`ref.state`放手，绝不行动
  对于不是引用调用的工作（标志刻度）：等待`loading`并仅在
  参考是`live`并授予蜱。 一个失败的对象也显示了拒绝；当这个人被允许的时候
  再次重试。
-**在一个组件中，用`useLive(ref)`**（一个终端：`scope.live(ref)`）读取引用，并要求对
  您需要：`ref?.say && <Send />`，`useWatch(ref?.history)`，`ref?.granted.has("export")`。 `useLive`给出了
  引用时，它是活的（当它重新绑定后），否则`undefined`，并重新渲染时，
  人的授予更改，所以一个作家的控件来来去去在同一个呈现授予。
-**没有`self.job`在一个承认的类型。**为一个人工作住在`local`商店里，带着这个人在商店里工作。
  参数，并在每次运行时再次询问该人的访问权限。
-**入场的对象读取`accept`他们以前的版本。**版本被拒绝的读者被封存
  直到它自己的代码跟随（推出的差距）。 当这样的对象只重新启动时，最后的决定被保留。
- 校长是唯一的身份。 插件从不在"一个人"之外的主要种类上分支;他们读取价值。
- 路由的`admit`（应用程序的基本代码，`createWorkers`'`admit`）决定谁到达一个工人，它读取
  仅合同应用程序的API拥有。

## 工人的报告

Worker向其报告的服务器对象不需要对已消失的worker进行检查。 当工作人员退出时，应用程序的
worker组件首先关闭其链接（一个尚未处理的报告被删除，一个正在运行的报告被中止：
`ctx`下的事务不提交），等待已经排队的提交，然后才在其
状态并开始继任者。 在调用内编写报告，在其`ctx`下。 对于您在运行的
worker（每个的最后一个报告），用它存储`ctx.incarnation`并与worker中的化身进行比较
状态（应用程序的API显示它）：另一个化身是另一个运行。

## 插件可以导入什么

| 进口 | 决心 |
| --- | --- |
| 它自己的文件（web方面的`./label.ts`，`./icon.svg?url`） | 内联到其脚本中 |
| 应用程序的API，路径中的一个版本：`@acme/app/v3`，同类模块`@acme/app/v3/worker` | 应用程序自己的实例（主机包），从不复制 |
| 任何其他根文件的相对路径：另一个插件的`../notes/contract.ts`，一个存储库的`../shared/vote.ts`，另一个相同根的存储库 | 内联（一个副本，在此构建时冻结，在文件更改时重建） |
| 导入文件最近的`package.json`的`dependencies`中的包：`@bob/notes`，`@bob/notes/web` | 从安装版本的`node_modules`内联，通过包的`exports` |
| 一个插件内的一个依赖于一个完整的存储库的几个：`@bob/plugins/notes/contract.ts` | 内联，与任何包文件一样 |
| 一个`chord.external`包，一个节点内置（节点面） | 脚本运行时加载 |
| `pluginFile`从`@earendil-works/chord/plugins` | 这个插件的文件的绝对路径 |

**插件导入的所有内容都是它自己的副本，但主机包**（应用程序的API和应用程序的包
provides，如React）：一个合约文件复制到两个plugin中是两个module实例，所以plugins共享identity
仅通过应用程序的API提供的内容（其组件 token 和注册表），Chord按名称绑定合同,
版本和指纹，从不按对象。

在构建时被拒绝，每个都有文件，行和规则:

- `@acme/app/v1`当应用程序未列出v1时（"@acme/app/v1不可用：此应用程序提供v3，v2"）;
  另一种模块（来自worker方面的`@acme/app/v3/web`）;一个方面的两个API版本。
- Chord本身（`@earendil-works/chord`）：应用程序的API重新导出可能使用的插件。
- 离开插件根目录的相对路径（基本代码通过应用程序的API，其他存储库的插件到达
  通过依赖关系）。
- 不在导入文件最近的`package.json`的`dependencies`中的包，或者其文件位于其真实的 package.json 中
  路径，在`node_modules`或`package.json`以上的 node_modules 之外（直到其安装顶部）：一个`file:`依赖项链接
  在其他地方，导入`../src`的包。
- 在浏览器构建中构建的节点;`import.meta`，`__dirname`，`__filename`，字面值`import("x")`，顶级
  `await`（通过`pluginFile`读取文件）。
- 在一个单文件插件，任何东西，但主机包。
- 主机包不导出的名称（`import { defineFacet } from "@acme/app/v3/web"`，其中`defineFacet`是
  `@acme/app/v3`的）：`No matching export in "@acme/app/v3/web" for import "defineFacet"`。 检查时，应用程序给
  它的主机包名称（`hostExports`），用于es模块的主机包的ES导入，作为应用程序的
  主机加载它。 未选中：一个CommonJS包（React）或一个重新导出CommonJS（它们的名称仅已知
  当它们运行时），一个`require(…)`，一个命名空间导入的属性（`api.absent()`）和一个TypeScript文件的
  `export { x } from`一个主机包（esbuild把它作为一个可能的类型）。

文件名没有规则：`contract.web.tsx`是一个只有web方面使用的约定，以及API的每种类型
模块是使一种代码远离另一种代码的方面。 合约文件提到原生的东西（React
组件，函数）只能通过`import type`;在运行时，他们只导入API和插件自己的数据-只
文件。 合同文件可以导入其插件的`messages.ts`（用于标志标签）：它只导入API，其
目录函数是纯粹的。 这是规则;其他文档指向这里。

## 应用程序的API是一个包

应用程序的API是应用程序存储库的工作区包：一个名为`@acme/app`的`package.json`和一个`exports`
每个模块的条目，列在存储库根的`workspaces`中，因此`npm install`将其链接到`node_modules`中:

```json
{
	"name": "@acme/app",
	"private": true,
	"type": "module",
	"exports": {
		"./v3": "./src/api/v3/index.ts",
		"./v3/web": "./src/api/v3/web.ts",
		"./v3/worker": "./src/api/v3/worker.ts"
	}
}
```

插件、测试和工具都能解决这个问题：一个方面导入`@acme/app/v3`，应用程序的基本代码、测试和
测试或脚本导入的插件的`contract.ts`。 在插件的构建中，它保持一个主机包（不包括
脚本，当脚本被评估时传入的进程自己的实例）。

## 错误

抛出Chord自己的错误，Chord的内置检查将从API（它重新导出它们）:
方法拒绝参数的`invalid("args", "a note needs a title")`（工厂拒绝参数的`"params"`）,
`forbidden("viewers only")`对于工厂或方法拒绝的主体。 调用者得到相同
`{ code: "invalid", reason: "args" }`或`{ code: "forbidden" }`跨越每个环节。 对于插件自己抛出的代码
`new PluginError(code, message, details)`。 只有代码、原因、消息和JSON细节交叉链接，而不是堆栈
或者是一个原因。

## 合约及版本

一个插件携带它被写入的合同。 一个根的插件通过以下方式导入彼此的合同文件
相对路径。 来自另一个存储库的插件将合同作为固定到的依赖项
一个版本：一个npm版本，或者一个git ref（`"@bob/notes": "github:bob/notes#<commit>"`，`"git+https://...#v2"`）。 应用程序的
自己的第三方合同附带其API（`@acme/app/v3`导出`Notes`）。 对复制的合同文件的编辑
相对路径重建每个导入它的插件;当它的插件被删除时，它的导入器无法命名文件，保留
他们的代码和保持肮脏，直到一个应用船舶成功构建。 每个导入器都运行自己的合同文件副本
（复制或从其固定依赖项），所以比较它按名称声明的内容（合同按名称、版本和
指纹），从不按对象。 当一个合同改变形状时，碰撞它的`version`；提供者为年长的消费者服务
通过`accepts`，否则他们等待"合同不匹配"（可见，永远不会出错数据）。

## 重新加载

插件的重新加载会重新启动其每个活动对象。 那一刻打来的电话，他们打来的每一个电话
用他们的`ctx`，完成旧代码;新的调用等待新代码;文档和表格留下来。 两条规则保持
这个工作：在方法内部打开的根需要方法的`ctx`（`host.root(fn, withoutAbortSignal(ctx))`），所以它的
调用算作方法的;并且工作时间超过几秒钟是一项工作，因为调用仍在运行
`reloadDrainTimeout`(5s)被切割`released`。

## 应用程序如何构建它

服务器使用来自源代码的一个esbuild调用构建每个方面：TypeScript和TSX（带有自动反应的JSX
运行时），JS，JSON，CSS（web方面：每个方面一个样式表），资产和WASM通过URL（`import url from "./x.svg?url"`）。
没有类型检查，没有构建钩子，没有`dist`需要；生成的文件被提交。 脚本在每个
使用该进程的API模块的同类进程。 失败的构建或评估会使插件退出（在启动时）
或者保留其旧代码（在重新加载时），并报告错误。

## 跨重新加载的样式、主题和状态（web和终端方面）

- Web facet的CSS与其脚本一起提供，并在插件重新加载时交换。 用**CSS模块**：a
  名为`*.module.css`的文件具有对插件和文件唯一的类名，其导入是映射
  (`import styles from "./notes.module.css"; <div className={styles.card}>`)。 普通CSS文件仍然有效;他们的类
  然后，名称应以插件的名称开头。
- 阅读应用程序的外观从它的CSS变量（`var(--accent)`，`var(--bg)`，`var(--fg)`，`var(--muted)`，`var(--error)`,
  `var(--warning)`，`var(--success)`和应用程序自己的角色），从不固定颜色：活动主题设置它们。
- 在终端方面，要求应用程序的主题查找角色（`theme.fg("accent", "Notes")`）;永远不要写原始颜色。
- 插件的重新加载重新加载其组件（每个组件都是一个新功能）：它们的`useState`重新开始。 留着什么
  必须在页面状态下的更新（半类型消息，滚动位置）中存活，由页面主机保存在密钥下
  以插件名称为前缀：`usePageState("stats.draft", "")`而不是`useState("")`（来自应用程序的web
  API）;在`TuiScope`上的一个终端小平面`scope.pageState("stats.draft", "")`中给出了它。 任何价值，从未发送
  任何地方，都不见了。
- 一个主题是数据：贡献一个`Theme`（`{ id, name, mode, colors, web?, tui? }`）到套件的`Themes`注册表,
  从web面和终端面到达两者. 用户选择一个黑暗和一个光明的主题。

## 讯息

人们阅读的文本以代码编写一次，并以每个观众的语言呈现（设计§23，"消息和
语言"）。 从应用程序的API:

```ts
// plugins/stats/messages.ts: imported by every facet that renders, and by the worker when it builds messages as data
export const messages = defineMessages("bob.stats", {
	en: { title: "Stats", words: (n: number) => (n === 1 ? "1 word" : `${formatNumber(n)} words`), done: (by: string) => `${by} finished` },
	de: { title: "Statistik", words: (n) => (n === 1 ? "1 Wort" : `${formatNumber(n)} Wörter`), done: (by) => `${by} ist fertig` },
});
```

- 命名空间是插件的名称；键是名称（`title`），而不是英文文本；英文目录是第一位的，
  注释其函数的参数，其他人从中获取它们。 缺少密钥、未知密钥或错误的参数
  是类型错误。 复数和词序是函数;日期，时间和数字通过`formatTime`和
  其中的`formatNumber`（它们遵循呈现的语言）；选项是一个声明一次的常量（`const
  WRITTEN = { dateStyle: "medium" }`)，每个变量有一个常数，它们随参数（一种货币）而变化，因此
  语言为每个保留一个格式化程序。
- 呈现的每个方面都贡献了插件自己的目录：`self.contribute(Translations, messages.translations)`
  （注册表是每个主机；主机学习它们提供的语言）。 其他人显示消息的插件（a
  拒绝，蜱的标签，状态中的消息）从每个显示它们的客户端类型的一个方面贡献它们（
  页面，终端），甚至是一个没有其他东西的插件：其他插件用`renderMessage`渲染它们，
  显示主机没有目录的命名空间的键。
- 在主机的语言渲染：`const { t } = useMessages(messages)`在一个组件，`const t =
  scope.messages(messages)` in a terminal facet. The plain `messages(key, ...)`没有自己的语言(在
  render：第一个目录）;永远不要在UI代码中使用它。
- 对象从不存储句子：一个成员类型的`union([MessageSchema, nul()])`持有`messages.message("done", by)`
  （参数为字符串，数字，布尔值或`null`的键;日期作为ISO字符串），每个客户端呈现它
  使用`t.render(message)`，它显示了它不知道的消息的密钥。 另一个插件的消息（拒绝的,
  tick的标签）与`renderMessage(message, language)`呈现，与该插件的`t`完全相同。
- 翻译是一个插件：它的目录类型`MessagesOf<typeof messages>`（一个只输入其他插件的
  `messages.ts`），部分允许，在一个共享文件中作为呈现的每个方面的列表贡献:
  `self.contribute(Translations, [{ namespace: "bob.stats", locale: "fr", messages: statsFr }])`；`override: true`
  替换插件自己的该区域设置目录。
- 从未翻译：模型的提示和答案，日志行，错误代码。

## 安装

- `plugins.installPlugin({ kind: "git", git: "https://github.com/bob/stats.git", ref: "v1.2.0" }, root, ctx)`：a
  分支，标记或提交到`<root>/stats`的浅克隆;它的插件是其`chord.plugins`的文件夹
  列表，否则存储库本身。 `{ kind: "npm", npm: "@bob/stats", version: "1.2.0" }`：解压出来的包
  成`<root>/@bob/stats`。 然后安装它们的依赖项，每个安装顶部一次（`npm install --omit=dev
  --ignore-scripts`;没有生命周期脚本运行）。 应用程序的组件传递它的方面类型；独立的
  `installPlugin(source, root, kinds, ctx, options)`把他们。 拒绝：一个根是一个存储库（其
  `package.json`列出了它的插件），一个存储库发现报告了一个问题（插件通过链接重叠
  包含），应用程序已有的插件路径，现有目录，以`-`开头的ref或名称。
- 来自`@earendil-works/chord/plugins`的独立`fetchPlugin(source, dir, ctx, { npmCommand, maxUnpackedBytes })`
  是单独的获取：存储库写入`dir`（一个新文件夹），没有发现，命名或安装，一个npm
  当包解压缩到超过`maxUnpackedBytes`（其存档的字节解压缩）时，在提取之前拒绝包,
  包括标题）。 在信任存储库之前显示存储库的应用程序检查文件夹，然后安装其依赖项
  与`installDependencies`一旦人同意。
- 删除是删除目录。 要更新，请安装另一个ref（新目录）或删除并重新安装。

## 单独测试插件

```ts
import { testPlugin } from "@earendil-works/chord/plugins";
import * as apiV3 from "@acme/app/v3";
import * as apiV3Worker from "@acme/app/v3/worker";

const Notes = apiV3.local("acme.notes", { version: 1, params: { project: apiV3.str() }, members: { text: apiV3.str() } });
const Stats = apiV3.local("bob.stats", { version: 1, params: { project: apiV3.str() }, members: { words: apiV3.int() } });
const notesStub = apiV3.defineFacet((host) => host.serve(Notes, () => ({ text: apiV3.constant("a b c") })));

const t = await testPlugin("./plugins/stats", {             // a plugin folder, or a single-file plugin's file
	kind: "worker",
	kinds: ["server", "worker", "web"],                                  // the facet kinds to find (by default: [kind])
	api: { name: "@acme/app", versions: ["v3"] },
	modules: { "@acme/app/v3": apiV3, "@acme/app/v3/worker": apiV3Worker },   // the real API modules
	stubs: [{ name: "@acme/notes", facet: notesStub }],                   // facets serving what it uses
	principal: { kind: "worker", project: "p1" },                          // the host's principal (optional)
}, ctx);
const stats = await t.host.get(Stats, { project: "p1" }, ctx);           // stats.words.value: 3
t.contributions(apiV3Worker.Indexers);   // its entries in a registry nobody serves (the helper collects them)
t.unserved();                            // contracts its requests wait for: stub these
await t.root(async (ctx) => ..., ctx, { principal: { kind: "user", id: "u1" } });
await t.close(ctx);
```

该插件是在生产构建时构建的，并加载到内存主机（`:memory:`存储）上。 它的根源是
保存其存储库的文件夹：它上面最近的存储库，在`chord.plugins`中列出它，否则它自己的文件夹
（在作用域文件夹`@scope`上方），因此它的相对导入和依赖关系解析为应用程序中;一个根是一个
存储库被视为其父存储库（应用程序的`notes`测试为`plugins/notes`）。 存根是普通的
带有虚假数据的方面；一旦测试的主机存在，`hostStubs(host, store)`就会为应用程序注册表创建存根。
手出主机或其商店。 测试通过其包名和插件自己的合同从其导入API。
`contract.ts`（构建捆绑了自己的副本；合同是数据：相同的名称、版本和模式绑定）；合同
它没有文件的插件，它再次声明，如上面的`Notes`。

## 清单

1. 一个文件夹，其路径是一个插件名称，它的平面文件在其顶部或在`src/`（一个存储库的几个插件）
   列在`chord.plugins`中），或者单个文件`<name>.<kind>.ts`;它上面的一个`package.json`仅用于依赖关系。
2. 每个类型运行一个平面文件;每个默认-导出`defineFacet(...)`。
3. 导入：应用程序的API在一个版本，自己的文件，其他文件的根相对路径（副本），其他
   存储库按包名固定在`dependencies`中。
4. 合同命名的应用程序的方式（前缀插件的声明名称，`bob.stats`，从来没有它的文件夹的路径）;
   一个版本凹凸的每一个变化的形状.
5. 通过`self.query(table, q, limit)`（您自己的窗口）或命名查询读取的表的实时行
   `self.liveQuery`（其他对象），在`self.open`中从不读取;为每个命名查询命名的索引;
   `update`。
5a.访问依赖于准入中的数据（合同中的`admission`，`serve`中的`admit`），从不在每个
   方法;在一个承认类型没有工作;录取来源`accept`他们以前的版本。
6. 只有一种在自己的文件（`contract.<kind>.ts(x)`）中使用的东西，导入该类型的API模块。
7. 一个测试与`testPlugin`和存根的每个名称`t.unserved()`列表。
8. 人们在`messages.ts`（`defineMessages`）中阅读的文本，它的目录从呈现的每个方面贡献，状态
   将消息作为数据保存。
