# 在隔离环境中运行 Pi

使用隔离环境来限制生成命令能够访问或影响的文件、凭据、进程和网络服务。

你可以隔离整个 Pi 进程，也可以把 Pi 保留在主机上，并将选定的工具路由到隔离环境。

## 选择隔离方法

| 方法 | Pi 运行位置 | 隔离的内容 | 凭据处理 | 适用场景 |
|---|---|---|---|---|
| 普通 Docker | 容器 | Pi、内置工具、`!` 命令和扩展 | 传入容器的凭据 | 简单直接的本地容器边界 |
| Docker Sandboxes | 托管沙箱 | Pi、内置工具、`!` 命令和扩展 | 模型提供方凭据留在主机上，由代理替换 | 不暴露真实提供方密钥的托管本地隔离 |
| OpenShell | 本地或远程沙箱 | Pi、内置工具、`!` 命令和扩展 | 策略控制的凭据和推理路由 | 文件系统、进程、网络和凭据策略 |
| Gondolin 扩展 | 主机 | 内置工具和 `!` 命令 | Pi 存储的凭据留在主机上，但命令继承主机环境变量 | 用本地微型虚拟机执行工具，同时保留主机界面 |

方法会改变扩展的运行位置。整个 Pi 进程在隔离环境中运行时，其扩展也在那里运行。主机上的 Pi 通过 Gondolin 委托内置工具时，其他扩展工具仍在主机上运行，除非它们也委托自己的工作。

## 决定 Pi 可以访问什么

隔离的进程仍可能影响你暴露给它的资源：

- 读写的主机挂载允许 Pi 修改这些主机文件。
- 挂载 `~/.pi/agent` 会暴露你的 Pi 凭据、设置、扩展和会话。
- 传入容器的环境变量对容器内的进程可见。
- 网络访问可能让代码或工具输出离开环境。
- 仅工具级隔离不会约束主机上的 Pi 进程，也不会约束不使用隔离后端的扩展工具。

只暴露任务所需的工作文件夹、凭据和网络目标。如果不希望写入影响主机，请使用只读挂载，或把文件复制进、复制出环境。

## 使用普通 Docker 运行 Pi

普通 Docker 提供最简单的整进程容器边界。

### 构建镜像

创建 `Dockerfile.pi`：

```dockerfile
FROM node:24-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent

WORKDIR /workspace
ENTRYPOINT ["pi"]
```

在包含该文件的目录中构建：

```bash
docker build -t pi-sandbox -f Dockerfile.pi .
```

### 启动 Pi

在你希望 Pi 访问的工作文件夹中运行：

```bash
docker run --rm -it \
  -e ANTHROPIC_API_KEY \
  -v "$PWD:/workspace" \
  -v pi-agent-home:/root/.pi/agent \
  pi-sandbox
```

把 `ANTHROPIC_API_KEY` 替换为你的模型提供方所需的凭据。命名卷 `pi-agent-home` 在多次运行之间保留容器本地的设置、凭据和会话。

除非容器应能访问你主机上的 Pi 配置和凭据，否则不要挂载主机的 `~/.pi/agent`。

### 验证工作区

在 Pi 中运行：

```text
!pwd
```

该命令应报告 `/workspace`。`/workspace` 下的更改会穿透写入挂载的主机文件夹。如果不能接受，请移除绑定挂载或使用只读挂载。

## 使用 Docker Sandboxes 运行 Pi

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) 在托管沙箱中运行完整的 Pi 进程。其代理可以把真实的模型提供方凭据保留在主机上，并在请求离开沙箱时替换进去。

在创建沙箱之前配置凭据。不要在沙箱内运行 `/login`，因为那会把真实凭据写入沙箱。

### 使用 Claude Pro 或 Max 令牌

在装有 Claude Code 的机器上用 `claude setup-token` 生成令牌。如果已经配置了 `anthropic` 密钥，请先移除它，以免代理在 Bearer 令牌之外额外添加 API 密钥头：

```bash
sbx secret rm anthropic

sbx secret set-custom \
  --host api.anthropic.com \
  --env ANTHROPIC_OAUTH_TOKEN \
  --placeholder 'sk-ant-oat01-{rand}'
```

`sbx secret set-custom` 从标准输入读取真实令牌。沙箱收到的是 OAuth 形式的占位符，代理只会在发往所配置主机的请求中将其替换。

对于 Anthropic API 密钥，请改用 `sbx secret set anthropic`。

### 启动 Pi

在你希望挂载的工作文件夹中运行：

```bash
sbx run --kit "docker.io/sbx/pi-kit:latest" pi
```

对于已有沙箱，以非交互方式运行 Pi：

```bash
sbx exec <sandbox-name> -- pi -p "list the failing tests"
```

其他模型提供方、故障排查和镜像固定请参见 [Pi kit 文档](https://github.com/docker/sbx-kits-contrib/tree/main/pi)。

## 使用 OpenShell 运行 Pi

[NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview) 提供具有文件系统、进程、网络、凭据和推理策略的本地或远程沙箱。

### 选择网关

每个沙箱都需要一个活动网关：

```bash
openshell gateway add <gateway-url> --name <name>
openshell gateway select <name>
```

### 创建沙箱

```bash
openshell sandbox create --name pi-sandbox --from pi -- pi
```

Pi、其内置工具、`!` 命令和扩展工具都在 OpenShell 边界内运行。

### 向远程沙箱传输文件

远程网关不会绑定挂载你的主机工作文件夹。请在沙箱内克隆仓库，或显式传输文件：

```bash
openshell sandbox upload pi-sandbox ./working-folder /workspace
openshell sandbox download pi-sandbox /workspace/working-folder ./working-folder-out
```

OpenShell 推理路由可以把原始模型凭据保留在沙箱之外。配置后，把 Pi 指向网关暴露的对应 OpenAI 兼容或 Anthropic 兼容端点。

## 通过 Gondolin 路由工具

[Gondolin](https://github.com/earendil-works/gondolin) 是一个本地 Linux 微型虚拟机。其示例扩展把 Pi 进程和基于文件的模型提供方凭据保留在主机上，同时把内置工具和用户 `!` 命令路由到虚拟机中。

虚拟机内的命令继承主机进程环境，因此通过环境变量提供的模型提供方密钥可能在虚拟机内可见。除非移除敏感变量或更改扩展的环境处理，否则不要把此模式用作凭据边界。

Gondolin 需要 Node.js 23.6 或更高版本，以及通过操作系统包管理器安装的 QEMU。

### 安装扩展

在 Pi 源码检出中：

```bash
mkdir -p ~/.pi/agent/extensions
cp -R packages/coding-agent/examples/extensions/gondolin ~/.pi/agent/extensions/gondolin
cd ~/.pi/agent/extensions/gondolin
npm install --ignore-scripts
```

### 启动 Pi

在你希望挂载的工作文件夹中运行 Pi：

```bash
cd /path/to/working-folder
pi -e ~/.pi/agent/extensions/gondolin
```

该扩展把主机工作文件夹挂载到虚拟机中的 `/workspace`，并覆盖 `read`、`write`、`edit`、`bash`、`grep`、`find` 和 `ls`。`/workspace` 下的文件更改会穿透写入主机。

其他扩展工具仍在主机上运行，除非它们显式委托其操作。在添加可能绕过虚拟机边界的工具之前，请检查 [Gondolin 示例](../../examples/extensions/gondolin/)。