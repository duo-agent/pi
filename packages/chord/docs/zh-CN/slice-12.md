# Slice12:插件模型(spec)

状态：**批准**（所有者，2026-11-01：插件模型的决定，然后"继续，做所有的事情"；这个
由重新设计会议从他们写的规范，没有单独的规范审查）。 基于7c的插件组件构建
(`src/node/plugins/`)和切片10's种和`createPluginRuntime`。

在编写代码之前请先阅读全文：本规范；2026-11-01的`decisions.md`条目"合同来自
插件的代码来自"、"插件只导入应用程序的版本化API"、"插件模型，第3、4、5和8点,
导入和构建"，"单文件插件"，"单独测试插件";`design.md`§21（所有这些，"插件模型"
包含）和§16-§17;`slices.md`（结转"切片12"）;`slice-7c.md`，`slice-10.md`§3"工人中的插件";
`src/node/plugins/README.md`及其来源；所述引物`docs/plugin-primer/book.md`。

## 1. 该应用程序的API（`createPlugins`选项`api`）

```ts
const plugins = createPlugins({
	roots: [{ path: "./plugins", required: true }, { path: join(dataDir, "plugins") }],
	api: { name: "@acme/app", versions: ["v3", "v2"] },          // newest first
	kinds: {
		server: { platform: "node", hostPackages: ["@acme/app/v3", "@acme/app/v3/server", "@acme/app/v2"] },
		worker: { platform: "node", hostPackages: ["@acme/app/v3", "@acme/app/v3/worker", "@acme/app/v2"] },
		web: { platform: "browser", hostPackages: ["@acme/app/v3", "@acme/app/v3/web", "@acme/app/v2", "react", "react/jsx-runtime"] },
	},
	onError,
}, ctx);
```

- `api`命名应用程序的API包及其提供的版本。 `<name>/<version>[/<kind>]`的插件导入:
  未列出的版本是命名列出的版本的构建错误（"@acme/app/v1不可用：此应用程序提供v3,
  v2"）;该类型的`hostPackages`缺少的列出的一个（来自worker facet的`@acme/app/v3/web`）是构建错误
  命名的那种。 一个方面的api导入都使用一个版本（混合是命名两者的构建错误）。
- Chord本身（`@earendil-works/chord`及其子路径，而不是`/plugins`，它在7c中保持不变。
  `pluginFile`）不能被插件导入：指向应用程序的API的构建错误。 未设置`api`的应用程序保留
  7c的行为（列出的主机包），所以Chord自己的测试和示例继续直接导入Chord
  模型基代码。
- `roots`条目可以是字符串（今天）或`{ path, required? }`。 所需根的插件，其构建,
  评估或设置在`plugins.load`失败使`load`拒绝（`PluginError`命名它），主机自己的负载后
  解决;其他根源的失败与今天一样报告。 在重新加载时，所需的插件失败将其旧代码保留为
  任何插件（报告）。

## 2. 插件之间的导入（替换slice10的按名称查找）

-**根目录中的相对路径：**从一个插件导入到同一根目录下的另一个插件目录
  （`../notes/contract.ts`）是内联的（在`copied`中列出），是7c规则下复制的文件（只有主机包和
  自己的插件的文件）。 离开根（基本代码，另一个根）的相对路径是命名文件的构建错误
  并指向API或依赖项。 克隆到根中的几个插件的git checkout是"在根内"。
-**跨存储库的软件包名称：**插件`dependencies`中的软件包导入解析为npm
  通过该包的`exports`（`@bob/notes`→其`contract.ts`，`@bob/notes/web`→`contract.web.tsx`），内联
  在安装的版本。 依赖项可能是npm版本或带有ref（`github:bob/notes#<commit>`）的git URL,
  `git+https://...#<tag>`）;`installDependencies`今天用npm安装。 多插件内部的插件
  存储库是通过对整个存储库的依赖，通过路径到达它（`@bob/plugins/notes/contract.ts`）
  或者它的`exports`（决定"`chord.plugins`是一个包的插件清单"）。
-**`chord.plugins`**在一个包的`package.json`列出它提供的插件文件夹（globs，排除）;使用
  发现根的包和`installPlugin`；没有它，传统的发现。
- 按名称查找（`build.ts` `#byName`），其错误文本和六个`tsconfig.json`路径别名去;夹具和
  实施例35-38再次相对导入。

## 3. 每种类型文件和导入检查

- 一个文件，其名称在其扩展名之前有一个类型段（`contract.web.tsx`，`ui.tui.ts`，任何`*.<kind>.<ext>`与
  `<kind>`（`kinds`之一）是那种文件：从
  另一种是命名链的构建错误。 Facet文件保持其名称（`web.tsx`）;合同文件是
  `contract.ts`（共享）和`contract.<kind>.ts(x)`。
- 检查在已解析文件上的现有esbuild `onResolve`路径中运行，用于相对导入，依赖关系和
  复制的文件一样。
- 文档化，未检查：合同文件仅通过`import type`提及本地事物（TypeScript擦除它;
  类缺少的包的运行时导入已经失败，如上所述）。

## 4. 单文件插件

- 发现还列出了一个根的顶部名为`<name>.<kind>.(ts|tsx|js|mjs)`的文件;一个`<name>`的文件形成一个
  插件名为`<name>`（无作用域的有效npm名称，其他报告），每个文件一个方面，`dir`根，没有
  `package.json`（没有依赖关系，没有`chord.external`）。 同一根同名的目录插件是一个
  报告重复（目录获胜）。
- 它的构建只允许导入主机包（应用程序的API）；其他任何东西都是一个构建错误，说它是一个
  目录。 `pluginFile`拒绝（它没有自己的目录）。
- 观察者：这样一个文件出现或消失在根的顶部设置`set`;一个变化标志着插件脏。

## 5. 安装插件

`installPlugin(source, root, ctx)`：`source`是`{ git: url, ref }`（ref的浅克隆到
`<root>/<repository name>`;顶部有`package.json`的存储库是一个插件，否则它的子目录
是插件）或`{ npm: name, version }`（`npm pack`并提取到`<root>/<name>`中），然后`installDependencies`为
每个新插件;标记`set`。 返回已安装的插件名称。 删除是删除目录（`set`）。 非也。
就地更新：安装另一个ref（新目录）或删除并安装。

## 6. `testPlugin`

```ts
const t = await testPlugin("./plugins/stats", {
	kind: "worker",
	api: { name: "@acme/app", versions: ["v3"] },
	modules: { "@acme/app/v3": apiV3, "@acme/app/v3/worker": apiV3Worker },   // the real API modules
	stubs: [{ name: "@acme/notes", facet: notesStub }],                        // facets serving what it uses
	principal: { kind: "user", id: "u1" },                                      // the host's principal (optional)
}, ctx);
const stats = await t.host.get(Stats, { project: "p1" }, ctx);
t.contributions(Panels);   // what the plugin contributed to a registry nobody serves (the helper serves it)
t.unserved();              // contract names requests wait for unbound `not_served`
await t.close(ctx);
```

- 构建与生产相同的构建（`buildFacet`与该类型的选项），用`modules`评估，加载在
  主机与给定的`address`/`principal`，内存存储（`:memory:` SQLite）;存根加载在它旁边。
- 助手作为一个收集注册表，插件贡献给没有存根或插件的每个注册表
  本身服务（`t.contributions(R)`：当前条目）。
- `t.unserved()`列出请求在主机上等待未绑定`not_served`的合同的名称（未绑定
  索引），所以一个测试知道存根什么。 `t.root(fn, ctx, { principal })`作为另一个主体运行。
- 从`chord/plugins`（`testing.ts`）导出;其他地方没有测试模式。

## 7. 作者及Agent人文件

- `docs/plugin-authoring.md`：一个插件的布局（目录和单文件），它的方面和合同文件
  种类，它可能导入什么以及每个导入如何解析，版本，服务器如何构建它（esbuild，what the build
  句柄，没有构建钩子），从git或npm安装，用`testPlugin`测试；为Agent编写（简短，精确）,
  有一个完整的示例插件）。
- 更新`src/node/plugins/README.md`，指南`docs/guide-plugins-hosts/book.md`（章节"插件使用
  插件"和"基本代码和插件";重建`index.html`），设计§21的slice-10注释。

## 8. 测试，例子

- 每个源文件一个测试文件;为§1-§4的每个拒绝和允许构建测试（未列出的版本，一种
  来自另一种混合版本的模块，Chord导入，离开根的相对路径，每种文件通过
  一个链，一个从`dependencies`到`exports`的包，一个带有ref的git依赖（一个本地裸存储库在
  temp目录，无网络），子文件夹依赖项）;发现单文件插件;加载时所需的根;
  来自本地git存储库和本地npm tarball的`installPlugin`；`testPlugin`（存根，收集的贡献）,
  `unserved`，一校长）。
- 示例：`49-plugin-api`（具有两个版本和每种模块的应用程序API，每个版本的插件，拒绝）,
  `50-plugin-imports`（相对于根目录，固定到提交的git依赖项，每种合同文件）,
  `51-single-file-plugin`，`52-test-plugin`（用存根测试的插件）。 例35-38更新。
- 没有热路径的变化;没有基准超过20插件集的冷构建（如7c的），以显示检查成本没有
  可测量的。
