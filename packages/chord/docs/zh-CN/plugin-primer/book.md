---
title: 插件模型，入门：插件依赖于什么，以及如何捕获不匹配
cover: 插件/从头开始
kicker: 引子*Chordv2·2026-10-31
subtitle: 一个应用程序，它自己的插件和一个陌生人的插件，经过一年的变化，以显示开放的决定是关于什么
stats:
  - 4 | 插件依赖的东西
  - 3 | 它们在插件不知情的情况下发生变化
  - 8 | 点仍有待决定
  - 1 | 为基本代码决定的规则：版本在导入路径中
note: |
  由重新设计会话编写的所有者，在提案`docs/plugin-model/`没有足够的解释之后。
  一切决定都引用了它在`decisions.md`中的决定;一切开放都被标记并以建议结束。
  构建的行为是切片7c和切片10(`src/node/plugins/`)。
colophon: 插件模型，入门*第一版*2026-10-31
---

# 开始之前{.preface}

Acme在Chord上构建了一个notes应用程序。 该应用程序是一个服务器，每个项目和浏览器选项卡的工作人员。 大多数功能是
插件：Acme自己的`notes`插件保存笔记，它的`search`插件搜索它们。 鲍勃，谁不工作
Acme，写了一个`stats`插件，每个项目计算单词并显示一个面板。 鲍勃在三月份写的。 就是现在
十一月。

在3月到11月之间，有三件事在没有Bob的情况下发生了变化：Acme发布了新版本的应用程序，Acme的`notes`
插件改变了它的笔记的样子，Chord得到了一个新的版本。 鲍勃的插件仍然是三月代码。 该
问题这个入门答案是插件模型必须回答的唯一问题:

**当一个针对世界的一个状态编写的插件与另一个状态运行时，它会得到什么，以及谁注意到
不匹配？**

对于插件所依赖的每件事，答案都是不同的，所以底漆一次只需要一个。

## 插件是什么，在一张图片中

```text
plugins/stats/                     Bob's plugin
  package.json                     { "name": "@bob/stats", "dependencies": { "words-count": "2.1.0" } }
  worker.ts                        runs in each project's worker: counts words
  web.tsx                          runs in each tab: the panel
```

服务器将每个插件的文件构建为每个主机类型的一个脚本（esbuild，每个几毫秒）。 每个
进程评估同类脚本：worker运行`worker.ts`的脚本，tab运行`web.tsx`的脚本。
被构建（切片7c和10)。

# 插件依赖{#four lede="Who changes each one, and when the plugin finds out."}的四件事

看看Bob的`worker.ts`的顶部:

```ts
import countWords from "words-count";                       // 1. an npm package
import { defineFacet, Project } from "@acme/app";           // 2. the app's base code
import { obj, num, remote } from "@earendil-works/chord";   // 3. Chord
import { Notes } from "@acme/notes/contract";               // 4. another plugin
```

每个导入都是一种不同的依赖关系，随着时间的推移它们的行为会有所不同:

| 进口 | 谁改变它 | 鲍勃的插件今天得到什么 |
| --- | --- | --- |
| `words-count` | 它的npm作者 | 安装在Bob的插件目录中的版本，复制到他的脚本中：冻结，直到Bob更新它 |
| `@acme/app` | Acme，当它发布应用程序时 | 无论运行的应用程序是什么：总是最新的 |
| `@earendil-works/chord` | Chord，通过Acme的升级 | 无论运行的应用程序船：总是最新的 |
| `@acme/notes/contract` | Acme，每当它编辑`notes` | 正在运行的`notes`插件的文件，在Bob的下一个构建中复制：始终是最新的 |

第一行是安全的：npm包被复制到Bob安装的版本的脚本中，所以它们永远不会改变
在他下面。 其他三行总是给出最新的，鲍勃的3月代码符合11月的应用程序。 是否
作品取决于什么改变。 引物的其余部分是关于那三行。

:::note | Why not copy base code and Chord into the script too
因为它们必须共享。 如果Bob的脚本带有自己的Chord副本，它的`defineFacet`将使
worker的主机无法识别，它的`Project`主机类型将是与应用程序的.Base代码不同的对象
和Chord是**主机包**：进程提供一个实例，每个插件都使用它。 这是决定和
建成了。 这也是为什么他们可以在插件下更改的原因。
:::

# 基本代码：导入路径{#base lede="Decided: a plugin says which app API it was written for, where it imports it."}中的版本

6月，Acme将主机类型`Project`重命名为`Workspace`。 鲍勃的三月插件导入`Project`;它不再
存在。 没有任何版本控制，Bob的插件构建（构建不类型检查），然后在运行时失败
类似"无法读取未定义的属性"，在他的代码深处。

决定于2026-10-31（决定"导入路径中的API版本"）：应用程序只公开**API模块**，每个模块都有
版本在其路径中，并列出它仍然提供的版本。

```ts
// Bob, in March
import { defineFacet, Project } from "@acme/app/v2";

// Acme's app, after June
apiVersions: { "@acme/app/v3": apiV3, "@acme/app/v2": apiV2 }   // still provides v2, through a thin layer over v3
```

现在有两种情况，都是可见的:

- Acme仍然提供`/v2`：Bob的插件获取v2模块，其中`Project`仍然存在（Acme的薄层映射
  到`Workspace`)。 成功了。
- Acme下降`/v2`：鲍勃的插件未能建立与"@acme/app/v2不可用：这个应用程序提供v3"。 该
  插件被排除在外（每个插件：没有其他中断），并且消息告诉Bob或Agent，确切地说应该做什么
  改变。

代码之外的任何内容都没有说明Bob所依赖的内容：没有`package.json`字段，没有版本范围。 进口说明了这一点。

**这里仍然开放的**是进入API的内容以及Chord与它的关系。 这是下面的第2点。

# 其他插件：合同问题{#contracts lede="Why importing another plugin by name gives the wrong answer for a stranger's plugin."}

Bob的`stats`向Acme的`notes`询问一个项目的笔记。 插件只通过**合同**（一个
对象：其状态和方法）和注册表。 合同有自己的版本:

```ts
// plugins/notes/contract.ts (Acme), March
export const Notes = remote("notes", {
	version: 1,
	params: { project: str() },
	hostAddress: ({ project }) => Project({ id: project }),
	state: { list: obj({ items: arr(str()) }) },
});
```

Bob的插件导入此文件，构建将其复制到他的脚本中。 当他的插件要求`Notes`时，它说
"版本1，这个形状";提供程序（worker中的`notes`插件代码）检查它是否可以提供该版本。

在9月，Acme更改笔记：每个笔记都有一个时间戳，`items: arr(obj({ text: str(), at: int() }))`和
合同成为版本2。 Acme还编写了一个`accepts`映射，因此版本1的消费者仍然可以获得
字符串。 Chord的合约版本控制正是针对这种情况存在的。

现在的问题是：合同文件的哪个版本最终出现在Bob的脚本中？

## 今天：按名称，最新文件

今天早上决定并构建（决定"插件按名称相互导入"）：`@acme/notes/contract`解析为
运行`notes`插件的`contract.ts`。 追踪9月后鲍勃的下一个建筑会发生什么:

:::steps | A rebuild after Acme's change
+++ The build copies the new file
Bob's `stats` is rebuilt (a rollout, a restart, any edit anywhere). `@acme/notes/contract` is now the version 2 file,
and it is copied into Bob's script.
+++ Bob's plugin claims version 2
At runtime his plugin asks for `Notes` version 2. The provider serves version 2 gladly: no `accepts` is used.
+++ Bob's code reads version 1's shape
Bob's code does `list.items.join(" ")` and `countWords` on it. The items are now objects. He counts the words of
`"[object Object] [object Object]"`. Nothing fails; the panel shows wrong numbers.
:::

合同版本应该保护鲍勃，但它什么也没做：复制最新的文件使鲍勃的插件声称
他的代码从未被编写过。

## 提议：鲍勃写反对的版本

合同文件必须来自Bob代码的来源：他所写的世界状态。 对于一个陌生人的
固定版本的npm依赖插件:

```json
// plugins/stats/package.json
{ "name": "@bob/stats", "dependencies": { "@acme/notes-contracts": "1.0.0" } }
```

现在鲍勃的脚本永远携带三月合同文件（npm软件包在安装的版本复制，如第1行
的第一表）。 他的插件要求版本1;提供者通过`accepts`映射它;Bob获取字符串为
以前。 如果Acme停止接受版本1，Bob的插件等待"合同不匹配：v1，服务v3"，可见于
用户界面，永远不会错数字。

对于Acme自己的插件（`search`使用`notes`），问题不存在：它们住在一个存储库中并在
同样的承诺。 它们通过相对路径，`../notes/contract.ts`，同一版本的同一文件相互导入。
By-name规则还需要在TypeScript配置中为每个插件添加路径别名（为
切片10的测试和示例）;相对路径不需要。

# 开放点{#open lede="Eight decisions, each with the problem it answers and a recommendation."}

## 1. 反向"按名称导入"

**问题：**上面的跟踪：一个陌生人的插件默默地声称它不是为之编写的合同版本。
**建议：**应用程序自己的插件相互导入相对（`../notes/contract.ts`）;其他人都得到
约定作为固定版本的npm依赖项。 删除按名称导入正在运行的插件；相对路径
离开插件的根仍然是一个构建错误。
**建议：**做到这一点，在插件切片（切片10与按名称导入提交;变化很小:
`build.ts`和示例的导入）。

## 2. 应用程序的API是什么，以及其中的Chord

**问题：**一个插件导入两个都改变的主机包，`@acme/app/v3`和`@earendil-works/chord/v2`。
Acme必须说哪些组合起作用：导入应用程序v3和Chord v1的插件是否仍然运行？ 两个版本
每个插件的数字，和一个没有人测试的矩阵。
**建议：**插件只导入应用程序的API。 该应用程序重新导出它支持的Chord部分:

```ts
// src/api/v3/index.ts (Acme's base code)
export { obj, arr, str, int, remote, local, defineRegistry } from "@earendil-works/chord";
export { Workspace, Panels, defineFacet } from "../../core.ts";
```

一个数字，应用程序的，描述了插件从其主机获取的所有内容。 当Acme升级Chord时，
打破插件，Acme颠簸其API版本，并决定`/v2`是否作为薄层生存。
**世代：**如果应用程序提供`/v3`和`/v2`，一个方面必须只从其中一个导入，而不能同时导入（
build检查它），因为`/v2`的`Panels`和`/v3`的`Panels`可能是不同的注册表。
**建议：**是的;app kit应用程序免费获得（`chord/app`提供API模块）。

## 3. Api按主机类型拆分

**问题：**API模块包含插件所需的一切，包括web东西：一个`Sheet`组件，一个主题，
`Panels`注册表，其条目是React组件。 一个worker插件为`Workspace`导入`@acme/app/v3`，
worker进程必须加载模块，因此它加载React。
**建议：**`/v3`持有每个主机可能使用的（合同、注册表 token、主机类型、主体）和导入no
运行时的UI库；`/v3/web`和`/v3/tui`保存UI片段。 导入`/v3/web`的worker facet是构建错误。
**建议：**是的。

## 4. 注册表 token 上的主机类型

**问题：**鲍勃错误地从`worker.ts`贡献了他的面板（`self.contribute(Panels, …)`）。 工人没有
`Panels`注册表;贡献位于没有人读取的表中。 没有什么失败;面板永远不会出现。
**建议：**一个 token 命名为它服务的种类，`defineRegistry("app.panels", { version: 1, hosts: ["web"] })`;
另一种类型的贡献是类型错误（平面的`self`是每种类型的）和加载错误。
**建议：**是的;与点3一起，`Panels`无论如何都住在`/v3/web`中。

## 5. 第三方合同

**问题：**对于第1点，Bob需要Acme的插件合同作为npm包。 哪个包裹？
**选项：**（a）应用程序的API导出其他人可能使用的自己的插件的合同（`@acme/app/v3`有
`Notes`）：一个地方，与应用程序版本化;（b）Acme将其应用程序包发布到npm，Bob依赖于它;（c）每个
插件发布自己的合同包。 （c）是业主所谓的不愉快。
**建议：**（a）对于Acme希望其他人使用的合同：API是应用程序的承诺。 注：在(a)
合约文件附带API版本，因此Bob的v2导入保留了v2的合约文件（薄层保留它们）。

## 6. 单独测试插件

**问题：**测试Bob的`stats`需要一个具有`Notes`提供商，应用程序API和商店的工作人员。
**建议：**`testPlugin("plugins/stats", { kind: "worker", stubs: [notesStub] })`构建插件作为生产
确实，将其加载到具有该类型的真实主机包的内存主机上，并加载服务于
它使用的合同。 存根是一个普通的方面（`host.serve(Notes, () => ({ list: constant({ items: ["a b"] }) }))`）。
**建议：**是的，在应用程序工具包。

## 7. 单文件插件

**问题：**添加一个路由的插件需要一个目录和一个带有名称的`package.json`。
**建议：**`plugins/hello.server.ts`是一个名为`hello`的插件，具有一个服务器方面，没有依赖关系;当它
需要一个包或第二个文件，它成为一个目录。
**建议：**是的，便宜;Agent商写了很多这样的插件。

## 8. 应用程序自己的插件遵循相同的规则

**问题：**Acme的内置插件是否特别？
**建议：**不。 他们像所有人一样导入应用程序的API（而不是基本代码的内部），相对地相互导入
（第1点），在启动时构建并重新加载，就像任何插件一样。 唯一的区别：它们在相同的提交中发生变化
基代码，所以他们总是使用最新的API版本。
**建议：**是的。 它保持基本代码小，意味着每个内置插件都是一个正确插件的例子。

# 决定什么{.epilogue lede="In the order that makes each answer easier."}

1. 反向"按名称导入"（推荐：是的，在插件切片中）。
2. 插件只导入应用程序的API;Chord在其中重新导出;每个方面一代（推荐：是）。
3. 按主机类型拆分API（推荐：是）。
4. 注册表 token 上的主机类型（推荐：是）。
5. 通过应用程序的API为第三方签订合同（推荐：（a））。
6. 带有存根刻面的`testPlugin`（推荐：是）。
7. 单文件插件（推荐：是）。
8. 内置插件遵循相同的规则（推荐：是）。

稍后，不是其中的一部分：项目插件（每个工作目录，具有信任），以及从npm或git安装插件。

# 字{.appendix}

| 单词 | 意义 |
| --- | --- |
| 基本代码 | 应用程序自己的程序，由`node server.ts`启动;从不重新加载 |
| API模块 | 基本代码插件的部分可以导入，每个版本一个（`@acme/app/v3`） |
| 主机包 | 进程提供给每个插件的模块（Chord，API模块，在web上做出反应） |
| 合约 | 对象类型：它的状态和方法，带有一个版本；使用者命名他们使用的版本 |
| `accepts` | 提供程序的映射，该映射服务于较旧的合同版本 |
| 注册表 token | 一个扩展点（`Panels`）;插件有助于它 |
| 切面,切面 | 一种主机类型的插件代码(`worker.ts`) |
| 代 | 一组api版本一起提供（`/v3`及其web和tui模块） |
