# Chord v2：切片计划

状态：已批准（所有者，2026-10-22）;保持最新。 `design.md`陈述规则;这个文件说哪个切片构建
什么，以及（部分"结转"）什么切片推迟到以后的切片。

## 为什么切片

自下而上的构建使得每个层都猜测了尚未存在的呼叫者的需求;L2增长了通用机械
（节点，接收器，交付，发布），没有人可以遵循，并被删除。 A**slice**是最薄的
通过一个特性需要的每个层的端到端路径，所以每个API都有一个真正的调用者从第一行。 后来的切片
扩展早期的代码;当预期出现真正的需求时重新编写它，而猜测不是。

每个切片（所有者，2026-10-22）：由这个会话编写的一页规范（`slice-N.md`，包括结转
它需要的条目），所有者的批准，一个新的Opus5.5子 Agent的构建，通过这个对未提交的代码的审查
会议和审稿人阿斯特拉和寓言（`v2-review-astra`，`v2-review-fable`），由建造者修复，业主的
审查未提交的diff，commit。 延期工作进入下面的"结转"部分，在切片下
这必须做到这一点，在相同的变化（所有者，2026-10-22;从`carry-over.md`在2026-10-24搬到这里）。 每个接触热路径（链接、商店、继电器）的切片也会添加一个轻基准脚本
（`packages/chord/test/bench/`，手工运行）用于定时、内存和实际有效载荷的导线大小，并提供结果
在`benchmarks.md`（所有者，2026-10-22）。 每个切片添加一个或多个runnable
示例（`packages/chord/test/examples/NN-topic.ts`，跨切片编号，格式为Durable's
`test/examples/`），每个主题都在一个主题上：供所有者运行和挖掘，并作为Chord用户的参考
（业主，2026-10-22）。 实施者和审稿人阅读
切片规范，下面的特征图和完整的`design.md`，并检查所有三个工作；
切片规范的部分引用是为了方向，而不是阅读限制（所有者，2026-10-22）。

## 什么存在

-**L1**（`src/contracts`，`src/data`）：合同，参数和身份，参数检查，主键,
  错误。 `index.ts`用于应用程序，`internal.ts`用于Chord自己的代码。
-**切片1，2，3a，3b，4a，4b，5，6a，6b，8，7a**（提交;5`4a5b45c45`，6a和6b2026-10-27/28，8 2026-10-28，7a
  2026-10-29):`src/documents`,`state`,`host`,`jobs`,`link`,`remote`,`store`,`registries`;实施例01-32
  （Durable的35-37）;`benchmarks.md`中的基准测试。
-**Slice7b**(built2026-10-29,`slice-7b.md`):`host.reload`,staging(`host/staging.ts`),fates,adapted members
  （`host/adapted.ts`），references，jobs和registry across a reload;examples33-34;`test/bench/reload.ts`。
-**Slice7c**(committed2026-10-30,`slice-7c.md`):`src/node/plugins/`(discovery,builds,evaluation,
  `pluginFile`，`mapStack`，`installDependencies`，the watcher，`rollout`)，每插件`load`和`reload`；实施例35-39。
-**Slice10**(built2026-10-31,`slice-10.md`):`src/node/http/`(具有安全基线的`fetch`核心,
  Chord的节点侦听器，`nodeRequest`，插件套接字，链接），`src/node/workers/`，`createPluginRuntime`，种类,
  内核的`RouteHandle`和匿名`host.root`，仅来自中继；示例40-48。
-**Slice12**（committed2026-11-01，`slice-12.md`）：`src/node/plugins/`中的插件模型（应用程序的版本控制
  API,per-kind files,single-file plugins,installs from git and npm,`testPlugin`);例子49-52.
-**切片13**(承诺2026-11-02,`slice-13.md`):应用工具包,`src/node/app/`(`startServer`,`startWorker`),
  登录，所有者链接，配对，`Files`，`exportData`/`importData`）;实施例53-55。
-**Slice11**(committed2026-11-03,`slice-11.md`):`src/surfaces/`(scripts objects,registered scripts,the
  连接循环，客户端，主题），`src/web/`，`src/react/`，`src/tui/`，`src/node/surfaces/`，`src/node/tui/`（
  启动器及其子进程沙箱）；实施例56-59。
-**实时查询**（构建于2026-11-03，决定"对对象自己的表进行实时查询"）：`self.query` in
  `src/store/live-query.ts`；实施例59和61使用；`test/bench/live-query.ts`。
-**Slice9**(built2026-11-04,`slice-9.md`):telemetry,`src/telemetry.ts`(`CHORD_TELEMETRY_SCHEMA`,the span sites'
  NOOP rule,open spans,typed instruments),span of calls,methods,relays,hold,activations,natives,load,
  重新加载，解析，撤销，例程，作业阶段和HTTP请求，`hold`和`call`，`ctx.trace`上的载体,
  提交事件和主机范围的指标，`createHttp`、`startServer`和`startWorker`的`telemetry`选项;
  例62;`test/bench/telemetry.ts`(具有R24的容器宽度）。
-**Reload重新启动每个受影响的对象**（built2026-11-05，决定"Reload重新启动每个受影响的对象;old
  工作完成旧代码"）：纯交换删除;旧工作通过调用链（`host/old-work.ts`）和
  `call.old`，重启准备就绪（`host/readiness.ts`），重新加载周期（`host/reload-cycle.ts`）,
  `reloadDrainTimeout`；实施例64.
-**事件并通过信任调用windows**（构建于2026-11-11，规范`events/spec.md`§2, §3, §5, §6; 决定"事件:
  fire-and-forget members"，"Call windows only for untrusted links"）：第三种成员类型（contracts'`events` and
  `event(schema)`,编辑,`accepts.events`),`host/events.ts`(发射计数器,事件刷新,源,
  订阅），`host/reference-events.ts`（引用的事件成员，重新曝光），事件映射在
  `host/adapted.ts`，`event`消息和`ack.events`（两个编解码器），事件窗口和门票在
  `remote/provider.ts`，`useEvents`，`TuiScope.on`;`callWindow`（未在受信任链接上公布）和中继呼叫
  每个上游窗口排队;例67;`test/bench/events.ts`。
-**Slice14,first part**(built2026-11-15,`slice-14.md`;committed `92e1db6ca`):列集(`defineColumns`,
  `exposes`），`exists`，`existsNode`，一对一`join`，条件作为数据（`compile`，`whereNode`）在
  `src/store/`（`column-set.ts`，`expression.ts`，`query.ts`，`read-plan.ts`）;商店的读取与跳过测试
  和键控探针（`read.ts`，`ranged.ts`自ERNDL-1177，`reads.ts`，`skip.ts`，`open-query.ts`，`page.ts`），`self.query`重建过
  它们；将`queries`成员种与`self.queries`、`self.liveQuery`、`self.count`、`page`(`host/named-query.ts`,
  `host/query-reader.ts`,`host/read-declarations.ts`);列出一个来源，`self.list`(`host/list.ts`,
  `host/list-window.ts`、`host/list-requests.ts`、`store/window.ts`和`store/window-rows.ts`(ERNDL-1177;`state/framed.ts`);实施例70、71、72和80(作为拼接的长列表的帧，ERNDL-1177);`test/bench/slice-14.ts`。 切片的其余部分在"结转"下。
-**Slice14,second part**(built2026-11-15,`slice-14.md`§2,§6;not committed):admission with a typed value
  （远程合同中的`admission`，`host.serve(Type, factory, { admit })`，`host/admission.ts`：决定an
  尝试停泊，手它的工厂和跟随；印章上的变化在`host/object.ts`；舞台的排练由
  admission fingerprint），两个编解码器中的失败类型`denied`，每个确认的绑定围栏
  （`remote/hold.ts`），路线的入场（`host/route-admission.ts`，门控路径及其围栏
  `remote/path.ts`,`Channel.fence`,`createWorkers`'`admit`),`deleteHostData(address, ctx, { plugin })`;例
  69.
-**切片15，可授予成员和标志**（内置2026-11-25，`slice-15.md`§1）：`grantable(...)`和`flags` in
  远程合同（`contracts/declare.ts`，`schema.ts`；`VersionData`中的成员、可授予的名称和标志，
  在`grantedMembers`），`GrantableName`，`allow({ granted })`阅读反对合同
  （`host/admission.ts`），构建器只调用授予成员（`host/members.ts`），可选引用
  可授予成员和`granted`（`host/reference.ts`），`granted`索引上的电线的`bound`，`useLive`和
  `TuiScope.live`(`surfaces/live.ts`);到处删除的变体(合同,`evolve`,`accepts`,工厂,
  参考文献，wire，React和TUI绑定）；实施例77。
-**Slice15,denials with a message**(built2026-11-25,`slice-15.md`§2):`deny(reason, message?)`,the message
  作为`forbidden`错误中的数据`details.message`和决策的一部分（`host/admission.ts`）;
  `MessageData`和`MessageSchema`(在`contracts/message.ts`中因为标志标签是消息；由`data`和`surfaces`重新导出)；实施例78。
-**Slice15,提交索引**(built2026-11-25,`slice-15.md`§3):`store/read-index.ts`(buckets by the
  相等读的计划修复，`ReadPlan.equalities`;保持键，保持当前的读，`Read.kept`），使用
  `Reads.candidates`在提交的刷新中；oracle的世界由`test/store/skip.test.ts`和
  `read-index.test.ts`(`test/store/read-world.ts`)；`test/bench/commit-index.ts`。
-**Slice15,stale holders**(built2026-11-25,`slice-15.md`§4,§8):跨进程复制
  (`test/link/channel.test.ts`,夹具`stall.ts`,`socket-link.ts`);没有持有人活和旧;为什么链接关闭
  （`link/channel.ts`中的`LinkCloseReason`），`chord.links.closed { reason }`和心跳的`link_closed`报告
  近(`remote/host-link.ts`)。
-**Slice15,lazy named queries**(built2026-11-25,`slice-15.md`§5):引用的`queries`成员使其
  首次使用的`ReferenceQuery`s（`host/named-query.ts`中的`referenceQueries`，每个成员和合同的类
  版本，弱缓存），询问时构建的标签;`test/bench/reference-heap.ts`。
-**Hold memory**(built2026-11-25on slice15,no slice of its own;`benchmarks.md`"Hold memory"):what a object
  保持，而它举行，大约减半，没有改变行为。 地图，集合和列表的尝试，一个对象,
  它的文件，一个决定和一个参考是由他们的第一个条目（`host/attempt.ts`，`object.ts`,
  `admission.ts`,`reference.ts`,`documents/documents.ts`);short lists are built without a `push`'s slack
  （`src/lists.ts`：`appended`，`NO_ITEMS`）;一个源保持none或一个dependent没有set
  （`state/dependents.ts`，告诉谁一个集合的迭代告诉它的依赖者同时做什么）；一个决定
  直接遵循其引用的状态（`Binding.followState`），每个引用没有promise和abort侦听器，并且
  根据信号的上下文，由一个信号的侦听器结束它的所有跟随；一个授予的集合由授予相同名称的合同版本的决定共享，弱持有
  （`grantedSet`在`host/admission.ts`中），每个绑定相同成员的成员顺序（`memberOrder`在
  `contracts/contract.ts`）;规范JSON，标签和
  实例id是平面字符串（`data/principal.ts`、`host/object.ts`、`host/uuid.ts`）；未连接的读取计划
  查询共享其边并保留确切的列表（`store/read-plan.ts`，`query.ts`，`read.ts`，`live-query.ts`）。
  `test/bench/hold-heap.ts`;成本守卫在`test/lists.test.ts`，`test/state/dependents.test.ts`,
  `test/host/object.test.ts`和`test/host/admission.test.ts`。
-**热路径**（建于2026-11-26的持有内存通道，没有自己的切片；`benchmarks.md`"热路径"）：时间,
  垃圾和保留在链接上的已承认对象的内存，实时查询和提交步骤的内存
  数据（传递给Chord的值按照约定是不可变的：从不复制，首先通过身份进行比较）。 入场证
  重新读取将值与上次读取的值进行比较，逐字段（`sameJson`在`data/plain-json.ts`中），其
  作为版本授予索引（`host/admission.ts`中的`grantTable`）的位的名称，没有规范文本；授予集
  通过这些索引的哈希找到，授予的成员和共享集的授予索引，组合的成员
  弱持有它的名字（`grantedMembers`在`contracts/contract.ts`）;一个检查的实现保持对象的
  合同名称上的值（`MemberValues`在`host/members.ts`中）；尝试和对象的罕见字段
  坐在第一次使用的记录（`AttemptExtras`，`ObjectExtras`）;持有者和追随者保持一个成员没有
  set(`src/small-set.ts`);实例id由数字(`host/uuid.ts`)构建。 二进制编解码器编码成一个
  保持缓冲区，每条消息有一个精确的副本，并通过读取器解码列表（`link/binary.ts`）;随后保持
  成员是它自己的订阅者，它的编码器和挂起的队列在第一次使用时，一个服务保持它的params作为
  他们的文本（`remote/hold.ts`）;一个远程对象保持一个没有集合的绑定（`remote/bindings.ts`），使其
  每次持有请求，并按版本和名称共享其授予的集合（`remote/consumer.ts`）。 实时查询保持
  它的行的值，而不是后端的行（`store/live-query.ts`;`store/backend.ts`中的后端行契约）;
  一个命名查询的读取共享其计划的形状，每个仍然编译并完整检查（`PlanShape` in
  `store/read-plan.ts`);提交索引文件一个值的一个没有设置的读取和文件一个读取再次运行
  差(`store/read-index.ts`)。 主人下班后保留的东西来来去去：`test/host/retained.test.ts`
  （每个缓存逐出;没有增长一轮又一轮）。 长凳`test/bench/hot-paths.ts`,`list-heap.ts`,
  `hold-heap.ts`（客户端堆，案例8），`commit-index.ts`（案例3）。
-**跟踪一个不断变化的来源**（建于2026-11-27年，没有自己的部分；决定"跟踪重新连接一个
  更改源"，ERNDL-1191）：`self.follow(over, attach)`在`host/follow-over.ts`，一个附加
  `host/follow.ts`（每个附件都有自己的观察者；一个失败的成员用退避重试；`follow_failed`;
  `chord.follow.attaches`），`over`检查（`followedOver`，也在暂存中）;`test/host/follow.test.ts`中的测试
  （描述了"在一个变化的源上：......"）；实施例79。
-**构建保持当前**（使用ERNDL-1292的共享条目构建于2026-11-29，没有自己的切片；共享条目
  ERNDL-1305再次删除，决定"插件的共享条目从应用程序运行的插件导入"，逆转
  部分）：构建期间的更改一直保持，直到每个都说它使用了什么（用运行的比较代替,
  ERNDL-1781），一个被删除的插件目录的读者标记和构建（`markReaders`，也是在构建之后
  当发现发生变化时），一个目录被替换，弄脏了它下面使用的东西；只有最新的版本
  开始一个方面发布（`Plugins` `#latest`）；一个失败的生成脏，直到一个应用程序发送一个成功的生成,
  无论主机报告了什么（`PluginWatcher.built`）；一个应用程序从不发送一个新的构建所取代的方面，它
  插件给定重试标记（`Plugins` `#rollout`通过`#retryLeft`，`PluginWatcher.retry`）;构建和记录
  每个方面退役（`facetKey`，`facetKeys`）;重叠插件拒绝（`discover.ts`，`PathOwners`）;测试
  `test/node/plugins/plugins.test.ts`、`watcher.test.ts`、`discover.test.ts`和`build.test.ts`（
  另一个加载的插件（没有依赖关系）。
-**命名查询**（建于2026-11-29，没有自己的切片；决定"一个门面重新暴露一个引用的
  命名查询"，ERNDL-1290，D115）：一个`queries`成员实现与引用的（`QueriesImplementation`,
  `resolveQueries`和`ReferenceQueries.source`在`host/named-query.ts`），其列出的查询的成员检查'
  schemas（`checkReexposed`在`host/members.ts`中），通过每个facade（`Attempt.queryMember`）读取解析;
  标记的变化读者被告知（`QueriesChange`，`QueryFollower`在`host/named-query.ts`;`Binding.followQueries`,
  `Holder.queriesChanged`，`ChordObject.queriesChanged`），一个门面的来源和它的`gone`在它的结束
  (`host/query-facade.ts`,`Attempt.#endFacade`),读者退休(`Reading.retire`:`LiveQuery`,`List`);测试
  `test/host/named-query.test.ts`(描述"a facade:...")；实施例83；`test/bench/query-facade.ts`。
-**远程合同中的tick虫**（建于2026-11-29年，没有自己的部分；决定"tick虫取代可授予的成员和
  flags","Ticks across versions",ERNDL-1304,D149,D153):`ticks` in `remote(...)` replacing `grantable(...)` and
  `flags`（`contracts/declare.ts`：`readTick`，`checkTickNames`;`contracts/ticks.ts`：闭包和循环
  `versionTicks`，`tickMapping`，`ticksOf`;`contracts/images.ts`：从每个版本的第一次使用组成的图像
  `tickStep`;`TickData`，`tickNames`，`grants`，`tickStep`和`ContractData.given`中的`contracts/contract.ts`;`fingerprint.ts`中的正常形式），`TickName`和
  `GrantedName`，`evolve`的刻度编辑和版本结束检查（`contracts/evolve.ts`），旧版本的
  授予集（`grantedAt`，`grantIndexes`在`contracts/contract.ts`;`Target.grantedFor`在`host/reference.ts`,
  `host/object.ts`,`remote/remote-object.ts`),tick闭包入场(`host/admission.ts`:闭包掩码,一个
  每个闭包扩展集），分期的入场指纹（`host/staging.ts`），`bound.granted`
  索引刻度和给定成员（协议4，D181）；生成刻度编辑的可授予模型测试
  (`test/host/grantable-model/`);实施例77(重写)和85.
-**一个基本的变化要求重新启动，命名文件**（建于2026-11-29，没有自己的切片；决定"一个基本的变化"
  答案重新启动需要"，ERNDL-1294）：`Plugins.changedBase(context)`在`node/plugins/watcher.ts`（不同的基地
  文件和新的源文件在一个基本目录，经过验证（邮票之间的应用，ERDL-1781信任）和
  正在进行的比较；开始的清单拥有新的清单；一个文件一个基本读取和一个插件同时使用标记；
  比较从不由基本路径上的管道持有;应用程序标记`installed`的根，以及它链接的插件，未修补）;
  每个跟踪的文件都通过一个应用程序读取并与每个读者的哈希进行比较（那时没有时间戳；现在一个应用程序的验证,
  ERNDL-1781），新的目录跟踪与命名他们的文件的列表，每个构建再次发现完整
  随着扫描的规则（它的调用通过限制器直到关闭，没有描述符的调用没有答案），所以
  每次保存计数之前，读取有界（现在`node/files/`和`node/plugins/base-records.ts`，ERDL-1781;
  `Plugins.apply`（`restartNeeded`）;该应用程序套件的`applyChanges`等待`baseWatched`，以及一个底座，
  未构建记录为从未构建（`node/app/app.ts`）；基础子级，每个请求一个，用于基础构建和扫描,
  在其上下文中止时被杀死(`node/surfaces/base-process.ts`,`base-child.ts`);`node/surfaces/node-base.ts`
  （`nodeBaseInputs`在孩子中，缺少静态导入，`editedSince`；从`chord/surfaces`导出）；
  表面的上下文和`close()`（该工具包在http耗尽之前结束它们的上下文）；脚本对象的标记状态
  （`src/surfaces/scripts.ts`版本2）其次是`self.follow`（`node/surfaces/current.ts`，`surface-build.ts`）;
  `published.ts`对插件的文件进行一次编码；例86；`test/bench/surfaces.ts`。
-**插件状态命名更改的基本文件**（建于2026-11-30，没有自己的切片；决定"插件"
  状态名称更改的基本文件"，ERNDL-1315）：`PluginsState.base`不同的和新的基本文件列表
  一个数组与`changedBase`的答案共享，而不是一个标志，远离比较（跟随者没有扫描）
  直到比较改变它（`node/plugins/watcher.ts`）;在`test/node/plugins/watcher.test.ts`中测试（
  描述"标记命名改变的基础文件，防止比较"）；示例86显示了一个跟随者。
-**Chord的共享代码**(upstream pi):`src/watch.ts`(`Watch`,`NativeWatch`,`WatchHandle`,`WatchEnd`,
  `NativeWatchable`),Delta(`track`,`diffRevisions`,`applyImmutable`,编码器,`PendingOps`,`appendText`),
  上下文，JSON，输出，SQLite驱动程序。
-**列出有序源和`bool`索引列**（建于2026-11-30，ERDL-1317，D231，D232）：有序
  成员种类(`contracts/ordered.ts`),`self.ordered`(`host/ordered-source.ts`),引用的有序成员
  (`host/ordered-member.ts`),上面列出(`host/ordered-window.ts`,`host/ordered-list.ts`),`sortedSplices`
  （`host/sorted-splices.ts`），与SQL列表共享的拼接操作（`host/list-ops.ts`），读者广义
  (`host/query-reader.ts`),`bool`索引列(`store/table.ts`,`columns.ts`);例87;
  `test/bench/ordered-list.ts`。
-**订购来源超过业主的价值**（建于2026-12-01，没有自己的切片；ERDL-1381）：`self.ordered(attach,
  { project })` (`store/cache.ts`：它的类型化观察者和调用，每次调用一次应用），每个窗口
  只投影它显示的值，第一个超过它的结束和搜索的探针（`host/ordered-window.ts`），
  `project`抛出失败的列表作为列表的映射（`host/ordered-list.ts`），源的和列表的
  应用失败调用后，微掩码上报告失败(`host/read-declarations.ts`)；示例92。
-**缓存表**（建于2026-12-01，没有自己的切片；ERDL-1354）：`self.cache(table, spec)`与索引
  在行自己的列（`byEq`、`byPrefix`、`where`）和有序索引上声明，每个索引都镜像一个表索引
  （`store/cache.ts`，`cache-index.ts`，`cache-ordered.ts`），加载在提交队列的一圈，并由
  提交步骤：命名键，首先选择批量写入，按键读回行，组复盖，通过提交
  使用更改提要提交（`store/cache-step.ts`、`cache-overlay.ts`、`caches.ts`、`interner.ts`）；步骤检查
  (`tx.check`,`store/cache-check.ts`);索引形式(`contracts/cache-forms.ts`);`cached(cachedFacts(...))`
  构件(`contracts/cached.ts`、`host/cached-member.ts`、`host/cached-table.ts`)；实施例90;
  `test/bench/cache.ts`。
-**缓存的记录和单行条目**（构建于2026-12-01，没有自己的切片;ERNDL-1380）：`self.cache(table, {
  columns?, map, schema?, intern?, indexes?, ordered? })` keeps the owner's record of each row (`store/cache.ts`：该
  路由字段检查存储的值，`FitsExactly`为`cached`成员的模式，记录与
  `sameJson`),`intern`有无`map`;一行的索引条目作为`OneRow`(`store/cache-index.ts`);`put`
  读取行自己的字段(`store/rows.ts`)；示例91；`test/bench/cache.ts`的条目、整体和记录部分。
-**缓存表每个部分的成本**（建于2026-12-01，没有自己的切片；ERDL-1382）：按循环顺序移动
  （`store/cache-ordered.ts`），每个表回读一个语句，键绑定为一个JSON数组
  （`store/cache-step.ts`，`TableSql.getManyColumns`），更改的密钥计算一次；`test/bench/cache.ts`的部分和
  成本部分；每个部件的目标重新说明（`benchmarks.md`，设计§10）。
-**由`where`**保存的缓存行（建于2026-12-02，没有自己的切片；ERNDL-1390）：`self.cache(table, {
  where })` keeps only the rows storing its values, its columns cached or not (`host/ordered-source.ts` `holds`，负载
  通过它的列的表索引然后是键，`cache-step.ts`的回读将它外部的一行视为不存在）;
  `cachedFacts`'`where`（`contracts/cached.ts`，在`host/cached-member.ts`中比较）;索引读取'`where`术语
  一元`+`；`test/bench/cache.ts`的存档部分；实施例94.
-**对象缓存的提交提要**（构建于2026-12-02，没有自己的切片；ERDL-1389）:
  `self.subscribeCommit(listener)`，每个通过的提交一个调用，它改变了对象的任何缓存，
  `commit.changes(cache)`在每个缓存采用它并运行每个表侦听器之后
  (`store/cache-commit.ts`:`CommitFeed`,`tellOwners`;`CacheRefresh.adopt`;`host/attempt.ts`,
  `host/cached-table.ts`）；在缓存之前或之后声明，以尝试结束，在重载的暂存中处于惰性状态；
  一个安静的提交不会为它分配任何东西（分配采样测试）；示例93。
-**缓存表的行**（建于2026-12-02，没有自己的切片；ERDL-1395）：`rows()`在`CachedRead`上，每行a
  缓存保存，每个一次，没有规定的顺序：所有者的处理其行映射自己的迭代器（`store/cache.ts`），一个步骤
  检查所采用的行，其组的复盖复盖它们（`store/cache-overlay.ts`）；分配测试
  针对`Map`的`values()`，通过复盖，每个键行走和行产生一个结果
  (`test/store/cache.worker.ts`);实施例95.
-**更改输入上的有序成员**(建于2026-12-02，没有自己的切片；ERDL-1399):
  `self.ordered(over, attach)`和`self.ordered(over, attach, { project })`在一个可写（`orderedOver`，也在
  staging)，为每个新值重新启动它的源a依赖项(`host/ordered-source.ts`:`OrderedAttaching`,
  `#movedOn`，`#restart`，`reconcile`，每输入一个 token`inputKey`），它的窗口作为第一页再次启动
  （`host/ordered-window.ts`：`sourceRestarted`，`restart`，`opening`），并通过他们的列表移动到新的读取
  输入（`host/ordered-list.ts`，A `more`首先调和输入;`OrderedRead.input`在`host/list-requests.ts`,
  被暂停列表删除）;在`test/host/ordered-source.test.ts`，`ordered-window.test.ts`和
  `ordered-list.test.ts`（每个都描述了新的输入）；例96。
-**按列表命名列表页的读取**（建于2026-12-02，没有自己的切片；ERDL-1403）：`rows()`（一个表）
  句柄和`tx.rows`，一个生成器`pagedRows`）读取`max(100, listed)`行的页面（`rowsPage` in
  `store/table-handle.ts`,`listedValues` in `store/expression.ts`)，因此n值列表每n最多绑定一次
  行，最多n+行值，一个预取最多`max(100, n) + 1`行的页面；通过SQLite门面计数
  （`listCounting`在`test/sqlite/helpers.ts`中，在`test/sqlite/helpers.test.ts`中测试）在
  `test/store/table-handle.test.ts`和`test/documents/transaction.test.ts`;`test/bench/store.ts`的情况为10,000
  键；实施例97.
-**一个绑定的SQLite寻求**（建于2026-12-02，没有自己的切片；ERDL-1406）：范围的边界离开顺序
  列条件固定到绑定的值（前30个位置;过去他们一个绑定被写入整体），来
  在条件之前，一个`select`继续在一个列出的铅列读取武器，每个列表
  物化CTE中的条件读取一次（`store/read-plan.ts`：`ReadPlan.#written`，`#arms`，`#armsParams`,
  `BoundsLayout`，`PlanShape.filter`，`armsText`，形状的`fixedIn`，`lead`，`rest`，`lists`;`store/sql.ts`:
  `ConditionSql.list`,`inlineList`,`listJson`,`listValue`);通过一个SQLite facade(`visitCounting` in
  `test/sqlite/helpers.ts`，在`test/sqlite/helpers.test.ts`中测试）在`test/store/read-plan.test.ts`（每个范围,
  一个连接的读取也有它的探测和键值查找，对行按顺序排列；一个32列的顺序；一个单独的
  （在列表中），`test/store/table-handle.test.ts`和`test/store/window.test.ts`;`test/bench/store.ts`的
  一个键的10,000行的情况;例98。
-**答案过去的窗口**（建于2026-12-03，没有自己的切片;决定"答案过去的窗口",
  ERNDL-1477):一个持有的第一个`bound`经过流控制窗口后，原点的等待状态，第一个
  一个原点的绑定在一个`bound`中一个回合;其他一切都保持窗口;一个中继的重新持有
  首先它转发的`bound`，即使是空的，也携带`hold.rebind`（协议5），绑定为重新绑定；中继转发
  `bound`或`state`它过滤到没有条目为空，其发送方保持在FIFO（`ProviderSide.answer`，`rebind`,
  `#sendAnswers`，`remote/provider.ts`中的`forward`;a hold的第一个绑定和`remote/hold.ts`中的`hold.rebind`;
  `RelayedHold.answeredOver`和`attach`在`remote/relay.ts`;`Path.releasedOn`在`remote/path.ts`;字段在
  `link/message.ts`，`binary.ts`，`text.ts`）;测试钉扎设计§3的四个不变量在
  `test/remote/provider.test.ts`（描述"持有的第一次绑定超过窗口"），`hold.test.ts`（"新鲜开始
  和窗口"，"跟随的成本"，"保持窗口下的重新绑定"），`relay.test.ts`（"通过a回答
  继电器"），`path.test.ts`（"告诉拒绝释放当前链路上的持有者......"）,
  `test/host/route-admission.test.ts`("a readmission is a rebinding","a first bound filtered at the relay"),
  `test/link/message.test.ts`（两个编解码器中的字段）；示例14（步骤5和6）。
-**任何命名空间的消息，每个选项的格式化程序，主机密钥的首选项**（构建于2026-11-30，没有
  它自己的;ERDL-1320，D280，D281，D282，D286）：`renderMessage`在绑定的`t.render`和声明之上
  `defineMessages`放置其第一个条目（`MessagesSource`，`surfaces/messages.ts`），在索引中保留每个命名空间
  （`TranslationIndex.own`，`surfaces/translations.ts`），按语言和选项对象保存的格式化程序
  (`surfaces/format.ts`),`FacetHost.principalKey`(`host/facet.ts`,`staging.ts`)并由其键控，存储
  在从不是数组索引的键下(`surfaces/preference.ts`);在`test/surfaces/messages.test.ts`中测试,
  `translations.test.ts`,`format.test.ts`,`preference.test.ts`,`test/host/facet.test.ts`;实施例88;
  `test/bench/messages.ts`。
-**替换获取对象的当前成员**（构建于2026-12-01，没有自己的切片；决定相同
  名称，ERNDL-1358）：当前版本键入的`call(args, ctx, current)`（`ReplacementMembers` in
  `contracts/accepts.ts`），`Provider.replaces`（`data/args.ts`），暴露的成员为它保留在一个尝试的额外
  (`host/attempt.ts`);一个老消费者的赠款规则（只对它给出的每个成员，一个成员打勾
  从一个给它的刻度中删除：`grantedAt`在`contracts/contract.ts`中，模型在
  `test/host/grantable-model/case.ts`，呼叫检查在`host/attempt.ts`，一个持有的名字在`remote/hold.ts`,
  `host/adapted.ts`，`host/reference.ts`中引用的最后值）；`test/host/adapted.test.ts`中的测试（
  描述"a replacement of a removed method get the object's current members"),`test/contracts/accepts.test.ts`,
  `contract.test.ts`、`test/data/args.test.ts`、`test/remote/remote-object.test.ts`;实施例89.
-**一个完整的列表**（建于2026-12-02，没有自己的切片；ERDL-1411）：`self.list(name, source)`没有选项
  在命名查询或有序成员上，`WholeList<T>`（`host/attempt.ts`，由`host/index.ts`导出）；其页
  `WindowPages`（`store/window.ts`：整个窗口的第一次运行读取每一行，并设置没有结束，`runWindow`,
  `loadBehind`)，由`pagesOf`(`host/read-declarations.ts`，也在`host/staging.ts`)制造，由
  `ListLifecycle.pages`(`host/list-lifecycle.ts`)、`ListWindow`和`OrderedWindow`(`pageRows`:
  它的对象从它的声明中没有结束（`ListLifecycle`构造函数，`keptFor`，`keep`）：它
  打开整个页面，一个分页的后继页面；在`test/host/ordered-list.test.ts`和`list.test.ts`中进行测试（
  描述"一个完整的列表。.."），`ordered-window.test.ts`，`read-declarations.test.ts`，`staging.test.ts`,
  `attempt.test.ts`,`test/store/window.test.ts`;`test/bench/ordered-list.ts`的模式`whole`和`whole-sql`;示例
  99.
-**一个持有声明它的跟随集**（建于2026-12-03，没有自己的切片；决定"一个持有声明它的跟随集",
  ERNDL-1476）：`host.hold`/`host.get`/`HoldOptions<C>` `{ follow }`（`FollowedName<C>`或`"all"`;`host/host.ts`,
  `contracts/contract.ts`，由`host/index.ts`和`contracts/index.ts`导出）;引用遵循声明
  会员在安置前作为租约使用，`hold`将其命名为（`Binding.declareFollows`）,
  `#followedNames`在`host/reference.ts`中）;在设计§7的常见情况下（对象自己版本的实时实例
  和指纹）引用被水合，并通过链接提供商的`bound`发送，只有一次每个都有它的第一个
  结果（`ChordObject.hydratedFor` in `host/object.ts`，`MemberDemand.hydratedFor`和`instanceDetached` in
  `host/member-demand.ts`，`host/attempt.ts`，`Hold.#bindHydrated`和`#awaited`中的分离点
  `remote/hold.ts`，木匠的等待在`remote/remote-object.ts`），等待是`FirstOutcomes`
  (`state/first-outcomes.ts`);`followMembers(ref, members | "all")`后面添加名字。 主侧修复：排水
  持有的映射发送（`#sourceOf`），`follow`的索引关闭持有绑定的版本（`bindingServed`）,
  `#followVersion`)，没有怨恨告诉失败。 `test/host/reference.test.ts`中的测试（描述了"声明持有"
  follow set"和"followMembers:a lease on followed members by name"),`test/state/first-outcomes.test.ts`,
  `test/host/member-demand.test.ts`,`test/remote/hold.test.ts`("新的开始和窗口"),
  `test/contracts/declare.test.ts`；实施例100. 在常见情况（漏出、回滚、映射）之外，保持绑定
  由于没有跟随集:下面的结转("后来:跟随",ERDL-1490).
-**一个消失的引用保持其最后的状态**（建于2026-12-05，没有自己的切片；决定"一个引用
  goes away保持其最后状态"，ERNDL-1536）：被拒绝或结束的引用（释放，其对象结束，撤销,
  `gone`，它的主机关闭）回答同步读取与它的最后一个状态：它的最后一个授予的每个成员国，读或不读,
  在它放手之前采取一次（`Binding.read`，`#lastOf`，`#lastState`中的`host/reference.ts`），它的最后一笔赠款
  （`#granted`，拒绝不再清空它），一个`at(key)`它的密钥（`KeyedMemberAt`）；一个成员从不值抛出
  结束的错误，一个自己失败了它的失败，一个给定的成员一个现场看到的授予缺乏它的未授予的失败
  （`host/members.ts`中的`notGranted`，其堆栈生成文本）;`watch`，`on`，`followMembers`，调用和成员源
  拒绝一个结束的。 引用的源和持有的键保留了派生的值，而派生的值仍在读取
  它们（`ReferenceSource.end(error, kept)`在`host/reference-source.ts`，`ReferenceKeys.lastValues`在
  `host/reference-keys.ts`;持有的键在其`at(key)`引脚之前结束）。 拒绝是失败的路径：`followed()`
  回答它作为`failed`与最后一个成员（`host/object.ts`，`remote/remote-object.ts`），消费者保留其
  副本；链接上的对象在删除副本之前结束其引用(`RemoteObject.lost`)。 测试
  `test/host/reference.test.ts`,`reference-source.test.ts`,`admission.test.ts`,`route-admission.test.ts`,
  `adapted.test.ts`,`ref-state.test.ts`,`ctx.test.ts`,`host.test.ts`,可授予模型,
  `test/remote/remote-object.test.ts`，`relay.test.ts`，`test/surfaces/live.test.ts`（与GC案例：普通值
  只有，没有主机）;例子01，05，69，77。
-**Brands**(built2026-12-05,no slice of its own;ERNDL-1537):`Brand<B, N>`和`str<T>()`的type参数,
  `int<T>()`,`num<T>()`(`StringSchema<T>`,`IntegerSchema<T>`,`NumberSchema<T>` in `contracts/schema.ts`,export by
  `contracts/index.ts`）：仅类型，模式及其指纹普通助手的;名称堆栈（子品牌）;
  类型参数接受任何`string`或`number`子类型（另一个库的品牌，文字联合）;每个品牌助手
  也需要一个`default`。 商店保留它们：表的密钥（`KeyOf`在`store/table.ts`中，通过`ValueOf`）保留每个
  键列自己的类型;`eq`，`ne`，`lt`，`lte`，`gt`，`gte`和`inArray`（`store/expression.ts`）从
  单独列（`NoInfer`），因此拒绝父品牌，其他品牌或普通值，并通过子品牌;
  `replacePrefix<T>`保留品牌列的类型。 `test/contracts/schema.test.ts`测试（描述"品牌"）:
  相等的JSON、合同和表指纹和记录；拒绝交换id的类型参数、行和条件；
  国外品牌和一个字面联盟;声明（通过入口点命名`Brand`）,
  `test/store/table.test.ts`（按品牌键）和`test/store/expression.test.ts`（按列类型比较）;
  实施例101.
-**Names lose `~`**(built2026-12-06,no slice of its own;ERNDL-1539):一个受限制的名称(host types,object types,
  表，文档，作业，注册表，消息命名空间，商店所有者）是`[a-z0-9@/._-]`（`contracts/names.ts`
  `NAME`），因此应用程序可能会用`~`分隔名称;测试在`test/contracts/host-kind.test.ts`中拒绝`~`,
  `test/documents/definition.test.ts`和`test/jobs/definition.test.ts`;决定"名称丢失`~`"。
-**插件是存储库的文件夹**（构建于2026-12-06，没有自己的切片；ERDL-1542）：
  存储库（`node/plugins/discover.ts`：具有`chord.plugins`的根是一个存储库，否则它的顶级文件夹和
  `@scope`文件夹;存储库是其列出的文件夹或一个插件，其顶部或`src/`中有小平面;一个根，其
  自己的`package.json`不能被读取被报告，没有列出任何东西；globs遵循存储库内的链接并读取
  只有一个剩余的段可能匹配的文件夹），一个由其根目录中的文件夹路径命名的插件（`host/staging.ts`
  `isPluginName`;已发布的文件将`/`写为`~`），其封装在其刻面上方最近的`package.json`和其
  安装top(workspace membership by npm's own rule,ported from `@npmcli/map-workspaces`;`install.ts`:one install
  per top;`installPlugin(source, root, kinds, ctx)`，拒绝进入一个根是一个存储库），安装标记从
  安装了什么（`watcher.ts`：一个包的哈希值和它的安装顶部，在每次发现时进行比较；一个事件没有
  发现已经看到保持其标记;安装计数其发现读取的字节），构建复制
  根并检查一个裸导入与导入文件自己的`package.json`（一个包的导入与每个
  一个承认它），记录`BuiltFacet.tops`（一个安装那里重建方面）和`BuiltFacet.links`（一个链接
  指向其他地方重建它）（`build.ts`;主机类型导入检查删除），`testPlugin`由
  相同的规则（`testing.ts`）。 测试在`test/node/plugins/discover.test.ts`，`install.test.ts`，`build.test.ts`,
  `watcher.test.ts`,`plugins.test.ts`,`testing.test.ts`;例102;决定"一个插件是一个文件夹
  存储库"。
-**单独获取**（建于2026-12-15，没有自己的切片；ERDL-1737）`fetchPlugin(source, dir, ctx, { npmCommand,
  maxUnpackedBytes })` in `node/plugins/install.ts`, `installPlugin`的fetch half(git的浅fetch of a ref,npm's
  包与`--ignore-scripts`拒绝在其存档的字节解压缩，然后提取），写入
  存储库到一个文件夹中，而不是其他任何东西;进程组中的每个安装命令（`command.ts`;一棵树
  通过Windows上的`taskkill`）杀死和等待，它的杀手也在中止时，它的输出有界到64KiB的尾巴。
  在`test/node/plugins/install.test.ts`（"fetchPlugin"），`command.test.ts`，`command-win32.test.ts`中进行测试。
-**一个平面绑定到它的插件目录**（建于2026-12-07，没有自己的切片；ERDL-1548）：一个加载的平面是
  只有当其脚本具有相同的摘要并且来自相同的插件目录（`pluginFile`'s）时，才会重新加载:
  `SetEntry.dir`，`LoadedScript`（`surfaces/loaded.ts`;客户端的脚本绑定none），运行时的条目和
  `runs(host)`（`node/plugins/runtime.ts`），以及工人的推出决定（`Runs`，`StartSet`，`sameStart`,
  `node/workers/control.ts`和`runs.ts`中的`runsAll`），因此评估从另一个根运送的相同脚本
  再次运送给工人。 测试在`test/node/plugins/runtime.test.ts`，`plugins.test.ts`（描述"插件
  其文件移动，并删除插件"）和`test/node/workers/runs.test.ts`。
-**测试Harness的构建备忘录**（构建于2026-12-08，没有自己的切片;ERDL-1586）：`BuildMemo`
  （`node/surfaces/build-memo.ts`，从`@earendil-works/chord/surfaces`与`BuildMemoOptions`导出）保持基
  通过请求（条目、平台、前缀、条件、tsconfig）为进程的生命周期捆绑
  它的`under`，在重用之前不检查任何东西：Harness的合同是这些目录不会改变
  与此同时。 一次每个请求一个构建；一个失败的构建永远不会被保留；一个木匠的等待是由它自己的
  上下文。 `changedInputs()`（同步，`node_modules`跳过，一个消失的输入计数）命名保留的输入，其
  字节发生了变化，用于Harness的退出检查（p4在测试过程中失败）。 `webSurface({ memo })`传递给
  `SurfaceBuild`，它为密钥和构建解决了一次条件；生产没有通过。 测试
  `test/node/surfaces/build-memo.test.ts`（带GC案例）和`surface-build.test.ts`（描述"构建备忘录"）;
  决定"测试Harness的构建备忘录"。 工人基地太(2026-12-15):`workerBase(request, build, context)`
  按拼写和条件保留一个工人基础；`createWorkers({ memo })`接受它，递进
  给埃斯布尔德。 两种类型的一个规则，同步检查：一个绝对的，规范化的条目命名一个文件，其
  真正的路径位于`under`下，保留了一个相对的条目，一个没有规范化的条目，一个链接，一个目录，一个包
  每次都会构建指定符或缺少其扩展名的路径。 `base.ts`拆分构建（`bundleWorkerBase`：
  内存中的文件和输入）来自句柄（`workerBaseOf`：它自己的目录，它自己的`remove`）。 Chord的工人
  测试支持在签出过程中为每个测试文件传递一个备忘录，当`changedInputs()`命名时，文件结束时失败
  个文件。 测试在`build-memo.test.ts`（描述"工人基地"，一个真正的工人基地的GC），`base.test.ts`（"处理
  共享一个捆绑包"）和`workers-memo.test.ts`。
-**构建读取的每个文件都是一个输入**（构建于2026-12-08，没有自己的切片；ERDL-1586）：一个平面自己的或
  复制的扩展文件`LOADERS`不命名（`.txt`）被读取，散列并加载esbuild的`"default"`
  加载器（`node/plugins/build.ts`），所以应用程序的扫描看到它的编辑；包保持未读。 测试
  `test/node/plugins/build.test.ts`和`plugins.test.ts`（描述"应用的扫描及其基本答案"）;
  决定"构建读取的每个文件都是输入"。
-**一个文件观察器：改变是什么不同于运行**（建于2026-12-13，没有自己的切片；ERDL-1781）:
  Chord在`node/files/`中的文件观察器（`file-watcher.ts`：被监视的树和目录，每棵树的递归监视
  Windows和macOS，Linux上每个目录一个，单独使用祖先，取消重新扫描，`sweep`和`verify`;
  `file-targets.ts`：一个目标复盖什么；`file-scan.ts`：一次扫描，统计第一，规则活泼，每条路径一次;
  `file-snapshot.ts`：条目，布局，一个提交与想要解决；`content-reads.ts`，从
  `node/plugins/`);插件在其上计算的标记(`node/plugins/watcher.ts`:带有一个计数器的锁存标记,
  安装从包的字节，`set`，等待删除；`running-records.ts`：每个方面的运行记录，其
  查看在其末尾检查的构建布局及其比较;`base-records.ts`：基本记录和`base`;
  `package-records.ts`：针对安装的软件包），记录在第一组和一个
  推出（`Plugins` `#makeSet`，`#rollout`），在不知道运行的地方未解决，首先应用验证;
  `fingerprints.ts`删除。 `test/node/files/`和`test/node/plugins/watcher.test.ts`测试,
  `running-records.test.ts`,`base-records.test.ts`,`package-records.test.ts`;模块和观察者的测试
  同样在Windows上（最后访问）;决定"一个文件观察器：更改是与运行的不同之处"。
-**根在堆栈**（建于2026-12-15，没有自己的切片；ERDL-1839）：`PluginRoot.stack`，阴影
  `mergeRootListings`中破损文件夹的特异性和索赔（`node/plugins/discover.ts`：`shadowed`,
  `DiscoveryProblem.entry`和`claim`，`pathOwners`），阴影插件作为组件中的路径所有者和
  观察家，一个赢家改变删除名称的构建，什么是安装保持每个物理插件
  (`package-records.ts`)。 测试在`test/node/plugins/discover.test.ts`，`plugins.test.ts`，`watcher.test.ts`,
  `package-records.test.ts`（每个a描述命名ERNDL-1839）；决定"根在堆栈中：Pi自己的插件
  共享的"。
-**精选插件**(built2026-12-15,no slice of its own;ERNDL-1839):`PluginsOptions.select`,`chooseAmong`
  和`PluginsDiscovery`(`excluded`,`choices`)中的`node/plugins/discover.ts`和`plugins.ts`,requiredness per
  `Plugin`记录上的插件，按顺序一次发现一个，将插件排除为路径所有者和名称持有者
  在观察器（`nameHolders`）中，一种的第一个集合再次从在其构建期间发布的发现中创建
  种类在脏检查中的成员资格（`PluginWatcher.sets`按种类），`applyOnly`（作用域适用于`apply`的队列）。
  `discover.test.ts`，`plugins.test.ts`，`watcher.test.ts`中的测试（每个a描述命名ERNDL-1839）;示例
  `test/examples/103-plugin-selection.ts`；决策“应用选择加载哪些已发现的插件；根据
  插件"。

## 切片

订单（所有者，2026-10-22：存储和重新加载之前的例程和作业;2026-10-27：切片7之前的切片8，其
reload必须重新加载真正的注册表;2026-10-29：slice7分为7a，7b，7c;应用程序套件为slice10和11;
遥测是最后的，因为它也是应用程序工具包；2026-11-01：插件模型（12）和应用程序工具包（13）之前的web和TUI（11），它内置到工具包中）。

| # | 切片 | 简而言之 |
| --- | --- | --- |
| 1 | **一个主机，本地对象** | 主机、平面、本地对象、引用、内存文档、事务、派生、监视 |
| 2 | **失败和当地人** | `self.open`，激活失败和恢复，退避，流失，超时 |
| 3a | **通过一个链接远程对象** | 远程合同，主体，变体，内存链接，消息格式，持有，调用，每个提交一条消息（没有中继，没有丢弃） |
| 3b | **幸存的滴剂** | 重新持有，停车，`ref.state`，`host.hold`，`ref.retry()`，`linger` |
| 4a | **链接和继电器** | 主机类型，主机地址（`placement`），路由，双向链接，中继和主体，IPC和WebSocket，流控制，心跳 |
| 4b | **权力及内务管理** | 撤销、主机间循环、`host.references`、`host.activity`、大小限制、压缩 |
| 5 | **例程和工作** | `self.routines`, `self.job` |
| 6a | **商店** | 存储（后端，表，查询，写入，提交队列，发件箱，文档引擎，迁移，导出），持久化文档，`self.table`，键控watch和退休 |
| 6b | **Durable和商店里的工作** | 持久的工作，Durable的`StoreStorage`，Chord源超过Durable的视图（`self.follow`） |
| 8 | **注册管理机构和`host.root`** | 注册中心，`self.writable`，`retryOn`，Durable的`registryReader`，`host.root`（`chord(fn, context)`和harness对象是p3的基本代码） |
| 7a | **依赖模型** | 超过提供者的请求，没有计时器的停放尝试，唤醒，发布门，getter，作为依赖项的注册表，`parked_long`（`slice-7a.md`，`dependencies/model.md`） |
| 7b | **在内核中重新加载** | `host.reload`：暂存、提交、回滚；重新启动（交换到2026-11-05）、删除和重新服务；在重新加载过程中持有和`accepts`；在重新加载过程中作业和注册；每个名称唤醒（`slice-7b/`简介） |
| 7c | **插件** | `chord/plugins`(discovery,`buildFacet`,`evaluateFacet`,`pluginFile`,`installDependencies`,the watcher,`rollout`,`mapStack`;no dev/prod split;内核每个插件的`load`/`reload`;`slice-7c.md`) |
| 10 | **HTTP和工人** | `chord/http`（服务器，`Http`注册表，响应作为描述，WebSocket条目）和`chord/workers`（每个地址一个worker，IPC，空闲停止） |
| 12 | **插件模型** | 导入（相对于存储库中，包名固定），版本化的应用程序API与Chord重新导出，每种API模块和合同文件与构建的导入检查，单文件插件，git安装，`testPlugin`，一个必需的根（`slice-12.md`） |
| 13 | **应用套件** | `chord/app`：`startServer`，`startWorker`，布局，工作者类型，所有者链接，默认拒绝，登录，CLI令牌，存储，文件插件，按地址导出，插件根和"应用更改"，基本代码作为API，引导和开始数据面（`slice-13.md`） |
| 11 | **Web和TUI** | `chord/web`（页面主机），`chord/react`（反应钩子），`chord/tui`与`chord/tui/launcher`（沙箱，启动器）和`chord/surfaces`（他们的服务器端），从p2的代码 |
| 9 | **遥测** | 跨主机的跨度、事件、度量 |
| 14 | **入场，命名实时查询，列表，按键连接** | 带有类型化值的入场，路由入场，由商店主机上的任何对象实时读取的命名查询，带有跳过测试和键控探针，计数，列表，列集 `exists` 和一对一的联接，条件作为数据（`slice-14.md`;建在部分，见"什么存在"和"结转"） |
| 15 | **可授予的成员和标志，带有消息的拒绝，提交索引，过时的持有者，懒惰查询** | 变体被可授予的成员和标志所取代，`deny(reason, message?)`，一个平等的开放读取索引，并为提交步骤保留键，持有者在停止后从未离开活的和陈旧的，一个引用的命名查询建立在第一次使用（`slice-15.md`） |

一旦切片4存在，游乐场（`apps/chord-playground`）将移动到新代码。 第三轮切割(C3-C16)及
结转条目在首先需要它们的切片中决定。

## 特征图

`design.md`的每个特性，按部分，分配给构建它的切片。 切片的规格涵盖了每个条目
分配给它；**实现者和评审者检查切片规范、此地图和整个设计**（所有者，2026-10-22）。 这里缺少的一个功能是规划错误：在需要它的切片之前添加它。 "Doc"是指有文件记录的
模式，没有代码。 在适用的地方会注意到已决定的削减。

| § | 特征 | 切片 |
| --- | --- | --- |
| 3 | `createHost`带`telemetry`，`onError`;主机无地址 | 1 |
| 3 | `createHost`与`principal`，`principalKey`（3a），`address`（4a），`revokedBy`（4b），商店（6a） | 3a, 4a, 4b, 6a |
| 3 | 具有静态方面的`load([{ name, facet }])`;启动屏障（主机生存期对象在`load`解析之前存在） | 1（报告失败的插件：2） |
| 3 | `connect`，`accept`，内存链接对，握手中的化身，协议版本握手 | 3a |
| 3 | 主机类型，地址，`route`（`authorize`，`resolve`），中继持有和调用，丢弃后重新解析 | 4a |
| 3 | 当它的地址仍然被暂停时完成的解析没有人服务（它的链接被拒绝，解析结果是`refused`；它的拒绝没有失败，或者一个新的解析，一旦暂停被取消了，最后一个版本就拒绝了链接），`RouteHandle.recover`，`suspend`的答案；§23：在开始时询问的停止是开始的停止（工人只保持路线决定的停止状态），推出恢复；例82 | 15岁以后(ERNDL-1293) |
| 3 | IPC和WebSocket链接、可信链接、每个源的ack时钟窗口（K个未跟踪状态消息、挂起队列、每个源的调用窗口N）、具有每个源的流控制的中继（`origin`、`closed`、发送者FIFO）、心跳 | 4a |
| 3 | 保持的第一个`bound`经过窗口（在等待状态之后，原点在一个回合中的第一个绑定）；在它下面的每个其他`bound`和`state`（中继的重新保持标记为`hold.rebind`，协议5）；设计§3的四个不变量 | ERNDL-1477 |
| 3 | 通过信任调用窗口（`callWindow`，在受信任的链接上没有宣布，可选的`hello.calls`），中继每个上游窗口（按上游链接和来源排队的中继调用）；每个链接和来源的事件窗口（`eventWindow`），事件票证，中继转发和过滤事件，没有自己的ack | 活动 |
| 3 | 超时：`closeTimeout`，呼叫耗尽，`readyTimeout`（C13：两个主机超时） | 2 |
| 3 | 供应商侧`linger`(C7:保留) | 3b |
| 3 | 停泊截止日期(=`readyTimeout`,C13) | 3b |
| 3 | `host.activity`(保活计数) | 4b |
| 3 | 对象外部代码的`host.root(fn, …)` | 8 |
| 3 | 超过提供者的请求：按地址的目的地、出版物门、未绑定的索引、仅针对选定提供者的检查；开始障碍的第一个结果（决定（a）） | 7a |
| 4 | 主体类型`P`，链接戳记主体，标识中的主体密钥 | 3a |
| 4 | 撤销（`revokedBy`，`host.revoke`，传播给孩子） | 4b |
| 5 | `local`类型：参数，成员，检查参数（Q15），结果未检查 | 1 |
| 5 | 获取时的版本和指纹匹配；保留成员名称（`then`、`release`、`state`、`retry`） | 1 |
| 5 | `remote`类型，具有主体密钥的标识，根据绑定检查调用 | 3a |
| 5 | 可授予的成员和标志（`grantable`，`flags`，`GrantableName`），`allow({ granted })`，仅在授予时调用的构建器，未授予的成员的`forbidden`;删除变体 | 15 |
| 5 | tick替换可授予成员和标志（`ticks`，闭包，`TickName`，`GrantedName`，`ticksOf`），`allow({ granted })`命名tick，正常形式与tick；`evolve`的tick编辑，`tickMapping`，一个较老的消费者的授予集 | tick(ERNDL-1304) |
| 5 | 运行时的`accepts`映射（旧消费者），每个键的键成员，`contract_mismatch` | 7b |
| 5 | 事件成员（远程`events`，本地`event(schema)`），`EventMember`/`EventSource`/`EventSubscription`，事件成员的成员检查 | 活动 |
| 5 | 跟随状态成员（`listOf(Row)`，`whileFollowed(schema)`，也由刻度给出），`VersionData.followed`，它们的正常形式的节点，列表规则（普通成员到达没有跟随源：`self.list`值或引用的跟随成员，在激活和暂存时） | ERNDL-1242 |
| 6 | 生命周期，每个身份一个对象，从种类和params（Q-A）的生命周期，工厂，激活，结束 | 1 |
| 6 | 故障原因，每个标识的退避，依赖恢复（R18） | 2 |
| 6 | `retryOn` | 8(第一个独立生活来源：登记处) |
| 6 | 停放的尝试（没有依赖期限或退避，在每次更改时唤醒，重试传递），`FailureCause` `waiting`，`parked_long`和针对循环的创作规则 | 7a |
| 6 | 一台主机上的循环拒绝(Q5) | 1 |
| 6 | 跨主机循环拒绝（保持头中的激活链） | 4b |
| 6 | 具有每个主体视图的共享商店；工人范围的本地所有者；搬迁后的本地居民 | 医生(1,3,2) |
| 7 | `self.get`，`host.get`，水合引用，成员作为watchables，`release` | 1 |
| 7 | 每个参考watch（随参考发布） | 1 |
| 7 | `ctx.get`（调用范围引用） | 3a |
| 7 | `ref.state`(tagged),`ref.retry()`,`host.hold`,调用parking,失败引用 | 3b |
| 7 | getter通过`waiting`等待；`host.hold`只为无效的params抛出 | 7a |
| 7 | 引用的可授予成员（可选，在授予时或首次生效之前）和`granted` | 15 |
| 7 | `granted`作为tick虫和他们给的成员；一个老消费者的`granted`读回历史 | tick(ERNDL-1304) |
| 7 | `state: false`(C8:切) | - |
| 7 | 一个主机的远程引用共享一个线保持（每个路径共享密钥，看到成员，非最终版本取消自己的调用，首先，私有重试后`too_large/part`，保持跨度为共享工作;规范`shared-holds/design.md`） | 共享持有 |
| 7 | 作为注册表的可选依赖项 | 医生(8) |
| 8 | 带遥测和信号的`ctx` | 1 |
| 8 | `ctx.principal`,`ctx.incarnation`(R20),`ctx.get`(3a);中继化身(Q13,4a) | 3a, 4a |
| 8 | `ctx.trace` (C11) | 9 |
| 8 | `ctx.admittedOrigin`：web起源一个入口点承认了来自（`accept`的`admittedOrigin`；HTTP链接端点的`request.origin`）的子链接；该链接的，不在主体或共享密钥中，不由`ctx.get`携带，从未发送 | 承认产地来源(2026-12-14) |
| 8 | 一个作业的`ctx.jobId`，`ctx.state` | 5 |
| 9 | `defineDocument`，单例和键控句柄，`self.document`，内存文档（P2） | 1 |
| 9 | `self.tx`，`tx.draft`，`tx.retire`，草稿撤销（R12），无存在检查（R13），每个对象的行 | 1 |
| 9 | `handle.change`/`handle.retire`短带(c14:保持) | 1 |
| 9 | `initial()`每个定义检查一次（R8，D3） | 1 |
| 9 | `persist`，`checkpointWhen`（持久化文档所需），仅在本地空params对象（P3）中持久化，驱逐 | 6a |
| 9 | 键控watch（`handle.watch(key, ctx)`），`handle.at(key)`，退休作为标志（决定"一个退休机制"） | 6a |
| 9 | 记录上的版本、`migrate`、模式指纹 | 6a(重新加载时内存迁移:7b) |
| 9 | `schemaFingerprint(schema, name)`：模式的正常形式指纹，导出为应用程序自己存储的形状 | ERNDL-1379 |
| 9 | ~~facet文档，服务对象的交易跨越其facet文档~~（删除：c16接受，所有者，2026-10-26） | 1，在6a中移除 |
| 9 | 跨所有者的规则，协调例程 | 医生(5) |
| 10 | 存储：后端，表，查询运行器，写入，提交队列，发件箱，迁移，导出/导入 | 6a |
| 11 | `Watchable`,watch(Chord的`Watch`),批次(W1),重入 | 1 |
| 11 | `NativeWatchable`, `self.writable` | 8 |
| 11 | Durable的视图作为源（`self.follow`超过Durable的`observeXXX`） | 6b |
| 11 | 实时查询（`self.query(table, q, limit)`：在实时之前运行，每次触摸提交重新运行，差异） | 11岁以后 |
| 10 | 列集（`defineColumns`、`exposes`）、`exists`、`existsNode`、一对一`join`、数据条件（`compile`、`whereNode`）、存储读取、跳过测试和探针 | 14 |
| 11 | 命名查询（`queries`，`self.queries`），`self.liveQuery`（跟随值的参数），`self.count`，`page` | 14 |
| 11 | 在一个命名查询上列出（`self.list`：通过一端的行，每个列表一个窗口，然后是键，`more`，通过重新加载的结束；页面直到ERNDL-1177） | 14 |
| 11 | 随后的提交只涉及它更改的行：通过键和二进制搜索拼接，提交索引的键和通过拼接解码的行，一帧拼接操作；每个列表和提交的行数组的一个平面副本（D61，D70） | 14（ERNDL-1177） |
| 11 | 多个命名查询的列表合并为一个 | 14(结转) |
| 11 | 需求：通过派生、引用成员和读者的参数传递的每个源的追随者计数；对象跟随其普通成员，而读者没有跟随成员单独读取；激活后武装的读者在追随者改变后恢复或暂停微任务；暂停列表没有窗口（D3）；`openWhenValued`；作为源状态一部分的可用性（`none`，第一个失败告诉）；对象级需求（持有者跟随和旧版本的普通成员，然后是任何尝试运行）；所有者自己的`self.query`暂停；根据其决定录取;没有遵循成员的版本没有任何内容 | ERNDL-1242 |
| 11 | 提交索引：提交跳过-仅测试其写入可以关注的读取（按相等存储桶，保留键） | 15 |
| 3 | 为什么一个链接关闭（`chord.links.closed { reason }`），一个心跳关闭报告（`link_closed`）；一个摊位没有留下一个活的和旧的持有人 | 15 |
| 11 | 首次使用时引用的命名查询 | 15 |
| 11 | 一个facade：一个引用的`queries`成员重新暴露（一个子集与所有者的模式，读作所有者的声明，一个与它的直接读取器一起读，在所有者和facade的重新启动中移动） | 立面(ERNDL-1290) |
| 5, 11 | 有序成员（`ordered(Row, { key, order, direction })`，仅限本地，自己的指纹节点），`self.ordered`（在列表读取时附加，由一个提供程序对象的屏幕共享，失败报告一次并在后续退避后再次附加），在引用的有序成员上列出（一个窗口通过一端，上升的顶级拼接剪切到它，它们的密钥行发送自己的差异，其他任何整体，`more`在调用时，`moreAfter`确切地说，两个对象重新启动的保持结束），`sortedSplices`;一个门面重新暴露一个和一个列表在自己的来源。 | 恩德尔-1317 |
| 10 | `bool`索引列（表，列集，`evolveTable`的`index`） | 恩德尔-1317 |
| 11 | 所有者值上的有序源：`self.ordered(attach, { project })`，任何按其投影顺序排列的值，它们的类型调用，一次应用的每个调用（数组拼接或重新传递），仅针对窗口行的投影，第一个结束和搜索的探针（`chord.ordered.projected`），抛出`project`失败其列表作为映射，一旦应用失败的调用，就在微掩码上报告失败 | ERNDL-1381 |
| 11 | 一个有序的成员在一个变化的输入上：`self.ordered(over, attach)`在一个可写的上（否则拒绝，也在暂存中），每个新的值放弃附件（它的调用和延迟的结算不再计算，在下一个附加之前分离），每个列表的窗口再次作为同一列表中新输入的第一页开始（输入的请求在被删除之前，`more`同时是新行的一页，一个帧），保持结束其输入的位置（每个输入的标记：提供程序的重新启动打开一个第一页，暂停的列表不读取），一个`more`首先调和输入 | ERNDL-1399 |
| 10 | 缓存表：`self.cache(table, { columns?, indexes?, ordered? })`，`byEq`/`byPrefix`（带有`where`，`eq`列内的前缀）在该行自己的缓存列上，有序的`byEq`索引，每个索引都镜像一个表索引（其SQL读取，计划测试），一个队列中的负载由其尝试结束以排序的条目排序一次，提交步骤的密钥命名，批量密钥选择，按密钥回读（在失败中途发布），组的复盖，采用提交当它们的路由不变时，用替换的行提交，在提交的每个缓存之后的更改提要，每个所有者和发布，计数器 | ERNDL-1354 |
| 10, 5, 6 | 缓存表的行：所有者句柄上的`rows()`，步骤检查的视图（通过其组的复盖）和`cached`成员的读取，每行一次，没有顺序说明，没有副本 | ERNDL-1395 |
| 10, 5 | 缓存记录：`map`从回读（`columns`）的行到所有者的记录，按其结果键入，键，索引和`intern`列与存储的值保持（每条记录检查），相等的记录没有变化;`schema`精确在每个深度为`cached`成员;`intern`列;一行索引条目作为`OneRow`;`opt`列和`put`由自己存在 | 恩德尔-1380 |
| 5, 6 | 步骤检查（`tx.check((read) => …)`，按类型和运行时同步，在提交的写入之前，通过组的复盖；抛出拒绝提交，对象保持活动状态）；`cached(cachedFacts({ name: { row, key, indexes?, ordered? } }))`成员（仅限本地，它们自己的指纹节点与表单，所有者自己的缓存根据事实的行、键和声明的表单进行检查，引用的读取句柄在检查的`read`中没有读取，由事实键入，由所有者重新启动移动，没有活动实例的`unavailable`） | ERNDL-1354 |
| 10, 11 | 缓存表的单位从磁盘上加载的读取（驻留），可加载的跨单位索引，冷有序范围：取消，被世界取代（[ERNDL-1379P4：世界：事物层的内存世界服务于每个列表](https://linear.app/earendil/issue/ERNDL-1379)） | ERNDL-1355 |
| 11 | 从内存提供的查询（`self.cachedQueries`），跟踪缓存和备忘录的读取，一个`cached`成员在其内部读取：取消，被世界取代（[ERNDL-1379P4：世界：事物层的内存世界服务于每个列表](https://linear.app/earendil/issue/ERNDL-1379)） | ERNDL-1356 |
| 6 | 带有类型化值的入场（`admission`，`admit`，监视表，舞台表演的排练，承认对象中没有作业） | 14 |
| 6 | `deny(reason, message?)`：作为拒绝者`details.message`中的人的数据的消息 | 15 |
| 3 | 一条路线的准入（`RouteOptions.admit`，每个主体和地址一个决定，拒绝后的围栏，`createWorkers`'`admit`） | 14 |
| 10 | `deleteHostData(address, ctx, { plugin })` | 14 |
| 22 | 失败类型`denied`;每次确认绑定围栏 | 14 |
| 11 | 事件：发射计数器，发布状态后的事件刷新，每个绑定的资格，围栏外的侦听器，重新暴露，`self.events` | 活动 |
| 12 | `self.derive`，每个成员的失败，未修补时懒惰，`mapShared` | 1 |
| 12 | 货柜宽度基准(R24) | 9 |
| 13 | `self.open`,关闭原因,顺序,重启模式(R16) | 2（重新加载时重新启动：7b） |
| 14 | `self.on`（W2b），`self.onLive`，`sleep`，`untilAborted`（C4b）;跨重新启动的例程 | 5（重新加载：7b） |
| 15 | `defineJob`,`self.job`,intent/run/finish,state documents,dedupe(Q9),`busy`,`running`,blocked `finish`(C32);persistence,resume,restart limit;`accepts` in use | 5（持久性：6b;`accepts`和重新加载：7b） |
| 16 | `defineFacet<P>`，仅作为声明的方面（在6a中删除的文档和例程） | 1, 6a |
| 17 | 注册机构：`defineRegistry`，贡献，`compose`，版本（Q8），使用站点守卫 | 8 |
| 17 | 注册表读取器作为停放的依赖项（`waiting`），`host.registry`等待，最后一个好的值在贡献离开时下降 | 7a |
| 18 | `constant(value)`，启动数据作为核心对象（`SessionInfo`） | 1(核心刻面图案:4a) |
| 18 | 作为核心对象的平台绑定 | 医生(8) |
| 19 | `host.references`(存在) | 4b |
| 20 | 流由其所有者`steps`帮助器（Questions service）保存 | doc(5);延期决定#9,#11 |
| 21 | `host.reload`：暂存，原子提交，用旧代码的旧工作重新启动，删除和重新服务 | 7b，重启-仅限2026-11-05 |
| 21 | 加载插件（加载器D），开发循环；跨主机的推出是应用程序的（决定"切片7b的开放点"（3）） | 7c |
| 21, 23 | `PluginRuntime.runs`（每个脚本的摘要和目录）；一个worker发送它与`ready`、`reloaded`、`reload_failed`一起运行的内容；rollout在每个worker的回合决定（从其开始消息开始的worker），并且只发送一个它不运行的集合；一个start一个rollout恢复rollout的集合的负载，稍后的rollout在启动后发送给它；start计时器复盖应用程序的启动钩子；从`workers/child`导出的报告和错误的交叉；`test/bench/workers-rollout.ts` | 15岁以后(ERNDL-1296) |
| 22 | 消息格式，标头架构，未知id，每个链接每个提交一条消息，消费者应用ops，插件错误 | 3a |
| 22 | 继电器，每个部件的大小限制，原点的压缩，适应的绑定得到差异 | 4a（继电器），4b（限制，压缩），7b |
| 22 | 痕量载流子(R5) | 9 |
| 22 | `event`消息、`ack.events`、编解码器、部件限制和事件值的压缩 | 活动 |
| 23 | `useEvents` (`chord/react`), `TuiScope.on` | 活动 |
| 23 | `useLive`（`chord/react`），`TuiScope.live`：一个引用读取时，在其`granted`之后（替换`useVariant`和`TuiScope.variant`） | 15 |
| 23 | worker：在其链接的工作结束后发布的worker退出，其在`WorkerState`中的化身;路由的`opened(incarnation)`（§3） | 14岁以后(2026-11-15) |
| 27 | 事件编辑（`event`，`addEvent`，`removeEvent`），`accepts.events`，每个旧版本每个emit一个映射（`event_mapping_failed`） | 活动 |
| 27 | 替换的`current`：对象的当前方法和状态成员(`call(args, ctx, current)`)，仅在其提供程序具有替换时由尝试保留 | 恩德尔-1358 |
| 23 | HTTP（路由，包装，作为描述的响应，请求主体，插件套接字），工作者;通道和分块传输保持所有者模式，直到第二个用户 | 10 |
| 23 | 该应用程序套件：`startServer`，`startWorker`，开始数据对象，默认情况下拒绝，登录（`SignIns`），所有者链接和令牌文件，设备配对，文件（带有分块传输），按地址导出和导入，插件根 | 13 |
| 23 | web和TUI：基本捆绑包，注册的插件脚本和组合文件，`WebScripts`/`TuiScripts`，`startPage`与连接循环和就地重新加载，反应绑定，沙盒终端（启动器，沙盒，`TuiScope`），主题（`Themes`，`ThemeChoice`，CSS变量，终端颜色），CSS模块 | 11 |
| 21, 23 | 基本更改回答重新启动需要：`Plugins.changedBase`命名文件，应用程序的扫描读取每个跟踪文件，以便在计数之前每次保存（D136，D172，D179;每个读者，读取有界，`compare_failed`：D154），套件的`applyChanges`回答`restartNeeded`，一个没有构建的基础记录为从未构建，开始的库存拥有新的基础文件，插件使用的基础文件标记两者，根标记`installed`及其链接未修补（d210），基础构建和扫描在关闭时杀死的基础子，表面的上下文在http耗尽之前由工具包结束，`WebScripts`/`TuiScripts`v2带有标记的构建状态，然后是`self.follow`，一个插件发布的文件编码一次（没有实时重建：决定"基础更改回答重新启动需要"） | 基础变化(ERNDL-1294,2026-11-29) |
| 21, 23 | 标记的`base`命名已更改的基本文件（按顺序，空时无），从比较事件和扫描开始，从不扫描自己;相同的数组`changedBase`回答 | 标记中已更改的基本文件(ERNDL-1315,2026-11-30) |
| 21 | 插件是存储库的文件夹：存储库的根，`chord.plugins`文件夹或一个插件（顶部或`src/`），按文件夹路径命名，每个安装顶部安装的最近`package.json`的依赖关系（npm的工作区规则），安装标记，使用每个文件依赖关系检查构建复制根文件，`tops`和`links`（决定"插件是存储库的文件夹"） | ERNDL-1542 |
| 23 | 测试Harness的构建备忘录：`BuildMemo`根据Harness的合同（没有验证），单次飞行，`changedInputs()`用于退出检查，`webSurface({ memo })`与条件解析一次；工人基地通过条目和条件，`createWorkers({ memo })`；只有一个绝对的，标准化的条目命名一个文件，其真实路径位于其目录下（决定"测试Harness的构建备忘录"） | 恩德尔-1586 |
| 21 | 构建读取的每个文件都是一个输入：一个平面自己的或复制的扩展文件，没有Chord的加载器（`.txt`）读取，记录和加载esbuild的默认值（决定"构建读取的每个文件都是一个输入"） | 恩德尔-1586 |
| 24 | Durable集成：`chord(fn, context)`(Q6)，a `RegistryReader` over composed registry;harness对象及其模型和env registry是p3的（基本代码，所有者，2026-10-27） | 8(Chord零件),p3 |
| 24 | `StoreStorage` | 6b |
| 27 | 版本表：合同（l1完成），注册管理机构8，文件6，作业5，链接协议3a | 如所列 |
| 7, 22 | 引用的跟随成员（没有值也没有最后一个值，除非声明：下面的行），消费者的跟随计数每线保持，`hold.follows`和带有编号跟随集的`follow`消息，一个`state`条目的`fresh`和一个`bound`条目的`follows`回响它们（栅栏），继电器保持最新的跟随，`PROTOCOL_VERSION`3 | ERNDL-1242 |
| 7, 11, 22 | 持有声明的跟随集（`HoldOptions<C>` `{ follow }`，`FollowedName<C>`，`"all"`）：引用生命的租约，以其`hold`命名并按其对象计数；在§7的常见情况下，引用水合和提供者的`bound`仅在每个成员有其第一个结果（`FirstOutcomes`，以实例的分离结束）时发送，通过链接永远不会没有它们；`followMembers`稍后添加名称；示例100 | ERNDL-1476(排水,回滚,映射:ERNDL-1490) |
| 6, 7, 22 | 一个消失的引用保持它的最后一个状态：同步读取一个被拒绝或结束的引用回答它的最后一个值（它的最后一个授予的每个状态成员，读或不读）和最后一个授予；一个从未被重视的成员抛出结束的错误，一个自己失败（也没有被授予，对于一个现场看到的授予）它的失败；获取调用（`watch`，`on`，`followMembers`，调用，成员的源）拒绝结束的一个；一个消费者将其副本保留在拒绝上；一个结束的依赖项上的实时派生计算。最后值 | ERNDL-1536 |
| 10, 27 | 品牌：`Brand<B, N>`和`str<T>()`，`int<T>()`，`num<T>()`在任何字符串或数字子类型上，使用`default`，仅类型（普通模式，JSON和指纹），名称堆叠成子品牌;表键保留每个键列的类型，比较从列单独推断（父级，其他或普通值拒绝，子品牌通过），`replacePrefix<T>`;示例101 | 恩德尔-1537 |
| 27 | 一个被跟随或普通的成员是一个进化编辑（一个普通的版本保持它的订阅和要求；它的持有者一旦有了第一个结果就会水合；一个声明的跟随集只有在§7的常见情况下是相同的承诺） | ERNDL-1242，ERNDL-1476 |
| 29 | 遥测跨度、事件、度量、载体 | 9(成本计数器:每片) |
| 30 | 每跳成本守卫 | 每一片 |

## 大小

总共大约9-10k源线，如层估计（所有者：好，在Durable的顺序）。

## 结转

义务一个切片故意留给后来的一个，在必须做他们的切片下，与他们来自哪里。
规则（所有者，2026-10-22）：谁推迟了某件事（这个会话，一个子 Agent，一个审阅者）就把它添加到这里
更改；切片的规范包括其部分的每个条目，其构建和审查检查它们；一个完成的条目是
删除（切片的规范和代码是记录）。 从`carry-over.md`（业主，2026-10-24）搬到这里。


### 主机键控数据（决定"文档和表行可以属于主机"；规范`host-keyed/spec.md`§9）

-**将存储的字符串键文件转换为主机键**需要明确的一次性存储迁移（
  鉴别器拒绝一个隐含的）;没有一个是建立的。
-**将主机列添加到现有表：**`evolveTable`拒绝（主机列没有默认值）;新的基础工作。
-**导入时的迁移需要导入主机上的所有者代码：**没有所有者服务的商店拒绝
  存档其表较旧或已导出`migrating`。

### 任何切片（协议和检查）

-**凹凸`PROTOCOL_VERSION`**对于任何消息或原因的变化（它是2，因为切片15，它涵盖了每一个变化
  这里列出;切片3b增加了`retry`，`loading`和`failed`的`retryIn`;切片4a部分，列表`bound`,
  `hello`的`calls`，`ack`，`ping`，`pong`，`closed`,
  `origin`和持有的`address`，`principal`和`incarnation`;重新加载构建`call`的`old`和
  `unavailable`，`version`和`reload_cycle`;事件构建`event`，`ack`的`events`和可选
  `hello.calls`;all without a bump:nothing is deployed)。 （所有者，切片3b。）
-**未构建停泊截止日期的每类型复盖**：停放的调用等待引用的`readyTimeout`。 建造工程
  只有在真实的情况下才需要它。 （切片3b规格。)
- 没有CBOR;只有当基准将编码显示为瓶颈时才重新访问（切片3a和4a没有）。 (L2决定。)
-**Durable对话视图在重新保持时的大小**是pi#11327（窗口视图）着陆之前的已知成本。 （切片4。)

### 任何切片（持有对象和热路径的内存；从持有内存传递，2026-11-25和热路径传递，2026-11-26）

-**一个有参考的决定会根据上下文的**（`AbortSignal.any`，1.2KiB和它的一个）保留一个信号
  监听器，`Decision.#followUntilAborted`），只有在中止调度的地方结束它的跟随，他们总是
  结束于：在上下文自己的信号的侦听器之后，在以后从它发出的信号之前（一个开瓶器的，一个
  resolver的）。 这两个订单都是可观察的（`test/host/admission.test.ts`"which opener timed out...",
  `test/host/route-admission.test.ts`"仍然被告知在侦听器中失败的引用......"）。 决定规则(an
  尝试的后续结束之前，它的中止被派遣，说）和所有者可以结束他们一个电话，没有任何。
-**引用是字典模式下的对象。**其`state`，其`granted`和每个可授予成员都是自己的
  访问器（`Object.defineProperty`），V8保存在字典中（每个访问器256b和大约130b，每个
  `self.get`、`host.get`并保持）。 每个合同版本的原型上的访问器将是快速属性，但它们
  没有自己的属性（`Object.keys`，一个点差）；决定是否可能改变。
-**激活的步骤是异步函数**（`#activate`，`#runAdmission`，`#ownSteps`，`#decide`，`settle`和
  其他：每个0.3至1.2KiB）。 运行那些公共路径永远不会作为普通函数等待的函数节省了大约3kib
  每个持有和每个重建的垃圾，与转弯保持；再次取出作为太脆（业主，2026-11-26）。
-**列表的窗口保留后端的行**（`store/window.ts`）：节点：sqlite返回一行作为一个对象
  字典模式，每行两列比其值的数组多约240b。 保持价值观，用一个
  每个语句的列列表与实时查询的`DecodedRows`一样，每运行50行大约需要花费11µs。 未定的贸易
  (`test/bench/list-heap.ts`)。
-**节点：sqlite的`setReturnArrays`**在后端：在微型工作台中选择100行43→30μs，没有
  源处的字典行，但存储的每个行访问都会更改。
-**`Binding.followInstance`**给每个命名查询的读者一个发布闭包（每个实时查询约40b）；
  token反而需要`ReferenceQuery.follow`返回别的东西。
-**复合键由每行JSON文本标识**（`store/read.ts`中的`identity`;每个提取行制作一次
  于读取及其解码）。 按列嵌套的映射被构建并取出：更多的内存在第一个键
  列不同（8列键2,621对每行363b），另一个相等（bigint）和其他设置大小。 一个设计
  这比每个关键形状的文本更好：选择每个保留的集合（只有一个第一个值复盖许多的嵌套映射
  行），将值规范化为JSON的相等优先（非有限数为null，bigint拒绝），保留`Set`的API。
-**一个远程对象在每次保持时字符串化其参数**（`remote/remote-object.ts`）：每个引用少约100b
  客户端；重新持有（在重新连接后，或在同一链接上再次承认它的路由）再次支付文本（a
  32KB param：每次重新保持91对31μs）。 保留文本为每个引用50B。
-**提交索引没有记录跟踪：**评论比较了候选人，他们的顺序，查找SQL和
  跳过,探测和运行种子随机世界的计数在通过之前的代码. 作为夹具保存（记录
  一次，通过测试重播，故意重新记录），以后索引的更改将以同样的方式检查。
-**2到17个项目的解码列表具有`push`的容量**（`link/binary.ts`：两个项目的解码`bound`314
  反对192B每持有，瞬态）。 精确大小的列表每条消息的解码成本为142→219ns.
-**当它超过链接限制的三分之一（`within` in）时，再次放置一个已送达的保留会走它的params的文本**
  `link/part.ts`;基读取保留的字节长度）：1MiB的param在2MiB下限制13.2对3.1毫秒
  重新发布。 每个服务保持的字节长度将结束它.
-**一个不存在本机UTF-8计数的长文本编码**（浏览器：`Buffer`；`Writer`在`link/binary.ts`中）
  保留不适合每个单位三个字节的文本的其余部分，并复制适当大小的帧：1Mi的文本
  两字节单位5.77mb缓冲区和1,437个字节,而在通过前3.16mb和744个字节. 在节点上，其余的是
  数得准确。
-**编码器从消息**（`link/binary.ts`中的`partsLength`：部分和
  他们的前缀完全正确，一个失败的单位72b，一个事件的24b，一个文本的单位，一旦一个失败,
  每个文本在其UTF-8）。 在51个框架形状中，在通过之前根据代码测量的审查（节点，中间）
  在缓冲区和时间上都没有一个在它之上;在一个之上：错误很长的失败（1.06到1.39倍
  缓冲区，在0.3到1.0倍的时间），事件与小id和邮票（1.44到1.55倍的缓冲区，在
  时间的第六个），一个不是ASCII的兆字节文本（相同的缓冲区，时间的1.09到1.25倍：
  其字节的本机计数）。 估计为每个消息运行：每个重建对象大约0.3kib的垃圾
  `hot-paths.ts`（它对持有和成员的循环）;索引循环将结束这一点。
-**小项目**（每个30到60b）：打开查询的编译计划包装器，给定查询的参数包装器，读取
  计划的平等条目;一个消费者的`#move`批量关闭和列表副本（每次移动大约0.3KiB的垃圾）。

### 任何切片(寿命)

-**由插件代码保存的结束尝试保留其对象的过去**（在事件构建中找到，预先存在）：
  在尝试结束后保持工厂的`self`（或到达它的句柄：源，可写）保持尝试,
  它的对象和他们到达的东西，其中一个提供者侧它的链接退休。 转载于提交前
  事件构建（`8a88d13ba`）：一个远程类型，其工厂将`self`推入测试的数组中，服务于
  `rawLinked`；raw peer持有，得到`bound`并释放；`expectCollected` over
  当数组持有`self`时，`instancesOf(ProviderSide, "message")`失败，并且在没有它的情况下通过。 不包括
  任何测试：事件GC测试在收集之前清除他们保留的尝试（`test/remote/provider.test.ts`,
  "只有当供应商的活动门票耗尽时，才退出供应商的记录"）。 一个结束的尝试是否应该削减它
  reach（其对象，其链接的记录）未定。 （事件建立评论。)

### 缓存表：访问模型的下一个Chord项（ERNDL-1354的设计）

-**Residency**([ERNDL-1355Chord:cached tables(residency)](https://linear.app/earendil/issue/ERNDL-1355)):canceled,
  被世界所取代（[ERNDL-1379P4：世界：事物层的记忆世界服务于每一个
  列表](https://linear.app/earendil/issue/ERNDL-1379))。 它是：缓存的单元在读取时从磁盘加载并可能离开
  内存；一个跨单元索引通过其SQL读取加载（`statement`）；一个既没有加载也没有完整的索引的读取是
  悬而未决，从不短。 每个缓存都保持整体驻留。
-**从内存中提供的查询**（[ERNDL-1356Chord：从内存中提供的查询
  记忆](https://linear.app/earendil/issue/ERNDL-1356)):被取消，被世界取代([ERNDL-1379p4:The World:
  事物层的内存世界服务于每个列表](https://linear.app/earendil/issue/ERNDL-1379)。 它是:
  `self.cachedQueries`复盖缓存表，遵循提交中的更改提要（`TableCache.subscribe`）
  发布;读取其函数和备忘录中的`cached`成员（今天只有一个步骤检查的`read`读取一个）。

### 后来：如下（当一个案例需要时）

-**在耗尽、回滚或通过版本映射期间声明的跟随集：**这样的保持绑定为没有
  跟随集合，它的声明成员来自他们自己的开始（在对象的主机上，引用同时存在于一个
  链接`loading`直到每个副本的第一个结果）。 在那里等待他们也需要每个（持有者版本）的需求,
  成员）达到排水和继任者的尝试，§27的隐含成员在相同的洞下。 （ERNDL-1490,
  从ERNDL-1476的第7轮头开始,它的第7轮壳作为它的规格.)

-**`self.follow(over, attach)` over A JSON watchable**（引用的成员，文档，派生）：仅注册表
  值和可写入值是通过身份进行比较的；JSON源是通过操作进行更改的，因此新值不是新值
  运行时附加到没有比较的情况下决定. （ERNDL-1191。)
-**一个持有的附件的退休折叠到它的替换：**调用一个新的附件之前，它解决是
  给定为一个`[["r", newest]]`，`retired`为假；其中的退休不进行。 Durable的意见
  在不断变化的来源（谈话）不退休。 （ERNDL-1191。)

### 工人：退出顺序留下了什么（决定"工人的退出在其链接的工作结束后发布"）

-**当取消时，退出的工作人员发出的服务器中继**到另一台主机的呼叫被取消
  到达：它在该主机上的事务可能在服务器发布退出后提交。 等待它需要
  其他主持人的答案;当一个案例通过继电器报告时构建它。
-**p2保留其手写生成检查**（其主体的`generation`，其报告方法中的检查）
  直到它被移植：它现在将`store`传递给`createWorkers`，所以它们是多余的，而不是错误的。
-**`useLive`的快照**（引用的`granted`，所以两个不同授权的`live`状态对React不同）是
  通过页面测试（安装时的授权更改），而不是强制合并渲染。

### 进程锁

-**在发布内核锁之后删除遗留检查**（决定"进程锁是
  macOS和BSDs上的内核锁定"）：在`src/node/workers/lock.ts`中，flock地址的`legacy`字段,
  `legacySocket`，`LEGACY_NOBODY`，`legacyGone`，`releasing`及其在`processLock`中的调用;在
  `test/node/workers/lock.test.ts`描述"上一版本的持有者"；夹具
  `test/node/fixtures/workers/legacy-holder.ts`;上面的CHANGELOG的线路停留。

### 稍后：重新加载（当一个案例需要时）

-**表的`rebuild`**（键和列类型的更改）：`evolveTable`对它们没有编辑；只有在
  真实案例需要它。 （Slice6a的第二个规范审查;在slice7b的范围之外，`slice-7b.md`§12。)

-**内容比较插件标记：**插件的`dirty`标记保持锁存，直到插件被应用（重写
  相同的字节，或更改及其还原，弄脏它）;将插件的文件与其上次应用的字节进行比较
  构建读取（`BuiltFacet.inputs`已经保存了它们的哈希值），就像`base`现在所做的那样。 (p3步骤0a,
  `apps/p3/docs/step-0a/book.md`。)

### 切片14：剩下的两部分（规范`slice-14.md`；构建报告，2026-11-15）

尚未建成:

-**列出多个来源**（§4"来源";列表测试的三分之一;§9项目3的合并列表）。 业主
  允许它等待;直到那时稀疏的人的驱动程序是单独的读取（`test/bench/slice-14.ts`测量
  他们如此）。
- 例子`73-sidebar.ts`，`74-access.ts`和`75-reload.ts`（§9项1, 7, 9, 10, 11); 页面、服务器和
  worker reload suite的测试案例17到22（内核级重新加载测试存在：命名查询，列集和
  `test/host/query-reader.test.ts`，`named-query.test.ts`和`list.test.ts`中的列表（`tiling.test.ts`与ERNDL-1177一起去：`list-model.test.ts`，`list-cost.test.ts`）;入场
  和路线准入在`test/host/admission.test.ts`和`route-admission.test.ts`）;一个列表的重新持有内
  `linger` over a link(§9item8);"a server restart with a new `admit` uses it"(test21's integration case).

由第二部分留下（入场，路线入场，`deleteHostData({ plugin })`;built2026-11-15）:

-**失败的承认对象遵循拒绝和另一个允许的值，没有其他：**失败的源
  当对象失败时，什么也不改变，而一个对象的准入本身被破坏了（一个值是no
  决定，一个`admit`抛出）遵循什么，直到`ref.retry()`或重新加载。
-**已结束的接纳源**（已撤销，其主机已关闭）会像已结束的依赖项那样中断尝试
  （`broken`，设计§6），而不是`failed { waiting }`作为§2.2的表格词;它永远不会回来，所以没有什么会
  唤醒等待的尝试。 通过依赖检查进行测试，而不是通过自己的入学测试。
-**`AdmitSelf`没有类型参数**（规范写`AdmitSelf<P>`）：它没有任何依赖于主体
  类型。
-**两个人不能扩大params的读取**（§10测试13）仍然没有写入：它希望工作的例子
  `PersonAccess`（来自录取来源的条件），这是p3的。
- 凹凸`PROTOCOL_VERSION`为`denied`与p3的第一个版本。 完成:从第15片开始是2片.

由第一部分本身留下:

-**列表的结尾由其对象**（`ChordObject.listMemory`）保存，而不是像§4那样保存在内存文档中
  说：同样的生活（跨越尝试，与对象一起消失），没有文件机械在阅读的采用。
-**测试文件：**`store/read.ts`，`store/ranged.ts`，`store/open-query.ts`和`store/page.ts`没有自己的测试文件;他们
  分别在`test/store/reads.test.ts`、`test/store/skip.test.ts`和`test/store/read-plan.test.ts`中进行测试。
  `host/query-reader.ts`通过实时查询和列表进行测试（`test/host/query-reader.test.ts`,
  `list.test.ts`,`named-query.test.ts`);`state/framed.ts`和`host/read-declarations.ts`自
  (`test/state/framed.test.ts`，`test/host/read-declarations.test.ts`)。
-**`self.count`没有选择加入**（第4轮的决定：`counts`列表被删除；`slice-14.md`§3.1）。 任何读者
  可以计算任何命名的查询;指南说要计算什么。
-**来自后续来源或本机**的读者的论点在打开时不可用：读者在之前打开
  土着人（等待尝试没有），所以他们的参数派生出读引用、注册表、可写和
  先前只读;一个读取其他内容的尝试失败`broken`与该规则。 案例：列表
  他的论点来自`self.follow`。
-**一个被删除的提供者的读者保留其命名的查询**（它的映射，所以它的代码）与他们的最后一行，直到他们
  结束或提供程序再次服务：运行在删除之前所做的提交可能仍然需要解码。 A重新启动
  提供者的旧查询一旦其读者阅读后继者的（测试）就会被收集。
-**作为数据传递的条件内的`exists`**（`compile`，然后`whereNode`或`existsNode`）不携带列
  类型：它的操作数是根据现在绑定的表检查的，而不是根据写入条件的集合检查的
  （一个类型化的`exists(Set, …)`是）。 条件由服务器代码构建；节点没有可携带的类型。
-**`store/reads.ts`保存三件事**（读取的索引，与持有的表的集合绑定以及它们的
  watchers，`ReadRefresh`）：在下一次更改时拆分为`reads.ts`，`set-bindings.ts`和`read-refresh.ts`
  在那儿。 在代码审查第2轮没有完成：`store.reads`是审查的复制使用的名称。
-**代码审查回合1的小剩菜：**`QueryPage`（合同）和`Page`（商店）是一个形状与两个
  名称；列表的方法在值`more`和`moreAfter`旁边是`more`，正如规范所说。
-**共享读取强烈持有其订阅者**（`store/shared-read.ts`;ERNDL-1176，Opus的解释检查）：a
  读者离开它只有通过它的尝试结束（`detach`），它的失败或另一个读取;一个对象下降没有
  它的尝试结局将保持订阅。 一个对象今天结束的每一种方式都分离（测试过：释放、失败、重新加载,
  一帧时离开的订户）。 仅当个案丢弃对象而不结束对象时，弱订阅。
-**列表的窗口不在列表之间共享**（决定"相同的实时读取共享一个源"和"列表是
  它的查询行通过一端"；ERDL-1176，ERDL-1177）：实时查询和计数每个共享一个读取（提供程序）
  instance,query,arguments,shape);一个具有相等参数的查询的两个列表仍然是两个窗口。 下一页(D6's
  第二步）：每个目标（提供程序实例，查询，参数）一个窗口通过最深的读者端，每个
  读者结束和自己的`more`，一个新的读者自己的第一页。 （后面跟着键的窗口仅更改其
  自D61以来更改的行：拼接，按键保存键，拼接操作的帧。)
-**一个对象自己的命名查询是由它的名字**（ERNDL-1177轮4和5）：一个列表保持其结束的路径
  它的读取器通过（提供程序，引用成员，名称）获得了它的查询;一个查询它自己的对象读取没有成员,
  因此，一个对象中的两个名称（两个`self.queries`调用）共享一个结束。 情况：这样的一对由列表读取。
-**失败的迁移持有读取**保留它们的行并保持持有；§5要求`failed unavailable`（"表x是
  未准备好"），将行作为最后值。 案例：一个屏幕，必须说明为什么它是陈旧的。
-**Staging将记录的句柄称为表，对象的命名查询或其他任何内容。**给出的表
  给`self.query`的读取器和命名查询在暂存时被拒绝；给出引用成员的读取器
  当引用绑定时，在激活时找不到命名查询（状态成员，方法）：
  记录的参考不载有其合同的成员种类. 案例：重新加载中的错误成员名称
  应该保留旧的代码。
-**`evolve`和`accepts`为命名查询和有序成员编辑**（[ERNDL-1318Chord：进化和接受
  有序成员和查询成员的编辑](https://linear.app/earendil/issue/ERNDL-1318);有序成员自
  ERNDL-1317，D232 6b）：与`queries`或有序成员发生变化的第一个发布的合同。 两者都携带
  今天由`evolve`保持不变；没有任何东西依赖于编辑（p4的有序源在第一个之前就会发生变化
  部署）。 对于有序成员，较旧的使用者列表将按照其顺序读取映射到其版本的行。 与
  他们，一个门面的重新暴露成员（ERNDL-1290）只解析其当前合同列出的名称：一个更老的
  消费者的名字必须在那里检查（`Attempt.queryMember`），其成员检查比较来源的
  消费者版本的模式。
-**`map`中的伙伴行类型**是`{ [column: string]: unknown }`：在第二个时从连接集键入
  用户询问。
- `self.list`的结转规范的§12（在给定位置打开，规范的"书签"，`more`朝向
  开始，一个活的`moreAfter`（从ERNDL-1317开始，在一个有序的源上确定列表：确切地说，仍然是SQL
  列表），跟随值的源，偏移），计数的探测，探测前的内存评估器，左
  加入，聚集体，`matches`。

### 稍后：实时查询（当一个案例需要时）

-**从写入的行中维护一个页面**（决定"对对象自己的表进行实时查询"；切片14）：
  有序的，有限的结果保持在内存中的行级更改，而不是再次运行读取。 第14片建成
  跳过测试（不能更改读取的提交不会运行它）;它不能排除的读取仍然运行完整。
  案例：§9的"每个打开的列表显示一个会话的触摸"，如果判断过高。

### 第11片后

-**小例子**（所有者，2026-10-30：7c例子很完整但很复杂）：一旦HTTP，workers，web和TUI
  存在，一个小，易于阅读的例子，每个显示一件事插件作者或应用程序做。

### 当v2上行时

- `mapShared`住在`src/state/derive.ts`，搬进三角洲。 (L2决定。)
- `withLinkedAbortSignal`居住在`src/host/ctx.ts`中，在`src/context`中移动到`withAbortSignal`旁边（pi
  第一）：一个调用的上下文链接到长寿命的中止信号，直到调用解决，而不是`AbortSignal.any`,
  当其源位于节点24.16.0之前（nodejs/node#62367）时，每个调用都会保留清理条目。 (切片4a。)

### 同步层（不是切片；当半径同步建立时）

- 上载、确认及`store.outbox.trim`、时代、回调、分裂(S5、S7)；以
  发件箱（决定"发件箱是可选的，内部和版本控制的"）从存档开始同步。
- 快照读取第二个SQLite连接（S4）上的大型导出，如果导出变大。

### 片外

- Playground的运行时测试在chord1.3.0的陈旧`node_modules`副本上失败;重新链接
  `npm install --ignore-scripts`当操场再次使用。 （冻结-内核移动。)
