---
title: 插件模型：插件是什么，它可以导入什么，以及版本如何满足
cover: 插件/模型
kicker: 设计方案*Chordv2·2026-10-31
subtitle: 插件，基本代码，版本化Api和合同，在一个地方，正如在2026-10-31上与所有者讨论的那样
stats:
  - 4 | 插件可能写入的导入类型
  - 1 | 每个API版本的整数，在导入路径中
  - 0 | 包裹。json字段Chord读取除了名称和依赖项
  - 0 | 生成中的类型检查
note: |
  重新设计会议在与业主讨论一天后编写的提案。 它收集了决定的内容
  和什么被提出成一个模型。 决定点在`decisions.md`中引用他们的决定;建议的被标记。
  这里的任何东西都没有超过7c和10片。
colophon: 插件模型*建议·2026-10-31
---

# 开始之前{.preface}

基于Chord构建的应用程序主要是插件。 它自己的功能是插件，用户添加插件，Agent编写插件
当应用程序运行。 一个插件使用应用程序（事物所在，谁调用，如何声明对象），使用其他插件
（它们的对象和扩展点），并使用npm包。 每个应用程序都可以根据自己的时间表进行更改：应用程序
获取一个新版本，一个它依赖的插件改变它的合同，一个包发布一个修复程序。

所有者一直问的问题都是一个版本：当一个插件是针对世界的一个状态编写的
和另一个运行，它得到了什么，谁注意到不匹配？ 这个模型用每个规则回答它
样的导入，以及坐在依赖编写的地方的版本：在代码中。

## 要知道的八件事

:::findings
1. **插件是一个目录或单个文件。**一个目录有一个`package.json`（它的名字，它的npm依赖项）
   每个主机类型有一个文件；一个文件`hello.worker.ts`是一个名为`hello`的插件，没有依赖关系。
2. **基本代码是内部的，除非它是API。**该应用程序只向插件公开版本化的API模块;一切
   否则是无法到达的。
3. **API版本在导入路径中。**`import { Session } from "@acme/app/v3"`：插件说明它是什么
   写入它导入它的位置;不可用的版本是一个构建错误。
4. **Api按主机类型拆分。**共享模块保存每个主机可能使用的内容（合同、注册表 token、主机
   种）;`/v3/web`和`/v3/tui`持有UI片段;一个worker从不加载React。
5. **合同有自己的版本。**一个插件携带它所写的合同版本；提供者
   如果它接受该版本，则绑定它，否则插件会以明确的理由等待。
6. **插件导入四件事：**它自己的文件、主机包、它的npm依赖项和应用程序自己的插件
   相对路径。 没有别的了。
7. **设置是参数，扩展是注册表。**应用程序在启动时决定的内容将传递给其组件;
   插件添加的是贡献的。
8. **在构建中没有类型检查。**类型来自导入的来源；编辑和Agent检查构建
   只有构建。
:::

## 贯穿始终的单词

**基本代码**是应用程序自己的程序;它的**API**是插件可能导入的部分，发布为**API模块**,
每个版本和主机类型一个。 一个**主机包**是运行进程提供给每个插件的模块（Chord,
应用程序的API模块）。 一个**合同**是一个对象类型的声明;一个**注册表标记**扩展点的。
一个**facet**是一个插件对一种主机类型的声明。

# 什么是插件{#plugin lede="A directory or a single file, named once, with one file per host kind."}

```text
plugins/notes/                     a directory plugin
  package.json                     { "name": "@acme/notes", "dependencies": { "slugify": "1.6.6" } }
  contract.ts                      the object types and registry tokens it offers
  worker.ts  server.ts  web.tsx    one facet per host kind it needs
plugins/hello.worker.ts            a single-file plugin "hello" with one worker facet
plugins/hello.web.tsx              the same plugin's web facet
```

目录插件的名称是其`package.json`名称;Chord从中只读取`name`和`dependencies`。 A
单文件插件的名称是其文件的基本名称;它没有依赖关系，只导入主机包。 当一个
单个文件需要一个包或第二个文件，它成为一个目录。 两个同名的根：第一个根
胜利，另一个报告（切片7c）。

# 基本代码：内部和外部{#base lede="What the app keeps to itself, what it exposes, and how exposure is versioned."}

应用程序的基本代码是启动过程的所有内容：设置，启动，核心对象的实现，
会话索引，迁移。 插件不能依赖其中的任何一个，否则应用程序的每次重构都会破坏它们。
所以应用程序画一条线，只公开它的**API**:

```text
src/api/v3/index.ts       shared: host kinds, the principal type, defineFacet per kind, core contracts, registry tokens
src/api/v3/web.ts         web only: shared UI pieces (a Sheet, theme variables), React-typed registry tokens
src/api/v3/tui.ts         TUI only: its UI pieces
src/…                     internal: everything else
```

每个API模块都是可能使用它的类型的主机包：`@acme/app/v3`用于每个类型，`@acme/app/v3/web`用于
只有网络类型。 一个worker插件导入`@acme/app/v3/web`是一个构建错误，一个worker进程永远不会加载
作出反应。 共享模块不包含UI库的运行时导入：需要React类型名称的注册表 token
它与`import type`，构建擦除。

:::note | Proposed
将外部API拆分为共享模块和每种模块，解决了所有者对"web，TUI"的担忧,
工人，服务器的东西都在同一个索引中。ts"。 提出，尚未决定。
:::

# 导入路径{#versions lede="A plugin says what it was written for where it imports it."}中的版本

应用程序的API随着时间的推移而变化：主机类型被重命名，主体变体发生变化。 为老年人编写的插件
API不能默默地获取新的。 所以每个API模块在其路径中都有一个版本，应用程序列出了哪些版本
它仍然提供:

```ts
// plugins/stats/worker.ts
import { defineFacet, Session, Panels } from "@acme/app/v3";
import { remote, str } from "@earendil-works/chord/v2";
```

- 该应用程序提供`/v3`，其当前的API。 如果版本2插件仍然对它工作不变，`/v2`也被列出,
  指向相同的模块。 需要兼容层的应用程序使`/v2`成为`/v3`之上的精简模块。
- 应用程序不再列出的版本的导入是构建错误："@acme/app/v1不可用：此应用程序提供
  v3，v2"。 该插件保留其旧代码，并且该消息告诉Agent确切地更改什么。
- 没有其他地方填写：没有`package.json`字段，没有npm范围。 骨架和示例导入当前
  版本，所以一个Agent不假思索地复制它。
- Chord自己的surface版本控制方式相同（`@earendil-works/chord/v2`）。

决定："API版本必须由插件在代码中声明"（所有者，2026-10-31）;导入路径是如何。

# 合约及注册处{#contracts lede="Finer versions inside the API, and what crosses between plugins."}

合同和注册表 token 在API中保留自己的版本，因为它们独立于API作为
一个整体:

-**一个对象类型**：消费者携带它为之编写的合同版本；提供者在该版本绑定它
  如果它接受它（`accepts`将参数向前映射，结果和状态返回），否则消费者等待
  "合同不匹配：v1，服务v3"。 形状是指印的,所以一个没有版本凸点的改变的形状被抓住.
-**一个注册表标记**：一个名称，一个版本和TypeScript类型的贡献和读取。 值在过程中
  无法指纹的东西（函数，组件）：当它们改变时碰撞版本是定义
  插件的规则，它的`accepts`适应旧的贡献。
-**注册表上的主机类型**（建议）：token 命名为它提供服务的类型（`hosts: ["web"]`），类型化，因此是一个worker
  构成web注册表的方面是类型错误和加载错误，而不是静默无操作。

合同文件在运行时只导入主机包（Chord，应用程序的API）；它提到的本机类型是仅类型的。

# 什么插件可以导入{#imports lede="Four kinds of import, each with one rule."}

| 进口 | 决心 | 版本由 |
| --- | --- | --- |
| 自己的文件（`./store.ts`） | 复制到其脚本中 | 插件本身 |
| 主机包(`@acme/app/v3`,`@earendil-works/chord/v2`,`react`) | 正在运行的进程的实例，共享 | 路径的版本;应用程序列出了它提供的内容 |
| npm包在其`dependencies`（`slugify`，第三方合同包）中 | 自己的`node_modules`，捆绑 | 已安装的版本 |
| 应用程序自己的插件（`../notes/contract.ts`），在同一个根 | 复制到其脚本中 | 同一修订版：一个存储库 |

需要应用程序的插件合同的第三方插件通过应用程序的API（核心合同）或
应用程序的发布包，作为它编写的版本的npm依赖项，从来没有从正在运行的插件
文件。 其他任何东西（基本代码的路径，未列出的版本，不在其依赖项中的包）都是构建错误。

# 设置和扩展{#settings lede="How the app configures its components without letting plugins override it."}

决定（"设置是参数，扩展是注册表"）：应用程序在启动时决定的是
组件的方面，基础代码构造，插件不能改变它:

```ts
const http = createHttp(server, { listen: { port: 8788 }, links: { path: "/chord", maxPayload: MiB }, closeTimeout: 10_000, onError }, ctx);
```

什么插件添加，而应用程序运行是一个注册表：路由，身份验证器，工具，面板。 组件可以提供两者
首先：会话索引将其索引器作为参数，如果
插件应该提供它们。

# 构建和评估{#build lede="Unchanged from slices 7c and 10: one build on the server, evaluation everywhere."}

只有服务器构建，因为只有服务器具有源。 `createPlugins`构建每一种，只需要
名称：每种类型的平台及其主机包名称。 每个进程都用自己的脚本来评估同类脚本
模块对象（服务器在`plugins.load`，一个工人在`workerMain`，一个页面在它的基本包），所以一个插件
共享该进程的Chord和API。 基本代码方面在插件旁边传递;他们不是插件，因为
它们关闭进程自己的值，从不重新加载。

# 类型和测试{#tools lede="Where types come from, and how a plugin is tested alone."}

类型来自导入的来源：相对文件和npm包在TypeScript中本地解析;应用程序的API
模块在应用程序包中为每个版本提供`.d.ts`。 在构建中没有类型检查（所有者：每秒
构建速度太慢）；编辑器作为作者类型进行检查，Agent可以作为工具运行`tsc`。

单独测试插件（建议）：`testPlugin(dir, { kind, stubs })`像生产一样构建插件，将其加载到
具有该类型的真实主机包的内存主机，并加载为它所依赖的合同提供服务的存根方面。 存根
是一个普通的方面;没有嘲笑框架。

# 开放问题{.epilogue lede="What is proposed here and still to decide."}

1. 按主机类型（`/v3`，`/v3/web`，`/v3/tui`）拆分的外部API。
2. 注册表 token 上的主机类型，在加载时键入和检查。
3. 单文件插件（`hello.worker.ts`，由文件命名）。
4. 第三方应用程序插件的合同：仅通过API模块，或应用程序的npm包。
5. 带有存根刻面的`testPlugin`。
6. 反转"插件按名称相互导入"（2026-10-31，上午），以支持应用程序内的相对路径
   和跨越它的npm依赖关系。
