# Pi 包

Pi 包把扩展、技能、提示词模板和主题作为一个单元安装和分发。当定制内容应通过 npm 或 git 分享，或多项资源属于一体时，就使用包。

包是普通的目录或 npm 包。它可以暴露约定俗成的资源目录，在 `package.json` 的 `pi` 键下声明显式路径，并携带自己的运行时依赖。

## 安装和管理包

从 npm、git 或本地路径安装：

```bash
pi install npm:@example/pi-tools@1.0.0
pi install git:github.com/example/pi-tools@v1
pi install ./local-package
```

`pi list` 显示已配置的包。使用 `pi remove <source>` 移除一个包，使用 `pi update --extensions` 同步包安装。所有包命令和选项请参见[命令行](cli.md#package-commands)。

如果已配置的包在启动时安装失败（例如 npm 无法访问注册表），Pi 会发出警告、跳过该包的资源并继续运行。Pi 会在下次启动或 `/reload` 时再次尝试安装。`pi install` 和 `pi update --extensions` 仍会报告失败并以非零状态退出。

个人安装写入 `~/.pi/agent/settings.json`。添加 `--local` 或 `-l` 可把包声明写入 `.pi/settings.json`。Pi 仅在授予项目信任后才从该文件读取声明。

项目包仅在解析项目信任后才安装和加载。包可以执行扩展代码，也可以包含指示模型运行程序的技能。安装第三方包前请检查其源码。授予项目信任之前请检查项目包声明。

使用 `--extension` 或 `-e` 可以为单次调用试用一个包，而不将其加入设置：

```bash
pi -e npm:@example/pi-tools
```

Pi 将 `-e` 包缓存在 `~/.pi/agent/tmp/extensions/` 下，并在每次启动和 `/reload` 时检查。当注册表中有符合规范的新版本时，npm 包会重新安装。固定到具体版本号（如 `@1.2.3`）的版本不会检查。git 包会被获取并重置到远程分支或 ref。已经是当前检出的提交哈希的 ref 不会被获取。如果检查失败或处于离线模式，Pi 加载缓存的副本。

## 选择来源

| 来源 | 示例 | 行为 |
|---|---|---|
| npm | `npm:@example/pi-tools@1.0.0` | 安装在 Pi 的 npm 目录下 |
| git | `git:github.com/example/pi-tools@v1` | 克隆并同步到所选 ref |
| URL | `https://github.com/example/pi-tools` | 视为 git 来源 |
| 本地 | `./pi-tools` | 从解析后的路径加载，不复制 |

带版本的 npm 规范会被固定。git 标签和提交也会被固定；包更新会同步检出，但不会移动已配置的 ref。

相对本地路径从包含它的设置文件解析。文件路径加载一个扩展。目录遵循正常的包发现规则。

## 创建包

最简单的包使用约定目录：

```text
my-pi-package/
├── package.json
├── extensions/
├── skills/
├── prompts/
└── themes/
```

没有 `pi` 清单（`package.json` 中的 `pi` 对象）时，Pi 从这些目录中发现 TypeScript 和 JavaScript 扩展、技能目录、Markdown 提示词和 JSON 主题。

当资源位于其他位置或需要过滤时，使用显式清单：

```json
{
  "name": "my-pi-package",
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./src/extension.ts"],
    "skills": ["./resources/skills"],
    "prompts": ["./resources/prompts/*.md"],
    "themes": ["./resources/themes/*.json"]
  }
}
```

路径相对于包根目录。数组接受 glob 模式和排除项。如果通过 glob 遍历无法发现以点开头或为符号链接的资源根，请直接列出它们。

`pi-package` 关键字使 npm 包有资格被 [Pi 包画廊](https://pi.dev/packages)发现。可选的 `pi.image` 和 `pi.video` 字段添加画廊预览。

## 显示更新日志

包更新后，Pi 可以显示变化内容。下一次全新启动时，Pi 读取包的更新日志，并在 "Extension Updates" 下显示比上次所见版本更新的条目，方式与显示自身更新日志相同。Pi 第一次看到某个包时只记录版本，不显示任何内容。

这适用于至少加载一个扩展的包。只提供技能、提示词模板或主题的包不显示更新日志。

默认情况下，Pi 从包根目录读取 `CHANGELOG.md`。可将 `pi.changelogPath` 指向包内另一个文件，或设为 `""` 禁用更新日志：

```json
{
  "name": "my-pi-package",
  "version": "1.2.0",
  "pi": {
    "changelogPath": "./docs/CHANGELOG.md"
  }
}
```

版本标题使用与 Pi 更新日志相同的格式，例如 `## [1.2.0]` 或 `## 1.2.0 - 2026-01-01`。条目会与 `package.json` 中的 `version` 字段匹配，因此 git 包只有在 `version` 字段增加时才显示更新日志。`collapseChangelog` 设置会把该部分压缩为每个包一行，例如 `Updated my-pi-package to v1.2.0.`。与 Pi 自身的更新日志不同，`/changelog` 不显示包更新日志，因此详情请阅读包的更新日志文件或仓库。

<a id="declare-dependencies"></a>

## 声明依赖

把扩展导入的运行时包放入 `dependencies`。Pi 在安装 npm 或 git 来源时会安装包的依赖。

Pi 向扩展和技能提供以下包：

- `@earendil-works/pi-ai`
- `@earendil-works/pi-agent-core`
- `@earendil-works/pi-coding-agent`
- `@earendil-works/pi-tui`
- `typebox`

请在 `peerDependencies` 中以 `"*"` 范围声明上述宿主机提供的包，并且不要打包它们。Pi 会为受管理的 npm 包以及用 npm、pnpm 或 Bun 安装的 git 包抑制自动的 peer 安装。本地包不会被安装或修改，因此其依赖树仍由包作者负责。

不要在 `dependencies` 中列出宿主机提供的包。物理副本可能在编译后的 ESM 中绕过 Pi 的扩展模块映射，导致重复的类、注册表和初始化工作。Pi 检测到这种清单配置时会报告扩展警告。作为依赖使用的其他 Pi 包必须包含在发布的 tarball 中，并通过其 `node_modules` 资源路径引用。

已安装的包使用独立的模块根加载。不要让两个包依赖共享同一个依赖实例，也不要让一个包解析另一个包的未声明依赖。

## 选择包资源

设置中的对象形式可以缩小从包中加载的资源范围：

```json
{
  "packages": [
    {
      "source": "npm:@example/pi-tools",
      "extensions": ["extensions/*.ts", "!extensions/legacy.ts"],
      "skills": [],
      "prompts": ["prompts/review.md"]
    }
  ]
}
```

对于每种资源类型：

- 省略该属性以加载包允许的全部内容。
- 使用 `[]` 不加载该类型的任何内容。
- 使用 `!pattern` 排除 glob 匹配。
- 使用 `+path` 包含一个精确的允许路径。
- 使用 `-path` 排除一个精确路径。

过滤器只是缩小包清单的范围，不会暴露包本身未声明的资源。

运行 `pi config` 以启用或禁用已发现的资源和 Pi 的内置扩展。它从个人配置开始；按 Tab 切换范围，或运行 `pi config --local` 从项目覆盖开始。

## 理解作用域和身份

同一个包可以同时出现在个人设置和项目设置中。项目条目通常替换个人条目。设置 `autoload: false` 时，项目条目反而作为个人包的过滤增量。

Pi 以包名称标识 npm 包，以不含 ref 的仓库 URL 标识 git 包，以解析后的绝对路径标识本地包。这可以防止同一个包通过等价声明被加载两次。

在打包之前，请使用[扩展](extensions.md)、[技能](skills.md)、[提示词模板](prompt-templates.md)和[主题](themes.md)设计好每种资源。