---
title: Chord链接的流量控制
cover: 慢/链接
kicker: 设计笔记·Chordv2切片4·2026-10-22
subtitle: 一个坏的火车连接上的电话如何一直看到流式回复的最新状态，以及为什么运输公司自己的背压不能做到这一点
stats:
  - 9.4 s | 最新的州多大了，只有交通压力
  - 0.0 s | 带有两条消息的确认窗口
  - 345 ms | 另一个客户的p95在呼叫洪泛期间，没有呼叫窗口
  - ~200 | 融合设计的线条
note: |
  根据审稿人Astra和Fable的测量和交叉检查报告（2026-10-22）编写：节点24.4.1,
  `ws`8.22，独立的服务器和客户端进程，64KiB/s的节流Agent。
  runs: 它们显示故障模式，而不是生产能力。 继电器：首先根据每跳确认（b）决定
  2026-10-23，然后在切片4a基准（第六章）之后，由2026-10-24上的每个来源的流量控制取代。
colophon: Chord链接的流量控制*第四版·2026-10-24*基于审稿人的实验和设计§3,§22
---

# 开始之前{.preface}

马里奥在火车上。 他的手机显示了一个p3会话，其中Agent正在写一个长回复。 每个词元都是一个小
状态更改：worker提交它，服务器中继它，电话应用它。 火车进入隧道，
电话的链接下降到涓涓细流，每秒64KB。 工人保持全速生产词元。

如果没有流控制，每个词元仍然被发送。 字节堆积在工人和电话之间的某个地方，
当火车离开隧道时，手机必须在看到当前文本之前处理积压的旧词元。
它不仅是缓慢的：它显示的是几分钟的时间，没有任何东西告诉它。

本说明解释了什么保持手机电流，为什么明显的答案（让传输推回）失败，以及
设计阿斯特拉和寓言在测量后收敛。

## 要知道的六件事

:::findings
1. **运输背压到达太晚。**内核和Agent的缓冲区在WebSocket之前占用兆字节
   报告任何缓冲的东西;手机看到状态4到10秒。
2. **确认保持状态新鲜。**接收应用程序承认每个消息;最多两个是在
   飞行;最新的状态是在相同的64KB/s链接上0.0秒。
3. **计数消息，而不是字节。**每条消息都包含自上次确认以来堆积的所有内容，因此
   吞吐量自行适应链路。
4. **合并ops第一，快照最后。**2,000合并词元追加成本26KB，逐个发送46KB;
   具有500KB历史记录的成员将花费508KB。
5. **呼叫需要自己的窗口。**一个触发100,000个呼叫的标签将另一个客户的p95推到345毫秒；
   64受到呼叫者的尊重它停留在0.66ms，洪水在越野车标签中等待。
6. **没有拒绝太多**（决定K16）：额外的状态被合并，额外的呼叫等待。
:::

## 贯穿始终的单词

A**链接**连接两台主机。 **提供者**拥有一个对象并发送其状态;**消费者**持有一个
参考它。 A**hold**是链接上的一个引用，具有自己的**ops**流（Delta的更改）。 A
**快照**是持有的整个状态。 一个**确认**（`ack`）是消费者在它之后发送的一个小消息
应用了状态消息。 **在飞行中**表示已发送且尚未确认。 **合并**意味着合并
等待被发送。 A**relay**是中间的主机（worker和tab之间的服务器）。

# 字节隐藏的地方{#hidden lede="Why the sender cannot see a slow phone."}

节点中的WebSocket报告`bufferedAmount`：库仍然保留的字节。 它看起来像完美的信号：停止
增长时发送。 实验说，否则。

:::sequence animate | A flood of state messages to a slow phone through a proxy. The sender's buffer stays small; the kernel's and the proxy's do not.
actor worker "worker" "commits tokens" accent
actor ws "server WebSocket" "bufferedAmount"
actor kernel "kernel + proxy buffers" muted
actor phone "phone" "64 KB/s" blue
worker -> ws: token 1 … token 9,000
ws -> kernel: written at once (bufferedAmount stays near 0)
kernel -> phone: drains at 64 KB/s
note kernel: megabytes waiting
worker -> ws: token 9,001 (the newest)
ws -> kernel: queued behind everything
kernel --> phone: arrives seconds later
:::

| 洪水,~9,800×128B每秒,64KB/s链接 | 发送者内存 | 电话看到的最新状态 |
| --- | --- | --- |
| 无流量控制 | 7.0MB在WebSocket中排队，堆+18.5MB | 9.4岁 |
| cap `bufferedAmount`在64KiB，合并挂起状态 | +0.46MB | **仍然是9.4岁** |
| 上限为1mb(寓言的重播) | 小 | 3.8秒，增长到10.4秒 |
| 在飞行中最多1到4个已确认的消息，合并挂起状态 | +0.4MB | **0.0 s** |

传输的背压保护发送方的内存，但新鲜度取决于发送方看不到的缓冲区:
操作系统的套接字缓冲区，自动调整到数百千字节，每个Agent在路上。 一个正常的
流式回复（每秒50个词元，每个23字节）从不填充它们；突发或隧道会填充它们。 只有接收
应用程序知道它应用了什么。

# 确认消息{#acks lede="A window of two messages in flight, and why it adapts to any link."}

规则：一个提供者在每个链接的飞行中最多有**K=2**状态消息。 消费者发送`ack`（三个字节在
二进制编解码器）后，它应用了一个。 当两个正在飞行时，新的提交不会产生消息;他们的ops等待,
每次保留合并，一旦`ack`到达，在下一条消息中退出。

:::steps | Two messages in flight on a slow link
+++ Fast link
Commits 1, 2, 3 each become a message; each is acknowledged before the next commit. Nothing waits: the window never
fills, so a normal stream behaves exactly as without flow control.
+++ The link slows
Messages 1 and 2 are in flight. Commits 3 to 400 arrive; their ops are folded into the pending queue of each member
they touch (chapter III). Memory: the net change, not the history; at most 10,000 ops per member.
+++ An ack arrives
`ack` for message 1. The provider sends message 3, carrying the folded ops of commits 3 to 400, encoded once.
The phone applies them as one batch and shows the newest text.
+++ Self-clocking
The slower the link, the more each message carries; the faster, the smaller and more frequent. Nobody measures
bandwidth: the acknowledgements pace the sender.
:::

:::raw
<div id="fc-sim" style="font-family: var(--sans, system-ui); margin: 1.5rem 0; padding: 1rem; border: 1px solid #d8d2c6; border-radius: 6px; background: #fbf9f4;">
  <div style="display:flex; gap:1rem; flex-wrap:wrap; align-items:center; font-size:0.9rem;">
    <label>Link <input id="fc-rate" type="range" min="2" max="60" value="8"> <span id="fc-rate-v"></span> msgs/s</label>
    <label>Commits <input id="fc-prod" type="range" min="5" max="120" value="60"> <span id="fc-prod-v"></span> /s</label>
    <button id="fc-reset" style="font:inherit; padding:0.2rem 0.6rem;">Restart</button>
  </div>
  <canvas id="fc-canvas" width="640" height="220" style="width:100%; max-width:640px; display:block; margin-top:0.8rem;"></canvas>
  <div id="fc-stats" style="font-size:0.85rem; margin-top:0.4rem; color:#444;"></div>
</div>
<script>
(() => {
  const c = document.getElementById("fc-canvas"), g = c.getContext("2d");
  const rate = document.getElementById("fc-rate"), prod = document.getElementById("fc-prod");
  const rv = document.getElementById("fc-rate-v"), pv = document.getElementById("fc-prod-v");
  const stats = document.getElementById("fc-stats");
  let s;
  function reset() {
    s = { t: 0, commit: 0, naive: { queue: [], shown: 0, sent: 0 }, ack: { inflight: [], pending: 0, shown: 0, sent: 0, merged: 0 } };
  }
  function step(dt) {
    const r = +rate.value, p = +prod.value; rv.textContent = r; pv.textContent = p;
    s.t += dt;
    const commits = Math.floor((s.t) * p) - s.commit;
    for (let i = 0; i < commits; i++) {
      s.commit++;
      s.naive.queue.push(s.commit);
      s.ack.pending = s.commit;
    }
    // link capacity: r messages per second, shared model: each delivers one message per 1/r s
    s.naive.budget = (s.naive.budget || 0) + dt * r;
    while (s.naive.budget >= 1 && s.naive.queue.length) { s.naive.budget -= 1; s.naive.shown = s.naive.queue.shift(); s.naive.sent++; }
    s.ack.budget = (s.ack.budget || 0) + dt * r;
    while (s.ack.budget >= 1 && s.ack.inflight.length) { s.ack.budget -= 1; s.ack.shown = s.ack.inflight.shift(); }
    while (s.ack.inflight.length < 2 && s.ack.pending > (s.ack.inflight.at(-1) ?? s.ack.shown)) {
      s.ack.merged += s.ack.pending - (s.ack.inflight.at(-1) ?? s.ack.shown) - 1;
      s.ack.inflight.push(s.ack.pending); s.ack.sent++;
    }
  }
  function lane(y, label, queue, shown, color) {
    g.fillStyle = "#222"; g.font = "13px system-ui"; g.fillText(label, 8, y - 26);
    g.fillStyle = "#e9e3d6"; g.fillRect(8, y - 18, 520, 26);
    const n = Math.min(queue, 130);
    g.fillStyle = color;
    for (let i = 0; i < n; i++) g.fillRect(10 + i * 4, y - 15, 3, 20);
    g.fillStyle = "#222"; g.fillText(`waiting: ${queue}`, 540, y);
    const age = s.commit - shown;
    g.fillText(`phone shows commit ${shown}, ${age} behind`, 8, y + 28);
  }
  function draw() {
    g.clearRect(0, 0, c.width, c.height);
    lane(48, "No flow control: every commit is sent and queued", s.naive.queue.length, s.naive.shown, "#b5523b");
    lane(150, "Acknowledged window (K = 2), pending ops merged", s.ack.inflight.length, s.ack.shown, "#3b6fb5");
    stats.textContent = `newest commit ${s.commit} · window: ${s.ack.sent} messages carried ${s.commit} commits (${s.ack.merged} merged)`;
  }
  let last = performance.now();
  function frame(now) { step(Math.min((now - last) / 1000, 0.1)); last = now; draw(); requestAnimationFrame(frame); }
  document.getElementById("fc-reset").onclick = reset;
  reset(); requestAnimationFrame(frame);
})();
</script>
:::

上面的模拟在微型中显示了相同的效果。 将链接拖到提交率以下：上层通道的队列
没有限制地增长，手机每秒都落后一步；下车道永远不会有两条以上的信息
等待，而手机最多是一个消息后面。

# 折叠积压{#merge lede="What a waiting hold keeps while the window is full, and why it never measures sizes."}

当消息在飞行时，每个持有成员将新提交的操作保存在一个**挂起的队列中**和**折叠**它们:
一个新的op在安全的情况下合并到同一路径上的最后一个挂起的op中，所以积压保持净变化，而不是
的历史。 当确认释放插槽时，队列将被编码为一条消息。

| 最后一个悬而未决的op | 新op | 保存着 |
| --- | --- | --- |
| `a text "Hel"` | `a text "lo"` | 一个`a text "Hello"` |
| `s count 41`或附加 | `s count 42` | `s`：它复盖了以前的东西 |
| 任何东西 | `r value` | 只有`r`：一个替代品使一切都变得毫无意义 |
| 索引中路径上的任何内容 | 一个结构op（对象的`p`，`m`，`d`，`t`，`s`） | 追加；索引被清除 |

合并伙伴是通过一个**叶索引**找到的：从路径到最后一个挂起的追加或基元集的映射
那条路。 在不同的路径上下班，所以一个新的op可能合并到一个早期的op中，而不仅仅是它的
邻居;在两个词元之间更改的状态字段不再阻止回复折叠。 任何结构性操作
清除索引，因为拼接后`entries[7]`可能会命名另一个条目。 队列保留了过去10,000个待处理的操作
只有"用当前值替换"，然后在消费者保持缓慢的情况下不花钱。

**为什么没有大小规则。**第一个想法是在合并的ops超过成员后发送快照。 评论者
在真实的p2数据上测量它，它失败了三种方式："快照字节加上发送的op字节"是没有绑定的（一个内部路径
让一个值比它的ops增长得更快：5404b的快照在832b的ops之后），它的漂移太高了1254倍。
流失，并且确切的大小需要值的每个节点上的大小。 仅折叠就在一个确切的10%以内
甲骨文，根本没有测量。

| 60秒失速，所有工作负载 | 未压缩 | 压缩后的 |
| --- | --- | --- |
| 合并行动，不折叠 | 466KB | 166KB |
| 相邻折叠 | 399KB | 147KB |
| 叶指数(决定) | 372KB | 145KB |
| 精确的oracle（不可构建） | 335KB | 136KB |

**每个缓慢的消费者都有一个队列。**同一个队列服务于Chord的共享watch句柄：一个侦听器仍然忙于
最后一帧获取同时提交的提交作为一个调用与最新的值和折叠的操作，而不是
今天的"100帧后，更换一切"。 一个听众花了一秒钟，一个对话视图的watch就消失了
从402个电话和17.9mb的ops到312个电话和257kb. Durable的事件流保持一个自己的队列，因为
事件不是状态：折叠会丢弃它们。

:::raw
<p>Animation of the fold: <a href="https://radius.earendil.com/artifact/01m5nc9s24e9kscppen2fxgwye">How folding works</a>.</p>
:::

# 调用获取自己的窗口{#calls lede="Why acknowledged state does not protect against a call flood."}

调用很小，提供者在完成之前什么都不承认，所以状态上的一个字节或消息窗口说
没有多少处理程序运行。 有bug的标签:

```ts
for (const note of notes) ref.add(note, ctx);   // 100,000 calls, none awaited
```

| 100,000个呼叫，等待10毫秒的处理程序 | 完成于 | 提供程序内存 | 另一个客户的p95往返 |
| --- | --- | --- | --- |
| 没有限制 | 0.66 s | +56.5MB,43,824正在运行 | 129毫秒(345毫秒与琐碎的处理程序) |
| 提供方信号量为64 | 15.9 s | +42.5MB，96,736在提供商上排队 | 0.38毫秒 |
| 64的呼叫方侧窗口 | 17.1 s | **+4MB，提供商上没有任何排队** | 0.66毫秒 |
| 处理程序执行10毫秒的CPU工作 |  |  | 阻塞约1秒，有或没有限制 |

提供者的`hello`宣布每个源的调用窗口**N**（默认为256）（第VI章）。 消费者保持
它自己的呼叫的多数N未应答每个链路;进一步呼叫等待在链路的呼叫队列，按顺序。 没有任何东西被拒绝（K16）;发送的对等体
超过N是协议错误。 洪水在导致它的选项卡中等待。 Cpu繁重的处理程序阻塞事件循环
无论窗口是什么：这仍然是处理程序作者的责任。

# 继电器{#relays lede="One link to a worker carries many tabs. Decided: flow control per origin."}

服务器通过一个链接将每个选项卡的持有中继到会话的worker。 应用已确认窗口的三种方法
在那一跳被认为是:

:::flow wide animate | (a) End-to-end acknowledgements: the server acknowledges the worker only after the tab did.
row "Worker" accent
box w "worker" "K = 2 per link"
row "Server" muted
box s "server" "acks upstream after downstream"
row "Tabs" blue
box fast "fast tab" "desktop"
box slow "slow tab" "phone in a tunnel" dashed
arrow w -> s "state"
arrow s -> fast "state"
arrow s -> slow "state, slow"
arrow slow -> s "ack (late)" dashed
arrow s -> w "ack only when every tab acked" accent
note "Simplest, but the slow phone holds the worker's one window, so the fast tab's updates arrive in coarser, later batches too."
:::

:::flow wide animate | (b) Acknowledgements per hop: the server acknowledges at once and resets a slow tab.
row "Worker" accent
box w2 "worker" "K = 2 per link"
row "Server" muted
box s2 "server" "acks at once; window per tab"
row "Tabs" blue
box fast2 "fast tab" "desktop"
box slow2 "slow tab" "phone in a tunnel" dashed
arrow w2 -> s2 "state"
arrow s2 -> w2 "ack at once" accent
arrow s2 -> fast2 "state, current"
arrow s2 -> slow2 "window full: its parts dropped" dashed
arrow s2 -> w2 "reset: fresh snapshots" accent
note "The server cannot fold opaque parts, so it drops them and asks for snapshots. Built and measured in slice 4a: a 1 s stall cost three full snapshots (~1.5 MiB) and ~24 s to catch up under streaming."
:::

:::flow wide animate | (c) Flow control per origin (decided 2026-10-24): the worker keeps a window per tab; the relay only forwards.
row "Worker" accent
box w3 "worker" "K = 2 per (link, origin)"
row "Server" muted
box s3 "server" "forwards; FIFO of senders"
row "Tabs" blue
box fast3 "fast tab" "origin 1"
box slow3 "slow tab" "origin 2, in a tunnel" dashed
arrow w3 -> s3 "state @1, state @2"
arrow s3 -> fast3 "state, current"
arrow s3 -> slow3 "state, slow" dashed
arrow slow3 -> s3 "ack (late)" dashed
arrow s3 -> w3 "ack @2 when the tab acked" accent
note "The relay numbers each tab (an origin) and forwards at once; each tab's ack goes back to the worker that sent the message. The worker folds the slow tab's commits in that origin's pending queues, exactly as for a direct tab; the fast tab is another origin with its own window."
:::

如何(c)工作:

-**起源。**中继给每个下游链路一个号码，从不重复使用；上游的每个消息都携带它
  （`origin`），并且工作键通过（link，origin，id）持有，调用，窗口和ack。 Id不重新编号。
-**继电器保持什么。**每中继保持其上行链路和其原始`hold`消息（路由呼叫和
  工人重新启动后再次保持）；每个标签一个FIFO，其中工人在飞行中发送每条消息，所以每个顺序
  `ack`回到正确的工人。 没有任何东西被解析，折叠，丢弃或重置。
-**电话。**N是worker的每个源；中继一次转发调用，每个选项卡都有自己的窗口。
-**一个标签离开。**其链路关闭；中继将`closed { origin }`发送给它中继到的每个worker，该worker将释放
  那个来源持有并中止了它的呼叫。
-**成本。**W worker服务的一个标签可能有2w条消息在飞行中（加上中继自己的2条）。 每个两个字节的来源
  工作者链接上的消息。

# 设计有什么变化{.epilogue lede="The converged scheme, what it replaces, and the relay decision."}

**收敛**（阿斯特拉和寓言，经过相互交叉检查的实验）：最多K=2承认状态
在飞行中的消息；挂起的操作通过叶索引折叠每个持有成员，上限为10,000；呼叫窗口N
在`hello`中宣布，呼叫者排队的额外呼叫;持有无限;大小限制保持单独的检查。

**替换**从设计（§3，§22）：字节窗口及其信用消息，快照准入和债务（R19，Q3）,
削减C12的呼叫信用会计，任何适配器积压API。 IPC和WebSocket的行为相同，因为确认
是消息。

**继电器（所有者）：**每跳确认（b）决定于2026-10-23，并建立在slice4a;基准
显示一个缓慢的标签恢复通过重置远比直接标签（24秒和三个快照后1秒停止）。
在2026-10-24上，它们被**每个来源的流量控制所取代**（c）：worker保持窗口，挂起的队列和调用
per(link,origin)，中继只转发和返回ack。 返工后测量：通过继电器的缓慢标签
赶上完全像一个直接的。 断路器未决定;心跳（15秒ping，30秒关闭）
而是建造的。

# 三围{.appendix}

| 实验 | 安装程序 | 结果 |
| --- | --- | --- |
| 正常流 | 50×23B/s至64KiB/s | 无缓冲，帧≤2毫秒 |
| 洪水，无法控制 | ~9,800 × 128 B/s, 10 s | `bufferedAmount`中的7.0MB，堆+18.5mb，最新状态9.4s旧 |
| 洪水,`bufferedAmount`≤64KiB+合并 | 同 | 堆+0.46MB，最新状态9.4s旧 |
| 洪水，1到4个acked消息+合并 | 同 | 堆+0.4MB，最新状态0.0s旧，消息减少98% |
| 客户端停止读取（环回） | 20k × 90 B/s, 15 s | 23.4MiB缓冲，RSS+121MB;1MiB以上合并：平坦 |
| 给一个忙碌的孩子IPC | 623k发送 | `send()` false from~64KB,parent+1,035MB;回调承认写入，而不是处理程序 |
| 呼叫洪水 | 10万个电话，见第四章 | 主叫方窗口：+4MB，其他客户端p95 0.66ms |
| 缓慢的标签通过继电器，（b）重置 | 64kib/s，100词元/s进入500kb视图，1s失速 | ~24秒赶上,三张完整快照(~1.5MiB) |
| 通过继电器慢标签，（c）每个原点 | 相同，1s/10s/60s档位 | 赶上后0.02 / 0.08 / 0.38 s，485B/4.1KiB/23.7KiB（与direct相同） |
