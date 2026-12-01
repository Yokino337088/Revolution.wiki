[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 棋子都收进池了，每帧推进居然还在跑。玩家眼里什么也没发生，CPU 觉得自己还在工作。

**第一次启用登记一次。每一次停用都要真的摘掉回调。**

📖 借《党委会的工作方法》的办法看这一步。同时发生的事要配合，交接时按明确节奏来。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ RevMono 把需要每帧推进的行为集中到统一入口。逻辑可明确选择 Update、LateUpdate 等相位，owner（负责停止和归还的所有者） 决定回收范围。

## 🚀 照着做一遍

1. 🎯 确定动作确实每帧要做。间歇刷新放在相应计时任务。
2. 🎯 对象启用时用 RevMono.AddUpdate(callback, owner: this) 接入帧更新。
3. 🎯 对象停用时用 RevMono.RemoveAllOf(this) 清走自己的登记，下一次启用再装配。

## 🧩 RevGame 的实际代码

🔎 棋子将推进运动和动画计时放进同一段启停生命周期。 片段来自固定版本的源码，行上方是说明。

```csharp
// 池对象重新启用时执行。
private void OnEnable()
{
    // 按现有棋子动画节拍登记缩放时间计时器。
    RevTimer.Every(tickInterval, OnTick, -1, RevTimeDomain.Scaled, this);
    // 运动表现需要跟随每帧，登记到 RevMono。
    RevMono.AddUpdate(AdvanceMove, owner: this);
}
// 停用或回池时收回所有权。
private void OnDisable()
{
    // 归还眼位表现。
    SetEyeGarrison(false);
    // 结束布阵移动。
    StopFormationMove();
    // 结束攻击脉冲。
    StopAttackPulse();
    // 结束本体表现。
    StopBodyVisual();
    // 停止自己的周期任务。
    RevTimer.CancelAllOf(this);
    // 最后摘掉自己的帧回调。
    RevMono.RemoveAllOf(this);
}
```

[PieceView.cs · 第 165–179 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Pieces/PieceView.cs#L165-L179)

## 🧪 把结果拿回来

✅ 让棋子经历出池、归还和再出池。归还后 Move 不再推进，再出池时同一帧只推进一次。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E5%85%AC%E5%85%B1Mono%E6%A8%A1%E5%9D%97/%E5%85%AC%E5%85%B1Mono%E6%A8%A1%E5%9D%97%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E5%85%AC%E5%85%B1Mono%E6%A8%A1%E5%9D%97/%E5%85%AC%E5%85%B1Mono%E6%A8%A1%E5%9D%97%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
