# Slice14：带有值的入口，命名为live queries，lists，join by key

状态：第五版（2026-11-15），经过审查第1至第4轮以及对其作出的决定。 **内置部件。**
构建（2026-11-15，提交`92e1db6ca`）：b部分（命名查询，`self.liveQuery`，`self.count`，跳过测试和
探针），c为一个源（`self.list`），D（列集，`exists`，连接）和E的条件作为数据，其
测试，实施例70，71和72和工作台;代码审查轮1和2是固定的（2026-11-15）。 一秒钟就建成了
部分（2026-11-15，未提交）：A（入学，路线入学）和`deleteHostData({ plugin })`，及其测试
和实施例69。 尚未构建：列出多个来源，示例73到75;`slices.md`，"结转"，列出它们
剩下的部分。
p3将其称为"切片0"：Chord在重做第一个切片之前需要更改（`apps/p3/docs/decisions.md`,
"切片0首先改变Chord"）。 对`design.md`的更改在`slice-14-design.md`中。

**首先阅读，全文：**`design.md`（全部），`admission/design.md`，`host-keyed/spec.md`，`slices.md`，根
`AGENTS.md`部分"Chord v2代码样式";来源`src/store/{query,expression,evaluate,sql,live-query,table,
table-handle,table-changes,step,store,backend,host-data}.ts`, `src/documents/transaction.ts`, `src/host/{attempt,
object,dependencies,parked,staging,members,reference,reference-source,route,host-data,presence}.ts`,
`src/remote/{hold,provider,remote-object,relay,path}.ts`,`src/node/workers/workers.ts`,`src/link/{message,binary,
text}.ts`, `src/data/failure.ts`, `src/contracts/{declare,schema,evolve}.ts`, `src/watch.ts`。

**当**§10的每个测试通过时完成，`self.query`和p2自己的检查和套件的现有测试通过
不变，并且验收列表（§9）的每个项目都作为其示例运行并满足其编号。 错过的项目
它的数量没有完成。

## 1. 它建立了什么

| 部分 | 一句话 |
| --- | --- |
| A.入场 | 远程类型的提供程序在工厂运行之前读取有关调用方的数据，并向工厂提供选择其变体和成员的类型化值;路由在启动或到达主机之前询问 |
| B.命名查询 | 一个存储命名查询，它们的参数模式在它的契约中；存储主机上的任何对象用`self.liveQuery(namedQuery, args, { first })`读取一个活的或用`self.count`计数它（昂贵的）；一个不能影响读取的提交通过它分配的东西或一个键探测跳过它 |
| C.名单 | `self.list(name, sources, { first })`:一个列表一个屏幕加载更多的,在一个命名的查询或几个一个顺序合并;固定书签之间的页面,平铺;只有差异交叉链接 |
| D.列集，`exists`，一对一连接 | 合同声明其他人可能使用的表的列；条件可以在另一个插件的集合中测试`exists`，查询可以连接其中的一行；表只由键或声明的索引匹配 |
| E.作为数据的条件 | `compile`，`whereNode`和`existsNode`;主机数据删除仅限于一个插件的表 |

除了失败类型`denied`之外，没有任何内容被添加。 不在此切片中：应用程序套件（复制到p3中）。

**词汇**（设计§2）：*入场*（工厂之前的决定，及其价值）;*命名查询*（查询a
商店提供，带参数）；*实时查询*（行保持当前：拥有者自己的窗口与`self.query`，或a
使用`self.liveQuery`读取命名查询）;*list*（屏幕加载更多的命名查询）;*probe*（一个键控语句，询问写入的行是否可以
在读取中）;*书签*（光标a
列表的页面以：顺序值和键为界）；*列集*（其合同声明的表的列
对于其他插件）。

## 2. A.入场

### 2.1空气污染指数

```ts
export const Transcript = remote("transcript", { version: 1, params: { session: str(), conversation: int() },
	hostAddress: ({ session }) => Session({ id: session }),
	admission: obj({ mode: oneOf("read", "write", "owner", "server") }),   // a JSON schema; not part of the wire fingerprint
	variants: { viewer: { … }, participant: { … } } });

host.serve(Type, factory, { admit });
export type Admission<T> = { readonly kind: "allow"; readonly value: T } | { readonly kind: "deny"; readonly reason: string };
export const allow = <T extends JsonValue>(value: T): Admission<T> => ({ kind: "allow", value });
export const deny = (reason: string): Admission<never> => ({ kind: "deny", reason });
/** Runs first in every attempt. Declares only references (with keyed pins), registries, derives and live queries. */
type Admit<C, P> = (params: ParamsOf<C>, principal: P, self: AdmitSelf<P>) => Watchable<Admission<AdmittedOf<C>>>;
type AdmittedFactory<C, P> = (params: ParamsOf<C>, principal: P, admitted: AdmittedOf<C>, self: Self<P>) => Implementation<C>;
```

-**仅限远程类型。**`local`对象没有调用者，也没有得到调用者。 `admission`没有`admit`，相反,
  或者在`local`类型上是声明错误。
- `AdmitSelf`有`get`（和`at(key)`在它得到什么），`registry`，`derive`，`liveQuery`。 没有别的了。
-**值选择变体和成员，没有别的。**它很小，变化很少（一种模式，一种角色）。
  列表显示的内容不在其中（§4）。
-**在一个承认的对象中没有作业**（`self.job`也有一个声明错误）。 为一个人工作
  住在`local`商店，携带该人在其参数中，并在每次运行时再次询问该人的访问权限。
- 该值是纯JSON，从未在运行时验证过。 `deny`的原因到达被拒绝的调用者：它是面向用户的。

### 2.2语义

1. **承认。**承认类型的尝试在其工厂之前运行`admit`，并根据其请求与
   现有停车场（设计§6）。 入场阶段不等待前一次尝试的拆解;只有
   工厂阶段确实如此。 它在密封后启动一个微掩模。
2. **决定。**随着每一个请求的生活和水合的决定被读取：`deny`停泊的尝试和对象
   显示`failed { kind: "denied", error: forbidden(reason) }`;`allow(value)`以`value`运行工厂。
3. **观看。**尝试通过主持人的出版物遵循决定及其来源，而不是通过
   应用程序监视。 在对象服务之前，更改在更改它的批处理的刷新中生效
   另一个电话或出版：同时，尝试打开它的当地人，并在一个古老的尝试，耗尽一个
   重新装填。 在剪切之前承认的提交保持持久;密封的尝试在它之后没有发布任何内容。

| 会发生什么 | 的尝试 | 在上面运行的呼叫 | 持有者 |
| --- | --- | --- | --- |
| 相等的值（规范JSON） | 什么都没有 |  |  |
| 源正在加载：其提供程序重新启动，链接关闭 | **保留最后的决定** | 走吧 | 不变 |
| 另一个允许的值 | 密封，新的尝试承认 | 被拒绝的`unavailable` | `loading`，则`bound` |
| `deny` | 封，新的尝试被否认 | 被拒绝的`forbidden/revoked` | `failed { denied }` |
| 源失败或结束;阅读决定抛出 | 密封，新的尝试停在源头上 | 被拒绝的`unavailable` | `failed { waiting }` |

   密封件上没有排水沟. 在电线上越过密封的呼叫在其值下的下一次尝试中运行。

   两个限制，接受。 在重新加载后，继任者失败或停车的源会密封读取它的每个对象
   （包括一秒退避的瞬态故障）。 一个新合同读者版本的来源
   不适合（`contract_mismatch`）失败，未加载：在推出中，服务器优先，每个承认的对象上
   一个工人被密封，直到该工人的步骤。 如果把决定保留在那里，就会导致撤军无法交付
   为间隙。 **指南要求入场来源`accept`他们以前的版本。**
4. **重建保留录取的参考**，直到继任者自己的录取请求绑定。
5. **什么拒绝删除**（由ERNDL-1536取代，decisions.md "一个消失的引用保持它的最后状态":
   拒绝引用保留其最后的值和授予，其调用拒绝;设计§7）。 被拒绝对象的引用和
   副本没有值：读抛出`forbidden`，watch得到一个`failed`调用，`ref.variant`是`undefined`，a
   派生在成员失败作为成员，直到下一个允许。 通过链接，消费者会丢弃其副本。 **数据
   已经交付给应用程序的代码不会被收回**（一个`WatchHandle`的`value`，一个渲染的值，一个方法的
   答）。 一个UI隐藏`ref.state`所说的被拒绝。
6. **家属。**停放在被拒绝依赖项上的尝试显示`denied`，保持停放状态，并在访问时继续
   返回（`host/dependencies.ts`：`denied`在`healsNever`的`forbidden`之前检查）。 `parked_long`不
   报告否认。 拒绝对象上的`ref.retry()`仅传递给admission的失败依赖项。
7. **存在：**持有人从其第一个允许直到拒绝或其结束。 **流连忘返：**一个挥之不去的对象
   没有持有人的决定改变结束。

### 2.3路线在开始之前询问

```ts
host.route(Session, { authorize, resolve,
	admit: (principal, address, self: AdmitSelf<P>) => Watchable<Admission<null>> }, context);
createWorkers(host, Session, { …, admit });        // passed through (src/node/workers/workers.ts:49, :144)
```

- 在`authorize`之后，每个（主密钥，地址）被要求一次，由那些持有者共享,
  释放与最后。 在它的第一个允许保持之前是`loading`和**没有解决或转发**。 A
  `resolve`已经在运行另一个主体完成；尚未允许的主体的任何内容都不会被转发。
-**它的`admit`只读应用程序的API拥有的合同。**路由是基本代码：它永远不会重新加载并保留
  它是用它构建的合同 token，所以一个插件自己的合同，如果没有`accepts`，就会失败。
  决定，直到重新启动。 一个插件服务于合同。 招生的参考资料作为主持人. 它可能不持有放在自己后面的类型
  路由（它会自行等待）：保持失败`invalid/cycle`。 投掷`admit`失败持有`broken`。
-**`deny`：**校长的持有到该地址显示`failed { denied }`;中继释放他们上游和
  拒绝他们的电话在飞行和等待`forbidden/revoked`。 每个拒绝也是如此（所有者，2026-11-15）：一个电话
  在它的呼叫者得知它之前，等待一个呼叫窗口插槽或穿过电线上的`failed`，是
  作为一个在飞行中回答`forbidden/revoked`;在它得到普通的`forbidden`之后首先拨打电话。
-**拒绝，然后允许：栅栏，没有新的id。**拒绝发送`release`上行。 在下一个允许中继发送
  一个`ping`并再次转发持有，在其id下，只有在该ping的`pong`之后。 一个链接是有序的，一个对等体
  在它之前发送的所有内容（`src/link/channel.ts:59-61`）之后回答一个`ping`，所以发布的每个回复
  在保留再次存在之前，保留已到达并已删除（状态消息仍已确认）。 频道
  计数pings和pongs，因此在运输中的liveness `pong`不会结束围栏。 `pong`结束前的拒绝
  它;一个丢失的链接在当前决定下转发下一个。 Id不重新编号（设计§3）。 **
  fence依赖于`resolve`将链接返回到提供地址的最终提供者，**作为路由
  合同要求。 返回中间继电器的旋转变压器使其无效：该继电器可以回答`ping`
  在最终提供者的旧回复耗尽之前。
-**失败或结束的源**失败新持有`failed { waiting }`并留下绑定的单独。 装载保持
  最后决定(2.2)。 **一个新的链接失败关闭**（所有者，2026-11-15）：在最后一个允许下转发的持有
  留在他们绑定的链接上；一旦链接消失，他们只在允许的情况下转发到一个新的链接上
  可以读取，并等待`failed { waiting }`直到源恢复。
-**`RouteHandle.retry(address)`**（一个到达工人调用它的推出）在每次保持时都不能解决任何问题
  地址被拒绝或未定。 路由的新链路仅在其当前决定下再次转发保持。
  路由后面的对象的重新加载是打开链接上的普通重新绑定：没有任何询问或解决。
- 路由的决定取决于路由主机。 它在重新加载中不需要命运;它的引用如下
  参考规则（设计§7）。

### 2.4线

`denied`是`failed`（`data/failure.ts`;两种编解码器）的新原因。 `PROTOCOL_VERSION`保持1直到p3
船舶（设计§22）。 Getter立即拒绝它；被拒绝的保留留在共享表中；等待索引和
退避忽略它。 快速更改需要在`remote/hold.ts`中每个确认绑定围栏：一个`{ names,
until }` per unacknowledged `bound`。

### 2.5暂存和重新加载

- 分期运行新的`admit`对记录`self`。 它用对象的电流排练新工厂
  只有当新旧 token 的`admission`指纹相等时才值。 `evolve`将模式替换为
  `admission(schema)`。
-**一个限制，接受：**一个没有排练的工厂（另一个指纹；一个被拒绝、停放或失败的对象
  重新加载）失去了登台的检查。 它的声明错误，其中`self.job`的拒绝，出现在其
  在提交后激活并在那里报告;他们不会将插件保留在其旧代码上。 它的要求是
  没有记录，所以关闭规则不能在保持旧的提供者旁边保持旧。
- 提交像今天一样重新启动对象;继任者运行新的`admit`，然后是新的工厂。 一个决定
  在旧尝试的排水沟中改变立即密封它。

## 3. B.命名查询

### 3.1空气污染指数

```ts
// contract (local): the queries others may read, each with its argument schema (part of the fingerprint)
sessions: queries(SessionRow, { visible: obj({ condition: unknown(), app: str() }), one: obj({ condition: unknown(), id: str() }) }),

// provider: the table's owner (StoreSelf) gives one builder per listed query; the handle implements the member
const sessions = self.queries(rows, { map: rowOf, reads: ["id", "title", "app", "state", "lastTouch"] }, {
	visible: ({ condition, app }) => query(Rows).where((s) => eq(s.app, app)).whereNode(SessionColumns, condition)
		.orderBy((s) => s.lastTouch, "desc").orderBy((s) => s.id, "desc"),                  // index byApp (app, lastTouch)
	one: ({ condition, id }) => query(Rows).where((s) => eq(s.id, Session({ id }))).whereNode(SessionColumns, condition),
});

// reader: any factory or admission on the store's host
self.liveQuery(store.sessions.one, args, { first: 1 })      // Watchable<{ rows: readonly Item[]; more: boolean }>
self.count(store.sessions.visible, args)                    // Watchable<number>: expensive, see below
// `args` may be a watchable of the arguments. Anywhere, not live:
await store.sessions.visible.page(args, n, ctx, { after });  // { items, next? } as TableHandle.page (src/store/table-handle.ts:28)
```

-**参数模式是合同的。**读取器的参数是键入的，更改的模式会更改指纹
  （`contract_mismatch`，`accepts`，闭包规则，就像任何成员一样），并且参数被检查为
  方法参数是。 提供程序为每个列出的名称提供一个构建器，而没有其他架构;缺少
  或者extra builder是一个声明错误。 合同未列出的查询对其所有者是私有的，并带来
  其模式：`name: [argsSchema, builder]`。
-**两种形式，一种机制。**`self.query(table, q, limit)`保留为所有者的私人未命名读取：范围
  `{ first: limit }`，它的值是今天的行。 它保持在同一个索引中，并像任何读取一样保持，因此它
  拒绝任何东西（`exists`和`join`在其中工作）。 p2和例子使用它不变，其现有的测试
  （`test/store/live-query.test.ts`，`test/host/object.test.ts`的重载案例）是其验收测试。 `self.liveQuery`读取一个命名查询：另一个对象通过它的引用，或者
  所有者自己的通过句柄`self.queries`返回（合同中未列出的查询对其私有
  所有者）。 所有者自己的读取，无论是哪种形式，都在其表准备好后在其激活中打开，就像今天一样,
  而且对自己没有依赖。 给定一个命名查询的`self.query`，或给定一个表的`self.liveQuery`，抛出
  声明命名另一个。 指南：`self.query`用于您自己的windows，`self.liveQuery`用于其他对象。
-**`map`只获取声明的列：**投影到`reads`的行（以及`partnerReads`的伙伴，§5）,
  这样输入;一个没有列出的列是不存在的,一次和明显. 省略时的所有列。 一个item对象是
  仅在其行和伙伴的预测值均未更改时保留。
- 构建器是其参数的纯函数，并返回其表的`Query`。 它在读取打开时运行。 A
  `queries`成员不能重新暴露。
-**`{ first: n }`**是订单的第一个`n`行;`more`表示是否存在进一步的行（读取读取
  `n + 1`)。 它是`self.liveQuery`的唯一范围;书签之间的页面属于列表（§4）。
- 每个提供程序实例共享读取（成员或句柄，查询名称，参数的规范JSON，范围）,
  由其读者计算。
-**`self.count`精确而昂贵：知道你在做什么。**一次运行是查询上的`count(*)`
  条件并读取每个匹配的行;没有任何限制它。 计数不保留行，因此它在每次写入时都会重新运行。
  除了`update`之外的表，它没有分配任何条件或匹配列（3.3）。 指南：数一数
  键或索引边界（团队的会话），从不在热条件列后面；加载的行数为
  免费（`rows.length`，带"+"而`more`）。

### 3.2实时查询如何运行

-**打开。**另一个对象的查询上的`self.liveQuery`是读取器尝试的声明依赖项，作为键控
  销是（设计§6）。 派生计算参数在停靠阶段被计算，一旦它们的引用,
  注册表和早期读取具有值。 提供者检查参数，调用构建器，验证和
  编译（§5，§6）。 在第一次运行之前，读取被输入到存储的索引**中。
-**第一次运行**采用，除非提交超过它（`LiveQuery.load`的采用计数器,
  `src/store/live-query.ts:212-222`)。 如果失败（未提供列集，代码无法读取的行），则读取器
  将`failed { waiting }`放在读取上，并在稍后运行成功时继续。 参数合同的模式或
  建设者拒绝失败的读者`broken`（自己的代码）。
-**重新运行。**存储将索引从表的SQL名称保留到读取它（所有者的`self.query`
  包括windows;它从表句柄的所有者`src/store/table-handle.ts:41-49`移动）。 **提交选择
  读取它在其提交步骤**中刷新，从该时刻的索引刷新，而不是在其事务上演时刷新
  （今天的`documents/transaction.ts:553-558`）：当队列中等待的提交被刷新时打开的读取。
  重新运行发生在提交的写入之后，并在其批处理中采用（设计§11，W1）。
-**跟随值的参数。**在更改（规范JSON）时，读取器打开新参数的读取
  并显示旧的结果，直到新的第一次运行被采用，然后在一帧中切换。 失败的新读取
  使成员失败，将其最后一行作为最后一个值。 一个加载的变化只保留最新的。
-**提供商的重新启动。**其读者的工厂不重新运行（设计§21）。 当旧的尝试耗尽时，它的
  阅读留在索引中，旧工作的提交到达读者。 **只有在每次提交时才会离开索引
  在密封定居之前承认**（一个排水沟，使密封的一步仍在运行；那一步
  刷新它们，其结果是传出实例的最后一次发布，设计§21），并在后继者之前
  准备表格。 一个读取成员然后保留它的最后一行，调用`more`现在停放在加载上
  参考。 当继承者是活的时，每个读取都按成员和查询名称重新绑定到它的当前
  参数，因为引用移动，并给出一个框架：从它的最后一行的差异，包括任何其他所有者
  在间隙中承诺。
-**暂存没有效果：**`self.queries`，`self.liveQuery`，`self.list`和`self.table`伸出惰性手柄;
  一个记录的`exposes`做或改变没有绑定，一个记录的列表读取和写入没有书签。
- 商店的后端接口没有任何收益（`src/store/backend.ts`）：没有`RETURNING`，没有SQL特定的。 A
  probe（3.3）是一个普通的编译读取。

### 3.3跳过测试

读取**取决于**这些列。 自己的表：它的条件，它的顺序，`map`得到的（`reads`），以及
连接或`exists`匹配的那些。 一个`exists`集合的表：匹配的列和内部条件的。
连接集的表：其键和读取条件、顺序和`partnerReads`的伙伴列。 一个计数
仅取决于条件和匹配列。

读取保留其获取的行的键，**超过其绑定的键包括**，并为每个行保留值
在自己的列中，它与其他表匹配（对于连接：合作伙伴的键）。 它的**范围**是它的书签，切
在该行的位置超过其边界时，有一个。 一个不属于提取行的行，并与
他们都没有决定结果。

**跳过通过写入之前的行和之后的行来证明结果不变。**之前：保存的钥匙
和匹配的值。 后面：**探测**，R自己的语句，它的条件和范围，加上一个相等
这将自己的表限制为写入行对的行，要求一行。 对于写入自己的表
这是自己的键;对于写入连接或`exists`表，自己的列与之匹配。 没有排：在
不写任何写入的行对在R.这是确切的，因为数据库评估真实的条件;
没有第二个评估者。 它只在输入相等值的地方使用：匹配的列，在列之后
R自己的`where`术语与`eq`或`inArray`一起修复，是自己表的键或其键之一的前导前缀
索引（在编译读取时决定;没有它的读取重新运行）。 它运行在提交步骤后
写入并计数为`chord.query.probes`。 团队页面：a touch of session s询问"是否有团队行`(Y, S)`
谁的会话通过此页面的条件？"，一个键查找，而不是读取团队的300行。

当R有一个结果（读取加载或失败永远不会）时，键K的单键写入被**跳过**用于读取R
跳过）并且其中一个持有，由表在R中的角色决定:

| 表是R的 | 跳过时 |
| --- | --- |
| 任何 | 一个`update`，它没有指定R在该表中所依赖的列 |
| 自己的桌子 | K不在R的键中，并且：一个`update`，它没有分配R的条件、顺序或匹配列（行不能进入）；或者K的探测没有发现任何行 |
| `exists`套装 | **每个匹配的set列都是set键的一部分**（前后有相同行的行对），R的提取行都没有这些值，它们的探测没有发现任何行 |
| 加入集 | K是R获取行的没有伙伴键，并且：一个`update`，它没有分配R的条件或顺序的伙伴列；或者K的探测没有找到行 |

-**前面的值未知且重要的地方，R重新运行。**集合键之外的匹配集合列可能
  已经被`update`或替换`put`重新指向：它之前配对的行是未知的。 第三轮
  情况：从S1移到S2的引脚必须重新运行S1的读取。
- 一个`exists`通过该密钥匹配在一个加入的伙伴的密钥对上；在另一个伙伴列上，或在里面
  另一个`exists`，它是未知的：R重新运行。
- 只有在每次使用时，才会跳过r使用多次的表（两个`exists`;own和`exists`）。
- 计数没有键：只有行"任何"跳过它。
- R的键是这个提交组中的最新结果**的键**（S18）：在
  组有该步骤的结果;一个回滚组丢弃它们，单独重播计算它们自己。
- `updateWhere`：当它分配R在该表中不依赖的列时跳过。 `deleteWhere`，主机数据
  导入或删除：表的每次读取都会重新运行。
- 指南：一个`update`告诉读者哪些列改变了;一个`put`告诉他们什么，所以每个读取探针。 A
  触摸是它改变的列的`update`。

跳过的读取行和`more`是准确的；测试13a检查每个跳过一次新的运行。 第1轮的拦截器
案例：成员加入他们的项目，映射到它的描述；单独的描述的更新重新运行（a
合作伙伴列`map`获取，项目一行的合作伙伴键）。 第2轮：将成员重新指向另一个项目
分配一个匹配列，因此它重新运行。

## 4. C.名单

>由"列表是其查询的行通过一端"决定取代一个源(2026-11-27,ERNDL-1177);
>设计§11"列表"）：列表是一个窗口，通过一端，其次是关键;没有页面，剪切，合并，尾部或溢出。
 下面的文字是切片的原始规格.

**问题。**"加载更多"必须只发送新行，加载的行必须保持活动状态，并重新排序（按最后一个列表
触摸）必须不留空隙，不重复。 通过计数或位置的范围不能做到这一点：当一行移动到
顶部，"前50"将其旧的最后一行丢失为没有页面。 和一个看到很多行中很少的人（一个有两个的客人
股票，一个小团队的成员）不能为许多人付费：一个由`exists`过滤的列表将整个应用程序引导到
每次跑步。

**解决方案。**页面以固定书签为界，并按顺序平铺。 列表读取一个命名查询或多个
一个订单，每个驱动的人有什么，合并成一个列表。

```ts
// one remote object per screen: `view` is the screen's own id (a fresh id is a fresh list)
export const SessionsList = remote("sessions.list", { version: 1, params: { app: str(), view: str() }, hostAddress: () => Server(),
	variants: { list: { state: { list: listOf(SessionRow) }, methods: { more: method() } } } });
host.serve(SessionsList, ({ app }, principal, _admitted, self) => {
	const me = personOf(principal), access = self.get(PersonAccess, { person: me });                      // §8
	const list = self.list("sessions", [
		// the member's rule in this app: dense, by the app's own index; `NOTHING` (an empty `or`) for a person who is no member
		[self.get(SessionsStore, {}).sessions.visible, self.derive([access.rules], ([rules]) => ({ app, condition: rules[app] ?? NOTHING }))],
		// the person's shares: few rows, joined with their sessions
		[self.get(PeopleStore, {}).shares.sessionsOf, self.derive([access.condition], ([condition]) => ({ app, person: me, condition }))],
	], { first: 50 });
	return { variant: "list", members: { list: list.value, more: (ctx) => list.more(ctx) } };
}, { admit: signedIn, linger: 30_000 });
```

-**`list.value`**是`Watchable<{ rows, moreAfter }>`：按顺序连接的页面行；一个普通的成员国。
-**源**是一个项目类型的`[namedQuery, args]`对；`args`可以跟随一个值。 有几个，每个
  查询的顺序具有相同的列类型和方向，**以它们共享的一个列集的键结束**（
  它自己的表，当它暴露了集合，它加入的集合，否则）。 在每个订单值中相等的行是
  然后一行，无论他们来自哪里（一个人的两个团队中的一个会话，或者共享，也在一个团队中）;
  第一个来源的项目被保留。 列表打开时检查（`invalid/args`）。 一个来源不需要这样的顺序。
-**司机发现，条件决定。**每个源都是从该人拥有的行（他们的团队，他们的
  分享，他们创造了什么），并将该人的整个条件应用于会话（§6）。 一侧陈旧的一排
  表授予什么。 指南：`exists`永远不是列表的选择性部分。
-**书签**是顺序的值（用自己的键最后一个源，今天作为游标,
  `src/store/query.ts:83-118`)。 对象在其尝试中按列表的名称（每个对象唯一）保留它们,
  因此，它们在重新加载和入场重建（构建为对象自己的内存，而不是文档）中幸存下来。
-**页。**第1页是`(start, b1]`，第2页是`(b1, b2]`，以此类推；**最后一页没有上层书签**。 一页
  是一个实时读取每个来源之间的书签，注册与他们的商店和任何人共享
  else;读取的行合并在通道中。 `through`是`after`的包容镜
  (`src/store/sql.ts:168-189`)。 一个代码路径：一个源，一个页面和一个空列表像任何一样平铺。
-**最后一页**在最后一个书签后读取每个源的`first + 1`行，并显示合并到其
  第`first`行，永远不会超过源的最后一行其极限切割。 一个空列表和一个短列表是最后一页
  没有或很少的行：到达它们后面的行在其范围内。 当运行在页面后面找到一行时
  显示，其bound固定在最后显示的行，`moreAfter`变为true，列表以有界页面结束
  直到`more`被调用。 **`moreAfter`真的可能是过时的**（后面的行被删除了）：`more`
  加载没有任何东西会变成错误，并留下一个空的最后一页，在它的末尾打开。
-**`more()`**打开下一个最后一页：每个源一次读取`first + 1`行。 每个列表一次运行一个调用;
  当最后一页是打开的，没有更多的加载。
-**重新排序。**在第3页中触摸的一行离开第3页的范围进入第1页;两者都在该提交中重新运行并
  在其批次中采用;加入的值通过一次移动而改变。
-**拆分和合并发生在采用，从刚刚读取的行，没有I/O，**所以没有帧丢失加载
  行。 具有多于`2 × first`行的有界页面在其自己的行处被切割成`first`的页面。 邻居
  最多`first`行一起成为一个，一个开放的最后一页与它的邻居。
-**一个运行属于它读取的间隔，而不是一个页面。**它的采用取代了源的行
  无论页面现在复盖它的间隔，然后页面拆分和合并。 在提交组中，计算每个运行
  在任何采用之前：当第一个提交的采用合并页面P和Q时，第二个提交运行q的旧
  interval替换了合并页面的Q部分，没有其他内容;在拆分后，它以相同的方式切割。
-**溢出。**读取最多返回`max = 4 × first`行。 到达它的运行（批量写入）如上所述被剪切,
  其范围的其余部分将成为下一个加载的另一个页面。 直到它有，**列表的值结束于
  切和`moreAfter`是真的**：前缀，从来没有一个洞。 剪切后面的页面保持打开并返回。
-**跟随值的参数，以及提供程序的重新启动：**该源的读取用书签重新打开
  保持，并且列表在一个帧中切换，一旦每个帧都有其第一个结果；一个失败失败列表的值,
  最后一行。 当新查询的顺序不是书签时（游标被拒绝），列表就会开始
  再次与第一页。
-**重新加载列表的对象。**在提交时运行的`more`是旧的工作：它在旧的尝试和
  它的书签在印章之前的文档中；在印章处仍在运行的页面加载被删除。 继任者
  按名称查找文档，根据查询顺序检查书签，打开页面并上线一次
  每个读取都有它的第一个结果：持有者得到一个框架，而不是一个空列表或第一页单独。 旧的
  尝试的页面只有在继承者的绑定之后才被释放，所以只有它们持有的提供者不会结束
  （设计§21），也是当提供者在同一个提交中重新加载时。 登台失败的插件保留其列表
  未动。
-**重新保持发送列表已加载的所有内容**（接受）。 想要更少的屏幕需要一个新的`view` id。
- 源在工厂中是固定的;只有它们的参数遵循值（R22）。

## 5. D.列集，`exists`，一对一连接

**边界规则。**两个表仅通过与另一个集合的键或它声明的索引相等来匹配
（`exists`的前导前缀，连接的整个键）。 两个表之间没有其他条件。

```ts
// the owning plugin's contract file, once
export const SessionColumns = defineColumns("sessions.columns", {
	columns: { id: host(Session), app: str(), title: str(), creator: str(), private: bool(), state: str(), lastTouch: int(), archivedAt: opt(int()) },
	key: ["id"] });
export const TeamSessions = defineColumns("club.team-sessions", {
	columns: { team: str(), session: host(Session) }, key: ["team", "session"], indexes: { ofSession: ["session"] } });
// its server file: the table spreads the public columns in and says so
const Rows = defineTable("sessions.rows", { version: 3, columns: { ...SessionColumns.columns, cwd: str() },
	key: ["id"], indexes: { byApp: ["app", "lastTouch"] }, exposes: SessionColumns });

exists(TeamSessions, { session: s.id }, (t) => inArray(t.team, teams))            // matched by the declared index `ofSession`
existsNode(SessionColumns, { id: n.session }, node)                               // the inner condition as data (§6)
query(TeamRows).where((t) => eq(t.team, team)).join(SessionColumns, (t) => ({ id: t.session }))
	.where((_t, session) => eq(session.app, "club")).orderBy((_t, session) => session.lastTouch, "desc")
```

- 列集名称标量列，其**键**和**索引**其他可能匹配。 `defineTable`检查
  `exposes`在声明（具有相同定义的列，相同的键，每个索引的一个前导前缀
  表的）。 **两个表暴露一个集合名称是一个声明错误**命名两者。 没有版本。
-**绑定**（将名称设置为SQL表）遵循提交的代码：在所有者首次声明
  表，保持在其重新加载，移动或删除在重新加载的提交时，新的代码公开集从
  另一张桌子或根本没有。 对一个没有人服务的集合的读取失败`unavailable`，当一个出现时重新运行。
  闭包规则不包括集合：它们在读取打开时被检查。 绑定保存表的名称和
  定义，永远不要尝试的句柄：没有任何密封的尝试可以通过它到达。
-**当一个绑定的表还没有准备好**时，对它的其他所有者的读取被保留：不运行，他们的行被保留。 不是
  准备就绪是：尚未创建（集合移动到其后继者尚未准备的表中），或迁移（`evolveTable`,
  设计§10，由目录的Durable`state: "migrating"`，`src/store/catalog.ts:15`，所以失败的迁移停留
  举行）。 迁移的块不是事务的写入，而是两个块之间另一个所有者的提交
  会读取一个半迁移的表。 当表准备就绪时，每个打开的读取都被重新验证（每个
  它使用的列，按名称和类型;不匹配失败它`invalid/args`命名列），重新编译并运行一次。 一个编译
  或者验证错误永远不会到达后端。 失败的迁移导致其所有者失败（设计§9）和
  这些读取保持，它们的行保持，直到稍后重新加载使表准备就绪（如此构建;显示它们失败
  `unavailable`为结转）。 主机数据导入或删除等待迁移，作为激活的负载
  阶段确实如此。
-**`exists`**当集合的表在满足
  条件（可选）。 没有重复；`not(exists(…))`是它的否定；它可以嵌套（在`whereNode`的
  深度绑定）。 它的匹配是集合键或声明索引的前导前缀。 一个匹配的`NULL`
  列（`opt`列）不匹配任何内容：`exists`为false，连接将删除该行。
-**`join`**将每行与该键的一行配对：一个内部连接，从查询自己的表（SQL）驱动
  被渲染，因此规划器无法对其重新排序）。 合作伙伴的列可以比较，订购并交给
  `map`(`partnerReads`)。 匹配复盖集合的整个键；每个查询最多连接一次集合。
- 在两者中，匹配的列具有相同的类型（主机列相同的类型）;其他任何东西都是`invalid/args`命名
  列并列出集的键和索引。 编译形式`{ exists: [setName, [[setColumn, column], …],
  WhereNode | null] }`; a partner's column is `setName:column`在条件，订单和游标。
  `updateWhere`，`deleteWhere`和交易中的条件都不需要。
- 读取的任何表的提交都可以在所有者的步骤中重新运行它。 主机数据导入和删除重新运行每
  读取具有地址类型的主机列的表。

## 6. E.作为数据的条件

```ts
compile(SessionColumns, condition): WhereNode            // over compileWhere (src/store/expression.ts:218): plain JSON data
query(Table).whereNode(SessionColumns, node)             // in a builder; `SessionColumns` is the query's own table's set or a joined one
existsNode(SessionColumns, match, node)                  // in a builder: `exists` with a node as its inner condition
```

- `whereNode`将节点应用于查询的任何一侧。 在一个连接集上，它的列成为
  伙伴的，并且其中的一个`exists`在伙伴的列上匹配。
- `existsNode`是指可能指向人必须能够看到的东西的行（带有
  可选会话，§8）。
-**信任边界。**`whereNode`和`existsNode`在呈现任何内容之前验证整个节点：每个节点一个已知类型,
  操作数形状和类型，编码的主机操作数，集合中的每列，每个`exists`匹配规则，深度
  绑定。 失败是`invalid/args`。
-**条件仅由服务器代码构建。**客户端发送值（一个应用程序id，一个团队）;指南是这样说的。
-**无子字符串过滤器。**唯一的文本运算符是`prefix`。 在您键入时进行筛选
  插件的方法，它的命中读取一个命名的查询（§9）;指南是这样说的，并说永远不要阅读所有内容和
  过滤器中的一个。
-**主机数据删除仅限于一个插件：**`host.deleteHostData(address, ctx, { plugin })`删除
  地址的记录和行只在插件的对象拥有的，在一个提交。

## 7. 成本和垃圾

绑定限制了运行**返回**的行。 它**读取**的内容取决于其顺序和条件可以使用的索引,
每次运行都会阻塞它的主机：商店的后端是同步的。

| 哪里 | 工作 |
| --- | --- |
| 写一个表的提交没有活读 | 每个写入表一个地图查找（今天） |
| 用R读取写表的提交 | 每次读取的跳过测试：一组查找，然后最多一个键控探针（在SQLite中测量约2μs）;每次读取的运行未跳过;`chord.query.runs`，`chord.query.probes`，`chord.query.skips`。 在读取中线性分配的列不能排除 |
| 列表的一页 | 一个在订单的索引中查找，那么索引不能排除在其书签之间的表的每一行 |
| `exists` | 每行测试一个索引探针，在其内部条件成立之前，它可能会传递该前缀的几行 |
| a加入 | 自己的条件允许的自己的行，每个键查找一个，当订单使用伙伴列时进行排序 |
| 一份清单 | 每页和源读取；触摸重新运行左页和第一页 |
| 一个计数 | 每行匹配其条件，在每次重新运行 |
| 承认的对象 | 其入场的引用和派生;每个更改的值多一次尝试 |
| 路线入场 | 每个（委托人，地址）一个决定，持有 |

-**索引规则。**命名的查询名称，在注释中，索引其顺序和条件的选择性部分运行
  上。 查询扫描是否通过针对SQLite后端的计划测试和§9的数字来检查;`chord.query.
  rows`（返回到Chord的行）仅测量输出。
-**一列上的`inArray`与另一列上的订单一起走订单的索引。**测量：侧边栏的"工作,
  等待或失败，最后一次触摸"在2.3毫秒内读取10,000行；按状态排序，然后最后一次触摸，0.07毫秒。
  §8的命名查询有一个计划测试。
- 由合作伙伴的列（团队页面）排序的列表在每次运行中读取和排序其所有驱动程序的行。 一个写
  在合作伙伴表中的其他地方，该列的成本是一个探测，而不是一个运行。 没有值被复制到
  列表自己的行。
- GC测试：在最后一个读取器结束后，没有任何读取，页面，列表，丢弃的绑定或路由决定
  可到达。

## 8. 工作示例（p3的代码，用于测试设计）

**访问：每个应用程序一个规则，作为条件;没有id列表，没有上限。**

```ts
export type AppEntry = { readonly id: string; readonly shares: boolean;
	visible(member: Member, s: typeof SessionColumns.refs): Condition | undefined;       // undefined: all of the app's sessions
	mode(member: Member, session: PublicSession): "read" | "write" };
// family: private is private to its creator, parents included
self.contribute(Apps, { id: "family", shares: true, visible: (m, s) => or(eq(s.private, false), eq(s.creator, m.person)), mode: () => "write" });
// club: the sessions of the member's teams, and what the member created
self.contribute(Apps, { id: "club", shares: false,
	visible: (m, s) => or(eq(s.creator, m.person), exists(TeamSessions, { session: s.id }, (t) => inArray(t.team, teamsOf(m)))), mode: (m) => (m.role === "coach" ? "write" : "read") });

host.serve(PersonAccess, ({ person }, self) => {                         // local, on the server
	const members = self.liveQuery(self.get(PeopleStore, {}).members.ofPerson, { person }, { first: 100 });   // one row per app
	const mine = self.derive([members], ([m]) => {
		if (m.more) throw new Error("apps: more memberships than this reads");            // a source of access fails closed
		return m.rows; });
	const app = SessionColumns.refs.app, apps = self.registry(Apps);
	return { members,
		// app id -> the member's rule alone: what a list's dense source walks (§4)
		rules: self.derive([mine, apps], ([rows, all]) => Object.fromEntries(rows.map((m) => [m.app, compile(SessionColumns, ruleOf(all, m))]))),
		// everything the person may see: what every source and every single read is checked by
		condition: self.derive([mine, apps], ([rows, all]) => compile(SessionColumns, or(
			...rows.map((m) => and(eq(app, m.app), ruleOf(all, m))),
			and(inArray(app, sharing(all)), exists(Shares, { session: SessionColumns.refs.id }, (x) => eq(x.person, person)))))) };
});
```

一个新的共享不会改变任何条件：共享行被写入，并且根据§3.3的`exists`子句，只有该人的读取
重新运行。

**一个会话的答案，跳到它的工作人员，路由。**

```ts
host.serve(SessionAnswer, ({ session, person }, self) => {               // local, on the server
	const access = self.get(PersonAccess, { person });
	const people = self.get(PeopleStore, {});
	const one = self.liveQuery(self.get(SessionsStore, {}).sessions.one,
		self.derive([access.condition], ([condition]) => ({ condition, id: session })), { first: 1 });
	const share = self.liveQuery(people.shares.one, { person, session }, { first: 1 });
	return { admitted: self.derive([one, share, access.members, self.registry(Apps)], ([found, x, m, apps]) =>
		found.rows.length === 0 ? deny("no access") : allow({ mode: modeOf(found.rows[0], m.rows, x.rows[0], apps) })) };
});
// the app's API owns the contracts the worker and the route read (`SessionAdmission`, `SessionRoute`); the sessions plugin serves them
host.serve(SessionAdmission, ({ session, person }, principal, self) => {  // remote on the server
	if (principal.kind !== "worker" || principal.session !== session) throw forbidden("the session's worker only");
	return { variant: "worker", members: { admitted: self.get(SessionAnswer, { session, person }).admitted } };
});
host.serve(PersonHere, ({ session, person }, self) => ({ admitted: self.get(SessionAdmission, { session, person }).admitted }));   // local, on the worker
const inSession = ({ session }, principal, self) =>
	principal.kind === "owner" ? constant(allow({ mode: "owner" })) : principal.kind === "server" ? constant(allow({ mode: "server" }))
	: principal.kind === "person" ? self.get(PersonHere, { session, person: principal.id }).admitted : constant(deny("no access"));
host.serve(Transcript, ({ conversation }, _principal, admitted, self) =>
	admitted.mode === "read" ? { variant: "viewer", members: viewer(conversation, self) } : { variant: "participant", members: participant(conversation, self) },
	{ admit: inSession });
// base code (the workers component's `admit`): nobody denied starts a worker; `SessionRoute` is local, on the server, over `SessionAnswer`
admit: (principal, address, self) => principal.kind === "person"
	? self.derive([self.get(SessionRoute, { session: address.params.id, person: principal.id }).admitted], ([a]) => (a.kind === "allow" ? allow(null) : a))
	: constant(allow(null)),
```

Max从家族中移除：他的成员行去了，他的条件改变了，`one`重新打开并且是空的，答案是
`deny`：他的成绩单被封了，它的电话拒绝了`forbidden/revoked`，路由解除了他的持有。

**俱乐部：会员名单和球队页面，**都是由俱乐部的边桌驱动的，按会议的顺序排列
最后一次触摸，会话的当前应用程序检查。 团队页面的团队来自入场。

```ts
const teamSessions = self.queries(teamRows, { map: (_row, session) => sessionItem(session), reads: [], partnerReads: ["id", "title", "state", "lastTouch"] }, {
	ofTeams: ({ teams, condition }) => query(TeamRows).where((t) => inArray(t.team, teams))  // key (team, session): a probe by session is one lookup per team
		.join(SessionColumns, (t) => ({ id: t.session }))
		.where((_t, session) => and(eq(session.app, "club"), isNull(session.archivedAt)))   // a session that moved to another app is gone at once
		.whereNode(SessionColumns, condition)                                              // the person's access, on the joined side
		.orderBy((_t, session) => session.lastTouch, "desc").orderBy((_t, session) => session.id, "desc"),
});
host.serve(ClubSessions, (_params, principal, _admitted, self) => {      // a member's sessions: their teams', and what they created
	const me = personOf(principal), access = self.get(PersonAccess, { person: me });
	const list = self.list("mine", [
		[self.get(ClubStore, {}).teamSessions.ofTeams, self.derive([access.members, access.condition], ([m, condition]) => ({ teams: clubTeams(m.rows), condition }))],
		[self.get(SessionsStore, {}).sessions.createdBy, self.derive([access.condition], ([condition]) => ({ app: "club", person: me, condition }))],
	], { first: 50 });                                                  // a session in two of the teams, or created and in a team, is one row
	return { variant: "list", members: { list: list.value, more: (ctx) => list.more(ctx) } };
}, { admit: signedIn });
const inTeam = ({ team }, principal, self) => principal.kind === "owner" ? constant(allow({ team }))
	: self.derive([self.get(PersonAccess, { person: principal.id }).members], ([m]) =>
		clubTeams(m.rows).includes(team) ? allow({ team }) : deny("not your team"));
host.serve(TeamPage, (_params, principal, admitted, self) => {
	const teams = self.get(ClubStore, {}).teamSessions.ofTeams;
	const args = self.derive([conditionOf(self, principal)], ([condition]) => ({ teams: [admitted.team], condition }));
	const list = self.list("team", [[teams, args]], { first: 50 });
	return { variant: "list", members: { list: list.value, more: (ctx) => list.more(ctx),
		count: self.count(teams, args) } };                             // "u12 · 300 sessions": reads the team's rows on each re-run
}, { admit: inTeam });
```

每运行一个页面，对于一个c俱乐部中的一组T会话（单独的SQLite，在内存中，在开发服务器上;
Chord的解码和扩散排在首位）:

|  | 从团队的行驱动（上图） | `exists`，最后一次触摸走俱乐部 |
| --- | --- | --- |
| 阅读 | T行，t查找，一种T | 约50×C/T行，每个探头一个 |
| T = 20, C = 3,000 | 0.02毫秒 | 1.1毫秒 |
| T = 300, C = 3,000 | 0.21毫秒 | 0.26毫秒 |
| 3000股中有2股的客人，由股带动 | 0.003毫秒 | 0.85毫秒 |
| 俱乐部其他地方的会议 | 一个探头（0.003ms以下） | 一个探头 |
| 重新运行其第一页上 | 写了一个团队行；一个团队的会议感动了 | 一个可见的会话触摸 |

**侧边栏的工作集：**四个小列表合并在内存中，而不是一个`or`（没有索引服务）。

```ts
host.serve(Sidebar, (_params, principal, _admitted, self) => {
	const hour = self.writable(hourNow());
	self.onLive(async (ctx) => { for (;;) { await sleep(untilNextHour(), ctx); hour.set(hourNow()); } });
	const condition = conditionOf(self, principal), sessions = self.get(SessionsStore, {}).sessions, me = personOf(principal);
	const mine = self.derive([condition], ([c]) => ({ person: me, condition: c }));
	const lists = {
		active: self.list("active", [[sessions.inStates, self.derive([condition], ([c]) => ({ condition: c, states: ["working", "waiting", "failed"] }))]], { first: 50 }),
		recent: self.list("recent", [[sessions.since, self.derive([condition, hour], ([c, h]) => ({ condition: c, since: h - WINDOW }))]], { first: 50 }),
		pinned: self.list("pinned", [[self.get(Pins, {}).pins.ofPerson, mine]], { first: 50 }),
		unread: self.list("unread", [[self.get(Reads, {}).marks.ofPerson, mine]], { first: 50 }) };
	return { variant: "person", members: {
		sections: self.derive([lists.active.value, lists.recent.value, lists.pinned.value, lists.unread.value, self.registry(Groupings)], sectionsOf),
		more: (which, ctx) => lists[which].more(ctx) } };
}, { admit: signedIn });
// Pins (Reads alike): the person's own rows drive, the condition decides, the order is the row's own column
ofPerson: ({ person, condition }) => query(PinRows).where((p) => eq(p.person, person))      // key (person, session)
	.join(SessionColumns, (p) => ({ id: p.session })).whereNode(SessionColumns, condition).orderBy((p) => p.pinnedAt, "desc"),
// sessions.inStates orders by state, then last touch: index (state, lastTouch); by last touch alone it walks every session (§7)
```

- 别针和标记是**人的**：`person`是工厂从校长那里取来的参数，从不读出
  的条件。 另一个人的pin或标记是另一个键前缀，在这里什么都不重运行。
- 侧边栏是有界摘要。 `sectionsOf`对合并的行进行分组，并将每个列表的`moreAfter`传递到;`more`
  加载列表的下一页。 **每个部分的未读计数是从`unread`**的行计数的，并且是较低的
  绑定（"3+"），而该列表有更多。
- `active`和`recent`走什么是活跃的，什么是感动在窗口中，对于每个人来说，一个稀疏的
  包括：随着活动而增长，而不是历史（§9衡量客人的）。 把他们从一个人的
  团队和共享需要遵循值（结转）的来源。

**一个通知饲料**隐藏的项目，其会话的人不能再看到，并保持那些没有一个:

```ts
forPerson: ({ person, condition }) => query(Notes).where((n) => and(eq(n.person, person),
	or(isNull(n.session), existsNode(SessionColumns, { id: n.session }, condition)))).orderBy((n) => n.at, "desc"),
```

**会话移动到另一个应用程序：**会话插件更新行，然后调用`deleteHostData(address, ctx,
{ plugin: oldApp })`. Between the two commits the club's lists already exclude it (`session.app = "club"`）。

## 9. 验收：p3的普通屏幕

**数据。**10,000个会话行：3,000人的俱乐部（300人的十支球队和20人的一支球队），3,000人的家庭，4,000人存档
在其他地方;200工作，等待或失败;330在侧边栏的窗口中触摸;一个具有5,000个子 Agent的会话。

**一次打开（混合），**全部在服务器上:
- 10个家庭成员：一个侧边栏（四个列表）和家庭的列表（§4）每个;
- 10个俱乐部成员，每个在两个十个团队：一个侧边栏，俱乐部的名单和两个团队的页面每个，所以**20个团队
  页数**，每队两页;
- 家庭中有2股的客人和20人的团队成员：侧边栏和每个列表（及其团队页面）;
- 20名工人，每名工人在会议结束后。

**活动**是一个触摸：在一个300人的团队中进行俱乐部会议的`update(S, { lastTouch, state })`（一个`update`,
不是`put`），S在其团队页面和列表的第一页上，没有人固定和未读。

| 读取会话表 | 打开 | 触摸导致 |
| --- | --- | --- |
| 团队页面，第一页 | 21 | 2次跑步（S队），19次探测 |
| 团队页面计数 | 21 | nothing（未分配条件列） |
| 俱乐部名单，来源"团队" | 11 | 2次运行，9次探测 |
| 俱乐部名单，来源"创建" | 11 | 11探头 |
| 家庭名单，来源"规则" | 11 | 11探头 |
| 家庭名单，来源"股份" | 11 | 11探头 |
| 侧边栏：活动的，最近的 | 44 | 4次运行，40个探头 |
| 侧边栏：固定，未读 | 44 | 没有（顺序和条件列没有分配，S不在它们的行中） |
| 工人 | 20 | 1运行（其他：没有条件的`update`或它们不显示的行的顺序列） |
| **全部** |  | **9次运行，101个探头** |

***，**在开发服务器上（`test/bench/slice-14.ts`在错过一个时失败;一个电话被视为5
倍慢）。 两种，所以一个小姐说哪个出错了:
-**每次运行：**第一次加载或重新运行最多50行的页面**2ms**;驱动程序最多具有的页面
  20行最多**0.2ms**;一个探头最多**0.02ms**;
-**运行和探测的次数**事件导致：正是表的（`chord.query.runs`，`chord.query.probes`）;
- 和它们的总和：**一个普通的提交在混合的步骤最多5毫秒。**在十倍混合的步骤被报告
  没有预算（探针在开放读取中是线性的）。

**测量**(2026-11-15,`benchmarks.md`,与多个源列表的每个源作为自己的列表
）：9次运行，101个探针，3.5毫秒的触摸；一个探针4毫秒；每种读取在它的内部。
每次运行预算；十倍混合31毫秒；子代表：第一页0.64毫秒，一条消息0.6毫秒，26页
10,000次触摸后1,000个加载行。 这个估计是从：单独的SQLite（节点：内存中的sqlite，这个数据，2026-11-15）需要大约1.6毫秒的9
运行（一个团队页面0.21ms，一个俱乐部列表的团队源超过600行0.40ms，一个侧边栏列表在0.1ms以下）和
101个探针为0.3ms（每个0.6至2.6μs）。 Chord的解码，映射和扩散没有测量。 没有
探头相同的触摸运行约110次读取：14毫秒。

| # | 屏幕 | 密码 | 例子： | 必须持有 |
| --- | --- | --- | --- | --- |
| 1 | 侧边栏：最近，部分，每个部分的未读计数 | §8 `Sidebar` | `73-sidebar.ts` | 第一次加载在4×2毫秒内，对于客人来说也是如此；一个人看不到的一个会话的触摸：0运行；另一个人的pin或标记：0运行，一个探针；在三个部分上有120个标记，计数是较低的界限，直到`more`加载它们 |
| 2 | 具有密集规则的应用程序中的成员列表 | §4 `SessionsList` | `71-lists.ts` | 第一页2ms;`more`只发送插入;规则共享和可见的会话是一行 |
| 3 | **稀疏人：**3000人中有2股的客人；3000人俱乐部中20人一队的成员 | §4, §8 `ClubSessions` | `71-lists.ts`, `72-exists-and-joins.ts` | 第一页0.2毫秒（步行应用程序需要1毫秒并失败）；一个他们看不到的会话的触摸：0运行 |
| 4 | 团队页面，会话的应用程序检查，其计数 | §8 `TeamPage` | `72-exists-and-joins.ts` | 第一页2ms at T=300;表的数字;移动到另一个应用程序的会话在移动的框架中离开;计数在存档上重新运行，而不是在触摸上 |
| 5 | 在其会话之后的worker | `self.liveQuery(sessions.one, …, { first: 1 })`后面的`SessionAdmission` | `69-admission.ts` | 对任何其他会话的写入：0运行，0探测 |
| 6 | 一个会话的5,000个子 Agent | `children.ofSession`列表 | `71-lists.ts` | 第一页2毫秒；一条消息（一个孩子到顶部）5毫秒，加载了20页；页面计数保持在10,000个触摸范围内 |
| 7 | 在打开列表的情况下撤销共享链接 | 股票上的`deleteWhere`（§8） | `74-access.ts` | 提交在10毫秒内，每次读过股票表重新运行（报告）；只有受影响的人的值发生变化；他们的公开记录被拒绝 |
| 8 | 睡眠后重新连接 | 列表对象的重新持有 | `71-lists.ts` | 在`linger`中：一个`bound`与加载的内容；在它之后：第一页 |
| 9 | 在打开列表的情况下，重新加载存储、列集的发布者（通过迁移）和列表的对象 | §3.2, §5, §4 | `75-reload.ts` | 每个持有者一个帧；没有失败的成员；没有丢失或加倍的行；迁移期间的提交不会对该表进行读取 |
| 10 | 移动应用程序的会话 | §8 | `74-access.ts` | 每个提交在10毫秒内；旧的应用程序的行消失了；俱乐部的列表和旧的应用程序丢失了它，新的应用程序获得了它 |
| 11 | 通知提要 | §8 `forPerson` | `74-access.ts` | 一个项目，其会话丢失的人离开该提交；一个没有会话的项目停留；一个触摸：0运行，0探测（没有分配内部条件列） |

没有预算的报告：每个开放列表显示一个会话的触摸；一个俱乐部会话的存档（21个）
计数重新运行，SQLite中每个0.06ms）。 如果第一个被判断得太高，则结转的"维护一个页面
从书面行"是答案。

列表之外：成绩单（Durable的条目：按条目id相同的平铺，旧页面a方法的答案,
只有尾巴活着;它依赖于Durable的窗口视图，`slices.md`"Any slice"），并搜索和过滤为
你输入（搜索插件的方法，它的命中过滤与`sessions.visibleAmong`读取`page`）。

## 10. 测试（每个源文件一个文件，每个机制一个`describe`;通过内存遥测适配器保护成本）

**`contracts`**：`queries(...)`在远程合约中拒绝，重新暴露拒绝；没有`queries`的合约
保留其指纹，查询的参数模式在其中，`admission`不是;没有构建器的列表查询，
具有列出名称的架构的构建器，没有架构的私有查询：每个都拒绝;`evolve`的`admission`;`defineColumns`（键和索引命名其
columns,`json`:);`exposes`:一个缺少的列，另一种类型，另一个键，一个表缺少的索引，两个
暴露一个名称的表：每个表在声明时被拒绝。

**`store/expression`,`sql`,`evaluate`,`query`**:`exists`有和没有内部条件,嵌套,否定;
匹配的键，前缀，声明的索引，`str`键，复合键;**在列上的匹配，没有
那些拒绝，命名为**;其他类型或主机类型拒绝;`exists`和`join`在`updateWhere`中拒绝,
`deleteWhere`,`tx.page`;`join`:匹配短全键拒绝，一组两次拒绝，一行无
partner dropped，`where`和`orderBy`中的partner列，已加入订单的游标；计划从自己的
表（SQLite后端的计划测试）；`through`（包括`after`、降序、复合）；
全行`matches`和`applySet`不变；`whereNode`:an
未知种类，一个节点中的两种，一个错误的操作数类型，一个未编码的主机操作数，一个集合之外的列，一个
破碎的匹配规则，太深：每个`invalid/args`，没有到达后端；`whereNode`在一个连接的集合上，有一个
`exists`在伙伴上匹配；`existsNode`验证为`whereNode`；匹配列中的`NULL`匹配
什么都没有（`exists`错误，连接的行被删除）；探测的语句是有键的（计划测试一个自己的键，一个
join在`eq`前缀后的匹配，`exists`匹配），并且没有键控探针的读取被编译而没有键控探针。

**`store/live-query`**:
1. 打开：读取器处于活动状态之前的行；`more`；**当提交在队列中等待时打开的读取由
   它**;注册和采用之间的提交（较新的结果保持不变）;第一次运行失败
   读者`failed { waiting }`并治愈;拒绝的论点打破它。
2. `self.query`（旧形式）和一个命名的读过一个表：每个由一个提交重新运行一次；每个表的错误形式
   调用抛出命名另一个;所有者的私有命名查询;所有者自己的读取在其激活中打开。
3. shared：两个读取器，一个读取，相同的rows对象;最后一个版本释放它（GC）。
4. 投影：`map`只获取`reads`；未列出的列不存在；跳过未列出的列的更新
   列出的读取中的一行;重新运行。
5. 跳过，自己的表：`one`读取的另一个键（一个探测，没有运行）；一个非条件，非顺序的更新
   不在读取中的行的列（没有探测）；不能匹配的put和超出边界的行的put（a）
   探测未命中）；放入内部重新运行；删除不在键之间的键（探测未命中）；删除过去的行
   绑定重新运行;加载和失败的读取重新运行.
6. 跳过，`exists`：**由`update`和替换`put`从s1移动到S2的引脚重新运行s1和
   S2，也在`not(exists(…))`**下；为另一个会话写入的共享（它在密钥中匹配的列）
   应用程序：探测跳过该应用程序的列表;对于读取中的一行重新运行;匹配之外的set列的`update`
   没有探针就跳过内部条件；一个`exists`通过它与合作伙伴的关键探针匹配，
   另一个伙伴列重新运行；仅当两次使用时，才会跳过两次使用的表。
7. 跳过，加入：**只有`map`才能重新运行伙伴列的更新，而该项本身就是一个新对象**；
   合作伙伴更新更改顺序：**另一个团队的团队页面被一个探测跳过，会话的团队
   重新运行**；条件、订单和`partnerReads`之外的伙伴列跳过；**重新将一行指向另一行
   伙伴(`reads: []`)重新运行**；删除的伙伴删除该行；未键入探查的读取重新运行。
8. `updateWhere`无关跳过，相关重新运行；`deleteWhere`和主机数据导入删除重新全部运行。
9. 组提交：两个所有者在一个组中提交，每个顺序，用于`exists`读取和连接读取（一行）
   在第一个重新指向，该合作伙伴在第二个更新）;一个失败的早期运行;回滚和独奏重播。
10. 跟随值的参数：停放直到源有一个值；旧的结果直到新的被采用；,
    B，c与b失败;失败的新读取是失败的成员;第一个参数派生抛出。
11. 列集：未送达，然后送达；另一种类型的列在打开时读取失败。 （重新加载：17，18。)
13. 两个人：一个不能通过任何参数获得另一个的行（条件来自入场的来源）;
    使用相同的会话和不同的引脚和标记，每个只看到自己的，而另一个的写入运行和
    什么也不探测。
13a.**在跳过代码之前编写的oracle：**在随机运行的写入（`put`，`update`，`delete`，组提交）中，在自己的，加入和
    `exists`表，具有§8的每个形状的读取，每个跳过的读取等于其语句的新运行。
13b.`self.count`:exact;没有条件或匹配列的`update`是
    跳过，它的表的每个其他写入都会重新运行它;跟随值的参数;没有上限。

**`host/list`**：从一个读取开始的第一页；`more`只添加插入；两个`more`调用依次运行；一行移动
页面之间是一个移动;**在随机运行的每个发布帧之后**（触摸，插入，删除，批量
写入20×`first`，组提交，回滚，一个和三个源）该值是一个无间隙，无重复
true顺序的前缀，以及`moreAfter`为false时的整个顺序；`2 × first`处的拆分和合并更改
没有行;溢出显示带有`moreAfter`的前缀;页面计数保持有界。
- 最后一页：一个空列表，一个简短的列表，正好是`first`行（`moreAfter` false;每个后面附加一行
  出现，或限制页面并将`moreAfter`变为true）;有界最后一页后面的行删除：`moreAfter`
  保持true，`more`加载任何内容并将其变为false，然后出现后面的新行。
- 多个源：按顺序合并;一行两个源，一行两次在一个源中出现一次;一个源
  按其限制将页面限制在其他后面的行之前；一个源的`first + 1`行以上
  一个会话密钥，有和没有以后的会话（进度，一行，`moreAfter`）；一个源的重新运行
  只更改其行;
  列表打开时，拒绝不同列或方向的顺序，或不以一个共享集的密钥结尾;
  一个源的参数更改（一个帧）。
- 提交组，确定性：C1用`[A]`留下P，Q用`[B, C]`，C2改变C;**C1的采用合并P
  和Q，C2的运行为Q的旧区间更新C和没有其他**；两个订单；分裂，然后运行为旧的
  页面；与最后一页的合并；回滚和单独重放；比较完整的行，而不是id。
- 参数更改在一个帧中切换每个页面，一个失败的页面失败的值;另一个顺序再次开始;
  对象结束时释放的所有内容（GC）。 （重新加载：19。)

**`host/attempt`,`object`,`dependencies`,`staging`,`reference`,`route`;`remote/relay`;`node/workers`**:
14. 承认：拒绝然后允许通过直接持有和依赖的`self.get`（它治愈）;每行2.2的
    表;一个源，其继任者停泊(读者密封,然后重建);一个源的合同碰撞没有
    `accepts`在服务器首次推出时密封了它的读者，而`accepts`什么也不密封；一个未被理解的人承认
    在激活时报告具有声明错误的工厂;`denied`在旧拆卸完成之前显示;拒绝删除什么，以及`WatchHandle`的值
    保留；引用保留到继承者绑定；`self.job`拒绝；声明错误；排练
    指纹，无拒绝只类型;存在;流连忘返;`parked_long`沉默;`ref.retry()`。
15. 路由准入：在第一个允许之前没有`resolve`，也没有转发；被拒绝的持有启动没有主机；稍后允许
    绑定；拒绝解除绑定并拒绝飞行中的呼叫`forbidden/revoked`；**允许、拒绝、允许与旧的`bound`,
    `state`、`event`和同一链路上的呼叫应答：所有在`pong`之前丢弃，保持转发
    在它的id下，任何id的第二个保持不受干扰**；在传输中的活性`pong`不会结束
    栅栏；在`pong`之前的拒绝；在它之前丢失的链接；连续三次拒绝和允许；一个地址上的两个主体；一个失败的源离开
    绑定持有和失败新的;`RouteHandle.retry`与
    只有被拒绝的持有不启动主机；在其路由后面持有类型的承认失败`invalid/cycle`；`createWorkers`通过`admit`；一个决定多个持有（GC）。
16. 主机数据：`deleteHostData`与`plugin`在一次提交中留下其他插件的数据；读取其表
    重新运行。

**重新加载**(`test/host/reload-reads.test.ts`;每种情况也在页面、服务器和工作者重新加载套件中
设计§21）：没有消费者工厂再次在其中任何一个运行。
17. 商店的插件单独，在两个未改变的读者共享一个阅读，三个页面的列表和另一个所有者的
    加入读：一帧，相等时无；漏出期间旧工作的写入；**一写入。
    在密封和暂停之前**仍然刷新传出的读取，被发布为旧实例的
    最后，没有旧的语句在迁移的表上运行；在密封之间提交`exists`表的所有者
    继任者的第一次运行是在读者的一个框架;旧尝试的后期第一次运行或拆解
    不替换或删除继承者的注册；使用新的构建器；每个以后的提交运行每个
    读取一次；相等的结果不会发送任何信息；在切换过程中跨页重新排序不会留下间隙或重复；
    组提交越过重新启动;旧的句柄和注册收集. 表迁移也是如此。
18. 一个出版商的插件，在一个`exists`阅读器和另一个未改变的提供者的加入阅读器下：纯
    代码；一个未使用的列添加；一个已使用的列重命名、删除、重新键入（`invalid/args`在任何SQL之前，存储
    可用）；在具有第三个所有者提交的块之间进行的急切迁移（没有对表进行读取，一个
    在`ready`之后的帧）；一个失败的迁移（`unavailable`，在它的公告消失后保持，在
    一个固定的重新加载）；一个移动到其后继者尚未创建的表中的集合（持有，然后是一个帧）；`exposes`
    删除和恢复;类型删除并再次服务;分期
    失败（旧绑定仍然服务）；迁移期间主机数据导入和删除；未保留旧尝试。
19. 一个列表的插件单独，它的提供者单独，并且都在一次重新加载中，加载了三个页面，一个拆分，它的
    边界行删除和一个`more`开始：书签文档是相同的，每个范围完全注册
    一次，行等于每帧后的真实范围，没有第一页折叠;写入每个范围给出
    一次更新;重新加载添加的第二个列表;在间隙中调用或越过密封的`more`;暂存失败（没有任何变化）;回滚的组没有留下书签;另一个订单开始
    再次列出；在`linger`中重新持有得到恢复的页面；旧的页面和闭包收集。
20. 一个承认源的插件，一个承认对象的方法运行：一个平等的决定（方法）
    完成，工厂和它的土着不重建，源永远不会失去它的最后一个持有人）;一个改变
    价值，拒绝，失败和删除的源，每个也同时承认对象自己的旧尝试耗尽和
    当它打开一个本地的时候；一个在剪切时飞行的提交保持持久，并且在它之后没有任何东西被发布；
    分期和激活之间的拒绝；分期：`admit`记录无影响，彩排与相等
    通过的指纹和一个抛出的指纹（插件保持旧，关闭规则适用），没有另一个
    fingerprint or no value，只有新承认的分支在提交后才找到的依赖项。
21. 一个跨重新加载的路由准入，有一个活的工作者链接，两个主体和共享持有：源的
    插件重新加载到一个相等的允许（没有`resolve`，没有新的上游持有，调用完成）；拒绝（只有
    主体持有；拒绝和返回（围栏）；失败；删除和恢复；在`resolve`挂起时重新加载；
    路线重新加载（没有决定要求）；路线的一个新链接要求当前的决定；发布的决定与
    最后一次保留和旧源尝试收集。 使用新的`admit`重新启动服务器使用它（集成）。
22. 旧的和新的形式一起：一个所有者与一个`self.query`窗口和一个命名查询通读
    `self.liveQuery`和`self.list`由不变的消费者；在所有者重新加载之前、期间和之后提交;
    每个值保持其形状，每个读取每个提交运行一次，旧的注册收集;每个的暂存失败。

**`remote/hold`，`link/*`，`data/failure`**：`denied`在两个编解码器中;a，B，c在使用呼叫确认之前
之间；由第二个引用加入的被拒绝持有；被拒绝主体的`host.revoke`。

**例子:**`69-admission.ts`,`70-named-queries.ts`,`71-lists.ts`,`72-exists-and-joins.ts`,`73-sidebar.ts`,
`74-access.ts`，`75-reload.ts`（§9说每个显示）。 **基准：**`test/bench/slice-14.ts`，结果
`benchmarks.md`。

## 11. 它触及源头的地方

`contracts/schema.ts`，`declare.ts`，`evolve.ts`;一个新的`contracts/columns.ts`;`store/expression.ts`，`sql.ts`,
`evaluate.ts`，`query.ts`，`table.ts`;`store/live-query.ts`（命名为读取，计数，边界，共享），一个新的`store/skip.ts`（跳过测试和
探针），索引和`store/store.ts`中的设置绑定;`documents/transaction.ts`（步骤中选择的刷新）;一个新的
`host/list.ts`;`host/attempt.ts`,`object.ts`,`dependencies.ts`,`parked.ts`,`staging.ts`,`members.ts`,
`reference.ts`,`reference-source.ts`,`presence.ts`,`route.ts`,`host-data.ts`;`remote/hold.ts`,
`remote-object.ts`,`relay.ts`;`node/workers/workers.ts`;`link/message.ts`,`binary.ts`,`text.ts`,`channel.ts`(栅栏);
`data/failure.ts`;`telemetry.ts`;`docs/plugin-authoring.md`以及主机和存储READMEs。 现有来电者
`self.query`不改变。

## 12. 此切片添加的结转条目（`slices.md`），每个条目都带有将其带回的大小写

- 遵循一个值的列表的来源：当活动集时，从一个人的团队和共享驱动的侧边栏
  比散步还要快。
- 计数探测（条件列的每次写入都会重新运行）：热列后面的第一个计数。
- 一个活的`moreAfter`（一个有界的最后一页后面的一行读取）：一个屏幕，其中一个陈旧的"更多"被注意到。
- 探测前的内存评估器：由探测主导的提交步骤。
- `{ offset, count }`范围：必须跳转到某个位置的屏幕。
- 在书签处打开的列表，`more`开始时，`reset`：跳转到长列表中的一行的屏幕。
- `evolve`和`accepts`对命名查询进行编辑：与`queries`成员更改的第一个发布的合同。
- 从写入的行中维护一个页面而不是重新运行：§9的最坏情况数字，如果判断得太高。
- 左连接;聚合;`matches`：需要一个屏幕。
- 凹凸`PROTOCOL_VERSION`为`denied`与p3的第一个版本。
