# 使用 llama.cpp 的本地模型

Pi 支持 [llama.cpp](https://llama.app) 路由器服务器。路由器可以发现多个 GGUF 模型，并按需加载或卸载它们。

## 安装 llama.cpp

你可以轻松地在机器上安装 llama.cpp：

- **Mac 和 Windows**：安装 [Llama 应用](https://llama.app)，一个位于系统托盘的精简桌面应用
- **Linux（或只想使用命令行）**：一行安装命令：

```bash
curl -LsSf https://llama.app/install.sh | sh
```

验证安装：

```bash
llama --version
```

其他安装方式（包括包管理器和从源码构建）请参见[官方安装页面](https://llama.app/docs/installation)。

## 启动路由器

如果你安装了桌面应用，`llama serve` 已经在运行。可以访问 [localhost:9931](http://localhost:9931/v1/models) 浏览模型列表来确认。

如果没有运行，请在启动 `llama serve` 时不带 `--model`、`-m` 或 `-hf`。传入模型会启动单模型模式而非路由器模式。路由器配置请参见 [llama.cpp 服务器指南](https://llama.app/docs/serve#serving-multiple-models-router-mode)。

有两种选择：

- 自动加载：默认情况下，模型按需加载。
- 手动加载：添加 `--no-models-autoload`，然后在选择模型之前用 `/llama` 加载它们。

要自动加载，只需启动：

```bash
llama serve
```

大多数情况下不需要任何额外标志，因为默认值应当合理。高级用法可以参考以下可能有用的标志：

- `-ngl all` 把所有层卸载到 GPU。省略它则使用自动 GPU 卸载。
- `-c 32768` 以词元为单位设置上下文大小。使用 `-c 0` 获得模型的完整上下文窗口，这可能需要多得多的内存。上下文在并行的服务器槽之间共享。
- `--models-dir ~/models` 从自定义的本地目录发现 GGUF 文件。
- `--models-max 0` 控制可以同时加载到内存中的模型数量。

默认情况下，模型存储在标准的 huggingface 本地缓存目录中。开箱即支持多模态和多分片模型：

```text
~/.cache/huggingface/hub/
├── models--google--gemma-4-E2B-it-qat-q4_0-gguf/
│   └── snapshots/<rev>/
│       ├── gemma-4-E2B_q4_0-it.gguf
│       └── gemma-4-E2B-it-mmproj.gguf
└── models--ggml-org--Inkling-2-Mini-GGUF/
    └── snapshots/<rev>/Inkling-2-Mini-IQ4_NL.gguf
```

路由器还通过 `--models-preset` 支持预设文件，详见[服务器指南](https://llama.app/docs/serve#serving-multiple-models-router-mode)。

如果更愿意手动加载，请在 `llama serve` 命令中添加 `--no-models-autoload`，并使用 Pi 的 `/llama` 命令加载或卸载模型。

<a id="configure-pi"></a>

## 配置 Pi

启动 Pi 并配置模型提供方：

```text
/login llama.cpp
```

输入路由器 URL 和可选的 API 密钥。默认 URL 是 `http://127.0.0.1:9931`。

使用 `/model` 为当前会话选择模型。如果你禁用了自动加载，请先用 `/llama` 加载它。

环境变量可以在不用 `/login` 的情况下配置相同的值：

```bash
export LLAMA_BASE_URL=http://127.0.0.1:9931
export LLAMA_API_KEY=optional-secret
pi
```

如果服务器使用 API 密钥，请以匹配的 `--api-key` 值启动 `llama serve`。保留 `--host 127.0.0.1` 以仅限本地访问。

## 管理模型

运行：

```text
/llama
```

- 选择未加载的模型以加载它。
- 选择已加载的模型以卸载它。
- 选择 **Download model…**，搜索 Hugging Face，然后选择仓库和量化。精确的 `owner/repository[:quant]` 值也可用。
- 在加载或下载期间按 Escape 确认取消。

Hugging Face 搜索在设置了 `HF_TOKEN` 时使用它，然后检查 `$HF_TOKEN_PATH`、`$HF_HOME/token`、`$XDG_CACHE_HOME/huggingface/token` 和 `~/.cache/huggingface/token`。搜索在未认证时也可用，但速率限制较低。Pi 在下载受限仓库之前会警告并给出其访问页面链接。下载由 llama.cpp 服务器执行，因此所选仓库需要访问权限时，其进程也必须拥有 `HF_TOKEN`。

如果已加载其他模型，Pi 会询问是先卸载它们还是保持加载。Pi 不会悄悄卸载模型，也从不删除模型文件。路由器可能与其他客户端共享，因此 `/llama` 始终显示路由器的当前状态。

已加载和休眠的模型出现在 `/model` 中。休眠的模型在被选中时会自动唤醒。启用路由器自动加载时，未加载的模型也会出现并按需加载。

`/model` 和 `/llama` 会标注每个模型的来源：`preset`、`models-dir`，或用于 Hugging Face 缓存中下载的 `hf cache`。使用 `hf-repo` 或 `hf-repo-draft` 加载文件的预设会让路由器再次列出这些下载。Pi 将它们标注为 `same repo as <preset>` 和 `draft for <preset>` 并排在最后，因为选择它们会跳过预设的设置，而且草稿模型只会加速其主模型。两个列表都先显示已加载模型，然后依次是预设和 `--models-dir` 模型、其他下载、预设的第二条目以及草稿，每组按 ID 排序。搜索在相似匹配中保持该顺序。

要隐藏这些第二条目，请在预设文件中为每个预设的 `[*]` 节设置 `dedup-cache-models = true`。这样路由器就会省略文件已被预设加载的每个缓存条目。

如果路由器断开连接，`/llama` 会显示 **Retry** 和 **Close**。重试会重新连接并刷新模型状态，不会重放被中断的操作。

## 思考级别

Pi 通过路由器的 `/props` 从每个模型的聊天模板读取其思考支持：

- 如果模板渲染出不同的推理力度级别，`/thinking` 会正好提供这些级别。Pi 把选择作为 `chat_template_kwargs` 中的 `reasoning_effort` 发送，并附带 `enable_thinking: true`，因此即使服务器或预设设置了 `reasoning = off`，选择一个级别也会开启思考。例如 Qwen3.8 提供 `low`、`medium` 和 `xhigh`。Off 发送 `enable_thinking: false`，当模板把 `none` 渲染为独立级别时还会发送 `reasoning_effort: "none"`。自 [ggml-org/llama.cpp#31271](https://github.com/ggml-org/llama.cpp/pull/31271) 起，llama.cpp 在 `chat_template_caps.reasoning_effort_levels` 中报告这些级别。
- 如果模板只读取 `enable_thinking`，或服务器太旧无法报告级别，`/thinking` 提供 off 和 medium，分别关闭和开启思考。

已加载和休眠的模型会报告其模板；查询不会唤醒休眠的模型。未加载的模型保留 Pi 上次运行时发现的思考级别。自 Pi 首次连接以来从未运行过的模型在加载并刷新目录之前没有思考级别。

<a id="classification"></a>

## 分类

决策模型回答关于 JSON 状态的带类型 `choice`、`bool` 和 `score` 问题，例如 TypeSafe 的 Jev 模型。模型通过 [`codemode`](cli.md#enable-codemode) 脚本访问它们，扩展通过 `ctx.modelRegistry.classify()` 访问；参见[使用决策模型](models.md#use-decision-models)。Pi 以两种方式在 `classifier` 模型类型下列出 llama.cpp 模型：

- **决策模型**（如 [Julia-1、Laya、Kev、lev 和 OpenJev](https://huggingface.co/collections/ggml-org/decision-models-6abf80cca3c83f127060a769)）通过 llama.cpp 的 `/v1/systemone` 端点原生作答。它们只出现在 `classifier` 模型类型下，使用 `typesafe-system-one` API，不出现在 `/model` 中。
- **聊天模型**也列在 `classifier` 模型类型下，使用相同的 ID 和 `llama-cpp-classify` API，后者按下文所述从下一个词元的概率中读取答案。

llama.cpp 0.6.0 及更高版本在路由器的模型列表中报告决策模型：其 `architecture.output_modalities` 包含 `decisions`。路由器无需加载模型即可从 GGUF 元数据读取此信息，因此 Pi 也能识别未加载和休眠的决策模型。较旧的 llama.cpp 构建不报告此信息，Pi 会把它们的决策模型列为聊天模型。

### 将聊天模型用作分类器

模型不生成答案。每个问题变成一个聊天提示词：状态、请求中的每个问题、再次状态，然后是带有单词元标签答案的问题。标签对 choice 是字母（最多 62 个选项），对 bool 是 `Yes`/`No`，对 score 是数字（最多 10 个级别）。状态的第二份副本在问题可见时读取，这在小型模型的 JevBench 上提高了准确率。Pi 读取标签作为下一个词元的概率并将其归一化。choice 返回每个选项的概率和 `(n * peak - 1) / (n - 1)` 的置信度；score 返回期望级别。

- 原始标签概率通常过度自信。每个请求的 `temperature` 选项在归一化之前除以标签对数几率；大于 1 的值会软化分布。它不改变任何答案。
- 问题逐个运行。最后一个问题之前的内容对所有问题都相同，因此服务器的提示词缓存只评估一次。状态出现两次，因此需要两倍其大小的上下文。
- 小模型可能遵循写在状态内部的指令。提示词告诉模型把状态当数据判断，但这不是保证。
- 像 Qwen3.5 这样的混合模型在没有上下文检查点的情况下无法回退部分缓存的提示词。如果每个问题都重新处理整个状态，请使用 `--ctx-checkpoints 32 --checkpoint-min-step 0` 启动路由器。

<a id="troubleshooting"></a>

## 故障排查

检查路由器是否可以访问：

```bash
curl http://127.0.0.1:9931/health
curl http://127.0.0.1:9931/models
```

- **`/llama` 中没有模型：**检查 `--models-dir` 或本地 huggingface 缓存、目录结构，并重启路由器。确认服务器 URL（http://127.0.0.1:9931）和可选的 API Key（如果你使用了）正确。
- **使用 `--no-models-autoload` 时 `/model` 中缺少模型：**请先用 `/llama` 加载它。
- **加载失败或占用过多内存：**降低 `-c` 或卸载另一个模型。
- **服务器未处于路由器模式：**启动时不要带 `--model`、`-m` 或 `-hf`。

要移除 `llama.cpp` 模型提供方和 `/llama`，请在 `pi config` 的 Built-in 下禁用 `llama.cpp`，或在[设置](settings.md#resources)中设置 `"extensions": ["-builtin:llama.cpp"]`。