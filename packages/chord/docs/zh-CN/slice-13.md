# 切片13：应用工具包（规格）

状态：**已批准**（所有者，2026-11-01：决定"应用程序包，第1点"到"第5点"，然后"继续，只做所有事情
的东西"）。 基于切片10（`http`，`workers`）和12（插件模型）构建。 `chord/app`在
`src/node/app/`：一个自以为是的层，所以一个应用程序是它的API，它的内置插件和一个启动脚本。

在编写代码之前请先阅读全文：本规范；2026-10-31和2026-11-01的`decisions.md`条目（应用工具包，
插件模型，"应用工具包是自以为是的"，"设置是参数，扩展是注册表"，"HTTP
组件的安全基线"）；`design.md`§3, §4, §10, §21, §23 (所有这些，包括"应用程序包"）；`slices.md`
(carry-over"Slice13");`slice-10.md`,`slice-12.md`;`node/http`,`workers`,`plugins`的READMEs;p2的
`src/runtime/server.ts`，`src/hosts/server.ts`，`src/hosts/worker.ts`，`src/runtime/loopback-cookie.ts`,
`src/hosts/principals.ts`，`plugins/devices/`，`plugins/sharing/`，`plugins/files/`对于存在的东西。

## 1. `startApp`和`startWorker`

```ts
// start.ts (the app's start script)
const app = await startApp<P>({
	name: "acme",                                   // the default data directory: ~/.acme
	dataDir: process.argv[2],                       // optional; no environment variables
	listen: { host: "127.0.0.1", port: 8788 },
	api: { name: "@acme/app", versions: ["v3"], modules: { "@acme/app/v3": apiV3, "@acme/app/v3/server": apiV3Server } },
	kinds: { server: { platform: "node" }, worker: { platform: "node" }, web: { platform: "browser", packages: { react, "react/jsx-runtime": jsx } } },
	principal: { server: { kind: "server" }, worker: (address) => ({ kind: "worker", key: address.key }) },
	workers: [{
		kind: Project,                              // a host kind the app defines, any params
		entry: "./worker.ts",
		start: (address, ctx) => ({ id: address.params.id }),
		authorize: (principal, address) => mayReach(principal, address),
		idleMs: () => 5 * 60_000,
	}],
	onError: (error) => log(error),
}, ctx);
// app.host, app.http, app.workers, app.plugins, app.applyChanges(ctx), app.exportAddress(address, ctx),
// app.importAddress(archive, address, ctx), app.ownerLink(), app.close(ctx)
```

```ts
// worker.ts
await startWorker<P>({ api, kinds, onError });   // reads the start message, opens the worker's store, loads plugins
```

- `startApp`创建数据目录布局（§4），打开服务器存储，创建主机（地址`Server()`,
  服务器主体）、`createHttp`（设置为参数）、`createWorkers`（`kind`以
  主机类型；工人的面类型是`worker`，除非条目另有说明），根为§5的`createPlugins`
  和应用程序的API（切片12），加载服务器的插件与工具包自己的方面(§2, §3, §4) 作为核心，并解决
  一旦加载。 `close`以正确的顺序关闭（http，worker，host，store）。
- `startWorker`是`workerMain`加：工人的目录和存储在其种类和地址下，主机与
  主要从开始消息，`connect`第一，插件加载工具包的工作器方面，`busy`从应用程序
  如果给予。
- 开始数据方面：该工具包在服务器上提供`AppInfo`（数据目录，应用程序名称，版本）和`WorkerInfo`
  (address,start data)on workers as core objects plugins `get`.
- 零工人种类：没有工人组件。

## 2. 校长及签署人

- 应用程序的主要类型`P`;该套件只需要`principal.server`和`principal.worker(address)`。 该套件添加
  它的所有者的一个变体：`{ kind: "owner" }`必须可以分配给`P`（类型检查）。 （取代：决定"
  kit的所有者是应用程序选择的主体"。)
-**Sign-ins**（`SignIns`，`app/sign-ins.ts`;命名为`Sessions`直到2026-11-13，决定"Sign-ins，not sessions";服务器上的kit对象，在服务器存储中保持）`issue(principal,
  { label, kind: "browser" | "device" }, ctx)` returns a token; tokens stored hashed; `revoke(id)`; `list`(可观看:
  标签，种类，创建，最后使用）。 该套件的身份验证器（贡献给`Authenticators`）读取登录cookie
  (signed,`HttpOnly`,`SameSite=Strict`)或`Authorization: Bearer`标头，并给出其主体。
-**所有者链接：**在开始时，套件发出一次性令牌（随机，一次性使用，有效10分钟，每次更换
  start）和`app.ownerLink()`返回`http://127.0.0.1:8788/_chord/owner#<token>`;启动脚本打印它。 该
  route `GET /_chord/owner`服务于一个页面，该页面将令牌（来自片段，从不在URL中发送到日志）发布到
  `POST /_chord/owner`，它消耗它并为所有者设置浏览器登录cookie。 没有所有者单独环回。
-**所有者令牌文件：**`<dataDir>/owner-token`（模式0600，在第一次启动时创建，所有者的设备登录）
  同一台机器上的命令行客户端。
-**设备配对**（用于远程命令行和TUI客户端）：`POST /_chord/pair`（公共）返回`{ code, poll }`;
  所有者在浏览器中批准代码（`GET /_chord/pair/<code>`，仅限所有者，确认页面）;客户端轮询
  并接收设备令牌。 密码在10分钟后过期。
-**默认情况下拒绝**（HTTP组件更改）：在插件之前拒绝没有主体的路由或套接字（401）
  码，除非它的贡献标记它`public: true`（路线：`{ handler, public: true }`;套接字同样）。 该
  `/chord`链接端点需要主体。 外国的请求和以前一样是匿名的，所以它们只能到达公共的
  路线。 Slice10的示例和测试将其匿名路由标记为公开。

## 3. 可选套件插件

作为插件（在`packages/chord/plugins/`或导出的方面，应用程序添加到它的根；选择一个并说
为什么）：`users`（由id键控的帐户，应用程序传入的配置文件模式，`self.get(Users, {})`与`get`，`update`,
`list`），`invite`（邀请链接为所有者选择的主体发出会话），`ephemeral-login`（公共链接
路由取一个名字，为`{ kind: "user", id: <fresh>, name }`发出一个以连接结束的会话；
app的`P`必须允许）。 每个都有助于`Authenticators`或通过§2发出登录。

## 4. Storage,文件,导出

- 布局：`<dataDir>/server/store.sqlite`，`<dataDir>/workers/<kind>/<encoded address key>/store.sqlite`加
  工人的文件，`<dataDir>/plugins/`（用户的根），`<dataDir>/logs/`，`<dataDir>/owner-token`。
-**文件**（一个工具包方面的工人，并在服务器上的服务器范围的文件）：`Files`（`local`，params `{}`，每个
  主机）与`put({ name, mime, bytes })`用于小文件，`begin`/`append`/`finish`用于大文件（设计§23分块
  转移），`read({ id, offset, length })`，`remove`，`list`（可观察索引：id，名称，mime，大小，创建），caps
  每个主机（一个选项）。 存储在主机的目录（`files/`）下，存储中的索引。
-**每个地址导出/导入：**`app.exportAddress(address, ctx)`停止工作器（作为`workers.stop`），写入一个
  存档：商店的导出存档（切片6a）加上工作人员的目录（文件），并返回可读的流或
  写入路径；`importAddress(archive, address, ctx)`拒绝现有地址，解包，下次保持
  启动工人。 格式：`store.archive`和`files/`的tar，带有一个小清单（应用程序名称，API版本,
  套件格式版本）。

## 5. 插件

- 根：应用程序的`plugins/`（需要，切片12）和`<dataDir>/plugins/`。 安装(`app.plugins.install(source,
  ctx)`, slice 12's `installPlugin`）转到用户的根。
- `app.applyChanges(ctx)`：构建脏插件并推出（服务器步骤，然后是工人步骤）；返回
  推出结果;`app.plugins.state`为应用程序的按钮。 从来没有应用本身。

## 6. 不在第13片

Web和TUI客户端（slice11，基于此套件构建：`startApp`在那里获得web表面）;遥测（9）;
项目插件（§26＃14）。

## 7. 测试、示例、文档

- 每个源文件一个测试文件：启动和关闭顺序；一个没有工人的服务器；两个工人类型；所有者链接
  （一次性使用、过期、片段）、登录（发行、撤销、列表、哈希存储）、令牌文件模式、设备
  配对，默认拒绝（没有主体401的路由，服务的公共路由，`/chord`拒绝匿名），文件
  （小型和分块，caps，list，remove），导出和导入（具有文档，表格和文件往返的工作人员;
  导入现有地址拒绝），`applyChanges`，需要根失败停止`startApp`。
- 例子：`53-app`（一个小应用程序：启动脚本，API，两个插件，一个工人类，所有者链接），`54-app-sign-ins`
  （配对命令行客户端），`55-app-export`（导出和导入worker的地址）。
- `src/node/app/README.md`;指南"主机和插件"在应用程序工具包上有一个结束章节。
