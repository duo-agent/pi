> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-env

面向 [Pi Durable](../durable) 的远程执行环境：智能体的工具在另一台机器上运行（通常通过 SSH），而 Durable worker、其存储和凭据保留在本地。

- `pi-env`（`daemon/`）：一个运行在远程机器上的小型 Rust 程序。它在 stdin 和 stdout 上使用带帧的协议（[docs/protocol.md](docs/protocol.md)），并在那里执行文件操作和命令。
- `RemoteExecutionEnv`：通过 `Connection` 与守护进程通信的 Durable `ExecutionEnv`。它的结果与在远程机器上运行的 `NodeExecutionEnv` 一致；只有错误消息可能不同（[docs/semantics.md](docs/semantics.md)）。

```ts
import { acceptHostKey, connectSsh, RemoteExecutionEnv, scanHostKey, sshConnection } from "@earendil-works/pi-env";

const target = { host: "gpu-box", knownHostsFile: "/data/ssh/known_hosts", hostKeyAlias: "pi-env-gpu" };
// 只需一次：向所有者展示主机密钥指纹，所有者通过带外方式比对并接受它。
const { lines, fingerprints } = await scanHostKey(target);
await acceptHostKey(target, lines);

// 检测远程系统，在守护进程缺失时部署它（以其 SHA-256 命名，并在每次启动前校验），
// 然后返回一个通过 ssh 启动它的连接。
const { connection } = await connectSsh(target);
const env = new RemoteExecutionEnv({ connection, id: "pi-env:gpu", cwd: "/home/me/project" });

// 或者延迟执行：在第一次操作前什么都不发生，第一次操作会检测、部署并连接。失败（无网络、
// 主机密钥不受信任）会成为该操作的错误，下一次操作会重试。
const lazy = sshConnection(target);
const lazyEnv = new RemoteExecutionEnv({ connection: lazy.connection, id: "pi-env:gpu", cwd: "/home/me/project" });
```

该包在 `bin/` 中附带所有受支持远程系统的守护进程。`ssh` 以 `BatchMode` 运行；使用固定别名对照应用程序自己的 known-hosts 文件执行严格的主机密钥检查；不进行任何转发；不共享连接（但可使用应用程序自己的 master，即 `controlPath`），不执行已配置的命令；也不转发本地 locale。在 Windows 上，检测和部署通过 PowerShell 进行，守护进程通过服务器的默认 shell（cmd.exe 或 PowerShell）启动。

`env.listFiles(path, options, context)` 在守护进程中列出某个目录下的树，行为类似 `fd --hidden --exclude .git`，但不跟随符号链接：文件、目录和链接以相对的 `/` 路径表示，跳过工作树内被 git 忽略的内容，受 `maxEntries`、`maxBytes` 和 `timeoutMs` 限制并带有 `truncated` 标志，可通过中止上下文来停止。它是 Durable 可选的 `ExecutionEnv.listFiles`。旧版本守护进程会报告 `not_supported`（`hello.features` 缺少 `listFiles`），调用方回退到自己的遍历方式。对于本地会话，`LocalExecutionEnv` 是 `NodeExecutionEnv` 加上通过同一机器上的守护进程实现的 `listFiles` 和 `openFileSearch`。`DaemonCommandsExecutionEnv` 使用相同的选项，也在守护进程中运行其 `exec`；这样在超时、中止或 `cleanup()` 时，命令启动的所有进程都会结束，Windows 上也是如此（每条命令一个 job object），而 Node 的 `taskkill /T` 会漏掉父进程已退出的进程；它的文件操作仍由 Node 执行：

```ts
const local = new Connection({ command: [localDaemon()] }); // 由调用方持有；关闭时调用 close()
const env = new LocalExecutionEnv({ cwd: "/home/me/project", connection: local });
const listing = await env.listFiles(".", { exclude: ["node_modules"] }, context);
// { ok: true, value: { entries: [{ path: "src", kind: "directory" }, { path: "src/a.ts", kind: "file" }], truncated } }
```

部署后的守护进程会放到远程系统的 Tools 文件夹，即系统存放此类文件的位置（[docs/paths.md](docs/paths.md)）：macOS 上为 `~/Library/Application Support/Pi/tools`，Linux 和 Android 上为 `~/.local/share/pi/tools`（pi-env 不遵循任何 `XDG_*` 变量），Windows 上为 `%LOCALAPPDATA%\Pi\tools`。`remoteToolsDir(remote)` 为检测到的系统命名该目录；`envPathsOn(platform, env, home)` 给出 pi-env 在任意平台上的文件夹（data、state、Tools），而 `pi-env paths` 会在一台机器上打印这些路径。

`nodePlatform(await connection.info())` 以 Node 的命名方式给出远程系统（`win32`、`darwin`、`x64`、`arm64`），与 `process.platform` 和 `process.arch` 的拼写一致。

`openTerminal(connection, options)` 在守护进程的伪终端中运行一个程序（默认是用户的登录 shell）：原始输出、输入、调整大小及其退出码，用于交互式终端。`localDaemon()` 是本机的守护进程，用于没有 SSH 的终端（`new Connection({ command: [localDaemon()] })`）。在 Windows 上，终端是 Microsoft 控制台宿主的伪控制台，守护进程内置了该宿主（docs/protocol.md）；默认 shell 是 OpenSSH 的 `DefaultShell`（如果已设置），否则是 PowerShell。`terminal.foreground()` 返回前台内容：某个程序（停在提示符处的 shell）、它启动的作业，或在没有进程组的 Windows 上返回 `unknown`：那里可能有程序正在运行，因此杀死它前应先询问。旧版本 Windows 守护进程会在打开时失败并返回 `not_supported`（`hello.features` 缺少 `pty`）。

使用 `keep: { scope, tag? }` 时，程序的生命周期会超过连接，如同 `dtach`：机器上的持有进程会维持该程序及其最近 4 MiB 的输出。`listTerminals(connection, scope)` 列出一个作用域中保留的终端，`attachTerminal(connection, { scope, id, from, onData })` 重新附加并从某个偏移量开始重放输出（`onData` 接收每个分块的偏移量），`terminal.detach()` 结束附加，`closeTerminal`（或 `terminal.close()`）杀死程序。丢弃某个作用域时，先停止在其中打开新终端，然后对每个列出的终端（包括已结束的终端）使用 `await closeTerminal(connection, scope, id)`。关闭连接只会分离。不支持保留终端的旧版守护进程（Windows 上指尚未提供 Windows 保留终端支持的版本）会报告 `not_supported`（`hello.features` 缺少 `keptPty`）。在 Windows 上，持有进程通过命名管道访问；如果守护进程启动于禁止离开的 job 中（例如 SSH 服务器的 job），它会将持有进程保留在该 job 中，连接结束时这些进程可能被一并终止。

```ts
const terminal = await openTerminal(connection, { cwd, cols: 80, rows: 24, keep: { scope: "p4" }, onData });
// 之后，从另一个连接：
const [kept] = await listTerminals(connection, "p4");
const again = await attachTerminal(connection, { scope: "p4", id: kept.id, from: seen, onData });
```

`openProcess(connection, options)` 使用普通管道运行程序，适用于在 stdin 和 stdout 上使用协议的程序，例如 MCP 服务器：`write()` 和 `closeStdin()` 用于输入，通过 `onStdout` 和 `onStderr` 获取原始 stdout 和 stderr 字节，`close()` 杀死其进程组，`exited` 给出其退出码。程序退出时，它在其进程组中启动的内容也会被杀死，因此像 `npx` 这样的包装器不会留下任何运行中的进程。与终端不同，输出不会被回显、转换或合并；它在所有受支持的系统上都能工作。旧版本守护进程会在打开时失败并返回 `not_supported`。`argv` 的运行方式与 `exec` 的 argv 命令相同：在 Windows 上，像 `npx.cmd` 这样的批处理文件会被拒绝，因为 Node 在没有 shell 时也会拒绝它们，因此调用方需要通过 `cmd.exe` 启动它们。

```ts
const server = await openProcess(connection, {
	cwd: "/home/me/project",
	argv: ["npx", "-y", "@modelcontextprotocol/server-filesystem", "."],
	onStdout: (bytes) => parser.push(bytes),
});
server.write(`${JSON.stringify(initialize)}\n`);
```

`connectionFetch(connection, options)` 返回标准的 `fetch`，其请求从连接所在的机器发出，因此只有该机器能访问的服务器（其 `localhost`、它所在的 VPN）也能响应（[docs/http.md](docs/http.md)）：使用操作系统的信任存储及其代理变量（回环地址始终直连）；流式响应体在未读取时会在该机器上等待；`signal` 和 `redirect` 与 `fetch` 中的含义相同。它会在第一次请求时在那里启动 `pi-env http`，并在程序结束或请求失败（视为连接丢失）后再次启动；失败的请求绝不会重发。`close()` 会结束它。`openHttp(connection, options)` 是更低层的接口：单个程序，一旦它结束，其请求就会因连接丢失而失败。旧版本守护进程遇到这些功能时会以 `not_supported` 失败。

```ts
const machine = connectionFetch(connection);
const response = await machine.fetch("https://mcp.corp.internal/mcp", { method: "POST", headers, body });
```

`Connection` 可以通过命令启动守护进程（`command`，会在其后追加 `serve --token <hex>`），也可以通过其他方式打开到某个守护进程的字节流（`transport`）：接收 token 的函数，解析为 `{ write, close }`，并通过传入的事件报告守护进程的字节、诊断文本和流结束。该流就是守护进程的 stdout：先是同步行 `PI-ENV <token>\n`，然后是帧，任意分块；关闭流会结束守护进程的工作（保留终端除外），如同 stdin EOF；返回 promise 的 `close` 会通知流何时消失。两者都会收到一个在连接关闭时中止的信号，因此进行中的启动操作（检测、上传）会停止，而 `await connection.close()` 会在启动过程和连接的传输都停止后解析完成。分帧、keepalive 和连接丢失处理对两者相同。p2 用它连接运行 `pi-env agent` 的机器，并通过中继通道访问：

```ts
const connection = new Connection({
	transport: async (token, events) => {
		const socket = await openChannel(); // 任意能双向传输字节的通道
		socket.send(JSON.stringify({ type: "pi-env", token }));
		socket.on("message", (bytes) => events.data(bytes));
		socket.on("close", () => events.end("channel closed"));
		return { write: (bytes) => socket.send(bytes), close: () => socket.close() };
	},
});
```

支持的远程系统：Linux、macOS、Android（Termux）和 Windows，架构为 x86-64 和 arm64。在 Windows 上，字符串命令通过 Git Bash 运行，方式与 `NodeExecutionEnv` 在该平台运行它们相同；argv 命令直接运行。

## 开发

`npm run build:daemon` 使用 Cargo 构建守护进程。从源码检出运行应用前需要先构建它：在已发布包中，`bin/` 只包含已发布的守护进程，因此 `localDaemon()` 会回退到 `daemon/target` 中最新的构建（p2 的 `@` 文件补全需要它）。测试通过管道与 `daemon/target/debug/pi-env` 通信，或使用 `PI_ENV_DAEMON` 指定的二进制文件（CI 以这种方式测试发布构建）。它们对 `RemoteExecutionEnv` 运行 Durable 的环境一致性测试套件，并将随机操作序列和 Durable 工具与同一机器上的 `NodeExecutionEnv` 进行对比。设置 `PI_ENV_SSH_HOST` 后，`test/ssh-external.test.ts` 会通过真实的 SSH 服务器运行该测试套件。

Windows 版守护进程会使用 `curl` 下载 Microsoft 的控制台宿主（NuGet 包 `Microsoft.Windows.Console.ConPTY`，在 `daemon/build.rs` 中按版本和 SHA-256 固定）并将其嵌入。没有网络访问时，将 `PI_ENV_CONPTY_PACKAGE` 设置为 `.nupkg` 的副本；它同样会被校验。其许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。