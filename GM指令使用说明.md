[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 功能开发完了，验收却要靠手点十个按钮找现场。命令若直接改结果，看起来很快，反而连业务能不能跑都不知道。

**GM 负责把用例送到真入口。业务结果要由真实流程交回来。**

📖 借《实践论》的办法看这一步。先跑真实流程，再用可重复的验证收束结论。 [篇目与出处](https://news.12371.cn/2013/12/19/ARTI1387444613103395.shtml)

## 🧭 为什么这样设计

🛠️ RevGM 提供名称、参数和开发态使用方式。命令从检查输入开始，调用同一个游戏服务或测试接口，再给出实际结果。

## 🚀 照着做一遍

1. 🎯 先定义可观测的用例、合法输入和退出后的状态。用已有真实接口覆盖。
2. 🎯 用 RevGM.Register 登记完整命令名与参数。高副作用按项目实际确认机制处理。
3. 🎯 人工用开发 GM 面板，自动化先 RevMCP 查实际登记再调用同名命令，最后用状态断言和清理闭环。

## 🧩 RevGame 的实际代码

🔎 决斗开发指令调用现成的业务处理方法，另外用运行时动作提供结构化测试入口。 片段来自固定版本的源码，行上方是说明。

```csharp
// 重开电脑决斗走已登记的测试入口。
RevGM.Register(ComputerDuelGm, "从大厅或本地人机棋局重开测试局，构造劣势后挑战电脑", _ => BeginComputerDuel());
// 免伤命令传一个整数给真实处理函数。
RevGM.Register("围棋对战/决斗双方无敌", "本地人机决斗专用。1 双方免伤，0 恢复伤害", SetDuelNoDamage, RevGMArg.Int("开关", 1));
// 声明本地人机局的敌方 AI 暂停测试与回收规则。
RevGM.Register("围棋对战/暂停决斗敌人AI", "本地人机决斗专用。1 暂停白方主动操作，0 恢复，离场自动复位",
    // 把开关参数交给对应的处理函数。
    SetDuelComputerAiPaused, RevGMArg.Int("开关", 1));
// 另给自动化登记实际进入人机对局的动作。
RevRuntimeAutomation.Register("pvp.duel-enter-computer", "经正式 GameFlow 直接打开围棋人机棋盘",
    // 调用正式 GameFlow 入口并返回业务结果与错误。
    Empty, _ => Result(Flow.EnterPvp("Computer"), Flow.LastError), owner: Owner);
```

[PvpAutomation.Duel.cs · 第 60–65 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Bootstrap/Diagnostics/Pvp/PvpAutomation.Duel.cs#L60-L65)

## 🧪 把结果拿回来

✅ 在隔离人机局查询命令真实登记。测试开关和恢复，确认离开局面后的业务状态回到预期。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/GM%E6%8C%87%E4%BB%A4/GM%E6%8C%87%E4%BB%A4%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/GM%E6%8C%87%E4%BB%A4/GM%E6%8C%87%E4%BB%A4%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
