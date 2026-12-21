# Slice7c:插件(spec)

状态：**准备构建**（所有者，2026-10-30：决定"切片7c的点"和"每个插件在启动和重新加载";
Fable和Opus的spec reviews，`/tmp/s7c-spec-review-{fable,opus}.md`，折入）。 7c构建`chord/plugins`：
将插件目录转换为方面的代码，每个插件加载和重新加载它们，并观察它们。 一个Chord应用程序是
自修改（所有者或Agent在插件运行时编辑插件），所以这是核心机器，而不是开发工具（没有
dev/prod拆分）。 它还将内核的`load`和`reload`更改为每个插件失败（§4）。 HTTP和workers是slice
10、网页主机和TUI切片11：7c为每个表面构建脚本，并在节点上评估它们；它的构建
结果是那些切片运送的普通数据。

在编写代码之前阅读全文：this spec;`decisions.md`(2026-10-29/30:"Slice7b's open points,as recommended",
"插件的npm依赖关系被捆绑"，"每个插件在启动和重新加载"，"切片7c的点"）;`design.md`（§3
`load`/`reload`，§16，§18，§21全文）;7b简报`slice-7b/book.md`（章节"一个插件，逐文件"，"构建
和加载"，"资产和文件"，"性能"，"来自Chord的迷你p2"）;两个规范评论;p2的
`apps/p2/src/hosts/{bundles,plugins}.ts`和`apps/p2/docs/plugin-loading.md`§4.1, §7.1, §8, §9, §14; 编码-Agent
`packages/coding-agent/src/core/package-manager.ts`（依赖安装）。 代码生活在
`packages/chord/src/node/plugins/`（仅节点：`fs`，esbuild，`vm`;内核保持可移植）,
当v2获取其入口点时导出为`./next/plugins`;直到那时测试导入源。

## 1. 磁盘上的插件

```text
plugins/notes/
  package.json        "name": the plugin's name (required, npm style); "dependencies": bundled; "peerDependencies":
                      host packages; "chord": { "external": ["better-sqlite3"] } (optional, Node facets only)
  server.ts  worker.ts  web.tsx  tui.ts      one file per facet kind the app names; default export: a facet
  contract.ts  store.ts  NoteList.tsx  notes.css  assets/…   plain files
  node_modules/       its own npm dependencies (`installDependencies`)
```

- 插件的名字是它的`package.json` `name`，从来没有目录名。 没有`package.json`的目录，或
  使用无效的名称，报告，而不是插件。
- Facet种类是应用程序的（p3中的`["server", "worker", "web", "tui"]`），每个`.ts`，`.tsx`，`.js`或`.mjs`;两个
  报告一种文件（不按扩展名选择）。 没有任何类型的插件（仅限合同）是一个
  没有方面的插件：由其他人导入，从未加载。
- 发现列出每个根一个级别深，只读`package.json`，遵循符号链接到他们的真实路径，并保持
  重复名称的第一个根的插件（另一个报告）。

## 2. 建筑物

```ts
const plugins = await discoverPlugins(["./plugins", join(dataDir, "plugins")], { kinds: KINDS }, ctx);
const built = await buildFacet(plugins[0], "worker", { hostPackages: HOST_NAMES, platform: "node" }, ctx);
// { kind: "script", plugin, facet: "worker", source, digest, inputs: [{ file, hash }], copied: [file],
//   css?: { name, text }, assets: [{ name, bytes }] }   |   { kind: "failed", plugin, facet, errors }
```

一个esbuild构建每个（插件，种类），从冷（没有保存的上下文：每个方面约10毫秒;p2测量237毫秒为25
工人方面）。 失败的构建是一个结果，而不是抛出。 结果是纯数据（字符串，字节，数组）：相同
值worker(slice10)或page(slice11)计算其运行的位置。

| 进口 | 成为 |
| --- | --- |
| 插件自己的文件 | 内联 |
| 另一个发现的插件的文件（`../sessions/contract.ts`） | 内联（一个副本），列在`copied`中；它可以只导入主机包和自己插件的文件，从不导入包（否则是构建错误）：仅合同和无副作用模块（决定4） |
| 插件的`dependencies`中的一个包 | 从它的`node_modules`内联 |
| `chord.external`中的包（节点构建） | 外部，`require`d在评估从插件的`node_modules`;浏览器构建失败 |
| 主机包(`options.hostPackages`,例如`@earendil-works/chord`,`react`,`react/jsx-runtime`,`@app/core`) | 外部，从评估时的地图 |
| `@earendil-works/chord/plugins` | 外部总是（它的`pluginFile`是每个方面，§3） |
| 一个节点内置（`node:fs`，`fs`） | 外部（节点构建）；浏览器构建失败 |
| CSS（浏览器构建） | 每个方面一个样式表（`css`） |
| 资产（`import url from "./icon.svg?url"`，`.wasm`，浏览器构建） | `assets`中的内容散列文件;导入是应用程序的`options.publicPath`下的URL |
| `import.meta.url`,`__dirname`,`__filename`,一个文字动态`import("x")`,顶层`await` | 指向`pluginFile`的构建错误（§3）;计算的`import(x)`在构建时无法看到，并且在运行时失败，通过平面的`require`命名平面 |
| 其他任何东西（基本代码的相对路径，不在`dependencies`中的包） | 命名文件和规则的生成错误 |

- 输出：`format: "cjs"`，包装`(function (require, module, exports) { … })`;TypeScript剥离，JSX自动
  (`react/jsx-runtime`);没有类型检查;缩小;内联源映射，其`sources`相对于插件的
  目录（所以脚本和它的`digest`，源的散列，在每台机器和签出都是相同的）。
- 在esbuild加载每个文件的地方捕获`inputs`（一个`onLoad`，它散列它手中的esbuild的确切字节，如p2的
  `captureBundleInputs`;图元文件没有哈希），绝对路径，用于观察程序。

## 3. 评估(节点)

```ts
const facet = evaluateFacet(built, { hostPackages: HOST, plugin });   // returns the facet, or throws its error
```

- `vm.Script`在一个稳定的文件名per(plugin,kind,digest),path-like(`/chord-plugins/@pi/notes/worker.ts`
  加上摘要），在此上下文中运行;默认导出，检查为facet（否则声明错误）。
-**它传递答案的`require`，顺序是：**主机包映射（每个值是节点的`require`会给出的值:
  一个CommonJS包的导出，一个ESM包的命名空间用`__esModule: true`包装一次，所以默认并命名
  导入两个工作）;`@earendil-works/chord/plugins`→`{ pluginFile }`绑定到这个插件的目录;
  `chord.external`包和节点通过`createRequire(join(plugin.dir, "package.json"))`构建；其他任何东西
  抛出命名方面。
-**`pluginFile(path)`**给出了插件目录内文件的绝对路径；`..`被拒绝。
-**没有模块映射，没有缓存：**一旦没有任何东西持有它们，就会收集旧的facet的闭包。 该组件将v8的
  编译缓存在创建时关闭（`v8.setFlagsFromString("--no-compilation-cache")`，每个进程一次；
  应用程序可能会通过标志本身）。
-**堆栈跟踪**（决定Q1（b））：`mapStack(error)`返回错误的堆栈，并映射插件脚本的位置
  通过它们的源映射（每个被评估的脚本一个`module.SourceMap`，在脚本被保存的时候）到`notes/worker.ts:12`;
  该应用程序的记者称之为。 没有全局（没有`Error.prepareStackTrace`，没有进程范围的源映射开关）。

## 4. 加载和重新加载，每个插件（内核更改）

决定"每个插件在启动和重新加载"更改`host.load`和`host.reload`（切片7b）和组件的
`load`/`reload`助手:

-**`host.load(facets, ctx)`**解析与`{ failed: [{ plugin, error }] }`：一个插件，其设置抛出（或即
  声明时拒绝：无效名称、两次服务的类型或注册表、主机上没有主体的远程类型或
  地址，`checkAccepts`）被遗漏并报告;其他人发布;它的消费者等待`failed { waiting }`。 `load`
  永远不要关闭插件的主机（基本代码决定其核心失败是否是致命的）。 遗漏的一个插件是
  由编辑重建后的下一次重新加载加载（它是脏的）。
-**`host.reload(facets, ctx)`**：每个插件登台。 一个插件，其新代码在暂存中失败（安装程序，一个工厂针对
  记录`self`，声明错误，`checkAccepts`）保持其加载的刻面（好像传递不变），并且
  暂存在没有新代码的情况下再次运行。 **关闭规则：**已更改的插件，其记录的请求（暂存）
  记录它们，为其现有的对象，与它们的合同版本）不会绑定（与真实的检查相同
  bind，提供程序的主机地址包括在内），因为他们需要的插件是旧的，或者因为没有人提供
  当这个重新加载的任何插件失败时命名（一个失败的新设置可能是它的服务：所有者，2026-10-30,
  "保持"），也保持老（重复直到稳定）。 报告获得`failed: [{ plugin, error }]`（与`load`相同的列表;添加的插件失败被遗漏）;提交应用其余部分。
-**组件**构建和评估每个插件：一个插件，其构建失败或其评估抛出传递给
  主机在重新加载时作为其加载的方面，并命名为`reload(facets, context, { failed })`（主机应用
  关闭规则，并在`failed`中列出它），在启动时遗漏并与主机的报告一起报告。
  `plugins.load(host, ctx)`和`plugins.reload(host, names, ctx)`保持，每个主机，每个插件加载的方面，所以
  `reload`总是传递完整的插件集（不变的插件作为相同的facet对象，删除的插件），从不传递
  重新启动未更改的插件。

## 5. 观看和推出

```ts
const plugins = createPlugins({ roots: ["./plugins"], kinds: KINDS, hostPackages: HOST, base: ["./src"] }, ctx);
plugins.state      // a JSON watchable: { dirty: ["@pi/notes"], install: ["@pi/notes"], set: false, base: false }
const next = await plugins.build(["@pi/notes"], ctx);                 // built results per (plugin, kind), plain data
await rollout([serverStep, ...workerSteps, ...clientSteps], next, ctx);   // the app's order (decision 3)
```

-**观察器**（`fs.watch`递归于根和`base`）忽略`node_modules`和`.git`。 已更改的文件标记
  肮脏的每个插件，其方面使用它（`inputs`;复制的合同弄脏每个用户）或其目录包含
  它;一个改变的`package.json`标记`install`;一个插件目录添加或删除集`set`（发现再次运行
  在下一次构建时）;`base`下的文件设置`base`（应用程序重新启动其主机;Chord什么都不重新启动）。 一个变化
  在构建期间保持其标记。 如果观察者无法观看（系统的限制），它会报告一次，然后应用程序构建
  随叫随到。 它标志着，永远不适用。
-**`installDependencies(plugin, ctx)`**:`npm install --omit=dev --legacy-peer-deps --ignore-scripts --no-audit
  --no-fund` in the plugin's real directory, the command overridable (decision 3); it clears `install`。
-**`rollout(steps, built, ctx)`**：每一步都是`{ name, kinds, reload(built, ctx) }`，返回主机的报告;
  步骤按顺序运行；步骤的`reload`评估其主机运行的类型的方面（过程中的步骤通过
  组件的每主机状态§4；远程状态slice10/11获取构建的数据）。 它停在一个拒绝的步骤
  （主机关闭，中止）;保持插件不会阻止它。 标记清楚的插件应用在每个步骤;一个插件保留
  在任何主机保持脏。

## 6. 不在7c

从npm或git安装插件（p2§8），具有信任和快照的项目插件（设计§26#14），每个基本包
面，在浏览器中进行评估（slice11），将构建的脚本运送到worker和页面（slice10,11），静态检查
超越§2规则的跨插件导入。

## 7. 测试，例子，成本

- 每个源文件一个测试文件；`test/node/fixtures/plugins/`下的夹具插件。 发现（名称、重复项,
  缺少或无效的`package.json`，一种两个文件，仅合同插件，符号链接）；构建（§2的每一行
  表，失败作为结果，相对源映射和跨两个检出路径的稳定摘要，输入散列在
  加载）；评估（主机包作为主机的实例：跨插件的`instanceof ChordError`；默认和命名
  导入ESM和CommonJS主机包;`pluginFile`及其`..`拒绝;一个导入时间抛出;一个非facet
  导出）；`mapStack`命名插件文件和行；每个插件在启动和重新加载（§4：失败的安装，工厂,
  声明、构建、评估；提供者和消费者的关闭规则一起改变；报告的`failed`
  和`failed`;`load`从不关闭主机）;观察器（来自输入和目录的脏标记，`install`，`set`,
  `base`，构建期间的更改，`node_modules`忽略）;`rollout`（顺序，在拒绝步骤停止，标记）。
-**GC：**200重新加载已评估的插件方面：收集旧的闭包，预热后堆平。
-**端到端：**一个服务器和一个工作者（内存链接）加载插件目录，一个在磁盘上编辑的插件，构建和
  推出（服务器，然后是工作人员），一个持有者看到一个框架;一个损坏的编辑在两个主机上保持旧并报告。
- 例子（业主，2026-10-30：全复盖，每个文件夹`NN-topic/`与主机在`main.ts`和真正的插件
  `plugins/`下的目录）：`35-plugins`（加载，编辑，构建，推出），`36-plugin-failures`（启动时每个插件
  和重新加载，关闭规则，提交后中止），`37-plugin-imports`（复制的合同，依赖关系,
  `chord.external`，主机包，`pluginFile`，拒绝），`38-watch-and-rollout`（添加的标记，插件和
  移除，停止推出），`39-browser-build`（CSS，资产，构建的结果为纯数据）。 基准测试（`benchmarks.md`）：20插件集的冷构建，一个方面的重建,
  每个方面的评估，100次重新加载后堆。
