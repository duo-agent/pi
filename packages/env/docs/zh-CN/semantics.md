# 语义

参考实现是远程机器上的 Durable 的`NodeExecutionEnv`（`packages/durable/src/env/node.ts`）。 Durable的
env一致性套件和`test/differential.test.ts`检查下面的每个规则。

## 工作分工

| 关注 | 哪里 |
| --- | --- |
| 路径解析：`~`（远程主目录），`file://`，相对于`cwd`;在windows驱动器上-相对于远程工作目录的路径 | 客户端，远程系统的`path`规则 |
| 中止每个方法的检查点 | 客户端，作为`NodeExecutionEnv` |
| 错误代码映射（`ENOENT`→`not_found`，。..) | 客户端，作为`NodeExecutionEnv`的`toFileError` |
| `readFile`的读取大小，大小限制和解码（`StringDecoder`，字节顺序标记保持）在守护进程的`open(path, "r")`上 | 客户端 |
| 512KiB中的`writeFile`在每个之前写入中止检查;`appendFile`没有检查 | 客户端，通过一个打开的文件 |
| 线路阅读器 | 客户端，位置读取和Durable的`StreamDecoder` |
| 监视：快照、本机事件、轮询 | 守护进程，Durable的`NodeFileWatcher`的一个端口 |
| 超时验证，结果优先级（回调错误，超时，中止，溢出失败，退出代码） | 客户端 |
| 系统调用、进程、溢出文件、行扫描 | 守护进程 |
| 命令输出解码：每个流，WHATWG UTF-8，只有一个前导字节顺序标记丢失 | 守护进程(`encoding_rs`) |

## 标准库不遵循的规则

-递归`mkdir`：一个现有的目录是好的，一个现有的文件与`EEXIST`失败，一个文件在父的方式
  `ENOTDIR`失败。 写这样创建缺失的父目录。
-`rm`：缺少的路径失败，除非`force`;没有`recursive`的目录失败与`ERR_FS_EISDIR`
  （`FileError`代码`unknown`）。
-`mkdtemp`：`<tmpdir>/<prefix>XXXXXX`的`mkdtemp(3)`;前缀与POSIX `path.join`连接，因此`../x`工作。
-`tmpdir`：`TMPDIR`，`TMP`，`TEMP`，然后`/tmp`（Termux：`$PREFIX/tmp`），尾部斜线删除。
-`listDir`：按字节顺序命名，如libuv的`scandir`;如果任何条目不能被lstat'ed，则失败。 `openDirReader`保持
  目录顺序，跳过同时删除的条目，并在跳过后填充每个页面。 不是UTF-8的名称是
  用替换字符和lstat'ed在该名称下解码，因此它们与`ENOENT`一样在节点中失败。
-`openBinaryReader`：非阻塞打开;目录失败与`is_directory`，其他非常规文件与`invalid`;
  `noFollow`拒绝最终的符号链接（`O_NOFOLLOW`）。
-`readBinaryFile`，`readTextFile`和`openTextLineReader`打开任何文件，如`open(path, "r")`：`/dev/null`读取
  空，一个FIFO阻塞，直到它有一个写入器，并且一个目录在读取时失败（`readLine`的行读取器）。 一个普通的
  文件在打开时被读取到它的大小;其他文件到它们的末尾。
-`flushDir`：POSIX用`O_DIRECTORY`只读打开目录，所以文件或FIFO用`not_directory`失败
  在开放（FIFO永远不会阻止它）。 Windows仅使用写入权限刷新句柄，并以这种方式打开文件:
  在打开之前检查路径的类型（只读文件回答`not_directory`，而不是`permission_denied`）和
  再次在打开的手柄上。 在它回答`not_supported`之前发布的守护进程。
-`listFiles`没有`NodeExecutionEnv`对应：守护进程为远程和本地环境实现它
  类似（`LocalExecutionEnv`在同一台机器上运行守护进程），因此两者都使用相同的代码列表。 不像`fd`,
  不遵循符号链接;与`git ls-files`不同，与忽略规则匹配的跟踪文件被遗漏。
-`readBinaryFile`返回一个`Buffer`，reader读取一个普通的`Uint8Array`，就像Node一样。
-Windows：错误代码是libuv的翻译;符号链接或连接到目录的`rm`删除链接;
  创建存在目录的文件失败`EISDIR`;1970年之前的修改时间为负数。

## 命令

-字符串通过shell运行：不存在的已配置`shellPath`（以下链接）失败
  `shell_unavailable`;否则`/bin/bash`，`which bash`，然后`sh`，用`-c`。 在Windows上，shell是Git Bash
  在Program Files下，然后`where bash.exe`：System32中的遗留WSL `bash.exe`读取stdin上的命令，并
  `WindowsApps`之外的任何其他`bash.exe`在环境变量`PI_BASH_COMMAND`中获取它，因为它的Cygwin
  运行时在大约8KB后剪切带引号的参数，并在换行符处拆分不带引号的参数。 一个argv数组运行它的程序
  直接;在Windows上它像libuv一样搜索（工作目录，然后是`PATH`，添加`.com`和`.exe`），以及
  批处理文件被拒绝。
-工作目录必须存在(`spawn_error`)。
-环境：使用`inheritEnv`（默认），守护进程的环境，然后是`shellEnv`，然后是`env`;没有它，只有
  `env`。
-一个命令只继承它自己的stdin，stdout和stderr，而不是守护进程与客户端的连接，所以没有它
  叶运行保持该连接打开：在Unix上，每个其他描述符都是close-on-exec，在Windows a上
  命令以它继承的句柄列表开始。
-每个命令得到一个新的会话（进程组），默认的信号处理和一个空的信号掩码。 超时时间,
  中止和`cleanup()`用`SIGKILL`杀死组。
-在Windows上，每个命令都在自己的作业对象中运行，超时，中止，`cleanup()`和丢失的连接结束
  作业：命令启动的所有内容，以及父进程已经退出的进程（`taskkill /T`未命中）,
  并且命令的后代在其父级运行时位于作业之外（打包应用程序的子级离开每个作业）。
  打包的命令行应用程序启动其他程序，其清单禁用写虚拟化，Microsoft Store 的
  PowerShell（`pwsh.exe`，`pwsh-preview.exe`）和`WindowsApps`下的WinGet（`winget.exe`）启动，以便他们的
  孩子留在他们的包中，所以在工作中;其他打包应用程序的孩子然后会在他们的包中运行,
  这可能会重定向他们的写入。 该命令开始挂起并在其作业中运行，因此它启动的任何内容都不会错过作业。
  没有任何东西可能会脱离它，不像Unix上的`setsid`：Git Bash的运行时以
  `CREATE_BREAKAWAY_FROM_JOB`在作业允许的地方，因此要求脱离的程序无法启动该孩子。
  一个作业无法设置的命令无论如何都运行，没有一个：一个kill只到达从它找到的后代,
  不是那些父进程已经退出的守护程序，并且一个终止的守护程序让它运行。
-什么命令留下运行在后台（`server &`，`start /b server`）保持运行一次命令
  结算，也在连接结束后，如节点下。
-进程退出后，输出仍然被收集，直到两个管道结束，或100毫秒通过没有输出；超时
  同时仍然适用。 当命令解决时，管道将关闭，即使后代保持它们打开。
-中止以`aborted`结算；`cleanup()`杀死而不中止，因此命令以退出代码137结算
  （`SIGKILL`;1在Windows上）。
-一个信号杀死的进程报告`128 + signal`。
-溢出：一旦输出越过`spill.afterBytes`或`spill.afterLines`（按到达顺序计算原始块，如
  节点计数），完整的原始输出到一个新的`tmp-`目录中的`pi-output-<uuid>.log`。

## 监视

-守护进程在文件旁边运行Durable的`NodeFileWatcher`：本机事件（inotify，FSEvents）只触发一个
  删除重新扫描和更改是快照与事件路径之间的区别。 读取不是事件。
-Windows和网络或FUSE文件系统轮询，如`NodeExecutionEnv`所做的;本机监视器用尽后切换到
  轮询和报告`overflow`。
-当连接丢失时，一旦新的守护程序启动并报告`overflow`，客户端将再次打开观察程序。
