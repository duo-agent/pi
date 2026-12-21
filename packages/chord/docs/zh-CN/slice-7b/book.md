---
title: 切片7b：在运行的Chord应用程序中重新加载插件
cover: 切片7b/重新加载
kicker: 设计简介·Chordv2*切片7b·2026-10-29
subtitle: 插件是什么，它是如何构建和加载的，迷你p2是如何从Chord组装的，以及当插件的代码在一个主机上或跨多个主机上更改时会发生什么
stats:
  - 4 | 在一台主机上重新加载的步骤
  - 3 | 活物体的命运
  - 26 | 从切片3a到7a的结转物品
  - 11 ms | 编辑后重建一个方面
  - 6 | 决定公开
note: |
  Slice7b规范之前的简要说明，由`design.md`§21的重新设计会议编写，依赖模型
  （`dependencies/model.md`，在pi `339847eb1`中为7a决定并构建），`slices.md`中的结转和代码在
  `339847eb1`。 标记：**决定**点引用决定;**打开**点是所有者的，并附有建议。
colophon: 切片7b简报·2026-10-29*Chordv2
---

# 开始之前{.preface}

Mario在会话打开时编辑notes插件：新方法，文档中的重命名字段，第二个状态
成员。 他按下重新加载。 服务器、会话的工作程序和两个浏览器选项卡运行旧的notes代码；
其次，它们都应该运行新的，注释，打开的视图和正在运行的导出作业完好无损，并且没有
重新启动单个进程。

今天，ChordV2可以做任何事情：对象、跨主机的引用、存储、作业、注册表和自
7a一个依赖关系模型，其中缺少的提供者是等待，而不是错误。 它还不能做的是更改代码。 `load`
每个主机运行一次（`host.ts`："加载每个主机运行一次"）。 切片7b在一个主机上和跨主机上添加重新加载。

## 要知道的八件事

:::findings
1. **重新加载是每个主机的事务。**加载bundle，暂存新声明，以原子方式提交，然后让
   每个对象都跟随;提交之前的任何代码错误都将主机完全留在其旧代码上。
2. **一个活的物体有三个命运。**纯对象交换到位;具有本机的对象排水并重新启动;a的对象
   删除类型结束，他们的持有者等待。
3. **旧的电话在旧的代码上完成。**一个纯交换保持正在运行的调用的旧句柄有效，直到它们解决；只有新的
   调用看到新代码。
4. **版本是提供商的业务。**提供者通过`accepts`接受年长的消费者；
   不适合等待(7a)，则不结束。
5. **7a已经决定了大部分困难的部分。**删除、删除的版本和安装将被
   发布;重新加载的提交就是这样的发布。
6. **插件是一个目录，每个表面有一个`package.json`和一个文件。**每个方面单独捆绑;主机
   包被传入，从不复制;整个插件集在几百毫秒内构建。
7. **Chord应该运送应用程序包**（建议）：加载器，HTTP，工作者，web，TUI和dev重新加载为可选
   组件，所以一个迷你p2就是一页代码。
8. **六点是开放的：**重新加载API，跨主机的推出，跨交换的`writable`，安装
   看门狗，装载机所在的位置，以及应用程序套件。
:::

## 贯穿始终的单词

A**reload**更改一个主机上一个或多个插件的代码。 一个**facet**是一个插件的代码为一个主机类型;一个
**bundle**是facet的构建JavaScript。 **舞台**根据录音运行新的方面和工厂
`self`没有激活任何东西。 **Commit**立即将主机切换到新代码，并且是**发布**
在7a的意义上。 **Pure**对象在其旧代码或新代码中没有本机（`self.open`）。 A**rollout**是重新加载
在每个主机上设置相同的代码，服务器第一。

# 插件，逐文件{#plugin lede="What a plugin looks like on disk, and what each file is for."}

插件是一个目录。 它的名字是它的`package.json`名称;它的代码是每个主机类型的一个文件，它运行在一个
**facet**;其他一切都是facets导入的普通打字稿。 这是p2今天的布局（`apps/p2/plugins/*`）,
加上加载器D需要的`package.json`（p2的`plugin-loading.md`§8;p2的内置插件还没有，并且是
由他们的目录命名）。

```text
plugins/notes/
  package.json        name = the plugin's name; peerDependencies = host packages; dependencies = bundled npm deps
  contract.ts         the plugin's object types and registries (shared by its facets and by other plugins)
  server.ts           facet for the server     (default export: defineFacet(...))
  worker.ts           facet for session workers
  web.tsx             facet for browser tabs
  tui.ts              facet for the TUI
  store.ts            plain modules the facets import
  NoteList.tsx
  notes.css
  assets/
    template.md       files the plugin ships (read at runtime, or offered for download)
    icon.svg
  skills/notes/SKILL.md   optional resources (p2 §4.4)
```

```json
{
  "name": "@pi/notes",
  "version": "1.4.0",
  "type": "module",
  "peerDependencies": {
    "@earendil-works/chord": "^2",
    "@earendil-works/pi-durable": "^1",
    "react": "^19"
  },
  "dependencies": {
    "marked": "16.4.1"
  }
}
```

-**`name`**标识插件无处不在：它的方面，它的注册表贡献，诊断，重新加载。
-**`peerDependencies`**是**主机包**：正在运行的应用程序提供它们，每个进程一个实例（一个Chord,
  一个React;`instanceof ChordError`和React钩子只能这样工作）。 捆绑器从不复制它们。
-**`dependencies`**是插件自己的npm包（`marked`）：安装到插件的`node_modules`中
  `--ignore-scripts`并捆绑到导入它们的每个方面。 **决定**(业主,2026-10-29):由
  默认值；在节点上，插件可以通过一个明确的列表将命名包保留在外部`"chord": { "external":
  ["better-sqlite3"] }`. Server and worker facets then load them from the plugin's `node_modules` with `createRequire`,
  当pi1.0加载扩展依赖项时，本机插件包括在内；它们留在节点的模块缓存中，直到进程结束
  结束，因此新版本在重新启动后生效。 导入一个的浏览器或TUI方面无法构建。
-**不需要`tsconfig.json`。**捆绑器剥离类型，不进行类型检查；JSX是用
  自动反应运行时,加载器的固定设置. 一个插件可以为它的编辑器保留一个`tsconfig.json`。
  `tsc --noEmit`（SDK提供一个扩展）;加载器忽略它。

Facet仅声明（模型第三章）：它服务于对象类型，服务或贡献于注册表，以及
什么也不返回。

```ts
// plugins/notes/contract.ts
import { defineRegistry, local, remote, str, obj, arr, method } from "@earendil-works/chord";
import { Session } from "@app/core";                        // the app's host kinds, a host package
export const NoteStore = local("notes.store", { version: 1, params: {}, members: { /* … */ } });
export const Notes = remote("notes", {
  version: 2,
  params: { session: str() },
  hostAddress: ({ session }) => Session({ id: session }),
  variants: { editor: { state: { list: arr(obj({ id: str(), text: str() })) }, methods: { add: method(obj({ text: str() })) } } },
});

// plugins/notes/worker.ts
import { defineFacet } from "@app/core";                    // bound to the app's principal type
import { NoteStore, Notes } from "./contract.ts";
import { serveStore } from "./store.ts";
export default defineFacet((host) => {
  host.serve(NoteStore, serveStore);
  host.serve(Notes, ({ session }, principal, self) => { /* … */ });
});

// plugins/notes/web.tsx
import { defineFacet } from "@app/core";
import { NoteList } from "./NoteList.tsx";                  // a React component, bundled
import "./notes.css";                                       // bundled into the facet's stylesheet
export default defineFacet((host, self) => {
  self.contribute(Panels, { notes: NoteList });             // the app's UI registry
});
```

# 构建和加载{#loading lede="How the bundler knows what to pull in, and how the code gets into a running process."}

每个方面都是建立在自己的，作为一个脚本。 捆绑器从facet文件开始，并遵循其导入:

| 进口 | 成为 |
| --- | --- |
| 插件自己的文件（`./store.ts`，`./NoteList.tsx`） | 内联到平面的脚本中 |
| 另一个插件的合同（`../sessions/contract.ts`，或`@pi/sessions/contract`的安装包） | 内联：一个副本，所以一个插件携带它所构建的契约版本（`accepts`需要）；只有契约和无副作用的模块可以跨插件导入 |
| `dependencies`(`marked`)中的npm包 | 内联，从插件自己的`node_modules`解析 |
| `chord.external`中列出的npm包（仅限节点平面） | 外部：`require`d从插件自己的`node_modules`在评估 |
| 一个主机包(`@earendil-works/chord`,`react`,`@app/core`,...) | **external**：脚本的参数，加载时主机的实例 |
| 内建的节点(`node:fs`) | 外部，通过`require`加载器传递（仅服务器和工作器方面;导入一个的web方面无法构建） |
| CSS(`import "./notes.css"`) | 每个web方面收集到一个样式表中 |
| 按URL排列的资产(`import iconUrl from "./assets/icon.svg?url"`) | 应用程序提供的内容哈希文件；导入是其URL |

构建的脚本是其主机包的函数。 这就是loader D的全部技巧：没有模块映射，没有
Chord的第二个副本，而旧版本一旦没有任何东西持有它的闭包，就会被垃圾收集。

```js
// what the bundler emits for plugins/notes/worker.ts (simplified)
(function (require, __files) {
  const { defineFacet } = require("@app/core");             // the host's instance
  const { local, remote, str } = require("@earendil-works/chord");
  const { marked } = /* marked's code, inlined */;
  /* contract.ts, store.ts, inlined */
  return defineFacet((host) => { /* … */ });
})
```

```ts
// the loader (proposed @earendil-works/chord/loader), Node side
import { buildFacet, evaluateFacet } from "@earendil-works/chord/loader";

const HOST_PACKAGES = {                                     // the app's base bundle exports these
  "@earendil-works/chord": chord, "@earendil-works/pi-durable": durable,
  "@app/core": core, react, "react/jsx-runtime": jsxRuntime,
};
const script = await buildFacet({ plugin: "/data/plugins/notes", facet: "worker.ts", hostPackages: Object.keys(HOST_PACKAGES), platform: "node" });
const facet = evaluateFacet(script, { hostPackages: HOST_PACKAGES, require: createRequire(import.meta.url), dir: "/data/plugins/notes" });
await host.reload([{ name: "@pi/notes", facet }], ctx);    // or host.load the first time
```

- `buildFacet`是esbuild与：小平面作为入口，主机包和`node:*`外部，`format: "cjs"`包装
  正如上面的函数，minified，一个`onResolve`，它拒绝插件之外的任何东西，它的`node_modules`，一个
  另一个插件或主机包的合同。 它返回脚本，其内容哈希和esbuild的图元文件（
  dev循环知道一个方面使用了哪些文件）。
- `evaluateFacet`运行脚本与`vm.Script`和一个稳定的文件名每（平面，哈希）在节点上，或作为一个经典
  浏览器中的`<script>`（页面通过哈希获取脚本及其样式表，永久缓存）。
-**导入插件不能使用：**动态`import()`（在构建时解析，或者根本不解析），顶级`await`（一个方面是一个
  同步声明），`require`的任何东西，但builtins。

:::review | Open 5: where the loader lives
(a)Chord,`chord/loader`(discovery,`buildFacet`,`evaluateFacet`,`pluginFile`),app选择其主机
包；（b）Chord只知道`host.reload(facets)`和应用程序捆绑和评估。 推荐：（a）;内核
保持自由，Durable对象（没有`eval`）像以前一样静态地组成。
:::

# 资产和文件{#assets lede="Files a plugin ships: bundled into the browser, read at runtime, or offered for download."}

一个插件有不是代码的文件。 他们分为三种情况。

**1. 通过web facet导入。**CSS，图像，wasm。 捆绑器将它们作为facet旁边的内容散列文件发出
脚本，并且导入评估到他们的URL。 该应用程序在一个路径下提供捆绑包的文件;p2正是这样做的
今天对于终端的wasm(`plugins/terminals/Terminal.tsx``import ghosttyWasm from
"../../vendor/ghostty/ghostty-vt.wasm?url"`, served under `/__p2_web/`')。

```tsx
import iconUrl from "./assets/icon.svg?url";
export const NoteIcon = () => <img src={iconUrl} alt="" />;
```

**2. 在运行时由服务器或worker facet读取。**模板，本机的wasm模块，本机运行的脚本。 A
捆绑脚本没有有意义的`import.meta.url`（今天的`plugins/terminals/main.ts`读取它的wasm与
`new URL("../../vendor/…", import.meta.url)`)。 加载器传递插件的目录，助手解析路径
里面，拒绝`..`出来:

```ts
// plugins/notes/worker.ts
import { pluginFile } from "@earendil-works/chord/loader";   // reads the directory the loader passed
const template = await readFile(pluginFile("assets/template.md"), "utf8");
```

**3. 提供通过HTTP下载。**插件为应用程序的HTTP注册表提供一个路由；处理程序打开
文件通过同一个帮助程序和流它，与插件自己的授权:

```ts
// plugins/notes/server.ts
export default defineFacet((host, self) => {
  self.contribute(Http, {
    routes: {
      "GET /notes/template.md": async (request, ctx) => {
        if (ctx.principal.kind !== "owner") return { kind: "error", status: 403 };
        const path = pluginFile("assets/template.md");
        const { size } = await stat(path);
        return { kind: "bytes", name: "template.md", mime: "text/markdown", size, read: (offset, length) => readRange(path, offset, length) };
      },
    },
  });
});
```

所以是的：一个插件可以提供它的文件供下载，因为加载器告诉它它的位置。 每个方面只看到它的
自己的插件的目录;没有什么给它另一个插件的文件。

# HTTP {#http lede="What Chord provides, what p2 has, and what p3 needs."}

**Chord v2今天没有HTTP服务器。**设计§23设计一个（`@earendil-works/chord/http`）并将其推迟到
"内核修复和第一个真正的证明"已经完成。 p2的HTTP是自己的，大约30行helper加上服务器主机:

```ts
// apps/p2/src/runtime/server.ts (p2 at the time, on Chord v1)
export const Routes = defineRegistry<RouteHandler>("p2.routes", { conflict: "error" });        // "METHOD /path" → handler
export const Upgrades = defineRegistry<UpgradeHandler>("p2.upgrades", { conflict: "error" });   // WebSocket upgrades
export const RequestResolvers = defineRegistry<RequestResolver>("p2.request-resolvers", { conflict: "error" });
type RouteHandler = (request: IncomingMessage, response: ServerResponse, access: RequestAccess, ctx: Ctx) => void | Promise<void>;
```

插件提供了写入节点`ServerResponse`本身的处理程序；文件插件实现了范围,
手动下载标题和预览（`plugins/files/server.ts`）。

设计的组件（§23）用描述替换原始响应，因此每个插件都获得范围（206/416），`HEAD`,
安全的下载头，流和中止从一个地方断开:

```ts
export const Http = defineRegistry<HttpContribution, Router>("chord.http", { version: 1 });
type HttpContribution = { routes?: Record<string, Route>; wraps?: Wrap[] };
type Route = (req: HttpRequest, ctx: Ctx) => Promise<HttpResponse>;   // ctx.principal: the request's principal
type HttpResponse =
  | { kind: "json"; value: JsonValue } | { kind: "page"; title: string; body: string }
  | { kind: "bytes"; name: string; mime: string; size: number; read(offset: number, length: number): Promise<Uint8Array> }
  | { kind: "redirect"; to: string } | { kind: "error"; status: number };
```

- 由`keyedEntries`撰写的路由：重复模式是报告的冲突，第一个由插件名称获胜。
- 包装（中间件）在所有者定义的阶段运行（`observe`，`headers`，`transform`），默认情况下只围绕它们的
  拥有插件的路由。
- 请求解析器（发送请求：cookie，loopback，relay）是钩子;终端的WebSocket字节通道是
  一个单独的组件。

# 性能{#perf lede="Measured on slayer, Node 24, esbuild from the repo, p2's plugins as they are."}

用上面的加载器d设置构建（每个方面单独，主机包和`apps/p2/src`外部，缩小），
p2的真正插件:

| 测量;测量 | 结果 |
| --- | --- |
| 所有25个工人方面，每个一个脚本，冷 | 237ms，共294KB，最大`models/worker.ts`35KB |
| 所有20个服务器方面，冷 | 167毫秒,236KB |
| 所有17个网面，冷 | 144ms，912KB，其中688KB是终端的wasm |
| 编辑后重建的一个方面（esbuild上下文，温暖） | 11毫秒 |
| 编译和评估所有25个worker脚本（`vm.Script`） | 23毫秒 |
| 工人产卵准备，p2今天（TypeScript通过源解析器，`nodeLoader`） | 549ms（p2的测量，`plugin-loading.md`§14.1） |
| 每个worker插件集一个bundle也是如此 | 218毫秒 |
| 通过ESM（模型B）为每个插件添加一个脚本 | 254ms;d预计在其附近 |

插件很小;时间进入主机包和运行时（worker加载时间的85％，p2§14.1）,
每个进程加载一次基包。 一个插件的重新加载花费一个重建（大约11毫秒温暖）和一个
评估（每个方面约1ms），然后Chord的重新加载。 内存警告是V8的编译缓存：每个不同的
编译后的脚本会保持缓存状态，因此脚本会获得一个稳定的名称（facet，hash），并且重新加载到位的主机使用
缓存关闭（每100次重新加载+0.1MiB而不是+5.6MiB，p2的测量）。

# 来自Chord的迷你p2{#kit lede="The owner: building a small p2 with a web and a TUI surface and plugins should be trivial from Chord; optional components should come out of the box."}

p2在`apps/p2/src/hosts`及其运行时中有大约10,700行主机代码：服务器的HTTP和WebSocket
入口、工作程序主管、插件发现、web和TUI捆绑包、web shell、tui沙盒和启动器,
的重新加载控件。 几乎没有一个是p2特异性的。 建议：Chord将其作为可选组件，每个
子路径一个应用程序只有在需要的时候才会导入，在Chord的内核中没有一个。

## 会是什么样子

```ts
// server.ts: a whole app with plugins, a web and a TUI surface
import { createHost } from "@earendil-works/chord";
import { discoverPlugins, pluginLoader } from "@earendil-works/chord/loader";
import { httpServer } from "@earendil-works/chord/http";
import { workerRoute } from "@earendil-works/chord/workers";
import { webSurface } from "@earendil-works/chord/web";
import { tuiSurface } from "@earendil-works/chord/tui";
import { devReload } from "@earendil-works/chord/dev";
import { Server, Session, core } from "./core.ts";              // the app's base code: host kinds, principals, core facet

const plugins = await discoverPlugins(["./plugins", join(dataDir, "plugins")]);
const loader = pluginLoader({ hostPackages: core.hostPackages });

const server = createHost<P>({ address: Server(), principal: { kind: "server" }, onError });
server.route(Session, workerRoute({ entry: "./worker.ts", idleMs: 300_000, authorize: core.authorize }), ctx);
await server.load([core.serverFacet, ...(await loader.facets(plugins, "server"))], ctx);

const http = httpServer(server, { port: 4321, authenticate: core.authenticate });   // routes from the Http registry
http.surface(webSurface({ loader, plugins, shell: core.webShell }));                  // /: the page, its bundle, its socket
http.surface(tuiSurface({ loader, plugins }));                                        // the TUI launcher's bundle and socket
devReload({ server, loader, plugins, watch: true });                                 // a changed plugin reloads everywhere
```

```ts
// worker.ts
import { workerMain } from "@earendil-works/chord/workers";
await workerMain(async ({ address, init, parent }) => {
  const worker = createHost<P>({ address, principal: { kind: "worker", session: init.id }, onError });
  worker.connect(parent, { principal: { kind: "server" }, trusted: true }, ctx);
  await worker.load([core.workerFacet(init), ...(await loader.facets(init.plugins, "worker"))], ctx);
  return worker;
});
```

```tsx
// core.ts, the web shell: the app decides the layout; plugins fill registries
export const Panels = defineRegistry<Record<string, ComponentType>, Panel[]>("app.panels", { version: 1 });
export const webShell = ({ host }: ShellProps) => {
  const panels = useRegistry(host, Panels);                     // from chord/web: a hook over a registry value
  return <Tabs>{panels.map((p) => <p.component key={p.name} />)}</Tabs>;
};
```

一个插件就是第一章所展示的：一个目录，一个`package.json`，一个为类型服务并为
应用程序的注册表（`Http`，`Panels`，TUI命令列表）。

## 组件

| 子路径 | 它的作用 | 在p2中替换 |
| --- | --- | --- |
| `chord/loader` | `discoverPlugins`（目录列表，`package.json`名称，没有解析），`buildFacet`（esbuild，主机包外部），`evaluateFacet`（节点`vm`，浏览器`<script>`），`pluginFile`，npm/git安装`--ignore-scripts` | `src/hosts/plugins.ts`,`bundles.ts`,源解析器,`nodeLoader` |
| `chord/http` | 节点HTTP服务器，`Http`注册表（路由，包装，请求解析器，响应作为描述：范围，下载，`HEAD`），WebSocket条目调用`host.accept` | `src/hosts/server.ts`(HTTP部分),`runtime/http.ts`,`Routes`,`Upgrades`,`RequestResolvers` |
| `chord/workers` | `workerRoute`(fork a worker per address,IPC link,start message,idle stop from `host.activity`,crash restart with backoff),`workerMain`(子端) | `SessionHosts`在`runtime/server.ts`，`hosts/worker.ts` |
| `chord/web` | 页面主机（通过重新连接通过WebSocket连接，从其脚本加载web facets，React提供程序和钩子：`useObject` over `host.hold`，`useRegistry`，`useWatch`），通过哈希服务bundle，重新加载新的清单 | `hosts/web/*`, `runtime/web.tsx`, `src/web/reconnect.ts` |
| `chord/tui` | TUI启动器和沙箱（pi-tui，捆绑下载，启动器套接字上的链接），插槽和命令作为注册表 | `hosts/tui-*.ts`, `runtime/tui.ts` |
| `chord/dev` | 源观察器标记插件脏，重新加载控件（每个主机上的`reload(plugins)`顺序：服务器，工人，然后是页面和TUI的清单凹凸） | `performReload`中的`hosts/server.ts`，开发协议 |

每个都是在Chord的公共API之上的普通代码：内核中没有任何东西依赖于它，一个Durable对象部署
不使用任何一个，应用程序可以替换任何一个（它自己的HTTP服务器，它自己的shell）。 React是web的主机包
组件，tui组件的pi-tui;没有它们的应用程序永远不会导入它们。

## 什么是应用程序的

主体类型和身份验证；主机类型（`Server`、`Session`）以及worker的启动消息所包含的内容;
核心方面和核心对象（目录、Harness）；web shell的布局和TUI的外观；哪些注册插件
贡献超越`Http`。 这大致是p3的基本代码应该是：几百行，而不是一万行。

:::review | Open 6: the app kit
(a)Chord将这六个组件作为`@earendil-works/chord`的可选子路径，按照以下顺序构建：`loader`
和`dev`与7b（reload需要它们），`http`和`workers`接下来（p3首先需要它们），`web`和`tui`之后（解除
从p2的代码，今天工作）。 （b）Chord只运送`loader`;其余是p3的基本代码。 建议:(a),作为
所有者要求;每个组件都有自己的slice规范和审查，在7b之后和slice9之前或与p3的基础一起。
:::

# 一台主机重装{#host lede="Four steps, all or nothing up to the commit."}

设计§21固定形状。 **决定。**

```text
1. load      the new bundles; an import or syntax error rejects
2. staging   facet setups and every live object's new factory run with a recording `self`
             (declarations only, nothing activated); any throw rejects
3. commit    the host switches to the new code atomically: a publication (7a)
4. after     each object follows its fate (chapter II)
```

回滚是每个主机的全部或全部，并且仅适用于代码错误：导入错误，抛出设置或工厂。 失败了
`open`、提交后的注册表冲突或 `migrate` 故障是单个对象的运行时状态，绝不是
回滚的理由。 主机处于修订版R或R−1，从不介于两者之间。

Staging根据记录`self`运行工厂，因为工厂只声明：它返回成员和调用
`self.state`，`self.get`，`self.open`等等，并且录音告诉Chord发生了什么变化（一个新的依赖，一个native
添加或删除，一个成员消失）之前发生任何事情。

:::sequence animate | A reload of the notes plugin on the worker. Nothing is visible to callers until the commit.
actor app "base code" "reload control"
actor host "worker W" ""
actor objs "notes objects" "live"
app -> host: reload([notes v2], ctx)
host -> host: load bundles
host -> host: staging: setups + new factories (recording self)
host => host: commit: types, registries, contributions swapped; publication
host => objs: each follows its fate
objs --> app: resolved: { reloaded, restarted, ended, failed }
:::

:::review | Open 1: the API
今天一台主机有`load(facets, ctx)`，一次。 建议：`host.reload(facets, ctx)`与插件的新方面（由
plugin name:added,changed;a plugin missing from the list is removed),用每个对象的报告解析
做了，拒绝了代码错误，没有任何改变。 `load`保持第一个呼叫。 备选方案：一个
可能再次调用的`host.load`。 推荐：单独的`reload`，因为它的结果不同（一个报告，而不是一个
barrier)并且其回滚规则不适用于第一个负载(一个抛出的第一个设置关闭主机)。
:::

# 三种命运{#fates lede="What happens to each live object at the commit."}

提交比较每个活动对象的旧声明和新声明。 **决定**(设计§21,业主2026-10-26,
依赖模型）。

| 对象 | 命运 | 电话 | 文件、工作 |
| --- | --- | --- | --- |
| 纯，新旧（无`self.open`） | **交换到位**：新的方法，派生和例程;保留引用，创建新的 | 运行的调用在旧句柄上完成；新调用看到新代码 | 留下来 |
| 有土着人，不管是旧的还是新的 | **重新启动**：新呼叫停泊，运行呼叫排水（`closeTimeout`），土着关闭（`reload`），新工厂运行，土着重新打开 | 重新启动期间停车 | stay;running job runs end `aborted { reload }`,`finish` runs on new code |
| 它的类型消失了 | **结束**：本地关闭（`end`），呼叫者拒绝，处理者流失 | 被拒绝 | 记忆消失了；坚持呆到退休 |
| 缺少一个新的依赖项（上述任何一个） | **停泊**（决定4）：大门关闭，`failed { waiting }` | 拒绝 | 留下来 |

```ts
// notes v1                                     // notes v2: pure, swapped in place
host.serve(NoteStore, (_, self) => {           host.serve(NoteStore, (_, self) => {
  const notes = self.state(Notes);               const notes = self.state(Notes);      // same document, v2 migrates it
  return {                                       const count = self.derive([notes], ([n]) => n.list.length);
    notes,                                       return {
    add: (a, ctx) => self.tx(…, ctx),              notes, count,                       // a new exposed member
  };                                               add: (a, ctx) => self.tx(…, ctx),
});                                                rename: (a, ctx) => self.tx(…, ctx), // a new method
                                                 };
                                               });
```

命运附带的规则，所有**决定**:

-**R15，旧代码和迁移的文档：**一个旧的调用，触及一个版本罗斯抛出一次的文档；
  文档保持不变；调用不会被重新发送。
-**派生**没有名称：公开的派生由其成员名称匹配，内部派生被重建。
-**例程**移交每个对象：旧的被中止，新的开始，一旦旧的调用完成，有界
  通过`closeTimeout`;调用不等待它。
-**实例id：**重新启动的对象获得一个新的实例id（旧的激活链不能与之匹配）；交换的实例id
  留着吧。
-**重新加载插件的损坏对象**重试，如`ref.retry()`所做的那样。
-**重新加载插件的停放对象**在一次切换中被新工厂的尝试所取代：新请求
  在旧的被释放之前绑定（移除的机构7a回到这里）。
-**内存文档**通过其定义的`migrate`（6a构建了版本检查）在重新加载时迁移。

:::review | Open 2: a `writable` across a pure swap
纯交换运行新工厂，因此`self.writable(initial)`在其初始值处创建一个新的可写入。 一个对象，
通过可写入贡献MCP的工具列表，然后贡献一个空列表，直到其重新启动的例程再次设置它:
工具消失了一会儿。 选项：（a）接受它（例程在一次调用中重新填充它）;（b）保留可写的
当新工厂在同一位置声明可写时，跨交换的值（因为成员通过名称匹配）。
推荐：（a）;可写入没有名称，位置匹配将是Chord中的第一个位置规则。
:::

# 重新加载{#consumers lede="Holds, versions and old calls; 7a decided that nothing is ended for a code change."}的消费者

另一个主机上的引用指向其代码可能在其下更改的对象。 **决定**（设计§21，§22和
依赖模型）:

| 提供者的重新加载 | 消费者的持有 | 它看到了 |
| --- | --- | --- |
| 仍然接受持有的版本，对象交换 | 保持；通过版本的映射重新订阅 | 每个更改成员一个`[["r", value]]` |
| 仍然接受它，对象重新启动 | 保存着 | `loading`，然后一个新鲜的`bound` |
| 停止接受版本 | 未绑定`version` | `failed { waiting }`;如果以后的重新加载接受它，它会再次绑定 |
| 删除类型 | 未绑定`not_served` | `failed { waiting }`;当类型回来时它再次绑定 |

提供者通过`accepts`接受旧的消费者，与提供者一起编写一次，从不在共享合同中
(Q10):

```ts
export const NotesV2 = evolve(NotesV1, (e) => e.state("editor", "notes", arr(NoteV2)).args("add", NoteV2));

host.serve(NotesV2, factory, {
  accepts: {
    1: {
      state: { editor: { notes: (current) => current.map(toV1) } },   // what a v1 tab sees, as a diff per commit
      methods: { add: { args: (old) => toV2(old) } },                 // a v1 tab's call, mapped forward
    },
  },
});
```

-**旧版本调用：**`checkArgs`返回`{ kind: "method", args, result? }`或`{ kind: "call", args, call }`;Chord
  运行处理程序或提供程序的替换并将结果映射回来（L1构建了检查;7b调用它）。
-**适配绑定获取差异：**Chord保留每个绑定的最后一个适配值并发送`diffRevisions`，所以一个旧的
  tab从不接收每个提交的整个状态。
-**在电线上**（7b的7a模型的一半）：绑定持有的`failed`解除绑定;提供者丢弃其未发送
  挂起的工作，并保持已经发送的消息的ack插槽；一个自己的代码移动到新版本的消费者
  释放它的旧持有并制造一个新的持有。
-**消费者重新加载自己**从新工厂获取新的请求；移交在释放
  老。

今天`host.serve`用一个空的接受表（`host.ts`：`bindProvider(contract, {})`）绑定每个提供者；7b通过
提供商的表。 小和**决定**在形状（Q10，`bindProvider`）;选项的地方是`host.serve(Type,
factory, { accepts, linger })`。

# 跨重新加载{#jobs lede="Runs belong to the object; their versions are mapped forward."}的作业

**决定**（设计§15，所有者2026-10-24和2026-10-26）:

```ts
const ExportJob = defineJob("notes.export", {
  version: 2,
  args: obj({ format: oneOf("md", "html") }),
  result: obj({ path: str() }),
  accepts: { 1: { args: (old) => ({ format: "md" }), result: (old) => ({ path: old.file }) } },
});
```

- 在旧版本上开始的运行通过纯交换完成其旧代码;`finish`和`running`查看其args
  结果映射向前，每次运行一次。
- 没有适配器，或运行较新版本（回滚），运行是`blocked { version }`，直到重新加载
  带来匹配的代码；每次重新加载时都会重试阻塞的运行。 版本更改不会中止或丢弃任何内容。
- 本机重新启动中止运行运行（`aborted { reload }`），`finish`在新代码上运行。
- 新代码不再声明的作业：它的运行是`blocked { version }`（同一个系列），直到重新加载
  再次声明，否则他们被中止。
- 另一个版本的持久运行或指纹保持阻塞与他们的记录存储，通过重新加载解决
  这带来了他们的版本。

# 跨重新加载{#registries lede="A provider and its contributions are swapped in one batch."}的注册表

**决定**（切片8§6，设计§17）：提交替换插件的贡献和注册表的提供者在一个
批处理；暂存不构成任何内容（D1）。 该记录通过插件和对象保留提供者，facet贡献
由对象分开的贡献，所以一个插件的重新加载完全替换它的部分（今天的`RegistryRecord.serve`
拒绝第二次发球）。 跨提供商重新加载的旧读者遵循其新的`accepts[old].value`。 一个读者
等待(7a)新提供程序不再提供其版本时。 `retryOn`watch由新工厂重新申报。

# 跨主机{#rollout lede="The same reload on every host, in an order that cannot deadlock."}

**决定**（设计§21和依赖模型）：修订版是完整的代码集;服务器首先安装,
然后是工人，然后是客户端；安装是每个主机序列化的；启动或重新连接的主机安装当前的
修订优先；修订带有代码集摘要，因此未更改的服务器重新启动不会重新安装任何内容；安装
永远不要等待激活（逆序推出会死锁）；每个主机只知道自己的安装：而它
安装，持有不适合其运行代码等待`installing`，当安装结束时重新评估；
自己的安装被拒绝失败了自己的请求与原因.

:::steps | The notes contract goes from v1 to v2; the server installs first
+++ Before
S, W and T run revision R. T's notes view holds W's `Notes` v1. All live.
+++ S installs R+1
S has no notes objects of its own; its install commits. T, still on R, holds nothing on S that changed.
+++ W installs R+1 with `accepts[1]`
W's `Notes` v2 swaps in place and still accepts v1: T's hold is re-subscribed through the mapping and gets one diff.
+++ W installs R+1 without `accepts[1]`
T's hold becomes unbound `version`: `failed { waiting }`, last notes readable, calls reject with "update the page".
+++ T reloads its page
T's new code holds v2 with a new hold id; it binds; the old hold is released.
:::

:::review | Open 3: who runs the rollout
Chord的部分是每个主机：`host.reload`，`installing`状态，以及持有看到的内容。 其余的是分布:
构建捆绑包，将它们发送给工作人员，告诉标签重新加载，订购，摘要。 选项：（a）Chord船舶a
在其链接上推出协议（来自服务器的`install`消息向下，`installed`/`rejected`向上，摘要在
`hello`）;（b）分发是应用程序的（p3的基本代码在每个主机上调用`host.reload`并命令它们），就像p2一样
今天（`apps/p2/src/hosts/server.ts` `performReload`：准备每个主机，提交，发布捆绑包）。 推荐:(b)对于
7b，具有Chord的每个主机保证；只有当第二个应用程序需要相同的代码时，才有协议。
:::

:::review | Open 4: the install watchdog (design §26 #24)
一个挂起的安装（一个从不加载的包，一个永远等待的临时工厂，它可能不会）离开它
永远持有`installing`。 选项：（a）看门狗：`host.reload`在`installTimeout`（默认60s）和
主机保持其旧代码;（b）没有Chord计时器：应用程序的上下文限制重新加载。 推荐：（b）：`reload`取a
上下文就像其他一切一样，并且应用程序通过了它的截止日期;主机选项将是重新加载中唯一剩下的计时器。
:::

# 决定{.epilogue lede="What is settled for the spec, and what the owner decides first."}

**决定**（规格材料）：每个主机的四个步骤和回滚；三个命运和与
缺少依赖关系；旧句柄（R15）上的旧调用；由成员名称匹配的派生；例程切换；新实例
重新启动时的id；重新加载时重试的损坏对象；停止尝试的切换；内存中`migrate`；保持,
重新订阅或新绑定;未绑定的`version`和`not_served`而不是`gone`;旧版本调用和适配
绑定为diffs;`host.serve`中的`accepts`;jobs的版本映射，`blocked { version }`和重新加载时的重试，运行
在本机重新启动时中止；注册表在一个批处理中交换；推出顺序、序列化安装、摘要,
`installing`，安装无需等待激活；加载器D的设计：每个方面一个脚本，传入主机包，
合同捆绑，没有模块映射，稳定的脚本名称，插件的npm依赖安装`--ignore-scripts`。

**为业主开放**:

| # | 点 | 推荐使用 |
| --- | --- | --- |
| 1 | API：`host.reload(facets, ctx)`返回报告，或`load`可再次调用 | `host.reload` |
| 2 | 一个`writable`跨越一个纯交换：回到它的初始值，或按位置保持 | 返回初始 |
| 3 | 谁运行推出：Chord协议，或每个主机调用`host.reload`的应用程序 | 应用程序 |
| 4 | 安装看门狗：主机选项`installTimeout`，或应用程序的上下文 | 应用程序的上下文 |
| 5 | loader D所在的位置：Chord(`chord/loader`)，或者app | Chord |
| 6 | 应用工具包：Chord将loader、HTTP、workers、web、TUI和dev reload作为可选子路径，或仅加载器 | Chord按照这个顺序运送它们 |
