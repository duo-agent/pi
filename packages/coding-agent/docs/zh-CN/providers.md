# 模型提供方

大多数托管模型提供方支持以下一种或两种认证方式：

- 通过 OAuth 支持的浏览器或设备流程登录。
- 提供 API 密钥。

使用 `/login [provider]` 查看各提供方支持的方式。Amazon Bedrock 和 Google Vertex AI 还可以使用环境中的云凭据。

要使用你已经付费的套餐，请参见[订阅](subscriptions.md)。

<a id="authenticate-interactively"></a>

## 交互式认证

运行 `/login` 并选择模型提供方。Pi 会引导你完成其 OAuth 或 API 密钥流程，并把得到的凭据保存在 [`auth.json`](configuration.md#agent-directory) 中。

在远程或无头机器上，OAuth 回调可能无法到达本地进程。出现提示时，请把最终重定向 URL 或授权代码粘贴回 Pi。

运行 `/logout` 并选择模型提供方以移除已存储的凭据。这不会取消设置环境变量、移除 `models.json` 中的认证，也不会在模型提供方处吊销该凭据。

`auth.json` 可能包含 API 密钥和 OAuth 令牌。请妥善保管，不要提交到版本库。

<a id="use-an-api-key-from-the-environment"></a>

## 使用环境变量中的 API 密钥

环境变量适用于 CI 以及 Pi 不应保存密钥的任何场合。在启动 Pi 之前设置变量：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

下表涵盖只有单个主要 API 密钥变量的模型提供方。需要额外配置或支持环境凭据的提供方见[提供方专属配置](#provider-specific-config)。

| 模型提供方 | 环境变量 |
|---|---|
| Anthropic | `ANTHROPIC_API_KEY` |
| Ant Ling | `ANT_LING_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| DeepSeek | `DEEPSEEK_API_KEY` |
| NVIDIA NIM | `NVIDIA_API_KEY` |
| Google Gemini | `GEMINI_API_KEY` |
| GitHub Copilot | `COPILOT_GITHUB_TOKEN` |
| Mistral | `MISTRAL_API_KEY` |
| Groq | `GROQ_API_KEY` |
| Cerebras | `CEREBRAS_API_KEY` |
| xAI | `XAI_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Vercel AI Gateway | `AI_GATEWAY_API_KEY` |
| ZAI Coding Plan（全球） | `ZAI_API_KEY` |
| ZAI Coding Plan（中国） | `ZAI_CODING_CN_API_KEY` |
| OpenCode Zen 和 Go | `OPENCODE_API_KEY` |
| Radius | `RADIUS_API_KEY` |
| TypeSafe（[决策模型](models.md#use-decision-models)） | `TYPESAFE_API_KEY` |
| Hugging Face | `HF_TOKEN` |
| Fireworks | `FIREWORKS_API_KEY` |
| Together AI | `TOGETHER_API_KEY` |
| Baseten | `BASETEN_API_KEY` |
| Kimi For Coding | `KIMI_API_KEY` |
| Meta | `META_API_KEY` |
| MiniMax | `MINIMAX_API_KEY` |
| MiniMax（中国） | `MINIMAX_CN_API_KEY` |
| Moonshot AI（全球和中国） | `MOONSHOT_API_KEY` |
| Qwen Token Plan Team | `QWEN_TOKEN_PLAN_TEAM_API_KEY` |
| Qwen Token Plan Team（中国） | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY` |
| Qwen Token Plan Individual | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY` |
| Qwen Token Plan Individual（中国） | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |
| Xiaomi MiMo | `XIAOMI_API_KEY` |
| Xiaomi MiMo Token Plan（中国） | `XIAOMI_TOKEN_PLAN_CN_API_KEY` |
| Xiaomi MiMo Token Plan（阿姆斯特丹） | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` |
| Xiaomi MiMo Token Plan（新加坡） | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |

Anthropic 还将 `ANTHROPIC_OAUTH_TOKEN` 识别为 API 凭据，将 `ANTHROPIC_AUTH_TOKEN` 识别为 Bearer 认证。

未设置密钥或令牌时，如果同时设置了 `ANTHROPIC_FEDERATION_RULE_ID`、`ANTHROPIC_ORGANIZATION_ID` 和 `ANTHROPIC_IDENTITY_TOKEN_FILE`，Anthropic 会使用工作负载身份联合：Anthropic SDK 用身份令牌换取短期访问令牌并自行刷新（会重新读取身份令牌文件，因此长时间会话期间请确保该文件保持最新）。设置后，`ANTHROPIC_SERVICE_ACCOUNT_ID` 和 `ANTHROPIC_WORKSPACE_ID` 会被透传。

## 从命令加载 API 密钥

要在不把解析出的密钥写入磁盘的情况下使用密钥管理器，请把 `auth.json` 中提供方的 `key` 设为以 `!` 为前缀的命令：

```json
{
  "anthropic": {
    "type": "api_key",
    "key": "!security find-generic-password -ws 'anthropic'"
  }
}
```

Pi 在首次需要密钥时运行该命令，并在进程生命周期内缓存其标准输出。输出为空、超时或退出状态非零时，密钥解析失败：`/login` 会把该提供方显示为 `stored key did not resolve`。要重试（例如登录密钥管理器之后），请在 `/login` 中再次输入相同的 `!command`，或重启 Pi。

<a id="provider-specific-config"></a>

## 提供方专属配置

以下模型提供方有额外设置步骤、需要额外设置，或可以使用其平台提供的凭据。

已存储的 API 密钥凭据可以包含 `env` 对象，其值对该提供方优先于进程环境：

```json
{
  "cloudflare-workers-ai": {
    "type": "api_key",
    "key": "...",
    "env": {
      "CLOUDFLARE_ACCOUNT_ID": "account-id"
    }
  }
}
```

### Radius

Radius 是由 Pi 的构建者 Earendil Works 为 Pi 打造的服务。它提供可定制的 AI 网关，内置组织级控制和分析，以及用于分享你用 Pi 创建的内容的产物。

开始使用时，在 Pi 中运行 `/login radius`。这会把 Radius 添加为模型提供方，其模型像其他提供方的模型一样出现在 `/model` 中。

Radius 还提供 MCP 服务器，因此 Pi 可以为你管理 Radius。

Radius 目前处于早期 alpha 阶段，变化很快。更多信息请参见 [radius.earendil.com](https://radius.earendil.com)。

Radius 认证使用其网关目录，并缓存刷新后的模型元数据以供之后离线启动。在 `models.json` 中配置的自定义 Radius 网关使用自己的目录，而不继承公共的 `radius.pi.dev` 目录。

### OpenRouter

使用 `/login openrouter` 或 `OPENROUTER_API_KEY` 进行认证。

有密钥时，Pi 只列出该密钥可用的 OpenRouter 聊天模型，并附带该密钥的上下文大小、最大输出和价格。这些信息来自 OpenRouter 的 `/models/user` 端点，反映了 OpenRouter 中设置的护栏和提供方限制。图片模型和决策模型不会被过滤。

在交互模式下启动时、打开 `/model` 时、`/login` 之后以及运行 `pi update --models` 时，Pi 会在后台刷新列表。上一次的列表会被保存，并在离线、`pi -p` 和 RPC 模式中使用。在 `/login` 之外切换密钥后，先前密钥的列表会保留到下次刷新。

区域端点会按区域过滤模型。要使用区域端点，请在 [`models.json`](models.md#configure-a-compatible-endpoint) 中设置基础 URL：

```json
{
  "providers": {
    "openrouter": { "baseUrl": "https://us.openrouter.ai/api/v1" }
  }
}
```

如果基础 URL 在 `/models/user` 处拒绝该密钥，或没有该端点（例如配置为 OpenRouter 基础 URL 的代理），Pi 会列出所有 OpenRouter 模型。

### Azure OpenAI

模型提供方 ID 是 `azure`（旧称 `azure-openai-responses`）。在 `auth.json`、`models.json` 和 `settings.json` 中将其用作键，并在 `--model azure/gpt-5.4` 等模型引用中使用它。

`azure` 提供方通过 Responses API 提供 OpenAI 模型，并通过 Chat Completions 提供 Microsoft Foundry 模型，例如 `azure/deepseek-v4-pro`。

设置 API 密钥以及基础 URL 或资源名称之一：

```bash
export AZURE_OPENAI_API_KEY=...
export AZURE_OPENAI_BASE_URL=https://your-resource.ai.azure.com
# Or:
export AZURE_OPENAI_RESOURCE_NAME=your-resource
```

`ai.azure.com`、`cognitiveservices.azure.com` 和 `openai.azure.com` 下的资源根 URL 会被规范化为 OpenAI API 路径。

Pi 将模型 ID 作为部署名称发送。如果部署名称不同，请使用 `AZURE_OPENAI_DEPLOYMENT_NAME_MAP` 进行映射：

```bash
export AZURE_OPENAI_DEPLOYMENT_NAME_MAP=gpt-5.4=my-gpt-deployment,deepseek-v4-pro=my-deepseek
```

`AZURE_OPENAI_API_VERSION` 覆盖 OpenAI 模型的 API 版本（默认 `v1`）。

要使用 Pi 未包含的 Foundry 模型，请将其添加到 [`models.json`](models.md#configure-a-compatible-endpoint) 的 `azure` 下，并设置 `api: "openai-completions"`。自定义模型需要 `baseUrl`；设置后 `AZURE_OPENAI_BASE_URL` 和 `AZURE_OPENAI_RESOURCE_NAME` 优先于它：

```json
{
  "providers": {
    "azure": {
      "baseUrl": "https://your-resource.services.ai.azure.com",
      "models": [
        { "id": "your-deployment", "api": "openai-completions" }
      ]
    }
  }
}
```

### Amazon Bedrock

Bedrock 可以使用 Bearer 令牌或环境中的 AWS 凭据来源：

```bash
# Named profile
export AWS_PROFILE=your-profile

# IAM keys
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
# Required for temporary credentials
export AWS_SESSION_TOKEN=...

# Bedrock bearer token
export AWS_BEARER_TOKEN_BEDROCK=...

# Region, when not supplied by the profile or AWS SDK configuration
export AWS_REGION=us-west-2
# AWS_DEFAULT_REGION is also supported
```

Pi 还通过标准的 `AWS_CONTAINER_CREDENTIALS_*` 和 `AWS_WEB_IDENTITY_TOKEN_FILE` 变量支持 ECS 任务凭据和 IRSA。

### Cloudflare AI Gateway

网关需要令牌、账号 ID 和网关 ID：

```bash
export CLOUDFLARE_API_KEY=...
export CLOUDFLARE_ACCOUNT_ID=...
export CLOUDFLARE_GATEWAY_ID=...
```

账号和网关 ID 可以来自进程环境，也可以来自 `auth.json` 中凭据的 `env` 对象。

`CLOUDFLARE_API_KEY` 用于 Pi 向网关认证。上游访问可以使用 Cloudflare 统一计费、网关中存储的凭据，或 `models.json` 中为提供方配置的 `Authorization` 头。

### Cloudflare Workers AI

Workers AI 需要令牌和账号 ID：

```bash
export CLOUDFLARE_API_KEY=...
export CLOUDFLARE_ACCOUNT_ID=...
```

账号 ID 也可以存储在凭据的 `env` 对象中。

### Google Vertex AI

使用 Google Cloud API 密钥：

```bash
export GOOGLE_CLOUD_API_KEY=...
```

要使用应用默认凭据，请配置项目和位置：

```bash
export GOOGLE_CLOUD_PROJECT=your-project
# GCLOUD_PROJECT is also supported
export GOOGLE_CLOUD_LOCATION=us-central1
```

然后认证：

```bash
gcloud auth application-default login
```

如果改用服务账号密钥文件，请设置 `GOOGLE_APPLICATION_CREDENTIALS` 以及项目和位置。