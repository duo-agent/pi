# 提示词模板

提示词模板把 Markdown 文件变成可复用的 `/` 命令。当你希望复用同一段提示词，又不想添加可执行行为或更大一组辅助指令时，就使用它。

模板可以接收参数，并出现在命令补全中。Pi 可以从个人配置、项目配置、显式路径或 Pi 包中加载模板。项目配置仅在授予项目信任后才加载。

## 创建模板

创建 `~/.pi/agent/prompts/review.md`：

```markdown
---
description: Review staged git changes
argument-hint: "[focus]"
---
Review the staged changes. Focus on ${1:-correctness, security, and error handling}.
```

文件名就是命令名，因此该模板以 `/review` 使用。`description` 会显示在命令补全中；省略时，Pi 使用第一个非空行。

`argument-hint` 是可选的。必填参数使用尖括号（`<...>`），可选参数使用方括号（`[...]`）。

在活动会话中添加或修改模板后，请运行 `/reload`。

<a id="invoke-a-template"></a>

## 使用模板

在编辑器中输入模板命令：

```text
/review
/review concurrency
```

Pi 会在生成的文本进入智能体之前展开模板。除非有同名扩展命令处理它，否则扩展会先通过 `input` 事件收到原始输入。

模板支持以下替换：

| 语法 | 结果 |
|---|---|
| `$1`、`$2`、… | 单个位置参数 |
| `$@` 或 `$ARGUMENTS` | 以空格连接的全部参数 |
| `${1:-default}` | 第一个参数，缺省时为默认值 |
| `${@:-default}` | 全部参数，缺省时为默认值 |
| `${@:N}` | 从位置 `N` 开始的参数 |
| `${@:N:L}` | 从位置 `N` 开始的 `L` 个参数 |

参数遵循类似 shell 的引用规则，因此 `/review "API compatibility"` 提供一个含空格的参数。引号只在参数开头才开始引用，所以 `doesn't` 这类单词中的撇号仍按普通文本处理，没有闭合配对的引号也会保留为文本。在带引号的参数内，反斜杠后面紧跟同一个引号字符时，该引号按普通文本保留，因此 `/review "the \"fast\" path"` 提供的参数是 `the "fast" path`；其他反斜杠按输入原样保留。

<a id="choose-where-it-loads"></a>

## 把它添加到 Pi

把模板放在用户或项目的提示词目录中。常规提示词目录只加载直接位于其中的 `.md` 子文件。

设置和包可以选择嵌套的 Markdown 文件；包清单可以用显式路径和 glob 缩小发现范围。相关选项请参见[设置](settings.md#resources)和 [Pi 包](packages.md)。

授予信任后，项目模板会在编辑器中成为命令。信任不熟悉的项目之前，请先检查其内容。参见[安全](security.md#understand-project-trust)。