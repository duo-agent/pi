# Chord：出厂前入场（设计，拟）

状态：在Opus、Astra、Sol和Fable5.2（他们的报告）进行首次审查后，p3会议提议的2026-11-13:
`/home/badlogic/chord-notes/research/p3-people-2026-11-13/admission-review-*.md`)。 没有建成。 它改变了design.md §6
（激活），§7（"没有异步激活保护"），§16（`serve`选项），§19（存在）和§21（暂存）。

## 0. 修订（业主，2026-11-14）：入场者将数据交给工厂

承认的原因是工厂是同步的：在构建调用者之前，它无法读取有关调用者的数据。
调用者的对象。 只返回一个级别（一个变体名称）会失败：入场读取该人的应用程序数据
(role,team,membership,shares)并扔掉，工厂激活后还要再读一遍。 所以:

-**`admit`返回`allow(value)`或`deny(reason)`，其中`value`是一个类型化的JSON值**合同声明（
  变体旁边的`admission`模式）。 变体是它的一个字段;其余的是对象需要的任何东西
  关于这个呼叫者（对于家庭应用程序：父母，他们的id，他们可能看到的私人会话的孩子）。
-**工厂获取值**而不是级别：`(params, principal, admitted, self)`。 它建立了呼叫者的
  来自它的成员，包括它的列表如何过滤行，因此对象内的列表不需要第二种机制。
-**更改：**等于最后一个（规范JSON）的重新计算值不会改变任何内容;不同的一个重新绑定
  调用方作为级别更改在第3节中执行。
-**不仅会话：**每个对象类型，一个应用程序自己的商店和对象包括，可能需要一个入场。 一个应用程序
  定义它的准入一次（在它的合同文件中），并为它的所有对象重用它，所以应用程序的每个对象
  从同样的答案开始"这个人是谁在这里"。
- 插件从不在主体类型上分支;他们读取承认的值。

仍然开放（业主，2026-11-14）：每个类型都可以选择入场（没有一个类型，没有检查它的工厂
为所有人服务）;路由在入场之前运行（一个将被拒绝的人仍然启动一个工人）;每个对象
为相同的答案制作自己的往返行程;更改密封并重建呼叫者的对象。

## 1. 问题

工厂仅同步地从params和principal决定其变体（原则3，§6，§7）;它声明的内容
（`self.get`，键控引脚，注册表）只有在返回后才具有值。 依赖于数据的访问因此没有
地点：p3的Tanja有一个私人聊天，会话`01jf`;Max，也在她的家人中，打开它。 他是否可以看到或发送
取决于服务器存储中的行（会话的应用程序、创建者、隐私）和家庭应用程序自己的数据
(成员)。 成绩单的工厂不能为他选择`participant`，`viewer`或`forbidden`。 每个解决方法
尝试过（加盖印章的主体，具有修订版的主体中的会话列表，结构化会话id，一个变体加一个
签入每个方法，工厂内部的`self.choose`）要么将数据移动到主体中，要么与Chord的
激活。

## 2. 变化

```ts
host.serve(Type, factory, { admit });            // the existing options object (it has `linger`)

type Admission<L extends string> = { readonly kind: "allow"; readonly level: L } | { readonly kind: "deny"; readonly reason: string };
export const allow = <L extends string>(level: L): Admission<L> => ({ kind: "allow", level });
export const deny = (reason: string): Admission<never> => ({ kind: "deny", reason });

/** Runs first in every attempt of the object. Its `self` declares only references, registries and derives. */
type Admit<C, P, L extends string> = (params: ParamsOf<C>, principal: P, self: AdmitSelf) => Readable<Admission<L>>;
/** With an admission, the factory gets the allowed level as an argument after the principal (fixed for the attempt). */
type AdmittedFactory<C, P, L extends string> = (params: ParamsOf<C>, principal: P, level: L, self: Self<P>) => Implementation<C>;
```

- `AdmitSelf`有`get`（引用;远程对象的`self.get`作为其主体，§4），`registry`和`derive`。
  没有本地，文档，表格，实时查询，例程，作业或贡献：入场决定，它什么都不拥有。
- 级别是一个字符串（变体名称是一个自然的选择），所以"更改"是`!==`和一个级别适合新旧代码。
- 只有`remote`合约接受承认（`local`对象没有主体）。

## 3. 语义

对象保持其身份（类型、参数、主键），并像今天一样存在于尝试中；每个尝试都是
承认，然后建成。

1. **承认。**承认类型的尝试首先运行`admit`（在`host/attempt.ts #activate`中，在`#declare`之前）:
   它的请求是绑定的，尝试用现有的停车（`loading`，`failed { waiting }`）停放在它们上面,
   `readyTimeout`暂停，键控引脚加载，`parked_long`，循环边缘）。
2. **决定。**随着每一个入学要求的生活和水合，决定被阅读:
   - `deny`：尝试停留，对象显示`failed { kind: "denied", error: forbidden(reason) }`，a
     新的失败类型：getter（`host.get`，`ctx.get`）立即拒绝；持有的引用保留；依赖于
     声明它保持停放（它不会中断：`host/dependencies.ts`将这种视为治疗）;a later
     `allow`像恢复的依赖一样唤醒尝试;
   - `allow(level)`：工厂与`level`一起运行，对象激活并像今天一样上线。
3. **观看。**从阅读开始，尝试遵循每个入学请求的决定和健康状况（州,
   keyed hydration，用户的成功），在尝试服务于另一个调用或发布之前同步检查:
   - 同一级别：没有任何反应（平等的重新计算永远不会重新启动）;
   - 另一个层次，`deny`，或一个不再活和水合的请求（一个丢失的链接，一个失败的注册表，一个
     （抛出）：尝试一次**密封**（`forbidden/revoked`到飞行中的呼叫和排队,
     交易被拒绝，事件停止；没有流失：撤回的权力立即停止），它的拆卸运行在
     背景（土着人接近，以`closeTimeout`为界；在印章停留前承认），以及一个新的
     尝试启动并重新运行`admit`（快速更改跳过中间值：每个生成计数器
     对象;只有最新的尝试发布）。
4. **持有者**始终停留在对象上：一个变化显示他们`loading`，然后是一个带有新变体的`bound`（
   现有的重新绑定路径；§7："重新持有可能绑定另一个变体"）；拒绝显示`failed { denied }`并下降
   它们的最后一个值（撤回的访问不能保持可读性）;之后的允许再次绑定它们。 A举行
   参考永远不会因为入场而结束;`host.revoke`仍然永远结束一切。
5. **Presence**(`host.references`)仅在对象的当前尝试被允许时列出持有者。
6. **流连忘返：**一个没有持有者的挥之不去的对象，其决定改变结束而不是重新启动。

## 4. 电线；电线

没有新的消息或字段。 快速变化（a→B→c在b被确认之前）需要每个确认绑定
栅栏在`remote/hold.ts #bindTo`（今天它保留了一个以前的名称表，所以用B的索引发送的调用可以是
由A解码）：每个未确认的`bound`保留一个`{ names, until }`，并由最新确认的解码。

## 5. 重新加载和暂存

-**Staging**针对记录`self`运行新的`admit`（其请求被记录为准备就绪和
  闭包规则）并用对象的当前级别排练新工厂;没有一个的对象（停放,
  否认，失败）不排练。 新旧代码必须接受相同级别的字符串（新工厂的级别
  不知道该对象的运行时激活失败，报告）。
-**提交**像今天一样重新启动对象：旧的尝试（旧的`admit`，旧的工厂）服务于旧的工作，直到它
  密封;继任者运行新的`admit`，然后是新工厂。 在排水过程中，一个决定的改变密封了旧的
  尝试一次了。

## 6. 它不是什么

- 不是路由检查：路由的`authorize`保持同步。 一个被录取的人仍然可以开始一个
  工人（它什么也得不到，工人闲着出来）。
- 跨主机不是瞬时的：在服务器上计算的决策到达具有下一个状态消息的worker;
  截止是当服务主机看到更改时。
- 不是一个权利框架：谁可以做什么是应用程序的代码，由招生阅读。

## 7. 在p3中的使用

负责人仅限身份：`{ kind: "person", id, name }`（和`{ kind: "owner" }`）。 角色、股份及
私有会话是数据。

```ts
// plugins/sessions (server): the session facts, and the decision a worker asks for
export const SessionsStore = local("sessions.store", { version: 1, params: {}, members: {
	facts: keyed(SessionFacts),                       // absent key: initial() = { kind: "absent" }
} });
export const SessionAccess = remote("sessions.access", { version: 1,
	params: { session: str(), person: str() },        // the person as data: a worker acts as itself upward (§4)
	hostAddress: () => Server(),
	variants: { worker: { state: { admission: AdmissionSchema } } } });

host.serve(SessionAccess, ({ session, person }, principal, self) => {
	if (principal.kind !== "worker" || principal.session !== session) throw forbidden("session workers only");
	const facts = self.get(SessionsStore, {}).facts.at(session);
	const apps = self.registry(Apps);
	return { variant: "worker", members: {
		admission: self.derive([facts, apps], ([f, table]) =>
			f.kind === "absent" ? deny("no access") : (table.get(f.app)?.value.access(person, f) ?? deny("no access"))),
	} };
});
```

```ts
// an app's rule changes with its data: its contribution is a writable the app replaces (registries follow it, §17)
host.serve(FamilyStore, (_params, self) => {
	const all = self.query(self.table(Members), query(Members), 200);
	const entry = self.writable(familyApp(all.value));
	self.on(all, ({ value }) => entry.set(familyApp(value)));
	self.contribute(Apps, entry);
	return {};
});
function familyApp(rows: readonly MemberRow[]): AppContribution {
	const member = (person: string) => rows.some((r) => r.person === person);
	return { id: "family", access: (person, f) =>
		f.private ? (f.creator === person ? allow("write") : deny("no access"))
		: member(person) ? allow("write") : deny("no access") };
}
```

```ts
// any session object on the worker: admitted per person
host.serve(Transcript, ({ session, conversation }, principal, level, self) =>
	level === "write" ? { variant: "participant", members: { /* … */ } } : { variant: "viewer", members: { /* … */ } },
{ admit: ({ session }, principal, self) =>
	principal.kind === "owner" ? constant(allow("write"))
	: principal.kind === "person" ? self.get(SessionAccess, { session, person: principal.id }).admission
	: constant(deny("no access")) });
```

Max打开`01jf`：他的成绩单尝试问`SessionAccess { 01jf, max }`，服务器回答`deny`，他看到"没有
访问"。 Tanja分享它：家庭应用程序的入口更改，`Apps`重新编译，派生答案`allow("read")`，他的
尝试醒来，他得到`viewer`。 她撤回它：`deny`，他的尝试被密封，他的参考显示`failed
{ denied }`。

## 8. 构建必须具有的测试

拒绝→允许通过直接持有和依赖的`self.get`；写→读与调用运行和排队;
尝试激活时的更改；源丢失和恢复（链接、注册表故障、抛出派生）；
插件在接纳更改期间重新加载；a→B→c在确认之前，在确认之间调用；最后一个版本
拒绝和逗留期间；两个共享引用与一个在重新绑定期间释放的引用；存在永远不会列出被拒绝的引用
持有者；被拒绝的委托人的`host.revoke`。
