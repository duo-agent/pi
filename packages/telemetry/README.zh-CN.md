> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-telemetry

面向 pi 包、厂商中立的遥测契约和类型化 schema 工具。

该包提供：

- 显式、基于回调的 `TelemetryContext` / `TelemetrySpan` 契约；
- 共享的 `NOOP_TELEMETRY_CONTEXT`；
- 不透明的跨进程传播与 span 链接；
- 计数器、增减计数器、直方图以及类型化指标 schema；
- 参考实现 `InMemoryTelemetryContext`；
- 可序列化的 schema 定义，并推断 TypeScript 类型；
- 不包含导出器、全局当前 span 状态，也不依赖任何遥测后端。

应用可以使用内存中的参考实现，也可以为 OpenTelemetry、Sentry、日志或其他后端提供适配器。Pi 包显式传递遥测上下文，并分别定义各自的领域 schema。

## 目录

- [安装](#installation)
- [遥测概念](#telemetry-concepts)
- [核心 Context API](#core-context-api)
- [适配器契约](#adapter-contract)
- [传播与 span 链接](#propagation-and-span-links)
- [指标](#metrics)
- [空操作上下文](#no-op-context)
- [内存参考适配器](#in-memory-reference-adapter)
- [存储的遥测](#stored-telemetry)
- [适配器一致性](#adapter-conformance)
- [类型化 schema](#typed-schemas)
  - [开始与完成属性](#start-and-completion-attributes)
- [Schema 元数据](#schema-metadata)
- [Pi 包集成](#pi-package-integration)
- [安全与可移植性](#security-and-portability)
- [API 参考](#api-reference)
- [开发](#development)
- [许可证](#license)

## 安装 <a id="installation"></a>

```bash
npm install @earendil-works/pi-telemetry
```

## 遥测概念 <a id="telemetry-concepts"></a>

遥测描述程序在运行期间做了什么。该包使用 span、属性、事件、状态和显式上下文来建模这些工作：

| 概念 | 通俗解释 |
|---|---|
| **Span** | 对一个操作（例如加载账户或发起 AI 请求）的带时长记录。它在工作开始前开始，在工作完成时结束。 |
| **父 span 与子 span** | 操作可以包含更小的操作。一个请求 span 可能包含缓存查找和数据库查询。它们共同形成一棵展示时间花在哪里的树。 |
| **属性（Attribute）** | 附加到 span 的具名事实，例如 `provider: "openai"`、`cache.hit: true` 或 `item_count: 12`。属性描述操作及其结果。 |
| **事件（Event）** | span 期间某个时间点发生的具名事件，例如 `retry.scheduled` 或 `cache.lookup`。事件没有时长，可以携带自己的属性。 |
| **状态（Status）** | 操作的结果：`ok` 或 `error`。错误状态可以包含错误名称和消息。 |
| **上下文（Context）** | 标识新工作应归属 span 树中哪个位置的句柄。从上下文启动 span 会使其成为该上下文的子 span。 |

例如，加载账户可能产生如下遥测数据：

```text
example.account.load                         span
├─ attributes: account.id=123, found=true   关于该 span 的事实
├─ event: example.cache.lookup              span 期间发生的事件
│  └─ attribute: cache.hit=false            关于该事件的事实
└─ status: ok                               最终结果
```

span 是诊断数据，而不是业务状态。适配器会将这些通用概念转换为 OpenTelemetry、Sentry、日志或其他后端所使用的对应概念。

## 核心 Context API <a id="core-context-api"></a>

`TelemetryContext` 围绕回调启动一个 span。回调接收一个 `TelemetrySpan`，同时它也是子 span 的显式父上下文。上下文可选地暴露其适配器的 `metrics?: TelemetryMetrics` 和 `propagation?: TelemetryPropagation` 能力；子 span 和提取出的父级携带相同的能力。`TelemetryContext` 适配器负责启动根 span；宿主保留此适配器。调用上下文和 pi-ai 请求选项携带的是 `TelemetrySpan`，绝不会是适配器。只实现 `startSpan()` 的追踪适配器仍然有效。

```typescript
import {
  NOOP_TELEMETRY_CONTEXT,
  type TelemetryContext,
} from '@earendil-works/pi-telemetry';

async function loadAccount(
  accountId: string,
  telemetryContext: TelemetryContext = NOOP_TELEMETRY_CONTEXT,
) {
  return telemetryContext.startSpan(
    {
      name: 'example.account.load',
      attributes: { 'example.account.id': accountId },
    },
    async (span) => {
      const account = await readAccount(accountId);
      span.setAttributes({ 'example.account.found': account !== undefined });
      return account;
    },
  );
}
```

将回调中的 span 传递给更底层的工作，以创建显式嵌套：

```typescript
return telemetryContext.startSpan({ name: 'example.parent' }, async (parentSpan) => {
  return parentSpan.startSpan({ name: 'example.child' }, async (childSpan) => {
    childSpan.addEvent('example.cache.lookup', { 'example.cache.hit': true });
    return performWork();
  });
});
```

没有公开的 `end()` 方法。`startSpan()` 负责落定，并保持 span 打开，直到回调的值或 promise 落定。对于通过正常返回值表示的预期失败，请显式设置状态：

```typescript
return telemetryContext.startSpan({ name: 'example.save' }, async (span) => {
  const result = await save();
  if (!result.ok) {
    span.setStatus({
      status: 'error',
      error: { name: 'SaveError', message: result.reason },
    });
  }
  return result;
});
```

## 适配器契约 <a id="adapter-contract"></a>

适配器实现 `TelemetryContext`，并将通用 API 桥接到其后端。类型化输入被视为可信；格式错误的输入行为未定义。适配器不需要验证输入，也不需要抑制适配器/后端失败。

回调和记录契约如下：

- 创建子 span，并同步调用回调，且只调用一次；
- 在其上下文、子 span 和提取出的父级（包括无操作回退 span）上暴露可选的指标与传播能力；
- 保留回调的返回值和拒绝值，在同步抛出异常后返回以相同拒绝值拒绝的 promise；
- 保持原生 span 打开，直到返回的 promise 落定；
- 除非显式设置了状态，否则将正常完成视为 `ok`，将抛出异常/拒绝视为错误；
- 使重复的 `setStatus()` 调用遵循后写覆盖先写；
- 合并 `setAttributes()` 调用，后写入的已定义值替换先前的值，`undefined` 被忽略；
- 使记录方法同步执行；
- 忽略落定后发出的调用。

适配器可在内部激活后端原生的环境上下文以用于自动插桩，但 pi 代码始终通过 `TelemetryContext` 参数传播父级。导出器缓冲、刷新、采样、后端 ID 以及后端特有的上下文对象属于适配器。使用[适配器一致性测试套件](#adapter-conformance)检查这些可观察语义。

## 传播与 span 链接 <a id="propagation-and-span-links"></a>

适配器也可以实现 `TelemetryPropagation`。通过 `context.propagation` 暴露它，使代码可以使用已有上下文进行注入或提取。根、span 和提取出的父级共享适配器的能力对象：

```typescript
interface TelemetryPropagation {
  inject(context: TelemetryContext): TelemetryCarrier | undefined;
  extract(carrier: TelemetryCarrier | undefined): TelemetryContext;
}
type TelemetryCarrier = Record<string, string>;
```

carrier 是不透明的 JSON 安全字符串映射。适配器拥有其格式；W3C 的 `traceparent` 和 `tracestate` 符合该格式，但不强制使用它们。传输代码只发送 carrier，绝不发送上下文或 span：

```typescript
const caller = new InMemoryTelemetryContext();
const provider = new InMemoryTelemetryContext();
await caller.startSpan({ name: 'rpc.client' }, async (span) => {
  const wire = JSON.stringify(caller.inject(span));
  await provider.extract(JSON.parse(wire)).startSpan(
    { name: 'rpc.server' },
    (serverSpan) => handleRequest(serverSpan),
  );
});
```

注入返回分离的 carrier，或对根、空操作上下文和不支持的上下文返回 `undefined`。提取返回由接收方拥有的父级。缺失或未知的 carrier 回退到适配器的根。提取只检查所需的 carrier 键是否包含字符串；标识符是不透明的，不需要格式验证。这两个方法都是同步的。追踪元数据仅用于诊断，绝不用于授权。传输边界负责 carrier 的大小限制。

链接关联工作但不改变其父级。目标在创建时已知时使用 `SpanOptions.links`，或在 span 启动后使用 `span.addLink()`：

```typescript
await telemetry.startSpan(
  { name: 'activation', links: [{ context: firstGetter, attributes: { reason: 'trigger' } }] },
  async (activation) => {
    laterGetter.addLink({ context: activation });
    await activate();
  },
);
```

链接目标是 `TelemetryContext` 句柄，包括 span 和提取出的远程父级。对于远程链接，先调用 `adapter.extract(carrier)`。已落定的目标仍可链接和注入；已落定的源忽略 `addLink()`。链接按顺序追加，复制属性，并忽略根、空操作或不支持的上下文。类型化 span 启动器的回调也支持 `addLink()`；初始链接使用底层 `startSpan()` API。

`NOOP_TELEMETRY_PROPAGATION` 忽略其参数：注入返回 `undefined`，提取返回 `NOOP_TELEMETRY_CONTEXT`。

## 指标 <a id="metrics"></a>

适配器可以在实现 `TelemetryContext` 和 `TelemetryPropagation` 的同时实现 `TelemetryMetrics`。应用只配置一个适配器，而不是为每种能力分别配置后端。通过 `context.metrics` 暴露共享能力；子 span 会保留它，因此嵌套的模型调用无需单独的配置选项即可记录指标。内存适配器也直接实现这些工厂方法：

```typescript
const bytes = telemetry.counter('network.bytes', {
  description: 'Encoded WebSocket bytes', unit: 'By',
});
bytes.add(encodedSize, { direction: 'out' });

const active = telemetry.upDownCounter('calls.active');
active.add(1);
active.add(-1);

const duration = telemetry.histogram('call.duration', {
  unit: 'ms', boundaries: [1, 10, 100, 1000],
});
duration.record(elapsedMs, { method: 'read' }, currentSpan);
```

工厂方法接受仪器名称和可选的 `InstrumentOptions`（`description`、`unit`）。直方图还接受 `HistogramOptions.boundaries`：调用方提供有限且严格递增的桶提示值。聚合由后端负责，后端可以转换这些提示值。调用方负责有限测量值和非负的计数器增量；增减计数器和直方图可以使用带符号的值。直方图的 `record(value, attributes?, context?)` 可以选择将一次测量与某个 span 关联，这称为 exemplar（示例）。计数器的 `add(value, attributes?)` 没有上下文参数。

工厂方法和记录方法都是同步的，并信任类型化输入。适配器不需要验证测量值、元数据、属性或边界；格式错误的输入行为未定义。`NOOP_TELEMETRY_METRICS` 返回共享的冻结仪器，丢弃所有测量。只记录业务代码已经可用的值；不要为了遥测而序列化或测量额外数据。

只使用低基数属性：有界值，例如 direction 或 method，而不是请求 ID、用户 ID、提示词或任意路径。底层属性容器保持开放；插桩代码负责执行该策略，而不是依赖特定后端的启发式规则。

### 类型化指标 schema

`TelemetrySchemaDefinition.metrics` 可选地声明仪器名称、类型、元数据以及必需/可选属性。`createTypedMetrics()` 组合一个或多个 schema，并在编译期拒绝重复的指标名称、错误的仪器类型、未知属性和缺失的必需属性：

```typescript
const schema = defineTelemetrySchema({
  version: 1,
  spans: {},
  metrics: {
    'network.bytes': {
      kind: 'counter', description: 'Encoded bytes', unit: 'By',
      attributes: {
        direction: {
          type: 'string', required: true, values: ['in', 'out'],
          description: 'Direction', cardinality: 'low',
        },
      },
    },
  },
} as const);

const metrics = createTypedMetrics(telemetry, [schema]);
metrics.counter('network.bytes').add(encodedSize, { direction: 'out' });
```

指标定义使用 `kind: 'counter' | 'upDownCounter' | 'histogram'`；只有直方图可以声明 `boundaries`。指标属性使用与 span 相同的标量/数组定义，但拒绝 `cardinality: 'high'`。省略基数注解并不豁免低基数策略。与类型化 span 启动器不同，指标辅助函数在运行时读取并保留 schema 仪器元数据。它不执行运行时属性验证。

`InMemoryTelemetryContext.getMetrics()` 返回有序、分离的 `RecordedTelemetryMeasurement` 快照：`kind`、`name`、可选的 `description`/`unit`/`boundaries`、`value`、复制的 `attributes`，以及 carrier 形状的 exemplar `context` 或 `null`。这是测量日志，而不是聚合后的计数器或桶；存储没有上限。测量时间会在内部保留用于存储查询，不会在这些快照中暴露。

## 空操作上下文 <a id="no-op-context"></a>

当遥测是可选的时使用 `NOOP_TELEMETRY_CONTEXT`：

```typescript
import { NOOP_TELEMETRY_CONTEXT } from '@earendil-works/pi-telemetry';

const result = await NOOP_TELEMETRY_CONTEXT.startSpan(
  { name: 'example.operation' },
  () => runOperation(),
);
```

空操作上下文会：

- 同步调用回调；
- 保留返回值和异步拒绝值，并将同步抛出转换为以相同值拒绝的 promise；
- 使用一个共享的冻结无操作 span，嵌套 span 也是如此；
- 在其根和 span 上暴露 `NOOP_TELEMETRY_METRICS` 和 `NOOP_TELEMETRY_PROPAGATION`；
- 不检查也不保留名称、属性、事件或状态。

## 内存参考适配器 <a id="in-memory-reference-adapter"></a>

`InMemoryTelemetryContext` 是与后端无关的参考实现。它适用于测试、本地诊断，以及有意在进程内捕获数据而不使用导出器的应用：

```typescript
import { InMemoryTelemetryContext } from '@earendil-works/pi-telemetry';

const telemetry = new InMemoryTelemetryContext();

await telemetry.startSpan(
  { name: 'example.operation', attributes: { input: 'demo' } },
  async (span) => {
    span.addEvent('example.started');
    span.setAttributes({ output_count: 3 });
  },
);

console.log(telemetry.getSpans());
```

`getSpans()` 按 span 启动顺序返回分离的快照。每个 `RecordedTelemetrySpan` 包含确定性的数字 ID、本地父 ID、carrier 形状的 `context` 和 `parentContext` 快照、有序的 `links`、合并后的属性、有序事件、最终状态、落定状态以及确定性的结束序号。这些规范化快照不暴露时间戳。远程父级的 `parentId` 为 `null`，但 `parentContext` 非 null；根的二者都为 null。`RecordedTelemetryLink` 包含目标 carrier 和复制的属性。

该适配器用自己的小型 carrier 编解码器实现 `TelemetryPropagation`：唯一的记录器作用域、确定性的数字 span ID，以及继承的 trace ID。carrier 可以经受 JSON 往返，并可在没有共享注册表的情况下跨独立进程工作。其键属于实现细节，不是供其他适配器使用的公开线格式。

该适配器可以作为普通 `TelemetryContext` 安全使用，但存储没有上限且仅限当前进程。创建新实例可隔离测试或记录作用域；除非调用方的数据策略允许，否则不要捕获敏感属性。

## 存储的遥测 <a id="stored-telemetry"></a>

`TelemetryStore` 将查询与记录分离。`InMemoryTelemetryContext` 和 `@earendil-works/chord/telemetry-sqlite` 都实现了它：

- `findTraces(query?)` 返回本地存储的完整 trace，最新的 trace 在前。过滤器包括最早存储 span 的 `name`、包含端点的 `startMin`/`startMax`、`errors: true` 以及标量 `attributes`。所有请求的属性都必须匹配同一个 span，该 span 可位于 trace 中的任意位置。每页默认 20 个 trace；将返回的不透明 `cursor` 与相同的过滤器一起传入可继续读取。开始时间相同的 trace 按 trace ID 排序。
- `getTrace(traceId)` 返回一个 trace 或 `undefined`。
- `findMetrics({ name, startMin?, startMax?, attributes? })` 返回带有计数、总和、最小值和最大值的指标行。时间边界是包含端点的区间开始时间。内存适配器将每次原始测量映射到其十秒区间中的计数为一的行；SQLite 按序列和区间聚合测量。

只返回已落定的 span。trace ID 是根的全局唯一 span ID（`<recorder UUID>:<counter>`），并随父级身份传播。存储返回本地可用的 span：远程或已过期的父级可能缺失，子 span 也可能在其父级落定之前出现。分页不是跨请求的快照；延迟落定和保留期清理可能改变 trace 最早存储的 span。SQLite 读取已提交的行，不会隐式刷新。

`StoredSpan` 包含以纪元毫秒表示的 `startedMs`/`endedMs`、以 `timeMs` 表示的事件偏移量，以及同时携带目标 `traceId` 和 `spanId` 的链接。时长使用单调时钟；跨进程的墙钟可能不一致。按 trace ID 合并来自多个存储的 span；定义树结构的是父子关系，而不是时间戳包含关系。

渲染是单独的子路径，不进入根入口图：

```typescript
import { renderTrace } from '@earendil-works/pi-telemetry/render';

const page = await telemetry.findTraces({ errors: true, limit: 10 });
for (const trace of page.traces) console.log(renderTrace(trace.spans));
```

`renderTrace()` 接受存储的 span，对 ID 去重，将缺失的父级视为根，并打印属性、时长、状态、事件偏移量和跨 trace 链接。它绝不跟随链接或查询存储。

## 适配器一致性 <a id="adapter-conformance"></a>

`@earendil-works/pi-telemetry/testing` 导出以分组用例建模、与运行器无关的一致性套件。fixture 提供全新上下文，并将其后端已完成的 span 转换为规范化的 `RecordedTelemetrySpan` 快照：

```typescript
import {
  createTelemetryAdapterConformance,
  type TelemetryAdapterFixture,
} from '@earendil-works/pi-telemetry/testing';
import { describe, it } from 'vitest';

const conformance = createTelemetryAdapterConformance(async () => {
  const adapter = createMyTelemetryAdapter();
  return {
    context: adapter.context,
    getSpans: async () => adapter.normalizedSpans(),
    async [Symbol.asyncDispose]() {
      await adapter.close();
    },
  } satisfies TelemetryAdapterFixture;
});

for (const group of new Set(conformance.map((testCase) => testCase.group))) {
  describe(group, () => {
    for (const testCase of conformance.filter((candidate) => candidate.group === group)) {
      it(testCase.name, () => testCase.run());
    }
  });
}
```

该套件检查根、子 span、提取出的父级和无操作 span 上的能力身份、同步单次准入、结果与拒绝值身份、自动和显式状态、属性合并、事件顺序、落定后的无操作调用、嵌套与并发父子关系以及链接。fixture 可以提供 `propagation`，以额外检查 JSON 往返、多次适配器跳转，以及缺失或未知 carrier 时的根回退。fixture 还可以提供 `metrics` 和 `getMetrics()`，以检查有序测量、直方图 exemplar 和输入复制。它不测试格式错误的输入，也不要求抑制适配器/后端失败。`getSpans()` 可在返回前刷新异步导出器。testing 子路径使用 Node 的断言 API；根遥测包保持运行时中立。

## 类型化 schema <a id="typed-schemas"></a>

底层 span API 有意接受开放的名称和属性容器，以便适配器保持通用。领域包可以定义封闭、可序列化的 schema，并从它们推断精确的 TypeScript 类型。

```typescript
import {
  createTypedSpanStarter,
  defineTelemetrySchema,
} from '@earendil-works/pi-telemetry';

export const EXAMPLE_TELEMETRY_SCHEMA = defineTelemetrySchema({
  version: 1,
  spans: {
    'example.read': {
      description: 'Read one resource',
      parents: { kind: 'any' },
      startAttributes: {
        'example.resource': {
          type: 'string',
          required: true,
          values: ['account', 'project'],
          description: 'Resource kind',
        },
      },
      endAttributes: {
        'example.item_count': {
          type: 'number',
          description: 'Number of returned items',
        },
      },
      events: {
        'example.cache': {
          description: 'Cache lookup result',
          attributes: {
            'example.cache.hit': {
              type: 'boolean',
              required: true,
              description: 'Whether the cache contained the resource',
            },
          },
        },
      },
      status: {
        default: 'ok',
        errorWhen: 'The read throws or returns an error result',
      },
    },
  },
} as const);

const startSpan = createTypedSpanStarter(
  telemetryContext,
  [EXAMPLE_TELEMETRY_SCHEMA],
);
```

启动器为每个 span 暴露一个重载，并在编译期检查名称和属性。联合类型名称在调用前必须先收窄，从而保持每个运行时名称与其属性 schema 之间的关系。其回调接收一个基于相同 schema、已绑定到回调 span 的子启动器：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' },
  async (span, startChildSpan) => {
    span.addEvent('example.cache', { 'example.cache.hit': true });
    const accounts = await readAccounts();
    span.setAttributes({ 'example.item_count': accounts.length });

    await startChildSpan(
      'example.read',
      { 'example.resource': 'project' },
      async (childSpan) => {
        const projects = await readProjects();
        childSpan.setAttributes({ 'example.item_count': projects.length });
      },
    );

    return accounts;
  },
);
```

### 开始与完成属性 <a id="start-and-completion-attributes"></a>

`startAttributes` 和 `endAttributes` 描述属性通常在何时可知，而不是独立的运行时存储：

| Schema 字段 | 值的记录方式 | 必需性 |
|---|---|---|
| `startAttributes` | 在创建 span 时通过类型化启动器的 `attributes` 参数传入 | 每个定义显式设置 `required: true` 或 `false` |
| `endAttributes` | 之后通过受 schema 约束的 span 的 `setAttributes()` 方法添加 | 始终可选 |

两组属性都会成为同一个后端 span 上的普通属性。不存在单独的完成属性负载或结束回调。在前一个示例中，`example.resource` 在 `example.read` 启动时已知，而 `example.item_count` 只有在 `readAccounts()` 返回后才已知：

```typescript
await startSpan(
  'example.read',
  { 'example.resource': 'account' }, // 必需的开始属性
  async (span) => {
    const accounts = await readAccounts();
    span.setAttributes({
      'example.item_count': accounts.length, // 可选的完成属性
    });
    return accounts;
  },
); // 回调解析后即落定 span
```

“完成”指的是完成时的补充信息：完成属性可以在回调活动期间的任意时刻设置，在不可用时也可以省略。调用零次 `setAttributes()` 也是有效的。这对于早期失败、取消以及并非每条路径都存在的提供方特有数据非常重要。

重复的 `setAttributes()` 调用会合并到同一个属性容器中。相同键的后写入已定义值会替换先前的值，而 `undefined` 会被忽略。受 schema 约束的方法只接受当前 span 声明的完成属性。

属性不会结束 span。回调的返回、解析、抛出或拒绝控制落定；`startSpan()` 执行实际的结束操作。落定后对适配器的调用不会产生任何效果。

启动器可以组合多个独立版本化的 schema：

```typescript
import { AGENT_TELEMETRY_SCHEMAS } from '@earendil-works/pi-agent-core';

const startAgentSpan = createTypedSpanStarter(
  telemetryContext,
  AGENT_TELEMETRY_SCHEMAS,
);
```

内联 schema 数组会自动保留其元组类型。单独声明的数组应使用 `as const`。数组中字面量重复的 span 名称会在编译期被拒绝；schema 在运行时不会被合并、检查或保留。

由 schema 派生的类型会拒绝缺失的必需属性、未知键、无效的封闭集合值、未声明的事件，以及在空 schema 上出现的属性。完成属性始终是可选的补充信息；类型系统不要求调用 `setAttributes()`。

`defineTelemetrySchema()` 是类型化的恒等函数。它返回普通的可 JSON 序列化数据，不执行运行时验证或父级规则强制检查。

## Schema 元数据 <a id="schema-metadata"></a>

支持的属性类型有：

- `string`、`number` 和 `boolean`；
- `string[]`、`number[]` 和 `boolean[]`。

属性定义支持：

- `values`：标量值的封闭集合；
- `elementValues`：数组元素的封闭集合；
- `examples`：文档示例；
- `sensitive`：标记需要特殊处理的数据；
- `cardinality`：记录预期的 `low` 或 `high` 基数。

开始属性和事件属性声明 `required`。完成属性不声明；见[开始与完成属性](#start-and-completion-attributes)。

父级元数据是描述性的 schema 数据：

- `{ kind: 'any' }`：根或任意调用方 span；
- `{ kind: 'root_or_external' }`：根或调用方拥有的、位于 schema 之外的 span；
- `{ kind: 'spans', spans: [...] }`：仅限列出的 schema span。

适配器不需要理解 schema 对象。插桩辅助函数和测试使用它们来保持发出的名称和属性一致。

## Pi 包集成 <a id="pi-package-integration"></a>

包的所有权有意拆分如下：

- `@earendil-works/pi-telemetry` 拥有厂商中立的契约、空操作与内存参考上下文、schema 工具以及适配器一致性测试套件；
- `@earendil-works/pi-ai` 通过提供方请求选项中的 `telemetry` 接受父级 `TelemetrySpan`，并从根入口和 `./models` 入口导出 `AI_TELEMETRY_SCHEMA`；
- `@earendil-works/pi-durable` 导出 `DURABLE_TELEMETRY_SCHEMA`，用于短任务处理器和提交项 span、事件及指标；
- `@earendil-works/pi-agent-core` 保留其现有的智能体循环和会话插桩及 schema。

```typescript
import { AI_TELEMETRY_SCHEMA } from '@earendil-works/pi-ai/models';
import { DURABLE_TELEMETRY_SCHEMA } from '@earendil-works/pi-durable';
```

AI 和 Durable schema 使用 pi 拥有的 `pi.ai.*` 和 `pi.durable.*` 名称。适配器可以将它们转换为后端约定，而不改变发出的 pi 词汇。

## 安全与可移植性 <a id="security-and-portability"></a>

遥测是诊断信息，不是持久应用状态。不要在记录、消息、快照或延迟句柄中持久化 `TelemetryContext`、`TelemetrySpan` 或后端原生 trace 对象。注入的 `TelemetryCarrier` 可以跨越传输边界，或作为可选的诊断关联数据存储。更换适配器可能丢失关联；carrier 不是应用状态。

属性值有意限定为原始标量和数组。除非 schema 和数据策略明确允许，领域插桩应避免提示词、补全内容、工具参数或输出、文件内容、提供方载荷、标头、凭据以及自由格式的错误详情。

该包不使用 `AsyncLocalStorage` 或其他运行时特定的环境上下文 API。它适用于 Node.js、Bun、浏览器和 worker；后端适配器仍负责各自的运行时兼容性。

## API 参考 <a id="api-reference"></a>

### 核心类型和值

| 导出 | 用途 |
|---|---|
| `TelemetryContext` | 启动由回调管理的子 span，并可选地暴露适配器的指标/传播能力 |
| `TelemetrySpan` | 记录属性、事件和状态；同时作为子上下文 |
| `SpanOptions` | span 名称、可选的开始属性和链接 |
| `SpanLink` | 上下文目标及可选的链接属性 |
| `TelemetryCarrier` | 不透明的 JSON 安全字符串映射 |
| `TelemetryPropagation` | 可选的适配器注入与提取能力 |
| `NOOP_TELEMETRY_PROPAGATION` | 用于禁用遥测的共享被动传播实现 |
| `TelemetryMetrics` | 可选的适配器仪器工厂 |
| `TelemetryCounter` / `TelemetryUpDownCounter` | 带 `add()` 的仪器 |
| `TelemetryHistogram` | 带 `record()` 和可选 exemplar 上下文的仪器 |
| `InstrumentOptions` / `HistogramOptions` | 描述、单位以及直方图边界提示 |
| `NOOP_TELEMETRY_METRICS` | 共享的被动指标仪器 |
| `RecordedTelemetryMeasurement` | 捕获的测量值及可选 exemplar |
| `SpanAttributes` / `AttributeValue` | 开放的适配器级属性容器及支持的值 |
| `SpanStatus` | 显式的 `ok` 或 `error` 状态 |
| `NOOP_TELEMETRY_CONTEXT` | 用于禁用遥测的共享被动上下文 |
| `InMemoryTelemetryContext` | 具有确定性进程内记录功能的参考适配器 |
| `RecordedTelemetrySpan` | 规范化的已捕获 span 快照 |
| `RecordedTelemetryEvent` | 规范化的已捕获事件快照 |
| `RecordedTelemetryLink` | 已捕获的目标 carrier 和链接属性 |
| `TelemetryStore` | 已落定 trace 的发现、获取以及指标查询 |
| `StoredSpan` / `StoredTrace` | 与后端无关的带时长 span 和 trace 快照 |
| `TraceQuery` / `MetricQuery` | trace 过滤器、分页以及指标过滤器 |
| `StoredMetric` | 带有计数、总和、最小值和最大值的指标区间行 |

### Schema 定义与推断

| 导出 | 用途 |
|---|---|
| `defineTelemetrySchema()` | 可序列化 schema 数据的类型化恒等辅助函数 |
| `createTypedSpanStarter()` | 将父上下文绑定到一个或多个 schema 词汇表 |
| `createTypedMetrics()` / `TypedTelemetryMetrics` | 将指标名称、类型、元数据和属性绑定到 schema |
| `TelemetryMetricDefinition` / `TelemetryMetricAttributeDefinition` | 可序列化的仪器元数据和低基数属性定义 |
| `SchemaTelemetryCounter` / `SchemaTelemetryHistogram` | 受 schema 约束的记录方法 |
| `TypedSpanStarter` | 带有递归子绑定回调的精确启动器类型 |
| `TelemetrySchemaDefinition` | 顶层 schema 形状 |
| `TelemetrySpanDefinition` | span 元数据、父级、属性、事件和状态规则 |
| `TelemetryAttributeType` | 支持的标量和数组类型名称 |
| `TelemetryAttributeMetadata` | 描述、敏感性和基数元数据 |
| `TelemetryAttributeDefinition` | 属性类型、允许值、示例和元数据 |
| `TelemetryStartAttributeDefinition` | 带必需性的开始属性定义 |
| `TelemetryEventAttributeDefinition` | 带必需性的事件属性定义 |
| `TelemetryEventDefinition` | 事件描述和属性定义 |
| `TelemetryParentDefinition` | 开放、外部根或有限的 schema 父级规则 |
| `TelemetrySchemaSpanName` | 已声明 span 名称的联合 |
| `TelemetrySchemaSpanStartAttributes` | 为某个 span 推断出的精确开始属性 |
| `TelemetrySchemaSpanEndAttributes` | 为某个 span 推断出的可选完成属性 |
| `TelemetrySchemaSpanEventName` | 某个 span 声明的事件联合 |
| `TelemetrySchemaSpanEventAttributes` | 为某个事件推断出的精确属性 |
| `SchemaTelemetrySpan` | 限制为某个 schema span 的 span 视图 |
| `TelemetrySchemaSpanUnion` | schema 中所有 span 的可辨识联合 |
| `InferStartAttributes` | 从开始定义推断的必需和可选值 |
| `InferOptionalAttributes` | 从完成定义推断的可选值 |
| `InferEventAttributes` | 从事件定义推断的必需和可选值 |
| `InferRequiredAndOptionalAttributes` | 用于带必需性定义的共享推断工具 |
| `ExactTelemetryAttributes` | 拒绝预期属性集合之外的键 |

### Testing 子路径

| 导出 | 用途 |
|---|---|
| `createTelemetryAdapterConformance()` | 创建与运行器无关的适配器一致性用例 |
| `TelemetryAdapterFixture` | 单个用例的全新上下文和规范化快照读取器 |
| `TelemetryAdapterFixtureFactory` | 创建隔离的 fixture |
| `TelemetryAdapterConformanceCase` | 测试运行器执行的分组用例 |

## 开发 <a id="development"></a>

在此包目录下运行：

```bash
npm test
npm run build
```

仓库范围的类型检查、格式化、Lint 和冒烟检查通过以下命令运行：

```bash
npm run check
```

## 许可证 <a id="license"></a>

MIT