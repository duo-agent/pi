> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-schema

无需 `eval` 的 JSON Schema 构建器与验证器。schema 只会编译一次为普通闭包，因此检查值的速度接近生成代码的验证器，同样适用于严格的 Content Security Policy，而且没有任何依赖。

- 支持草案 2020-12 和 7。通过了官方 [JSON-Schema-Test-Suite](https://github.com/json-schema-org/JSON-Schema-Test-Suite) 2,223 个核心测试中的 2,222 个。
- 构建器返回普通 JSON Schema，并以其接受的值为类型；编译后的检查会收窄为该类型。
- 错误以 JSON Pointer 路径表示。缺失或未知字段会在该字段处报告。
- 绝不修改 schema；冻结的 schema 也可使用。
- 压缩并 gzip 后为 8.5 KB。格式检查为可选导入。

## 安装

```bash
npm install @earendil-works/pi-schema
```

## 用法

```typescript
import { compile, int, obj, oneOf, opt, type Static, str } from "@earendil-works/pi-schema";

const Read = obj({
	path: str({ description: "Path to the file", minLength: 1 }),
	offset: opt(int({ minimum: 1 })),
	mode: oneOf(["text", "binary"]),
});
type Read = Static<typeof Read>; // { path: string; mode: "text" | "binary"; offset?: number }

const read = compile(Read);
if (read.check(value)) value.path; // value: Read

read.errors({ offset: 0, extra: true });
// [
//   { path: "/path", keyword: "required", message: "missing" },
//   { path: "/mode", keyword: "required", message: "missing" },
//   { path: "/offset", keyword: "minimum", message: "expected >= 1" },
//   { path: "/extra", keyword: "additionalProperties", message: "unknown field" },
// ]
```

`Read` 是普通 JSON Schema（`{ type: "object", properties: {...}, required: ["path", "mode"], additionalProperties: false }`），可直接用于工具定义或 `JSON.stringify`。`compile` 接受任何 JSON Schema，无论是否由这些构建器创建。

`check(value)` 是快速路径：返回布尔值，对大多数 schema 不产生分配，而且是可以随处传递的普通函数。`errors(value)` 解释失败原因，并对有效值返回 `[]`。它在首次失败时构建并保留，因此值始终通过的 schema 永远不必为其付出代价。`validate(value)` 结合两者，但不改变值：`{ ok: true, value }` 或 `{ ok: false, errors }`。

### 构建器

| 构建器 | schema | 类型 |
|---|---|---|
| `str({ minLength, maxLength, pattern, format })` | `{ type: "string", ... }` | `string` |
| `num({ minimum, maximum, exclusiveMinimum, exclusiveMaximum, multipleOf })`, `int(...)` | `{ type: "number" }`, `{ type: "integer" }` | `number` |
| `bool()`, `nul()`, `unknown()` | `{ type: "boolean" }`, `{ type: "null" }`, `{}` | `boolean`, `null`, `unknown` |
| `lit(value)` | `{ const: value }` | 字面量 |
| `oneOf(["a", "b"])` | `{ enum: [...] }` | `"a" \| "b"` |
| `obj({ a: str(), b: opt(num()) }, { open })` | 封闭对象；`open: true` 允许其他属性 | `{ a: string; b?: number }` |
| `arr(items, { minItems, maxItems, uniqueItems })` | `{ type: "array", items }` | `T[]` |
| `tuple([str(), num()])` | `prefixItems`，不允许更多项 | `[string, number]` |
| `map(value)` | `{ type: "object", additionalProperties: value }` | `Record<string, T>` |
| `union([...])` | `{ anyOf: [...] }` | 联合类型 |
| `nullable(schema)` | `{ anyOf: [schema, { type: "null" }] }` | `T \| null` |
| `bytes({ minLength, maxLength })` | `{ type: "bytes", ... }` | `Uint8Array` |
| `bigint({ minimum, maximum, exclusiveMinimum, exclusiveMaximum, multipleOf })` | `{ type: "bigint", ... }`，大整数边界 | `bigint` |
| `unsafe<T>(schema)` | 按原样使用 `schema`（默认 `{}`） | `T`，未检查 |
| `recursive<T>(id, (self) => schema)` | 带 `$id: id` 的 `schema`；`self` 为 `{ $ref: id }` | `T` |

每个构建器还接受 `title`、`description`、`examples`、`deprecated` 和 `default`。`default` 是注解；验证绝不会插入它。

由 `lit()` 属性标记的联合对象按标签进行检查和报告：只运行标签选中的分支。

```typescript
const Block = union([obj({ kind: lit("text"), text: str() }), obj({ kind: lit("image"), width: int({ minimum: 0 }) })]);
compile(Block).errors({ kind: "video" });
// [{ path: "/kind", keyword: "anyOf", message: 'expected one of ["text","image"]' }]
```

递归 schema 需要显式写出其类型，因为 TypeScript 无法从构建器推断它。其 `id` 在同一 schema 内的递归 schema 中必须唯一：

```typescript
type Tree = { name: string; children: Tree[] };
const Tree = recursive<Tree>("Tree", (self) => obj({ name: str(), children: arr(self) }));
```

`Static` 也能为使用 TypeBox 1.x 构建的 schema 提供类型，它读取 TypeBox 的类型形状（pi-schema 不导入 TypeBox）：`String`、`Number`、`Integer`、`Boolean`、`Null`、`Literal`、`Array`、`Object`（包括 `Type.Optional` 与 `Type.Readonly` 属性）、`Union`、`Record`、`Enum`、`Tuple`、`BigInt`、`Undefined`、`Unsafe`、`Unknown` 和 `Any` 会给出 TypeBox 自己的静态类型，因此 `Static<typeof Type.Object({ path: Type.String() })>` 为 `{ path: string }`。其他 TypeBox 类型（`Intersect`、`Cyclic`、`Ref` 等）在其所在位置给出 `unknown`。其他 JSON Schema 对象也给出 `unknown`。

### 选项

```typescript
import { formats } from "@earendil-works/pi-schema/formats";

const validator = compile(schema, {
	draft: "7", // "2020-12"（默认）或 "7"
	formats, // 检查 `format`；不提供时，`format` 只是注解，符合 2020-12 规范
	schemas: { "https://example.com/point.json": point }, // 供 $ref 指向其他文档的文档，按 URI 提供
	unresolvedRefs: "reject", // 不指向任何内容的 $ref 会在其位置拒绝值；默认 "throw"
	coerce: true, // 添加 coerce() 和 parse()，见“强制转换”
});
```

`formats` 包含 2020-12 定义的所有格式（`date-time`、`email`、`uri`、`uuid`、`ipv6` 等），以及 TypeBox 和 ajv-formats 也会检查的 `url` 与 `json-pointer-uri-fragment`。可传入自己的映射表以检查更少的格式或自定义格式。

不指向任何内容的 `$ref`（缺少定义，或文档不在 `schemas` 中）会在 schema 编译时抛出异常。使用 `unresolvedRefs: "reject"` 时，它反而会编译为 `false`：只有该位置的值会失败，错误为 `unresolved reference <ref>`，schema 的其余部分照常工作。可用于来自其他系统的 schema，例如 MCP 服务器的 schema，其引用可能悬空。

### TypeBox schema

TypeBox 1.x schema 就是 JSON Schema，因此可以直接编译：

```typescript
import Type from "typebox";

const user = compile(Type.Object({ name: Type.String(), tags: Type.Array(Type.String()) }));
```

支持 TypeBox 的 `BigInt` 和 `Undefined`（见“取值”）。其他仅限 JavaScript 的类型（`Function`、`Symbol` 等）、refinement 和 codec 不是 JSON Schema，因此不受支持。

### 强制转换

`compile(schema, { coerce: true })` 会添加 `coerce()` 和 `parse()`，用于类型不严格的输入，例如模型的工具调用参数。不提供该选项时，验证器没有这两个方法，其 `check` 也不需要为它们付出任何代价：转换规则只在首次调用 `coerce()` 或 `parse()` 时构建。

```typescript
const read = compile(Read, { coerce: true });

read.coerce({ path: "a.txt", offset: "10", mode: "text" }); // { path: "a.txt", offset: 10, mode: "text" }

const result = read.parse({ path: "a.txt", offset: "ten", mode: "text" });
if (result.ok) result.value.offset; // number
else result.errors; // [{ path: "/offset", keyword: "type", message: "expected integer, got string" }]
```

`coerce(value)` 返回转换后的值。它只复制发生变化的路径，没有变化时返回 `value` 本身，并且绝不修改 `value`。没有规则适用的值保持原样。`parse(value)` 先转换再检查：`{ ok: true, value }` 携带转换后的值，或 `{ ok: false, errors }` 携带转换后值的错误。

转换按顺序执行三遍：

1. **可选 null。** 可选属性的值为 `null` 且其 schema 拒绝 `null` 时，会被丢弃，如同省略。
2. **转换**，移植自 TypeBox 1.3.27 的 `Value.Convert`，以 JSON Schema 关键字为键（取第一个适用于该 schema 的关键字）：`$ref` 跟随引用；`const` 和 `enum` 选取值可转换到的成员；`anyOf`/`oneOf` 保留某个分支接受的值，否则采用第一个分支中整个 schema 都能接受的转换；`allOf` 依次用每个成员转换；然后按 `type` 处理：
   - `string`：数字和布尔值转换为其文本，`null` 转换为 `"null"`。
   - `number`：数字字符串（`""` 为 0）、`"true"`/`"false"` 和布尔值转换为 1/0，`null` 转换为 0。
   - `integer`：同 `number`，然后截断（`"3.5"` 和 `3.5` 变为 3）。
   - `boolean`：`"true"`/`"false"`（任意大小写）、`"1"`/`"0"`、1/0，`null` 转换为 `false`。
   - `null`：`"null"`、`"undefined"`、`""`、`"0"`、0 和 `false`。
   - `bigint`：整数字符串（`"12"`、`"12n"`；`"12.9"` 截断）、截断后的数字、`"true"`/`"false"` 和布尔值转换为 1n/0n，`null` 转换为 0n。
   - `undefined`：`"undefined"`、`"null"`、`""`、`"0"`、0、0n、`false` 和 `null`。
   - `array`：单个值变为单项数组，然后转换每一项；元组（`prefixItems` 或 `items` 数组）会转换其各项，绝不自动包装。
   - `object`：每个属性根据 `properties`、`patternProperties` 或 `additionalProperties` 转换。
3. **按类型进行原始值转换**，类似 Ajv 的 `coerceTypes`，用于处理第二遍遗留的情况（如 `["integer", "null"]` 这样的类型数组）：数字字符串和布尔值转为数字，`"true"`/`"false"` 和 1/0 转为布尔值，数字和布尔值转为字符串，`""`、0 和 `false` 转为 `null`，`null` 转为 `""`、0 或 `false`。已经具有类型数组中某一类型的值保持不变。

当第二遍和第三遍冲突时，第二遍优先：必需字符串的 `null` 会变为 `"null"`，而不是 `""`。联合类型的分支按顺序转换，直到有一个分支接受为止；同时声明了属性的联合节点会先将属性转换为各分支的候选值，再进行检查。递归 schema（通过 `$ref` 构成树）遇到无法转换的值时会保持原值，因此 `check` 会报告它；通过 `$ref` 得到的结果会在一次调用内复用，因此递归联合类型不会按分支重复转换（或解释）同一个子值。

第一遍会丢弃 `properties`、`patternProperties` 和 `additionalProperties` 值内部的可选 null；模式键或附加键本身绝不会被丢弃。超出草案 7 `items` 数组的项（`additionalItems`）不会被任何一遍转换。

### 取值

- 可选属性的值为 `undefined` 时视为缺失，与 TypeBox 一致。必需属性被设为 `undefined` 时视为存在：如果其 schema 接受 `undefined`（其中包含 `Type.Undefined()`、`Type.Unknown()`、`Type.Any()`），则有效，否则视为缺失。
- `{ type: "bytes", minLength, maxLength }` 匹配该长度的 `Uint8Array`，这是为从不经过 JSON 的值提供的扩展。
- `{ type: "bigint" }`（TypeBox 的 `Type.BigInt`）匹配 `bigint`。数字关键字（`minimum`、`maximum`、`exclusiveMinimum`、`exclusiveMaximum`、`multipleOf`）同时适用于数字和 bigint，边界也可以是任一类型，与 TypeBox 一致。
- `{ type: "undefined" }`（TypeBox 的 `Type.Undefined`）匹配 `undefined`。
- `equal(a, b)` 是 `const`、`enum` 和 `uniqueItems` 比较时使用的 JSON 相等性（TypeBox 的 `Value.Equal`）。

## 支持的关键字

- 草案 2020-12 和 7 的所有验证关键字，包括草案 7 的 `dependencies` 以及带 `additionalItems` 的 `items` 数组。
- `$id`、`$anchor`、`$ref`（本地、按锚点、相对和远程）、`$dynamicRef` 和 `$dynamicAnchor`。
- `unevaluatedProperties` 和 `unevaluatedItems`。
- `pattern` 和 `patternProperties` 是带 `u` 标志的 ECMAScript 正则表达式。
- 不支持：启用或关闭词汇表的元 schema（`$vocabulary`）、`contentMediaType` 和 `contentEncoding` 断言（规范中为可选），以及草案 2019-09 的 `$recursiveRef`。

## 基准测试

在一颗 i9-13900 的单核上运行 Node 24.4.1。其他库：

- ata-validator 1.61.3：使用其生成的代码，以及通过 `engine: "interpreter"` 选择的无 eval 解释器；
- Ajv 8.20.0，格式测试使用 ajv-formats 3.0.1；
- Zod 4.6.7：速度和设置/内存测试使用原生 Zod schema，测试套件使用 `z.fromJSONSchema`；
- TypeBox 1.3.27；
- @cfworker/json-schema 4.1.1；
- @oh-my-pi/omptype 18.13.3，通过 `fromJsonSchema`。

| 测试套件（通过的测试数） | pi-schema | ata | ata 解释器 | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 草案 2020-12 核心（1,298） | 1,297 | 1,298 | 1,298 | 1,236 | 693 | 1,276 | 1,249 | 863 |
| 草案 7 核心（925） | 925 | 925 | 925 | 917 | 632 | 924 | 918 | 659 |
| 草案 2020-12 格式（895），启用格式检查 | 895 | 814 | 814 | 750 | 412 | 895 | 740 | 412 |

| 检查有效值 | pi-schema | ata | ata 解释器 | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 带标签联合的嵌套对象 | 410 ns | 180 ns | 836 ns | 627 ns | 1.3 µs | 475 ns | 43 µs | 730 ns |
| 5 种消息的联合 | 86 ns | 37 ns | 212 ns | 70 ns | 297 ns | 95 ns | 11 µs | 96 ns |
| 工具 schema（read） | 31 ns | 10 ns | 41 ns | 13 ns | 41 ns | 9 ns | 2.0 µs | 9 ns |
| 带 `$ref` 的 MCP 工具 schema | 161 ns | 64 ns | 314 ns | 136 ns | 927 ns | 87 ns | 15 µs | 1.9 µs |
| 递归 `$ref` schema | 755 ns | 307 ns | 1.9 µs | 378 ns | 2.7 µs | 1.2 µs | 41 µs | 7.5 µs |

| 同上，不使用 eval（严格 CSP） | pi-schema | ata | ata 解释器 | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 带标签联合的嵌套对象 | 411 ns | 1.6 µs | 844 ns | 失败 | 3.4 µs | 44 µs | 44 µs | 2.7 µs |
| 5 种消息的联合 | 87 ns | 396 ns | 209 ns | 失败 | 652 ns | 10 µs | 11 µs | 501 ns |
| 带 `$ref` 的 MCP 工具 schema | 164 ns | 484 ns | 326 ns | 失败 | 2.0 µs | 39 µs | 13 µs | 2.2 µs |
| 递归 `$ref` schema | 746 ns | 2.8 µs | 1.9 µs | 失败 | 7.3 µs | 130 µs | 42 µs | 9.0 µs |

| 开销 | pi-schema | ata | ata 解释器 | Ajv | Zod | TypeBox | cfworker | omptype |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 编译新 schema | 20 µs | 4.9 µs | 1.3 µs | 1.4 ms | 151 µs | 210 µs | 22 µs | 28 µs |
| 首次检查 | 0.8 µs | 335 µs | 87 µs | 195 µs | 466 µs | 41 µs | 7.1 µs | 109 µs |
| 3,200 个不同 schema 的内存 | 7.1 MB | 36.0 MB | 51.3 MB | 59.7 MB | 170.8 MB | 54.7 MB | 7.6 MB | 19.9 MB |
| bundle，压缩 + gzip | 8.5 KB | 134.0 KB | 134.0 KB | 39.7 KB | 24.4 KB | 35.2 KB | 5.8 KB | 38.8 KB |

在无法使用代码生成时：

- **ata** 无需配置就会通过其解释执行引擎作答。测得的这种自动回退比通过 `engine: "interpreter"` 选择的引擎更慢。
- **Ajv** 完全无法编译：`compile()` 抛出 `EvalError`。
- **Zod** 会检测到这一点，并在没有生成代码的情况下解析对象。
- **TypeBox** 回退到其解释器。
- **omptype** 每个 schema 抛出一次 `EvalError`，然后通过其解释器验证。

ata、Zod 和 omptype 在 schema 首次检查时才编译，因此它们的编译开销体现在那里。ata 的 bundle 是不做代码拆分的浏览器版本；做代码拆分后，其首次加载约为 53 KB，另有 76 KB 的生成器分块稍后加载。

Zod 不是 JSON Schema 验证器：

- **速度、设置和内存：** Zod 使用以原生 Zod schema 编写的相同 schema（`z.strictObject`、`z.discriminatedUnion`、`z.lazy`），用 `.describe()` 添加语料描述，并以 `safeParse` 作为检查。它的内存包括构建 schema 的开销，而其他库直接接收 JSON。去掉描述后为 131 MB。
- **测试套件：** 通过 `z.fromJSONSchema`，它属于半实验性功能。它会拒绝 `unevaluatedProperties`、`unevaluatedItems`、`dependentSchemas`、`dependentRequired`、`if`/`then`/`else`、`not`，以及所有非本地 `$ref`。被拒绝的 schema 会使所有相关测试失败：1,298 个草案 2020-12 核心测试中的 405 个，以及 925 个草案 7 核心测试中的 107 个。
- **Bundle：** 使用 Zod 文档中的 `import * as z from "zod"` 测量。命名导入 `import { z }` 会保留所有 locale（gzip 后约 90 KB），加上 `z.fromJSONSchema` 后为 40.0 KB；`zod/mini` 约 6 KB。

由简单类型构成的扁平对象检查耗时 13–80 ns，而 TypeBox 为 7–15 ns。在禁用代码生成时，读取名称来自列表的属性只需几纳秒。

### 复现

在 `packages/schema` 中运行 `npm run bench` 约需 12 分钟。它以每个库最快的布尔判断路径（ata 的 `isValidObject()`）运行，并保留其返回的对象。ata 使用 `ATA_NO_NATIVE=1` 运行：其可选原生插件只服务于其缓冲区 API。脚本位于 `test/bench/`。

- **一致性：** 每个库都在随附的测试套件上运行，包含测试引用的远程文档和元 schema（Zod 通过 `z.fromJSONSchema`，它不接受远程文档）。ata 只从 `$schema` 读取草案，因此没有该字段的草案 7 schema 会补上声明。ata 的默认值（`useDefaults`、`assertFormat`）被关闭，以与其他库保持一致；格式只在格式测试中由各库自身的检查处理。
- **速度：** 真实 schema，预热后每次检查的纳秒数。每个结果是 15 轮的中位数，每轮轮换各库的顺序。
- **无 eval 时的速度：** 相同测试，使用 `--disallow-code-generation-from-strings` 运行。
- **设置：** 编译库尚未见过的 1,000 个 schema，并执行它们的首次检查。
- **内存：** 3,200 个不同的类工具 schema，编译后各检查 3 次，每个库在独立进程中运行。
- **大小：** 验证器所需内容的 esbuild 浏览器 bundle，压缩 + gzip 后的体积。

### 构建时代码生成

Ajv（`ajv/dist/standalone`）和 ata（`ata build`、`ata compile`、`toStandaloneModule()`）也可以在构建应用时生成验证代码。这样应用只需导入普通模块，运行时无需求值任何代码，因此这些检查在严格 CSP 下能以代码生成的速度运行。这不在基准测试中，因为它属于另一种取舍：

- **每个 schema 都需要构建步骤。** 构建应用时必须知道所有 schema。运行时才到达的 schema（MCP 服务器、扩展、用户输入）无法用这种方式验证。
- **每个 schema 一份代码。** 对同样的 3,200 个 schema 另行测量：
  - Ajv：每个 schema 构建耗时 1.8 ms，生成 8.9 KB JavaScript；
  - ata：每个 schema 耗时 1.1 ms、13 KB；若只打包其 `isValid` 导出，则 gzip 后为 0.3–0.8 KB；
  - 导入全部 3,200 个生成的验证器占用 40 MB 堆（Ajv，单个模块）和 68 MB（ata，每个 schema 一个模块）。

pi-schema 在运行时编译，每个 schema 耗时 25 µs，不生成代码，同时覆盖构建时已知的 schema 和稍后到达的 schema。

## 开发

`npm test` 运行官方测试套件（草案 2020-12 和 7，包括可选测试和格式测试，随附于 `test/fixtures/`）以及本包自己的测试。

格式检查改编自 TypeBox 1.3.27（MIT）；其许可证位于 `THIRD_PARTY_NOTICES/`。