---
title: 外观和主题：应用如何与插件共享其样式和组件
cover: 外观/和主题
kicker: 一个建议*Chordv2·2026-11-02
subtitle: 一个应用程序，一个笔记插件和一个陌生人的主题插件，在浏览器页面和终端
stats:
  - 1 | 主题注册表，由web和终端共享
  - 0 | 插件中应用程序组件的副本
  - 0 | 页面重新加载以切换主题
note: |
  2026-11-02由业主要求的重新设计会议的建议（"你能写一个关于
  你所设想的"）。 它建立在决定的规则上：应用程序的版本化API按主机类型分割，插件只导入
  该API，插件添加的注册表（`decisions.md`中的2026-11-01决定）。 这里什么都没有建;切片
  11（web和TUI）和slice13（应用程序包）是它将降落的地方。
colophon: 外观及主题*建议书·2026-11-02
---

# 开始之前{.preface}

Acme的notes应用程序有一个外观：侧边栏，带圆角的卡片，橙色口音，黑暗模式。 它自己的插件
在这个外观中绘制面板，陌生人的插件也应该如此。 然后有人想要一个单独的主题，并将其写为
个插件。 同样的应用程序也运行在一个终端，那里没有CSS文件，没有反应，只有文本和颜色。

接下来是三个问题。 插件如何在不携带自己的副本的情况下获取应用程序的组件和样式？ 如何
它风格自己的部分，使他们适合，而不踩其他插件？ 插件如何贡献一个主题
该应用程序，所有其他插件和两个表面拿起？

## 要知道的五件事

:::findings
1. **共享组件来自应用程序的API。**应用程序的API（`@acme/app/v3/web`）的web模块导出它们;
   它在base bundle中一次，每个插件都使用该实例。
2. **外观是设计标记。**颜色，半径和字体是页面上的CSS自定义属性（`--accent`，`--bg`）;
   应用程序的组件和每个插件的CSS都使用它们。
3. **插件自己的CSS是作用域的。**CSS模块（`notes.module.css`）保持自己的类名;构建已经
   收集和运送每个方面的样式表。
4. **主题是一个注册表中的数据。**`Themes`存在于应用程序的共享API模块中；一个条目为
   角色（口音，背景，文本，。..). Web将活动变量转换为CSS变量，将终端转换为颜色。
5. **一个插件像其他任何东西一样贡献一个主题。**它为`Themes`提供了一个条目;选择器显示它,
   选择它一次重新样式页面和终端，编辑插件重新样式他们在其推出。
:::

## 贯穿始终的单词

**应用程序的API**是插件可以导入的版本化模块集（`@acme/app/v3`，由每个主机类型共享，以及
`@acme/app/v3/web`，`/v3/tui`为一种）。 一个**主机包**是正在运行的进程向所有人提供一次的模块
插件。 **设计标记**是外观（重音颜色）的命名值，写成**CSS自定义属性**
(`--accent`)在web上。 一个**角色**是颜色的用途（重音、背景、错误），而不是颜色
本身。 主题是每个角色的一组值。 一个**注册表**是插件贡献的扩展点。

# 共享组件{#components lede="Why plugins import the app's components instead of bundling their own."}

插件的脚本是在没有应用程序的API的情况下构建的：它的导入保留为名称，并在加载时由页面回答
时间（决定"插件只导入应用程序的版本化API"）。 所以当应用程序从其web模块导出组件时,
每个插件都获得了非常相同的功能，从基本包中加载一次页面:

```ts
// src/api/v3/web.ts (the app)
export { Sheet, Button, List, Toolbar } from "../../web/components.tsx";
export { Panels } from "./panels.web.ts";

// plugins/notes/web.tsx
import { defineFacet } from "@acme/app/v3";
import { Panels, Sheet, Button } from "@acme/app/v3/web";

export default defineFacet((host, self) => {
	self.contribute(Panels, { title: "Notes", Component: () => <Sheet><Button>New note</Button></Sheet> });
});
```

接下来是两件事。 一个插件永远不会发布应用程序组件的副本，所以一个有20个插件的页面会加载它们一次。
当应用程序改进一个组件时，每个插件都会在应用程序下一次重新启动后显示改进，而不会被
重建。 改变形状的组件不兼容得到一个新的API版本，就像任何API一样。

# 看起来像 token{#tokens lede="One set of variables that the app's components and every plugin's CSS read."}

应用程序的样式表（base bundle的一部分）将外观定义为页面根上的CSS自定义属性:

```css
:root {
	--accent: #e8590c;
	--bg: #111317;
	--fg: #e8e8e8;
	--muted: #8a8f98;
	--radius: 10px;
	--font: "Inter", system-ui, sans-serif;
}
```

应用程序的组件只使用这些变量，从不固定颜色。 一个插件在自己的CSS中做同样的事情:

```css
/* plugins/notes/notes.module.css */
.card { background: color-mix(in srgb, var(--bg) 92%, var(--fg)); border-radius: var(--radius); }
.title { color: var(--accent); font-family: var(--font); }
```

```tsx
import styles from "./notes.module.css";
<div className={styles.card}><h2 className={styles.title}>Shopping</h2></div>
```

因为一切都读取变量，改变变量会改变一切：应用程序的组件和每个
插件的部分，一次，没有重新加载任何东西。 这就是主题便宜的原因。

## 保持插件分开

两个插件都写`.card { ... }`会复盖彼此的样式。 CSS模块解决了这个问题：esbuild给出了每个
`*.module.css`文件中的类是该文件唯一的名称，导入将返回映射。 已经建成了
将每个web方面的CSS收集到一个样式表中，在其脚本旁边提供，并在插件重新加载时交换，因此
除了《公约》，不需要任何新的东西。 普通的CSS文件仍然有效；它们的类名应该以
插件的名称。

# 终端{#tui lede="The same idea without CSS: components and colour roles from the app."}

终端没有样式表，但相同的拆分工作。 应用程序的终端模块导出其组件，建立在
应用程序选择的任何终端UI库，以及按角色进行主题查找:

```ts
// plugins/notes/tui.ts
import { defineFacet } from "@acme/app/v3";
import { Panels, Box, theme } from "@acme/app/v3/tui";

const render = (notes) => Box({ title: theme.fg("accent", "Notes"), lines: notes.map((n) => theme.fg("fg", n.text)) });
```

插件从不写入原始转义码;它要求一个角色（`accent`，`muted`，`error`），并且应用程序的查找轮流
活动主题的颜色进入终端支持的内容:真实的颜色,或最近的256种颜色.

# 主题作为注册表{#themes lede="One extension point, data only, read by both surfaces."}

主题为每个角色命名一种颜色。 角色，而不是表面：重音是页面和终端中的重音。 所以
注册表位于应用程序的**共享**API模块中，其条目是纯数据，可以安全地从任何主机导入:

```ts
// src/api/v3/index.ts (the app)
export type Theme = {
	id: string;
	name: string;
	mode: "dark" | "light";
	colors: { accent: string; bg: string; fg: string; muted: string; error: string; warning: string; success: string };
	web?: Readonly<Record<string, string>>;   // extra CSS variables: radius, fonts, shadows
	tui?: Readonly<Record<string, string>>;   // terminal-only overrides: a 256-colour fallback for a role
};
export const Themes = defineRegistry<Theme, readonly Theme[]>("acme.themes", { version: 1 });
```

该应用程序从自己的插件贡献其默认主题，就像任何其他贡献一样。 它的主题选择器列出了
注册表的当前条目;选择是用户首选项。

:::flow wide animate | A theme from a plugin reaches the page and the terminal through one registry.
row "Plugins" muted
box sol "solarized plugin" "contributes a Theme"
box app "app's theme plugin" "contributes the defaults"
row "Shared API" accent
box reg "Themes registry" "data: roles to colours" accent
row "Surfaces" blue
box web "web page" "active theme → CSS variables on :root" blue
box tui "terminal" "active theme → colours by role" blue
arrow sol -> reg "contribute"
arrow app -> reg "contribute"
arrow reg -> web "watch"
arrow reg -> tui "watch"
:::

**在web上**，页面观看`Themes`和用户的选择;当任何一个更改时，它都会写入活动主题的
颜色（及其`web`附加）作为`:root`上的CSS变量。 没有重新加载;浏览器重新绘制。

**在终端**中，应用程序的主题查找读取相同的条目;下一次重绘使用新的颜色。

# 一个主题插件{#plugin lede="What a stranger writes to add a theme, and what happens when they edit it."}

一个主题插件是最小的一种插件有：数据，贡献。 作为单文件插件（决定
"单文件插件"），它希望在每个表面上可见一个，共享数据:

```ts
// plugins/solarized.web.ts
import { defineFacet, Themes } from "@acme/app/v3";
import { solarized } from "./solarized-data.ts";   // or inline: single-file plugins import only the API
export default defineFacet((_host, self) => self.contribute(Themes, solarized));
```

由于单文件插件可能只导入应用程序的API，因此具有两个表面的主题要么是包含数据的两个文件
内联，或一个小目录插件（`plugins/solarized/`与`theme.ts`，`web.ts`，`tui.ts`）。

当它的作者改变一个颜色时，观察器会把插件标记为脏的；下一次推出会在服务器上重新加载它。
每个打开的页面和终端;注册表重新编译;使用Solarized重绘的页面。 没有页面重新加载，没有任何内容
屏幕丢失。

## 当应用程序更改其角色时

该应用程序在以后的版本中添加了一个角色（`link`）。 旧的主题不命名它。 注册表的版本保护这个：应用程序
将`Themes`转换为版本2，并通过从默认主题填充新角色来映射版本1条目。 一个古老的主题
继续工作，稍微不太完整;没有人的分页符。

# 插件不能做什么{#limits lede="Where the app's look ends and a plugin's begins."}

插件不能更改应用程序的基本样式表或其组件：这些是基本代码，由应用程序的
释放。 它可以贡献一个主题（应用程序的外观，重新值），用范围内的CSS样式自己的部分，读取
token，并通过像`Panels`这样的注册表放置UI。 这一行使一个页面与20个插件保持一致。
二十个作者，并保持一个坏的插件打破每个人的布局。

# 开放问题{.epilogue lede="What this proposal leaves to decide."}

1. **角色。**套件定义的固定设置（重音，背景，文本，静音，错误，警告，成功）或每个应用程序的
   自己的。 建议：套件定义了一个基本集，应用程序可以添加角色;主题至少填充基本集。
2. **`Themes`居住的地方。**在应用程序工具包（每个工具包应用程序获取它和CSS变量编写器）或在每个应用程序中。
   建议：工具包随选择者的首选项和编写者一起提供;应用程序添加角色及其默认值。
3. **光明与黑暗。**一个主题带有一个模式;按照操作系统的首选项选择用户的选择
   黑暗或光明的主题。 建议：是的，每个用户有两个选择（一个黑暗，一个光明）。
4. **主题中的字体和资产。**通过`web` extras允许使用插件资产的Url（构建服务
   它们），或仅颜色。 建议：允许，在页面的CSP（`font-src`，`img-src`自我）下。

# 参考{.appendix}

| 件 | 哪里 | 什么 |
| --- | --- | --- |
| 共享组件(web) | `@acme/app/v3/web` | React组件，基包中的一个实例 |
| 共享组件（终端） | `@acme/app/v3/tui` | 应用程序的终端组件和`theme`查找 |
| 设计 token | 应用程序的基本样式表 | `:root`上的CSS自定义属性 |
| 插件样式 | 插件中的`*.module.css` | 作用域的类名，随facet的脚本一起提供 |
| `Themes` | `@acme/app/v3`(共享) | 主题数据的注册表，由两个表面读取 |
| 主题插件 | `plugins/<name>.web.ts`、`.tui.ts`或一个目录 | 贡献一个`Theme` |
