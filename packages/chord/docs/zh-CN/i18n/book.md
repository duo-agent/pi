---
title: 说各种语言：应用工具包中的i18n
cover: I18n/在应用套件
kicker: 一个建议*Chordv2应用工具包·2026-11-02
subtitle: 应用程序及其插件如何在代码中一次性编写文本，并以每个查看器的语言显示它们
stats:
  - 1 | 函数一个插件调用:t(key,...args）
  - 0 | 代码之外的消息文件
  - 0 | 重新加载页面以切换语言
note: |
  2026-11-02业主要求重新设计会议提出的建议（"i18n也需要成为应用程序的一部分
  套件";"需要代码示例"）。 它从mini-lit的`src/i18n.ts`（代码中的类型化目录）开始，并将其调整为
  单独构建的插件，重新加载live并在多个主机上运行。 接受2026-11-03并在切片后建造
  11，有三个改进（一个贡献是一个列表，每个渲染方面贡献其插件自己的目录,
  `t`为每台主机绑定）：design.md §23"消息和语言"是当前的声明。
colophon: 说各种语言*提案·2026-11-02
---

# 开始之前{.preface}

Lena在德语中使用p3;她的同事Tom，她的会议嘉宾，读英语。 Notes插件显示"New note"
给汤姆，给莉娜，在同一个服务器服务的同一页上。 一位法语翻译后来将法语添加到
应用程序和每个插件，而不触及任何一个。 而当莉娜切换到法语，没有什么重新加载：
在她的屏幕上的文字变化，半写的消息停留。

mini-lit已经很好地完成了第一部分：消息是TypeScript对象，键控和类型检查，因此缺少
德语文本是编译错误。 三件事不会继续下去：它的消息是一个由
声明合并（单独构建的插件不能共享），语言生活在`localStorage`和切换
重新加载页面，并且每个文本都在显示的位置格式化，当服务器格式化消息时，这会中断
两种语言的两个观众。

## 要知道的五件事

:::findings
1. **消息停留在代码中，**每个插件：`defineMessages("notes", { en: {...}, de: {...} })`返回一个类型化的`t`。
2. **值可以是函数，**表示复数和参数；日期和数字通过`Intl`。
3. **语言是贡献：**一个`Translations`注册表添加一个语言到任何插件，包括应用程序。
4. **语言是用户首选项，**默认情况下从浏览器或系统区域设置;切换重新呈现现场。
5. **服务器和工作人员从不为人们格式化文本：**他们发送密钥及其参数，以及每个查看者的客户端
   用自己的语言呈现它们。
:::

## 贯穿始终的单词

**消息**是一个带有密钥（`newNote`）的文本。 一个**目录**是一种语言的一个插件的消息。 A
**命名空间**是目录所属的插件。 A**locale**是一个语言标签(`de`,`pt-BR`)。

# 代码中的消息{#messages lede="Each plugin defines its own messages and gets a typed function back."}

```ts
// plugins/notes/messages.ts
import { defineMessages } from "@p3/app/v1";

export const t = defineMessages("notes", {
	en: {
		newNote: "New note",
		empty: "No notes yet",
		count: (n: number) => (n === 1 ? "1 note" : `${n} notes`),
		saved: (title: string, at: Date) => `Saved "${title}" at ${formatTime(at)}`,
	},
	de: {
		newNote: "Neue Notiz",
		empty: "Noch keine Notizen",
		count: (n) => (n === 1 ? "1 Notiz" : `${n} Notizen`),
		saved: (title, at) => `„${title}“ um ${formatTime(at)} gespeichert`,
	},
});
```

```tsx
// plugins/notes/web.tsx
import { t } from "./messages.ts";

function NotesHeader({ count }: { count: number }) {
	return <h2>{t("count", count)} <button>{t("newNote")}</button></h2>;
}
```

第一个目录（`en`）定义键及其参数类型;每个其他目录必须具有相同的键
相同的签名，所以一个缺失的德语文本，一个键中的错字或一个错误的参数是一个类型错误，而不是一个空白
生产。 `t("count", "3")`不编译。 命名空间（`"notes"`）将两个插件的`empty`分开。

函数复盖了普通字符串不能复数形式（`count`），以正确的词序排列的参数（`saved`将
英文和德文都是第一名，但另一种语言可能不是），以及性别或语言需要的情况。
复数规则超出一个和许多使用`Intl.PluralRules`;日期，时间和数字使用`Intl.DateTimeFormat`和
`Intl.NumberFormat`与查看器的区域设置，通过两个小助手（`formatTime`，`formatNumber`）读取
当前区域设置如`t`。

# 语言作为贡献{#translations lede="Adding French to the app and every plugin without editing them."}

插件提供其作者所说的语言。 其他一切都可以来自任何人，作为贡献:

```ts
// plugins/french/web.ts (a translation plugin)
import { defineFacet, Translations } from "@p3/app/v1";
import type { MessagesOf } from "@p3/app/v1";
import type { t as notes } from "../notes/messages.ts";   // the notes plugin's keys, for the type check

const notesFr: MessagesOf<typeof notes> = {
	newNote: "Nouvelle note",
	empty: "Aucune note",
	count: (n) => (n <= 1 ? `${n} note` : `${n} notes`),
	saved: (title, at) => `« ${title} » enregistrée à ${formatTime(at)}`,
};

export default defineFacet((_host, self) => {
	self.contribute(Translations, { namespace: "notes", locale: "fr", messages: notesFr });
	self.contribute(Translations, { namespace: "app", locale: "fr", messages: appFr });
});
```

- `MessagesOf<typeof t>`给出了一个翻译插件确切的密钥和签名，以填补，从插件
  翻译（导入的类型，在构建时擦除）。
- 目录可能是部分的：缺少的密钥返回到该语言基础的插件自己的目录（`pt-BR`到
  `pt`），然后到第一个目录（`en`），一键一键。 回退在日志中报告一次，因此间隙是可见的。
- 同一命名空间和区域设置的两个贡献：第一个由插件名称获胜，另一个报告（
  冲突的注册表规则）。
- 插件自己的目录是其内置的贡献;翻译插件也可以复盖其中一个（a
  更好的德语），与`override: true`明确贡献。

## 一个文件，每个主机

注册是每个主机：一个贡献存在于其方面做出的主机上。 法国目录从
web facet仅存在于浏览器页面中。 因此，插件将其消息保存在一个共享文件`messages.ts`中，每个
呈现文本导入的方面（web和TUI方面;worker在使用`t.message`构建消息时也是如此）,
翻译插件也将其目录保存在一个共享文件中，并从呈现的每个方面贡献它:

```ts
// plugins/french/fr.ts: the catalogs, written once
export const notesFr: MessagesOf<typeof notes> = { newNote: "Nouvelle note", /* ... */ };
// plugins/french/web.ts and plugins/french/tui.ts: the same two lines each
export default defineFacet((_host, self) => self.contribute(Translations, { namespace: "notes", locale: "fr", messages: notesFr }));
```

服务器和工作人员只有在他们自己生成最终文本（电子邮件，推送通知）时才需要目录;
然后他们的方面也贡献了他们，文本以他们的偏好以收件人的语言呈现。
目录从不通过链接传播：它们包含函数。

# 选择语言{#locale lede="Per viewer, defaulted from the device, switched live."}

语言是用户首选项，与用户的其他首选项（套件的每主体文档，如
的主题选择），所以它跟随一个人跨设备:

-**默认值：**浏览器在web上的`navigator.languages`，TUI中的系统区域设置，与
  区域设置任何目录提供.
-**切换：**应用程序的设置显示可用的区域设置（所有目录的联合）;选择一个写入
  偏好。 `t`从一个可监视的地方读取当前的区域设置；反应组件通过一个钩子，TUI重新渲染
  通过其范围重绘。 没有重装。

```tsx
// any web component
const { t, locale } = useMessages(notesMessages);   // re-renders when the locale or a translation changes
```

当翻译插件被编辑和推出时，注册表重新编译，打开的页面显示新的文本，如
有主题。

# 来自服务器的文本{#server lede="Why the server sends keys, not sentences."}

服务器和工人也产生人们阅读的文本：一个通知（"工人未能启动"），一个工具卡的
摘要，一个状态行，一个错误。 如果工人为莉娜格式化"Notiz gespeichert"，汤姆也会读德语:
两者都看着相同的对象状态。

所以对象携带消息作为数据，每个客户端呈现它们:

```ts
// plugins/notes/contract.ts: a member of the Notes object's state holds a message as data
lastSaved: opt(obj({ namespace: str(), key: str(), params: arr(unknown()) })),

// plugins/notes/worker.ts: the object writes the key and its parameters, never a sentence; the same `t` builds it
import { t } from "./messages.ts";
await self.tx(async (tx) => {
	(await tx.draft(status)).lastSaved = t.message("saved", note.title, note.at);   // typed: key and arguments checked
}, ctx);

// plugins/notes/web.tsx: each viewer renders it in its own language
const notes = useHold(Notes, { session });
const text = notes.lastSaved && t.render(notes.lastSaved);   // typed against the notes catalog
```

`t.message`返回针对第一个目录键入的`Message<"notes">`纯数据`{ namespace, key, params }`:
`t.message("saved", 42)`和`t.message("svaed", ...)`是类型错误。 `t.render`只需要`Message<"notes">`。 跨越一个
链接合同的成员是一个通用的消息模式，所以`t.render`在运行时检查命名空间和密钥，并
显示未知密钥。 写入器和读取器被类型检查；它们之间的跳跃被检查在
运行时。

对于其他任何到达人们的东西也是如此：应用程序的notices对象存储`{ namespace, key, params }`
每个通知，一个工具卡的摘要携带一个，一个错误显示给用户携带一个代码和参数。

参数是纯数据（字符串，数字，ISO日期），因此它们像任何状态一样交叉链接。 什么是永远不会
翻译：模型的提示和模型自己的答案（对话的语言是用户的业务与
模型），日志行（对于开发人员，英文），错误代码。 显示给人们的错误*消息*遵循相同的规则
作为通知：一个代码加上参数，由客户端呈现。

# 开放问题{.epilogue lede="To decide."}

1. **键或英文文本作为键。**英文文本（`"Copy"`）的迷你钥匙，读起来很好，不需要钥匙
   名称;命名键（`newNote`）在重新编写英文时仍然存在。 建议：命名键，与英文目录
   作为真理的源泉。
2. **用于翻译的文件格式。**代码目录最适合开发人员和Agent；人工翻译人员可能需要
   JSON或PO文件。 建议：现在没有文件;一个小工具可以将插件的目录导出为JSON并导入它们
   当有人需要时，回到翻译插件。
3. **从右到左的语言。**页面从区域设置`dir`;应用程序的CSS使用逻辑属性
   (`margin-inline-start`)。 建议：套件在根上设置`lang`和`dir`;组件是应用程序的。
4. **TUI的区域设置。**来自系统区域设置，由用户的首选项复盖，如web。

# API简介{.appendix}

| 件 | 哪里 | 什么 |
| --- | --- | --- |
| `defineMessages(namespace, catalogs)` | 应用程序的API（共享） | 类型化`t(key, ...args)`,`t.render(message)` |
| `MessagesOf<typeof t>` | 应用程序的API（类型） | 翻译必须填写的密钥和签名 |
| `Translations` | 应用程序的API（共享注册表） | `{ namespace, locale, messages, override? }` |
| `useMessages(t)` | 应用程序的web模块 | 区域设置或翻译上的钩子重新呈现更改 |
| `formatTime`, `formatNumber` | 应用程序的API | 查看器区域设置中的`Intl`助手 |
| 区域设置首选项 | 套件的每本金偏好 | 从设备默认,切换现场 |
| `{ namespace, key, params }` | 对象状态和通知 | 消息作为数据，由每个客户端呈现 |
