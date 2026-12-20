# 订阅

多个 AI 模型提供方允许你使用已经付费的套餐来使用 Pi，而不必按其 API 按量付费。用量会占用套餐的限额。

Pi 以下列两种方式之一连接套餐，取决于模型提供方：

- 用你的账号登录：Pi 打开浏览器页面，或显示一个需要在提供方网站输入的代码。
- 使用套餐的 API 密钥：你在提供方网站为该套餐创建密钥并提供给 Pi。

[下表](#supported-subscriptions)显示各套餐使用的方式。

## 使用账号登录

在 Pi 中运行 `/login`，选择 **Sign in with an account**，然后选择订阅。

Pi 会打开浏览器页面，或显示一个需要在提供方网站输入的代码。登录后，Pi 把凭据保存在 [`auth.json`](configuration.md#agent-directory) 中，并在提供方允许时自动续期。然后用 `/model` 选择模型。每个订阅的模型都带有其模型提供方 ID 标签，例如 `[openai-codex]`。

在远程或无头机器上，可以在任何有浏览器的机器上打开登录链接。如果浏览器之后无法访问 Pi，请把浏览器地址栏中的最终 URL（或显示的代码）粘贴到 Pi 中。

要退出登录，请运行 `/logout`。这只会从本机移除凭据，不会在提供方处取消访问权限；取消请使用提供方的账号设置。

## 使用套餐的 API 密钥

在模型提供方网站为该套餐创建 API 密钥。部分提供方为套餐提供独立于按量付费密钥的专用密钥，请使用套餐密钥。

在 Pi 中运行 `/login`，选择 **Sign in with an API key**，选择套餐并粘贴密钥。Pi 将其保存在 [`auth.json`](configuration.md#agent-directory) 中。

<a id="supported-subscriptions"></a>

## 支持的订阅

| 订阅 | 模型提供方 ID | 连接方式 |
|---|---|---|
| [ChatGPT 套餐](#chatgpt-plan) | `openai`、`openai-codex` | 登录 |
| [GitHub Copilot](#github-copilot) | `github-copilot` | 登录 |
| [Google AI Ultra 套餐](#google-ai-ultra-plan) | `google-ai-ultra` | 登录 |
| [Kimi Code](#kimi-code) | `kimi-coding` | 登录或 API 密钥 |
| [Meta Muse](#meta-muse) | `meta` | 登录 |
| [SuperGrok 或 X Premium](#supergrok-or-x-premium) | `xai` | 登录 |
| [OpenCode Go](#opencode-go) | `opencode-go` | API 密钥 |
| [Z.AI GLM Coding Plan](#zai-glm-coding-plan) | `zai`、`zai-coding-cn` | API 密钥 |
| [Qwen Token Plan](#qwen-token-plan) | `qwen-token-plan`、`qwen-token-plan-individual` 及其 `-cn` 变体 | API 密钥 |
| [Xiaomi MiMo Token Plan](#xiaomi-mimo-token-plan) | `xiaomi-token-plan-ams`、`xiaomi-token-plan-sgp`、`xiaomi-token-plan-cn` | API 密钥 |

每个提供方自行决定哪些套餐包含 API 使用、你能获得哪些模型以及额度多少。请查看提供方自己的条款。

<a id="chatgpt-plan"></a>

### ChatGPT 套餐

使用 ChatGPT 套餐有两种方式：

- 使用 ChatGPT 登录（`openai`）：运行 `/login openai` 并选择 **Sign in with ChatGPT**。Pi 使用你 ChatGPT 套餐中的 OpenAI API 模型。适用于 Go、Plus、Pro 和 Business 套餐。这种方式不提供决策模型。
- Codex（`openai-codex`）：运行 `/login openai-codex` 并选择 **Sign in with an account**。Pi 通过 ChatGPT 使用 Codex 模型，也就是 Codex 应用所使用的同一服务，受你套餐的 Codex 限额约束。参见 OpenAI 的[在 ChatGPT 套餐中使用 Codex](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)。

ChatGPT Business 工作区有自己的用量限额；达到限额时，请让工作区管理员提高限额。

<a id="github-copilot"></a>

### GitHub Copilot

运行 `/login github-copilot`。Pi 会询问 GitHub Enterprise 域名（使用 github.com 时留空），然后显示一个需要在 GitHub 输入 的代码。模型列表取决于你的 Copilot 套餐包含的内容。

<a id="google-ai-ultra-plan"></a>

### Google AI Ultra 套餐

在你的 Google AI Ultra 套餐上使用 Gemini 模型。

1. 运行 `/login google-ai-ultra`，或运行 `/login`，选择 **Sign in with an account**、**Google AI Ultra plan**。
2. 在浏览器中，继续使用拥有 AI Ultra 套餐的 Google 账号并允许访问。
3. Pi 显示 "Google AI Ultra plan connected"。用 `/model` 选择模型。

模型：Gemini Helium、Gemini Hydrogen、Gemini Neon、Gemini Carbon 和 Gemini 3.5 Flash-Lite。

注意事项：

- 套餐为 Pi 中的 Gemini 模型包含每月额度，五个模型共享该额度。用完后 Pi 会停止并显示 Google 的消息，如果 Google 提供了重置时间也会一并显示。在此之前请改用 Gemini API 密钥。
- Google 会在 7 天后结束登录，届时 Pi 会要求你重新运行 `/login`。
- 套餐上的请求遵循 Google 的[未付费服务条款](https://ai.google.dev/gemini-api/terms#unpaid-services)：Google 可能记录并审查提示词和响应。
- 如果改用 Gemini API 密钥，请在 `/login` 的 API keys 下选择 **Google**，或设置 `GEMINI_API_KEY`。这些请求的费用计入该密钥。

参见 Google 的指南：https://ai.dev/connect

<a id="kimi-code"></a>

### Kimi Code

运行 `/login kimi-coding` 并选择 **Sign in with Kimi Code**。Pi 显示一个需要在 kimi.com 输入的代码。也可以使用 Kimi Code 会员的 API 密钥：运行 `/login kimi-coding`、选择 **Sign in with an API key**，或设置 `KIMI_API_KEY`。

<a id="meta-muse"></a>

### Meta Muse

运行 `/login meta` 并选择 **Sign in with Meta**。Pi 显示一个需要在 meta.com 输入的代码。Meta 登录无法自动续期：到期后 Pi 会要求你重新登录。

<a id="supergrok-or-x-premium"></a>

### SuperGrok 或 X Premium

运行 `/login xai` 并选择 **Sign in with SuperGrok or X Premium**。Pi 显示一个需要在 x.ai 输入的代码。

<a id="opencode-go"></a>

### OpenCode Go

在 [opencode.ai](https://opencode.ai) 上创建密钥，然后使用 `/login opencode-go` 或设置 `OPENCODE_API_KEY`。同一变量也用于 OpenCode Zen（`opencode`），后者按量付费，不是套餐。

<a id="zai-glm-coding-plan"></a>

### Z.AI GLM Coding Plan

为 GLM Coding Plan 创建密钥（不是按量付费密钥）。全球服务使用 `zai` 和 `ZAI_API_KEY`，中国服务使用 `zai-coding-cn` 和 `ZAI_CODING_CN_API_KEY`。

<a id="qwen-token-plan"></a>

### Qwen Token Plan

Token Plan 分为个人版和团队版。在中国大陆以外通过 [QwenCloud](https://docs.qwencloud.com/token-plan/overview) 销售；在中国大陆通过阿里云百炼销售。订阅后，在 Token Plan 页面生成套餐专用的 API 密钥（QwenCloud 密钥以 `sk-sp-` 开头）。按量付费密钥不可用。根据你的版本和购买地选择模型提供方：

| 套餐 | 模型提供方 ID | 环境变量 |
|---|---|---|
| 团队 | `qwen-token-plan` | `QWEN_TOKEN_PLAN_TEAM_API_KEY` |
| 团队（中国） | `qwen-token-plan-cn` | `QWEN_TOKEN_PLAN_TEAM_CN_API_KEY` |
| 个人 | `qwen-token-plan-individual` | `QWEN_TOKEN_PLAN_INDIVIDUAL_API_KEY` |
| 个人（中国） | `qwen-token-plan-individual-cn` | `QWEN_TOKEN_PLAN_INDIVIDUAL_CN_API_KEY` |

<a id="xiaomi-mimo-token-plan"></a>

### Xiaomi MiMo Token Plan

订阅后，从 [Token Plan 页面](https://platform.xiaomimimo.com/#/console/plan-manage)复制套餐的 API 密钥（以 `tp-` 开头，团队套餐以 `ttp-` 开头）。按量付费密钥（`sk-`）不可用。同一页面显示套餐的 Base URL；选择区域与它匹配的模型提供方：

| 区域 | 模型提供方 ID | 环境变量 |
|---|---|---|
| 欧洲（`token-plan-ams`） | `xiaomi-token-plan-ams` | `XIAOMI_TOKEN_PLAN_AMS_API_KEY` |
| 新加坡（`token-plan-sgp`） | `xiaomi-token-plan-sgp` | `XIAOMI_TOKEN_PLAN_SGP_API_KEY` |
| 中国（`token-plan-cn`） | `xiaomi-token-plan-cn` | `XIAOMI_TOKEN_PLAN_CN_API_KEY` |