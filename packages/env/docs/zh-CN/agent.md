# pi-env Agent

`pi-env agent`通过Radius使机器的所有者永久可访问，而不使用SSH：与
`pi-env serve`，作为用户服务运行，出站连接到所有者的Radius中继。 通过它所有者的Pi（p2）
在机器上运行pi-env会话，就像通过SSH（[protocol.md](protocol.md))，以及本机的本地HTTP
服务可以作为端口转发到达。 在Radius中，这样的机器是一种`env`的服务器行。

## 命令

```text
pi-env install [--gateway URL] [--code CODE | --code-stdin] [--name NAME] [--state DIR] [--no-service]
               [--service-name NAME] [--managed-by NAME] [--force]
pi-env enroll [--gateway URL] [--code CODE | --code-stdin] [--name NAME] [--state DIR]
pi-env agent [--state DIR]
pi-env status [--state DIR]
pi-env uninstall [--state DIR] [--keep-state] [--keep-registration] [--force]
pi-env paths [--state DIR] [--json]
```

没有命令的`pi-env`和具有未知选项的命令，打印这些行（stderr，退出代码2）：an
安装程序从他们那里学习这个pi-env是否有一个选项（`--managed-by`，`--keep-registration`），无论它是什么
版本。

`--state DIR`将Agent的每个文件保存在该目录中;没有它，它们会转到平台的目录,
或者留在`~/.pi/env`在那里注册的机器上（下面的"文件"）。

-`install`注册（下图），将运行的二进制文件复制到`<data>/bin/pi-env`（通过一个新文件，因此运行
  Agent的二进制文件永远不会写入），安装并启动用户服务，并打印为其最后一个stdout行
  `{"server_id", "organization_id", "public_origin", "service", "notes", "linger", "changed", "binary"}`：`service`是
  `systemd-user`，`launchd`，`schtasks`，`termux`，`none`之一;`notes`是所有者应该知道的（如何启动
  没有服务的Agent（失败的Agent，已停止且未再次启动的Agent），也打印
  到stderr;`linger`是systemd是否开启（`null`没有systemd，并且没有任何改变时）;
  `changed`是`false`只有当`install`什么都没有改变（下图）;`binary`是`replaced`或`kept`。 `--no-service`
  跳过服务(`service: "none"`)；`--service-name`命名服务（launchd默认为`dev.pi.env`,
  `pi-env`其他地方），用于一台机器上的多个Agent并用于测试。 `install`首先停止服务和任何
  使用此状态运行的Agent（并等待它退出），因此Agent无法将其旧授权写入新授权;
  然后它注册，替换二进制文件并再次启动服务。 使用`--no-service`，停止的Agent保持停止
  （一张纸条这么说）。 如果注册失败，则会再次启动以前的服务。
  -二进制文件：只有当没有`agent.json`记录没有`version`时，安装的二进制文件才会被替换，或者
    当运行二进制文件的版本较新时：版本的虚线比较，然后，一个版本的构建
    在构建时CI的（`1.10.0-build.202612181130`：`PI_ENV_BUILD`），提交的时间以UTC为单位，以分钟为单位；什么
    Mac应用程序和dl的碎片船）在发布本身之后，在早期版本之后的版本；任何其他版本
    后缀被忽略。
    一个相同或较新版本的已安装二进制文件被保留，因此在一台机器上有两个pi-envs（一个应用程序和一个
    checkout）永远不要来回替换彼此的二进制文件。 `--force`总是取代它;一个发展
    带有发布版本的checkout以这种方式安装其构建。
  -保留注册时没有任何更改（没有代码，相同的网关，凭据存在），二进制文件是
    保留，`--name`不存在或相同，没有`--force`，服务`install`将设置（相同
    样，`none`与`--no-service`，并同名）安装和`running`：然后`install`既不会停止也不会
    重新启动Agent，并打印`changed: false`，`binary: "kept"`，没有`notes`。 再次运行安装程序
    让 Agent 的会话保持不变。
  -`--managed-by NAME`记录谁在`agent.json`中安装了Agent（`managedBy`;Pi Roam通过`pi-roam`，an
    不用手工安装）。 没有它的安装会保留记录的值；只有一个新的值才会记录
    重新启动。 它只改变谁清理：Pi Roam的服务器卸载删除它管理的Agent。
-`enroll`只注册，并打印相同的JSON没有`service`，`notes`和`linger`。 它拒绝重新注册
  当Agent在此状态下运行时，`install`会重新启动Agent。
-`agent`在前台运行中继主机：服务运行什么。
- `status` 打印 `{enrolled, dataDir, stateDir, serverId, organizationId, principalId, gateway, name, publicOrigin,
  service: {kind, name, state}, relay, managedBy, version}`（未知时每项为 `null`），其中 `managedBy` 和
  `version` 是 `agent.json` 记录的值，`service.state` 为 `running`、`stopped`、`not_installed` 或 `unknown`，`relay` 则是
  agent 最近写入 `status.json` 的内容（`{relay: "connecting"|"connected"|"retrying"|"revoked"|"stopped", error?, pid,
  serverId, updatedAt}`）。agent 退出时会写入 `stopped` 及原因（`signal 15` 等）。
-`uninstall`取消注册机器，然后停止并删除服务，除非`--keep-state`，否则数据和
  态目录，并打印`{"uninstalled": true, "stateRemoved", "unregistered"}`。 要取消注册，它会停止
  Agent（因此它不能同时刷新其令牌）并撤销其自己的授予（RFC7009）:
  `POST <gateway>/v1/oauth/revoke`与`token=<refresh token>`，`client_id=pi-env`,
  `token_type_hint=refresh_token`；返回 200 即完成，Radius 会将机器登出，从而将其从
  Machines 视图删除。 `unregistered` 为 `false`，前提是没有带凭据的注册且指定了 `--keep-registration`，
  这就跳过了。 无法连接或返回 200 以外任何响应的网关会使卸载失败：不会
  删除任何内容，服务会重新启动（不是由服务启动的 Agent 保持停止），错误信息会提示 `--force`。使用 `--force` 时卸载继续，并且
  stderr说，机器保持在Radius处列出（所有者在Radius的Machines视图中删除它）。
-`paths`打印数据和状态目录和工具文件夹（在SSH上的部署将pi-env放在这个文件夹上
  机），各一条`name  path`线，或与`--json` `{data, state, tools}`。 它什么也改变不了。

网关默认为`https://radius.pi.dev`;`http://`网关（然后是`ws://`）用于本地开发和测试
并且只接受环回主机（`localhost`，127.0.0.0/8，`[::1]`）：`install`，`enroll`和`agent`拒绝任何
其他，因为 Bearer 令牌和会话将以纯文本形式穿越网络。

`https`网关通过TLS（aws-lc-rs的rustls）通过混合后量子密钥交换到达
X25519mlkem768当网关支持它时，如Radius所做的那样：通过经典密钥交换记录的会话可能是
一旦该曲线下降就解密，并且连接携带刷新令牌以及每个会话的命令和文件。
没有它的TLS1.3网关在同一往返中获得X25519（rustls也发送该共享）;p-384优先于
X25519和P-256仅当网关请求另一个组或使用TLS1.2时。

## 注册

-使用代码（`--code`或`--code-stdin`，它从stdin读取它，因此它不在进程列表中）：Agent
  生成一个小写的UUIDv4服务器ID，并在 `POST <gateway>/v1/oauth/token` 与
  `grant_type=urn:radius:params:oauth:grant-type:enrollment_code`,`client_id=pi-env`,`code`,`server_id`和
  可选`name`。
-没有代码：设备流程。 `POST <gateway>/v1/oauth/device`与`client_id=pi-env`,
  `scope=host offline_access`和`server_id`；验证URL和用户代码转到stderr；Agent轮询
  在给定的时间间隔（`slow_down`增加5s）具有设备代码授予的令牌端点，直到所有者批准或
  代码过期。
-令牌响应必须携带`organization_id`，`principal_id`（所有者）和刷新令牌;`server_id`和
  `public_origin`存在时被采取。
-保留已注册状态：没有`--code`，`install`和`enroll`重用其服务器ID和凭据（A `--name`
  更新名称）。 没有代码的不同`--gateway`运行设备流，该设备流始终使用新的服务器ID。
-一个代码总是重新注册，首先是状态的服务器ID（当注册到这个网关时），否则是一个新的。
  Radius有两种代码，Agent遵循其答案（代码在任一拒绝后保持可用）:
  -普通代码只注册新机器，并拒绝具有400`server_id_claimed`的已知ID：Agent赎回
    它再次与一个新的服务器ID，所以机器变成一个新的（stderr说服务器ID改变了）。
  -重新注册代码绑定到一台机器，并拒绝另一个ID与400`server_id_mismatch`和绑定
    `server_id`：Agent用那个ID重新兑换。 它的成功撤销了机器早期的赠款。

## 文件

他们去哪里是平台的惯例，至于每个Pi工具（[paths.md](paths.md));`pi-env paths`打印出来。

| 目录 | macOS | Linux、Android | Windows |
| --- | --- | --- | --- |
| 数据 | `~/Library/Application Support/Pi/env` | `~/.local/share/pi/env` | `%LOCALAPPDATA%\Pi\env` |
| 状态 | `~/Library/Logs/Pi/env` | `~/.local/state/pi/env` | `%LOCALAPPDATA%\Pi\logs\env` |

`--state DIR`将两者都放在`DIR`中，然后服务使用`--state DIR`运行Agent。 两个目录都有模式
0700. 每个文件都以原子方式写入（先写临时文件，再重命名覆盖）。

| 文件 | 目录 | 内容 |
| --- | --- | --- |
| `agent.json` | 数据 | `{gateway, serverId, organizationId, principalId, publicOrigin, name, service: {kind, name}, managedBy?, version?}`：`managedBy`谁安装了Agent（`install --managed-by`），`version` `bin/pi-env`的版本 |
| `credentials.json` | 数据 | `{access_token, refresh_token, expires_at}`（自纪元以来的毫秒），模式0600 |
| `forwards.json` | 数据 | `{forwards: [{id, port, name?, public?, tag?}]}` |
| `bin/pi-env` | 数据 | 服务运行的已安装二进制文件 |
| `task.xml` | 数据 | 仅限Windows:计划任务的定义 |
| `status.json` | 状态 | 运行中的 Agent 报告的中继状态（请参阅 `status`） |
| `agent.log` | 状态 | Agent 的日志，达到 1 MiB 时轮转到 `agent.log.1`（保留一代） |

在Linux和Android上，pi-env不读取`XDG_*`变量：每个命令都必须找到注册，无论它是从
一个登录shell，一个普通的`ssh host command`（p2如何运行`status`和`install`），cron或服务管理器，以及每个
这些设置变量不同，如果有的话。 跟随它们会让一个shell第二次注册机器
而另一个的`uninstall`什么都没有删除。 一个`XDG_DATA_HOME`或`XDG_STATE_HOME`将放置目录
其他地方在警告（stderr;Agent 日志）中命名。 macOS 不读取这些变量，而 Windows 的
`%LOCALAPPDATA%` 属于用户，在每个进程中相同。

在这些目录之前注册的具有`~/.pi/env/agent.json`（Windows `%USERPROFILE%\.pi\env`）的计算机保留
那个地方：没有`--state` pi-env使用`~/.pi/env`，就好像给出了`--state ~/.pi/env`（其中的每个文件，以及
服务不断传递`--state`），`pi-env paths`为两个目录打印它。 只有机器重新注册
使用平台的目录。 首先在平台的数据目录中注册：在那里注册的计算机
当较旧的pi-env稍后写入`~/.pi/env/agent.json`时保留它，因此它的服务永远不会切换到另一个
重新启动时注册。 通过SSH部署到`~/.pi/mobile/tools`的pi-env二进制文件留在那里；一个部署
将下一个放在工具文件夹中。

## 中继主机

Agent将p2大脑（`apps/p2/plugins/radius/brain.ts`）的主机端连接到Rust，其中继协议为
Radius(`packages/gateway/src/servers/protocol.ts`)。

- 它连接 `wss://<gateway>/v1/servers/<serverId>/connect?replace=1&name=<name>`，并携带 `Authorization: Bearer
  <access token>`，仅提供 `pi-server.host.v5`。名称取配置的名称，否则使用主机名。
-心跳：20秒后一个`ping`没有任何来自中继的消息，60秒后连接被视为丢失
  （挂钟时间，所以睡眠被立即注意到）。 重新连接退避从 1 秒开始，每次翻倍，最多 30 秒。
-替换：关闭的主机以 1012“server host replaced”被另一个具有相同 server ID 的 Agent 替换；
  它不带 `replace` 重新连接，因此中继返回 409，直到另一个连接消失，
  它再次替换并连接。
-令牌：访问令牌在5分钟内到期时刷新（`grant_type=refresh_token`），并在
  网关为它回答了401;返回的刷新令牌替换存储的令牌。 用400或401拒绝刷新
  意味着机器被删除（删除后，主机连接回答401`invalid_token`和刷新
  `invalid_grant`)：Agent记录它，报告`revoked`，并每5分钟重试一次。 失败了
  刷新仍然有效的令牌会继续使用它，调用者也会在另一个刷新时使用它。 在它之前
  刷新时，Agent检查`credentials.json`是否仍然持有它加载的刷新令牌：如果没有，机器是
  再次注册，并且Agent退出（服务以新状态再次启动它），而不是写入它的旧
  授予新的.
-所有者是`{kind: "user", id: principalId, organization_id: organizationId}`。
-当主机套接字丢失时，每个通道都以它结束，因为中继使它们失效。

`connection_open`处理如下:

| 频道 | 处理方法 |
| --- | --- |
| `ws`,no `forward`,no `request`,no `public_origin`,所有者（Pi客户端的通道） | env频道(下) |
| `http`或`ws`与`forward`，所有者或匿名者 | 转发Agent（下图），其来源检查和访问者限制 |
| `http`,无`forward`,业主 | 404`text/plain`"这台机器运行pi-env没有Pi。" |
| 其他任何东西（浏览器的WebSocket到机器自己的来源，成员，服务帐户，匿名没有转发，`stream`） | `connection_close` 1008 |

浏览器的WebSocket到机器自己的来源携带`request`和`public_origin`;它永远不是env通道,
因此，该网站上带有所有者cookie的页面无法访问计算机的会话。

### Env频道

Agent打开通道的套接字，`/v1/servers/<serverId>/channels/<connection_id>`与子协议
`pi-server.channel.v1`和 Bearer 令牌（在401之后用刷新的令牌重试一次；失败被回答
用`connection_close`1011，所以中继一次失败客户端的升级）。 客户端的第一条消息必须是
文本头`{"type":"pi-env","token":"<1 to 64 lowercase hex digits>"}`在30秒内；Agent用二进制回答
消息`PI-ENV <token>\n`，然后运行一个会话，就像`serve`在stdio上所做的那样：客户端二进制消息是
它的输入，每个输出帧作为一个二进制消息出去。 丢失或无效的头部，或后面的短信,
用1008关闭通道。 当通道结束（或30秒不发送任何东西）时，会话启动的所有内容都会
被杀了，与 stdin 结束相同。 停止Agent（SIGTERM，SIGINT，SIGHUP）会杀死每个会话的命令。
会话是独立的；每个会话都在自己的线程上运行，就像`serve`所做的那样（没有异步运行时）。

Env通道会话具有操作`forwards`，`forwardSet`和`forwardRemove`（[protocol.md](protocol.md),
"Forwards"），并且`hello.features`列出`forwards`。 他们的`hello.exe`命名Agent的二进制文件（服务运行
`<data>/bin/pi-env`)，一个客户端用`process`运行启动`pi-env http`([http.md](http.md))。

### 转发Agent

命名forward的通道转到该forward的`localhost:<port>`（首先是127.0.0.1，然后是::1），作为p2的
`#openForward`做:

-未知转发回答404"此端口转发不存在（任何更多）。"（HTTP）或被拒绝与1008
  （WebSocket）。 匿名通道（没有主体，来自公共`pub--`源）仅到达标记为公共的转发;
  其他人看起来不为人知。
-匿名访问者一次最多获得8个WebSocket通道和32个HTTP请求（`src/agent/visitors.rs`）：Radius
  为一台机器提供32个WebSocket客户端和128个HTTP请求，包括所有者的请求，因此访问者不能全部接收它们。
  除此之外，WebSocket被1008拒绝，这释放了中继的插槽，并且请求回答了503。 业主的
  通道不计入其中。当转发被移除、改到另一个端口或停止公开时，其访问者
  通道（WebSocket 和进行中的请求）立即以 `connection_close` 1008 结束；所有者的通道保留。
-所有者的渠道被拒绝时，他们的`Origin`是一个页面，不得使用所有者的访问
  (`src/agent/origin.rs`)。 所有机器的所有前向源共享一个域，该域没有公共后缀，因此在
  任何人的转发都与所有者的站点相同，浏览器发送所有者的`SameSite=Lax`视图cookie
  它的要求。 一个WebSocket，其`Origin`既不是forward自己的来源，也不是另一个`fwd--` forward
  机器被拒绝与1008(客户端的升级得到403). `Origin`为GET和HEAD以外的请求
  另一个Radius页面（另一台机器的转发，任何`pub--`转发）回答403"此页面可能不会将请求发送到
  这个端口前进。";其他网站仍然可以发布（OAuth `form_post`回调，支付重定向），因为他们的
  跨站点请求无论如何都不会有松懈的cookie. 匿名通道没有凭据，也不会被检查。
-`Host`是`localhost:<port>`;等于forward的公共原点的`Origin`变为`http://localhost:<port>`;
  `X-Forwarded-Host`和`X-Forwarded-Proto`命名公共来源。 逐跳标头和客户端地址
  标头 `Forwarded`、`X-Forwarded-For` 和 `X-Real-IP` 会被删除。
-不能按原样写入的请求头（方法不是大写字母，具有
  除了可见的ASCII，带有CR，LF或NUL的标头值，格式错误或冲突的`Content-Length`）答案
  400（HTTP）或用1008（WebSocket）拒绝。
-HTTP：一个带有`Connection: close`的HTTP/1.1请求。 使用`Content-Length`的请求保留它，最多得到
  许多body字节;一个没有的是分块的，除了GET和HEAD，它们没有body。 一个打破框架的身体
  （超过`Content-Length`，在它之前的一个结束，任何一个GET或HEAD的身体没有一个）结束通道：没有它
  作为自己的请求到达本地服务器。 请求体字节在写入本地服务器后记入中继；响应体字节
  以最多256kib的帧发送,从不超过中继的窗口未确认. 一个`Location`开头
  `http://localhost:<port>`或`http://127.0.0.1:<port>`（后跟无，`/`或`?`）指向公共原点。
  没有任何监听，或者在响应头之前失败，回答502"这个端口N上没有任何监听
  机器。"；以 `connection_close` 结束信道。 对于 Radius 会拒绝的响应标头，回答
  502“本机端口 N 上的服务器返回了无法传递的响应。”：状态码不在
  200-599（101，999），或超过15KiB的`response`控制消息（Radius关闭主机套接字，并与每个
  通道和每个会话的命令，对于一个超过其16KiB `maxControlMessageBytes`）。 所以没有本地应用程序
  答案，也不是访问者所回答的任何东西，都可能使机器失去连接。
-WebSocket：本地套接字首先打开，只提供客户端的第一个子协议，通过10秒超时
  握手（连接从一开始就属于通道，所以一个结束的通道将其切割）;然后通道
  插座。 要么失败被拒绝与1011。 消息以两种方式传递不变，而close则以其代码传递。
  本地服务器的握手答案保留在Agent程序中；没有一个到达主机套接字。

背压：每个套接字的写入器阻塞，而其TCP连接不需要更多，因此缓慢的中继或客户端减慢
本地源，而不是增长Agent的内存。 请参阅`src/agent/ws.rs`了解读者如何等待而不持有
插座的锁。

## 服务

| 系统 | 服务 | 已验证 |
| --- | --- | --- |
| Linux操作系统 | systemd用户单元`~/.config/systemd/user/<name>.service`运行`<data>/bin/pi-env agent`（`Restart=always`，`RestartSec=2`），`daemon-reload`，`enable`，`restart`;然后`loginctl enable-linger $USER`，当失败时发出警告。 没有用户systemd（`systemctl --user show-environment`失败）：`none`，带有`nohup`和crontab `@reboot`指令 | 编译（aarch64和x86_64musl的clippy）;不运行 |
| macOS的 | LaunchAgent `~/Library/LaunchAgents/<label>.plist`（`RunAtLoad`，`KeepAlive`，`ThrottleInterval`5），`launchctl bootout`然后`bootstrap`在`gui/$UID`，其他`user/$UID`（没有GUI会话，通过SSH） | 是：`test/agent-launchd.test.ts` |
| Windows | 当前用户登录时的计划任务`<name>`（`InteractiveToken`，没有时间限制，每分钟在失败时重新启动），使用`schtasks /Create /XML`从UTF-16任务XML创建，以`schtasks /Run`开始 | **未验证**：可编译（clippy，x86_64-pc-windows-msvc）；Agent 运行时可能显示控制台窗口 |
| 安卓(Termux) | `~/.termux/boot/<name>`（需要Termux：Boot应用程序）和一个立即启动，分离;崩溃后没有重新启动 | **未验证**：编译（aarch64-linux-android的clippy） |

登录环境（POSIX）：服务以裸环境启动（launchd的路径为`/usr/bin:/bin:/usr/sbin:/sbin`）。
在启动时，在任何其他线程之前，Agent运行`$SHELL -l -c 'env -0'`（来自`SHELL`的shell，否则密码
database,else `/bin/sh`;stdin from `/dev/null`)并将该环境作为自己的环境，因此命令看到路径an
SSH登录给出。 它读取直到输出结束，或者在shell退出后200毫秒（登录文件的后台作业
started可能会保持输出打开），或者最多10s。 没有结果，它会保留自己的环境并记录原因。 确实如此
这在每次启动时，无论服务是否启动它，因此登录文件的更改将在下一次启动时应用。

## 偏离v1规范

-使用代码注册遵循Radius的重新注册答案（`server_id_claimed`，`server_id_mismatch`;请参阅
  "注册"），而不是总是使用新的服务器ID。
-`install --service-name NAME`是一个补充：测试需要一个自己的标签，它允许每个用户多个Agent。
  `agent.json`记录服务（`service: {kind, name}`），所以`status`和`uninstall`找到它。
-正向Url没有尾随斜杠（p2自己的正向视图添加一个）。
-`forwards`项目总是带有`public`（布尔值）；`url`和`publicUrl`不存在，而机器的来源是
  未知。
-登录环境是在`agent`的每个POSIX开始捕获的，而不仅仅是在一个服务下。

## 发展

`npm run build:daemon`构建`daemon/target/debug/pi-env`。 Agent 测试使用模拟的 Radius
（`test/fixtures/agent-relay.ts`：OAuth端点，带有通道套接字和HTTP信用的主机协议v5）并运行
pi-env通过它与`Connection`和一个小桥（`test/fixtures/agent-bridge.ts`）进行会话:

```sh
npx vitest --run test/agent.test.ts
PI_ENV_TEST_LAUNCHD=1 npx vitest --run test/agent-launchd.test.ts   # macOS: loads and removes a real LaunchAgent
```

LaunchAgent测试是选择加入的，因为它在用户的launchd域中注册了一个作业（macOS将其宣布为新的
背景项）。 在Windows上跳过Agent测试。 从macOS交叉检查其他目标需要一个c编译器
对于AWS-LC（aws-lc-rs，rustls的密码学），例如`zig cc -target <triple>`作为`CC_<target>`。
