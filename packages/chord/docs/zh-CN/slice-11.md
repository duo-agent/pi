# 切片11：web和TUI表面（规格）

状态：**批准**（所有者，2026-10-30/11-01：p1-p9在决定"Slice11's points"和"Slice11，P3"到"P9"中,
然后"继续，只是做所有的事情"）。 在切片12和13之后构建：表面是应用程序的通用管道
套件线入（`startApp`服务于web表面；一个TUI客户端条目）。 该应用程序保持一切可见：HTML shell,
CSS，组件，主题，导航，布局，键。

在编写代码之前阅读全文：this spec;`decisions.md`（slice11的条目，插件模型，应用程序套件）;
`design.md`§3（客户端），§21，§23（所有，"Web和TUI"包括在内）;`slice-10.md`，`slice-12.md`，`slice-13.md`;p2的
`src/hosts/web.ts`，`src/hosts/web/main.tsx`，`src/web/reconnect.ts`，`src/runtime/web.tsx`，`src/hosts/bundles.ts`,
`src/hosts/tui.ts`，`src/hosts/tui-client.ts`，`src/hosts/tui-sandbox.ts`，`src/hosts/tui-bootstrap.mjs`,
`src/hosts/tui-worker-runtime.ts`、`src/runtime/tui.ts`(`TuiScope`)。

## 1. `chord/surfaces`（web表面的服务器端）

```ts
// inside startApp (slice 13), or by hand:
const web = webSurface(server, {
	kind: "web", plugins,
	entry: "./src/web/main.tsx",                       // the app's web start code: the base bundle's entry
	page: (request, assets) => shell(request.nonce, assets),   // the app's HTML; assets: base script, plugins file, styles
}, ctx);
// its facet (routes to Http, the WebScripts object) goes into the server's core facets
```

-**Base bundle**每个客户端类型：由`entry`的esbuild在服务器上构建，并内联该类型的主机包
  一次（应用程序的API模块的种类，Chord，反应），内容散列（`/_chord/web/base.<hash>.js`），缓存
  永远（`Cache-Control: immutable`，只为这些路由复盖基线的`no-store`）；在基础时重建
  代码更改（服务器无论如何重新启动：在开始时构建）。
-**插件脚本：**每个web facet都作为一个注册自己的脚本（`chordFacet("<plugin>", "<digest>",
  function (require, module, exports) { … })`, P2), at `/_chord/web/plugin/<plugin>.<digest>.js`，不可变的；
  当前集为一个组合文件`/_chord/web/plugins.<set-hash>.js`(P3)；构建的样式表和资源
  同样，在`publicPath`下。
-**`WebScripts`**（表面服务的`remote`对象，params `{}`，任何可能加载应用程序的主体）：其状态
  是当前集`{ plugins: [{ name, digest, url, css? }], base }`;一个发布web类型更新它
  （插件组件的`scripts("web")`变化;表面跟随它们），而无需等待页面（P5）。
- 路线和页面是表面方面的`Http`贡献;页面路线是`page: true`（导航从
  允许的另一个网站）和公共或不像应用程序所说的那样。

## 2. `chord/web`(浏览器端)

```ts
// src/web/main.tsx (the app's entry, in the base bundle)
startPage<P>({
	connect: () => new WebSocket(`${location.origin.replace(/^http/, "ws")}/chord`),
	modules: { "@acme/app/v3": api, "@acme/app/v3/web": apiWeb, react: React, "react/jsx-runtime": jsx },
	core: [{ name: "@acme/web", facet: webCore }],
	canRetry: async () => true,
	onConnection: (state) => setBanner(state),
	render: (host) => createRoot(document.getElementById("root")!).render(<HostProvider host={host}><App /></HostProvider>),
});
```

- 客户端主机（无地址）;连接循环（P6，p2的`keepConnected`：重新连接250ms到5s，唤醒
  可见性，`online`和网络更改，替换静默套接字，停止过时的协议（重新加载页面）或
  当`canRetry`说没有）;`onConnection`报告`connecting | connected | waiting`。
- 加载组合插件文件，用`modules`评估每个注册的方面（他们只得到答案的`require`
  主机包和`@earendil-works/chord/plugins`的浏览器（如果有的话），将它们与`core`一起加载
  `host.load`，然后持有`WebScripts`：在一个新的集合上，它获取更改的脚本（`<script src>`，每个一个），
  调用`host.reload`与完整的集合（P4：到位;一个失败的插件保持其旧的方面，报告给应用程序）;
  更改的`base`哈希将重新加载页面。
- CSP：脚本是`'self'`加上页面内联引导的nonce;没有`eval`。

## 3. `chord/react`

`HostProvider`,`useHost()`,`useHold(Type, params)`（组件生命周期的参考，在卸载时发布,
当参数改变时重新保持），`useWatch(watchable)`（当前值，在改变时重新呈现；`useSyncExternalStore`）,
`useRegistry(R)`，`useRefState(ref)`。 通过重新加载卸载的组件没有离开（设计§21）：发布是简单的
发布，存在是应用程序的。没有组件，没有样式。

## 4. `chord/tui`和`chord/tui/launcher`

-**启动器**（受信任，一个节点进程）：`startTerminal({ url, token | tokenFile, pairing?, ... })`连接（一个令牌）
  从所有者令牌文件、slice13或设备配对）下载基本包和TUI类型的插件脚本
  过HTTP，并启动**沙箱**：管道上的子进程（决定"终端的沙箱是子进程
  进程"，替换p2的工作线程：空环境，Node的权限模型什么都不授予，没有SQLite；没有
  终端，文件系统，子进程或网络除了桥），总是（P8），其运行时得到一个
  桥终端（输入事件输入，帧输出），Chord链接（由启动器中继的消息）和评估
  脚本。 启动器保留凭据，真正的终端和本地首选项，并公开一小组操作
  到沙箱（剪贴板，打开URL），每个都由启动器自己的UI在接触机器时确认。
-**运行时**（在沙箱内，在基本包中）：像页面一样的客户端主机，相同的连接循环
  桥接链接就地通过`TuiScripts`对象重新加载为web。
-**`TuiScope`**（P9）：`new TuiScope(host, changed)`与`hold`，`watch`，`registry`，`dispose`;没有pi-tui依赖。

## 4b.外观和主题(决定"外观和主题",`docs/theming/`)

- 该工具包船舶`Themes`（`defineRegistry<Theme, readonly Theme[]>`，在共享模块的工具包的应用程序重新导出）,
  `Theme = { id, name, mode: "dark" | "light", colors: { accent, bg, fg, muted, error, warning, success, ...app roles },
  web?, tui? }`, and a `themes` preference per user (`{ dark, light }`主题id)由套件的用户插件或
  单用户应用程序的本地对象。
- Web：`startPage`watch`Themes`和`prefers-color-scheme`的首选项，并将活动主题写为CSS
  `:root`上的变量（`--accent`，。..，加上`web`额外），没有重新加载；基本包的样式表是应用程序的。
- TUI：`TuiScope`的主机通过角色获取`theme`查找（真彩色，否则是最近的256种颜色，`tui`复盖
  第一）。
- CSS模块（`*.module.css`）在插件构建（esbuild的local-css加载器）中工作;在`plugin-authoring.md`中记录。
- 版本1的`Themes`;更高版本的角色是由映射旧条目（从默认缺少角色）的版本添加的
  主题）。

## 5. 在应用程序包中

`startApp`获得`web: { entry, page }`和`tui: { entry }`（可选）;用它们创建曲面并添加
他们的方面。 如果没有，应用程序就没有web或TUI表面（仅限API的应用程序）。

## 6. 测试，例子

- 每个源文件一个测试文件。 Web服务器端：基本包（哈希，不可变，每次启动重建），插件
  脚本和组合文件（注册包装器，无eval，消化），`WebScripts`通过推出更新，页面
  路由和CSP。 浏览器端在jsdom或一个真正的浏览器（回购的浏览器烟雾设置，如果它适合）：循环
  （退避，唤醒事件，过时的协议，`canRetry`），加载组合文件，就地重新加载保持
  组件的状态，基本更改重新加载。 反应钩子(在卸载时释放,观察重新渲染,注册表).
  TUI：沙箱无法读取文件或生成进程（尝试的测试插件），网桥，就地重新加载,
  `TuiScope`处置；将TUI客户端与套件应用程序配对。
- 例子：`56-web`（一个带有页面、两个web插件、一个编辑应用的工具包应用程序）、`57-tui`（一个带有
  TUI客户端，沙盒），`58-themes`（一个主题插件restyling一个页面和一个TUI live）。
