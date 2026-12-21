# Slice3a：通过一个链接的远程对象（规范，供所有者批准）

状态：**批准（所有者，2026-10-22）**，经过阿斯特拉和寓言的规范审查。 指导规则（所有者）：**简单，快速,
正确的**;当一个选择是开放的，这个规范采取最简单的选择是正确和便宜的每跳。

计划的第3片被分割：**3a**（这个）得到两个主机通过一个链接说话；**3b**使链接存活下来
(重新持有，停车，`ref.state`，`host.hold`，`ref.retry()`，`linger`，`host.root`，`state: false`)。 流量控制，尺寸
限制、压缩、中继、按地址路由和IPC/WebSocket保留在切片4中；跟踪载波（R5）在切片9中。 该
构建3a的单一来源，连同`slices.md`中的特征图，`design.md`完整阅读（最相关:
§3链接和值, §4, §5, §7, §8, §22), 决策日志（R1，R4，R6，R20，Q1，Q4，W1，D11），结转（L5,
L6)和根`AGENTS.md`样式部分。 建立在L1和切片1-2（`da3a16e9f`）上。

## 这个切片后应用程序可以做什么

```ts
type P = { kind: "owner" } | { kind: "guest"; session: string } | { kind: "server" };

const Notes = remote("notes", {
  version: 1,
  params: { session: str() },
  variants: {
    editor: { state: { notes: arr(Note), count: int() }, methods: { add: method(obj({ text: str() })) } },
    reader: { state: { notes: arr(PublicNote), count: int() } },
  },
});

const facet = defineFacet<P>((host) => {
  host.serve(Notes, ({ session }, principal, self) => {
    const store = self.get(NoteStore, { session });          // a local shared store (slice 1)
    const count = self.derive([store.notes], ([n]) => n.length);
    if (principal.kind === "guest") {
      return { variant: "reader", members: { notes: self.derive([store.notes], redact), count } };
    }
    return { variant: "editor", members: { notes: store.notes, count, add: async (args, ctx) => store.add(args, ctx) } };
  });
});

const server = createHost<P>({ principal: { kind: "server" }, onError });
await server.load([{ name: "@app/notes", facet }], ctx);
server.accept(link.a, { principal: { kind: "guest", session: "S1" } });   // the entry point authenticated it

const client = createHost<P>({ onError });                 // a tab: no principal of its own
await client.load([], ctx);
client.connect(link.b, { principal: { kind: "server" } });
const notes = await client.get(Notes, { session: "S1" }, ctx);
if (notes.variant === "reader") console.log(notes.notes.value);   // narrowed by variant
```

## 1. 主机和链接

- `createHost({ principal?, principalKey?, onError, … })`：具有`principal`的主机充当它自己的请求;
  没有主机（客户端）的主机没有主体。 `principalKey`默认为L1的规范JSON。
-**链接**是`Uint8Array`消息的有序双向通道：`send(message)`，`onMessage(listener)`,
  `close()`，`onClose(listener)`。 此切片提供`memoryLinkPair()`，它稍后将每个消息传递一个任务（如
  每个链接类型都会）。 关闭后的`send`是一个无操作。
- `host.accept(link, { principal })`：来自孩子的链接。 到达它的每个保持和呼叫都作为`principal`,
  由这个主机盖章。 `host.connect(link, { principal })`：这个主机的父链接（最多一个；第二个`connect`
  抛出）。 在3a中，主机通过`accept`链接提供服务，并通过其`connect`链接请求；`connect`主体为
  存储为3b和切片4（还没有到达它）。
-**握手：**每一方首先发送`hello { protocol, incarnation }`，直到收到
  在`hello`、第二个`hello`或另一个`PROTOCOL_VERSION`(L1)之前的消息关闭链接。 `incarnation`
  是每个主机铸造的uuidv7；到达`accept`链接的调用将获得对等体的`ctx.incarnation`（R20）。
-**引用的地方:**

| 类型 | 在这个主机上服务 | 这里没有服务 |
| --- | --- | --- |
| `local` | 本地（切片1-2） | 失败`unavailable`（本地类型从不交叉链接） |
| `remote` | 本地，作为请求者的委托人（下表） | 在`connect`链路上；没有一个，`unavailable` |

  任何对象都可以引用远程类型，包括本地对象（客户端的本地视图可以`self.get`服务器类型）。
  远程对象在引用时仍然存在，也具有空参数；`load`从不激活它们（Q-A）。
-**同一主机远程引用使用哪个主体:**

| 请求者 | 校长 |
| --- | --- |
| `host.get` | 主机的`principal`（没有主机的`forbidden`失败） |
| 处理程序中的`ctx.get` | `ctx.principal`（guest的调用获取guest的视图）；本地处理程序：host的 |
| 远程对象工厂中的`self.get` | 该对象的主体 |
| 本地对象工厂或平面中的`self.get` | 主持人的 |

-**关闭：**链接关闭（任何一侧）结束绑定在它上面的内容：在消费者上，通过它的引用结束
  （`released`，watch`ended`）和挂起的调用，并得到拒绝`unavailable`；在提供者上，它的持有是
  被释放了。 `host.close`首先关闭其链接，然后结束其对象（没有`gone`到已关闭的链接）。 幸存一滴
  是切片3b。

## 2. 消息(R1,R4,Q1,Q4,§22)

```
| u32 header length, big-endian | header JSON (UTF-8) | part 0 | part 1 | … |
```

-**每个链接上的一种格式。**标头是一个JSON对象，一个在`kind`上的标记联合，定义为一个模式（然后是TypeBox，自模式切换以来的pi-schema）;
  每个接收到的标头都用编译的模式进行检查（连线是一个信任边界；在可信的IPC上跳过它
  链接在切片4中带有IPC）。 标题列出了它的部分：`parts: [{ json, bytes }]`，JSON文本的字节长度和
  跟随它的段的字节长度（`bytes: []`表示状态部分和没有字节的参数）。
-**种类，**消费者→提供者：`hello`，`hold { hold, type, version, fingerprint, params }`，`release { hold }`,
  `call { call, hold, method }`（1部分：参数），`cancel { call }`。 提供者→消费者:`hello`,`bound {
  hold, variant, failed? }` (1 part: the snapshot), `state { holds: [{ hold, failed? }] }`(每个列出的持有1部分),
  `failed { hold, cause }`，`result { call }`（1部分），`error { call, error }`，`gone { hold, error }`。
-**Id**是发送者选择的数字，每个链接和方向都是唯一的，在使用时从不重复使用（计数器）。
  接收器不知道的id被忽略（Q1：`result`跨越`cancel`，`state`部分跨越`release`）。
  `hold`或`call`重用live id是协议错误。
-**每个成员国一个Delta编码器**（所有者，2026-10-22，代码审查后）：快照部分为`{ [member]:
  value }` (each member's encoder restarted); a `state` part is `{ [member]: WireOp[] }`只包含
  改变了（一个派生的改变是它的`diffRevisions` ops;一个退休的单例是`[["r", initial]]`）。
-**一个失败的成员**列在携带`bound`或`state`的标头(`failed: [{ member, error }]`)中。
  失败，永远不会在部分中;消费者对该成员的副本然后失败（读取抛出错误，watch结束
  `failed`），其他人不断更新（W1）。
-**参数和结果部分**是JSON文本，后跟原始字节段：`Uint8Array`叶写成
  `{"$bytes": i}`，分段`i`在部件的头条目中的长度。 解码用`subarray`替换每个参考
  接收缓冲区的视图（没有副本）。 示例：`upload({ name: "chart.png", data: <1 MiB>, thumbs: [<2 KiB>, <512 B>]
  })` travels as header `…"parts":[{"json":74,"bytes":[1048576,2048,512]}]`',然后将JSON
  `{"name":"chart.png","data":{"$bytes":0},"thumbs":[{"$bytes":1},{"$bytes":2}]}`，则三生段。 编码使用
  仅用于模式包含`bytes()`叶的方法的`JSON.stringify`替换器（每个方法决定一次）;其他
  是普通的`JSON.stringify`。 密钥`$bytes`仅在这些方法中保留（见下文）。 状态部分是纯JSON（状态是JSON
  只）。
-**协议错误关闭链接：**一个失败模式的标头，一个无效JSON或其线操作失败的部分
  德尔塔的检查，一个在现场重复使用的id，流量之前或第二个`hello`。 这些是电线的结构检查,
  从不检查应用程序状态（状态从不验证）。
-**电线上的错误**是一个标记的联合：`{ kind: "chord", error }`（一个`ChordError`的JSON，L1）或`{ kind:
  "plugin", code, message, details? }`（开放点3）。 永远不要一个堆栈或一个原因。

## 2b.编解码器，`Message`类型和检查（所有者，2026-10-22，代码审查后）

替换第2节（`| u32 header length | header JSON | parts |`）的JSON头帧；消息类型，id,
比赛和第2节的规则留.

-**`Message`**是一个被标记的联合，定义为模式（然后是TypeBox，从模式切换开始pi-schema）（`MESSAGE`;`type Message = Static<typeof
  MESSAGE>`): `hello { protocol, incarnation }`, `hold { hold, type, version, fingerprint, params }`, `release { hold
  }`, `call { call, hold, method, args? }`, `cancel { call }`, `bound { hold, variant, members: [{ member, value }],
  failed: [{ member, error }] }`, `state { holds: [{ hold, members: [{ member, ops }], failed: [...] }] }`, `failed {
  hold, cause }`, `result { call, value? }`, `error { call, error }`, `["b", hold, variant, [[member, value]…], [[member, error]…]?]`. Values (`params`, `value`,
  `ops`,arguments)是schema中的`unknown()`。 `args` absent:没有参数的方法;`value` absent:`null`.
  可能携带字节的有效载荷由协议层标记（从其模式中每个方法决定一次）。
-**名称是索引：**`member`、`method`和`variant`是索引到**持有绑定版本的**名称,
  按变体排序。 双方都持有该版本的描述（版本和指纹在`hold`匹配）。 一个索引
  只有在其保留绑定到该版本时才有效；停止接受版本的提供程序将结束该版本的
  在其新代码提供任何服务之前（slice7构建重新加载端;结转）与`gone`（contract_mismatch）保持一致。
-**`Codec { name, encode(message): Uint8Array, decode(bytes): Message }`**，每个链接选择
  （`host.accept(link, { principal, codec? }, context)`，`host.connect(...)`，默认`binaryCodec`）;两端使用
  相同；不匹配使第一个`hello`失败（命名预期编解码器的协议错误）。 没有谈判。
  -**`binaryCodec`：**一种字节，然后这种类型的字段作为无符号变量（id，索引，计数，长度）,
    长度前缀UTF-8字符串，化身为16个原始字节，指纹为8个原始字节；值为varint
    长度加上JSON文本；字节段（有效负载标记为携带字节）作为计数，长度，原始字节，引用
    来自`{"$bytes": i}`的JSON。 没有外部长度（链接传递整个消息）。
  -**`textCodec`：**每条消息一个JSON元组，增量样式（短类型标签，位置字段，没有字段名称）:
    `["h", protocol, incarnation]`,`["H", hold, type, version, fingerprint, params]`,`["R", hold]``["c", call, hold,
    method, args?]`, `["x", call]`, `["f", hold, "t"|"b", error]`, `["s", [[hold,
    [[member, ops]…], [[member, error]…]?]…]]`, `["r", call, value?]`, `["g", hold, error]`, `["e", call,
    error]`, `gone { hold, error }`;字节段跟随元组（它们在其中的长度）。
  - `describeMessage(message)`打印任何消息可读（文本元组形式）的日志和测试。
-**谁检查什么**（第1-3层失败是关闭链接的协议错误）:

| 层 | 支票 |
| --- | --- |
| 1. 编解码器`decode` | 长度和varints适合，缓冲区完全消耗，一种已知的，严格的UTF-8，每个JSON值解析，段计数和引用有效，并且仅在带字节的有效载荷中有效 |
| 2. `MESSAGE`架构（协议层，在任何编解码器之后） | 信封：种类，id和索引是整数，列表和错误形状;不是值 |
| 3. hold的绑定版本（协议层） | 在活动期间不重复使用的id（未知id被忽略），绑定版本列表中的索引，顺序（`hello`第一，`bound`在`state`之前） |
| 4. 业主 | `params`:`checkParams`(a broken `failed`,link stays);arguments:`checkArgs`(`error { call, invalid/args }`,link stays);ops:Delta's decoder and `applyImmutable` before anything is adoption(protocol error);errors:`chordErrorFromJson`(protocol error);snapshots and results:never validated(R9) |

-**内存链接：**提供`queueMicrotask`（可移植、异步、无重入）；没有节点特定的Api。

## 3. 远程对象(§4, §5, §6)

- `host.serve(remoteContract, (params, principal, self) => ({ variant, members }))`：工厂返回的一个变种
  与该变体成员的合同。 L1的远程合同的`Implementation<C>`成为标记
  联合`{ [V in Variants]: { variant: V; members: VariantImplementation<V> } }[Variants]`(一个L1变化);一个本地
  合同仍然是它的成员。 未知变体，或所选变体的缺失或额外成员，将失败
  激活中断(成员检查,切片1).
- 身份：`(type, params key, principal key)`（L1`identityKey`）。
-**根据绑定的变体检查调用：**方法不在该变体中的调用失败
  `invalid/member`在其他任何事情之前（读者不能通过伪造消息来调用`add`）;然后L1的`checkArgs`检查
  与当前版本的参数。
-**合约匹配（R6）：**只有当`hold`的版本和指纹等于提供者的当前版本和指纹时，hold 才会绑定
  (`accepts`为切片7);否则`failed { hold, cause: broken contract_mismatch }`。
-**保持的激活**遵循提供程序上的切片2：一个损坏的故障被发送为`failed { hold, cause }`，并且是
  final（提供程序释放保持）；一个瞬态的保持作为`failed { hold, cause }`发送
  对象重试时挂起；上线发送`bound`。 提供者没有自己的保留期限：
  消费者的getter截止日期决定（它在放弃时释放持有）。 在`load`解决之前到达的保留
  等待它;一个到达，而其身份的前一个实例撕裂等待（切片2）。

## 4. 链接上的引用（§7）

- `host.get(Remote, params, ctx, { readyTimeout? })`发送`hold`并在
  `bound`。 一个`failed`与一个破碎的原因立即拒绝;一个短暂的一个被记住，而get继续等待;
  在其截止日期（或取消），get发送`release`并拒绝最后一个原因的错误（或`unavailable`
  如果没有到达）。 `self.get(Remote)`遵循切片2（R18）：它的对象等待`bound`，以及一个破碎或瞬态
  `failed`将其作为失败的依赖项失败。
- `ref.variant`是变体的名称，判别字体缩小；本地引用没有`variant`。
-**副本：**远程引用的每个状态成员都是消费者上的可监视对象，由快照和
  然后由Delta的`applyImmutable`进行操作（没有验证，没有复制）。 一个`state`消息应用为**一个批处理**
  对于消费者主机，对于它的所有持有，在任何监视帧之前，所以没有消费者看到一半的提供者提交（W1）。
- `ref.method(args, ctx)`（或不带参数的`ref.method(ctx)`）发送`call`并用其`result`解析，或
  拒绝与它的`error`。 不能在`bound`之前调用（引用还不存在）；伪造的是
  回答`error { call, not_ready }`。 主叫方的取消发送`cancel`，一次性拒绝主叫方；
  提供程序中止该调用的上下文。
-**Release**（开放点1）：`ref.release()`通过`released`拒绝通过该引用进行的挂起调用,
  发送`release`，并且提供程序中止该hold的调用和unholds（具有params的对象）的处理程序上下文
  以其最后一个引用结束，本地或远程）。 同样的规则适用于本地引用（来自切片的更改
  1-2，释放离开其挂起的调用运行）。
- `gone { hold, error }`（提供者对象结束）：引用结束（`released`，watch`ended`）及其挂起
  呼叫拒绝与错误;没有每呼叫错误被发送。
- 从一个主机对一个对象的两个引用是两个持有，每个都有自己的编码器（两个选项卡是两个客户端）。

## 5. 提供者端：每个提交每个链接一条消息（W1）

- 保持作为**同步订阅者**附加到其对象的状态成员：`Source`获取第二组
  除了watch之外，订阅者还在批次的交付中输入了`(value, ops)`；持有者被视为观看，因此暴露了
  然后在批处理中重新计算。 拍摄快照和附加发生在一个同步步骤中，因此第一个
  `state`部分完全从快照继续。
- 在一个批次中，每个触摸保持收集其成员的操作；在批次的**结束时**（一个钩子`Batch.commit`运行
  在它的传递循环之后）每个被触摸的持有将其收集的ops**一次**编码到它的部分中，并且每个链接与
  touched holds发送**one**`state`消息。 同时关闭的链接会将其丢弃。
- 对象结束的保持发送`gone`；失败的成员在下一个`state`（或`bound`）中宣布一次。

## 6. `ctx`（§8）

`ctx.principal`（标记的调用者；在主机的本地处理程序上），`ctx.incarnation`（调用主机通过链接,
自己的主机的否则，R20），`ctx.get(Type, params)`（当**处理程序**结算时释放的引用;a
`ctx.get`之后(`released`)、中止信号和遥测。

## 种族

1. A `result`穿越A `cancel`;A `call`穿越`gone`;A `state`穿越A `release`;A `bound`穿越a
   `release`（消费者忽略一个`bound`，因为它被释放）：被id（Q1）忽略。
2. 绑定保持和发送`bound`之间的提交：快照和订阅是同步的
   步。
3. `bound`之前的伪造呼叫：`error { call, not_ready }`（停车是slice3b）。
4. 提供者对象以挂起的调用结束：`gone`；使用者自己拒绝这些调用。
5. 消费者释放挂起的调用：拒绝本地`released`；提供者中止持有的调用。
6. `release`当提供程序仍在激活该保留时：unhold（可能结束对象，切片2）;`bound`是
   从未发送。
7. 一个`hold`，而它的身份的前一个实例崩溃：等待（切片2的结尾）。
8. 一个对象持有两个链接，一个链接关闭：只有该链接的持有被释放；另一个继续更新。
9. 批处理期间链接关闭：其`state`消息被丢弃；持有并调用它结束（第1节）。
10. 一个永远不会完成的握手：没有其他的东西被接受；一个克服它等待到它的最后期限。
11. 一个`ctx.get`处理程序解决后的整理：后期引用立即释放。
12. 一个失败的成员和几个持有的健康成员在一个批次：每个持有的部分携带其健康的行动，其
    头的故障。

## 基准（所有者：内存，时序和线径的轻型基准）

一个脚本`packages/chord/test/bench/links.ts`（手工运行，而不是在CI中运行）为每个编解码器打印一个表**，并排
side**（所有者：编解码器，内存和计算）;结果记录在`packages/chord/docs/benchmarks.md`中，用于
后的切片进行比较。 每个案例和编解码器：每条消息的线字节；计算（每个编码和解码时间）
消息在许多消息上，以及提交到帧的时间端到端）；内存（在编码和
解码10,000条消息，用`--expose-gc`测量，每次保持保留内存）。 以p2为模型的有效载荷:

| 个案 | 测得的 |
| --- | --- |
| 持有1,000项笔记清单；500kb文件 | 快照编码/解码时间，线字节 |
| 一个追加的项目，一个更改的字段，一个删除的项目 | 使用者上的提交到帧时间，每条消息的线字节，每次保持编码 |
| 一个流式回复：2000个小文本附加到一个条目 | 每次追加的时间和字节，总字节 |
| 1和10持有一个链接上的一个对象 | 每次保留内存（编码器和副本），每次提交的消息 |
| 带有小参数的调用；带有1MiB `bytes()`参数 | 往返，线字节（约1MiB，而不是1.33） |

## 这片带走的结转

握手中的`PROTOCOL_VERSION`；每个提交每个链接一条消息；字节作为原始段；格式错误
信封关闭链接;插件错误形状。 L5：`ctx.get`，`ctx.principal`。 在要素图中移至3b:
`host.root`，C8(`state: false`)。

## 测试

- 消息：每种往返；带字节段的部分；`$bytes`在带字节和其他地方的纯数据的方法中拒绝；每个协议错误关闭
  链接；未知id被忽略；id重用被拒绝。
- 握手：`hello`之前的流量，第二个`hello`，协议不匹配;标记的化身。
- 远程对象：每个主体的变体；每个主体密钥的标识；在绑定的变体之外的调用失败
  `invalid/member`（在电线上伪造，而不仅仅是在类型上）；参数检查；合同不匹配；无效的变体或
  成员激活失败；具有空参数的远程对象不被`load`激活。
- 校长：第1节的四个相同的主机案例。
- 参考文献：在get上水合;破碎的`failed`立即拒绝;短暂的`failed`不断等待和截止日期
  拒绝最后一个原因并释放保留；副本作为一个批处理应用一条消息（一个使用者派生两条消息
  成员永远不会看到一半提交）;calls，results，cancel，errors of both types;release拒绝挂起的调用（本地
  和远程）；`gone`。
- 每个提交一个消息：三个持有一个链接，一个消息;一个派生与它的来源;两个链接，两个消息。
- 上面的每一场比赛。
- 成本保护：每个保持部分一个编码；两侧没有验证或状态副本。
- GC：一个封闭的链接和一个释放的引用，**由测试保留**，不持有，编码器，副本或对象。
- 示例：`08-remote.ts`（两个主机，每个主体的变体），`09-calls.ts`（调用，结果，错误，取消,
  释放）。

## 与业主决定(2026-10-22)

切片3被分割为3a和3b;远程工厂返回`{ variant, members }`;`ref.variant`是判别器
（C15：没有`inVariant`/`expectVariant`;`variant`保留为成员名称）;标题现在在每个链接上检查。
释放拒绝通过释放的引用，本地和通过链接进行的调用（它们的处理程序的上下文是
中止）。 `$bytes`保留在模式具有`bytes()`叶（编码）的方法的参数和结果中
用`invalid/args`拒绝它）;在其他地方它是纯数据，因为只有带有字节段的部分才能解析引用
（业主，2026-10-22，缩小第一个决定）。 插件错误：`new PluginError(code, message, details?)`;任何其他抛出的值交叉
作为`{ kind: "plugin", code: "internal", message }`;只有代码，消息和细节交叉;同主机呼叫者获得
抛出的值；消费者重新抛出一个`PluginError`。

## 尺寸

大约1,500-2,000个源线（两个审阅者），包括L1更改和批处理的订阅者挂钩。
