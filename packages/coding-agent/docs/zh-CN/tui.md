# 终端界面

`@earendil-works/pi-tui` 提供 Pi 使用的终端组件系统。当内置对话框、通知、状态文本和小部件不足以满足扩展所需的交互时，扩展可以使用它。

先从[扩展](extensions.md#interact-with-the-user)提供的 `ctx.ui` 方法开始。只有当 UI 需要自己的渲染、键盘或鼠标输入、焦点、布局或生命周期时，才构建自定义组件。

## 选择集成点

| 需求 | 使用 |
|---|---|
| 选择、确认、输入或多行编辑器 | `ctx.ui.select()`、`confirm()`、`input()` 或 `editor()` |
| 非阻塞反馈 | `ctx.ui.notify()` 或 `setStatus()` |
| 编辑器附近的持久内容 | `ctx.ui.setWidget()` |
| 替换头部、页脚或编辑器 | 对应的 `ctx.ui` 组件工厂 |
| 临时交互屏幕或覆盖层 | `ctx.ui.custom()` |
| 为工具或会话条目自定义渲染 | 扩展渲染器 |

这些 API 在需要时会接收 Pi 的当前主题和键位绑定。不要在扩展内部再创建一个终端渲染器。

## 理解组件模型

组件为可用宽度渲染一组终端行。它可以选择处理键盘和鼠标输入，并在其状态或依赖主题的内容变化时使缓存输出失效。

把 `render()` 返回的行视为只读，包括子类中的 `super.render()`。`Container`、`Box`、`Text` 和 `Markdown` 等内置组件在没有变化时返回同一个缓存数组，因此原地修改它会破坏后续帧。请先复制，例如 `const lines = [...super.render(width)]`，如果计算开销大再缓存结果。输出变化时返回新数组：父组件会复用未变化的数组而不再读取它。

每个渲染行都必须适合提供的宽度。请测量可见终端列宽而不是字符串长度，因为 ANSI 转义序列、宽字符、emoji 和组合字符会改变显示宽度。

使用 `visibleWidth()`、`truncateToWidth()`、`sliceByColumn()` 和 `wrapTextWithAnsi()`，不要自行实现终端宽度处理。Pi 在每一行之后重置样式和超链接，因此请在每个渲染行上重新应用样式。

更改组件状态后，使受影响的组件失效，并调用注入的 `tui.requestRender()`。TUI 会合并渲染请求并更新终端。

## 组合内置组件

该包包含常见布局和控件组件：

- `Text`、`Markdown`、`Image` 和 `TruncatedText` 渲染内容。
- `Container`、`VStack`、`HStack`、`Box` 和 `Spacer` 组合布局。
- `Input` 和 `Editor` 接收文本。
- `SelectList` 和 `SettingsList` 实现可搜索的选择和设置流程。
- `ScrollView` 提供有界的可滚动视口。
- `Loader` 和 `CancellableLoader` 报告进行中的工作。
- `MouseRegion` 为另一个组件添加指针行为。

优先使用这些组件，而不是重新实现选择、滚动、文本编辑或宽度处理。扩展示例展示了如何将它们与 Pi 的边框和主题结合使用。

## 处理键盘输入与焦点

终端键盘输入请使用 `matchesKey()` 和 `Key`。解析器会考虑受支持的终端协议和按键修饰键。扩展组件应为可配置的应用动作使用注入的 `KeybindingsManager`。

显示文本光标的组件应实现 `Focusable`，并把 `CURSOR_MARKER` 紧放在其可视光标之前。用 `renderFakeCursor()` 包裹光标单元格，让 TUI 以反显绘制它，或在显示硬件光标时于 `CURSOR_MARKER` 之后隐藏它。TUI 使用该标记为输入法编辑器定位硬件光标。

包裹 `Input` 或 `Editor` 的容器必须把其 `focused` 状态传播给该子组件。如果不传播，中文、日文、韩文及其他 IME 候选窗口可能出现在错误的屏幕位置。

替换主编辑器时，请扩展 Pi 的 `CustomEditor`。它会保留应用快捷键和智能体控件。

把编辑器不拥有的按键转发给基础实现，并通过清除自定义编辑器工厂来恢复默认值。

## 处理鼠标输入

全屏模式把规范化后的鼠标事件路由到组件。处理器可以把事件标记为已处理、捕获拖拽序列、请求焦点或请求渲染。

未处理的滚轮事件会滚动最近的 `ScrollView`。未处理的鼠标主键拖拽仍可用于对话记录选择。OSC 8 链接优先于包含它的点击区域。

常规模式把鼠标输入留给终端，因为终端拥有回滚缓冲。即使全屏鼠标输入可用，也请为每种交互设计键盘路径。

## 使用自定义屏幕和覆盖层

`ctx.ui.custom()` 临时让一个组件控制交互区域，并在该组件调用提供的完成回调时解析完成。

<a id="build-a-minimal-custom-screen"></a>

### 构建最小的自定义屏幕

这个完整的扩展展示了自定义组件的生命周期：在提供的宽度内渲染、使用注入的键位绑定、状态变化后使缓存输出失效、请求渲染，并通过 `done()` 结束。

```typescript
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { truncateToWidth } from "@earendil-works/pi-tui";

export default function (pi: ExtensionAPI) {
  pi.registerCommand("pick-target", {
    description: "Pick a deployment target",
    handler: async (_args, ctx) => {
      if (ctx.mode !== "tui") {
        ctx.ui.notify("pick-target requires interactive mode", "error");
        return;
      }

      const choices = ["development", "staging", "production"];
      const selected = await ctx.ui.custom<string | undefined>((tui, theme, keybindings, done) => {
        let selectedIndex = 0;
        let cachedWidth: number | undefined;
        let cachedLines: string[] | undefined;

        const invalidate = () => {
          cachedWidth = undefined;
          cachedLines = undefined;
        };

        return {
          render(width: number): string[] {
            if (cachedLines && cachedWidth === width) return cachedLines;

            cachedWidth = width;
            cachedLines = [
              theme.fg("accent", "Choose a deployment target"),
              ...choices.map((choice, index) => `${index === selectedIndex ? "> " : "  "}${choice}`),
              theme.fg("dim", "up/down move, enter selects, escape cancels"),
            ].map((line) => truncateToWidth(line, width));
            return cachedLines;
          },
          handleInput(data: string): void {
            if (keybindings.matches(data, "tui.select.up")) {
              selectedIndex = (selectedIndex - 1 + choices.length) % choices.length;
            } else if (keybindings.matches(data, "tui.select.down")) {
              selectedIndex = (selectedIndex + 1) % choices.length;
            } else if (keybindings.matches(data, "tui.select.confirm")) {
              done(choices[selectedIndex]);
              return;
            } else if (keybindings.matches(data, "tui.select.cancel")) {
              done(undefined);
              return;
            } else {
              return;
            }

            invalidate();
            tui.requestRender();
          },
          invalidate,
        };
      });

      if (selected) ctx.ui.notify(`Selected ${selected}`, "info");
    },
  });
}
```

该组件不显示文本光标，因此不需要实现 `Focusable`。包含 `Input` 或 `Editor` 的组件必须实现 `Focusable` 并把其 `focused` 值传播给该子组件。

自定义组件不会把 Pi 报告为正在等待用户，因为 `ctx.ui.custom()` 也承载加载器和其他非阻塞 UI。当组件等待答案时，传入 `blocked: { kind: "question", message: "Pick a color" }`，以便支持[程序状态](terminal-setup.md#program-status)的终端把 Pi 显示为阻塞状态。`kind` 为 `"question"`、`"permission"` 或 `"auth"`。内联组件在可见期间报告阻塞：在其位置显示的较新对话框或组件会改为报告自己的状态。覆盖层从显示起到调用 `done()` 为止报告阻塞，即使它通过 `setHidden()` 隐藏或被另一个覆盖层盖住。当多个阻塞提示同时打开时，最近显示的提供 `kind` 和 `message`。

传入 `overlay: true` 可绘制在现有内容之上。覆盖层选项控制大小、锚点、偏移、边距和响应式可见性。覆盖层句柄可以在交互仍活动时更改焦点，或通过 `setHidden()` 临时隐藏和显示覆盖层。

获得焦点的覆盖层在普通渲染期间保持输入所有权。如果覆盖层仍可见时另一个组件应接收输入，请通过句柄显式释放或重定向焦点。

把每个自定义组件实例视为属于一次交互。再次开始该交互时创建新实例。

用提供给组件工厂的完成回调结束交互。它会解析 `ctx.ui.custom()` 的 promise 并释放组件。不要对由 `ctx.ui.custom()` 创建的覆盖层调用 `OverlayHandle.hide()`。

定位、堆叠、焦点、响应式可见性和动画行为请参见 [`overlay-qa-tests.ts`](../../examples/extensions/overlay-qa-tests.ts)。

<a id="apply-themes-correctly"></a>

## 正确应用主题

使用传给扩展或组件回调的主题。主题辅助函数为语义颜色（如 accent、muted 文本、成功、警告、错误、工具输出和 Markdown）生成带 ANSI 样式的字符串。

使用 `theme.style()` 把前景色和背景色与文本属性组合起来：

```typescript
return new Text(
  theme.style("Done!", {
    fg: "success",
    bg: "toolSuccessBg",
    bold: true,
  }),
  0,
  0,
);
```

样式颜色可以是语义主题 token 或具体的 `Color`。前景 token 可作为 `fg` 接受，背景 token 可作为 `bg` 接受；要在另一位置使用 token 的颜色，请传入其具体颜色，例如 `{ fg: theme.colors.userMessageBg }`。通过 `theme.colors` 访问具体颜色，需要颜色运算时使用 `@earendil-works/pi-tui` 的 `mixColors()` 等工具。主题设为终端默认的 token 使用终端自身的颜色渲染；`theme.colors` 报告终端为其宣布的颜色，若未宣布则报告猜测值。使用 `theme.appearance`（`"dark"` 或 `"light"`）来决定例如是提亮还是加深颜色。Pi 根据终端能力把结果转换为真彩色或 256 色输出。主题 token 每个主题只转换一次；尽可能在渲染路径之外计算具体颜色。

现有的 `theme.fg()` 和 `theme.bg()` 辅助函数仍可用于应用单个语义颜色。

除非 `invalidate()` 会重建它们，否则不要永久存储带主题颜色的字符串。主题变化会清除渲染缓存，但无法移除嵌入应用状态中的旧 ANSI 颜色。

渲染期间求值的主题回调不需要特殊重建。无状态组件也可以在每次渲染时计算主题化输出。

使用[主题](themes.md)创建终端调色板。渲染应与活动应用主题一致的 Markdown 时，使用 Pi 的 `getMarkdownTheme()`。

## 保持渲染响应迅速

渲染运行在交互路径上。按宽度和内容缓存开销大的布局和高亮工作，然后在 `invalidate()` 中清除该缓存。

保持默认视图紧凑，通过展开或专用屏幕显示细节。自定义工具渲染时，处理部分结果，并在可以安全更新时复用之前的组件。

诊断渲染问题时，使用 `PI_TUI_WRITE_LOG` 捕获原始 ANSI 流。测试窄宽度、宽字符、大小调整事件、主题变化、焦点切换以及常规和全屏两种模式。

## 示例与源码

经检查的扩展示例涵盖了主要模式：

- [`preset.ts`](../../examples/extensions/preset.ts) 和 [`tools.ts`](../../examples/extensions/tools.ts) 使用选择列表和设置列表。
- [`qna.ts`](../../examples/extensions/qna.ts) 使用可取消的异步 UI。
- [`modal-editor.ts`](../../examples/extensions/modal-editor.ts) 替换编辑器。
- [`custom-footer.ts`](../../examples/extensions/custom-footer.ts) 替换页脚。
- [`widget-placement.ts`](../../examples/extensions/widget-placement.ts) 在编辑器周围放置持久内容。
- [`doom-overlay/`](../../examples/extensions/doom-overlay/) 演示持续渲染的覆盖层。

公开导出定义在 [`packages/tui/src/index.ts`](https://github.com/earendil-works/pi/blob/main/packages/tui/src/index.ts)。扩展生命周期、状态、工具、事件和模式行为请参见[扩展](extensions.md)。