> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/chord

Chord 用**对象**构建应用。这些对象存在于多个进程（服务器、worker、浏览器标签页）中，并能在其插件被**重载**期间持续运行。

- **对象类型**是一份契约：名称、用于选择实例的参数、所在宿主、成员（状态和方法）以及版本。契约是用 `@earendil-works/pi-schema` 的构建器编写、以 JSON Schema 描述的运行时值。
- **facet** 是插件对单个宿主的声明：它提供服务的类型以及对注册表的贡献。工厂只做声明；由 Chord 激活。
- 每个人拿到的是**引用**，而不是对象本身。引用是实时的，在其 `get` 解析完成后即完成水合；它在本地和跨链接的行为一致，并保持其对象存活。
- **文档**是对象拥有的具名 JSON 值，在事务中写入并持久化到 Chord 的存储中；**派生**根据 watchable 计算值；**作业**是由对象拥有的工作，其生命周期长于启动它的调用。
- 每次调用都有一个**主体（principal）**：链接会写入主体，应用会为它指定类型，对象按主体键分别维护。
- **重载**在运行中的应用内替换插件的代码，逐个宿主滚动发布：宿主保持运行，数据、连接和正在执行的工作在可能的情况下继续存活。

其设计以及所有规则手册见 [docs/design.md](docs/design.md)。

## 入口

| 导入 | 内容 | 运行于 |
|--------|----------|---------|
| `@earendil-works/chord` | 契约（`local`、`remote`、`method`、schema 构建器）、错误（`ChordError`、`isChordError`）、宿主与 facet（`createHost`、`defineFacet`）、文档（`defineDocument`）、派生与原生实现（`constant`、`mapShared`）、例程与作业（`defineJob`）、链接（`memoryLinkPair`、`ipcLink`、`webSocketLink`）、注册表（`defineRegistry`）、存储（`openStore`、`defineTable`、查询、导出与导入），以及客户端界面的共享部分（`Themes`、`ThemeChoice`、`WebScripts`、`TuiScripts`、消息与语言：`defineMessages`、`Translations`、`LocaleChoice`、`formatTime`、`formatNumber`）。 | Node 与浏览器 |
| `@earendil-works/chord/http` | HTTP：根据插件向 `Http` 注册表贡献的路由、包装器和套接字构建的 Web 标准 `fetch` 处理器（`createHttp`）、认证器（`Authenticators`）、以描述形式表示的响应、默认开启的安全基线、Chord 的 Node 监听器和 `nodeRequest`，以及链接端点。 | Node |
| `@earendil-works/chord/files` | 文件监视器（与应用工具包 app kit 的文件存储不同，后者是 `/app` 的 `Files`）：`FileWatcher` 通过只表示“再看一次”的 `fs.watch` 事件保持文件树和目录最新，并按内容比较所需文件；其读取限制器 `ContentReads`（监视器的 `reads`）限制其调用以及应用自身读取所使用的文件描述符数量。应用在 plugins 组件的监视器之外创建自己的监视器。 | Node |
| `@earendil-works/chord/workers` | Worker：`createWorkers` 为某种宿主类型的每个地址运行一个 fork 出的 worker，按需启动并在空闲时停止；`workerMain` 是 worker 入口；`processLock`。 | Node |
| `@earendil-works/chord/compression` | `nodeCompression`：`createHost({ compression })` 接受的同步压缩器（基于 `node:zlib` 的原始 deflate），因此宿主发出的超过 16 KiB 的 JSON 部分会被压缩。 | Node |
| `@earendil-works/chord/workers/child` | 仅 worker 侧：`workerMain` 和 `processLock`，不包含 esbuild（worker 入口导入此模块）。 | Node |
| `@earendil-works/chord/plugins` | 插件：发现、使用 esbuild 构建（`buildFacet`）、求值、监视器、滚动发布、`createPlugins`、`installPlugin`、`fetchPlugin`、`testPlugin`、`pluginFile`；`esbuildBuild`，对 esbuild 的 `build` 做计量的封装（Chord 在 esbuild 服务空闲后将其停止：同一进程中应用自己的 esbuild 构建也会经过它）。 | Node |
| `@earendil-works/chord/plugins/runtime` | `createPluginRuntime`：不依赖 esbuild 加载已构建的插件（worker 侧）。 | Node |
| `@earendil-works/chord/app` | 应用工具包（app kit）：`startServer`、`startWorker`、启动数据对象、会话与所有者登录、设备配对、文件、按地址导出和导入、可选插件（用户、邀请、临时登录）。 | Node |
| `@earendil-works/chord/surfaces` | 客户端界面的服务器侧：`webSurface`（基础 bundle、插件脚本、页面）和 `tuiSurface`（终端界面）。 | Node |
| `@earendil-works/chord/web` | Web 界面的浏览器侧：应用 Web 入口中的 `startPage`、`followThemes`、`followLanguage`。 | 浏览器 |
| `@earendil-works/chord/react` | 可选的 React 绑定：`HostProvider`、`useHold`、`useWatch`、`useRefState`、`useLive`、`useRegistry`、`usePageState`、`useMessages`、`watchStore`。 | 浏览器 |
| `@earendil-works/chord/tui` | 终端界面的沙箱侧：应用终端入口中的 `startTerminalRuntime`、`BridgeTerminal`、`TerminalTheme`、`TuiScope`。 | Node（沙箱中） |
| `@earendil-works/chord/tui/launcher` | 终端启动器，终端客户端的受信任侧：`startTerminal`、`requireSandboxNode`。 | Node |
| `@earendil-works/chord/context` | 显式取消、遥测和调用值：`BACKGROUND_CONTEXT`、`withCancel`、`withAbortSignal`、`withoutAbortSignal`、`withTelemetry`、`traceIn`、`withContextValue`、`awaitWithContext`。 | Node 与浏览器 |
| `@earendil-works/chord/delta` | 事务性 JSON 跟踪器、结构差异、不可变应用，以及操作批次的线协议编解码器。 | Node 与浏览器 |
| `@earendil-works/chord/json` | `JsonValue`、`JsonRepresentation`、`copyJson`、`isJsonValue`。 | Node 与浏览器 |
| `@earendil-works/chord/watch` | 监视类型 `Watchable`、`WatchHandle`、`NativeWatchable`、`NativeWatchHandle`、`WatchCall`、`NativeWatchCall` 和 `WatchEnd`，及其实现 `Watch` 和 `NativeWatch`。 | Node 与浏览器 |
| `@earendil-works/chord/output` | 有界输出流与限速进度：`OutputBuffer`（流的头部或尾部窗口、`OutputLimits`、`OutputSkip`）、`boundOutput`、`sanitizeOutput`、`utf8ByteLength`，以及 `Progress`（对变化值的自适应提交）。 | Node 与浏览器 |
| `@earendil-works/chord/telemetry-sqlite` | `createSqliteTelemetry(db, { retentionMs?, maxQueuedSpans? })`：缓冲记录以及与后端无关的 `TelemetryStore` 查询。 | 任意 SQLite 适配器 |
| `@earendil-works/chord/sqlite` | 可移植的 `SqliteDatabase`、`SqliteExecutor` 和 `SqliteValue`、原子的 `applySqliteMigrations(database, migrations, { table })`、`validateSqliteSchemaPrefix` 以及 `BOUND_LIMIT`（`LIMIT +?`：将 LIMIT 作为参数绑定，SQLite 只编译一次，而裸 `LIMIT ?` 每次运行都会编译）。元数据表必须是合法且非保留的 SQLite 标识符；迁移版本从 1 开始且连续。 | 任意 SQLite 适配器 |
| `@earendil-works/chord/sqlite/node` | `NodeSqliteDatabase`、`openNodeSqliteDatabase` 和 `NodeSqliteDatabaseOptions`。 | Node |
| `@earendil-works/chord/sqlite/cloudflare` | `DurableObjectSqliteDatabase` 以及结构化的 `DurableObjectSqliteStorage` 绑定类型。 | Cloudflare Durable Objects |
| `@earendil-works/chord/sync` | 同步（实验性）：将存储 outbox 中的提交上传到远程中一次性创建的槽位（`uploadSession`），在另一副本上应用（`pullSession`），并折叠进快照（`foldSession`）；`FlushScheduler`；远程与同步状态接口，以及基于 `SyncFileSystem` 的目录实现，用于开发和测试。 | Node 与浏览器 |

`esbuild`（用于 `/plugins`、`/surfaces` 和 `/workers`）、`ws`（用于 `/http` 和 `/tui/launcher`）和 `react`（用于 `/react`）是可选 peer 依赖，仅在这些入口导入；`/app` 使用除 `react` 之外的全部依赖。

## 快速开始

```ts
import { createHost, defineFacet, local, method, obj, str, constant } from "@earendil-works/chord";
import { BACKGROUND_CONTEXT } from "@earendil-works/chord/context";

const context = BACKGROUND_CONTEXT; // 每次调用都需要一个 context，用于取消

// 契约：params 选择实例（每种语言一个对象），成员是状态和方法。
const Greeter = local("example.greeter", {
	version: 1,
	params: { language: str() },
	members: { language: str(), greet: method(obj({ name: str() }), str()) },
});

// facet 通过工厂为类型提供服务；工厂只做声明并返回实现。
const facet = defineFacet((host) => {
	host.serve(Greeter, ({ language }) => ({
		language: constant(language),
		greet: async ({ name }) => (language === "de" ? `Hallo ${name}` : `Hello ${name}`),
	}));
});

const host = createHost({ onError: (error) => console.error(error) });
await host.load([{ name: "@example/greeter", facet }], context);

const german = await host.get(Greeter, { language: "de" }, context); // 实时对象：状态已有值，方法可调用
console.log(german.language.value, await german.greet({ name: "Mario" }, context)); // de Hallo Mario
german.release(); // 最后一个引用释放后，对象结束
await host.close(context);
```

## 文档

- [设计](docs/design.md)：目标设计，是所有规则的唯一现行说明；[决策](docs/decisions.md)：决策日志；[切片](docs/slices.md)：构建计划及其遗留项。
- [插件与宿主](docs/guide-plugins-hosts/book.md)：用插件、HTTP 和 worker 构建笔记应用的教程；[插件编写](docs/plugin-authoring.md)：面向编写插件的智能体的指南。
- [示例](test/examples/)：可运行的参考，每篇一个主题。在 `packages/chord` 下运行：`node --conditions=source --experimental-strip-types test/examples/01-objects.ts`。
- 各层的 README 位于 `src/*/README.md` 和 `src/node/*/README.md`；[JSON 增量指南](src/delta/README.md)：`@earendil-works/chord/delta` 的所有权、生命周期、操作和副本契约。

## 显式 Context 遥测

`Context` 始终携带 `telemetry: TelemetrySpan`，与 `abortSignal` 并列。`BACKGROUND_CONTEXT` 和 `TODO_CONTEXT` 使用共享的空操作 span `NOOP_TELEMETRY_CONTEXT`。适配器（`TelemetryContext`）属于宿主，负责启动根 span；适配器绝不会放入 `Context`。

```ts
import { BACKGROUND_CONTEXT, traceIn, withTelemetry } from '@earendil-works/chord/context';
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();
await telemetry.startSpan({ name: 'app.request' }, async (span) => {
  const context = withTelemetry(span, BACKGROUND_CONTEXT);
  await traceIn(
    { name: 'app.load' },
    async (child) => {
      child.telemetry.addEvent('cache.miss');
      return traceIn({ name: 'app.read' }, (nested) => readAccount(nested), child);
    },
    context,
  );
});
```

`withTelemetry(span, context)` 派生新的上下文；它绝不改变父上下文、取消状态或类型化值。`traceIn(options, fn, context)` 创建一个由回调管理的子 span，`fn` 接收其派生上下文。每个上下文都已经支持 `telemetry.addEvent()` 和 `telemetry.addLink()`。值、取消状态、回调结果和拒绝值身份都会保留。并发调用保持各自独立的父级；不存在环境中的当前 span。`value()`、`ContextKey` 和 `withContextValue()` 仍受支持。

这些辅助函数作用于独立的 `Context` API。它们尚未对 Chord 宿主、方法或网络帧进行插桩。

## SQLite 遥测

```ts
import { createSqliteTelemetry } from '@earendil-works/chord/telemetry-sqlite';
import { openNodeSqliteDatabase } from '@earendil-works/chord/sqlite/node';
import { renderTrace } from '@earendil-works/pi-telemetry/render';

const db = await openNodeSqliteDatabase('telemetry.db');
const telemetry = await createSqliteTelemetry(db);
try {
  await telemetry.startSpan({ name: 'app.request' }, async (span) => {
    span.addEvent('request.accepted');
    await span.startSpan({ name: 'app.read' }, () => readAccount());
  });
  await telemetry.flush();
  const { traces } = await telemetry.findTraces({ name: 'app.request', limit: 10 });
  for (const trace of traces) console.log(renderTrace(trace.spans));
} finally {
  try { await telemetry.close(); } finally { await db.close(); }
}
```

该适配器可移植于 `SqliteDatabase`，且不持有连接。记录过程不执行 SQL。一个一秒定时器会在单个事务中刷新已完成的 span 和已完成的十秒指标区间，包括保留期清理。指标按名称/类型/单位/属性序列保留计数、总和、最小值和最大值，而不保留原始样本、桶或示例。`close()` 停止记录并排空部分指标区间，不等待业务回调，也不关闭数据库。迟到的 span 完成会被忽略。

保留期默认为七天。`maxQueuedSpans` 默认为 10,000，统计等待提交的已完成 span，包括进行中的批次。同一限制也独立限制待处理的指标区间/序列对。溢出时递增 `droppedSpans` 或 `droppedMeasurements`；这些限制约束的是数量，而不是字节数或活动 span 数。写入失败会永久停止记录：`flush()` 和 `close()` 以原始错误拒绝，且不重试。

该适配器实现 `TelemetryStore`：`findTraces()`、`getTrace()` 和 `findMetrics()` 读取已提交的行，即使适配器关闭而数据库仍保持打开也可读取。过滤器、分页和跨进程 trace 组装见[存储的遥测](../telemetry/README.md#stored-telemetry)。schema 表为 `telemetry_spans`、`telemetry_metrics` 和 `telemetry_schema`。

## 跟踪 JSON 增量

从 `@earendil-works/chord/delta` 导入独立的事务性跟踪器：

```ts
import { applyImmutable, track } from "@earendil-works/chord/delta";

const tracker = track({ output: "", count: 0 });
const change = tracker.beginChange();
change.state.output += "done\n";
change.state.count += 1;
const prepared = change.prepare();

tracker.adopt(prepared);
const replica = applyImmutable(prepared.base, prepared.ops);
```

`tracker.value` 始终是最新采纳的不可变修订版。准备阶段不会改变权威状态；采纳阶段会校验 prepared 并切换根指针。被赋值的容器按值复制，未变化的子树可在修订版之间共享。

跟踪器使用受信任的不可变所有权，而不是防御性复制或冻结。`track(initial)`、`prepareReplace(value)`、`replicatedState(initial)` 和 `replace(context, value)` 会接管无别名严格 JSON 根的所有权，而不遍历它们。调用方不得修改已转移或已发布的数据。通过草稿放入的值已经复制过，因此该遍历也会在草稿发生变化前拒绝非严格 JSON。已发布的值不会被冻结。进程内消费者可与提供方共享其容器；修改已消费的值违反契约，并可能破坏权威状态。在任何可变的信任边界处进行克隆或序列化。

### 监视

`WatchHandle<T>` 是统一的监视接口，由监视源实现，例如 Durable 的文档、对话视图和任务图。`watch.value` 在获取时即为该值，直到 `start(listener)` 安装唯一的异步监听器；之后的每次变化都以 `(call, context)` 到达，每次一个调用，`call: WatchCall<T>` 按 `kind` 标记（纯数据；context 是第二个参数）：

- `{ kind: "value", value, ops, retired }`：新值，`watch.value` 前进到该值；
- `{ kind: "failed", error }`：源当前无法计算其值。监视保持打开，`watch.value` 保留上一个值；下一个值以 `[["r", value]]` 到达。

```ts
watch.start(async (call) => {
	if (call.kind === "failed") return showError(call.error);
	render(call.value);
});
```

在监听器运行期间（或 `start` 之前）发生的变更会合并为一次调用：最新值、通过 Delta 的 `PendingOps` 折叠的所有操作，以及最新一次变更的上下文。折叠后待处理操作超过 10,000 个时，此次调用改为一次根替换 `[["r", newest]]`。失败会丢弃待处理值，并等待为一次 `failed` 调用（最新的失败）；其后的值会替换它，成为一次 `[["r", value]]` 调用。

`retired` 表示监视所跟随的文档自上一个值调用以来已被退役。这不会结束监视：调用携带该地址在退役后显示的内容（由源决定；Durable 文档保留监视器收到的最后一个值，且不带 ops），此后在该地址创建的文档会以 `[["r", value]]` 到达，并与待处理内容折叠，因此一次调用可以同时报告退役并携带新值。

监视一旦结束即为永久结束。`stop()` 是幂等的，会丢弃待处理帧，并且既不中止也不等待正在运行的调用；它和 `closed` 给出按 `kind` 标记的 `WatchEnd`：

- `stopped`：调用了 `stop()`；
- `aborted`：获取监视时使用的上下文被中止；
- `ended`：源已关闭（其所有者已结束或关闭）；
- 带 `error` 的 `listener_error`：监听器抛出异常或被拒绝；
- 带 `error` 的 `failed`：源永久失败。

已结束的监视会丢弃对源的所有引用，因此即使某个已停止的监视仍被引用，也只会保持其最后一个值存活。

源通过 `Watch<T>` 实现句柄，通过以下方法提供数据：`advance(call, context)`（`WatchCall`：带 `retired` 的值表示退役，或失败）、`fail(error, context)`（源可能恢复的失败）、`end(end)`（立即结束，类型为 `WatchEnd`，丢弃待处理内容）、`endAfterDelivery()`（不再接收帧，投递待处理内容，然后在最后一次调用返回后以 `ended` 结束；源的 `end()` 仍会先结束它）以及 `observeAbort(signal)`。`NativeWatch<T>` 实现 `NativeWatchHandle<T>`，为进程内值提供相同的生命周期：监听器收到 `NativeWatchCall<T>`（不带 ops 的 `{ kind: "value", value }`，或 `{ kind: "failed", error }`），每个值按顺序调用一次；待处理值超过 100 个时，它们会合并为一个，即可选 `replace()` 的值或最新值。失败会丢弃待处理值；其后的值按顺序投递。