# pi-env线协议

版本1。 客户端启动`pi-env serve --token <hex>`（通过`ssh`，或直接在测试中），并通过
进程的stdin和stdout。 stderr是仅用于日志的诊断文本。

`pi-env agent`在Radius env通道上提供相同的字节流，而不是stdio（[agent.md](agent.md)):该
客户端的文本头`{"type":"pi-env","token":"<hex>"}`代替了`--token`，客户端的二进制消息是
stdin和Agent的二进制消息是stdout（消息边界没有任何意义），通道的末尾是
stdin的结束。 下面的所有内容都应用不变;只有Agent的会话具有`forwards`操作。

`pi-env http --token <hex>`只用`hello`和
它的`http`和`httpCredit`操作，用于来自机器的HTTP请求;客户端以`process`启动它
（[http.md](http.md))。

## 同步

Shell启动文件可能会在守护进程运行之前打印到stdout。 守护进程的第一个输出是行
`PI-ENV <token>\n`，其命令行中的令牌。 客户端丢弃该行之前的所有内容。 在它之后,
stdout只携带帧。

## 框架

每一帧，在两个方向:

```text
u32 length      bytes after this field
u8  type
u32 id          request id; 0 for frames that belong to no request
u32 jsonLength
json            UTF-8 JSON object, jsonLength bytes
bytes           raw payload, the remaining length - 9 - jsonLength bytes
```

所有整数都是big-endian。 一帧是最多16MiB;更大的传输由客户端分裂。 JSON的请求
不解析得到`EINVAL`错误；成帧错误结束连接。

| 类型 | 名称 | 方向 | 含义 |
| --- | --- | --- | --- |
| 1 | 请求 | 客户端→守护进程 | `json.op`命名操作 |
| 2 | 结果 | 守护进程→客户端 | 请求成功`id`;请求完成 |
| 3 | 错误 | 守护进程→客户端 | 请求`id`失败；请求完成 |
| 4 | 活动 | 守护进程→客户端 | 正在运行的请求的进度（`exec`，`pty`，`ptyAttach`和`process`输出，`watch`更改），而不是完成它 |
| 5 | 取消 | 客户端→守护进程 | 取消请求`id`;见下文 |
| 6 | ping | 双向 | 存活检测；接收方忽略 |

错误是`{ code, message, syscall?, path? }`。 `code`是一个节点式错误代码（`ENOENT`，`EISDIR`,
`ERR_FS_EISDIR`，。..)或执行代码`shell_unavailable`、`spawn_error`、`timeout`、`aborted`、`unknown`中的一种。
消息是诊断性的；只有代码是合同的一部分。

路径是绝对JSON字符串;客户端在发送之前解析相对路径，`~`和`file://` Url。 字符串是
发送格式良好（孤立的代理项变为 U+FFFD）并编码为UTF-8，因为节点编码字符串路径和参数。 归档
内容和输出以原始有效负载字节的形式传输。

## 取消

取消命名一个请求。 守护进程在运行每个请求之前注册它，所以在它之后立即发送一个取消
请求永远不会丢失。 `exec`，`pty`和`process`杀死命令的进程组并以`aborted`结束;`{ mode: "kill" }`杀死
没有中止，所以命令以被杀死的进程的状态结束，就像`cleanup()`一样。 `scanLines`停止
块之间和条目之间的`listFiles`，与`aborted`。 `watch`停止和结束与`{}`。 其他操作
短，完成正常。 取消`ptyAttach`或`pty`与`keep`，在任一模式，只分离：
请求以`aborted`结束，程序继续运行。

## 调度

文件操作在固定的工作线程池上运行；`exec`、`pty`、`process`和`watch`在各自的线程上运行。
`ptyWrite`、`ptyResize`、`ptyForeground`、`processWrite`和`processCloseStdin`按到达顺序由
读取帧的线程，因此键击和协议消息永远不会交换。 Chunk写入一个按到达顺序运行的句柄。 结果、错误、ping和`watch`事件在排队之前发送
命令输出，结果负载超过64KiB队列落后于输出，因此慢速链接延迟批量数据，而不是
答复。 没有输出窗口的命令的输出等待，而超过4mb的输出是未发送的，这会减慢
命令就像一个完整的管道一样.

## 存活检测

每一侧每5秒发送`ping`。 守护进程会杀死它启动的每个进程组，并在30秒后退出
不接收任何字节，当stdin结束时，或在`SIGTERM`，`SIGINT`或`SIGHUP`上。 断开的连接或
停止守护程序因此停止远程命令，除了保留的终端，其附件只分离。 在Windows上，终止的守护进程无法清理，但作业
运行`exec`命令、`process`程序和`pty`终端（不保留的）的对象以它结束，一切都以它结束
这些开始;一个包装
应用程序的孩子（除了 Microsoft Store 的 PowerShell 和 WinGet 的子进程）离开每个工作并继续运行，就像一个
没有作业运行的命令。 客户端失败丢失的请求
与`{ code: "unknown", lost: true }`连接，并在下一个请求时启动一个新的守护进程；句柄属于
打开它们的守护进程，因此对它们的请求失败而不是到达新的。

## 操作

`hello { protocol }`→`{ protocol, version, os, arch, home, dataHome, tmpdir, cwd, driveCwds, pid, exe, features }`。
必须是第一个请求。 `version`是守护进程附带的npm软件包版本;`os`和`arch`是Rust的
`std::env::consts`值（`linux`，`android`，`macos`，`windows`;`x86_64`，`aarch64`），其中客户端的
`nodePlatform`映射到节点的名称;`dataHome`是Windows上的`LOCALAPPDATA`（在其他地方遗漏并且未设置时），
将Pi的文件夹放在那里（[paths.md](paths.md));`tmpdir`遵循远程节点的`os.tmpdir()`规则;`cwd`和
`driveCwds`（Windows的`=C:`变量）是节点的`path.resolve`回退到驱动器相对路径的变量。 `exe`是
正在运行的二进制文件的完整路径，客户端运行该二进制文件以启动其其他模式(`pi-env http`)；较旧的守护进程省略
它，一个无法分辨的系统也是如此。 `features`列出了在协议1首次发布后添加的操作
(`listFiles`,`process`,`fsyncdir`,`search`,`pty`,`keptPty`);较旧的守护进程省略该字段并拒绝这些操作
未知，所以客户先检查一下。 `pty`标志着在每个系统上运行终端的守护进程：Unix守护进程总是这样做,
Windows守护进程之前，它回答`pty`与`ENOTSUP`。 `pi-env agent`的会话也列出`forwards`;`serve`从不这样做。

文件操作采用`{ path }`（以及列出的字段）并返回`{}`，除非另有说明:

| 操作 | 字段 | 结果 |
| --- | --- | --- |
| `lstat` |  | `info` |
| `realpath` |  | `{ path }` |
| `write` | `append`,`parents?`(默认为true),`keep?`,有效载荷 | 创建缺失的父目录，如节点的递归`mkdir`，打开如`writeFile`(`w`)或`appendFile`(`a`)，写入有效负载；用`keep`、`{ handle }`表示`writeChunk` |
| `writeChunk` | `handle`，有效载荷 | 追加到一个保留的写句柄；在一个失败的块之后，以后的块用`EBADF`失败 |
| `truncate` | `size` |  |
| `fsync` |  |  |
| `fsyncdir` |  | 特性`fsyncdir`：刷新目录的名称列表（`flushDir`）；没有目录的路径与`ENOTDIR`失败 |
| `rename` | `to` |  |
| `mkdir` | `recursive` |  |
| `rm` | `recursive`, `force` | 节点`fs.rm`语义 |
| `mkdtemp` | （`path`为前缀） | `{ path }` |
| `open` | `noFollow`, `mode?` | `{ handle, info }`对于`openBinaryReader`：非阻塞，只有常规文件。 使用`mode: "read"`，节点的任何文件的`open(path, "r")`，阻塞：`{ handle, stat }`或`{ handle, statError }` |
| `pread` | `handle`, `offset?`, `length` | 有效载荷;没有`offset`，在当前位置读取一个 |
| `fstat` | `handle` | `info` |
| `scanLines` | `handle`, `startLine`, `endLine?` | `LineScan` |
| `opendir` |  | `{ handle }` |
| `readdir` | `handle`, `max` | `{ entries, done }` |
| `close` | `handle` |  |

`listFiles { path, hidden?, gitignore?, exclude?, maxEntries?, maxBytes?, timeoutMs? }`列出了下面的树
目录`path`（特性`listFiles`）：不跟随符号链接；列出文件、目录和符号链接；其他类型的
文件被遗漏，无法读取的条目被跳过。 有效负载每个条目保存一条记录：一个类型字节
（`f`文件，`d`目录，`l`符号链接），相对于`path`的路径，`/`分隔符为UTF-8（名称为
不是UTF-8获取替换字符），以及一个NUL字节。 记录首先是深度，兄弟姐妹按照他们的字节顺序排列。
名字。 结果是`{ count, truncated }`。 名为`.git`的条目和`exclude`中的名称跳过
他们下面的一切。 `hidden`（默认为true）包括以`.`开头的名称（以及Windows的隐藏文件）。
`gitignore`（默认为true）在git工作树中跳过`path`的`.gitignore`文件，其子目录和
它的父目录，`.git/info/exclude`和全局排除文件忽略，使用`fd`和ripgrep的`ignore` crate。 该
列表在`maxEntries`（默认值为50 000）之外的第一个条目`truncated: true`停止，超出`maxBytes`的
有效载荷（默认4MiB，最多帧限制少于64KiB），或在`timeoutMs`之后（默认10 000）。 一个丢失的`path`
失败与`ENOENT`，与`ENOTDIR`的文件。

`searchOpen { path, gitignore?, exclude?, defer?, maxEntries? }`在目录`path`下面开始模糊搜索
(feature `search`)并一次性返回`{ handle }`;`close { handle }`结束它。 搜索走`path`在
背景进入内存，从不遵循符号链接（它们算作文件），使用`.git`，`exclude`中的名称和
（`gitignore`，默认为true）git忽略的东西遗漏了`listFiles`;隐藏的条目包括在内。 目录
在`defer`中命名（`*.ext`条目匹配后缀），在macOS上列出了隐藏标志，但只读
一旦查询命名它们。 步行首先读取最便宜的目录：按深度，一个以前导`.`命名的目录
计算三个层次更深。 它以`truncated`的`maxEntries`条目（默认为500 000）结束。

`searchQuery { handle, query, limit? }`返回`{ matches: [{ path, dir, marks? }], scanned, complete, truncated }`：最好的
`limit`（默认20个，最多200个）到目前为止找到的条目，最好首先，`path`相对于搜索的目录
使用`/`分隔符;`scanned`条目到目前为止，`complete`没有任何东西可以读取。 查询的部分
在它的最后一个`/`被逐段解析找到的目录之前（每个目录都是正确的，在任何情况下都是其他的）；
查询的其余部分在找到的最深的查询下面匹配，该查询的部分首先读取（延迟的查询）
它现在读取）;一个空的rest列出了目录自己的条目，目录首先，隐藏的名称最后。
匹配是nucleo的（fzf的语法：用空格分隔的单词，`'exact`，`^prefix`，`suffix$`，`!not`），在路径上;
对于一个没有`/`的普通单词，以单词命名的条目（也在扩展名之前）首先是最浅的文件夹
其中的单词名称，然后是名称匹配良好的文件。 父路径包含每个单词的条目
只按自己的名字排名。 平局时优先较浅的条目，然后按名称排序。 `marks`将UTF-16偏移列到`path`中
查询匹配的字符中，升序，用于突出显示：查询命名的目录，然后是其余的匹配
在条目的名称中，当它的名称对它进行排名时，在它的路径中。 没有搜索的句柄失败
`EBADF`。

`info`是`{ name, kind, size, mtimeSec, mtimeNsec, dev, ino }`与`kind` `file`，`directory`，`symlink`，`other`之一。
当条目的`lstat`失败时，`readdir`条目是`{ name, raw?, info }`或`{ name, raw?, error }`。 名字是
用替换字符解码为UTF-8，并在该名称下使用lstat'ed，就像节点一样；`raw`保存原始字符
用于排序的无效UTF-8名称的字节。 句柄是数字，有效直到`close`或结束
连接；用`EMFILE`打开4096以上失败。

`exec { command | argv, cwd, env, inheritEnv, shellPath?, timeoutMs?, spill?, window? }`运行shell字符串或
argv阵列。 当它运行时，`event`帧`{ kind: "output", stream, skipped? }`将解码的输出文本作为UTF-8携带
有效载荷。 使用`window { maxBytes, maxLines, minIntervalMs, bytesPerSecond }`，输出是像
调用者的提交，每个命令最多一个输出帧是未发送的，输出后跟的比窗口更多的是
在下一个事件上替换为`skipped { bytes, newlines, endsWithNewline }`，它携带它之后的所有输出
(`ShellOutputInfo.skipped`)。 结果是`{ exitCode, spillPath? }`;失败是代码为`timeout`或
`aborted`（携带 `spillPath`）、`shell_unavailable`、`spawn_error`或`unknown`(溢出故障)。

`watch { targets, mode?, pollIntervalMs?, maxDirectories? }`在守护进程中运行Durable的`NodeFileWatcher`。 `targets`
是`{ path, recursive, exclude: { hidden, names } }`。 一旦建立覆盖，一个事件`{ kind: "ready", mode }`
随后;然后`{ kind: "change", paths }`或`{ kind: "change", overflow: true, mode: "polling" }`（原生监视
失败），或`{ kind: "error", code, message }`，之后没有任何内容。 请求持续到取消。
未能建立覆盖范围是请求的错误。

`pty { argv?, cwd, env, inheritEnv, cols, rows }`在`cols`×`rows`单元格的新伪终端中运行程序
(1到4096)，作为以终端作为其控制终端的新会话的领导者。 没有`argv`，它运行
`SHELL`（来自`env`，否则守护进程的环境，否则`/bin/sh`）作为登录shell（`-`在其名称之前）。 该
环境构建为`exec`;在`env`中设置`TERM`。 一旦程序运行，一个事件`{ kind: "started", pid }`
首先出现;然后`{ kind: "output" }`事件将终端的原始输出字节作为有效负载（未解码，不像
`exec`)。 当超过4mb的输出未发送时,输出等待,就像一个完整的管道. 程序退出后，输出为
收集，直到终端关闭或100毫秒通过没有输出;留在其会话中的内容会被杀死。 结果为
为`{ exitCode }`。

在Windows（特性`pty`）上，终端是微软控制台主机的伪控制台，与守护进程捆绑在一起
（来自NuGet包`Microsoft.Windows.Console.ConPTY`的`OpenConsole.exe`和`conpty.dll`，首次使用时编写为
工具文件夹中的`conpty-<hash>`，docs/paths.md），而不是Windows自己的`conhost.exe`，它重新呈现输出：it
清除屏幕，重写链接并中断长行。 该程序的转义序列通过写入，与
`\n`作为`\r\n`发送，就像Unix终端一样；控制台添加了一些自己的：在开始`CSI 1 t`，一个主要的
设备属性请求（`CSI c`，它不等待），焦点报告（`CSI ? 1004 h`）和win32输入模式
（`CSI ? 9001 h`），并且它在结束时关闭两种模式。 输入被读取为VT（键，`\r`为Enter），而不是原始
字节：控制台的输入是键盘事件。 该程序在自己的作业对象中运行，就像`exec`命令一样
（在没有一个可以设置的地方，它没有一个运行，只有从它找到的后代被杀死）;当它退出时,
在报告退出之前，作业中剩下的东西被杀死。 `ptyResize`的大小变化到达程序作为一个
控制台缓冲区大小事件，而不是`SIGWINCH`。 没有`argv`，它运行OpenSSH的`DefaultShell`（注册表
值`HKLM\SOFTWARE\OpenSSH\DefaultShell`)如果设置，则在`PATH`上找到其他`pwsh.exe`，其他Windows PowerShell，其他
`ComSpec`;没有参数，因为Windows没有登录shell。 `argv`被发现为`exec` argv命令是（批处理
文件被拒绝：通过`cmd.exe`启动它们）。 控制台需要Windows10 1809或更高版本。

当`pty`请求运行时，`ptyWrite { target }`将其有效负载写入终端的输入，并且
`ptyResize { target, cols, rows }`改变它的大小（程序得到`SIGWINCH`）;`target`是`pty`的id
请求。 两者都一次返回`{}`;输入按顺序排队并写入，等待程序不读取它。
一旦终端已经结束，他们与`EBADF`失败。

`ptyForeground { target }`报告什么是在终端的前台：`{ kind: "program" }`而程序本身
在前面，`{ kind: "job", pid, name }`为另一个进程组，其中`pid`为该组的id，`name`为其
leader的进程名称（如果未知，则为`null`）或`{ kind: "unknown" }`。 对于一个shell，它告诉一个正在运行的作业（一个编辑器，一个
build）从提示符;不报告后台作业。 一旦终端结束，它与`EBADF`失败。 Windows有
没有进程组，因此Windows守护进程无法从提示符中告诉作业：它总是回答`{ kind: "unknown" }`，并且
客户端将终端视为可能忙（在杀死它之前询问）。

## 保留终端

具有功能`keptPty`（在windows保留的终端之前发布的Windows守护进程省略它并回答这些操作
使用`ENOTSUP`），终端的程序可以比连接更长，就像在`dtach`或`abduco`下一样：机器保留它，而不是连接。
稍后的连接，在客户端重新启动或SSH删除后，找到它，重新附加并获取它错过的输出。

`pty { ..., keep: { scope, tag? } }`在一个**持有者**下运行程序，一个守护进程的二进制进程
（`pi-env hold`）在守护进程的组之外启动：在Unix上与stdio在`/dev/null`上的会话中启动
没有控制台的Windows，在作业之外，守护进程在该作业允许的地方运行（节点的作业为其子项）
没有），在守护进程的任何工作，并与它的stdio关闭，一旦它运行。 守护进程的退出，挂断和守护进程的
杀死它开始的东西无法达到它。 持有者拥有伪终端和程序，启动为`pty`
（当程序退出时，其会话或作业的其余部分被杀死），并将最后4MiB的输出保持在绝对偏移量:
自开始以来输出中的字节偏移。 `scope`是任何字符串;只有命名相同范围的请求才能看到
终端机。 `tag`是任何JSON值，由`ptyList`报告。 请求是偏移量0的附件：第一个事件
是`{ kind: "started", pid, kept }`，`kept`是终端的id（`[a-z2-7]`的12个字符），然后`output`
事件。

`ptyAttach { scope, id, from }`连接到一个保持的终端。 第一个事件是
`{ kind: "attached", pid, cols, rows, from, skipped, end }`：`from`是它提供的第一个字节的偏移量，
请求的一个或最旧的保留字节如果是较晚的（最多`end`），`skipped`计算请求后的字节
不再保留的偏移量，`end`是输出在那一刻的结束：在重放之前输出，从
它是活的。 然后来自那里的保持输出和现场输出。 未知id失败
与`ENOENT`。 来自任何连接的任意数量的附件可以同时跟随一个终端;每个都获得所有输出。

对于这两个事件，每个`{ kind: "output" }`事件都携带`offset`，它的第一个字节的绝对偏移量。 该计划是
永远不会因为缓慢的链接而减慢速度：持有者总是阅读，并且后面超过4MiB的附件会向前跳过;
差距显示为`offset`超出前一个事件的结束。 程序完成后，请求以`{ exitCode }`结束
结束并通过其结束的输出被传递（一个结束的程序的附件，在重播后立即）。
在任何一种模式下取消它，或者失去连接只会分离：程序继续运行。 死亡的持有者
在它的程序结束之前（用`SIGKILL`杀死）用`ECONNRESET`完成它的附件。 `ptyWrite`，`ptyResize`
和`ptyForeground`通过`pty`或`ptyAttach`请求（`target`）的id在一个保持的终端上工作，在到达
对于`pty`，一旦程序结束，它们就会以`EBADF`失败。

`ptyList { scope }`→`{ terminals }`:scope's keep terminals,最早,as
`{ id, pid, tag, cols, rows, startedAt, end, exitCode }`，其中`startedAt`是自纪元以来的毫秒，`end`
最后一个输出字节后的偏移量，以及程序运行时`exitCode` `null`。 已结束的节目留在名单上，
它们的输出，直到关闭。 `tag`是`null`没有一个。

`ptyClose { scope, id }`→`{}`杀死程序及其会话或作业中的所有内容，就像关闭`pty`一样，等待
对于它的结束，结束持有人并删除其文件。 未知id与`ENOENT`失败。 它的活附件以
输出后被杀死的程序的退出代码（`SIGKILL`的137;windows上的1，作业的终止设置）
通过它的结束。 一个程序结束的持有者，
结束后24小时没有人自行关闭出口（`holder.rs`中的`ENDED_LIFETIME`）。

### 持有者的存放位置

每个持有者在私有运行时文件夹`<tmpdir>/pi-env-<user>`（`tmpdir`如`hello`）中有一个元数据文件，并且是
通过它旁边的Unix套接字或在Windows上通过命名管道到达。 在Unix上，`<user>`是uid，文件夹是
使用模式0700创建。 它不是`XDG_RUNTIME_DIR`：systemd-logind在用户最后一次删除该文件夹时删除该文件夹
会话结束，就像当唯一的SSH连接断开时，下一个连接将找不到持有者一样。 守护进程
拒绝（`EACCES`）运行时文件夹或其中的范围文件夹，该文件夹不是用户拥有的目录或
团体或其他人可以进入。 每个作用域都有一个以SHA-256（简称：macOS）的前12个十六进制数字命名的文件夹
允许103字节的套接字路径，其`TMPDIR`大约需要49）;持有者检查范围本身，因此碰撞
不混合作用域。 其中，`<id>.sock`是套接字，`<id>.json`是元数据:
`{ holder, pid, scope, tag, cols, rows, startedAt, exitCode, end }`（`holder`是持有人的pid;`exitCode`和`end`
程序运行时是`null`）。 套接字路径太长，系统无法通过`pty`请求`ENAMETOOLONG`。
`ptyList`删除丢失的持有者文件（套接字丢失或拒绝连接；持有者重命名）
它的套接字到位只有一次它监听）。 持有者每5秒检查一次其套接字和元数据是否仍在
放置并重新创建文件夹，套接字和元数据，如果临时文件的清洁删除它们。

持有者仅接受来自其自己的用户（`SO_PEERCRED`，`getpeereid`）的进程的连接。

在Windows上，`<user>`是用户SID的SHA-256的前12个十六进制数字。 `tmpdir`(`TEMP`)在用户的
配置文件，只有用户和管理员可以输入，因此文件夹自己的访问列表不会被检查；链接或
结被拒绝(`EACCES`)。 作用域文件夹仅保存`<id>.json`。 持有人监听命名管道
`\\.\pipe\pi-env-<user>-<scope folder>-<id>`，其访问列表只允许用户，只允许本地客户端;
守护进程与标识级安全性连接（持有者不能充当它），并且每一方都检查
另一端的进程以用户身份运行。 持有人总是保持管道的一个实例等待，所以`ptyList`和
`ptyAttach`取一个不存在的管道作为一个已经消失的持有人，并删除它的文件。 由于管道不能
关闭一种方式，持有者通过等待守护进程读取所有内容，然后断开连接来结束附件。 其协议与
守护进程是内部的:帧如上,没有同步线. 守护进程的第一帧是一个请求
`{ protocol: 1, scope, op }`与`op`之一`info`（回答与`ptyList`条目），`close`（回答一旦关闭）
或者带有`from`的`attach`；然后，附件会从以下位置携带`attached`、`output`和`ended { exitCode, end }`事件
持有者和`write`，`resize`和`foreground`从守护程序请求，持有者一旦一切都结束它
通过结束被发送。

一个持有者住在启动守护进程的人的c组中. 在具有默认值的systemd单元下
`KillMode=control-group`，如`pi-env agent`的用户服务，停止或重新启动单元也会杀死持有者:
Agent重新启动或升级结束其保留的终端。 在Windows上，一个守护进程在一个禁止离开它的作业中启动
它在该作业中的持有者，这可能会以守护进程的会话（SSH服务器的连接作业）结束它们。

`process { argv, cwd, env, inheritEnv }`运行一个带有stdin、stdout和stderr普通管道的程序（特性）
`process`），用于在stdin和stdout上讲协议的程序，例如MCP服务器。 需要`argv`并运行
直接，没有shell，解析并启动为`exec` argv命令是（它自己的进程组，相同
环境规则），并且在Windows上也在自己的作业对象中。 当程序退出时，无论它在它的
会话（在Windows上，其作业对象及其父级运行时其外部的后代）被杀死：包装器
如退出的`npx`不离开它开始运行的服务器。 在Unix上，一个进程移动到
它自己的（`setsid`）已经离开它并继续运行。 在Windows上，程序启动挂起并运行，一旦它在其
作业对象，因此它的子项不能离开作业，除了 Microsoft Store 的 PowerShell 和
WinGet，离开每一份工作。
在无法设置作业的地方，程序无论如何都会运行，就像`exec`命令所做的那样，并且只有从它找到它的后代
被杀，而不包括那些父进程已经退出的进程。 一旦程序运行，一个事件`{ kind: "started", pid }`来
首先;然后`{ kind: "output", stream }`事件携带`stdout`或`stderr`的原始字节作为有效负载（未解码，未解码
译）。 当超过4mb的输出未发送时,输出等待,就像一个完整的管道. 程序退出后，输出
被收集，直到两个管道关闭或100毫秒通过没有输出。 结果是`{ exitCode }`;无法启动的程序与`spawn_error`一起失败。

当`process`请求运行时，`processWrite { target }`将其有效负载写入程序的stdin和
`processCloseStdin { target }`在输入之前排队后关闭stdin；`target`是`process`的id
请求。 两者都一次返回`{}`;输入按顺序排队并写入，等待程序不读取它。
输入在`processCloseStdin`被删除后排队；一旦stdin被关闭，一旦程序结束，两者都失败
与`EBADF`。

## 转发(只限Agent)

通过特性`forwards`，`pi-env agent`的会话管理机器的端口转发：http服务在其
`localhost`所有者到达在各自的 Radius 源。 它们存储在Agent的`forwards.json`和
所有会话共享。 转发为`{ id, port, name?, public, tag?, url?, publicUrl? }`:`id`为10随机
`[a-z0-9]`,`tag`的字符opener选择的任何JSON值,`url`(`https://fwd--<label>--<id>.<domain>`,when
机产地`https://<label>.<domain>`已知）和`publicUrl`（`https://pub--<label>--<id>.<domain>`，仅
对于公共转发）它的地址，没有尾随斜杠。

| 操作 | 字段 | 结果 |
| --- | --- | --- |
| `forwards` |  | `{ origin, forwards }`;`origin`是机器的原点或`null` |
| `forwardSet` | `id?`, `port`, `name?`, `public?`, `tag?` | `{ forward }`。 使用`id`，更新转发（如果未知，则更新`ENOENT`）;没有，使用相同的`port`和JSON相等的`tag`更新转发（两个不存在计数相等），否则添加一个。 省略的字段保留其值;空白`name`将其清除。 `EINVAL`用于1到65535之外的端口，名称超过40个字符或带有控制字符，或第51个正向 |
| `forwardRemove` | `id?`, `tag?` | `{ removed }`：正向`id`，其他所有`tag`是JSON相等的正向；`EINVAL`也不是 |
