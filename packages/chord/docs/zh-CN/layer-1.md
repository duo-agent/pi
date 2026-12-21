# L1:数据和合同(spec)

状态：**已批准（所有者，2026-10-22）**，重写2026-10-22作为从头开始实现的单一源
（为了代码质量，第一个实现被丢弃）。 这里的每一条规则都是决定的；决定日志
(`packages/chord/docs/decisions.md`)的理由。 代码样式：根目录的"Chord v2代码样式"部分
`AGENTS.md`。

## L1是什么

上层需要的、不依赖于主机、对象或链接的**数据**的所有内容：
对象类型被声明和演变（契约），值是什么，参数如何成为标识，参数是如何
检查，什么是主键，什么是错误。 纯函数，类型和弱缓存;没有I/O。

来源：`packages/chord/src/contracts/`（声明）和`packages/chord/src/data/`（每次调用检查,
校长，错误），按概念拆分为文件。 `src/next/`（现在的`src/`）下的其他一切都是冻结的旧内核：never
导入，从未编辑。 重复使用：`src/context/`（`Context`，`BACKGROUND_CONTEXT`，`context.telemetry`）和
`src/json.ts`(`JsonValue`)，均不变。 架构在L1构建时是TypeBox1.3;由于架构切换（2026-11-01），它们是pi-schema的纯JSON架构（设计§3"值"）。 下面的打字盒细节是历史的.

## 1. 价值

```ts
type Value = null | boolean | number | string | Uint8Array | Value[] | { [key: string]: Value };
```

- JSON加字节叶。 没有`undefined`内部值，没有非有限数字，没有外部原型，没有访问器。
- 来自链接的值已经是严格的JSON加上字节;来自同一主机代码的值是普通数据**按惯例**,
  一经交出不可变。 L1从不走，复制或冻结一个值来强制执行。 状态永远不会被检查。
- `canonicalJson(value: JsonValue, context)`：排序对象键，`-0`写成`0`。 仅用于本金和
  吊销键，这是JSON（无字节），所以它与委托人一起生活。

## 2. 合同：声明

合约是对象的声明类型：名称、类型、版本、参数、成员。 两种:

```ts
const Notes = remote("notes", {
  version: 1,
  params: { session: str() },
  variants: {
    editor: { state: { notes: arr(Note) }, methods: { add: method(obj({ text: str() }), str()), clear: method() } },
    reader: { state: { notes: arr(PublicNote) } },
  },
});
const Info = local("app.session-info", {
  version: 1,
  params: {},
  members: { init: obj({ title: str() }), clear: method() },   // a schema is state, method(...) is a method
});
```

- `remote`有变体（每个主要视图，至少有一个）；`local`有一个平面`members`地图，没有变体。
- `method()`，`method(args)`，`method(args, result)`，`method(undefined, result)`。 省略的一侧是`null`上的
  wire：使用`null`调用无参数方法。
-**变体（D11）：**成员名称在每个具有它的变体中都具有相同的类型（状态或方法）;方法具有
  每个变体的签名（args和结果）相同；每个变体的状态模式可能不同（修改）。 在
  `remote(...)`和at声明的类型（对于非类型调用者）。
-**封闭参数对象（Q12）：**方法参数集内的每个对象模式
  `additionalProperties: false`，包括嵌套的，包括原始的`Type.Object`；允许记录模式（`map`）。
  在声明时，每个声明或编辑的方法检查一次。 `obj()`总是产生封闭对象，不能
  打开了。
- 声明检查（类型不能为JavaScript调用者表达它们）：非空名，版本a正安全
  整数，没有未知的声明键，params策略（第4节），d11，封闭参数，模式词汇
  （下文）。 每个都失败，并以`Error`命名路径（`notes.editor.methods.add.args`）。
- 声明按照约定是不可变的：一个合同持有Chord拥有的模式快照（复制一次）
  声明，所以以后对应用程序的模式对象的更改不能从指纹中取消同步验证），永远不会
  app的schema对象。 L1中没有任何东西被冻结（所有者，2026-10-22）。 合同有品牌：手工制作或传播副本被`evolve`、`checkAccepts`拒绝
  和`bindProvider`（从合约到其数据的私有`WeakMap`）。
-**放置**不是L1合同的一部分：`placement`字段与主机类型（L7）一起到达，从不是l1合同的一部分
  的指纹。

### 架构助手

`str({ min, max, pattern })`,`num({ min, max })`,`int({ min, max })`,`bool()`,`nul()`,`lit(v)`,`oneOf(...literals)`,
`union([...])`,`obj(props)`,`arr(items, { min, max })`,`map(value)`(字符串键控记录),`opt(schema)`,
`bytes({ min, max })`、`unknown()`和`type Static`。 他们返回普通的TypeBox模式，所以`Static`和TypeBox的
编译器工作不变。 `min`/`max`表示字符串长度、数值边界或数组长度。

`bytes()`是一个具有可选长度边界的`Uint8Array`叶，由`instanceof`和长度检查，从不枚举。
它的可枚举形式是数据标记`{ type: "bytes", minLength?, maxLength? }`;附加了TypeBox检查
当一个架构被快照时，不可枚举地从标记重新生成，所以不会从应用程序复制回调
数据。

**词汇（否则声明时拒绝）：**数据原语、数组和元组、对象和记录、联合和
交叉点，`$defs`/`$ref`（使用`$ref`进行递归），约束（`pattern`，`format`，bounds，`multipleOf`,
`uniqueItems`，属性计数），`default`，`readOnly`/`writeOnly`，注释，字节。 拒绝：有条件和
依赖模式,`not`,`contains`,`propertyNames`,`unevaluated*`,`contentSchema`,`definitions`,未知
关键字，TypeBox的可执行功能（`Unsafe`除了字节，细化，转换），访问器，符号键,
循环对象，非JSON数据。

### 指纹

每个版本都得到一个指纹，在第一次读取时计算（决定"一个版本的指纹在第一次读取时"）：`hash64`（一个便携式64位哈希，两个FNV风格的通道，16个十六进制
`JSON.stringify({ normalFormVersion, value })`在**正常形式上的字符（不是安全边界）**:

- 对象键排序;`required`和`enum`排序;联合，交集和元组顺序**保持**（它是意义）;
- 仅在架构节点上删除注释（`title`，`description`，`examples`，`$comment`，`deprecated`）;默认值,
  格式，模式，边界和`additionalProperties`保持;
- params作为有序`[fieldName, schema]`对（声明顺序是身份顺序）;成员作为排序字典;
- `{ kind: "remote", params, variants }`或`{ kind: "local", params, members }`;不包括放置。

`NORMAL_FORM_VERSION = 2`被导出；改变正常的形式会改变它，并且是一个链路协议的改变。
一个模式感知的步行产生快照和正常的形式。

### 进化(Q10)

历史记录从完整写入的基础开始（具有显式版本的`remote()`/`local()`）。 `evolve(prev, (e) =>
e...)` appends the next version (`prev.version + 1`)与结构化编辑:

| 编辑 | 意义 |
| --- | --- |
| `state(variant, name, schema)` | 更改一个成员国（本地：`state(name, schema)`） |
| `addState(variant, name, schema)` | 增加一个成员国 |
| `removeState(variant, name)` | 删除一个成员国 |
| `args(name, schema)`, `result(name, schema)` | 在每个具有方法的变体中更改方法的一侧 |
| `method(name, args, result)` | 更换两侧 |
| `addMethod(variant, name, args, result)` | 添加一个方法(local:no variant);到另一个仅具有相同签名的变体 |
| `removeMethod(name)` | 从每个变体中删除方法 |

- Params和变体集永远不会因进化而改变。 对两者的改变是一个**新的历史基础**：一个新的完整
  声明有明确的版本，没有接受的旧版本。
- 会员的种类永远不会改变，也不会在删除和重新添加后改变。 每次编辑后都会运行检查。
- `evolve`必须返回给它的构建器（没有外国构建器）。 每个版本都在
  声明（第一次读取时的指纹），因此旧插件的v1副本具有与
  历史的v1。
- 类型跟踪整个历史：`Contract`携带版本，当前描述和它的每一步
  编辑，所以`checkAccepts`可以在编译时要求正确的映射。

### 接受的版本和映射

提供者可以接受其拥有的映射的旧版本的合同:

```ts
const NotesV2 = evolve(NotesV1, (e) => e.state("editor", "notes", arr(NoteV2)).args("add", NoteV2));
const accepts = {
  1: {
    state: { editor: { notes: (current) => current.map(toV1) } },   // current member -> old member
    methods: { add: { args: (old) => toV2(old) } },                  // old args -> current args
  },
};
checkAccepts(NotesV2, accepts);   // { versions: [{ version: 1, fingerprint }] }
```

`checkAccepts(contract, accepts)`是纯粹的：它在不调用任何映射的情况下验证表并返回接受的
有指纹的版本。 映射是**直接**（旧到当前，从不链接）。 对于接受版本`v`,
考虑到`v`之后的每次编辑，映射是完全需要的:

- 变更后的成员国：`(currentMember) => oldMember`;
- 已删除的成员国：`(currentVariantState) => oldMember`（该变体的整个当前状态），或
  `"refuse"`;
- args改变的方法：`{ args: (old) => current }`；结果改变的方法：`{ result: (current) => old }`;
  both:两个功能;
- 删除的方法（来自`v`中的任何变体）：`{ call: async (oldArgs, context) => oldResult }`或
  `"refuse"`;`call`和`"refuse"`也允许用于更改的方法。

添加的成员不需要任何东西。 No-op编辑和所做和恢复的更改仍然需要（标识）映射：检查是
通过编辑，而不是通过架构比较。 未知版本，当前版本，缺少映射，不必要的键和错误
形状在使用路径(`notes accepts[1].methods.add`)声明时失败。 不存在的`state`或`methods`部分意味着
空的，只有在那里不需要任何东西时才允许。 相同的规则在类型级别（`AcceptsTable`）。

`Implementation<typeof Contract>`派生提供程序的形状：每个变体，状态getters `() => value`;方法
`(args, context) => Promise<result>`。

## 3. 校长

- 应用程序的主体类型`P`是带有`kind`字段的纯JSON：没有模式，没有版本，从不被Chord持久化
  （对象坚持自己的投影，例如chat的`Author`）。
- `principalKey(principal, context, customKey?)`：默认的`canonicalJson(principal)`；应用程序可以传递自己的密钥
  功能，每个主机上必须相同。 在`WeakMap`s中缓存每个主体对象；一个自定义键函数的
  缓存也由函数设置键，因此被删除的函数永远不会被活动主体保留。
- `revocationKeys(principal, revokedBy, context)`：每个JSON值的规范JSON `revokedBy(principal)`
  返回（`host.revoke`为L7）。

## 4. Params和身份

```ts
const { params, key } = checkParams(Notes, { session: "S1" }, context);   // throws invalid/params
const identity = identityKey(Notes, key, principalKey(principal));       // "notes|S1|<principal key>"
```

- 声明策略：param是必填字段的平面记录，每个`str()`、`int()`、`bool()`或
  字符串文字（`oneOf("chat", "agent")`），允许约束；没有默认值，可选，嵌套，字节，数字其他
  比整数。 签入类型和声明.
- `checkParams(contract, raw, context)`：`raw`的一个编译的封闭对象检查（强制约束），编译的
  验证器在`WeakMap`中缓存每个合同。 然后键是按声明顺序的字段值，每个转义
  (`\`和`|`)，加入`|`。 它返回调用者自己的对象：没有预检查步行，没有复制，没有冻结。
- `identityKey(contract, key, principalKey)`：`name|key|principalKey`，每个部分转义；`local`不接受主体
  键（按类型）。 密钥是进程内映射密钥；链接本身携带参数。

## 5. 争论

```ts
const provider = bindProvider(NotesV2, accepts);                 // once per registration and reload
const checked = checkArgs(provider, "add", raw, boundVersion, ctx); // invalid/args with path
// { kind: "method"; args (current shape); result?: (current) => old } | { kind: "call"; args (old shape); call }
checkArgs(provider, "clear", null, 2, ctx);                         // no-argument methods take null
```

- `bindProvider(contract, accepts)`运行`checkAccepts`一次，并保持应用程序的接受表原样（不可变
  公约;没有副本，没有冻结）。 它构建一个私有调度表，保存在由返回的键控的`WeakMap`中
  提供者：接受版本->方法->`{ schema, validator, mapping }`。 验证器在首次使用时编译
  (version,method);一个由schema对象键控的弱缓存允许相等的schema对象共享一个编译的验证器。
- `checkArgs(provider, method, raw, boundVersion, context)`：三个地图查找，一个编译检查
  该版本的提供者架构，然后最多一个直接的`args`映射old->current。 它返回一个标记
  value(owner,2026-10-22):`{ kind: "method"; args; result? }`(当前形状中的args;`result`映射当前
  返回旧版本调用者的结果）或`{ kind: "call"; args; call }`（替换的方法：检查的旧args
  和提供者的`call`，L4调用）。 当前版本调用永远不会映射。 未知方法:
  `invalid/member`。 版本不接受，或`"refuse"`：`contract_mismatch`。 映射输出是可信的。
- 每个来电者都被检查，包括`local`（Q15）。 未知字段失败（封闭模式）;没有任何东西被剥离，复制,
  冻结或违约。 结果和状态永远不会被检查。
- 记忆：绑定的生命，只要它的注册和飞行中的呼叫。 没有模块级强缓存持有
  合同，绑定，模式或验证器。
- TypeBox将其最后一次构建保留在模块级累加器中：在每个`Compile`之后，重置它们（`ResetFunctions`,
  `ResetExternal`，在`finally`中），因此不保留构建状态。

### 检查失败

失败的编译检查使用TypeBox的公共`Errors(schema, value)`并报告第一个错误。 错误是
`invalid/args`或`invalid/params`，消息`args/text: <TypeBox's message>`（两种常见情况的固定文本:
`args/extra: unknown field`，`args/text: missing`），`details: { path }`与TypeBox的
实例路径（`/text`，`/`为根），包括缺失（`required`）和未知（`additionalProperties`）
场在自己的道路上。 TypeBox不会在键内转义`/`和`~`，因此包含它们的键会创建路径
模棱两可（所有者，2026-10-22：接受;这是一个诊断）。

## 6. 错误

```ts
type ChordErrorCode = "invalid" | "contract_mismatch" | "forbidden" | "gone" | "not_ready" | "released"
  | "too_large" | "unavailable" | "aborted";
```

| 密码 | 理由 |
| --- | --- |
| `invalid` | 要求:`args`,`params`,`member`,`placement`,`reentrant`,`read_after_bulk`,`cycle` |
| `contract_mismatch` | 可选：`updating` |
| `unavailable` | 可选：`locked`，`park_timeout` |
| `too_large` | 可选：`part` |
| 其他 | 无 |

- 一个`ChordError`类（一个`Error`），具有`code`，`reason`，`message`，`details?: JsonValue`。 构造函数,
  实例和JSON形式是标记联合：错误的配对是类型错误，并且在`code`上缩小
  `reason`。 `toJSON()`发射`{ code, reason?, message, details? }`;堆叠和原因永远不会穿过电线。
- `PROTOCOL_VERSION = 1`导出。 原因和配对是链接协议：添加或移动一个颠簸它。 一个测试
  将表与版本固定在一起，并在它们发散时以"bump PROTOCOL_VERSION"失败。 L6比较
  在接受任何东西之前，握手中的版本。
- `chordErrorFromJson(raw)`：`raw`是来自链接解码器（信任边界）的新鲜JSON。 只检查信封:
  已知代码，该代码允许的原因（`invalid`需要），字符串消息，没有其他键。 `details`是
  参考保存:不走,不复印,不柜台.
- 助手：`isChordError(error, code?)`，`invalid(reason, message, details?)`，`asChordError(error, label)`（包装a
  外错误为`unavailable`)。
- `FailureCause = { kind: "transient"; error } | { kind: "broken"; error }`：失败的阶段决定，永远不会
  错误代码。 `broken(cause)`将打开的失败标记为损坏（坏配置）；`openFailure(cause, label)`转
  一个开放的价值被投入到原因中。 由L4使用。
- 插件错误有自己的形状（L4）;他们从不使用Chord原因。

## 每跳成本

| 跳 | 工作 |
| --- | --- |
| a `get` | 一个编译的封闭对象检查，一个连接键；没有步行，没有复制 |
| 一个电话 | 三个地图查找，一个编译检查，最多一个直接映射；没有副本 |
| 合同的第一个`get` | 一个汇编 |
| 每个接受的版本和方法的第一次调用 | 一次编译（或模式对象命中的缓存） |
| 检查失败 | 一次计数的诊断步行（`Errors`在这个罕见的路径上构建整个列表） |
| 第一个默认主体密钥、吊销密钥 | 一个规范的步行 |
| 声明 | 快照，每个方法的闭包检查，每个版本的指纹 |
| 绑定 | `checkAccepts`一次，dispatch表搭建，没有编译 |
| 状态变化 | l1没有 |

**计数器：**`chord.data.walks`，`chord.data.validations`，`chord.data.compilations`是遥测计数器
（`context.telemetry.metrics?.counter(name).add(1)`），一直开着。 做这项工作的函数计算它;调用站点永远不会
为别人数数。 测试使用内存遥测适配器每跳断言它们。

## 脚枪

- 提供者不能改变它收到的参数或参数（调用者拥有的，按照约定不可变的）。
- `principalKey`必须在每个主机上具有相同的功能；不同的主机会静默地拆分身份。
- Params键必须转义分隔符，因此两个不同的params永远不会加入一个键。
- 映射是直接的：当版本3到达时，每个仍然接受的版本的映射都会更新（撰写步骤
  功能：`(old) => v2to3(v1to2(old))`）。

## 测试（每个机制一组，每个案例）

- Contracts：每个声明都检查其错误路径;D11（跨变体的种类和签名，在运行时和
  在类型中）;封闭参数（嵌套，原始`Type.Object`，允许的记录，已检查编辑，未检查状态）;
  模式词汇（每个被拒绝的特征）;字节（标记，边界，快照后的检查重建，没有回调复制）;
  快照独立于应用程序架构对象的后续更改；品牌化（拒绝传播副本）。
- 指纹：跨键顺序和注释稳定；对默认值、边界、联合顺序、params顺序敏感,
  `additionalProperties`;来自单独声明的相同v1;本地vs远程差异;一个固定的已知哈希
  固定合同（保护正常形式）。
- 进化：每次编辑；拒绝类型更改（也删除然后重新添加）；params和变体集固定；新的基础;
  长链（版本超过9，99）;历史类型。
- 接受：上面的每个必需映射规则，在运行时和类型级别（缺少`@ts-expect-error`,
  不必要的和错误类型的映射）;`"refuse"`;`call`;几个版本的直接映射;没有映射是
  由`checkAccepts`调用。
- Params：缺少，额外和错误的字段及其路径;字面成员资格;约束;相同的键
  属性顺序；分隔符转义（没有两个参数连接到一个键）；声明拒绝。
- 参数：未知字段（也嵌套）；没有副本（传递对象的标识）；`local`和`remote`；字节
  `instanceof`和长度；旧的版本用旧的模式检查然后映射；当前从未映射；`null`用于
  无参数方法;未知方法;不可接受的版本;`"refuse"`;懒惰编译（每个版本计数一次和
  法）。
- 校长：默认键，自定义键，缓存（没有第二次行走），撤销键。
- 错误：类型中的标记联合（`@ts-expect-error`用于错误配对）;JSON往返;信封检查（每个
  拒绝）;通过引用保留的细节;固定的协议表;`FailureCause`，`broken`，`openFailure`。
- 成本守卫：上表中每跳的计数器。
- GC：在上次调用后收集掉的合同、绑定、调度表、映射、模式和验证器
  结算；每个合同的param验证器；自定义主键函数在其主体存在时被删除；什么都没有
  由TypeBox的构建累加器保留。

## 尺寸

目标：远低于`contracts/`和`data/`的1,500个源行，不包括测试。 类型级历史记录
映射类型是最重的部分;保持其余的精益。
