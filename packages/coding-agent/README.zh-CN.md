<p align="center">
  <a href="https://pi.dev">
    <img alt="Pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square&logo=npm&logoColor=white" /></a>
</p>

> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

> 新贡献者提交的 issue 和 PR 会被自动关闭。维护者每天都会审查被关闭的提交项。参见 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的智能体运行框架（agent harness），你可以按自己的方式改造它。

让 Pi 适应你的工作流，而不是反过来。使用[扩展](docs/extensions.md)、[技能](docs/skills.md)、[提示词模板](docs/prompt-templates.md)和[主题](docs/themes.md)自定义 Pi。将它们打包为 [Pi 包](docs/packages.md)，并通过 npm 或 git 分享。

Pi 自带强大的默认功能，但刻意不包含子智能体（sub-agents）和计划模式（plan mode）等功能。让 Pi 构建你想要的功能，或安装一个按你的方式实现它的包。

以[交互方式](docs/usage.md)使用 Pi，在[打印或 JSON 模式](docs/cli.md)下自动化它，通过 [RPC](docs/rpc.md) 控制它，或用 [Pi TypeScript SDK](docs/sdk.md) 构建应用。真实集成示例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 快速开始

安装命令行界面：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Windows 上：

```shell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器会固定所有依赖的版本，并通过 `pi update` 更新 Pi。或者直接用 npm 安装，但 npm 不会固定传递依赖：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Pi 需要 Node.js 22.19 或更高版本。macOS、Linux 和 Windows 安装器可在需要时安装它。正常通过 npm 安装 Pi 时，不需要运行依赖的生命周期脚本。

在 macOS 和 Linux 上，Nix 用户可以通过 `nix profile add github:earendil-works/pi/stable` 安装最新发布。更新和固定发布版本的方法见[快速开始](docs/quickstart.md#1-install-pi)。

在希望 Pi 工作的目录中启动它：

```bash
cd /path/to/project
pi
```

要使用内置 AI 提供方，在 Pi 内运行 `/login` 关联订阅或 API 密钥。然后给 Pi 一个任务。

完整设置和使用说明见[文档](docs/index.md)。

## 分享你的开源编码智能体会话

如果你将 Pi 用于开源工作，请分享你的编码智能体会话。

公开的开源会话数据利用真实开发工作流，帮助改进模型、提示词、工具和评估。

完整说明见 [X 上的这篇帖子](https://x.com/badlogicgames/status/2037811643774652911)。

发布会话请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)，并准备 Hugging Face 账号和 Hugging Face CLI。

- [演示视频](https://x.com/badlogicgames/status/2041151967695634619)：如何发布 Pi 会话
- 已发布的 Pi 开发会话：[Hugging Face 上的 `badlogicgames/pi-mono`](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 开发

克隆仓库、安装依赖，并从源码运行 Pi：

```bash
git clone https://github.com/earendil-works/pi
cd pi
npm install --ignore-scripts
./pi-test.sh
```

`pi-test.sh` 可在任意目录调用，并会保留调用者的工作目录。

提交变更前，运行：

```bash
npm run check
./test.sh
```

在创建 issue 或拉取请求前，请阅读 [CONTRIBUTING.md](https://github.com/earendil-works/pi/blob/main/CONTRIBUTING.md)。它定义了贡献门槛、issue 质量标准和必需检查。仓库专用的实现、测试、依赖和发布规则见 [AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md)。

## 许可证

MIT

### Fork 与 Google AI Ultra 套餐登录

pi 的 Google AI Ultra 套餐登录使用一个 Google 仅批准给 pi 使用的 Google OAuth 客户端（位于 [`packages/coding-agent/src/core/client-identity.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/client-identity.ts) 的 `PI_GOOGLE_AI_ULTRA_CLIENT`）。Fork 以及基于 pi 的包构建的其他应用必须注册自己的 Google OAuth 客户端并替换 pi 的客户端。`@earendil-works/pi-ai` 不附带客户端；参见其 README 中的 [OAuth Providers](https://github.com/earendil-works/pi/blob/main/packages/ai/README.md#oauth-providers)。