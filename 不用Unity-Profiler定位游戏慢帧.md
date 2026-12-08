每次出怪或 Boss 放技能时掉一帧，第一件事是找到它在等什么。**Revolution 可以在 Editor Play 或开发版 Player 里只采一小段帧时间，直接查看逻辑、渲染准备、等待和未归因的毫秒数。** 🔎 开着整套 Profiler 追一次普通卡顿，有时先被观察工具改变了现场。

## 🧪 先抓一轮，再选一帧

1. 从正常入口进入要查的场景，固定画质、显示尺寸、对局阶段和敌人数量。
2. 🎮 输入 GM `性能/帧归因开始 60 12 false false false`。RevMCP 用 `runtime.frame-budget.begin` 接单，分别等待 `finished=true` 和 `status=completed`。
3. 🔎 输入 `性能/帧归因结果` 查看最长帧。也可以把 `p95Frame` 填入结果命令，查看更具代表性的慢帧。P95 是绝大多数帧都能在这个耗时之内完成的位置。
4. 🧹 需要中断时，把开始回执的 `runId` 交给 `性能/帧归因取消`。每次只能有一轮采样，退出 Play、成功或取消都会停止采集。

```mermaid
flowchart LR
    A["进入真实场景"] --> B["RevFrameBudget.Begin"] --> C["预热"]
    C --> D["连续 Update 边界和已命名区段"]
    D --> E["封存短窗"] --> F["按 Unity 帧号读独占耗时"]
    D --> G["取消或退出 Play"] --> H["归还采样宿主"]
```

## 📊 两个百分比回答不同的问题

**“没有调查，没有发言权”**。逻辑占被测工作的 20%，只回答了已打点的逻辑和渲染准备之间怎么分。先看整帧里有多少是未归因的。若只覆盖整帧的 10%，另外 90% 仍需找证据。🧭

| 读数 | 看到什么 | 能据此查什么 |
| --- | --- | --- |
| 整帧逻辑、渲染准备、等待、未归因 | 同一段墙钟里的时间与占比 | 已覆盖的主要工作和下一处该补的探针 |
| `hotspots` | 逐个区段的独占毫秒数 | 按方法查模拟、网格准备、上传前汇合 |
| 原生 CPU、渲染线程、Present、GPU | 同一个原生帧戳下的引擎计时 | 哪条并行时间线需要继续查 |
| 每帧分配与窗前后托管堆 | 支持时的分配字节和托管堆大小 | 查托管分配。这一组数据不覆盖原生内存和显存 |

**CPU 主线程、渲染线程与 GPU 可以并行。** 原生帧延迟回传时单列，用原生时间戳去重。Unity 2021 LTS 的线程拆分缺测。需要核对画了什么时，在另一次诊断里取绘制事件，比较相同工作量和画面。🖼️ [Unity 的原生帧计时和支持范围](https://docs.unity3d.com/2022.3/Documentation/Manual/frame-timing-manager.html) · [Unity HDRP 对不同帧时间的定义](https://github.com/Unity-Technologies/Graphics/blob/master/Packages/com.unity.render-pipelines.high-definition/Documentation~/rendering-debugger-window-reference.md)

## 🪶 量成本也要量采样自己的成本

源框架用 `Stopwatch.GetTimestamp()` 对同步工作计时，最多采 180 帧，每帧最多 96 个区段。**空闲时没有帧采样宿主。开启时写预分配数组，关闭后才排序、汇总与序列化。** 开发构建和启用隔离自动化的普通浏览器 WebGL 正式包包含这些探针。🧪 [计时器参考实现](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Diagnostics/Stopwatch.cs)

```mermaid
sequenceDiagram
    participant M as 主线程
    participant R as 区段记录
    M->>R: 进入模拟
    M->>R: 同步进入表现准备
    Note over M,R: 时间只记给当前最内层区段
    M->>R: 退出表现准备
    M->>R: 退出模拟
    M->>R: 下一次早期 Update 封存整帧
```

**“实事求是，不可过分，过分就是错误。”** 相同场景下轮流测 `baseline=true` 和归因模式。基线保留帧边界读取，跳过区段计时。原生引擎计时与分配计数分开开关，截图在窗外完成。📏

## 🎮 验收证据

🧪 **RevGame 无尽测试局**。Windows Editor 2022.3.15f1c1、Direct3D 11、i7-12700H、Iris Xe、1920×1080。隔离种子 1101 命中正式敌潮生成入口，请求生成 768 个敌人。90 帧窗的 P50 为 18.73 ms，P95 为 47.78 ms，P99 为 169.85 ms。采样期间敌人与回合状态仍在推进。 [RevGame 实测源码版本](https://github.com/Yokino337088/RevGame/commit/3c814282a38132b14d496de5680202fd14bae887) · [Revolution 实现版本](https://github.com/Yokino337088/Revolution/commit/d6933bcda3bd888d8866665ba5eec1e543be9652)

![无尽压力局实拍，画面在采样窗关闭后获得](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/assets/frame-budget/endless.png)

🔎 第 **5443 帧**的窗口为 **147.74 ms**。逻辑 58.11 ms（整帧 39.33%），CPU 渲染准备 44.83 ms（30.35%），Job 汇合 0.0044 ms，未归因 44.79 ms（30.32%）。已测逻辑和渲染准备之间是 56.45% 与 43.55%。先看 `EndlessArena.Update` 的 41.32 ms、`EndlessService.Tick` 的 36.00 ms 和 `World.Simulate` 的 22.11 ms。Tick 的独占值已扣除模拟子区段。截图是同局第 5675 帧的留证。

🎯 这段原生窗口 90 个样本中有 90 个有效 GPU 值。CPU 主线程、渲染线程和 GPU 的 P95 分别是 18.58、11.44 和 3.35 ms。最慢的业务窗口帧 5447 有 96.33% 未归因，仍需沿引擎和等待方向继续核对。该 Editor 的主线程分配能力探测未通过，返回缺测。没有连接安卓设备。

⚔️ 远征第一章用隔离六弓箭手从正式入口开战。第 30322 帧同时读到 `BattleService.Tick` 14.92 ms 和 `BoardView.LateUpdate` 13.21 ms，两个模式均清理回大厅，采样期间运行错误为零。

🪶 固定同一暂停画面的 772 个敌人，按基线、归因、归因、基线各跑 90 帧，P95 依次为 67.40、16.41、26.28、16.89 ms。四轮均在编辑器失焦状态，波动较大，这组帧时无法给出精确探针成本。单独在 Windows .NET 8 复用了区段采样代码，每帧六次区段进入和退出，101 组对照的额外中位耗时约 **0.336 μs/帧**。180 帧循环的托管分配为 **0 字节**，数字只覆盖该机的纯托管热路径。

## 🛠️ 接到项目里的下一步

在能覆盖实际场景的大段入口加少量固定名称。逻辑同步触发画面代码时，表现作为子区段记录。🧭 已测比例较低时，先定位未归因时间，再加最小范围的探针。开发 Player 的远程调用沿现有 RevMCP 连接，驱动缺测时保留未知。 [帧归因命令与接入手册](https://github.com/Yokino337088/Revolution/blob/main/Skills/revolution-performance/references/frame-budget.md)
## 🌐 WebGL 正式网页按需测

先用已授权的 Edge 绑定正式网址，确认游戏快照显示 `isolated=true`。让画布保持可见，再按前文的 GM 或 `runtime.frame-budget` 动作测逻辑、画面准备和等待。隐藏再恢复会让本轮窗口作废，后台标签仍可做功能断言。

需要浏览器绘制间隔时，另起一次 `web.frames.start` / `web.frames.stop`。更新 Revolution Edge 后可传 `measureGpu: true`，支持扩展的 WebGL 2 驱动会异步返回 Unity 回调提交的 GPU 指令用时。缺测保留空值，C# 区段、GPU 指令和浏览器合成的时间各有口径。用 `web.frames.cancel` 清理中断的采样。[框架接入提交](https://github.com/Yokino337088/Revolution/commit/137e9c097ce1f11ad7dea7d748ed1d011a474991)
