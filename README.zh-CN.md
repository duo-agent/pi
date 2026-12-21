<p align="center">
  <a href="https://pi.dev">
    <img alt="pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square" /></a>
</p>

> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

> 新贡献者提交的 issue 和 PR 默认会被自动关闭。维护者每天审查被自动关闭的 issue。参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的智能体运行框架（agent harness），你可以按自己的方式改造它。

让 Pi 适应你的工作流，而不是反过来。使用[扩展](packages/coding-agent/docs/extensions.md)、[技能](packages/coding-agent/docs/skills.md)、[提示词模板](packages/coding-agent/docs/prompt-templates.md)和[主题](packages/coding-agent/docs/themes.md)自定义 Pi。将它们打包为 [Pi 包](packages/coding-agent/docs/packages.md)，并通过 npm 或 git 分享。

Pi 自带强大的默认功能，但刻意不包含子智能体（sub-agents）和计划模式（plan mode）等功能。让 Pi 构建你想要的功能，或安装一个按你的方式实现它的包。

以[交互方式](packages/coding-agent/docs/usage.md)使用 Pi，在[打印或 JSON 模式](packages/coding-agent/docs/cli.md)下自动化它，通过 [RPC](packages/coding-agent/docs/rpc.md) 控制它，或用 [Pi TypeScript SDK](packages/coding-agent/docs/sdk.md) 构建应用。真实集成示例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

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

在希望 Pi 工作的目录中启动它：

```bash
cd /path/to/project
pi
```

要使用内置 AI 提供方，在 Pi 内运行 `/login` 关联订阅或 API 密钥。然后给 Pi 一个任务。

完整设置和使用说明见[文档](https://pi.dev/docs/latest)，演示见 [pi.dev](https://pi.dev)。

## 使用 Nix 运行

```bash
nix run github:earendil-works/pi/stable
```

`stable` 指向最新发布。用 `nix profile add github:earendil-works/pi/stable` 安装，用 `nix profile upgrade pi` 更新。使用发布标签如 `github:earendil-works/pi/v1.0.0` 固定版本，或用 `github:earendil-works/pi` 获取 `main` 上未发布的改动。Nix 从源码构建 Pi。

支持 Linux 和 macOS 上的 ARM64 与 x86-64。使用 `nix build .` 或 `nix run .` 构建或运行你的检出。

Nix 构建在离线环境下进行，因此内置模型数据来自 `nix/model-catalog.json` 中固定的 pi.dev 模型目录修订版。运行时，Pi 仍照常叠加来自 pi.dev 的较新目录数据。当固定项不再匹配检出时（例如新增了提供方，或某个提供方新增了模型类型），Nix 工作流会在 `main` 上更新该固定项。手动刷新：

```bash
npm run update:model-catalog-pin
```

## 包

本 monorepo 包含 Pi CLI 及其支持库。

| 包 | 说明 |
|---------|-------------|
| **[@earendil-works/chord](packages/chord)** | 跨进程应用的对象运行时：契约、文档、存储、链接、支持热重载的插件、HTTP、worker、Web 与终端客户端 |
| **[@earendil-works/pi-telemetry](packages/telemetry)** | 厂商中立的遥测契约、参考适配器、一致性测试和类型化 schema |
| **[@earendil-works/pi-ai](packages/ai)** | 统一的多提供方 LLM API（OpenAI、Anthropic、Google 等） |
| **[@earendil-works/pi-durable](packages/durable)** | 持久化的对话、任务和文档运行时 |
| **[@earendil-works/pi-agent-core](packages/agent)** | 支持工具调用和状态管理的智能体运行时 |
| **[@earendil-works/pi-coding-agent](packages/coding-agent)** | 交互式编码智能体 CLI |
| **[@earendil-works/pi-tui](packages/tui)** | 带差分渲染的终端 UI 库 |

Slack/聊天自动化和工作流见 [earendil-works/pi-chat](https://github.com/earendil-works/pi-chat)。

## 权限与容器化

Pi 不包含用于限制文件系统、进程、网络或凭据访问的内置权限系统。默认情况下，它使用启动它的用户和进程的权限运行。

如果需要更强的隔离边界，请将 Pi 容器化或沙箱化。三种模式见 [packages/coding-agent/docs/containerization.md](packages/coding-agent/docs/containerization.md)：

- **Gondolin 扩展**：将 `pi` 和提供方的认证信息保留在宿主机，同时将内置工具和 `!` 命令路由到本地 Linux micro-VM。
- **普通 Docker**：在本地容器中运行整个 `pi` 进程，实现简单隔离。
- **OpenShell**：在策略控制的沙箱中运行整个 `pi` 进程。

## 贡献

贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)，项目专用规则（面向人类和智能体）见 [AGENTS.md](AGENTS.md)。Pi 的长期规划也可在 [RFC](https://rfc.earendil.com/keyword/pi) 中找到。

## 开发

```bash
npm install --ignore-scripts  # 安装所有依赖，不运行生命周期脚本
npm run build         # 刷新模型数据，然后构建所有包
npm run build:offline # 使用现有模型数据离线重新构建
npm run check         # Lint、格式检查和类型检查
./test.sh            # 运行测试（没有 API 密钥时跳过依赖 LLM 的测试）
./pi-test.sh         # 从源码运行 pi（可在任意目录运行）
```

### 在 monorepo 外使用本地包

将每个公共包构建为一套一致的本地产物：

```bash
npm run pack:packages -- --out .artifacts/pi-packages
```

这会在构建 `pi-ai` 前刷新模型数据。如果模型数据已经准备好，可传入 `--offline-model-data` 避免访问网络。

然后配置外部项目使用其中一个包，并从同一套产物中解析其所有 Pi 依赖。默认使用 npm：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-durable \
  --package @earendil-works/pi-agent-core
cd ../my-project
npm install --ignore-scripts
```

对于 pnpm 项目，将 `--consumer` 指向工作区根目录：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-agent-core \
  --package-manager pnpm
cd ../my-project
pnpm install --ignore-scripts
```

每个直接依赖都重复传入 `--package`。该命令会用内容寻址的本地 `file:` 引用更新使用方项目的 `package.json`。对于 npm，它把传递依赖覆盖写入 `package.json`；对于 pnpm，则写入 `pnpm-workspace.yaml`。安装或更新使用方项目期间，请保持产物目录可用。修改 Pi 源码后，重新运行两条命令。

## 从发布源码构建独立二进制

GitHub 发布版本包含一个带版本号的源码归档，其校验值记录在该发布的 `SHA256SUMS` 文件中。解压并运行官方独立二进制所用的同一构建脚本：

```bash
VERSION="<release-version>"
tar -xzf "pi-${VERSION}-source.tar.gz"
cd "pi-${VERSION}"
./scripts/build-binaries.sh --offline-model-data --platform linux-x64 --out "$PWD/out"
```

归档包含随发布附带的模型数据和原生预构建产物。`--offline-model-data` 使用这些模型数据而不刷新提供方目录。脚本会安装依赖并连同运行时资源构建可执行文件；如果依赖已提供，传入 `--skip-install`。

## 供应链加固

我们将 npm 依赖变更视为需审查的代码变更。

- 直接外部依赖固定为精确版本。内部工作区包仍使用版本范围。
- `.npmrc` 设置 `save-exact=true` 和 `min-release-age=2`，避免 npm 解析时使用当天发布的依赖版本。
- `package-lock.json` 是依赖的权威来源。除非设置 `PI_ALLOW_LOCKFILE_CHANGE=1`，pre-commit 会阻止意外的 lockfile 提交。
- `npm run check` 验证固定的直接依赖、原生 TypeScript 导入兼容性，以及生成的 coding-agent 安装锁。
- pi.dev 安装器从根 lockfile 生成的 `packages/coding-agent/install-lock/` 安装，以固定传递依赖。npm 包则不固定传递依赖。
- 本地发布冒烟测试和 npm 发布使用同一个 tarball 打包器；npm 发布已验证的 tarball，而不是重新打包工作区目录。
- 本地发布版本的安装、文档中说明的 npm 安装以及 `pi update --self`，在支持的地方使用 `--ignore-scripts`。
- CI 使用 `npm ci --ignore-scripts` 安装，且定时 GitHub 工作流运行 `npm audit --omit=dev` 和 `npm audit signatures --omit=dev`。
- 安装锁生成会为依赖生命周期脚本维护一份明确的允许列表；新增带生命周期脚本的依赖在审查通过前会导致检查失败。

## 分享你的开源编码智能体会话

如果你将 Pi 或其他编码智能体用于开源工作，请分享你的会话。

与玩具基准测试相比，公开的开源会话数据通过真实任务、工具使用、失败和修复来帮助改进编码智能体。

完整说明见 [X 上的这篇帖子](https://x.com/badlogicgames/status/2037811643774652911)。

发布会话请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)。设置说明见其 README.md。你只需要 Hugging Face 账号、Hugging Face CLI 和 `pi-share-hf`。

也可以观看[这个视频](https://x.com/badlogicgames/status/2041151967695634619)，我在其中演示如何发布自己的 `pi-mono` 会话。

我会定期在这里发布自己的 `pi-mono` 工作会话：

- [Hugging Face 上的 badlogicgames/pi-mono](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 许可证

MIT

### Fork 与 Google AI Ultra 套餐登录

pi 的 Google AI Ultra 套餐登录使用 Google 仅批准给 pi 使用的 Google OAuth 客户端（位于 [`packages/coding-agent/src/core/client-identity.ts`](packages/coding-agent/src/core/client-identity.ts) 的 `PI_GOOGLE_AI_ULTRA_CLIENT`）。Fork 以及基于 pi 的包构建的其他应用必须注册自己的 Google OAuth 客户端并替换 pi 的客户端。`@earendil-works/pi-ai` 不附带客户端；参见 [`packages/ai/README.md`](packages/ai/README.md#oauth-providers) 中的 "OAuth Providers"。

<p align="center">
  <a href="https://pi.dev">pi.dev</a> 域名由以下捐赠方慷慨提供：
  <br /><br />
  <a href="https://exe.dev"><img src="packages/coding-agent/docs/images/exy.png" alt="Exy mascot" width="48" /><br />exe.dev</a>
</p>