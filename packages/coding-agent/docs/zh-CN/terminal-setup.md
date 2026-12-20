# 配置终端

大多数现代终端无需额外设置即可与 Pi 配合使用。当带修饰键的按键、滚动、链接、图片、颜色或输入法编辑器（IME）定位表现不符合预期时，请使用本页。

Pi 使用扩展按键协议，以便终端能够区分 `Shift+Enter`、`Alt+Enter` 等组合与普通 `Enter`。终端代理、多路复用器和 IDE 内置终端可能会改变或丢弃这些信息。

## 故障排查

| 症状 | 从这里开始 |
|---|---|
| `Shift+Enter` 提交而不是插入新行 | 下方你所用终端的章节；tmux 请参见[在 tmux 中运行 Pi](tmux.md) |
| `Alt+Enter` 不排队后续消息 | [WezTerm](#wezterm)、[Alacritty](#alacritty) 或 [Windows Terminal](#windows-terminal) |
| 全屏滚动异常缓慢 | [iTerm2](#iterm2) |
| 链接可用但不显示悬停预览 | [Ghostty](#ghostty) |
| 未检测到内联图片或颜色 | [覆盖检测到的能力](#override-detected-capabilities) |
| IME 候选窗口出现在错误位置 | [WezTerm](#wezterm) 或 [IntelliJ IDEA](#intellij-idea-integrated-terminal) |
| 带修饰键的按键仅在 tmux 中失效 | [在 tmux 中运行 Pi](tmux.md) |
| Pi 退出后，移动鼠标或输入会把 `[<35;12;5M` 或 `[;;;129:3u` 之类的文本输入到 shell 提示符 | [在 Pi 被杀死后恢复终端](#recover-the-terminal-after-pi-was-killed) |

使用 `/hotkeys` 查看 Pi 当前生效的快捷键。更改方法请参见[键位绑定](keybindings.md)。

## Kitty

Kitty 无需额外配置即可支持所需的键盘协议。

<a id="iterm2"></a>

## iTerm2

常规终端模式无需额外配置即可工作。

### 修复全屏滚动缓慢

在全屏模式下，Pi 拥有视口，因此 iTerm2 发送鼠标滚轮报告而不是滚动原生终端历史。快速的触控板手势可能每次只能移动大约一行。

要改变此行为：

1. 打开 **iTerm2 > Settings > Advanced**。
2. 搜索 **Trackpad scrolls fast?**。
3. 将其设为 **No**。

这是 iTerm2 的全局设置，也可能改变原生触控板滚动。底层行为跟踪于 [iTerm2 issue 9619](https://gitlab.com/gnachman/iterm2/-/work_items/9619)。

## Apple Terminal

Pi 在可用时启用增强按键报告。如果 Terminal.app 仍为 `Shift+Enter` 发送普通 Return 或 `ESC` + Return，Pi 会使用本地 macOS 修饰键回退，并将其视为 `Shift+Enter`。未按 Shift 的 `ESC` + Return 仍为 `Alt+Enter`。

该回退仅在 Pi 与 Terminal.app 运行在同一台 Mac 上时有效。Pi 通过 SSH 在其他机器上运行时无法检查本地修饰键状态。

<a id="ghostty"></a>

## Ghostty

如果 `Alt+Backspace` 不起作用，请把此映射添加到 Ghostty 的配置中：

```text
keybind = alt+backspace=text:\x1b\x7f
```

配置文件在 macOS 上位于 `~/Library/Application Support/com.mitchellh.ghostty/config`，在 Linux 上位于 `~/.config/ghostty/config`。

较旧的 Claude Code 配置可能包含：

```text
keybind = shift+enter=text:\n
```

这会发送原始换行符，Pi 无法将其与 `Ctrl+J` 区分。如果添加该映射仅仅是因为较旧的 Claude Code 安装，请移除它。Pi 已经把 `Ctrl+J` 绑定为换行替代键，因此该映射看起来可能有效，但实际上仍会阻止 Pi 和 tmux 收到真正的 `Shift+Enter` 事件。

### 在全屏模式下打开链接

链接在全屏模式下仍可点击，但在 Pi 捕获鼠标输入时，Ghostty 不会显示其通常的悬停下划线或 URL 预览。在 macOS 上按住 `Shift+Command`，在 Linux 上按住 `Shift+Ctrl` 可使用 Ghostty 的原生链接处理。

<a id="wezterm"></a>

## WezTerm

WezTerm 通常通过 xterm 扩展按键报告 `Shift+Enter`。要显式启用 Kitty 键盘协议，请创建 `~/.wezterm.lua`：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.enable_kitty_keyboard = true
return config
```

### 在 macOS 上转发 Alt+Enter

WezTerm 在 macOS 上默认把 `Option+Enter` 绑定为全屏。要将其用于 Pi 的后续消息队列，请把此条目添加到 `config.keys` 表：

```lua
{
  key = 'Enter',
  mods = 'ALT',
  action = wezterm.action.SendString('\x1b[13;3u'),
}
```

完整的最小配置为：

```lua
local wezterm = require 'wezterm'
local config = wezterm.config_builder()
config.keys = {
  {
    key = 'Enter',
    mods = 'ALT',
    action = wezterm.action.SendString('\x1b[13;3u'),
  },
}
return config
```

### 在 WSL 中定位 IME 候选窗口

如果 CJK IME 候选在 WSL 中不跟随 Pi 的文本光标，请显示硬件光标：

```bash
export PI_HARDWARE_CURSOR=1
pi
```

也可以在 Pi 设置中把 `showHardwareCursor` 设为 `true`。

<a id="alacritty"></a>

## Alacritty

Alacritty 通常报告 `Shift+Enter`。在 macOS 上，`Option+Enter` 可能以普通 `Enter` 到达。把它添加到 `~/.config/alacritty/alacritty.toml` 以转发给 Pi：

```toml
[[keyboard.bindings]]
key = "Enter"
mods = "Alt"
chars = "\u001b[13;3u"
```

更改文件后请重启 Alacritty。

## VS Code 内置终端

VS Code 1.109.5 及更高版本默认在内置终端中启用 Kitty 键盘协议。

对于较旧版本，请在 `keybindings.json` 中添加 `Shift+Enter` 终端绑定：

```json
{
  "key": "shift+enter",
  "command": "workbench.action.terminal.sendSequence",
  "args": { "text": "\u001b[13;2u" },
  "when": "terminalFocus"
}
```

用户 `keybindings.json` 文件通常位于：

- macOS：`~/Library/Application Support/Code/User/keybindings.json`
- Linux：`~/.config/Code/User/keybindings.json`
- Windows：`%APPDATA%\\Code\\User\\keybindings.json`

## Zed 内置终端

把这些绑定添加到 Zed 的 `keymap.json`：

```json
{
  "context": "Terminal",
  "bindings": {
    "shift-enter": ["terminal::SendText", "\u001b[13;2u"],
    "ctrl--": ["terminal::SendText", "\u001b[45;5u"],
    "ctrl-alt-]": ["terminal::SendText", "\u001b[93;7u"]
  }
}
```

<a id="windows-terminal"></a>

## Windows Terminal

Windows Terminal 使用 Pi 在 Windows 和 WSL 上的默认快捷键。完整列表请参见[键位绑定](keybindings.md)。

### 转发 Shift+Enter

Pi 在 Windows 上原生运行时，会检查本地 Shift 键状态，并在按住 Shift 时把普通 Return 或 `ESC` + Return 视为 `Shift+Enter`。该回退在 WSL 或 SSH 下不工作。如果 `Shift+Enter` 仍然提交，请显式转发它。

使用 `Ctrl+Shift+,` 或 **Settings > Open JSON file** 打开 Windows Terminal 的 `settings.json`。把此对象添加到其 `actions` 数组：

```json
{
  "command": { "action": "sendInput", "input": "\u001b[13;2u" },
  "keys": "shift+enter"
}
```

完全关闭并重新打开 Windows Terminal，然后验证 `Shift+Enter` 在 Pi 中插入新行。

### 使用 Alt+Enter 发送后续消息

Windows Terminal 默认把 `Alt+Enter` 绑定为全屏。因此 Pi 在 Windows 和 WSL 上使用 `Ctrl+Q` 发送后续消息。

如果改用 `Alt+Enter`，请配置 Windows Terminal 转发该按键，并在 Pi 的 `keybindings.json` 中把 `app.message.followUp` 绑定为 `alt+enter`。参见[键位绑定](keybindings.md#assign-keybindings)。

## xfce4-terminal 和 Terminator

这些终端无法可靠地区分带修饰键的 Enter 与普通 `Enter`，因此 `Ctrl+Enter` 或 `Shift+Enter` 等自定义绑定可能不工作。

需要这些快捷键时，请使用支持现代扩展按键的终端，例如 Kitty、Ghostty、WezTerm、iTerm2、Windows Terminal 或兼容的 Alacritty 构建版本。

<a id="intellij-idea-integrated-terminal"></a>

## IntelliJ IDEA 内置终端

IntelliJ IDEA 的内置终端无法可靠地区分 `Shift+Enter` 与普通 `Enter`。请使用 `Ctrl+J` 换行，或在支持现代扩展按键的终端中运行 Pi。

如果 IME 候选窗口不跟随文本光标，请显示硬件光标：

```bash
export PI_HARDWARE_CURSOR=1
pi
```

<a id="override-detected-capabilities"></a>

## 覆盖检测到的能力

Pi 会自动检测 OSC 8 超链接、内联图片协议和真彩色支持。终端代理或多路复用器可能使检测不准确。

| 能力 | 环境变量 | 设置 |
|---|---|---|
| 超链接 | `PI_HYPERLINKS=1\|0\|auto` | `terminal.hyperlinks: true\|false\|"auto"` |
| 内联图片 | `PI_IMAGE_PROTOCOL=kitty\|iterm2\|none\|auto` | `terminal.images: "kitty"\|"iterm2"\|false\|"auto"` |
| 真彩色 | `PI_TRUE_COLOR=1\|0\|auto` | `terminal.trueColor: true\|false\|"auto"` |

设置优先于环境变量。未设置的值或 `auto` 保留自动检测。

GNU screen 仅在 `~/.screenrc` 中设置 `truecolor on`（screen 4.7 或更高版本）时才转发真彩色，因此当 `TERM` 以 `screen` 开头时 Pi 使用 256 色。如果你已启用它，请设置 `PI_TRUE_COLOR=1`。

只强制完整终端路径都支持的能力。不受支持的转义序列可能破坏渲染。规范的值定义请参见[环境变量](environment-variables.md#pi-process-configuration)和[设置](settings.md)。

<a id="recover-the-terminal-after-pi-was-killed"></a>

## 在 Pi 被杀死后恢复终端

Pi 在运行期间会开启按键、鼠标和粘贴报告，以及全屏模式下的备用屏幕。它会在退出时关闭这些功能。如果 Pi 被杀死（`kill -9`、任务管理器、内存不足），它们会保持开启，shell 会把报告输入到提示符中。

真正的解决办法是找到杀死 Pi 的原因并阻止它。在终端中查找 `JavaScript heap out of memory`，或检查结束进程的脚本或 IDE，并用你的发现[提交 issue](https://github.com/earendil-works/pi/issues)。

要重置终端，请在受影响的窗格中运行以下命令。再次启动并退出 Pi 是不够的。

bash 或 zsh：

```bash
printf '\e[<16u\e[=0;1u\e[>4;0m\e[?2004;1000;1002;1003;1004;1006l\e[?7;25h'
```

PowerShell：

```powershell
$e = [char]27; [Console]::Write("$e[<16u$e[=0;1u$e[>4;0m$e[?2004;1000;1002;1003;1004;1006l$e[?7;25h")
```

如果提示符仍显示 Pi 的最后画面，还请运行 `printf '\e[?1049l'` 或 `[Console]::Write("$([char]27)[?1049l")`。仅在这种情况下运行：否则会干扰 shell 的行编辑器。

如果你无法在该窗格中输入，请在另一个标签页中启动 Pi 并询问它："Reset my other terminal tab with the reset sequence from Pi's terminal-setup docs."。然后在已修复的标签页中按 `Ctrl+C` 清除该行。

<a id="program-status"></a>

## 程序状态

Pi 使用[程序状态协议（OSC 7501）](https://www.superlogical.com/rex/docs/build/program-status)报告其状态，以便终端和智能体仪表板显示它正在工作、等待你、已完成还是失败：

| 状态 | 何时 |
|---|---|
| `working` | 智能体运行或压缩正在进行。消息为会话名称。 |
| `blocked` | 扩展对话框或登录正在等待你。消息为对话框标题。 |
| `done` | 运行结束。消息为会话名称。 |
| `error` | 运行以不会重试的错误结束。消息为错误的第一行。 |
| `idle` | Pi 已启动，或你取消了运行。 |

报告从不包含提示词或模型输出。Pi 仅在终端回答协议的支持查询后发送它们；tmux 和 screen 不会转发。设置 `PI_PROGRAM_STATUS=1` 可不经询问直接发送报告，或设置 `PI_PROGRAM_STATUS=0` 将其关闭。

<a id="program-resume"></a>

## 程序恢复

Pi 通过[程序恢复协议（OSC 7577）](https://www.superlogical.com/rex/docs/build/program-resume)告诉终端在终端重启后如何恢复会话。支持该协议的终端会在环境中设置 `OSC7577_TOKEN`；Pi 仅在设置了它时才报告。

该命令包含恢复会话所需的一切，因为终端运行它时没有 Pi 的环境：会话 ID（或从会话目录之外打开的会话的文件路径）、当这些文件夹不是默认值时带上 `--agent-dir` 和 `--session-dir`，以及 Pi 启动时所用的限制和资源标志（按输入原样，包括工具、扩展、技能、提示词模板、主题、上下文文件、系统提示词、项目信任、`--models`）。例如 `pi --session <id> -t read,grep`。终端在会话目录中运行它。其他标志被省略，因为会话保留其模型、思考级别和名称。退出时 Pi 打印的命令相同，只是不含重复的标志。

Pi 在你启动、恢复或分叉会话时更新该命令，并在新会话的消息 第一条消息后更新。当新会话还没有消息时、当你退出（`Ctrl+D`、两次 `Ctrl+C`、`/quit`）时，以及当 Pi 带标志启动而你又从另一目录打开会话时，它会移除该命令，因为标志中的相对路径会指向别处。当终端关闭或重启并结束 Pi 时，Pi 会把该命令留在原处，以便终端恢复它。

终端仅在规则信任该命令时才恢复。带 `flags` 表的 Rex 规则目前对 Pi 不适用（Node 会覆盖 Rex 检查所依据的命令行），因此请为你使用的每种标志组合添加一条规则，标志顺序与你输入的一致。在 Rex 的 `init.lua` 中：

```lua
-- One rule per command: the words after `pi`, as Pi reports them.
local function trust_pi(name, ...)
	rex.set("resume.trust.pi_" .. name, { command = { "pi", ... } })
end

local id = rex.match.uuid
trust_pi("plain", "--session", id)
trust_pi("readonly", "--session", id, "-t", "read,grep,find,ls")
trust_pi("readonly_noext", "--session", id, "-t", "read,grep,find,ls", "--no-extensions")
-- A separate profile set with PI_CODING_AGENT_DIR and PI_CODING_AGENT_SESSION_DIR: absolute paths, before --session
trust_pi("work", "--agent-dir", "/home/you/.pi/work/agent", "--session-dir", "/home/you/.pi/work/agent/sessions", "--session", id)
```

没有规则列出的组合启动的 Pi 会恢复为普通 shell，而不是不带标志。

Pi 在启动时从自身环境中移除 `OSC7577_TOKEN`，因此它启动的 shell、编辑器和扩展进程无法替换它的命令或注册自己的命令。终端是否以及何时恢复命令由终端决定。