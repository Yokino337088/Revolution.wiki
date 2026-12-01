[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 一轮自动测试能跑完十关，结果却留了个临时强化给下一局。运行得再勤，也抵消不了一次没收尾。

**自动化有开始就有结束。运行协议成功和玩法验收成功各有证据。**

📖 借《实践论》的办法看这一步。先跑真实流程，再用可重复的验证收束结论。 [篇目与出处](https://news.12371.cn/2013/12/19/ARTI1387444613103395.shtml)

## 🧭 为什么这样设计

🛠️ Revolution 用受控动作及计划串联真实入口。初始化、业务许可、跨帧等待、失败和清理都能独立核对。工具只做目标工程允许的操作，结果从实际游戏读。

## 🚀 照着做一遍

1. 🎯 先确认目标实例、可用动作与测试前置。编辑器和 Play（Unity 编辑器里的运行模式） 业务走各自项目工具。
2. 🎯 按用例列出真实操作和断言，在失败点取得组织好的日志和状态。
3. 🎯 在停止时清除输入、计时器、订阅与本轮测试租约。用相同状态检查两次运行之间是否独立。

## 🧩 RevGame 的实际代码

🔎 RevGame 自己的业务计划执行器在所有终止路径统一清理，不让本轮临时加成跟进下一局。 片段来自固定版本的源码，行上方是说明。

```csharp
// 把本轮观察和测试效果的清理合在一个入口。
private void StopObserving()
{
    // 释放本轮模拟输入，不在退出时补点击。
    _input.Release(false);
    // 取消这次计划持有的计时器。
    RevTimer.CancelAllOf(this);
    // 移除这次计划的事件监听。
    RevEvent.RemoveAllByOwner(this);
    // 解除 Unity 日志观察。
    Application.logMessageReceived -= OnLog;
    // 只取得当前真实战斗服务。
    var battle = RevServices.Get<IBattleService>() as BattleService;
    // 归还属于本次计划的临时强化。
    battle?.ClearAutomationBoost(this);
    // 把实际是否结束强化记录进验收结果。
    _report.boostReleased = battle != null && !battle.IsAutomationBoostActive;
}
```

[GameAutomationRunner.cs · 第 614–623 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Automation/Flow/GameAutomationRunner.cs#L614-L623)

## 🧪 把结果拿回来

✅ 运行、取消、关闭各走一次，核对完整的单轮终态和恢复结果，不把接单日志归为业务通过。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/Revolution%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/Revolution%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
