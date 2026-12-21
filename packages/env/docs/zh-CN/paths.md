# Pi 工具保存文件的位置

每个 Pi 工具（Pi Roam、pi-env、Mac 应用）都把每种文件放在平台期望的位置：macOS 上使用 Apple 文件夹，
Linux 上使用 XDG 基础目录，Windows 上使用 `%LOCALAPPDATA%`；在 macOS 和 Windows 上配置位于
`~/.config/pi`，XDG默认值。 违背平台的约定会以工具无法控制的方式（缓存和日志的备份,
清理器和卸载器丢失文件，日志从控制台丢失）;处理差异是工具的代码
自己的。

此表是布局的唯一依据。 Pi Roam(`apps/p4/src/files.ts`)和pi-env(`daemon/src/paths.rs`,
`src/paths.ts`）实现它，他们的测试针对共享夹具检查它们
[`platform-paths.json`](platform-paths.json)。 没有其他硬编码路径：docs,
脚本和 Agent 询问工具（`pi-roam paths`，`pi-env paths`）。 夹具外有三行：Agent文件
（Pi Roam的提示和mcp插件，在Agent工作的机器上阅读），Mac应用程序自己的文件（应用程序）和
命令行安装(pi.dev的安装程序，`apps/p4/docs/install.md`）。 上传在夹具中，由
pi-env的客户端单独（`src/paths.ts`，对于Pi Roam的机器类型）；守护进程只报告放置它们的地方。

## 布局

Pi是一个人的Pi Roam服务器;`<name>`是其名称，`default`除非选择。 以Pi命名的文件夹使用
准确命名（Pi 名称是小写）。只有 family 文件夹遵循平台的拼写（Apple 文件夹中的 `Pi`，以及
`%LOCALAPPDATA%` 中同样是 Pi，XDG 文件夹和 `~/.config` 中使用 `pi`）；它们下面由工具命名的每个文件夹都
在每个系统中都是小写（`pis`，`server`，`env`，`tools`，`uploads`，Windows的`logs`和`cache`，Mac应用程序的
`runtime`），因此名称永远不依赖于平台，构建或识别路径的代码不需要系统的情况。

| 项目 | macOS | Linux 和 Android | Windows |
| --- | --- | --- | --- |
| 任何Pi工具都可以读取配置家族文件夹（每个Pi加载`plugins/`） | `~/.config/pi` | `$XDG_CONFIG_HOME/pi` | `%USERPROFILE%\.config\pi` |
| Agent的文件（`AGENTS.md`、`mcp.json`、`skills/`、`prompts/`），在Agent工作的每台机器上 | `~/.config/pi` | `~/.config/pi` | `%USERPROFILE%\.config\pi` |
| 一个Pi自己的配置(`pi.json`,`mcp.json`,`plugins/`) | `~/.config/pi/server/<name>` | `$XDG_CONFIG_HOME/pi/server/<name>` | `%USERPROFILE%\.config\pi\server\<name>` |
| 机器的设备策略（Pi的工具只读；每个文件也来自`<stem>.d/*.json`） | `/Library/Application Support/Pi/<file>`;对于`pi.json`然后托管首选项`com.earendil.pi`，密钥`Policy` | `/etc/pi/<file>` | 对于`pi.json`，只有注册表值`HKLM\SOFTWARE\Policies\Pi\Policy`(A REG_SZ) |
| Pi的数据（存储、登录、套接字） | `~/Library/Application Support/Pi/pis/<name>` | `$XDG_DATA_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\pis\<name>` |
| 一个Pi的状态（其日志，`logs/server.log`） | `~/Library/Logs/Pi/pis/<name>` | `$XDG_STATE_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\logs\pis\<name>` |
| Pi的缓存（节点的编译缓存） | `~/Library/Caches/Pi/pis/<name>` | `$XDG_CACHE_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\cache\pis\<name>` |
| pi-env的数据（注册，凭据，安装的二进制文件） | `~/Library/Application Support/Pi/env` | `~/.local/share/pi/env` | `%LOCALAPPDATA%\Pi\env` |
| pi-env的状态(`agent.log`,`status.json`) | `~/Library/Logs/Pi/env` | `~/.local/state/pi/env` | `%LOCALAPPDATA%\Pi\logs\env` |
| 通过SSH部署的pi-env二进制文件 | `~/Library/Application Support/Pi/tools` | `~/.local/share/pi/tools` | `%LOCALAPPDATA%\Pi\tools` |
| 上传（composer 附加的文件，Agent制作的图像），每个会话在Agent工作的每台机器上一个文件夹 | `~/Library/Application Support/Pi/uploads/<session>` | `~/.local/share/pi/uploads/<session>` | `%LOCALAPPDATA%\Pi\uploads\<session>` |
| Mac应用程序自己的文件 | `~/Library/Application Support/Pi/runtime`, `…/backups` | 没有应用程序 | 还没有应用程序 |
| 命令行安装（节点、pi-env、Pi Roam的构建） | `~/Library/Application Support/Pi/install` | `$XDG_DATA_HOME/pi/install`（android上无） | 还没有 |

-**变量。**在Linux和Android上，作为绝对路径的每个`XDG_*_HOME`都会移动它的类型;unset，empty或
  相对而言，它的默认使用（`~/.config`，`~/.local/share`，`~/.local/state`，`~/.cache`）。 在Windows上相同
  持有`LOCALAPPDATA`（默认为`<home>\AppData\Local`）；配置在家中是`.config\pi`，一棵树
  macOS和Linux的默认，连父目录一起创建。 macOS读取无变量：从Finder启动的应用程序看不到shell的
  变量，并且终端中的Mac app和`pi-roam`必须在一个地方找到一个Pi。 其他POSIX系统如下
  Linux的。
-**pi-env不读取`XDG_*`变量。**它的文件夹是Linux的默认值，不管变量说什么：它的命令
  从登录shell，普通`ssh host command`s，cron和服务管理器运行，这些管理器设置变量不同或
  根本没有，而且每个都必须找到一个注册（否则一个shell的安装将再次注册计算机,
  另一个 shell 的卸载则什么也不会删除）。会移动它们的变量会在警告中列出
  （[agent.md](agent.md)）。在 Windows 上，`%LOCALAPPDATA%` 对每个用户、每个进程都相同，所以它很重要。
-**设备策略**是机器管理员的：没有变量移动它（一个人设置自己的变量），并且每个
  路径上的每个文件、链接和文件夹都必须归 root 所有（macOS：也是`admin`组的），并且没有其他人可写。 每个
  配置文件从Pi自己的设备策略之前读取（`pi.json`，`mcp.json`，`models.json`,
  `keybindings.json`;文件后按名称下拉）。 Pi的工具从不写在那里或写入Pi的配置。
-**Home** 是用户的主文件夹（`HOME`;在Windows上是配置文件文件夹），每个路径都来自它：a
  设置`HOME`的测试将它们全部移动。
-**一个文件夹。**`pi-roam --dir <path>`将所有Pi的类型保存在该文件夹中（它的日志在`logs/`中，它的缓存在
  `cache/`)、`pi-env --state <dir>`全部为pi-env的。
-**一个Pi的插件源**生活在它的数据：`plugin-sources/`（每个源一个链接，一个插件根）和
  `plugin-copies/`（获取的副本，在每个根之外），都是私有的；`pi-roam paths`将它们命名为`sources`和
  `copies`。
-**通过reach配置文件夹。**一个人写的内容生活在config family文件夹中。 每个Pi读的是在
  它的顶部（`plugins/`）;Agent的文件在`~/.config/pi`，family 文件夹的默认位置（见下文）；一个
  工具读取单独在该工具的文件夹中：`server/<name>`中的Pi自己的，`env`中的pi-env（计划：它读取no
  配置）。 `server`单独保存Pis的文件夹。 一个Pi读取自己的文件夹，然后是家庭文件夹。 条目文件夹
  结合起来，从最具体的文件夹中提取一个名称的条目，作为一个完整的文件是：每个Pi加载
  两个插件根的插件，两个有一个名字自己（另一个是阴影：列出分开，没有问题;
  Chord的根在堆栈中）。 `pi.json`仅从Pi自己的文件夹（以及上面的设备策略）读取；
  几个级别将采取最具体的`pi.json`，整体（计划，与第一个这样的关键）。 `--dir`读取否
  共享文件夹。 配置没有数据，也没有秘密：它是一个人可能保存在dotfiles存储库中的部分。
-**Agent的文件**通过Agent工作的机器的环境（在另一台机器上）读取,
  pi-env的守护进程在那里），总是在其家中的`~/.config/pi`（Windows上的`%USERPROFILE%\.config\pi`）：home是
  每个登录shell，`ssh`命令和服务管理器都同意什么，至于pi-env自己的文件夹。 哪里
  `XDG_CONFIG_HOME`命名另一个文件夹而不是`~/.config`，Linux机器的Pi读取自己的配置和插件
  那里及其Agent人的文件在`~/.config/pi`。
-**机器的Pis**是Pis的数据文件夹（`…/Pi/pis`，`…/pi/pis`）中带有Pi名称的文件夹。 该
  vault的密钥文件夹（`.<name>.secrets-key-*`）位于Pi的数据文件夹旁边。
-**`pis`、`server`和`env`级别**将每个工具的文件夹分开放在家族文件夹下：一个Pi可以被命名
  `env`或`tools`。
-**pi-env通过SSH**部署到另一台机器去该机器的系统放置它的地方：pi-env的探测报告
  远程系统，其主页和（Windows）`LOCALAPPDATA`，以及该系统的列适用。 二进制文件是工具文件夹中的`pi-env-<content hash>`（Windows上的`.exe`）。
-**上传**是由Pi Roam通过Agent工作的机器环境编写的，因此它们遵循
  pi-env的规则：没有`XDG_*`变量移动它们，并且在Windows上`LOCALAPPDATA`来自该机器（其守护进程的
  `hello`,[protocol.md](protocol.md)). 它们不属于任何一个Pi：一个会话的id命名它的文件夹（一个开始屏幕的
  文件，其工作区的id），以及在机器上工作的每个Pi共享上传文件夹。
-**控制台主机**Windows守护程序运行终端与（`conpty.dll`和`OpenConsole.exe`，嵌入在
  daemon)是在第一次使用时写入工具文件夹中的`conpty-<content hash>`，守护进程自己的或已部署的。
-**还没有在布局中：**编码Agent的`~/.pi/agent`。
-在macOS上，除了设置，日志和缓存之外的所有内容都是一棵树，`~/Library/Application Support/Pi/`。Time
   Machine 跳过`~/Library/Logs`和`~/Library/Caches`。

## 长套接字路径的短链接

Pi的服务器及其supervisor通过其数据文件夹（`server.sock`）中的套接字文件到达,
`supervisor.sock`)。 套接字的路径在macOS上最多为103个字节，在Linux上最多为108个字节，而应用程序支持路径
很长。 当套接字路径较长时，Pi Roam通过短链接绑定并连接：指向数据的符号链接
文件夹，由数据文件夹真实路径的SHA-256的前16个十六进制数字命名，位于文件夹中 `pi` 的

-macOS：每用户临时文件夹（`getconf DARWIN_USER_TEMP_DIR`，用户专用，在启动时清空，其
  每日清理从不删除链接）;
-Linux和Android：`$XDG_RUNTIME_DIR`当它是绝对路径时;没有它会拒绝太长的路径。

套接字文件留在数据文件夹中，并保持锁定;链接保持无状态，用户的任何进程
重新创建它。 一个可以绑定或连接较长地址的程序（Mac应用程序的`CommandChannel`）使用套接字
路径本身。

## 从旧的布局移动

旧位置是`~/.pi/p4/<name>`（一个Pi，每种都在一个文件夹中），`~/.pi/env`（pi-env）和`~/.pi/p4/uploads`（
上传，不移动：记录中提到较旧上传时会使用其旧路径，该路径在那里仍可读）。 一个Pi的
旧的布局是手工移动的（Pi Roam的自述）。 在`~/.pi/env`中注册了pi-env的机器保留了它
（[agent.md](agent.md)). 下的pi-env二进制文件 `~/.pi/mobile/tools` 在远程机器上留下;部署将
工具文件夹中的下一个。 `~/.pi/p4`（`AGENTS.md`，`mcp.json`，`skills/`，`prompts/`）中的Agent文件移动
手到每台机器上的`~/.config/pi`，以及从`%APPDATA%\Pi`到`%USERPROFILE%\.config\pi`在Windows上的Pi配置,
每个Pi都停止了。

family 文件夹下的名称以前在 macOS 和 Windows 上使用首字母大写（Title Case）（`Pis`、`Env`、`Tools`、`Runtime`等
Windows `Pi\Logs` 和 `Pi\Cache`）；它们现在在每个系统上都是小写。macOS 和 Windows 的文件系统默认
不区分大小写，因此现有文件夹会以新名称找到，不会发生移动；磁盘上的名称保留
旧的大小写，直到被删除。只有区分大小写的卷（APFS 或特意设为区分大小写的 Windows 文件夹）才需要手工重命名，
并停止所有 Pi。
