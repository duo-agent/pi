# 切片8：注册管理机构和`host.root`（规格）

状态：**已建成**（2026-10-28；由同一四位评审员进行构建评审和两轮修复,
`/tmp/s8-build-review-*.md`，`/tmp/s8-build-rereview-*.md`)。 之前：准备构建（2026-10-27；D1-D3，注册表故障和s1-S3由所有者决定；两个规格审查,
`/tmp/s8-review{,2}-{astra,fable,opus,sol}.md`，未发现剩余阻滞剂；s3次后精炼：无值
在`load`之后，读取器立即失败，因为此处未提供类型的`self.get`）

8构建插件（注册表）之间的扩展点，更改的进程内值（`self.writable`），唤醒
失败对象的信号(`retryOn`)，以及代码外部对象的调用范围(`host.root`)。 Harness对象
是p3的基本代码;Chord仅在示例中显示它。

## 这个切片后应用程序可以做什么

```ts
// the defining plugin (e.g. http): the token, exported for other plugins
export const Http = defineRegistry<HttpContribution, Router>("chord.http", { version: 2 });   // shared: identity only
export default defineFacet((host, self) => {
  host.serve(Http, {                                              // the one provider (Q8), as for object types
    compose: (table, { report }) => buildRouter(table, report),   // pure; always a value; conflicts reported
    accepts: { 1: { contribution: (old: HttpContributionV1) => upgrade(old), value: (router) => routerV1(router) } },
  });
  host.serve(HttpServer, (_, self) => {
    const router = self.registry(Http);                           // a NativeWatchable of the composed value
    self.on(router, ({ value }, ctx) => …);
    return { … };
  });
});

// any plugin: a facet or a host-lifetime object contributes one value per registry
export default defineFacet((host, self) => {
  self.contribute(Http, { routes: { "GET /notes/export": exportNotes } });
});
host.serve(McpStore, (_, self) => {                               // local, empty params (R21)
  const ext = self.writable(mcpExtension([]));                    // an in-process value that changes
  self.contribute(HarnessExtensions, ext);
  self.on(mcp.tools, ({ value: tools }) => ext.set(mcpExtension(tools)));
  self.retryOn(self.registry(HarnessModels));                     // a model contribution wakes a failed attempt
  return {};
});

// code outside objects (a Durable tool, a CLI): a call scope
await host.root(async (ctx) => (await ctx.get(Notes, { session })).add(note, ctx), context);
```

## 1. 登记处

-**token 和提供者（D1，所有者，2026-10-27）：**token`defineRegistry<C, V>(name, { version })`是共享的，作为
  合约：它的名称（作为类型，`[a-z0-9@/._~-]`），贡献类型`C`，组合值类型`V`和
  版本捆绑插件是建立在. 定义插件的方面为它提供了`host.serve(R, {
  compose, accepts? })`，因为它服务于对象类型（与提供程序的适配器，从不在共享 token 中，如
  合同的`checkAccepts`）；主机上的第二个发球被拒绝；重新加载替换它（第7片）。

-**贡献者**（R21）：方面（按插件名称）和主机生存期对象（`local`，空参数：按插件名称和
  类型），每个注册表最多一个值；在一个平面设置中`self.contribute(R, value | Watchable | NativeWatchable)`
  或者这样一个对象的工厂（其他地方的类型错误;运行时的声明错误）。 一个方面的贡献是在
  加载插件时的表;一个对象从`live`直到它结束，失败或重新启动。
-**表：**一个不可变的`{ contributor, plugin, value }`列表，按插件名称排序，然后键入（永不加载）
  命令）；一个贡献带有它的 token 版本：一个较旧的 token 与声明的`accepts`一起被修改一次
  构建表时，没有适配器或较新适配器的较旧表将被遗漏并报告(`HostError`
  `contribution_refused { registry, plugin, version }`)。
-**贡献：**一个普通值，或一个Chord可观察（一个`writable`，一个派生，一个文档成员；另一个
  注册表的值也是如此，当第二个注册表服务或贡献时，一个注册表相互读取的周期被拒绝（被审计a2取代：被运行时守卫在第一个组合中捕获，报告`contribution_failed`）），然后作为表的依赖（它的变化重新计算），由Chord自己的标记识别；任何东西
  else是一个普通值，无论它有什么方法（Harness，会话句柄或运行时都作为普通值贡献
  值，不遵循；build review2026-10-27，替换"a foreign watchable is refused"）。 表的条目是`{ plugin, type?, version, value }`(`type` for
  一个对象贡献者;服务类型携带他们的插件名称）。
-**`compose(table, { report })`：**纯粹的，懒惰的派生：注册表的值在其表更改时被标记（a
  贡献者去现场或结束，一个可观察的贡献改变）和组成时，阅读或，而观看，在
  所有者的刷新（w4：从不由另一个所有者自己采用；提交步骤后的刷新是它运行的地方）。 第一个
  组成发生在发球处：一个`load`的facets设置发球和贡献，然后每个发球注册处
  在设置结束时在一个批处理中编写一次（一个空表也是如此），所以服务的注册表总是有
  任何对象激活之前的值。 `report(conflict)`转到`onError`作为`registry_conflict { registry, message,
  plugins }`，每个冲突事件一次。
-**失败（所有者，2026-10-27）：**贡献永远不会失败注册表。 一个值得关注和失败的贡献
  被排除在表之外并报告（`contribution_failed { registry, plugin, error }`），该表在没有
  它，一旦痊愈就回来了。 报告抛出（所有者的错误）的`compose`（`registry_failed { registry,
  error }`), the composed value's watches get a `failed` call, and `.value`保持最后一个好的组成（一个扩展
  点保持可用;他们保持自己的规则，`.value`（而失败）;下一个好的组成
  取代它。 在任何好的组合物`.value`引发错误之前。
-**没有提供程序**（定义插件未加载）：注册表没有值;贡献在
  表;它的服务组成它。
-**阅读是一种依赖（S3，所有者，2026-10-27："不是自我。登记处打算像自己一样等待。明白了吗？"):**
  工厂中的`self.registry(R)`将注册表声明为尝试的依赖项，因为`self.get`:activation等待
  直到它有一个值;一旦`load`的设置运行，没有值的注册表在重新加载（提供程序）之前无法获得一个值
  只附带一个插件），所以读者然后一次失败`transient`与`unavailable/undeclared`作为
  依赖的原因（因为此处未提供服务的类型的`self.get`立即失败，并且启动障碍等待no
  贡献），并在注册表获得其第一个值（R18）的那一刻重试;抛出的第一个`compose`失败
  它的读者以同样的方式。 它返回一个`RegistryValue<V>`（本机源：派生源，`on`源，`retryOn`源；从不
  state member);方法和例程在使用时读取`.value`。 一旦对象处于活动状态，注册表的后续故障
  （一个投掷`compose`）对它没有任何改变：`.value`保留了最后一个好的构图。 对象外部代码:
  `await host.registry(R, ctx)`以同样的方式等待。
-**旧读者（s2，所有者，2026-10-27）：**一个读者，其捆绑 token 的版本比提供者的版本更早
  组合值映射回`accepts[old].value`（每个组合和版本计算一次，而这样的
  reader存在）；如果没有该映射，或者对于比提供程序更新的reader，其依赖关系将失败
  `contract_mismatch`(报道)。 `accepts: { [old]: { contribution?: (old) => current, value?: (current) => old } }`。
  适配器是提供程序的代码，如`compose`：抛出该贡献的`contribution`适配器
  out（报告的`contribution_failed`）;一个抛出的`value`适配器仅失败该版本的值，根据a的规则
  抛出`compose`（它的读者保留最后一个好的映射值;在任何之前，该版本的读者等待
  激活失败`transient`，当映射值到达时重试）;当前读取器永远不会受到影响。
-**助手：**`keyed(table, entriesOf, report)`（一个地图，通过`report`报告的重复键，第一个由插件
  名获胜）和
  `ordered(table, itemsOf, orderOf?)`。
-**使用sites guard contributions**（Q8）：Chord的助手保留每个条目的插件名称;该指南显示捕获一个
  贡献的抛出和拒绝，报告插件，并继续。
-**登记处携带本地**（设计§17）：一个贡献可以是任何过程中的价值；一个条目的寿命完全一样长
  作为它的贡献者。

## 2. `self.writable(initial)`和本地源

一个`NativeWatchable<T>`与`set(value)`（身份比较：相同值的`set`通知没有人；一个新值是
新帧），由尝试拥有（与它一起丢弃;`set`在尝试的印章抛出`released`之后）;从来没有一个状态
成员；可用作贡献、派生源和`on`源。 `set`在批次内将其标记在那里;在外面，它
打开自己的批次。 `writable`，`RegistryValue`和`ref.state`（自slice3b以来的`NativeWatchable`，到目前为止不可派生：设计审计,
（2026-10-27）是本机源：批处理标记和派生依赖的一个基（`NativeSource`）；`self.derive`采用JSON和本机源（其类型和源解析器变宽），而
会员支票仍然拒绝当地人作为成员国.

## 3. `self.retryOn(...sources)`

在任何对象的工厂中，任何地方：Chord用对象拥有的watch跟随每个源（在其上下文下）,
被每个尝试的声明替换，在对象的末尾停止；GC测试），在工厂后立即安装
返回，在本地打开之前，所以失败的打开仍然有它们;在对象失败时对源的`value`调用
（`transient`或`broken`）重试它作为`ref.retry()`做（退避跳过，现在尝试，持有人告诉`loading`）;
激活时的呼叫被记住，如果尝试失败，则立即重试（决定S1）；在活动时被忽略。 资料来源
是那些独立于尝试的：`RegistryValue`，`constant`;其他任何东西（引用的成员,
相同尝试的`writable`）在运行时被拒绝（声明策略;TypeScript不能区分它们）。

**其中调用retry(D2,owner,2026-10-27):**只有`value`调用:一个源的新值唤醒一个失败的对象;一个
`failed`调用（一个抛出`compose`）什么都不做，它的下一个好的组合重试。

## 4. `host.root(fn, context, options?)`

**签名和保证（D3，所有者，2026-10-27;设计§26＃25）：**`host.root<T>(fn: (ctx: Ctx) => Promise<T>,
context: Context, options?: { principal?: P }): Promise<T>`. `fn`获取像处理程序的调用上下文：主机的
主体（或`options.principal`，受信任的同主机调用者的选择，作为Agent经过身份验证的基本代码
用户），这个主机的化身，`context`的遥测和中止信号链接，直到`fn`稳定
(`withLinkedAbortSignal`)，和`ctx.get`。 当`fn`建立或`context`中止时，调用上下文被密封:
`ctx.abortSignal`中止，`ctx.get`拒绝`released`，它采取的每一个引用释放（他们的调用拒绝
`released`，他们的watch结束），所以不合作的`fn`在下次使用Chord时失败，作为调用者之后的处理程序
取消;Chord之外的工作一直持续到那时。 `ctx.get`之前`load`解决停泊像任何参考;
`host.close`密封每个开放的根范围（主机保留它们），因此在`sleep(ms, ctx)`中等待的`fn`结束;`host.root`
后`host.close`拒绝`released`。 直到第9片才有自己的跨度.

- `chord(fn, context)`是p3对`host.root`的帮助者（设计§24）；Chord没有船舶。

## 5. 注册中心上的Durable（示例，p3的模式）

- Durable的`HarnessOptions.registry`取一个`RegistryReader`(`snapshot()`,`subscribe(listener)`,监听器
  每次发布后同步调用）。 一个`RegistryValue`提供了它的成分的同步观察者
  （`observe(observer, ctx)`，如Durable的`observeXXX`：`advance`在组成的flush内部，只记录；
  附加的观察者算作观看，所以懒惰的撰写为它运行）;Durable的
  `registryReader(value)`（在其`src`中）读取`snapshot()`中的`.value`并将`observe`转发到`subscribe`。 该
  harness对象使用`self.registry(...)`声明extensions注册表，因此它仅激活（并打开Durable
  一旦注册表具有值。 p3的`compose`构建Durable的快照而不抛出（重复的任务名称为
  报告和后来的扩展遗漏）。
-**Durable的视图从其他对象**（从6b结转）：打开Durable的对象将其Harness贡献给
  一个注册表（`HarnessRegistry`，p3的）;另一个对象在其工厂中声明它，并通过其值跟随视图:

  ```ts
  const harness = self.registry(HarnessRegistry);          // a dependency: activation waits for it
  self.retryOn(harness);                                   // the new harness's contribution wakes the failed follower
  const view = self.follow((observer, ctx) => harness.value.observeConversation(id, observer, ctx));
  ```

  当该线束关闭时，Durable结束观察者`failed`（S1，此切片中的Durable变化：Session关闭
  结束（`failed`，`ended`仅在观察到的所有者结束时结束），因此跟随者失败`transient`及其重试
  跟随新的安全带。
- 例子：Chord的`29-registries.ts`（一个有两个贡献插件的路由器注册表，一个报告的冲突，一个
  `writable`贡献，一个缺失的提供者愈合）和`30-host-root.ts`;Durable的'test/examples`test/examples/37-harness-
  registry.ts`（商店上的Durable线束，它来自注册表的扩展，它的视图后跟第二个对象）
  和Durable的树中的`registryReader`测试。 Durable的`subscribe`监听器然后在Chord的flush中运行:
  他们只唤醒Durable的调度程序（没有Chord调用；一个重入的会抛出`invalid/reentrant`），
  `registryReader`测试引脚。

## 6. 结转

来自`slices.md`"Slice8"：`host.root`（D3）;`retryOn`（第3节）;在所有者的刷新中重新编译的注册表（W4）;
Facet主机上的`host.activity`：没有构建（什么都不需要它；从结转中删除）；Durable的视图
其他对象（第5节）。 留到第7片：重新加载时的注册表（重新加载替换贡献和提供程序
atomically;staging composes nothing,decision d1of"Review round1");`accepts` of contracts and jobs;a `writable`
跨纯交换；跨提供程序重新加载的旧注册表读取器。

**新名称**（设计§3，§5，固定原因列表）：原因`unavailable/undeclared`;`HostError`种类
`registry_conflict`、`registry_failed`、`contribution_failed`、`contribution_refused`，每集各报道一次。

## 7. 测试及成本

- 每个机制一个`describe`：token 和提供者（两个服务拒绝，一个缺少一个治疗），贡献者
  （R21的类型和运行时拒绝，facet和对象生命周期，每个值一个），表（按插件顺序，版本
  改编的，拒绝的版本报告），`compose`（在刷新中，在一个改变了一个可观察的贡献的提交之后,
  报告的冲突，抛出作为失败调用及其治疗），读取（派生中的`self.registry`和`on`，`.value`在
  使用），`writable`（身份，批处理，作为贡献），`retryOn`（通过贡献，值重试失败的对象
  仅调用，在本地之前安装的源），`host.root`（主体，在结算时释放，中止，加载前，加载后
  关闭），`registryReader`与Durable线束;GC为每个表，可写和根范围。
- 成本保护：每个更改的表每次刷新一个组合；一个不变的表没有组合；一个相同的`writable.set`
  价值成本一个比较。
