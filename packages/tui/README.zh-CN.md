> 本文是 [README.md](README.md) 的简体中文译本。如有歧义或冲突，以英文原文为准。

# @earendil-works/pi-tui

极简终端 UI 框架，具备差分渲染和同步输出，用于无闪烁的交互式 CLI 应用。

## 特性

- **可互换的渲染器**：共享的 `TUI` 接口，提供主屏幕和备用屏幕实现
- **差分渲染**：仅更新发生变化的行或视口行
- **应用自有滚动**：备用屏幕视口支持鼠标、触控板和键盘导航
- **同步输出**：使用 CSI 2026 实现原子屏幕更新（无闪烁）
- **方括号粘贴模式**：正确处理大段粘贴，并在粘贴超过 10 行时显示标记
- **基于组件**：简单的 Component 接口，带 `render()` 方法
- **主题支持**：组件接受主题接口，以实现可自定义样式
- **内置组件**：Text、TruncatedText、Input、Editor、Markdown、Loader、SelectList、SettingsList、MouseRegion、Spacer、Image、Box、Container、VStack、HStack、ScrollView
- **内联图像**：在支持 Kitty 或 iTerm2 图形协议的终端中渲染图像
- **自动补全支持**：文件路径和斜杠命令

## 快速开始

```typescript
import { type TUI, Text, Editor, ProcessTerminal, TuiMainScreen, matchesKey } from "@earendil-works/pi-tui";

// 创建终端
const terminal = new ProcessTerminal();

// 通过共享的 TUI 接口创建默认主屏幕渲染器
const tui: TUI = new TuiMainScreen(terminal);

// 添加组件
tui.addChild(new Text("Welcome to my app!"));

import { defaultEditorTheme as editorTheme } from './test/test-themes.ts';
const editor = new Editor(tui, editorTheme);
editor.onSubmit = (text) => {
  console.log("Submitted:", text);
  tui.addChild(new Text(`You said: ${text}`));
};
tui.addChild(editor);

// 聚焦编辑器，使其接收键盘输入
tui.setFocus(editor);

// 在原始模式下 Ctrl+C 不会发送 SIGINT——在这里拦截以允许退出
tui.addInputListener((data) => {
  if (matchesKey(data, 'ctrl+c')) {
    tui.stop();
    process.exit(0);
  }
});

// 启动
tui.start();
```

## 核心 API

### TUI 接口与渲染器

`TUI` 是用于组件管理、焦点、浮层、输入、生命周期、终端查询和渲染的共享接口。仅在构造应用时选择具体渲染器：

- `TuiMainScreen` 渲染到主终端缓冲区，并保留终端回滚缓冲区。
- `TuiAltScreen` 在备用终端缓冲区中渲染固定高度的视口，由应用拥有滚动。停止时，它会恢复主缓冲区并打印完整的最终文档。

```typescript
import { type TUI, TuiAltScreen, TuiMainScreen } from "@earendil-works/pi-tui";

const tui: TUI = new TuiMainScreen(terminal);
// 改为使用备用终端缓冲区中的应用自有视口时：
// const tui: TUI = new TuiAltScreen(terminal);

tui.addChild(component);
tui.removeChild(component);
tui.start();
tui.stop();
tui.requestRender(); // 请求重新渲染

// 全局调试键处理器（Shift+Ctrl+D）
tui.onDebug = () => console.log("Debug triggered");
```

### 颜色与终端样式

颜色是可以在终端渲染前转换或混合的值：

```typescript
import {
  colorToRgb,
  foregroundAnsi,
  getTerminalColorMode,
  mixColors,
  parseColor,
  rgbColor,
  styleText,
} from "@earendil-works/pi-tui";

const accent = parseColor("oklch(70% 0.12 220)");
const background = parseColor("#20242a");
const foreground = mixColors(accent, background, 0.2);

const text = styleText(
  "Ready",
  { fg: foreground, bg: background, bold: true },
  getTerminalColorMode(),
);
```

`Color` 可以是索引 ANSI 颜色、sRGB 颜色或 OKLCH 颜色。每种颜色都会转换为 sRGB，因此 `mixColors()` 等颜色运算始终可用。索引 0-15 遵循用户的终端调色板，因此其 sRGB 值是近似值。`styleText()` 根据请求的终端模式将颜色转换为真彩色或 256 色输出。

`parseColor()` 也接受 OKHSL，例如 `okhsl(250 60% 55%)`；`okhslColor()` 在代码中构建它，`colorToOkhsl()` 读取任意颜色的 OKHSL 通道。OKHSL 饱和度相对于该色相和亮度下 sRGB 色域允许的最大值，因此每个值都在色域内，并且相等的饱和度在不同色相下看起来同样鲜艳。OKHSL 颜色在创建时转换为 sRGB。

转换不缓存。OKLCH 颜色（尤其是 sRGB 色域之外的颜色）的转换开销高于 sRGB 或索引颜色。对于每次渲染都会使用的颜色，请转换一次并复用结果：

```typescript
const { r, g, b } = colorToRgb(mixColors(accent, background, 0.2));
const foreground = rgbColor(r, g, b); // 重复渲染成本很低
const foregroundCode = foregroundAnsi(foreground, getTerminalColorMode());
```

### 备用屏幕视口布局

`TuiAltScreen` 可以渲染显式的终端高度布局。`VStack` 和 `HStack` 分配受约束的区域，而 `ScrollView` 为一个区域拥有滚动。这些语义有意不在 `TuiMainScreen` 上提供，因为终端拥有回滚缓冲区。

```typescript
import {
  Container,
  isViewportTUI,
  ScrollView,
  Text,
  VStack,
} from "@earendil-works/pi-tui";

const transcript = new Container();
transcript.addChild(new Text("History"));

const editorAndFooter = new VStack([
  editor,
  new Text("status"),
]);

if (isViewportTUI(tui)) {
  tui.setLayoutRoot(new VStack([
    {
      component: new ScrollView(transcript, {
        follow: "end",
        primary: true,
        overscroll: "chain",
      }),
      basis: 0,
      grow: 1,
      minSize: 1,
    },
    {
      component: editorAndFooter,
      basis: "auto",
      shrink: 1,
      minSize: 1,
    },
  ]));
}
```

堆叠条目支持 `basis`、`grow`、`shrink`、`minSize`、`maxSize` 和响应式 `visible` 回调。鼠标滚轮输入默认作用于指针下方的滚动视图，未用完的增量会以链式方式传递给外层滚动视图。主滚动视图接收备用屏幕的键盘导航操作，以及在不可滚动区域上的滚轮输入。它还可以在 OSC 133 语义提示符标记之间跳转，匹配常见的终端提示符导航快捷键。按 `Ctrl+Shift+F` 打开或关闭其带边框的搜索面板。面板显示配置的上一处/下一处快捷键，并提供可点击的箭头控件；默认情况下，`Enter`/`Ctrl+G` 和 `Shift+Enter`/`Ctrl+Shift+G` 在匹配项之间移动，`Escape` 也会关闭搜索。`TuiAltScreenOptions.searchMatchStyle` 和 `searchCurrentMatchStyle` 自定义匹配高亮，而 `searchNavigationButtonStyle` 设置每个箭头按钮的样式并接收其悬停状态。`TuiAltScreenOptions.scrollToEndIndicator` 会在 `follow: "end"` 的主滚动视图滚动离开末尾时，在其最后一行居中渲染一个可点击标签；点击它会恢复跟随末尾。

布局几何会为每个请求的帧重新构建。有状态组件会被保留，其现有的渲染行缓存仍然有效。直接在这些布局组件上调用 `render(width)` 会产生无界文档，备用模式恢复主屏幕时也会使用它。

### 浮层

浮层在现有内容之上渲染组件，而不替换它。适用于对话框、菜单和模态 UI。

```typescript
// 使用默认选项显示浮层（居中，最多 80 列）
const handle = tui.showOverlay(component);

// 使用自定义定位和尺寸显示浮层
// 值可以是数字（绝对值）或百分比字符串（例如 "50%"）
const handle = tui.showOverlay(component, {
  // 尺寸
  width: 60,              // 固定的列宽
  width: "80%",           // 终端宽度的百分比
  minWidth: 40,           // 最小宽度下限
  maxHeight: 20,          // 最大高度（行）
  maxHeight: "50%",       // 终端高度的百分比作为最大高度

  // 基于锚点的定位（默认：'center'）
  anchor: 'bottom-right', // 相对于锚点的位置
  offsetX: 2,             // 距锚点的水平偏移
  offsetY: -1,            // 距锚点的垂直偏移

  // 基于百分比的定位（锚点的替代方案）
  row: "25%",             // 垂直位置（0%=顶部，100%=底部）
  col: "50%",             // 水平位置（0%=左侧，100%=右侧）

  // 绝对定位（覆盖锚点/百分比）
  row: 5,                 // 精确行位置
  col: 10,                // 精确列位置

  // 距终端边缘的边距
  margin: 2,              // 所有边
  margin: { top: 1, right: 2, bottom: 1, left: 2 },

  // 响应式可见性
  visible: (termWidth, termHeight) => termWidth >= 100  // 在窄终端上隐藏

  // 焦点行为
  nonCapturing: true       // 显示时不自动聚焦
});

// OverlayHandle 方法
handle.hide();              // 永久移除浮层
handle.setHidden(true);     // 临时隐藏（可再次显示）
handle.setHidden(false);    // 隐藏后再次显示
handle.isHidden();          // 检查是否临时隐藏
handle.focus();             // 聚焦并带到视觉最前
handle.unfocus();           // 将焦点释放回正常回退
handle.unfocus({ target: baseComponent }); // 将此浮层释放给特定组件
handle.unfocus({ target: null });   // 释放此浮层并让焦点为空
handle.isFocused();         // 检查浮层是否拥有焦点
handle.getBounds();         // 获取上次渲染的终端相对边界

handle.unfocus();
// 浮层失去焦点；TUI 回退到另一个可见的捕获浮层或先前的焦点目标。

handle.unfocus({ target: null });
// 浮层失去焦点；在再次设置焦点前，没有组件接收输入。

// 临时替换 UI 释放焦点后，聚焦的可见浮层会重新收回键盘输入。
// 如果你希望在浮层仍可见时让特定组件接收输入，请调用 handle.unfocus({ target: component })。

// 隐藏最上层浮层
tui.hideOverlay();

// 检查是否有任何可见浮层处于活动状态
tui.hasOverlay();
```

**锚点值**：`'center'`、`'top-left'`、`'top-right'`、`'bottom-left'`、`'bottom-right'`、`'top-center'`、`'bottom-center'`、`'left-center'`、`'right-center'`

**解析顺序**：
1. `minWidth` 在宽度计算后作为下限应用
2. 位置方面：绝对 `row`/`col` > 百分比 `row`/`col` > `anchor`
3. `margin` 将最终位置限制在终端边界内
4. `visible` 回调控制浮层是否渲染（每帧调用）

### 组件接口

所有组件都实现：

```typescript
interface Component {
  render(width: number): readonly string[];
  handleInput?(data: string): void;
  handleMouse?(event: TuiMouseEvent): TuiMouseEventResult | undefined;
  capturesViewportInput?: boolean;
  invalidate(): void;
}
```

| 方法 | 说明 |
|--------|-------------|
| `render(width)` | 返回字符串数组，每行一个字符串。每行**不得超过 `width`**，否则 TUI 会报错。使用 `truncateToWidth()` 或手动换行来确保这一点。结果是只读的：在没有任何变化时，组件（包括 `Container`、`Box`、`Text` 和 `Markdown`）会返回同一个缓存数组。修改前请先复制，例如 `[...super.render(width)]`。 |
| `handleInput?(data)` | 当组件拥有焦点并接收键盘输入时调用。`data` 字符串包含原始终端输入（可能包含 ANSI 转义序列）。 |
| `handleMouse?(event)` | 由 `TuiAltScreen` 调用，用于处理指向该组件的规范化指针输入。 |
| `capturesViewportInput?` | 在组件拥有焦点时若为 true，`TuiAltScreen` 会将其视口滚动和提示符跳转键（`tui.altScreen.*`，搜索除外）传给它，而不是滚动视口，就像对聚焦浮层所做的那样。由 `SelectList`、`SettingsList` 以及自动补全打开时的 `Editor` 设置，使 PageUp/PageDown 移动选择。只检查获得焦点的组件：将输入转发给列表的包装器必须自行暴露列表的该属性值。使用 `getSelectPageIndex(keybindings, data, selectedIndex, itemCount, pageSize)` 计算新的选择。 |
| `invalidate()` | 必需。清除所有缓存的渲染状态，使下一次 `render()` 从零开始。没有缓存渲染状态的组件可以使用空实现。 |

TUI 会在每个渲染行的末尾追加完整的 SGR 重置和 OSC 8 重置。样式不会跨行延续。如果你发出带样式的多行文本，请逐行重新应用样式，或使用 `wrapTextWithAnsi()` 以保留每个换行行的样式。

### 鼠标输入

`TuiAltScreen` 对 SGR 鼠标输入进行规范化，并对组件和浮层进行命中测试。事件包含组件局部的 `x`/`y`、绝对的 `screenX`/`screenY`、边界、按钮、修饰键、点击次数和滚轮增量。`TuiMainScreen` 不捕获鼠标输入，因为终端拥有其回滚缓冲区。

```typescript
import type { TuiMouseEvent, TuiMouseEventResult } from "@earendil-works/pi-tui";

handleMouse(event: TuiMouseEvent): TuiMouseEventResult | undefined {
  if (event.type === "click" && event.button === "left") {
    this.expanded = !this.expanded;
    return { handled: true };
  }
  if (event.type === "press" && event.button === "left") {
    return { handled: true, capture: true, focus: true };
  }
  if (event.type === "drag") {
    this.updateFromPointer(event.x, event.y);
    return { handled: true, render: true };
  }
  return undefined;
}
```

返回 `handled` 会抑制渲染器级回退行为。`capture` 使后续拖动和释放事件继续路由到同一组件。`focus` 请求键盘焦点。可选的 `render` 标志控制重绘：按下、点击、拖动和滚轮默认渲染；移动和释放不渲染。为可见变化的悬停状态设置 `render: true`，或为已处理的无操作设置 `render: false`。渲染请求会合并，终端输出仍保持差分。

未处理的手势保留备用屏幕默认行为：滚轮输入滚动最近的 `ScrollView` 并链式传递未用完的增量，主按钮拖动选择文本，OSC 8 链接在父级点击处理器之前打开，未处理的右键保留配置的粘贴行为。只有在按下/释放完成且没有拖动时才发出点击事件。

使用 `MouseRegion` 添加鼠标行为而不改变组件的渲染：

```typescript
const collapsible = new MouseRegion(content, (event) => {
  if (event.type !== "click" || event.button !== "left") return undefined;
  expanded = !expanded;
  return { handled: true };
});
```

`Container` 和 `Box` 使用上一次渲染帧记录的几何信息将事件路由到嵌套子项，因此指针移动不会仅仅为了命中测试而重新渲染子项。显式的 `VStack`、`HStack` 和 `ScrollView` 布局直接使用备用屏幕布局帧。

### 可聚焦接口（IME 支持）

显示文本光标并需要 IME（输入法编辑器）支持的组件应实现 `Focusable` 接口：

```typescript
import { CURSOR_MARKER, type Component, type Focusable, renderFakeCursor } from "@earendil-works/pi-tui";

class MyInput implements Component, Focusable {
  focused: boolean = false;  // 焦点变化时由 TUI 设置
  
  render(width: number): string[] {
    const marker = this.focused ? CURSOR_MARKER : "";
    // 在假光标之前立即发出标记
    return [`> ${beforeCursor}${marker}${renderFakeCursor(atCursor)}${afterCursor}`];
  }

  invalidate(): void {}
}
```

`Focusable` 组件拥有焦点时，TUI 会：
1. 在组件上设置 `focused = true`
2. 扫描渲染输出中的 `CURSOR_MARKER`（一个零宽 APC 转义序列）
3. 将硬件终端光标定位到该位置
4. 仅在启用 `showHardwareCursor` 时显示硬件光标

`renderFakeCursor()` 用零宽标记包裹光标单元格。TUI 将它们渲染为反显。启用 `showHardwareCursor` 时，TUI 会移除紧跟在 `CURSOR_MARKER` 后的假光标，因此聚焦组件只显示终端光标。没有前置 `CURSOR_MARKER` 的假光标保持可见。

硬件光标默认保持隐藏。这会保留假光标渲染，同时仍为通过隐藏光标跟踪 IME 候选窗口的终端定位硬件光标。某些终端需要可见的硬件光标来定位 IME；请通过渲染器构造函数的 `showHardwareCursor` 参数或 `setShowHardwareCursor(true)` 启用它。内置组件 `Editor` 和 `Input` 已经实现该接口。

**包含内嵌输入的容器组件：** 当容器组件（对话框、选择器等）包含 `Input` 或 `Editor` 子项时，容器必须实现 `Focusable` 并将焦点状态传播给子项：

```typescript
import { Container, type Focusable, Input } from "@earendil-works/pi-tui";

class SearchDialog extends Container implements Focusable {
  private searchInput: Input;

  // 将焦点传播给子输入，以便定位 IME 光标
  private _focused = false;
  get focused(): boolean { return this._focused; }
  set focused(value: boolean) {
    this._focused = value;
    this.searchInput.focused = value;
  }

  constructor() {
    super();
    this.searchInput = new Input();
    this.addChild(this.searchInput);
  }
}
```

如果没有这种传播，使用 IME（中文、日文、韩文等）输入时，候选窗口会显示在错误的位置。

## 内置组件

### Container

将子组件分组。

```typescript
const container = new Container();
container.addChild(component);
container.removeChild(component);
```

### Box

为所有子项应用内边距和背景色的容器。

```typescript
const box = new Box(
  1,                              // paddingX（默认：1）
  1,                              // paddingY（默认：1）
  (text) => chalk.bgGray(text)   // 可选的背景函数
);
box.addChild(new Text("Content"));
box.setBgFn((text) => chalk.bgBlue(text));  // 动态更改背景
```

Box 会保留已绘制的行，直到其子项、宽度、内边距或背景函数发生变化。输出会自行变化的背景函数（例如读取当前主题的函数）不会再次调用，直到 `setBgFn()` 或 `invalidate()`。

### Text

显示带自动换行和内边距的多行文本。

```typescript
const text = new Text(
  "Hello World",                  // 文本内容
  1,                              // paddingX（默认：1）
  1,                              // paddingY（默认：1）
  (text) => chalk.bgGray(text)   // 可选的背景函数
);
text.setText("Updated text");
text.setCustomBgFn((text) => chalk.bgBlue(text));
```

### TruncatedText

截断以适应视口宽度的单行文本。适用于状态行和标题。

```typescript
const truncated = new TruncatedText(
  "This is a very long line that will be truncated...",
  0,  // paddingX（默认：0）
  0   // paddingY（默认：0）
);
```

### Input

带水平滚动的单行文本输入。

```typescript
const input = new Input();
input.onSubmit = (value) => console.log(value);
input.setValue("initial");
input.getValue();
```

在备用屏幕模式下，点击会定位光标并让输入框获得键盘焦点。

**按键绑定：**
- `Enter` - 提交
- `Ctrl+A` / `Ctrl+E` - 行首/行尾
- `Ctrl+W` 或 `Alt+Backspace` - 向后删除单词
- `Ctrl+U` - 删除到行首
- `Ctrl+K` - 删除到行尾
- `Ctrl+Left` / `Ctrl+Right` - 按单词导航
- `Alt+Left` / `Alt+Right` - 按单词导航
- 方向键、Backspace、Delete 按预期工作

### Editor

多行文本编辑器，带自动补全、文件补全、粘贴处理，以及内容超出终端高度时的垂直滚动。

```typescript
interface EditorTheme {
  borderColor: (str: string) => string;
  selectList: SelectListTheme;
}

interface EditorOptions {
  paddingX?: number;  // 水平内边距（默认：0）
}

const editor = new Editor(tui, theme, options?);  // 高度感知滚动需要 tui
editor.onSubmit = (text) => console.log(text);
editor.onChange = (text) => console.log("Changed:", text);
editor.disableSubmit = true; // 临时禁用提交
editor.setAutocompleteProvider(provider);
editor.borderColor = (s) => chalk.blue(s); // 动态更改边框
editor.setPaddingX(1); // 动态更新水平内边距
editor.getPaddingX();  // 获取当前内边距
```

**特性：**
- 备用屏幕模式下点击定位光标，自动补全行可点击
- 带自动换行的多行编辑
- 斜杠命令自动补全（输入 `/`）
- 文件路径自动补全（按 `Tab`）
- 大段粘贴处理（超过 10 行会创建 `[paste #1 +50 lines]` 标记）
- 编辑器上方/下方的水平线
- 假光标渲染（隐藏真实光标）

**按键绑定：**
- `Enter` - 提交
- `Shift+Enter`、`Ctrl+Enter` 或 `Alt+Enter` - 换行（取决于终端，Alt+Enter 最可靠）
- `Tab` - 自动补全
- `Ctrl+K` - 删除到行尾
- `Ctrl+U` - 删除到行首
- `Ctrl+W` 或 `Alt+Backspace` - 向后删除单词
- `Alt+D` 或 `Alt+Delete` - 向前删除单词
- `Ctrl+A` / `Ctrl+E` - 行首/行尾
- `Ctrl+]` - 向前跳转到字符（等待下一次按键，然后将光标移到首次出现处）
- `Ctrl+Alt+]` - 向后跳转到字符
- 方向键、Backspace、Delete 按预期工作

### Markdown

渲染 Markdown，支持语法高亮和主题。

```typescript
interface MarkdownTheme {
  heading: (text: string) => string;
  link: (text: string) => string;
  linkUrl: (text: string) => string;
  code: (text: string) => string;
  codeBlock: (text: string) => string;
  codeBlockBorder: (text: string) => string;
  quote: (text: string) => string;
  quoteBorder: (text: string) => string;
  hr: (text: string) => string;
  listBullet: (text: string) => string;
  bold: (text: string) => string;
  italic: (text: string) => string;
  strikethrough: (text: string) => string;
  underline: (text: string) => string;
  highlightCode?: (code: string, lang?: string) => string[];
}

interface DefaultTextStyle {
  color?: (text: string) => string;
  bgColor?: (text: string) => string;
  bold?: boolean;
  italic?: boolean;
  strikethrough?: boolean;
  underline?: boolean;
}

const md = new Markdown(
  "# Hello\n\nSome **bold** text",
  1,              // paddingX
  1,              // paddingY
  theme,          // MarkdownTheme
  defaultStyle    // 可选的 DefaultTextStyle
);
md.setText("Updated markdown");
```

**特性：**
- 标题、粗体、斜体、代码块、列表、链接、块引用
- HTML 标签作为纯文本渲染
- 通过 `highlightCode` 提供可选的语法高亮
- 支持内边距
- 渲染缓存以提升性能

### Loader

动画加载指示器。

```typescript
const loader = new Loader(
  tui,                              // 用于渲染更新的 TUI 实例
  (s) => chalk.cyan(s),            // 指示器颜色函数
  (s) => chalk.gray(s),            // 消息颜色函数
  "Loading..."                      // 消息（默认："Loading..."）
);
loader.start();
loader.setMessage("Still loading...");
loader.stop();
```

### CancellableLoader

扩展 Loader，增加 Escape 键处理和用于取消异步操作的 AbortSignal。

```typescript
const loader = new CancellableLoader(
  tui,                              // 用于渲染更新的 TUI 实例
  (s) => chalk.cyan(s),            // 指示器颜色函数
  (s) => chalk.gray(s),            // 消息颜色函数
  "Working..."                      // 消息
);
loader.onAbort = () => done(null); // 用户按 Escape 时调用
doAsyncWork(loader.signal).then(done);
```

**属性：**
- `signal: AbortSignal` - 用户按 Escape 时中止
- `aborted: boolean` - 加载器是否已中止
- `onAbort?: () => void` - 用户按 Escape 时的回调

### SelectList

带键盘导航的交互式选择列表。

```typescript
interface SelectItem {
  value: string;
  label: string;
  description?: string;
}

interface SelectListTheme {
  selectedPrefix: (text: string) => string;
  selectedText: (text: string) => string;
  description: (text: string) => string;
  scrollInfo: (text: string) => string;
  noMatch: (text: string) => string;
}

const list = new SelectList(
  [
    { value: "opt1", label: "Option 1", description: "First option" },
    { value: "opt2", label: "Option 2", description: "Second option" },
  ],
  5,      // maxVisible
  theme   // SelectListTheme
);

list.onSelect = (item) => console.log("Selected:", item);
list.onCancel = () => console.log("Cancelled");
list.onSelectionChange = (item) => console.log("Highlighted:", item);
list.setFilter("opt"); // 过滤项
```

**控件：**
- 鼠标移动/滚轮：在备用屏幕模式下高亮行
- 点击：选择一行
- 方向键：导航
- Enter：选择
- Escape：取消

### SettingsList

带值循环和子菜单的设置面板。

```typescript
interface SettingItem {
  id: string;
  label: string;
  description?: string;
  currentValue: string;
  values?: string[];  // 如果提供，Enter/Space 在这些值之间循环
  submenu?: (currentValue: string, done: (selectedValue?: string) => void) => Component;
}

interface SettingsListTheme {
  label: (text: string, selected: boolean) => string;
  value: (text: string, selected: boolean) => string;
  description: (text: string) => string;
  cursor: string;
  hint: (text: string) => string;
}

const settings = new SettingsList(
  [
    { id: "theme", label: "Theme", currentValue: "dark", values: ["dark", "light"] },
    { id: "model", label: "Model", currentValue: "gpt-4", submenu: (val, done) => modelSelector },
  ],
  10,      // maxVisible
  theme,   // SettingsListTheme
  (id, newValue) => console.log(`${id} changed to ${newValue}`),
  () => console.log("Cancelled")
);
settings.updateValue("theme", "light");
```

**控件：**
- 鼠标移动/滚轮：在备用屏幕模式下高亮行
- 点击：激活一行
- 方向键：导航
- Enter/Space：激活（循环值或打开子菜单）
- Escape：取消

### Spacer

用于垂直间距的空行。

```typescript
const spacer = new Spacer(2); // 2 个空行（默认：1）
```

### Image

为支持 Kitty 图形协议（Kitty、Ghostty、WezTerm）或 iTerm2 内联图像的终端渲染内联图像。在不支持的终端上回退为文本占位符。

```typescript
interface ImageTheme {
  fallbackColor: (str: string) => string;
}

interface ImageOptions {
  maxWidthCells?: number;
  maxHeightCells?: number;
  filename?: string;
}

const image = new Image(
  base64Data,       // base64 编码的图像数据
  "image/png",      // MIME 类型
  theme,            // ImageTheme
  options           // 可选的 ImageOptions
);
tui.addChild(image);
```

支持的格式：PNG、JPEG、GIF、WebP。尺寸会自动从图像头解析。

#### 备用屏幕图像兼容性

`TuiAltScreen` 在实现 Kitty 图形协议的终端（包括 Kitty 和 Ghostty）中支持内联图像和视口部分裁剪。iTerm2 的内联图像协议不提供在滚动时删除现有放置位置或裁剪其源的操作。为防止过期图像停留在重绘内容之上，`TuiAltScreen` 在 iTerm2 中将图像组件渲染为文本占位符。`TuiMainScreen` 继续正常渲染 iTerm2 内联图像。

## 自动补全

### CombinedAutocompleteProvider

同时支持斜杠命令和文件路径。

```typescript
import { CombinedAutocompleteProvider } from "@earendil-works/pi-tui";

const provider = new CombinedAutocompleteProvider(
  [
    { name: "help", description: "Show help" },
    { name: "clear", description: "Clear screen" },
    { name: "delete", description: "Delete last message" },
  ],
  process.cwd() // 文件补全的基础路径
);

editor.setAutocompleteProvider(provider);
```

**特性：**
- 输入 `/` 查看斜杠命令
- 按 `Tab` 进行文件路径补全
- 支持 `~/`、`./`、`../` 和 `@` 前缀
- `@` 启动模糊文件搜索（需要 `fd`）。其条目设置 `trigger: "@"`：`Editor` 插入不带 `@` 的纯路径，并在目录之后继续在该路径内搜索，同时光标保持在该路径中

## 按键检测

使用 `matchesKey()` 和 `Key` 辅助函数检测键盘输入（支持 Kitty 键盘协议）：

```typescript
import { matchesKey, Key } from "@earendil-works/pi-tui";

if (matchesKey(data, Key.ctrl("c"))) {
  process.exit(0);
}

if (matchesKey(data, Key.enter)) {
  submit();
} else if (matchesKey(data, Key.escape)) {
  cancel();
} else if (matchesKey(data, Key.up)) {
  moveUp();
}
```

**按键标识符**（自动补全使用 `Key.*`，或使用字符串字面量）：
- 基本键：`Key.enter`、`Key.escape`、`Key.tab`、`Key.space`、`Key.backspace`、`Key.delete`、`Key.home`、`Key.end`
- 方向键：`Key.up`、`Key.down`、`Key.left`、`Key.right`
- 带修饰键：`Key.ctrl("c")`、`Key.shift("tab")`、`Key.alt("left")`、`Key.ctrlShift("p")`
- 字符串格式也可用：`"enter"`、`"ctrl+c"`、`"shift+tab"`、`"ctrl+shift+p"`

## 渲染模式

`TuiMainScreen` 使用三种渲染策略：

1. **首次渲染**：输出所有行而不清空回滚缓冲区
2. **宽度变化或视口上方变化**：清屏并完整重新渲染
3. **正常更新**：将光标移到第一个发生变化的行，清除到末尾，并渲染变化的行

`TuiAltScreen` 拥有终端高度的视口。没有显式布局根时，它保留旧版的单文档滚动行为。使用 `setLayoutRoot()` 时，`VStack`、`HStack` 和嵌套的 `ScrollView` 组件可以保留固定区域，并独立滚动受约束的区域。它原地更新发生变化的视口行，在底部时跟随流式输出，并在内容增长时保留手动选择的滚动位置。鼠标滚轮和可配置的键盘导航在滚动时不修改终端回滚缓冲区，包括在 OSC 133 语义提示符标记之间跳转。滚动条支持悬停展开、拖动滑块和点击轨道跳转。点击 OSC 8 超链接会使用配置的 URL 处理器打开它。使用鼠标主键拖动会选择文本，除非 `TuiAltScreenOptions.copyOnSelect` 为 `false`，否则会通过 OSC 52 复制到剪贴板；将拖动保持在滚动视图的顶部或底部边缘会自动滚动，并将选择扩展到屏幕外的内容。Kitty 图像支持垂直视口裁剪；iTerm2 内联图像回退为文本，因为 iTerm2 协议在视口重绘期间无法删除或裁剪放置位置。

两个渲染器都将更新包裹在**同步输出**（`\x1b[?2026h` ... `\x1b[?2026l`）中，以实现原子、无闪烁的渲染。

## 终端接口

TUI 可与任何实现 `Terminal` 接口的对象配合：

```typescript
interface Terminal {
  start(onInput: (data: string) => void, onResize: () => void): void;
  stop(): void;
  write(data: string): void;
  get columns(): number;
  get rows(): number;
  moveBy(lines: number): void;
  hideCursor(): void;
  showCursor(): void;
  clearLine(): void;
  clearFromCursor(): void;
  clearScreen(): void;
}
```

**内置实现：**
- `ProcessTerminal` - 使用 `process.stdin/stdout`
- `VirtualTerminal` - 用于测试（使用 `@xterm/headless`）

## 工具函数

```typescript
import { visibleWidth, truncateToWidth, wrapTextWithAnsi } from "@earendil-works/pi-tui";

// 获取字符串的可见宽度（忽略 ANSI 码）
const width = visibleWidth("\x1b[31mHello\x1b[0m"); // 5

// 将字符串截断到指定宽度（保留 ANSI 码，添加省略号）
const truncated = truncateToWidth("Hello World", 8); // "Hello..."

// 截断但不加省略号
const truncatedNoEllipsis = truncateToWidth("Hello World", 8, ""); // "Hello Wo"

// 将文本换行到指定宽度（跨换行保留 ANSI 码）
const lines = wrapTextWithAnsi("This is a long line that needs wrapping", 20);
// ["This is a long line", "that needs wrapping"]
```

## 创建自定义组件

创建自定义组件时，**`render()` 返回的每一行都不得超过 `width` 参数**。如果任何行的宽度超过终端宽度，TUI 会报错。

### 处理输入

使用 `matchesKey()` 和 `Key` 辅助函数处理键盘输入：

```typescript
import { matchesKey, Key, truncateToWidth } from "@earendil-works/pi-tui";
import type { Component } from "@earendil-works/pi-tui";

class MyInteractiveComponent implements Component {
  private selectedIndex = 0;
  private items = ["Option 1", "Option 2", "Option 3"];
  
  public onSelect?: (index: number) => void;
  public onCancel?: () => void;

  handleInput(data: string): void {
    if (matchesKey(data, Key.up)) {
      this.selectedIndex = Math.max(0, this.selectedIndex - 1);
    } else if (matchesKey(data, Key.down)) {
      this.selectedIndex = Math.min(this.items.length - 1, this.selectedIndex + 1);
    } else if (matchesKey(data, Key.enter)) {
      this.onSelect?.(this.selectedIndex);
    } else if (matchesKey(data, Key.escape) || matchesKey(data, Key.ctrl("c"))) {
      this.onCancel?.();
    }
  }

  render(width: number): string[] {
    return this.items.map((item, i) => {
      const prefix = i === this.selectedIndex ? "> " : "  ";
      return truncateToWidth(prefix + item, width);
    });
  }

  invalidate(): void {}
}
```

### 处理行宽

使用提供的工具函数确保行适配：

```typescript
import { visibleWidth, truncateToWidth } from "@earendil-works/pi-tui";
import type { Component } from "@earendil-works/pi-tui";

class MyComponent implements Component {
  private text: string;

  constructor(text: string) {
    this.text = text;
  }

  render(width: number): string[] {
    // 选项 1：截断长行
    return [truncateToWidth(this.text, width)];

    // 选项 2：检查并填充到精确宽度
    const line = this.text;
    const visible = visibleWidth(line);
    if (visible > width) {
      return [truncateToWidth(line, width)];
    }
    // 填充到精确宽度（可选，用于背景）
    return [line + " ".repeat(width - visible)];
  }

  invalidate(): void {}
}
```

### ANSI 转义码注意事项

`visibleWidth()` 和 `truncateToWidth()` 都能正确处理 ANSI 转义码：

- `visibleWidth()` 在计算宽度时忽略 ANSI 码
- `truncateToWidth()` 在截断时保留 ANSI 码并正确关闭它们

```typescript
import chalk from "chalk";

const styled = chalk.red("Hello") + " " + chalk.blue("World");
const width = visibleWidth(styled); // 11（不计 ANSI 码）
const truncated = truncateToWidth(styled, 8); // 红色 "Hello" + " W..."，带正确的重置
```

### 缓存

为了性能，组件应缓存其渲染输出，并仅在必要时重新渲染：

```typescript
class CachedComponent implements Component {
  private text: string;
  private cachedWidth?: number;
  private cachedLines?: string[];

  render(width: number): string[] {
    if (this.cachedLines && this.cachedWidth === width) {
      return this.cachedLines;
    }

    const lines = [truncateToWidth(this.text, width)];

    this.cachedWidth = width;
    this.cachedLines = lines;
    return lines;
  }

  invalidate(): void {
    this.cachedWidth = undefined;
    this.cachedLines = undefined;
  }
}
```

## 示例

完整的聊天界面示例见 `test/chat-simple.ts`，包含：
- 带自定义背景色的 Markdown 消息
- 响应期间的加载指示器
- 带自动补全和斜杠命令的编辑器
- 消息之间的间隔

运行：

```bash
node test/chat-simple.ts
```

## 开发

```bash
# 安装依赖（从 monorepo 根目录运行）
npm install

# 运行类型检查
npm run check

# 运行演示
node test/chat-simple.ts
```

### 调试日志

设置 `PI_TUI_WRITE_LOG` 以捕获写入 stdout 的原始 ANSI 流。

```bash
PI_TUI_WRITE_LOG=/tmp/tui-ansi.log node test/chat-simple.ts
```