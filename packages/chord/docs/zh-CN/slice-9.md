# 切片9：遥测（规格）

状态：**构建草案**（所有者，2026-11-03："构建i18n，然后切片9（我们说我们想要跨主机跨度）";
2026-11-04："继续"）。 遥测决定于2026-10-18（`decisions.md`中"##Telemetry"下的决定，从
"上下文"到"遥测存储"），并在design.md §29和§30（成本保护）。 Chord v2到目前为止仅记录
度量（成本计数器，如`chord.data.validations`、`chord.link.encodes`）并存储持久作业运行的开始
载体(切片6b)。 此切片添加了§29的跨度，事件和度量，跨链路的载波以及Chord的遥测
模式，所以一个跟踪跟随一个从页面通过服务器的中继到worker的方法Durable的阶段的调用
和pi-ai的模型请求。

在编写代码之前阅读全文：this spec;`decisions.md`(the telemetry decisions of2026-10-18,R5in"R4and R5,
protocol header schema"，以及以后接触遥测、链接、中继、工作者或作业的每个条目）；`design.md`
（全部；§22线，§29遥测，特别是§30成本模型）；`slices.md`（§8的特征图行
`ctx.trace`,§12集装箱宽度基准,§22跟踪载波,§29;结转"切片9");pi-遥测
（`packages/telemetry/src`：`TelemetrySpan`，`TelemetryContext`，传播，链接，度量，类型模式，内存中
适配器，`render.ts`，一致性测试）；Chord的`src/telemetry-sqlite/`；Durable的`harness/telemetry.ts`和如何
Durable开始它的跨度（类型化模式的模型）；pi-ai的`pi.ai.request`包装器；Chord的`src/context`,
`src/host`(ctx,对象,尝试,根,主机,例程,作业),`src/link`,`src/remote`,`src/node/http`,
`src/node/workers`。 根`AGENTS.md`"Chord v2代码样式"（绑定）。

## 1. Chord的遥测模式

`CHORD_TELEMETRY_SCHEMA`（`src/telemetry.ts`，从根目录导出），用pi-遥测输入
`defineTelemetrySchema`类似`DURABLE_TELEMETRY_SCHEMA`：Chord发出的每个跨度、事件和度量名称都与它的
属性。 现有的成本计数器（`chord.data.*`，`chord.link.*`，`chord.store.*`，`chord.query.runs`,
`chord.cycle.visits`)中声明并通过其记录。 Id（对象标识，保持，呼叫，地址键）是
仅跨度属性，从不度量属性。

## 2. 跨度

所有跨度都很短，并且在一个过程中（决定"Durable和AI跨度"）。 姓名及其父母:

| 跨度 | 哪里 | 家长/家长 | 属性（除了id） |
| --- | --- | --- | --- |
| `chord.call` | 远程成员的消费者调用(`ref.method(args, ctx)`) | 呼叫者的`ctx.telemetry` | 类型，成员，地址类型 |
| `chord.method` | 运行方法的提供程序 | 呼叫的运营商（远程）或呼叫者的跨度（本地） | 类型，成员，主要种类，结果 |
| `chord.relay` | 转发保持或呼叫的中继 | 到达的承运人 | 类型，成员或`hold`，上行地址类型 |
| `chord.hold` | 消费者的持有直到绑定（第一个`bound`或失败） | 持证人的跨度 | 类型，结果 |
| `chord.activate` | 对象的一次激活尝试（工厂，本地打开，活动或失败） | 根，链接到它的第一个触发器 | 类型，尝试，结果（现场，失败，停放） |
| `chord.open` / `chord.close` | 一个本地人的开/关 | 尝试的跨度/根 | 类型，本机索引 |
| `chord.load`, `chord.reload` | 主机的加载/重新加载 | 呼叫者的跨度 | 插件，命运计数 |
| `chord.resolve` | 解析地址的路由（包括worker start） | 根，链接到它的第一个触发器 | 善良，结果 |
| `chord.revoke` | 撤销 | 呼叫者的跨度 | 计数 |
| `chord.routine` | 一次例程运行（`self.on`，`onLive`处理程序） | root，链接到已知时触发它的提交 | 类型，常规 |
| `chord.job` | 一个作业运行阶段（意图、运行、完成） | 存储的载体（持久化）或启动器的跨度 | 工作、阶段、结果 |

-**共享工作**（一个激活几个getter，一个worker启动几个持有）是它自己的根跨度链接
  到它的第一个触发器;每个等待跨度链接到它（决定"跨链接"/"共享工作"）。
-**Failed span**携带具有固定类别的`status: "error"`(`activation_failed`,`call_failed`,...)及
  错误消息截断为500个字符;取消不是错误（决定"遥测中的错误"）。
-**`ctx.trace(name, attributes, fn)`**（round-3cut C11，在这里决定保留：设计§29已经说明它）：一个孩子
  在处理程序的`ctx.telemetry`中，`fn`得到一个子`ctx`（主体和`get`保留），因此内部的调用是父级的。

## 3. 跨主机

-**导线上的载波：**`call`和`hold`获得可选的`trace`字段（R5：a `TelemetryCarrier`，bounded：最多
  8个键，键和值最多256个字符;超过边界的消息失败`MESSAGE`架构为任何格式错误
  头）。 使用者在其适配器具有传播时注入`ctx.telemetry`的载体;提供者提取它
  （格式错误或不存在：适配器的根，从不抛出）并在其下启动`chord.method`。 二进制编解码器得到一个
  字段的标志位；所述文本为可选元素。 `PROTOCOL_VERSION`保持1（外部没有部署
  我们自己的应用程序;颠簸的结转规则适用于p3船舶）。
-**Relays**从包络中读取载波，在其下启动`chord.relay`，转发relay span的载波
  上游（信封重写已经复制头一次）。
-**Worker**(`chord/workers`):一个worker开始是一个`chord.resolve`根跨度;一个持有的worker的方法是
  转发载波下的`chord.method`，所以一个trace读取tab→server relay→worker方法。
-**HTTP**(`chord/http`):一个请求是一个`chord.http` span(method,route pattern,status;the path never,it may
  携带id或秘密），其处理程序的`ctx`在其下；传入的W3C `traceparent`头只从一个
  贡献中继`verify`s（从不从浏览器）。
-**Durable和pi-ai**已经接受一个span（`HarnessOptions.telemetry`，pi-ai的`telemetry`选项）：一个工人的
  Harness获取其主机的适配器，提交输入的方法传递其`ctx.telemetry`，因此`pi.durable.submit`
  是`chord.method`的子项（Durable在每次输入提交时启动自己的跟踪，并根据决定链接到触发器）。

## 4. 事件和指标

-**封闭跨度上的事件**：用于方法或例程内提交的`chord.commit`（文档、操作、持续时间）,
  `chord.retry`（退避），`chord.park`（原因），`chord.reload.fate`（每个对象命运一个：交换，重新启动，停放）。
-**Metrics**（低基数，从不id）：`chord.link.state_messages`，`chord.link.bytes`（编码的WebSocket帧,
  （代码已经有），`chord.commit.duration`，`chord.calls.in_flight`（上/下），`chord.holds.active`,
  `chord.links.open`，`chord.park.duration`，`chord.backpressure.wait`。 没有什么是序列化或步行测量。

## 5. Storage与阅读

`chord/telemetry-sqlite`存在（决定"遥测存储"）;根据§29检查它并修复间隙（链接内联，度量
每10s系列，保留，有界队列）。 应用程序套件：`startServer`和`startWorker`采用可选的`telemetry`
适配器（默认NOOP）并将其传递给它们的主机，HTTP和worker;一个worker的适配器来自它的`startWorker`
选项（该工具包不跨进程本身运送跨度：每个进程导出到它给出的存储；一个共享的
SQLite文件每个数据目录是应用程序的选择，用一个简短的例子记录）。

## 6. 成本

使用NOOP适配器，每个跨站点都要花费一个调用和一个空对象；没有载体被注入（没有传播）,
当适配器无法记录时，不构建属性对象（检查pi-telemetry的API以获取最便宜的形式;没有
`isRecording`存在：决定）。 成本保护：切片的测试通过内存适配器断言，通过一个
继电器产生的跨度完全是§2，没有额外的编码；一个基准（`test/bench/telemetry.ts`，手工）测量
通过NOOP适配器与没有span代码（目标：噪声内）和内存中的链接的调用
适配器;结果在`docs/benchmarks.md`。 §12容器宽度基准（R24）被转移到这个切片的
基准文件，如果还没有完成（检查`benchmarks.md`）。

## 7. 测试和示例

- 每个源文件一个测试文件，每个机制一个`describe`;内存适配器和`renderTrace`用于断言。
- 跨主机测试：客户端通过中继将方法调用到worker（内存链接或worker组件），
  方法提交并调用本地对象；存储呈现的跟踪显示客户端`chord.call`→服务器`chord.relay`→
  worker `chord.method`→`chord.commit`事件，一个跟踪id；来自客户端的格式错误的载体给出了一个新的根。
- 作业：在新尝试中恢复的持续运行停留在其存储的载体（切片6b的字段，现在使用）下。
- 示例`62-telemetry`：带有SQLite遥测存储，页面或客户端的套件应用程序（服务器和辅助类）
  调用提交到假DurableHarness或执行无模型工作的worker方法;它打印
  在三个主机和一个度量查询之间呈现跟踪。
- 文件：design.md §29标有任何精致的东西;指南得到一个简短的章节"看到一个请求
  hosts"；UNRELEASED下的CHANGELOG；删除结转部分"Slice9"。
