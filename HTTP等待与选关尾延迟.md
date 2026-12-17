# 等待真实就绪，为什么八步只用八个工单

🎮 在 RevGame 大厅点「开始闯关」，看到六张图，再点下面的返回。写自动化时，你可能先让程序点按钮，然后每隔八十毫秒问一句「好了吗」。如果准备时间只有九十毫秒，第二次问的时候还差十毫秒，下一次观察却可能已经过了七十毫秒。碰上编辑器正在处理别的工作，问话本身还要排队。这里要解决两个问题。**谁能首先知道状态满足了？这份状态能不能作为后一步的证据？**

本篇使用 Revolution [afeb6b67](https://github.com/Yokino337088/Revolution/commit/afeb6b67c8ef2d61e7a85d7c0c1d53ea41c8369a) 的接口。测试宿主为 RevGame，Unity 2022.3.15f1c1，Windows Editor，DX11。图片均为本轮原始 1920×1080 画面。实际调用和故障注入见[业务案例](https://github.com/Yokino337088/RevGame/wiki/%E9%80%89%E5%85%B3%E6%8F%90%E9%80%9F%E4%B8%8E%E7%A7%9F%E7%BA%A6%E5%9B%9E%E6%94%B6)。涉及编辑器和 Play 的操作分别沿目标项目已有的 RevCLI 与 RevMCP 入口执行。

## 发现一次，等一次，核对每一个条件

![实际选关](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/media/ready-20261217/levels.png)

*点击进入章节页后，检查第六张卡片、背景和返回按钮。页面名称只说明流程到了哪里。*

🧩 先区分「接单」「可以操作」「我观察到了可以操作」。第一个由操作入口返回，第二个由实际游戏流程判定，第三个取决于查询什么时候到。没有第二步的强约束，客户端就可能提前操作。反复执行第三步，又会在真正可操作后留下额外等待。最靠近游戏状态的地方是游戏自己，所以把只读条件留在游戏侧，满足时交回同一份真实快照。

先对目标实例做精确的 rev_discover。查看 game.snapshot 登记的 readyWait，以及 game.wait-ready 的输入结构和只读标记。两个动作必须来自同一个注册所有者，名称不同，均不要求高危确认。目标重绑时要重新查真实目录。下面是宿主接线示意，Snapshot 与 Observe 分别由游戏实现，Empty 和 WaitSchema 是本项目校验过的参数说明。

```csharp
RevRuntimeAutomation.Register("game.snapshot", "当前状态",
    Empty, Snapshot, readOnly: true, owner: Owner);       // 单次观察，不能改变页面。
RevRuntimeAutomation.Register("game.wait-ready", "等待就绪",
    WaitSchema, Observe, readOnly: true, owner: Owner);   // 只等条件，成功返回同形数据。
RevRuntimeAutomation.BindReadyWait(
    "game.snapshot", "game.wait-ready", Owner);          // 两个入口均登记好再发布关联。
```

看[框架注册表](https://github.com/Yokino337088/Revolution/blob/afeb6b67c8ef2d61e7a85d7c0c1d53ea41c8369a/RevolutionFrameWork_Unity/Assets/Revolution/Runtime/RevAutomation/Facade/RevRuntimeAutomation.cs#L170)。绑定保存的是登记对象。即使同名动作被注销后再次注册，先前关联也不能跨代生效。等待入口必须能够独立校验参数和状态。业务的实际完成条件仍由宿主掌握，框架不会从「加载完成」几个字猜测能否操作。

## 让等待离开主动操作槽

![大厅](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/media/ready-20261217/home.png)

*这张首页来自强制断开测试客户端后。另一条连接可以确认页面位置，超时收尾仍然由原来的业务租约负责。*

⏱️ 想象一个客户端发出「等到选关页」的命令，另一个客户端准备打开选关。如果第一条命令独占了整个执行队列，第二条命令就永远排不上，最后只能靠超时结束。被动等待必须和写入命令区分。当前状态已经满足时直接读回。还没满足时，返回一个 RevRuntimeObservation，由编辑器沿原请求身份继续观察。真实写入、长操作和普通场景切换保留原来的串行规则。

[编辑器桥](https://github.com/Yokino337088/Revolution/blob/afeb6b67c8ef2d61e7a85d7c0c1d53ea41c8369a/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevAutomation/RevAutomationBridge.cs#L77) 保存最多四个被动观察。等待期间只核对必要的就绪标记。一次更新最多正常结案一个观察者，避免同时构造过多大型快照。等待超时、原游戏会话消失、离开 Play 或取消时都要给出结论并解除监听。不要在 Tick 里用 while 自旋，也不要在后台线程读 Unity 对象。主动操作依赖多帧时，观察者可能要等其交还主线程，故障验收必须包含这种先后关系。

[HTTP 接收端](https://github.com/Yokino337088/Revolution/blob/afeb6b67c8ef2d61e7a85d7c0c1d53ea41c8369a/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevAutomation/RevAutomationHttp.cs#L30) 只向主线程投递合并通知。到达额外的调度点时，检查当前是否在空闲 Play、队首任务是否仍然存在、注册表是否确认对应快照。队首是写操作时不越过去。每个游戏帧最多额外取一份符合条件的请求。上下文不可用或当前正在编译时，原来的编辑器更新入口继续负责执行。这样既减少部分排队，又不会让登记为普通业务的动作突然并发执行。

## 一份结果可以验证两次，不能冒充两个时刻

![开战前的准备界面](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/media/ready-20261217/battle.png)

*真实第一章第十回合。判断是不是 Boss 回合和当前章号可以读同一份数据。判断过了一秒后手牌有没有变化，必须重新观察。*

🔎 在 rev_run 里对无参只读快照写 `until`，只有目标路径为 `/data/ready` 且要求布尔真，才会自动走声明过的等价入口。原计划的期望值、失败中止和收尾照常执行。已经提交的观察入口失败后不再换成另一条命令重试。需要测旧路径就显式设成 poll。旧项目没有配套动作时，指定间隔继续生效，未指定间隔则从四十毫秒开始退避。状态、进度或目标值发生变化后缩短等待。这个办法适合旧版本兼容，无法替代真正的业务判定。

下面是只读计划的片段，放入已注册的 rev_run 的 plan 参数中。第一步等待并检查首页，第二步明确选择复核同一份证据。最后一步重新读取现场，不能复用测试前的结果。

```json
{
  "steps": [
    {"id":"arrived","target":"game","action":"game.snapshot",
     "until":{"path":"/data/ready","equals":true,"timeoutSeconds":18},
     "expect":[{"path":"/data/screen","equals":"Home"}]},
    {"id":"same","target":"game","action":"game.snapshot","reuse":"arrived",
     "expect":[{"path":"/data/menuReady","equals":true}]}
  ],
  "finally":[{"target":"game","action":"game.snapshot"}]
}
```

看[计划预检与执行](https://github.com/Yokino337088/Revolution/blob/afeb6b67c8ef2d61e7a85d7c0c1d53ea41c8369a/Revolution.RevMCP/revmcp/workflow.py#L8)。reuse 必须指向紧邻的同名无参只读业务步骤，禁止跨写入、跨网页绑定、跨清理阶段复用。新断言失败时保留原步骤的成功结果。回执中的 reusedFrom 和零次轮询告诉读者它没有重新问游戏。需要确定动画是否继续、倒计时是否推进、页面关闭后是否释放，都要保留第二次真实读取。

## 怎样确认减少的真是等待

![真实对战入口](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/media/ready-20261217/pvp.png)

*真实资源包的入口检查覆盖候选页面加载失败、快速切换和作用域退出。界面截图配合实际票据使用。*

**“没有调查，没有发言权”**。先固定界面、执行顺序、次数、进程和画面设置，保存脚本域与目录是否变化。对 rev_run 在 plan 同级传 timing 为真。submitCount 是送出的工单次数，pollCount 是查同一工单的次数，ackCount 是确认领取的次数。一次等待不一定只发生一次网络读写，长等待仍可能要取回原结果。活动记录和首次能力发现的请求要分别说明。不要把终态确认当成可以随便扔掉的冗余请求，断线时还需要用它区分哪些结果已经被消费。

本次标准计划仍包含八步真实观察与操作，未用 reuse 压低基准。修前一百次平均二十二个请求，候选一百次平均十六个请求。每条结果仍单独确认。额外做了故意失败的断言、取消、客户端强杀、原回包丢弃和重新接入。**“通过实践而发现真理”**。故障测试要观察真实提交次数和收尾状态，只打印一条「重连成功」不足以证明操作没有重复发生。用同一请求号、业务计数和最终页面三组证据核对，才能分清究竟恢复了哪次业务。

再让编辑态的 game.recovery.reload 在实际运行中触发一次重编译。先记下 Running 的请求号，重新连上后查询原号。对照本次回执，编辑器会话没有变，脚本域发生变化，完成动作和开始动作的请求号相同，系统临时目录里的领取凭据已经清理。这个试验覆盖明确声明可续接的动作。普通只读观察遇到域退出时结束，不能把它当成可重放的业务写入。

最后看在线确认。超过原本两秒的有效期，只有更新过的实时心跳仍属于同一编辑器、同一脚本域和同一目录代际，且当前没有暂停、编译或导入，才继续使用原签名。签名变化要重新发现，Unity 执行前仍按实际注册版本校验。缺少 HTTP 内存桥就修复连接，不在项目里创建工单文件。把这些条件一项项保留下来，才能在减少等待的同时让失败有据可查。
