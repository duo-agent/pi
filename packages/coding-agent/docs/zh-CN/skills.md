# 技能

技能为 Pi 提供针对某类工作的专用指令和辅助文件。Pi 会公布每个可用技能的名称和描述，只在任务需要时才加载其完整指令。

当工作流需要的上下文比提示词模板更多，但又不需要新的可执行集成点时，就使用技能。技能可以在指令旁打包脚本、参考资料和资源文件。

Pi 实现了 [Agent Skills 规范](https://agentskills.io/specification)。大多数无效字段只会产生警告，不会阻止启动。

## 创建技能

技能是一个包含 `SKILL.md` 的目录：

```text
pdf-tools/
├── SKILL.md
├── scripts/
│   └── extract.sh
├── references/
│   └── formats.md
└── assets/
    └── template.json
```

`SKILL.md` 以 frontmatter 开头，后面直接跟指令：

```markdown
---
name: pdf-tools
description: Extract text and tables from PDF files. Use when reading, converting, or inspecting PDFs.
---

# PDF tools

Read `references/formats.md` before converting a document. Run scripts relative to this skill directory.
```

描述决定模型何时考虑加载该技能。请同时写明技能做什么以及何时适用。避免使用“Helps with PDFs”这类描述，它提供的信息不足以进行路由选择。

引用打包文件时请使用相对技能目录的路径。Pi 会告诉模型技能所在的位置，以便解析这些路径。

## 了解技能的加载方式

启动时，Pi 扫描配置的技能位置，并把每个技能的名称、描述和路径添加到系统提示词中，但不会添加完整指令。

当任务匹配时，模型读取 `SKILL.md` 并遵循其中的指令。这样详细的指导在需要之前不会占用上下文。模型可能未能加载相关技能，因此需要强制使用时请用 `/skill:name`。

`/skill:name` 后面的参数会作为用户请求追加到已加载的指令后：

```text
/skill:pdf-tools extract report.pdf
```

如果技能只应通过其显式命令使用，请在 frontmatter 中设置 `disable-model-invocation: true`。`enableSkillCommands` [设置](settings.md)控制技能命令是否出现在交互式命令发现中；手动输入的 `/skill:name` 命令仍然有效。

<a id="choose-where-it-loads"></a>

## 把它添加到 Pi

把技能放在用户或项目的技能目录中。包含 `SKILL.md` 的目录会被递归发现。

Pi 还支持 Agent Skills 位置 `~/.agents/skills/` 和 `.agents/skills/`。项目的 `.agents/skills/` 目录从工作目录向上逐级查找，遇到仓库根目录即停止。

Pi 接受部分独立的 Markdown 技能，但包含 `SKILL.md` 的目录是可移植的形式，应优先使用。其他位置请参见[设置](settings.md#resources)和 [Pi 包](packages.md)。

项目技能可以让模型运行脚本或修改文件。授予项目信任之前，请检查不熟悉的技能及其辅助文件。

## 编写可移植的 frontmatter

Agent Skills 规范定义了以下字段：

| 字段 | 用途 |
|---|---|
| `name` | 命令名和显示名称 |
| `description` | 展示给模型的路由描述 |
| `license` | 许可证名称或随附的许可证文件 |
| `compatibility` | 环境要求 |
| `metadata` | 额外的键值元数据 |
| `allowed-tools` | 实验性的预批准工具列表（Pi 会解析但忽略） |
| `disable-model-invocation` | 使技能不被模型自动选择 |

名称使用小写字母、数字和连字符，不能以连字符开头或结尾，也不能有连续连字符。名称最多 64 个字符；描述最多 1024 个字符。

声明的名称与父目录不同时，Pi 既不要求也不警告。其他 Agent Skills 实现可能强制该要求，因此名称保持一致仍是可移植的选择。

格式错误的 `SKILL.md` 和未声明描述的技能不会被加载。名称冲突时保留第一个发现的技能并产生警告。

## 验证和分享技能

在能发现该技能的位置运行 Pi，然后检查启动诊断信息和 `/skill:name` 命令。在活动会话中编辑技能后，请运行 `/reload`。

使用 [Pi 包](packages.md)通过 npm 或 git 分发一个或多个技能。把环境初始化保留在技能内部，并在包中声明所需的运行时依赖。

示例请参见 [Anthropic 技能合集](https://github.com/anthropics/skills)和 [Pi 技能合集](https://github.com/badlogic/pi-skills)。