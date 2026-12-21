# 开发规则

> 本文是 [AGENTS.md](AGENTS.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

## 交流风格

- 回答简短精炼。
- 提交、issue、PR 评论或代码中不使用 emoji。
- 不写寒暄或热情套话（例如用 "Thanks @user"，而不是 "Thanks so much @user!"）。
- 只写技术性文字，直接表达。
- 使用简洁、清晰、简单的语言。使用不可避免的术语前先定义它。
- 解释非平凡的设计和问题时按：问题、具体示例或简短追踪、然后解决方案。说明为什么需要该方案，并区分它与可选的复杂度。
- 优先使用具体行为和小的示例说明，而不是抽象总结、密集术语或未解释的变更列表。
- 用户提问时，先回答问题，再修改或运行实现命令。
- 回应用户反馈或分析时，先明确表示同意或不同意，再说明改了什么。

## 代码质量

- 大范围改动前、编辑尚未完整检查的文件前，以及被要求调查或审计时，完整阅读文件。不要依赖搜索片段进行大范围改动。
- 推荐修复设计前，检查同类实现（其他适配器、提供方、命令）如何处理同一问题，并遵循该模式。若偏离，说明原因。
- 除非绝对必要，不使用 `any`。
- 绝不使用 `in`（`"report" in entry`）区分类型联合的成员：应使用带标签联合（`kind` 字段）并按标签分支。`in` 只用于信任边界上的未知类型值（协议输入、文件、Node 错误）、特性检测，以及需要版本升级才能改变的已存储或冻结线格式（请在注释中说明）。
- 不对 TypeScript 已保证类型的值做运行时检查（不对有类型的参数、有类型回调结果或有类型声明使用 `typeof`/`instanceof`/`Array.isArray`/形状守卫）。只在确定的信任边界校验（协议输入、经 schema 检查的参数和实参）。
- 绝不通过序列化比较值（`JSON.stringify`、规范化 JSON、拼接文本键）：每次比较都会分配内存，即使没有任何变化。共享值按身份比较，否则逐字段比较（名称集合：大小相同且每个名称都在对方集合中）。文本键不可避免时（`Map` 键），只构建一次并保留。
- 只有一个调用点的单行辅助函数内联。
- 检查 node_modules 以确认外部 API 类型；不要猜测。
- **禁止内联导入**（`await import()`、`import("pkg").Type`、动态类型导入）。只使用顶层 import。
- 在 `packages/coding-agent` 中，通过 `src/config.ts` 的辅助函数解析包资源。不要直接使用 `__dirname`；辅助函数会处理源码检出、npm 安装和独立二进制文件。
- 绝不通过删除或降级代码来修复过时依赖的类型错误；应升级依赖。
- 在根配置检查的代码（`packages/*/src`、`packages/*/test`、`packages/coding-agent/examples`）中只使用可擦除的 TypeScript 语法（Node strip-only 模式）：不使用参数属性、`enum`、`namespace`/`module`、`import =`、`export =` 或其他需要 JS 生成的构造。使用显式字段加构造函数赋值。
- 删除看似有意保留的功能或代码前，必须先询问。
- 除非用户要求，不保留向后兼容性。
- 绝不硬编码按键检查（例如 `matchesKey(keyData, "ctrl+x")`）。在 `TUI_KEYBINDINGS`（`packages/tui`）或 `APP_KEYBINDINGS`（`packages/coding-agent`）中添加默认值，使按键保持可配置。
- 绝不直接修改 `packages/ai/src/models.generated.ts`；应更新 `packages/ai/catalog/` 中的目录定义（参见其 README），然后重新生成。包含生成的 `models.generated.ts` diff 总是允许的，即使重新生成包含无关的上游模型元数据变更。`packages/ai/src/providers/data/` 中的生成模型数据被 gitignore：绝不要暂存它，也不要在 git 历史中查找它。

## Chord v2 代码风格

编写和审查 Chord v2（`packages/chord/src/`）及其测试时的约束。模型是 pi-durable 的源码。

- 文件：一个文件一个概念，以概念命名；不写单辅助函数文件，不写杂项文件。第一行：说明文件用途的注释。顺序：imports、导出的类型，然后是公共入口点，其辅助函数按使用顺序放在下面；常量紧跟在其第一个使用处上方。顶层声明之间空一行。按概念拆分文件，绝不按大小拆分：一个概念可以占长文件（约 1000 行以内没问题）；文件里出现第二个概念才是拆分理由。
- 函数：每个导出都有一行文档注释，说明它做什么或保证什么。行内注释解释不明显的“为什么”（成本、竞态、已决定的规则），绝不解释下一行做什么。短函数只做一件事（约 40 行需要说明理由；对带标签联合的一个 `switch` 没问题）。不使用切换行为的布尔标志参数：写成两个函数或带标签值。绝不重复写相同的行。Context 放最后：必需参数，然后 `context`/`ctx`（始终必需，与 Durable 相同；只有错误报告路径可选），然后可选参数。
- 类型和检查：每个状态和结果都使用带标签联合。只在 TypeScript 无法表达已确定不变量时使用类型转换，每个转换附简短原因。每个保留的运行时检查都说明它服务的信任边界（协议输入、经 schema 检查的参数和实参、类型无法表达的声明策略）。同宿主值按约定视为不可变的普通数据：绝不为了强制执行而复制、冻结或遍历它；只有当决定要求时才冻结 Chord 拥有的元数据。不针对破损适配器、调用方或我们自己的模块写防御性代码。
- 成本和内存：不在热路径做决定未要求的工作（遍历、复制、编译、每次调用分配）。执行计数工作的函数通过其 context 计数；调用点绝不替其他函数计数。缓存是以其拥有者为键的 `WeakMap`，每个缓存都有 GC 测试；不使用模块级强引用缓存。
- 命名和 API：使用设计中的词汇（`params`、`binding`、`principal key`），不自造同义词；使用已决定的 `ChordError` 代码和原因。只导出后续层或应用需要的内容。没有开发或测试模式，没有未请求的选项。
- 测试：每个源文件一个测试文件，每个机制一个 `describe`，按层规范的测试列表逐项覆盖（除非某个文件会成为其测试套件中最慢的，拖住整个运行：此时可以将其 `describe` 块，或同一 describe 标题下的慢速用例拆到同级 `<source>-<topic>.test.ts` 文件，用例和名称相同，共享辅助函数保留在现有支持文件中）；通过内存遥测适配器做成本守卫；每个缓存和绑定都有 GC 测试。每个 slice 还在 `packages/chord/test/examples/NN-topic.ts` 添加一个或多个可运行示例，每个一个主题，跨 slice 编号，写成供 Chord 用户参考的形式（Durable 的 `test/examples/` 格式：头部说明展示内容和运行方式、带注释的步骤、打印结果）。
- Slice：Chord v2 按垂直 slice 构建（`packages/chord/docs/slices.md`）。实现者和审查者完整阅读 slice 规范、`slices.md` 中的功能图和整个 `packages/chord/docs/design.md`，并对照三者检查工作；slice 规范引用设计章节用于定位，不是阅读范围限制。
- 推迟工作：任何留到后续 slice 的内容都写进 `packages/chord/docs/slices.md` 中该 slice 下的 "Carry-over" 小节，在同一次变更中完成；slice 的规范和构建包含该小节的每个条目。
- 报告前：以陌生人的视角从头到尾重读每个修改过的文件；每个文件必须无需来回跳转即可理解。然后运行 `npm run check` 和该层的测试。

## 审查

- 当审查者（子智能体或其他会话）在其他审查仍在进行时报告时，不要零散总结或转述发现。等所有报告到齐，再给一份覆盖全部报告的总报告。

## 命令

- 修改代码（不是文档）后，以及每次提交前：在仓库根目录运行 `npm run check`（完整输出，不要只取末尾）。它覆盖 `packages/*` 和 `apps/p4`（不包含 `apps/p2`），并行执行多项检查：对相对 `origin/main` 变更的文件运行 Biome（`npm run check:all` 会像 CI 一样检查所有文件）、TypeScript 增量检查（构建信息位于 `node_modules/.cache/check`），以及仓库自己的检查。热启动只需几秒；在全新 worktree 中首次运行约 6 秒。pre-commit hook 也会运行它。提交前修复所有 error、warning 和 info。它不运行测试。
- `apps/p2` 不在根检查和根测试范围内。修改 p2 后还需运行 `cd apps/p2 && npm run check`；p2 的测试套件是 `cd apps/p2 && npm test`（TUI 测试需要 Node 26，浏览器测试需要 `CHROMIUM_BIN`）。
- 共享测试 worker（coding-agent、Chord、Durable）：它们的测试文件共享 worker 进程（`isolate: false`），因此一个模块在每个 worker 中只加载一次，而不是每个文件一次。测试文件不能给后续文件留下任何东西：使用 `vi.stubEnv`、`vi.stubGlobal` 和 `vi.spyOn`（每个测试后自动撤销），绝不直接赋值 `process.env`；不要统计其他文件也在使用的模块对象上的调用（`vi.spyOn(lockfile, "lock")` 后再 `toHaveBeenCalledTimes`）：应按你自己的参数过滤调用。`vitest.shared-setup.ts` 会在每个文件后恢复环境、工作目录和真实定时器。支持模块（测试文件导入的模块）在每个 worker 中只求值一次，因此其中的顶层 `afterEach`/`afterAll` 只会挂到第一个导入它的文件上：应改用 `vitest.support-hooks.ts` 注册 hook（`afterEachTest`、`afterEachFile`、`beforeEachFile`）。对共享类方法的 patch 必须以其测试或测试套件结束（Chord：`test/support.ts` 中的 `patchMethod` 和 `instancesOf`）。Chord 会在文件结束后关闭该文件遗留打开的主机（`test/file-hosts-setup.ts`）；测试遗留的挂起调用必须有处理函数（`.catch(() => {})`），否则关闭时它的拒绝会使运行失败。
- 隔离测试文件：当文件调用 `vi.mock`/`vi.doMock`（自动识别，`vitest.base.ts` 的 `isolatedTestFiles`）或需要其他文件未触碰的模块状态（在首次使用时初始化的模块级缓存、计数器或注册表）时，它在全新的模块图中运行（包的 `*-isolated` 项目）：在头部注释后添加一行 `// vitest: isolated (<why>)` 标记。优先让测试不依赖模块状态；仅当无法做到时才标记。单独运行能通过、完整运行时失败的测试，几乎总是同一 worker 中较早文件泄漏导致的，或依赖了全新的模块状态。
- 源码检出没有 pi-env daemon 二进制：在运行 p2 或其文件补全测试前，先通过 `npm --prefix packages/env run build:daemon`（Cargo）构建它，并在修改 `packages/env/daemon` 后再次构建。没有它，本地会话就没有 `@` 文件补全。
- 只要某处需要构建产物（`dist/`），就运行 `npm run build`：例如导入已构建包的测试或基准、Durable 的 workerd 套件。Chord 和 Durable 的完整套件需要它：Chord 中启动 Node 进程或用 esbuild 打包的测试会从 `dist/` 加载工作区包（其余测试由 vitest 配置从源码运行），而 Durable 会导入 pi-ai 的 `utils/*`，它们没有源码导出。绝不用它做类型检查或 lint：那是 `npm run check`，首选检查方式。
- 除非用户要求，绝不运行 `npm test`。
- 绝不用 `sleep N`（`Start-Sleep`）等待命令结束：在后台启动它，保留 pid 和日志，在超时保护下等待效果，然后读取日志。固定 sleep 要么浪费时间，要么醒得太早。
  - POSIX shell：`nohup … > log 2>&1 & pid=$!`；等待结束 `timeout 900 tail --pid=$pid -f /dev/null`；等待日志中出现某行 `timeout 900 grep -q -m1 '<pattern>' <(tail -F log)`。
  - PowerShell：`$p = Start-Process <exe> -ArgumentList … -RedirectStandardOutput log.txt -RedirectStandardError err.txt -NoNewWindow -PassThru`；等待结束 `Wait-Process -Id $p.Id -Timeout 900`；等待日志中出现某行 `Start-Job { Get-Content <full path>\log.txt -Wait | Select-String '<pattern>' | Select-Object -First 1 } | Wait-Job -Timeout 900`。
- `./test.sh` 需要 `PATH` 中有 `rg`（ripgrep）和 `fd`。它的隔离 home 中没有工具，且 coding-agent 测试离线运行。如果 Pi 已安装两者，运行 `PATH="$PATH:$HOME/.pi/agent/bin" ./test.sh`。
- 绝不直接运行完整 vitest 套件：它包含在存在 endpoint/auth 环境变量时启用的 e2e 测试。所有非 e2e 测试，请从仓库根目录运行 `./test.sh`。它只运行 `packages/*`。否则从包根目录运行特定测试：
  - Vitest：`node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/specific.test.ts`
  - `packages/tui`（`node:test`）：`node --test test/specific.test.ts`
- 如果创建或修改测试文件，运行它并迭代测试或实现直到通过。
- Pi Roam 的测试文件（`apps/p4`，包括替身）只能通过其 runner 运行：`cd apps/p4 && npm test -- <files>`（某些用例可用 `--name <pattern>`，Node 参数如 loader hook 可用 `--node-arg <arg>`），绝不使用 `node --test <file>`，也绝不使用自己的 `TMPDIR`。runner 每次运行都会有自己的临时目录；在条目很多的系统临时目录中，每次插件构建的测试可能耗时数秒而不是几毫秒，因为 esbuild 会完整列出每一级祖先目录（`apps/p4/docs/testing.md` 的 "Running the suite"）。
- 对于 `packages/coding-agent/test/suite/`，使用 `test/suite/harness.ts` + faux provider。不使用真实提供方 API、密钥或付费 token。
- 为修复 GitHub issue 添加回归测试时，在测试旁添加带 issue 编号的注释。
- 对于临时脚本，将其 `write` 到临时文件（例如 `/tmp`），运行、必要时编辑，完成后删除。不要在 `bash` 命令中嵌入多行脚本。
- 除非用户要求，绝不提交。

## 依赖与安装安全

- 将 npm 依赖和 lockfile 变更视为已审查代码。直接依赖（包括内部工作区依赖）固定到精确版本。
- 更新 `undici` 时，必须阅读目标版本的 changelog/发布说明，并在应用更新前评估是否有变更可能影响功能。
- 本地安装/更新使用 `npm install --ignore-scripts`；干净/CI 式安装使用 `npm ci --ignore-scripts`。除非用户要求，不运行生命周期脚本。
- 如果依赖元数据变化，用 `npm install --package-lock-only --ignore-scripts` 刷新 `package-lock.json`。
- 如果需要重新生成 `packages/coding-agent/install-lock/`，运行 `node scripts/generate-coding-agent-install-lock.mjs`（用 `--check` 或 `npm run check` 验证）。带生命周期脚本的新依赖需要审查，并在该脚本中显式加入 allowlist；绝不静默添加。
- Git hook 位于 `.husky/`（已跟踪）。在主检出中，`npm install`（`prepare`）和 `npm run build` 会在未设置时将 `core.hooksPath` 设为 `.husky`（`scripts/git-hooks.mjs`）。关联 worktree 共享该设置，且初始化时绝不修改它。若只为一次提交启用 hook 而不修改共享配置，使用 `git -c core.hooksPath=.husky commit`。
- 除非 `PI_ALLOW_LOCKFILE_CHANGE=1`，pre-commit 会阻止提交 lockfile。除非用户希望提交 lockfile 变更，不要绕过。

## Git

同一个 cwd 中可能同时运行多个 pi 会话，各自修改不同文件。Git 操作若触及未暂存、已暂存或未跟踪且不属于你改动的文件，会覆盖其他会话的工作。遵循以下规则：

提交：

- 只提交你在本次会话中修改的文件。
- 使用显式路径暂存（`git add <path1> <path2>`）；绝不使用 `git add -A` / `git add .`。
- 提交前运行 `git status`，确认只暂存了你的文件。
- `packages/ai/src/models.generated.ts` 可以始终与你的文件一起包含。
- 消息格式：`{feat,fix,docs}[(ai,tui,agent,coding-agent)]: <commit message>`（可选多行）。消息应信息明确且简洁。

绝不运行（会破坏其他 agent 的工作或绕过检查）：

- `git reset --hard`、`git checkout .`、`git clean -fd`、`git stash`、`git add -A`、`git add .`、`git commit --no-verify`。

如果 rebase 出现冲突：

- 只解决你修改过的文件中的冲突。
- 如果冲突出现在你未修改的文件中，中止并询问用户。
- 绝不 force push。

## Issue 与 PR

贡献者门槛（自动关闭工作流、`lgtm`/`lgtmi`、质量要求）见 `CONTRIBUTING.md`。

审查 PR 时：

- 除非用户明确要求，不要运行 `gh pr checkout`、`git switch`，或通过其他方式把 worktree 移到 PR 分支。
- 使用 `gh pr view`、`gh pr diff`、`gh api`，以及针对已获取 ref 的本地 `git show`/`git diff` 检查 PR 元数据、提交和补丁，不切换分支。
- 如果需要 PR 文件内容，将其获取/读取到临时文件，或使用 `git show <ref>:<path>`，不要切换分支。

创建 issue 时：

- 为受影响的包添加 `pkg:*` 标签（`pkg:agent`、`pkg:ai`、`pkg:coding-agent`、`pkg:tui`）；使用所有适用标签。

发布 issue/PR 评论时：

- 将评论写入临时文件，用 `gh issue/pr comment --body-file` 发布（绝不通过 `--body` 传多行 Markdown）。
- 评论保持简洁、技术性，并使用用户的语气。
- 每条 AI 发布的评论都以发起提示指定的 AI 生成免责声明行结尾（例如 `This comment is AI-generated by `/wr``）。

通过提交关闭 issue 时：

- 在消息中包含 `fixes #<number>` 或 `closes #<number>`，以便合并时自动关闭 issue。多个 issue 时，每个 issue 重复关键字（`closes #1, closes #2`）；共享关键字（`closes #1, #2`）只会关闭第一个。

## 编写 p2 插件代码

在编写或审查 `apps/p2` 中的插件代码（server 和 worker facet、contract、store）前，完整阅读 [apps/p2/docs/plugin-practices.md](apps/p2/docs/plugin-practices.md) 并遵循它。

## 开发 Pi Roam

开始处理 Pi Roam（`apps/p4`：其基础、插件、文档）时，先阅读 [apps/p4/docs/README.md](apps/p4/docs/README.md)，然后按顺序完整阅读它为你角色给出的阅读路径。遵循它们。

## 构建 p2 的 Web UI

构建或修改 p2 的 Web UI（`apps/p2`）时，加载并遵循 [.pi/skills/p2-ui.md](.pi/skills/p2-ui.md)。

## 用 tmux 测试 pi 交互模式

测试 pi 的交互模式时，加载并遵循 [.pi/skills/interactive-testing.md](.pi/skills/interactive-testing.md)。

## Changelog

位置：`packages/*/CHANGELOG.md`（每个包一个）。

`## [Unreleased]` 下的小节：`### Breaking Changes`（需要迁移的 API 变更）、`### Added`、`### Changed`、`### Fixed`、`### Removed`。

规则：

- 所有新条目都放在 `## [Unreleased]` 下。先阅读整个小节，再追加到已有子小节；绝不重复创建子小节。
- 已发布版本小节（例如 `## [0.12.2]`）不可修改；绝不编辑它们。
- 当工作目标不是 `main` 分支时，不要创建 changelog 条目。

署名：

- 内部（来自 issue）：`Fixed foo bar ([#123](https://github.com/earendil-works/pi/issues/123))`
- 外部贡献：`Added feature X ([#456](https://github.com/earendil-works/pi/pull/456) by [@username](https://github.com/username))`

## 发布

进行发布准备、发布、验证或恢复时，加载并遵循 [.pi/skills/release.md](.pi/skills/release.md)。

## 用户覆盖

如果用户的指令与本文档中的任何规则冲突，在覆盖前请求明确确认。只有确认后才执行其指令。