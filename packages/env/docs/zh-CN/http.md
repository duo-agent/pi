# pi-env http

`pi-env http`从它运行的机器为另一台机器上的客户端发出HTTP请求。 客户端（Pi Roam）
通过pi-env连接到达计算机，但某些服务器只能从该计算机访问：其上的服务器
`localhost`，或机器上的VPN内的一个。 通过`pi-env http`，客户端的请求从机器离开
像运行在那里的程序一样到达这些服务器。

示例：Pi Roam在笔记本电脑上运行；机器`gpu`在公司VPN内；MCP服务器在
`https://mcp.corp.internal/mcp`。 笔记本电脑无法解析该名称。 Pi Roam通过其在`gpu`上启动`pi-env http`。
现有的pi-env连接并向其发送`POST https://mcp.corp.internal/mcp`;请求从`gpu`离开，里面
VPN，并且响应通过相同的连接回来。

它是一个通用的传输通道：它知道HTTP，而不是MCP或任何其他协议。 Pi Roam的第一个用户是MCP服务器
在`mcp.json`文件中以URL命名，并带有OAuth登录；其他（模型提供程序只有机器到达，获取
内部文档）可以使用相同的。

## 为什么是模式，而不是操作

`pi-env http`是相同二进制的第二种模式，与`pi-env hold`一样，不是`pi-env serve`的操作:

-`serve`的协议和Agent的会话保持原样;从不使用HTTP的客户端不会支付任何费用。
-客户端通过现有的`process`操作启动它（[protocol.md](protocol.md))，所以它工作在每个
  具有`process`的连接：SSH，Radius机器的Agent，沙箱。
-它的线程，套接字和内存是一个自己的进程，`process`与连接一起杀死。
-它没有增加任何权威：任何可能在机器上运行`process`的人都可以在那里运行`curl`。

## 启动

```text
pi-env http --token <hex>
```

它使用 [protocol.md](protocol.md) 的协议，在 stdin 和 stdout 上通信：同步行 `PI-ENV <token>\n`，以及
相同的帧、取消和活动（每 5 秒 ping 一次；30 秒未收到任何内容或 stdin 结束后退出）。
`serve`，Agent的会话和此模式共享该代码（`daemon/src/link.rs`）。 只有`hello`，`http`和
`httpCredit`存在；任何其他操作在`EINVAL`中失败。 它的`hello`列出了`features: ["http"]`。 stderr是诊断文本。

客户端通过`hello`查找二进制文件，`exe`在每种模式下报告运行二进制文件的完整路径。
通过SSH，客户端知道它部署到的路径；在Radius机器上，Agent的二进制文件是由它的所有者安装的
（`install`将其复制到`<data>/bin/pi-env`），因此客户端询问。

## 操作

以请求主体为有效负载的`http { method, url, headers, timeoutMs? }`（无：空）发送一个请求。

-`url`是绝对的`http`或`https` URL，具有ASCII主机和百分比编码路径，正如`URL`类所写
  它；其中的凭据（`user@`）被拒绝（它们应放在标头中），并且片段被删除。 错误消息
  永远不要重复URL，也不要重复代理变量的值：两者都可能携带凭据。普通的 `http` 可发往
  对任何主机：呼叫者选择了它。 （Agent自己的网关连接只允许`http`环回；该规则是
  网关的，而不是这种模式的。）
-`method`和标头名称是token 字符，标头值不带CR，LF或NUL;其他任何东西都是`EINVAL`。
-`headers`是`[name, value]`对的列表，按顺序发送。 模式会补充 `Host` 和 `Content-Length`
  当不存在时（`Content-Length` 针对有正文的请求，或没有正文的 `POST`、`PUT`、`PATCH`，与 Node 一致）。 一个给定的
  不是有效载荷长度的`Content-Length`和任何`Transfer-Encoding`都是`EINVAL`：正文会完整发送。
  它没有添加`Accept-Encoding`，因此服务器发送调用者要求的内容，并且模式从不解压缩。
-`timeoutMs`是一个截止日期，直到最终响应头：等待名称，连接，
  代理隧道，TLS握手，发送请求，以及前面有任何临时响应的头部（默认）
  30 000). 缓慢到达的响应标头或无休止的临时响应也会在截止时间结束，并返回 `ETIMEDOUT`。一个值
  这不是一个正数，或者对于系统的时钟来说太大，是`EINVAL`。 正文本身没有大小限制。
  取消请求（类型5）在`aborted`的任何时候中止它，关闭它的套接字，同时也关闭正文
  到达。
-不遵循重定向：`3xx` 会像其他响应一样返回。

当它运行时，请求会产生以下事件：

1. `{ kind: "head", status, headers }`一次，`headers`接收到的`[name, value]`对的列表（大小写中的名称,
   重复的名字保持分开，`Set-Cookie`包括在内）。 跳过`101`以外的临时`1xx`响应。
2. `{ kind: "body" }`事件，其有效载荷是正文的下一个字节（每块最多 256 KiB），如下所述
   删除传输帧（按长度分块，或直到服务器关闭；块大小行或
   最多 8 KiB，最多 64 KiB 的 trailer（拖尾字段））;没有别的改变。

正文事件在**window**内流动：请求可能发送1MiB的body字节，并且仅在客户端授予时发送更多
他们用`httpCredit { target, bytes }`（`target` `http`请求的id），立即回答`{}`并到达
顺序，如`processWrite`是（`EBADF`一旦请求完成，客户端忽略）。 客户端授予字节
当它的读者把它们拿走的时候，一个没人读取的正文就会停在机器上的窗口，而不是填充客户端的
内存；服务器然后像管道已满一样等待。当超过 4 MiB 的输出尚未发送时，正文事件也会等待，
与 serve 相同。

结果 `{}` 表示正文已完整接收。错误码沿用 Node 的命名：`ENOTFOUND`（名称无法解析）,
`ECONNREFUSED`，`ECONNRESET`（也是在响应完整之前关闭的服务器），`ETIMEDOUT`（截止日期），`EPROTO`（an
无效响应，或拒绝隧道的代理），`aborted`（已取消）和其他套接字的同类
(`EHOSTUNREACH`，`ENETUNREACH`，`EPIPE`，……). TLS失败是`ERR_TLS_CERT_ALTNAME_INVALID`（证书名称）
另一台主机），`UNABLE_TO_VERIFY_LEAF_SIGNATURE`（没有受信任的签发者）或`EPROTO`，原因在`message`中。

请求主体包含在有效负载中，因此它最多是一个帧的大小，而不是其JSON（约16MiB）。 流式传输
当调用方时，请求主体是后来的添加（`httpWrite`、`httpEnd`、`processWrite`和`processCloseStdin`）
需要一个。

## 连接

-**仅HTTP/1.1**（作为ALPN `http/1.1`提供），通过TCP，与`https`的TLS。 一次最多运行64个请求;
  后来的人等待一个自由的地方（等待不计入`timeoutMs`）。 请求的线程以它结束,
  除了解析名称和连接的那个不能中断：停止的请求停止等待
  它，一旦系统的解析器或当前的连接尝试返回，它就结束，不尝试进一步的地址。
-**重用：**在一个http/1.1的响应之后，用长度或块框，并且两边都有`Connection: close`,
  每个源（和Agent）的连接保持30秒，或者服务器的`Keep-Alive: timeout`在
  这是更短的，最多64个连接。 对一个服务器（一个MCP会话）的请求序列支付一个
  TLS握手。 在重用之前，模式检查服务器是否尚未关闭连接（没有读取，没有
  甚至它的结束）;无论如何保持连接失败的请求不会重试。 空闲连接超过他们的时间是
  每5秒关闭一次，也是在没有请求的时候。
-**证书：**操作系统的信任存储，通过`rustls-native-certs`阅读（macOS的钥匙串与
  他们的信任设置，Windows的证书存储，Linux发行版的CA捆绑;`SSL_CERT_FILE`和
  `SSL_CERT_DIR`替换它），因此机器信任的公司自己的CA是可信的。 Mozilla的根只使用
  当证书存储根本没有证书时（一个最小的容器）。 密钥交换更喜欢X25519MLKEM768，作为
  Agent的网关连接。 没有撤销检查。
-**代理：**环回主机（`localhost`，127.0.0.0/8，`::1`）总是直连，不管变量怎么设置：代理
  其他地方无法到达本机的`localhost`，并且不能看到发送到那里的请求（及其令牌）。
  其他主机采用模式环境的代理，因为`curl`读取它们：`https_proxy`用于`https` Url，`http_proxy`用于
  `http` URLs（首先是小写名称，然后是大写名称；空值未设置），没有`ALL_PROXY`。
  `https`以绝对形式通过`CONNECT`，`http`。 代理地址为 `[http://][user:password@]host[:port]`，端口
  1080当none给出时（作为curl）;凭据作为`Proxy-Authorization: Basic`发送。 只有 `http://` 代理受
  支持：另一个方案（`https://`，`socks5://`）失败将与`EINVAL`一起使用它的请求，命名
  变量，但不是它的值。 `no_proxy`
  （无论是哪种情况）列出直接运行的主机，用逗号或空格分隔：`*`为所有主机，一个名称为自己和名称
  在它下面（一个前导`.`被忽略），一个IP地址或一个范围（`10.0.0.0/8`，`fd00::/8`）。 客户端通过
  环境机器自己的程序得到（`process`与`inheritEnv`）。
- **限制：**响应标头最多 64 KiB 和 256 个标头（`daemon/src/http1.rs` 的读取器，
  与 Agent 共用）。

## 代码

-Rust:`daemon/src/http/`:`mod.rs`（模式：帧、64 个位置、`httpCredit`）,`request.rs`(一个请求),
  `connections.rs`（连接，TLS，空闲连接），`credit.rs`（正文窗口），`cancel.rs`（取消和
  截止日期），`proxy.rs`，`url.rs`。 它共享 HTTP/1.1 标头和正文
  读取器(`daemon/src/http1.rs`)以及 TCP 和 TLS 连接（`daemon/src/net.rs`）与 Agent 共用。
-TypeScript：`src/http.ts`，从包中导出。
  -`connectionFetch(connection, options)`是客户端通常使用的：带有标准的`ConnectionFetch`
    请求从连接的机器离开的`fetch(input, init)`和`close()`。 它开始`pi-env http`在
    第一个请求，并在程序结束或一个请求失败为丢失后为下一个请求再次启动它
    （连接再次启动它的守护进程，就像每个请求一样）。 失败的请求永远不会再次发送：
    结果是呼叫者的判断。 `close()`结束程序；以后的请求失败。
  -`openHttp(connection, options)`是下面的级别：它通过`openProcess`（二进制文件）启动一次模式
    `hello`名称为`exe`，`inheritEnv`，`options.env`添加），并在程序上打开第二个`Connection`
    stdin和stdout（`transport`选项），所以请求、事件、取消和丢失连接规则是
    那些`serve`有。 它的`MachineHttp`有`fetch`，`close()`和`ended`，一旦程序结束就会结算;
    之后，它的请求在丢失的连接上失败（`{ code: "unknown", lost: true }`）。
  -`fetch`的行为和标准的一样：请求主体被整个读取（一个中止，同时被读取拒绝）;
    响应的正文是正文事件流，它在读取窗口时授予窗口返回，并取消
    它取消了请求，就像收集一个没有人读取的响应一样（Node 的 `fetch`
    `init.signal`在任何时候都中止，拒绝读取或立即使正文读取器失败
    有信号的原因。 它遵循`init.redirect`所说的重定向（`follow`：最多20，`301`/`302`之后
    `POST`和`303`变成不带正文的 `GET`，重定向到另一个源时会去掉 `Authorization`、
    `Proxy-Authorization`、`Cookie` 和 `Host`；`manual`:该`3xx`响应；`error`:一`TypeError`)。 回应
    有`url`和`redirected`；其`statusText`为空。 在响应标头之前失败时，以程序的
    `RemoteError`。
  -没有`exe`（在它之前发布）或没有`process`功能的守护进程在`not_supported`中失败。

## 测试

- Rust（`daemon/src/http/tests.rs`，针对本地服务器）：按长度、分块和直到关闭的响应；请求按发送内容保留，头部保持顺序并保留重复项；正文事件等待读取器并保持在窗口内；
  在头部之前和之后取消，也包括由连接结束划定边界的正文；每个错误代码（无法解析的名称、被拒绝的端口、超时、无效响应、连接中断、错误证书和错误名称）；一个
  同时覆盖滴流头部和无休止临时响应的截止时间，以及超出范围的 `timeoutMs`；代理（带凭据的 `CONNECT`、绝对形式、`no_proxy`、环回始终直连）；重用空闲连接但不重用已关闭的连接；
  模式的 `hello` 以及拒绝其他操作。URL、代理设置（不回显凭据的错误）和分块帧边界的单元测试位于各自文件中；测试证书位于 `daemon/src/http/testdata/`。
- TypeScript（`test/http.test.ts`，针对调试守护进程和本地服务器）：报告 `exe` 的 `hello`、一次 `POST` 和
  流式 SSE 响应、重定向、在正文之前和期间中止（也包括由连接结束划定边界的正文，以及
  在读取请求正文时中止）、未读响应保持在其窗口内、未读丢弃的响应被回收并取消其请求（Node 22 和 24 会捕获 Node 26 隐藏的泄漏：它们的 V8 会通过运行中请求仍持有的 resolver 让已完成
  promise 的值保持存活）、一个错误代码、程序死亡（请求以丢失失败，下一次 `openHttp` 可用）、没有 `exe` 的守护进程，以及 `connectionFetch` 在首次请求时打开程序，并在程序死亡后再次打开而无需重新发送。
