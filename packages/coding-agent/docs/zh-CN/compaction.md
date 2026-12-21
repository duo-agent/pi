# 压缩参考

本参考描述自动压缩、分支摘要、持久化条目和扩展钩子。用户工作流程请参见[会话与上下文](sessions.md#manage-conversation-context)。

**源文件**（[pi](https://github.com/earendil-works/pi)）：
- [`packages/coding-agent/src/core/compaction/compaction.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts) - 自动压缩逻辑
- [`packages/coding-agent/src/core/compaction/branch-summarization.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) - 分支摘要
- [`packages/coding-agent/src/core/compaction/utils.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/utils.ts) - 共享工具（文件跟踪、序列化）
- [`packages/coding-agent/src/core/session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts) - 条目类型（`CompactionEntry`、`BranchSummaryEntry`）
- [`packages/coding-agent/src/core/extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts) - 扩展事件类型

项目中若需 TypeScript 定义，请查看 `node_modules/@earendil-works/pi-coding-agent/dist/`。

<a id="overview"></a>

## 概述

Pi 有两种摘要机制：

| 机制 | 触发 | 用途 |
|-----------|---------|---------|
| 压缩 | 上下文超过阈值，或 `/compact` | 摘要旧消息以释放上下文 |
| 分支摘要 | `/tree` 导航 | 切换分支时保留上下文 |

两者使用密切相关的结构化格式，并累积跟踪文件操作。摘要请求禁用提示词缓存写入，因为这些一次性提示词不太可能被复用。

<a id="compaction"></a>

## 压缩

<a id="when-it-triggers"></a>

### 何时触发

自动压缩在以下情况触发：

```
contextTokens > contextWindow - reserveTokens
```

默认情况下，`reserveTokens` 为 16384 个词元（可在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置）。它只决定压缩何时开始。摘要请求使用模型的输出限制，必要时减小以使输入和输出适配上下文窗口。

在多轮智能体运行期间，Pi 在工具完成且其结果被追加之后、开始下一条助手响应之前检查规范的投影上下文。如果越过阈值，Pi 在 `prepareNextTurn` 期间压缩，然后在 `turn_start` 之前执行现有的追赶式引导轮询。当完成的工具批次终止运行且没有排队消息需要另一次响应时，它会跳过此轮间检查。Pi 还会在新用户提示词之前检查，并在低层运行结束后执行最终尝试的溢出恢复。

模型提供方上下文溢出错误或过早的最终 `stopReason: "length"` 可以选择一次压缩并重试的恢复尝试。带工具调用的 length 响应保留其合成的失败工具结果，并遵循普通工具/队列调度器，而不是强制结束运行。

你也可以用 `/compact [instructions]` 手动触发，其中可选指令用于聚焦摘要。

<a id="how-it-works"></a>

### 如何工作

1. **找到切点**：在已最终确定的会话投影中向后遍历，累积词元估计，直到达到 `keepRecentTokens`（默认 20k，可在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置）
2. **提取消息**：从上一个保留边界（或会话开始）到切点收集投影消息
3. **生成摘要**：调用 LLM 以结构化格式摘要，存在先前摘要时将其作为迭代上下文传入
4. **追加条目**：保存带摘要和 `firstKeptEntryId` 的 `CompactionEntry`
5. **重建上下文**：会话为下一次请求重建上下文，使用摘要 + 从 `firstKeptEntryId` 开始的消息

```
Before compaction:

  entry:  0     1     2     3      4     5     6      7      8     9
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┘
                └────────┬───────┘ └──────────────┬──────────────┘
               messagesToSummarize            kept messages
                                   ↑
                          firstKeptEntryId (entry 4)

After compaction (new entry appended):

  entry:  0     1     2     3      4     5     6      7      8     9     10
        ┌─────┬─────┬─────┬──────┬─────┬─────┬──────┬──────┬─────┬─────┬─────┐
        │ hdr │ usr │ ass │ tool │ usr │ ass │ tool │ tool │ ass │ tool│ cmp │
        └─────┴─────┴─────┴──────┴─────┴─────┴──────┴──────┴─────┴─────┴─────┘
               └──────────┬──────┘ └──────────────────────┬───────────────────┘
                 not sent to LLM                    sent to LLM
                                                         ↑
                                              starts from firstKeptEntryId

What the LLM sees:

  ┌────────┬─────────┬─────┬─────┬──────┬──────┬─────┬──────┐
  │ system │ summary │ usr │ ass │ tool │ tool │ ass │ tool │
  └────────┴─────────┴─────┴─────┴──────┴──────┴─────┴──────┘
       ↑         ↑      └─────────────────┬────────────────┘
    prompt   from cmp          messages from firstKeptEntryId
```

重复压缩时，被摘要的范围从上次压缩的保留边界（`firstKeptEntryId`）开始，而不是从压缩条目本身开始；如果在路径中找不到该保留条目，则回退到上次压缩之后的条目。不保留任何条目的压缩会将自己的 ID 记录为 `firstKeptEntryId`；重复压缩从该条目之后开始。这通过把在较早压缩中幸存的消息也纳入下一次摘要遍历，从而保留它们。Pi 还会在写入新的 `CompactionEntry` 之前从重建的、经过上下文编辑的会话投影重新计算 `tokensBefore`，因此词元数反映被替换的实际压缩前上下文。被省略的原始条目仍保持存储，但不影响切点选择、摘要、检查点或词元估计。

<a id="overflow-and-length-recovery-ordering"></a>

### 溢出与长度恢复顺序

恢复保留现有的生命周期和队列顺序。完成的尝试对 `turn_end` 和 `agent_end` 仍然可见；随后运行后恢复在新的重试之前修复持久化的模型上下文：

```text
persist final assistant response
→ extension/public turn_end
→ extension/public agent_end
→ append context_edit omissions for the selected attempt
→ for overflow/length: run session_before_compact and append compaction on success
→ start the retry as a fresh run
```

如果恢复压缩失败或被取消，Pi 保留省略编辑，不追加压缩，也不安排内部重试。现有的排队工作仍由普通引导和后续规则管理。`agent_before_settle` 在恢复处理后看到修复后的投影。原始对话记录历史、导出、计费总计和历史搜索扩展仍可以检查被省略的尝试。

<a id="split-user-message-spans"></a>

### 分割的用户消息跨度

用户消息跨度以一条用户消息开始，并包括直到下一条用户消息之前的所有轮次。通常，压缩在用户消息边界处切割。

当一个用户消息跨度超过 `keepRecentTokens` 时，切点落于该跨度内的助手消息上。这就是分割的用户消息跨度：

```
Split user-message span (one span exceeds budget):

  entry:  0     1     2      3     4      5      6     7      8
        ┌─────┬─────┬─────┬──────┬─────┬──────┬──────┬─────┬──────┐
        │ hdr │ usr │ ass │ tool │ ass │ tool │ tool │ ass │ tool │
        └─────┴─────┴─────┴──────┴─────┴──────┴──────┴─────┴──────┘
                ↑                                     ↑
         turnStartIndex = 1                  firstKeptEntryId = 7
                │                                     │
                └──── turnPrefixMessages (1-6) ───────┘
                                                      └── kept (7-8)

  isSplitTurn = true
  messagesToSummarize = []  (no earlier user-message spans)
  turnPrefixMessages = [usr, ass, tool, ass, tool, tool]
```

对于分割的用户消息跨度，Pi 生成两个摘要并合并它们：
1. **历史摘要**：先前的上下文（如果有）
2. **用户消息跨度前缀摘要**：分割的用户消息跨度的早期部分

<a id="cut-point-rules"></a>

### 切点规则

有效的切点是：
- 用户消息
- 助手消息
- BashExecution 消息
- 自定义消息（custom_message、branch_summary）

绝不在工具结果处切割（它们必须与工具调用留在一起）。

只有当上下文不可见后缀包含被省略的助手尝试且没有未省略的产生上下文的条目时，准备才会把保留边界推进到该后缀中。恢复的 `context_edit` 省略满足此规则；固有上下文不可见的元数据可以与它们共存。仅元数据和新追加的自定义消息不会移动切点。影响候选输入或被摘要前缀的替换编辑也会阻止推进，因为被省略的助手回答的是编辑前输入；最终被省略的后缀条目的替换仍然安全。这允许对超出预算的恢复输入进行摘要，同时保留使被放弃尝试保持省略的编辑，而不让簿记改变新模型输入是否被逐字保留。

<a id="compactionentry-structure"></a>

### CompactionEntry 结构

定义于 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface CompactionEntry<T = unknown> {
  type: "compaction";
  id: string;
  parentId: string | null;
  timestamp: string;
  summary: string;
  firstKeptEntryId: string;
  tokensBefore: number;
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default compaction uses this for details (from compaction.ts):
interface CompactionDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

扩展可以在 `details` 中存储任何可 JSON 序列化的数据。默认压缩跟踪文件操作，但自定义扩展实现可以使用自己的结构。生成的和扩展提供的摘要在可用时存储其 LLM `usage`，以便会话总计包括摘要工作。

实现请参见 [`prepareCompaction()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts) 和 [`compact()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/compaction.ts)。直接编程式摘要时，`generateSummary()` 返回摘要文本，`generateSummaryWithUsage()` 返回 `{ text, usage }`。

<a id="branch-summarization"></a>

## 分支摘要

<a id="when-it-triggers-1"></a>

### 何时触发

当你使用 `/tree` 导航到不同分支时，Pi 会提供摘要你正在离开的工作的选项。这会把左分支的上下文注入新分支。

<a id="how-it-works-1"></a>

### 如何工作

1. **找到公共祖先**：旧位置和新位置共享的最深节点
2. **收集条目**：从旧叶子走回公共祖先
3. **按预算准备**：包含不超过词元预算的消息（最新优先）
4. **生成摘要**：以结构化格式调用 LLM
5. **追加条目**：在导航点保存 `BranchSummaryEntry`

```
Tree before navigation:

         ┌─ B ─ C ─ D (old leaf, being abandoned)
    A ───┤
         └─ E ─ F (target)

Common ancestor: A
Entries to summarize: B, C, D

After navigation with summary:

         ┌─ B ─ C ─ D
    A ───┤
         └─ E ─ F ─ [summary of B,C,D] (new leaf)
```

<a id="cumulative-file-tracking"></a>

### 累积文件跟踪

默认压缩和分支摘要累积跟踪文件。两者都从被摘要消息中的工具调用提取文件操作。压缩还会携带先前由 Pi 生成的压缩的文件列表。分支摘要携带其所摘要条目中由 Pi 生成的分支摘要的文件列表。

因此，文件跟踪在默认压缩和嵌套的默认分支摘要之间累积。Pi 不会自动携带 `fromHook` 字段为 `true` 的扩展生成摘要的文件列表；扩展管理自己的 `details` 格式。

<a id="branchsummaryentry-structure"></a>

### BranchSummaryEntry 结构

定义于 [`session-manager.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/session-manager.ts)：

```typescript
interface BranchSummaryEntry<T = unknown> {
  type: "branch_summary";
  id: string;
  parentId: string | null;
  timestamp: string;
  summary: string;
  fromId: string;      // Entry we navigated from
  usage?: Usage;       // LLM usage that generated the summary
  fromHook?: boolean;  // true if provided by extension (legacy field name)
  details?: T;         // implementation-specific data
}

// Default branch summarization uses this for details (from branch-summarization.ts):
interface BranchSummaryDetails {
  readFiles: string[];
  modifiedFiles: string[];
}
```

与压缩一样，扩展可以在 `details` 中存储自定义数据。

实现请参见 [`collectEntriesForBranchSummary()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)、[`prepareBranchEntries()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts) 和 [`generateBranchSummary()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/branch-summarization.ts)。

<a id="summary-format"></a>

## 摘要格式

两种格式都包括 Goal、Constraints & Preferences、Progress、Key Decisions 和 Next Steps。压缩摘要还包括 Critical Context。分支摘要到 Next Steps 结束。相关时 Pi 会向任一格式追加文件列表。

压缩摘要使用此格式：

```markdown
## Goal
[What the user is trying to accomplish]

## Constraints & Preferences
- [Requirements mentioned by user]

## Progress
### Done
- [x] [Completed tasks]

### In Progress
- [ ] [Current work]

### Blocked
- [Issues, if any]

## Key Decisions
- **[Decision]**: [Rationale]

## Next Steps
1. [What should happen next]

## Critical Context
- [Data needed to continue]

<read-files>
path/to/file1.ts
path/to/file2.ts
</read-files>

<modified-files>
path/to/changed.ts
</modified-files>
```

<a id="message-serialization"></a>

### 消息序列化

摘要之前，消息通过 [`serializeConversation()`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/compaction/utils.ts) 序列化为文本：

```
[User]: What they said
[Assistant]: Response text
[Assistant tool calls]: read(path="foo.ts"); edit(path="bar.ts", ...)
[Tool result]: Output from tool
```

这防止模型将其视为要继续的对话。

思考块会被省略。模型提供方返回真实推理的摘要，而重放的思考通常不属于模型的实时上下文，因此包含它可能使摘要请求大于被摘要的上下文。

工具结果在序列化期间被截断为 2000 个字符。超过该限制的内容被替换为指示截断了多少字符的标记。这使摘要请求保持在合理的词元预算内，因为工具结果（尤其是来自 `read` 和 `bash` 的）通常是上下文大小的最大贡献者。

<a id="custom-summarization-via-extensions"></a>

## 通过扩展自定义摘要

扩展可以拦截并自定义压缩和分支摘要。事件类型定义请参见 [`extensions/types.ts`](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/src/core/extensions/types.ts)。

<a id="session_before_compact"></a>

### session_before_compact

在自动压缩或 `/compact` 之前触发。可以取消或提供自定义摘要。参见类型文件中的 `SessionBeforeCompactEvent` 和 `CompactionPreparation`。

```typescript
pi.on("session_before_compact", async (event, ctx) => {
  const { preparation, branchEntries, customInstructions, reason, willRetry, signal } = event;

  // preparation.messagesToSummarize - messages to summarize
  // preparation.turnPrefixMessages - user-message-span prefix (if isSplitTurn)
  // preparation.previousSummary - previous compaction summary
  // preparation.fileOps - extracted file operations
  // preparation.tokensBefore - context tokens before compaction
  // preparation.firstKeptEntryId - where kept messages start
  // preparation.settings - effective settings after applying model overrides

  // branchEntries - all entries on current branch (for custom state)
  // reason - "manual" (/compact), "threshold", or "overflow"
  // willRetry - whether the aborted turn is retried after compaction (overflow recovery)
  // signal - AbortSignal (pass to LLM calls)

  // Cancel:
  return { cancel: true };

  // Custom summary:
  return {
    compaction: {
      summary: "Your summary...",
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      // usage: summaryResponse.usage, // Optional; included in session totals
      details: { /* custom data */ },
    }
  };
});
```

<a id="converting-messages-to-text"></a>

#### 将消息转换为文本

要用自己的模型生成摘要，请使用 `serializeConversation` 将消息转换为文本：

```typescript
import { convertToLlm, serializeConversation } from "@earendil-works/pi-coding-agent";

pi.on("session_before_compact", async (event, ctx) => {
  const { preparation } = event;
  
  // Convert AgentMessage[] to Message[], then serialize to text
  const conversationText = serializeConversation(
    convertToLlm(preparation.messagesToSummarize)
  );
  // Returns:
  // [User]: message text
  // [Assistant]: response text
  // [Assistant tool calls]: read(path="..."); bash(command="...")
  // [Tool result]: output text

  // Now send to your model for summarization
  const { summary, usage } = await myModel.summarize(conversationText);
  
  return {
    compaction: {
      summary,
      firstKeptEntryId: preparation.firstKeptEntryId,
      tokensBefore: preparation.tokensBefore,
      usage,
    }
  };
});
```

使用不同模型的完整示例请参见 [custom-compaction.ts](../../examples/extensions/custom-compaction.ts)。

<a id="session_compact_failed"></a>

### session_compact_failed

在手动或自动压缩失败或被中止时触发。这对于需要将 `session_before_compact` 尝试与终态结果配对的遥测扩展很有用。

```typescript
pi.on("session_compact_failed", async (event, ctx) => {
  const { reason, errorMessage, aborted, willRetry, fromExtension } = event;
  // reason - "manual" (/compact), "threshold", or "overflow"
  // errorMessage - present for non-abort failures
  // aborted - true for canceled/aborted compactions
  // willRetry - whether the aborted turn would have retried after compaction
  // fromExtension - whether extension-provided compaction content was being used
});
```

<a id="session_before_tree"></a>

### session_before_tree

在 `/tree` 导航之前触发。无论用户是否选择摘要都会触发。可以取消导航或提供自定义摘要。

```typescript
pi.on("session_before_tree", async (event, ctx) => {
  const { preparation, signal } = event;

  // preparation.targetId - where we're navigating to
  // preparation.oldLeafId - current position (being abandoned)
  // preparation.commonAncestorId - shared ancestor
  // preparation.entriesToSummarize - entries that would be summarized
  // preparation.userWantsSummary - whether user chose to summarize

  // Cancel navigation entirely:
  return { cancel: true };

  // Provide custom summary (only used if userWantsSummary is true):
  if (preparation.userWantsSummary) {
    return {
      summary: {
        summary: "Your summary...",
        // usage: summaryResponse.usage, // Optional; included in session totals
        details: { /* custom data */ },
      }
    };
  }
});
```

参见类型文件中的 `SessionBeforeTreeEvent` 和 `TreePreparation`。

<a id="settings"></a>

## 设置

在 `~/.pi/agent/settings.json` 或 `<project-dir>/.pi/settings.json` 中配置压缩：

```json
{
  "compaction": {
    "enabled": true,
    "reserveTokens": 16384,
    "keepRecentTokens": 20000
  }
}
```

| 设置 | 默认值 | 说明 |
|---------|---------|-------------|
| `enabled` | `true` | 启用自动压缩 |
| `reserveTokens` | `16384` | 剩余上下文词元数低于此值时开始自动压缩 |
| `keepRecentTokens` | `20000` | 保留（不摘要）的近期词元数 |

用 `"enabled": false` 禁用自动压缩。你仍可以用 `/compact` 手动压缩。

<a id="per-model-overrides"></a>

### 每模型覆盖

使用 `compaction.modelOverrides` 为不同模型调整词元预算：

```json
{
  "compaction": {
    "reserveTokens": 16384,
    "keepRecentTokens": 20000,
    "modelOverrides": {
      "some-provider/big-model": {
        "reserveTokens": 400000
      }
    }
  }
}
```

对于具有 1M 上下文窗口的模型，此覆盖在超过 600K 词元时触发压缩，并保留普通的 20000 个近期词元。其他模型保留普通的 16384 词元预留。

键是精确、区分大小写的 `provider/modelId` 值，包括模型 ID 中的任何斜杠。每个 `reserveTokens` 和 `keepRecentTokens` 值独立地从模型覆盖回退到普通设置再到内置默认值。值必须是非负安全整数。匹配模型覆盖中的无效值在读取时产生错误；只有省略的字段回退到普通设置。模型覆盖条目必须是对象。普通的无效词元设置在读取时产生错误，即使活动模型有有效的覆盖。只有省略的普通值使用内置默认值。`enabled` 保持全局，而非特定于模型。

这些解析后的值用于手动压缩、所有自动阈值检查、溢出恢复和扩展可见的 `preparation.settings`。模型切换影响后续检查和压缩，而不更改普通设置。已在进行中的压缩使用为该操作捕获的模型和设置。分支摘要设置不受影响。

覆盖在全局和项目设置中都有效。文件在查找之前递归合并，因此全局的模型特定值胜过项目范围的回退；项目必须覆盖该模型条目才能更改它。详情请参见[设置](settings.md#per-model-compaction-overrides)。