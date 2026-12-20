---
title: p3：功能集和工作包（设计会议准备）
cover: p3/功能
kicker: 会议准备·P3Chordv2*2026-11-03
subtitle: P2今天做了什么（在图片中），p3应该首先发布什么，手，同步和插件API如何适合，以及第一个切入工作包
stats:
  - 28 | 今日p2的特色区域
  - 21 | p2中面向模型的工具
  - 78 | 根据p3插件API检查编码Agent扩展示例
  - 12 | 拟议的工作包
note: |
  由2026-11-03会议的重新设计会议撰写，来自p2的三次研究
  （`apps/p2` at `b7af55ace`），编码Agent的扩展示例和p2的环境和半径代码
  (`/tmp/p3-prep/features.md`,`extensions.md`,`envs.md`)、业主须知及阿明2026-11-02年度总结
  会议。 Chordv2的切片1-13构建（包括应用程序包）;切片11（web和TUI）正在构建。 一切
  标有"提议"供会议决定。
colophon: p3功能集和工作包*会议准备·2026-11-03
---

# 开始之前{.preface}

p2在手机上按功能增长：33个插件，大约65,000行，一个web shell和一个TUI。 p3是它的重写
ChordV2，有一个应用工具包，已经给主机，工人，http与会话和配对，插件与版本
Api，文件和导出。 会议的工作是决定p3首先运送什么，等待什么，以及工作如何分裂。

其中一些是昨天解决的（Armin的总结）：sessions sync to R2through Radius by commit log,the session index
是一个复制的Chord表，每个主机类型通过注册表加载插件，并主动连接。 业主
补充：语音等待；环境转为手；继续在半径上的本地会话是核心；子 Agent和
切换是在，工件是可疑的;插件API保持足够小以发展。

## 要知道的十件事

:::findings
1. **建议的基础：**会话（删除），Agent和对话，子 Agent，历史和切换，代码模式,
   shell命令、模型和登录、提示资源、工作区（读取和查看）、文件索引、状态和通知,
   搜索索引,web外壳和TUI,手,会话同步和继续半径.
2. **稍后提出：**语音，终端（需要通道和手），工件，端口转发，聊天模式和客人
   共享，MCP和`tool_search`。
3. **手取代SSH拨号的守护进程：**一个长寿命的守护进程拨号服务器（或半径），由一个
   配对代码，并在一个多路复用的WebSocket上携带p2现有的守护程序协议。
4. **同步握手需要驱动程序标识。**两台机器写一个会话都推"从半径的最后
   seq"并默默地发散;每个会话的一个epoch或租约（Chord的规则S7）关闭它。
5. **索引有两个写入器**一旦一个会话继续在半径上；三个选项，一个推荐（从
   会话存储）。
6. **工具在基地:**`read`,`write`,`edit`,`bash`,`codemode`,`subagent`,`team`,`agent`,`conversations`,
   `history_*`，位置工具，`rename_session`，`send_file`;工件，端口和`reload_plugins`等待或更改。
7. **一个CLI，没有环境变量：**`p3 serve`，`p3 tui`，`p3 hand`，`p3 owner-link`，`p3 install`;设置为
   参数和文件，每个应用程序包。
8. **插件API v1是七个集群，**几乎所有已经存在：Durable的扩展，一个`Conversation`
   合同,输入转换,环境和模型,问题,UI注册表,状态对象.
9. **石蕊试纸测试：**所有78个编码Agent扩展示例都是可表达的;Doom需要两个小修复（帧分裂
   在TUI桥中，一个大型插件资产的路径）；来自worker和原始终端所有权的流帧确实如此
   不合身，按设计。
10. **十二个工作包，**与p3的骨架上的应用工具包和会话/索引/同步核心第一。
:::

## 整个使用的单词

A**hand**是连接到p3服务器或Radius并提供执行（命令）的机器上的守护进程,
文件，观看，终端）。 一个**驱动程序**是允许一次写入会话存储的单个主机；
**副本**遵循其提交。 一个**时代**数字驱动程序更改。 **索引**是会话元数据的表
（标题，状态，空闲状态）会话列表读取。 **App kit**是Chord的`startApp`/`startWorker`层。

# 图片中的p2{#pictures lede="What each feature area looks like today, on the web, the phone and in the terminal."}

所有的内容都是发明的（一个小商店项目，老板达纳，一个客人），模型是一个假的供应商的，工具运行
对于真实的演示存储库。 剧照来自桌面和手机上的网络以及TUI;剪辑循环。

## 会议

{{img:sessions-list-desktop.webp|The sidebar: sessions grouped by directory, subagent counts, footer buttons.}}
{{img:sessions-drawer-phone.webp|The drawer on the phone, a subagent expanded.}}拢潞{{img:sessions-create-phone.webp|A new session on the phone.}}
{{img:sessions-create-directory-picker.webp|The directory picker for a new session: environment, path, folders, recent.}}
{{img:sessions-options-sheet.webp|The session sheet: title, share, working directory, pin, archive.}}
{{img:tui-session-selector.webp|The TUI's session selector, subagents threaded under their session.}}

## 对话和Agent

{{clip:clip-streaming.mp4|Sending a question: thinking, a read card, a table and code stream in.}}
{{img:conversation-thinking.webp|A turn with thinking expanded and read, write and edit cards.}}
{{img:conversation-edit-diff-card.webp|An edit card with its diff.}}
{{img:conversation-bash-card.webp|A bash card with its output, then the answer.}}
{{img:conversation-streaming.webp|While an answer streams: the busy dot, the Steer composer, the stop button.}}
{{img:conversation-transcript-phone.webp|The transcript on the phone.}} {{img:conversation-model-picker-phone.webp|The model sheet on the phone.}}
{{img:conversation-cost-sheet.webp|The cost sheet: totals, cost and cache hits per response.}}
{{img:tui-transcript-tools.webp|The same agent in the TUI: thinking, tools, the answer, editor and footer.}}

## 子 Agent，历史和切换，代码模式

{{img:subagents-spawn-and-report.webp|A spawned subagent in the parent's transcript, and its report.}}
{{img:subagents-conversation.webp|The subagent's own conversation, selected in the sidebar.}}
{{img:history-handoff-card.webp|A handoff: the continuation text, then a new context.}}
{{img:history-search-card.webp|history_search with its hits.}}
{{img:codemode-card.webp|A code mode script with three nested tool calls.}}

## Shell命令和聊天模式

{{img:shell-command-tui.webp|A shell command run from the TUI with its output (the web can only show it).}}
{{img:chatmode-two-people.webp|Chat mode: owner and guest talk, an @pi mention gets a digest and an answer.}}

## 共享、设备、提供商

{{img:sharing-sheet.webp|The share sheet: read-only and read/write links, a connected guest.}}
{{img:sharing-join-page.webp|Joining through a share link.}} {{img:sharing-guest-view-phone.webp|The session as the guest sees it.}}
{{img:devices-sheet.webp|The devices sheet (the one-time token masked).}}
{{img:providers-login.webp|A provider's login methods.}}

## 工作区，@完成，终端

{{clip:clip-workspace-review.mp4|Changes, a diff, a line comment, Send all; the agent answers the review.}}
{{img:workspace-files.webp|Files: tree, sizes, upload.}}
{{img:workspace-changes.webp|Changes: branch, uncommitted files, commits.}}
{{img:workspace-search.webp|Text search across the project.}}
{{clip:clip-at-completion.mp4|@ completion in the composer.}}
{{img:terminals-web.webp|A web terminal panel with tabs and a key row.}}
{{img:tui-slash-changes-diff.webp|The TUI's /changes diff (read-only).}}

## 环境，工件，附件，搜索

{{img:environments-panel.webp|The environments sheet: SSH environments and the ports entry.}}
{{img:artifacts-preview.webp|An artifact in the sandboxed preview.}}
{{img:attachments-message.webp|A message with an image attachment.}}
{{img:search-results.webp|Sidebar search: message hits for "rounding".}}

## 状态、通知、日志、语音、端口

{{img:status-footer-viewers.webp|The composer footer: model, viewers, cache hit rate, cost, context.}}
{{img:notices-owner-notice.webp|An owner notice after a worker was killed, with Show logs.}}
{{img:logs-sheet.webp|The logs sheet following the server's log.}}
{{img:voice-sheet.webp|The voice sheet (later in p3).}}
{{img:ports-panel.webp|The ports panel without Radius (later in p3).}}

## Web shell和TUI

{{clip:clip-phone-sheets.mp4|The phone: drawer, switching sessions, the session sheet, the share sheet, Back.}}
{{img:webshell-phone-sheet-2-directory.webp|The sheet stack on the phone: a second sheet pushed on the first.}}
{{clip:clip-tui-palette.mp4|The TUI's F1 palette: filter, run a command, the model selector.}}
{{img:tui-slash-commands.webp|/ command completion in the TUI.}}
{{img:tui-theme-picker.webp|The TUI's theme picker with preview.}}{{img:tui-theme-light.webp|The light theme.}}

未显示：克隆和fork（仅限TUI，不运行），SSH环境连接（捕获中没有网络），Radius和
公共端口（关闭），正在使用的语音（没有麦克风），dev模式重新加载丸，提供商OAuth流。

# p2今天，并提出削减{#features lede="Every feature area, what it is, and where it goes in p3."}

尺寸是p2中的非测试线。 "Base"表示p3的第一个版本；"later"表示专为、后构建；"drop"表示
没有结转过来。

| 面积 | 它的作用 | p2尺寸 | 建议 |
| --- | --- | --- | --- |
| 会议 | 按机器和目录列出，创建，重命名，固定，存档，重新定位，克隆，分叉，未读，自动标题 | 2,186 | **base**，加上删除和会话分支（`/tree`）;在web中克隆和分叉 |
| 对话和Agent | 成绩单，发送，引导，跟进，发件箱，停止，模型和思考，成本，压实 | 3,682+web2,700 | **基地** |
| 子 Agent，一次性Agent，跨会话消息 | 命名后台Agent，`team`，`agent`来自脚本，`conversations` | 2,182 | **基地**（所有者："真棒"） |
| 历史与交接 | 压实后重新阅读较早的条目，用延续递出 | 533 | **基地** |
| 代码模式 | 将工具调用为嵌套持久调用的脚本 | 155 + Durable | **基地**（小，Durable拥有它） |
| Shell命令 | 对话环境中的`!cmd`和`!!cmd` | 在聊天中 | **base**，web too（tui仅限今天） |
| 聊天模式 | 人说话无转，`@pi`提到 | 876 | 后来 |
| 分享及嘉宾 | 共享链接、访客姓名、撤销 | 1,047 | 稍后（应用程序包的用户和邀请复盖开始） |
| 设备和所有者登录 | 所有者链接、设备cookie | 684 | **base**，由app kit的登录和配对取代 |
| 模型、凭据、提供者登录 | 选择器，范围，API密钥，OAuth流 | 3,828 | **基地** |
| 设置 | `settings.json`，热装 | 87 | **基地** |
| 提示资源 | AGENTS.md，技能，模板，在会话的环境中阅读 | 958 | **基地** |
| 工作空间 | 文件、git状态、差异、搜索、查看注释 | 2,655+web1,341 | **基地**（阅读和审查;稍后上传） |
| 文件索引和`@` | 排名文件完成 | 242 | **基地** |
| 终端机 | 网络中的分离PTYs，ghostty-vt | 3,518 | 后来(渠道,手) |
| 环境和位置 | SSH环境，目录选择器，Agent移动自己 | 2,546 | **底座，重新设计为手** |
| 工件和文件 | 附件，`send_file`，带有预览的版本化工件 | 1,713 | 附件和`send_file`基础（app kit `Files`）;稍后的工件 |
| 搜索 | 标题和消息侧栏搜索(FTS5) | 775 | **base**over the index;稍后通过相同的同步机制进行消息文本搜索 |
| 地位和存在 | 忙,任务,使用,观众,工人故障 | 566 | **基数**(提供索引) |
| 日志和通知 | 所有者日志查看器，通知 | 487 | **基地** |
| 声音 | 客房、驳船、语音服务 | 3,770+蟒蛇 | 后来(业主) |
| 半径中继和端口转发 | 脑WebSocket，最多50个转发 | 2,000 | 中继**基地**（作为手/同步链接），稍后转发 |
| Web外壳 | PWA，工作表，导航，重新连接 | 9,252 | **基地**，在slice11上重建（"外观和感觉很棒"） |
| 图伊 | 启动器，沙箱，40个命令，主题，键绑定 | 6,720+发射器 | **基地**第11片 |
| 开发和重新加载 | 主管，脏标记，重新加载工具 | 468+脚本 | **基地**作为应用程序套件的"应用更改";主管去 |
| 假提供者，`PI_MOBILE_*`别名，`P2_DEV_RESUME` | 测试和遗留剩菜 | 218 | 下降,下降 |
| `tool_search`,MCP | 未安装在p2中 | - | 后来 |

粗糙的边缘p3不应该继承：特性只在TUI（shell命令，克隆，叉，紧凑，新上下文），没有
会话删除，没有TUI侧的终端和语音，从代码（语音路由，TUI注释）漂移的文档，
插件加载器在重新加载时的模块泄漏（由Chord的插件组件解决）。

# 手{#hands lede="Environments turned around: the machine connects to the server, not the other way."}

## P2的作用

p2的服务器和工作人员通过SSH按需启动守护进程（`pi-env`），每个会话和每次使用一个连接（四个
连接池：每个worker，目录选择器，连接测试，终端主机）。 守护进程是
无状态并在其连接安静后30秒杀死其命令。 它的帧协议（exec，files，watch,
文件列表，PTYs）不依赖于SSH。

## What a hand is(proposed)

|  | p2的守护进程 | 手 |
| --- | --- | --- |
| 谁拨号 | 服务器，通过SSH | 手，通过WSS，到服务器或半径 |
| 需要 | sshd，密钥，计算机的网络路径 | 仅出站HTTPS |
| 一生 | 每个连接 | 一个服务（systemd，launchd，Termux：Boot），重新连接 |
| 安装/安装 | 在每次启动时部署和验证 | 安装一次，签名的更新 |
| 机器身份 | SSH主机密钥 | 一个手键对，注册一次 |
| 联系 | 每个会话和使用一个 | 每只手和服务器一个，多路复用 |

-**注册：**`p3 hand enroll <server>`显示一个代码；所有者在UI（应用工具包的设备）中批准它
  配对）;服务器固定手的公钥;两侧显示的指纹。 在手板上撤销。
-**可达性：**一只手直接到达拥有者自己的服务器（局域网，自己的隧道）或通过半径，中继
  手到任何一个主机驱动一个会话（追加销售：没有隧道设置；半径也可以提供沙盒机器
  和自己的手）。
-**协议：**P2在WebSocket上的守护进程协议，形状不变；两个变化：几个会话共享一个
  连接（取消，句柄和背压每个会话），和断开启动宽限期，而不是
  杀死所有的东西（分离的命令和PTYs在重新连接时重新连接；这将终端主机的工作移到
  手）。
-**绑定：**会话的位置变为`{ hand, cwd }`；一个服务器对象保存手连接和
  `HarnessEnvironments`条目将手id解析为执行环境；工人通过服务器的
  链接。 SSH机器作为服务器拨号的手保持可能。
-**离线：**需要离线手的操作失败，模型看到一个明显的错误；手的状态显示
  会话列表中。

# Session同步和索引{#sync lede="What was decided yesterday, and the three gaps it leaves."}

## 决定

Worker从事件更新会话索引并将其发送到服务器；会话通过Radius同步到R2:
Radius报告每个会话的最后一个序列号，pi从那里上传提交日志;R2保存SQLite文件
和提交日志，一个SQLite Durable对象应用它们;会话有一个所有者id;索引是一个Chord表
像会话一样复制，其行仅在元数据，会话空闲和子 Agent空闲更改上更新。

Chord v2具有以下部分：在每个提交的事务中编写的版本化发件箱，导出存档，批量应用
拒绝差距和分歧,出口和进口每个地址(应用工具包). 缺少（同步层）：上传和修剪,
时代,在断电后拉回,分裂,从档案开始.

## 差距1：谁是司机

两台机器都写入会话x（笔记本电脑恢复它，而Radius继续它）。 两者都要求半径的最后一个
seq，两者都从那里上传;Radius适用于先到达的任何一个，并拒绝另一个为"不遵循"。 该
副本现在已经分歧，没有人知道。

**建议：**每个会话的驱动程序epoch，由Radius分发。 一个上传命名它的时代;一个旧的时代被拒绝;
被拒绝的副本成为一个新的会话（Chord的规则S7：拆分，从不回滚，因为工具已经运行）。
"在Radius上继续"是一个划时代的变化：本地驱动程序等待空闲，上传尾部和会话的文件,
Radius碰撞epoch并从其存储中启动Agent，本地端变为副本或关闭。 后面是
倒过来。

## 差距2：索引的两位作者

当会话在Radius上继续时，Radius将写入其索引行，本地服务器也是如此。

| 选项 | 如何 | 成本 |
| --- | --- | --- |
| a.每个作者一个索引 | 每个主机保持自己的索引，半径合并每个所有者，最新的时代赢得每行 | 第二个合并规则 |
| b.从会话存储派生的行 | 每个主机都从会话自己的提交中计算会话的行 | 完全没有索引同步；每个主机都需要会话的提交 |
| c.标记`{ epoch, seq }`的行 | 半径保持每行最高 | 行必须携带其源位置 |

**推荐：**（b）会话提交存在的地方（Radius拥有所有提交），在本地行上有（c）的标记
服务器为它驱动的会话写入，因此没有会话存储的列表仍然正确排序。

## 差距3：还有什么动作

存储之外的文件（上传、发送的文件、应用工具包的`Files`）必须在批次命名之前作为blob同步
他们，R2作为他们的家。 在半径上继续进行会话的模型访问和秘密：半径自己的模型，或
所有者的提供者密钥存储在半径(决定). 本地提示资源（设备的`AGENTS.md`，技能）必须读取
通过手或同步。 关闭的会话没有worker：服务器读取会话的发件箱而不启动它，或者
启动它同步。

## 同步示例

`packages/chord/test/examples/60-session-sync/`（未提交，在`/home/badlogic/pi-sync-ex`）播放决定
协议与Chord的真实存储件（发件箱，`applyBatch`，导出档案）和一个小的内存中替身
半径。 其输出，一步一步:

```text
1. laptop s1: lastSeq 4 outbox floor 0
2. sync: uploaded 1..4, Radius at 4, trimmed through it
3. laptop s1: lastSeq 6 - sync: uploaded 5..6, Radius at 6, trimmed through it
4. laptop s2: lastSeq 3 outbox floor 3 - sync: archive uploaded (737 bytes), Radius imported it at 3
   laptop s2: lastSeq 4 - sync: uploaded 4..4
5. Radius takes over, epoch 2; Radius writes seq 7
   stale laptop: lastSeq 7 - push: refused for an old epoch: this copy is now s1~split@6
5b. no epoch check - stale push: refused: does not follow seq 7
   stale sync: nothing to send, Radius at 7 - outbox floor 7       (its own commit 7 trimmed)
   stale:  ... 5 assistant: (stale laptop) added a different test
   Radius: ... 5 assistant: (on Radius) added a test                (same seq, different data)
6. laptop takes epoch 3, pulls 7..7: same values: true; its next commit syncs at epoch 3
```

:::sequence animate | The decided handshake (steps 1-3), then continuing on Radius (5) and back (6).
actor laptop "laptop" "driver, epoch 1" accent
actor radius "Radius" "replica per session"
laptop -> radius: which sessions do you have?
radius --> laptop: s1 at seq 4, epoch 1
laptop => radius: commits 5..6 (epoch 1)
radius --> laptop: s1 at seq 6 (acknowledged: trim through 6)
divider "continue on Radius"
radius -> radius: epoch 2, Radius drives, writes seq 7
laptop -> radius: commit 7 (epoch 1)
radius --> laptop: refused: old epoch (the copy splits)
divider "back to the laptop"
laptop -> radius: take epoch 3
laptop => radius: pull 7..7, apply
:::

它显示了什么：握手工作，只有尾部移动;会话半径从存档开始;没有
第二个作者的提交被无声地丢失（5b），与他们分裂；收回一个会话是一个拉加上一个
时代。 还有一个发现：`applyBatch`拒绝，而主机保持商店开放，所以同步层停止会话的
worker，应用，重新启动它（决定2026-11-02：通常在那一刻没有任何东西运行）。 这个例子列出了九件事
它的替身假装同步层必须建立（认证握手，持久的时代，批处理线格式,
重试，流引导与文件，DO和R2侧，继续围栏，分裂的新id，后拉回
功率损耗）。

# 分支和子 Agent上下文{#branches lede="pi's /tree, fork and clone, and subagents that start from the parent's context."}

pi分支三种方式;p2有两种，仅在TUI中:

| 圆周率 | 它的作用 | p2 |
| --- | --- | --- |
| `/tree` | 会话内部的分支：选择一个较早的消息，编辑并重新提交;旧的分支保留;留下一个分支可以将其汇总到输入的一个 | 失踪 |
| `/fork` | 来自较早用户消息的新会话 | 仅限TUI，仅限主要对话 |
| `/clone` | 作为新会话的活动分支的副本 | 仅限TUI |

Durable已经有构建块：`conversation.fork(at)`在同一会话存储中创建一个会话，
共享到`at`的每个条目，而无需复制。 建议为p3:

-**Base：**编辑较早的消息分叉那里的对话（会话中的分支）;分支列表切换
  在它们之间;叉和克隆到一个新的会话;所有在web和TUI.
-**稍后：**一个完整的树导航器和分支摘要。
-**索引和同步：**分支是一个会话存储中的对话，所以同步免费携带它们;索引
  标记活动分支并告诉来自子 Agent的分支。

**具有父级上下文的子 Agent**(所有者,2026-11-02):`subagent({ action: "spawn", ..., context: "inherit" })`
在持有生成调用的助理消息之前的最后一个条目处分叉父会话。 孩子
知道父级知道的一切;它的模型，工具和位置可能不同;使用相同的模型，共享前缀是
通常是一个提示-缓存命中，否则全额支付（该工具的描述是这样说的）。 基地在p3。

# {#tools lede="p2's 21 model-facing tools, and which ship with p3."}内置工具

| 工具 | p2插件 | 建议 |
| --- | --- | --- |
| `read`, `write`, `edit`, `bash` | 编码-工具(Durable) | 基地 |
| `powershell` | powershell的 | 基础（递延工具，Windows手） |
| `codemode` | 代码码 | 基地 |
| `agent`（来自脚本） | Agent | 基地 |
| `subagent`, `team` | 子 Agent | 基地 |
| `conversations` | 对话 | 基地 |
| `history_search`, `history_read`, `history_handoff` | 历史 | 基地 |
| `location_envs`, `location_dirs`, `location_move` | 地点 | 基地，重命名周围的手（`hands`，`hand_dirs`，`move`） |
| `rename_session` | 会议 | 基地 |
| `send_file` | 发送-文件 | 基础（在应用程序套件的`Files`上） |
| `artifact` | 人工制品 | 后来（所有者：也许没有那么有用） |
| `ports` | 港口 | 后来（与前锋） |
| `reload_plugins` | 开发工具 | base作为所有者的"应用更改"工具，而不是绑定到结账 |
| `tool_search` | Durable | 后来(与MCP) |

每个工具都是应用程序自己根中的插件，因此它们中的任何一个都可以被删除，替换或添加，而无需触摸base
代码（应用程序工具包的规则：基本代码是API，引导程序和开始数据方面）。

# 运行p3{#running lede="Starting the server, the CLI, themes and keybindings."}

## CLI（建议）

一个二进制，`p3`，没有环境变量（app kit决策）;设置是数据中的参数或文件
目录。

| 命令 | 是否 |
| --- | --- |
| `p3 serve [--data-dir <dir>] [--host <addr>] [--port <n>]` | 启动服务器(`startServer`);打印一次性所有者链接 |
| `p3 owner-link` | 打印正在运行的服务器的新所有者链接（通过所有者令牌文件） |
| `p3 tui [url] [--pair]` | 沙盒TUI;在同一台机器上，它使用所有者令牌文件，其他设备配对 |
| `p3 hand enroll <url>`, `p3 hand run` | 将此计算机注册为手，运行它（或安装服务） |
| `p3 radius login` | 将服务器标记为Radius（设备代码） |
| `p3 install <git:...|npm:...>` | 将插件安装到用户的根目录中 |
| `p3 export <session> <file>`, `p3 import <file>` | 应用程序套件的`exportData`/`importData`（正在运行的会话不会停止） |

数据目录默认为`~/.p3`。 它的文件：`settings.json`，`models.json`，`auth.json`（锁定）,
`AGENTS.md`,`skills/`,`prompts/`,`plugins/`(用户的根目录),服务器存储,每个会话工作者的目录,
`owner-token`，`logs/`。 特定于插件的配置移入插件对象（文档）而不是更多文件。

## 主题和键绑定

主题遵循外观和主题建议（决定2026-11-02）：将标记设计为web上的CSS变量，角色
TUI，一个`Themes`注册表插件有助于，每个用户一个黑暗和一个光明的选择。 键盘绑定：命令是
具有默认键的注册表项（具有`when`条件的p2的`TuiCommands`，78个绑定id）;用户的复盖
生活在首选项文档中（每个用户，像任何数据一样同步），而不是在每个客户端上的文件中;web得到相同的
具有自己的密钥处理的命令注册表。

# 插件API {#api lede="The smallest surface that still expresses everything the coding agent's extensions do."}

## 规则

提供一些东西，每个稳定：API提供的东西，它必须保留（在导入路径中进行版本控制，`@p3/app/v1`）。 每个
下面的集群是Chord、Durable或p2中已经存在的注册表或合同；p3v1发布这些和
没有别的了。 不携带旧扩展API的遗留概念：CLI标志、事件总线、RPC模式UI、`hasUI`
检查，"破坏性开关"门，`pi.exec`在本地运行，无论环境如何。

## 七个集群

| 集群 | 主机 | 机制 | 封面 |
| --- | --- | --- | --- |
| A.Agent轮到 | 工人 | Durable的`Extension`在`HarnessExtensions`：工具，`beforeTool`/`afterTool`，`beforeRequest`，节，包装，`onYield`，`afterRun`，`beforeCompact` | 20个示例：hello，permission-gate，protected-paths，tool-override，plan-mode，todo，custom-compaction，。.. |
| B.会话控制 | worker对象 | `Conversation`合约：`submit`，`configure`，`append`（类型化条目），`compact`，`fork`，`rename`;状态：忙，Agent，使用 | send-user-message,file-trigger,session-name,preset,handoff,qna,... |
| C.输入 | 工人 | `InputTransforms`注册表（在模型之前重写或回答输入） | 输入-转换，内联-bash |
| D.环境和模型 | 工人，服务器 | `HarnessEnvironments`(ssh,gondolin,hands as种类),`HarnessModels`(提供者,虚拟模型),`LoginProviders` | ssh，gondolin，自定义提供商，jev-路由器 |
| E.询问用户 | 服务器对象、UI呈现器 | 来自worker代码的`Questions.ask`;每个UI类型的`QuestionKinds` | 许可门、问题、问卷、定时确认、项目信任 |
| F.UI | tui，web | 注册表：`Commands`（斜杠，调色板，键），`ToolRenderers`，`EntryRenderers`，`Slots`（页眉，页脚，状态，小部件），通过UI上下文叠加，编辑器扩展点 | 每个仅UI的例子，游戏 |
| G.国家和常设行为 | 任何 | `local`对象拥有本土派，状态文档 | 文件触发器的观察家，冈多林的VM，游戏保存 |

```ts
// a plugin with a tool, a gate and a renderer: plugins/todo/
// worker.ts
self.contribute(HarnessExtensions, { name: "todo", tools: [todoTool], hooks: [hook(ToolTask, { beforeTool: guard })] });
// tui.ts
self.contribute(TuiToolRenderers, { todo: { call: (args) => todoCall(args), result: (r) => todoList(r.details) } });
self.contribute(TuiCommands, { "todo.show": { slash: { name: "todos" }, run: (ui) => ui.overlay("todos", new TodoView(ui)) } });
// web.tsx: the same registries with React components
```

## 石蕊试纸

所有78个示例映射到七个聚类（`/tmp/p3-prep/extensions.md`中的表）。 混合剂和
UI拆分为worker facet和共享合约文件的tui/web facet：需要对话框的工具会询问
`Questions`对象，适用于任何客户端，多个客户端或无客户端。

-**蛇，太空入侵者，井字脚趾：**一个命令加上`tui.ts`中的复盖和`web.tsx`中的画布，引擎在
  共享文件，保存在用户键控文档中。 适合今天。
-**厄运：**适用于TUI中的两个修复：沙盒桥在64KiB上限为一个框架，厄运框架约为160KB
  （在转义边界拆分写入），并且沙箱没有文件或网络，因此大型插件资产（4MB WAD）
  需要一个记录的"我的插件的资产"路径（分块读取通过插件的服务器方面）。
-**不适合，通过设计：**从工作人员流35FPS帧到客户端（对象携带状态;需要通道）,
  引擎状态在就地重新加载（需要显式保存），原始终端所有权（`interactive-shell`
  成为终端视图；终端通知需要启动器动作）。

## V1遗漏的内容

编辑器替换（仅限扩展点），原始提供者流事件和响应头，叉钩，
`turn_start`挂钩，一个事件总线。 每个都有一个或两个示例;当一个真正的插件需要它时添加。

# 工作包{#packages lede="A first cut, in dependency order, for the meeting to rearrange."}

| # | 包裹 | 包含 | 取决于 |
| --- | --- | --- | --- |
| 1 | p3骨架 | `startServer`与p3的API v1模块（共享，web，tui，worker），应用程序根中的核心插件，`p3` CLI | Chord切片11-13 |
| 2 | 会话和对话 | Durable在Chord商店，会话生命周期与删除，会话合同，子 Agent，历史和切换，代码模式，shell命令 | 1 |
| 3 | Session指数 | 索引表，元数据和空闲更改的工作程序到服务器更新，会话列表，在其上搜索 | 2 |
| 4 | Session同步到半径 | 发件箱上传和修剪，时代，拉回，分割，文件作为blob，继续半径和背部 | 2、3、半径边 |
| 5 | 半径侧 | 每个会话SQLite做，提交日志和SQLite在R2，时代，同步握手，手中继 | 与4 |
| 6 | 手 | 守护进程作为出站服务，通过配对注册，多路复用协议，断开连接后重新附加，服务器手池，`HarnessEnvironments`类，SSH作为手类 | 1 |
| 7 | Web外壳 | p2的布局和流程重建在切片11（"外观和感觉伟大"），主题 | 1，切片11 |
| 8 | 图伊 | p2在slice11的沙盒上的TUI，框架拆分，插件资产路径，键绑定和主题 | 1，切片11 |
| 9 | 型号和设置 | 目录、凭据、提供者登录流、设置、提示资源 | 1 |
| 10 | 工作空间 | 文件，git，diffs，搜索，审查评论，文件索引和`@`，通过手 | 6 |
| 11 | 插件API v1和文档 | 在`@p3/app/v1`中发布的七个集群，创作指南，将示例移植为石蕊（hello，permission-gate，todo，plan-mode，snake，doom） | 1, 2, 7, 8 |
| 12 | 访问和状态 | 所有者、设备和配对（应用套件）、通知、日志、状态和状态 | 1 |

后来：语音，终端（通道和手），工件，端口转发，聊天模式和客人共享，MCP和
`tool_search`。

# 开放问题{.epilogue lede="To decide in the meeting."}

1. 建议的削减:基地与以后每个地区(第一表).
2. 司机身份:每个会话的时代,由半径分发,有冲突的分裂?
3. 有两个写入者的索引：派生行加上`{ epoch, seq }`标签，还是其他选项之一？
4. 谁同步关闭的会话（服务器读取其发件箱或启动其工作程序）？
5. 存储之外的文件作为r2上的blob，在其批处理之前上传？
6. 模型和秘密会议继续在半径：半径自己的模型，或所有者的钥匙存储在那里？
7. 手：通过Radius作为驱动程序的中继，并且可能一只手一次服务于本地服务器和Radius？
8. 手是否通过断开连接（吸收p2的终端主机）保持命令和终端活动？
9. 手动安装和更新:签名二进制,服务安装,版本协商.
10. 对于没有服务的机器来说，SSH是作为一种手型的吗？
11. 插件API v1：列出的七个集群，以及明确遗漏的内容？
12. 工作包所有者和订单。

# 来源{.appendix}

| 资料来源 | 什么 |
| --- | --- |
| `/tmp/p3-prep/features.md` | p2的特征区域，包括文件、大小、工具、粗糙边缘；CLI、环境变量和数据文件 |
| `/tmp/p3-prep/extensions.md` | 所有78个扩展示例，能力矩阵，带有草图的集群，硬案例 |
| `/tmp/p3-prep/envs.md` | p2的环境和半径链接，Chord的同步件，同步和手草图，开放问题 |
| `apps/p2/docs/p3-functions/` | 功能图（部分过时） |
| `packages/chord/docs/` | 设计、决策(2026-11-02会议摘要)、应用工具包和插件模型、主题 |
