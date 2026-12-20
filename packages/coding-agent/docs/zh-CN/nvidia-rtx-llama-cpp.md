# 使用 NVIDIA RTX 和 llama.cpp 运行 Pi

[NVIDIA 本地 AI 推理配方](https://nvidia.github.io/local-ai-inference-recipes/index.html)提供了针对特定 NVIDIA 硬件和模型调优的 llama.cpp 设置。每个配方给出一个单模型 `llama-server` 命令。Pi 使用 llama.cpp 路由器（router），它可以服务和接管多个模型，因此本指南把配方命令转换为路由预设，并用 `llama serve` 启动。`llama serve` 接受与 `llama-server` 相同的选项。

下面的示例使用 Windows PowerShell。Pi 的完整路由器和模型管理参考请参见[使用 llama.cpp 的本地模型](llama-cpp.md)。

## 开始之前

1. 打开[配方目录](https://nvidia.github.io/local-ai-inference-recipes/index.html)，选择你的硬件、操作系统和模型，然后选择 **llama.cpp**。检查前置条件和内存要求。保留配方的启动命令以进行下面的转换。
2. 按配方的设置说明安装 llama.cpp。配方中的设置依赖其构建版本，例如 CUDA 支持或推测解码选项。
3. 运行 `llama serve --help`，确认其中列出 `--models-preset`。如果该构建没有 `llama` 程序或缺少此选项，就无法将配方作为路由预设加载。请使用仍满足配方要求的较新构建。
4. 按[快速开始](quickstart.md)安装 Pi。在原生 Windows 上另请参见[在 Windows 上运行 Pi](windows.md)。

## 将配方转换为预设

预设列出一个或多个模型的设置。每个节名都会成为 Pi 中显示的模型 ID。把预设保存在 llama.cpp 文件夹中，或在启动路由器时传入其完整路径。

将配方命令中的每个选项转换为一行预设：

- 去掉前导短横线：`--ctx-size 65536` 变为 `ctx-size = 65536`。
- 无值选项写为 `true`：`--jinja` 变为 `jinja = true`。
- 去掉值两侧的引号和 PowerShell 续行反引号。
- 省略 `--host` 和 `--port`，它们属于路由器命令行。
- 添加 `load-on-startup = true`，以便路由器启动时加载该模型。
- 把短的模型文件选项替换为对应的长预设键：

| 配方选项 | 预设键 |
|---|---|
| `-hf` | `hf-repo` |
| `-hff` | `hf-file` |
| `-hfrd` | `hf-repo-draft` |
| `--spec-draft-model` | `spec-draft-model` |

例如，下面这条配方命令：

```powershell
llama-server.exe -hf "unsloth/Qwen3.8-27B-GGUF" `
  -hff "Qwen3.8-27B-UD-Q4_K_M.gguf" `
  -hfrd "z-lab/Qwen3.8-27B-DFlash2-GGUF" `
  --spec-draft-model "Qwen3.8-27B-DFlash2-Q4_K_M.gguf" `
  --no-mmproj `
  --host 127.0.0.1 `
  --port 9931 `
  --batch-size 4096 `
  --ubatch-size 1024 `
  --ctx-size 65536 `
  --parallel 1 `
  -ngl 999 `
  --jinja `
  --chat-template-kwargs '{"preserve_thinking":true}' `
  --spec-type draft-dflash `
  --spec-draft-n-max 7 `
  --spec-draft-backend-sampling
```

会变成 `qwen3.8-27b.ini`：

```ini
version = 1

[qwen3.8-27b]
load-on-startup = true
hf-repo = unsloth/Qwen3.8-27B-GGUF
hf-file = Qwen3.8-27B-UD-Q4_K_M.gguf
hf-repo-draft = z-lab/Qwen3.8-27B-DFlash2-GGUF
spec-draft-model = Qwen3.8-27B-DFlash2-Q4_K_M.gguf
no-mmproj = true
batch-size = 4096
ubatch-size = 1024
ctx-size = 65536
parallel = 1
ngl = 999
jinja = true
chat-template-kwargs = {"preserve_thinking":true}
spec-type = draft-dflash
spec-draft-n-max = 7
spec-draft-backend-sampling = true
```

## 启动路由器

在 llama.cpp 文件夹中打开 PowerShell 并运行：

```powershell
.\llama.exe serve --models-preset qwen3.8-27b.ini --host 127.0.0.1
```

如果配方需要 Hugging Face 令牌，请在启动路由器之前于同一 PowerShell 窗口中设置 `$env:HF_TOKEN`。首次启动时，路由器会下载模型文件。

使用[路由器健康检查](llama-cpp.md#troubleshooting)确认服务器已就绪。在 Windows PowerShell 中请使用 `curl.exe` 而非 `curl`，因为 PowerShell 会把 `curl` 映射到另一个命令。当 `/models` 列出 `qwen3.8-27b` 且状态为 `loaded` 时，模型就已就绪。

## 在 Pi 中使用该模型

参照[配置 Pi](llama-cpp.md#configure-pi)并连接到 `http://127.0.0.1:9931`。预设节名就是模型 ID，因此本示例在 `/model` 中选择 `qwen3.8-27b`。

NVIDIA 配方的内存设置假设只有所选模型使用 GPU。如果 `/llama` 显示还加载了其他模型，请在使用配方模型前卸载它们。