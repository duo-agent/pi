# Slice7a:依赖模型(spec)

状态：**准备建造**（所有者，2026-10-29：模型决定，"只建造这个"）。 切片7被分割：7a构建
存在的依赖关系模型（每个主机，链接，路由，中继一个`load`）;7b在其之上构建重新加载和推出
（删除，删除版本，安装，自己的代码重新加载，加载器D）。

编写代码前请先阅读全文：`dependencies/model.md`（模型已决定；其节号如下所示
M§),`design.md`,`decisions.md`(2026-10-28/29的条目:"没有客户端提供程序","每个远程类型声明其
放置"，"`hostAddress`而不是`placement`"，"只有具有地址的主机服务于远程类型"，"Getters等待
通过`waiting`","Cycles across hosts:no probe,a diagnostic","the dependency model is decided"),`slices.md`
（切片7的结转：除非在这里命名，否则7a不取任何一个；7b取其余部分），解释者
用于场景的`dependencies/book.md`（它的目录是测试材料）。

## 1. 请求和未绑定索引（M§1）

- 每个引用都是一个有一个持有者的请求（尝试，调用，外部代码，链接的对等体）。 它只有在它的时候才结束。
  持有人结束它;永远不会因为它的提供者丢失或不适合。
- 按地址构建目的地（`host/destination.ts`，slice7a的前身commit `5ec241882`）。 添加：版本
  只检查选定的提供者（没有`#assertRoute`比较与
  consumer's host);此处未提供服务的本地类型不再是对`self.get`/`host.hold`/getters的抛出，而是未绑定的
  请求。
-**发布门：**在主机第一次访问之前向该主机提出的请求或到达其链接的保留
  发布未放置：`loading`，由发布放置。 `pendingLoad`不再盖茨`Hold.start`或
  `#hold`超出发布（它结束启动死锁：Sol的探针`/tmp/dep-graph-sol-barrier.log`成为一个
  用假计时器通过的回归测试从未推进）。
-**未绑定原因**（M§1的表）：`unpublished`（加载），`not_served`和`version`（`failed { waiting }`）,
  注册中心的`compose`(`failed { waiting }`)、路径上的`no_link`(加载)；`authorize`拒绝或无效的params
  留`broken`，从不索引。 按名称索引每个主机（本地请求；通过链接到达的拒绝持有，保留为
  `remote/hold.ts`中的今日拒绝状态）；请求结束时移除的条目（release，call settled，getter gived
  向上，`closed { origin }`，链接关闭，撤销）。 GC测试。

## 2. 国家(M§2)

- `FailureCause`增益`{ kind: "waiting"; error }`（无`retryAt`）。 电线的`failed`原因模式携带它;
  固定列表及其测试变化;`PROTOCOL_VERSION`保持1。
- M§2的表的映射：`loading`用于激活，未发布，无链接（和`installing`，7b）;`failed
  { waiting }`for not served,version,compose,and a dependent which dependency failed.
- 远程拒绝未送达/版本是`failed { waiting }`而不是`broken`;提供者保留拒绝
  持有（今天这样做），消费者永远不会自己重试（没有退避）。

## 3. 停放的尝试（M§3）

- 订单：工厂，坚持单例水化（如今天），提出的要求；尝试是*****而任何
  依赖（`self.get`本地或远程，`self.registry`，键控引脚）不是活的和水合的。 `self.follow`不是一个
  依赖（它的附加是一个自己的步骤）。
- 它显示了什么：`loading`而阻滞剂只有`loading`;`failed { waiting, "waiting for X: <cause>" }`（最近
  阻止程序加上根本原因，500个字符规则）失败时；`broken`失败时`invalid/cycle`（离环）
  家属）或结束。
-**停放时没有计时器：**没有依赖期限，没有依赖失败的身份退避；
  `readyTimeout`截止日期在停放时暂停（因为急切的迁移暂停它），并在预算剩余的情况下恢复。 该
  身份退避仅针对对象自身的`transient`失败。
-**依赖检查是边界：**一旦所有都是活的，自己的步骤运行（本地，跟随），成员
  在截止日期下检查，派生）；之后离开`live`的依赖项被视为活后（R18）：
  尝试继续。
-**唤醒依赖项的每个状态更改**（live，loading，failed，按值比较的新原因，ended）:
  重新评估对象显示的内容，当所有都是活的时候离开停车；在停车的时候不要重新运行工厂；合并
  在导致它们的批处理之后的每个对象；记住在自己的步骤或拆卸过程中的更改。
-**重试传递：**`failed { waiting }`对象上的`ref.retry()`重试其`broken`和`transient`阻止程序。
  通过跳（现有的`retry`消息），每个操作一次（一个id dedupes钻石）；`waiting`阻塞器传递它。
  停放`waiting`时的`retryOn`值调用不执行任何操作。

## 4. 唤醒(M§4)

两个事件：目标更改状态（绑定到它的请求及其依赖项）；名称在主机上可用
（在7a中：`load`的出版物服务类型和注册表，注册表的值在一个版本中可用）：
unbound requests indexed under it,and refused holds,它重新运行它们的启动并发送`loading`,然后`bound`或
`failed`。 没有新的消息类型。

## 5. 启动(M§6)

- `load`运行设置，以一个批次发布它们（类型，服务和组合一次的注册表，贡献）,
  在该批次之后唤醒，然后激活主机生存期对象。
-**障碍，决定（a）：**`load`在负载的每个主机生存期对象都有第一个结果时解析:
  活的，由于自己的原因而失败的，或者没有拦截器的情况下停放，这是一个本地对象，仍然没有第一个结果
  （`local`=在这个主机上执行，键控引脚仍然加载在这里包括）。 每个对象一个`firstOutcome`信号,
  与依赖者等待的准备情况分开；计数一次；队列的一个对象，在第一个对象之前结束
  结果结算为结束；`host.close`结算等待的`load`。

## 6. Getters，hold，calls（M§8，决定"Getters通过`waiting`等待"）

- `host.hold`一次返回一个引用;只有无效的params抛出（也在`load`之前）;缺少本地类型给出
  `loading`发表前，`failed { waiting }`发表后，`load`前后一致。
- `host.get`,`ctx.get`,`host.registry`:resolve when live;等待通过`loading`,`failed { transient }`和
  `failed { waiting }`直到他们的`readyTimeout`，然后拒绝与最后一个原因和释放;拒绝一次只在
  `failed { broken }`。
- 呼叫：停放在`loading`（今天有界）;在`failed`上立即拒绝;永远不要怨恨。

## 7. 登记处(M§9)

读者的请求：在R被服务时绑定，并且在其版本中有一个可用的值；否则解除绑定`not_served`,
`version`（S2的更新或未映射的阅读器：`waiting`，而不是`broken`）或`compose`（首先编写或版本映射
抛），`loading`出版前。 每次转换到可用时都会被唤醒（`#valued`的锁存器去）。 最后的好
只有当它所产生的每个贡献仍在表中时，价值才会被保留（决定5）：当一个离开时,
最后一个好的值被删除，`.value`抛出，直到`compose`成功。

## 8. 保活、撤销、循环(M§7,M§10)

- 通过链接的请求在`host.activity.references`中计数一次，从到达到结束，绑定或未绑定;
  `host.references`仅列出绑定的引用。
- 撤销在每一跳结束已撤销的主体（绑定和未绑定）的请求。
- `gone`仅用于撤销（关闭提供程序主机不发送任何信息，就像今天一样）。
-**循环：**在一台主机上的`self.get`行走，也通过停放的尝试；激活链跨主机为
  今天。 删除依赖期限（无回退）。 添加`HostError` `parked_long { object, waitingFor, since }`:
  每个停车集一次，当一个尝试在一个远程尝试上停放超过其`readyTimeout`的时间。
  本身只有`loading`。 指南（主机自述）陈述了M§7的四个创作规则。

## 9. 不在7a(7b)

类型的删除和重新服务（`Binding`的本地重新绑定，绑定上的`failed`保持解除绑定，窗口
插槽），一个丢弃的接受版本，`installing`和安装结束，自己的代码重新加载和停放的尝试切换,
pure swaps parking（决定4），rollout，loader D.7a的代码必须使这些路径成为可能，而不是构建它们。

## 10. 测试及成本

- 每个机制一个`describe`;`dependencies/book.md`中的四个目录（第十四章-第十七章）是场景列表:
  7a的范围到达的每一行都成为一个测试（内存链接；继电器；假计时器，其中一个测试证明没有计时器
  运行）。 必须包括：没有`readyTimeout`的启动死锁;在发布之前保持放置在这里，而不是通过
  父级；`self.get`、`host.hold`、`host.get`上缺少的本地类型（等待，然后拒绝原因）；
  远程拒绝在提供商的后期`load`发布时保留并重新运行;跨主机的停放三级链
  按顺序唤醒；唤醒每个状态变化并更新原因；重试通过钻石传递一次；
  barrier的第一结果规则（CodeMode→Harness等待；远程拦截器结束传递）；队列对象结束
  在结果之前；注册管理机构的等待读者，在提供者到达后醒来，在贡献时最后一笔收益下降
  叶；保活计数未绑定持有；撤销未绑定持有；`parked_long`报告一次；GC测试
  索引和从顶部释放的停放链。
- 基准（"性能和内存栏"的栏）：调用、激活流失、监视派生、链接
  头部，固定，交替，在相同长度的路径上的头部副本;导致`benchmarks.md`。
- 示例：`31-parked-dependencies.ts`（缺少提供者到达;原因显示;没有计时器），`32-startup.ts`（两个
  会陷入僵局的主机）。
- Docs：将模型折叠成`design.md`(§3, §6, §7, §17, §21的7a部分）与构建相同的变化;标记
  `dependencies/model.md`为7a建造。
