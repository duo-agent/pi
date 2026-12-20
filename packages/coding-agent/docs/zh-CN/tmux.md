# 在 tmux 中运行 Pi

Pi 可以在 tmux 中工作，但 tmux 可能把 `Shift+Enter`、`Ctrl+Enter` 和普通的 `Enter` 报告为同一个按键。开启扩展按键（extended keys），Pi 才能区分它们。

## 检查 tmux 版本

```bash
tmux -V
```

tmux 3.5 及以上版本使用下面推荐的 CSI-u 配置。tmux 3.2 到 3.4 使用旧版本配置。

## 在 tmux 3.5 及以上版本中开启扩展按键

在 `~/.tmux.conf` 中添加以下行：

```tmux
set -g extended-keys on
set -g extended-keys-format csi-u
```

当终端不直接提供 Kitty 键盘协议时，Pi 会请求扩展按键报告。CSI-u 是经由 tmux 转发带修饰键按键的最可靠格式。

## 重启 tmux

该配置作用于 tmux 服务器。为确保配置生效，请关闭现有的 tmux 会话并启动一个新的服务器。

如果你选择在命令行停止服务器，请先保存工作。此命令会终止该服务器管理的所有会话：

```bash
tmux kill-server
tmux
```

## 验证修饰键

在新的 tmux 会话中启动 Pi，并检查：

1. `Shift+Enter` 在编辑器中插入新行。
2. `Enter` 提交提示词。
3. `Alt+Enter` 在 macOS 和 Linux 上排队一条后续消息。Windows 和 WSL 默认使用 `Ctrl+Q`。

如果这些按键仍表现得像普通的 `Enter`，请确认 tmux 外层的终端能够报告带修饰键的按键。参见[配置终端](terminal-setup.md)。

## 使用 tmux 3.2 到 3.4

这些版本支持扩展按键，但不支持 `extended-keys-format csi-u`。只需添加：

```tmux
set -g extended-keys on
```

Pi 支持这些版本使用的 xterm `modifyOtherKeys` 格式。重启 tmux 并重复验证步骤。

更早的版本请升级 tmux，或者在 tmux 之外使用 Pi，而不要依赖带修饰键的 Enter 快捷键。

## 已知问题

| 问题 | 影响版本 | 解决办法 |
|---|---|---|
| 启动时编辑器中会出现 `c0c/0c0c/0c0c` 之类的文本（[tmux#4749](https://github.com/tmux/tmux/issues/4749)） | tmux 3.6 | 升级 tmux。更改 Pi 主题没有帮助。 |