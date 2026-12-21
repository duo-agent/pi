# 虚拟模型

虚拟模型是一个可选择的模型，它为每个请求挑选一个物理模型。当你需要按任务、成本或对话状态进行路由时使用它。例如，路由器可以把简单问题发给小模型、把难题发给大模型，而用户只选择一个模型。

从[扩展](extensions.md)注册虚拟模型。它们像其他模型一样出现在 `/model`、`--model`、限定范围的模型和设置中。虚拟模型可以列在任何模型提供方下，包括已有物理模型的提供方，例如 `openai-codex/auto`。

## 选择与分发

虚拟模型选择一个模型和一个思考级别。路由器为每个请求将该对映射为一个物理对：

```
selected (virtual model, virtual level)  ->  dispatched (physical model, physical level)
jev/auto:low                             ->  anthropic/claude-sonnet-4-5:high
```

虚拟思考级别是路由器的输入。其含义由路由器决定，不必对应推理预算。

Pi 将这两对区分开：

| | 选择 | 分发 |
|---|---|---|
| 记录位置 | `model_change` 和 `thinking_level_change` 条目 | 每条助手消息：`provider`、`api`、`model`、`thinkingLevel` |
| 可见位置 | `ctx.model`、`ctx.thinkingLevel`、`PI_MODEL`、`PI_REASONING_LEVEL`、`/model` | 每条响应的助手消息 |

模型提供方只接收物理模型。助手消息写明物理模型，因此跨不同物理模型重放对话与手动切换模型后的效果相同。恢复会话会从其最新的 `model_change` 条目恢复虚拟选择。如果该虚拟模型不再注册，Pi 回退到最后作答的物理模型。

在交互模式下，页脚在所选模型旁显示路由后的模型，例如 `auto • high → gpt-5.6-luna • medium`。`/session` 列出每个物理模型的费用。

上下文用量使用生成最近一次响应的物理模型的限制，即使该响应发生在切换到虚拟模型之前。没有此类响应时，使用虚拟模型上声明的限制（如果有）。压缩也检查同样的限制，并再次检查每个请求被路由到的模型的限制。如果该模型的上下文窗口对于对话来说太小，Pi 会在发送请求之前压缩；路由仍保持路由器所选择的样子。

## 注册虚拟模型

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export default function (pi: ExtensionAPI) {
  pi.registerVirtualModel({
    provider: "router",
    id: "auto",
    name: "Auto",
    thinkingLevels: ["low", "high"],
    route(request, ctx) {
      // Tool follow-ups and retries stay on the model that handled the turn.
      const sticky = request.failed ?? request.previous;
      if (request.reason !== "user" && sticky) {
        return { model: sticky.model, thinkingLevel: sticky.thinkingLevel ?? "medium" };
      }
      const id = request.thinkingLevel === "high" ? "claude-sonnet-4-5" : "claude-haiku-4-5";
      return { model: ctx.modelRegistry.find("anthropic", id)!, thinkingLevel: "medium" };
    },
  });
}
```

- `provider` 是该模型列出的模型提供方。它可以是任何模型提供方 ID。一个模型提供方可以在其物理模型旁列出多个虚拟模型。在物理模型提供方下，该提供方拥有凭据时虚拟模型可用。在没有提供方使用的 ID 下，虚拟模型始终可用。
- `id` 不能是该提供方的物理模型 ID。如果目录刷新后来添加了同 ID 的物理模型，虚拟模型会将其隐藏。
- `thinkingLevels` 列出可供选择的级别，默认为 `["off"]`。
- `contextWindow` 和 `maxTokens` 在首次响应之前显示。未设置的限值为未知。
- `input` 列出可供选择的输入类型，默认为文本和图片；不支持图片的物理模型会收到占位符。

注册遵循与 `pi.registerProvider()` 相同的排队和重载规则。再次注册相同的提供方和 ID 会替换该虚拟模型。`pi.unregisterVirtualModel(provider, id)` 会移除它；`pi.unregisterProvider()` 不会。SDK 代码可以不经扩展注册虚拟模型：`modelRuntime.registerVirtualModel(definition)`。

<a id="route-requests"></a>

## 路由请求

`route(request, ctx)` 在使用该虚拟模型的每个请求之前运行，并返回 `{ model, thinkingLevel }`。模型可以是目录中任何其提供方拥有凭据的物理模型；使用 `ctx.modelRegistry` 查找它。虚拟模型不能路由到另一个虚拟模型。Pi 会把思考级别限制到返回模型支持的范围内。

| 字段 | 含义 |
|---|---|
| `model`、`thinkingLevel` | 所选的虚拟模型和级别 |
| `reason` | 发起请求的原因，见下文 |
| `previous` | `messages` 中最近一次成功响应的物理模型和思考级别 |
| `failed` | 对于 `retry`：失败请求的物理模型、思考级别和助手 `message`，该消息已不在 `messages` 中。消息带有 `stopReason` 和 `errorMessage`。路由本身失败时不提供 |
| `state` | 该会话分支上最后一次返回的路由器状态，见下文 |
| `messages` | 本次请求的对话，包括系统消息 |
| `signal` | 请求的中止信号 |

| `reason` | 请求类型 |
|---|---|
| `user` | 用户编写消息后的第一个请求，包括引导消息和后续消息 |
| `continuation` | 智能体循环中的其他任何请求，例如工具结果或扩展消息之后 |
| `retry` | 失败请求后的自动重试，包括因上下文溢出而压缩之后 |
| `direct` | 智能体循环之外的请求，例如压缩摘要或扩展调用 `ctx.modelRegistry.streamSimple()` |

对 `continuation` 返回 `previous`、对 `retry` 返回 `failed`，可以保持提示词缓存和思考签名有效。允许在轮次之间切换模型，但会丢失提示词缓存。重试也可以切换到另一个模型，例如当 `failed.message.errorMessage` 报告模型提供方过载或上下文溢出时。

如果 `route()` 抛出异常，或返回虚拟模型或没有凭据的模型，请求会以错误响应结束。

## 保持路由状态

`route()` 可以在模型旁边返回 `state`。Pi 把它存储在会话分支上，并在后续请求中作为 `request.state` 传回。用于对话记录没有记录的决策，例如分类器结果或路由阶段：

```typescript
pi.registerVirtualModel<{ phase: "plan" | "build" }>({
  provider: "router",
  id: "phased",
  name: "Phased",
  route(request, ctx) {
    const state = request.state ?? { phase: "plan" };
    const id = state.phase === "plan" ? "claude-opus-4-5" : "claude-haiku-4-5";
    return { model: ctx.modelRegistry.find("anthropic", id)!, thinkingLevel: "medium", state };
  },
});
```

- 状态必须可 JSON 序列化。返回 `undefined` 或 `request.state` 本身会保持当前状态。
- 返回其他任何对象时，Pi 会在请求发送之前将其存储为新状态，即使它与当前状态相等。只在状态变化时返回新对象。如果请求之后失败，该状态仍保持存储。
- 状态跟随会话树，因此分叉和 `/tree` 导航会看到各自分支的状态。它在压缩后仍保留。
- `direct` 请求没有状态，Pi 忽略它们返回的状态。

对话记录已经记录了选择和每个分发出去的模型，`ctx.sessionManager.getBranch()` 暴露了这两者。

路由器可以通过 `ctx.modelRegistry` 调用其他模型，例如使用 `ctx.modelRegistry.findOfType("classifier", provider, id)` 找到分类器模型后调用 `ctx.modelRegistry.classify()`。该调用会在这轮首个词元之前增加延迟。

完整的路由器示例请参见 [`jev-router.ts`](../../examples/extensions/jev-router.ts)。它先在由 Jev 分类器选择的强 OpenAI Codex 模型上做计划，让该模型进行首次编辑，然后切换一次到更便宜的模型，接受一次提示词缓存未命中。它把阶段保存为路由器状态。