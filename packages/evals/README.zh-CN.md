> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# Pi evals

面向 Pi 编码智能体的行为评估，使用 `vitest-evals` 构建。

## 文件约定

评估定义直接平铺在 `evals/` 下：

- `*.docs.eval.ts` 是文档提升评估。`eval:docs` 会在彼此隔离的 `without_docs` 和 `with_docs` 容器中运行每个用例，并报告提升幅度。
- 其他 `*.eval.ts` 文件是宿主评估。`eval:host` 运行冒烟测试套件；`eval:audit` 运行文档审计。它们是普通的 vitest-evals 套件，不是配对比较。

运行器代码位于 `src/`：

- `cli.ts` 编排一次比较
- `docker.ts` 构建两个镜像、发现用例并运行一个隔离的实验组
- `plan.ts` 将用例展开为 `(case, variant, repetition)` 任务
- `report.ts` 读取 Vitest JSON、配对实验组并计算提升幅度
- `harness.ts` 是 vitest-evals 适配器

评估套件及其 fixture 位于 `evals/` 下。镜像构建文件位于 `docker/` 下。

## 运行评估

宿主冒烟评估、按需文档审计和文档提升评估需要 `PI_PROVIDER` 和 `PI_MODEL`。

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol npm run eval -w packages/evals
```

这会运行宿主冒烟评估，然后运行文档比较。文档审计仍需显式触发，因为它会扫描每个文档页面。`--` 之后的额外 CLI 参数只会传给 `eval:docs`。

仅运行宿主冒烟评估：

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol npm run eval:host -w packages/evals
```

文档审计：

```bash
PI_PROVIDER=openai-codex PI_MODEL=gpt-5.6-sol \
  npm run eval:audit -w packages/evals
```

## 比较工具配置

`evals/codemode-tools.eval.ts` 用两种工具配置运行同一任务：带 `api()` 的 codemode，以及 `tool_search`。这项任务所需的信息超出了每个工具的第一句话所能提供的内容（发票需分页获取，账户以 slug 定位，金额以整数分表示），并且需要从十一个无关紧要的工具命名空间中找出这些信息。两种配置都会获得相同的工具和一份命名空间列表。第三个变体运行 codemode 时，把分页和 slug 约定放在参数描述中，而不是工具描述中。每次运行都会报告正确性和会话用量；可从 Vitest 的 JSON 报告中读取：

```bash
PI_PROVIDER=anthropic PI_MODEL=claude-opus-5-5 npx vitest run --config vitest.evals.config.ts --project host \
  evals/codemode-tools.eval.ts --reporter=json --outputFile=/tmp/loadouts.json
```

## 运行文档比较

在仓库根目录执行：

```bash
npm run eval:docs -w packages/evals -- \
  --provider openai-codex \
  --model gpt-5.6-sol
```

`PI_PROVIDER` 和 `PI_MODEL` 提供相同的默认值。这两个值都是必需的。

默认情况下每个变体运行一次。测量稳定性时，请显式增加重复次数：

```bash
npm run eval:docs -w packages/evals -- \
  evals/extensions.docs.eval.ts \
  --runs-per-variant 5
```

`PI_EVAL_RUNS_PER_VARIANT=5` 的效果相同。Vitest 过滤器在发现用例时应用：

```bash
npm run eval:docs -w packages/evals -- -t "adds the model"
```

运行器会：

1. 以临时方式挂载仓库进行 Docker 构建，使用仓库的使用方安装机制打包当前工作区包，然后从暂存的运行时创建独立的 `without_docs` 和 `with_docs` 镜像。
2. 在两个镜像中发现选中的用例，并要求两侧的用例集合完全一致。
3. 在执行前规划每个 `(case, variant, model, runNumber)` 实验组。
4. 在全新容器中运行每个实验组。失败或缺失的实验组会被记录，已规划的批次继续执行。
5. 当存在报告时，通过 `@vitest-evals/core/node` 读取原生 Vitest JSON。
6. 精确配对实验组并写入比较报告。被阻塞的配对会隐藏总体提升结果；进程以非零状态退出。

重复顺序按运行编号交替，以减少顺序偏差。

## 文档变体

`without_docs` 会移除 coding-agent 的 `README.md`、`CHANGELOG.md`、`docs/` 和 `examples/`，然后从默认系统提示词中删除 Pi 文档路由部分。

`with_docs` 包含这些文件，并使用未改动的默认提示词。

两个变体安装相同的工作区本地 tarball。现有的 npm overrides 确保 coding-agent 的内部 Pi 依赖也来自当前仓库，而不是 registry。内部依赖包中的文档和源码文件会被对称移除，以免它们充当替代指令。启动时会校验镜像允许列表，并验证已安装的 coding-agent 包从 `dist/` 解析。评估定义、评估器辅助代码、fixture 和 Vitest 配置归 root 所有，并且在 harness 永久降权到非特权 UID 后不可读。每次运行都会获得新的主目录、智能体目录、工作区、会话目录和容器文件系统。

文档评估默认只允许 `read`、`write`、`edit`、`grep`、`find` 和 `ls`。它们不暴露 shell 或网络搜索工具。提供方流量仍然需要容器网络访问，因此仅靠 Docker 无法证明智能体编写的任意代码从未使用网络。

## 结果

每次调用都会创建一个被忽略的 `.eval/<timestamp>_<id>/` 目录，其中包含：

- `protocol.json`：模型、镜像 ID、用例、任务和协议摘要。
- `expected-runs.json`：完整的已规划批次。
- `observations.jsonl`：规范化结果和遥测数据。
- `tasks/*/vitest.json`：每个隔离实验组的原生 JSON。
- `<variant>/sessions/*/session.jsonl`：原生 Pi 会话。
- `report.json` 和 `report.txt`：配对比较结果。

只有两个实验组都恰好产生一个分数时，该配对才会对通过率提升有所贡献。缺失、重复、跳过、待定、未评分或出错的实验组都会阻塞该配对。如果某个评估集合中有任何配对受阻，则隐藏总体通过率。缺失的遥测仍视为不可用，而不是按零处理。

报告会标记无提升、负差值、饱和的对照组或处理组，以及观察到的不稳定现象。单次重复无法确认稳定性。

产物可能包含提示词、响应、生成的代码和工具输出。

## 编写评估

每个用例使用一个普通的 `describeEval(...)` 套件和一次显式的 `run(...)` 调用：

```ts
import { describeEval, StructuredOutputJudge } from "vitest-evals";
import { createPiDocumentationEvalHarness } from "../src/harness.ts";

const harness = createPiDocumentationEvalHarness();
const judge = StructuredOutputJudge({ expected: { ok: true }, match: "strict", allowExtras: false });

describeEval("Target workflow", { harness, judges: [judge], judgeThreshold: null }, (it) => {
  it("completes the task", async ({ run }) => {
    await run("Complete the target task.");
  });
});
```

外层运行器负责变体、重复、隔离、身份、持久化和报告。评估文件应只包含场景设置、模型任务和确定性评分。

比较性评分使用 `judgeThreshold: null`。低分是数据，不是基础设施故障。Vitest 断言只用于测试套件不变量被破坏的情况。