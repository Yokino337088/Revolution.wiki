[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 点击弹窗按钮，异步加载开始了。若这时用户已经回大厅，晚到的一扇窗应该算谁的？

**开窗要有主人。窗口没装好之前，按钮和测试都得等实际状态。**

📖 借《关心群众生活，注意工作方法》的办法看这一步。把目标拆成读者能操作、能检查的步骤。 [篇目与出处](https://fuwu.12371.cn/2012/06/12/ARTI1339481015940129_8.shtml)

## 🧭 为什么这样设计

🛠️ RevUI 负责面板装配、层级和退场。业务决定打开条件与数据交接点，面板只负责显示与输入转发。异步回调回来的时候重新核对当前宿主。

## 🚀 照着做一遍

1. 🎯 先把面板与 Part 的归属想清。可以独立打开并拥有页面状态的做面板，页面内片段交给宿主。
2. 🎯 完成资源登记后，通过 RevUI.Open、OpenAsync 或已安装版本提供的开窗入口请求。
3. 🎯 在装配回调检查实例和 owner（负责停止和归还的所有者），真实就绪后才下发数据。关闭、复开和较小画幅都走生产入口验证。

## 🧩 RevGame 的实际代码

🔎 性能面板的开关把重复开窗、宿主消失和素材失败分开处理。 片段来自固定版本的源码，行上方是说明。

```csharp
// 统一入口负责显示或关闭。
public void SetVisible(bool visible)
{
    // 关闭请求走已有 UI 系统。
    if (!visible)
    {
        // 使用实际的性能面板类型关闭。
        RevUI.Close<PerformanceMonitorPanel>();
        // 关闭分支在此结束。
        return;
    }
    // 已有打开请求或宿主已回收就跳过。
    if (_opening || _disposed)
    {
        // 保护异步装配的实际归属。
        return;
    }
    // 开始采集这个面板需要的性能数据。
    RevRuntimeAutomation.EnablePerformance();
    // 防止等待期间重复打开。
    _opening = true;
    // 打开请求入队后等待 Unity 完成面板装配。
    RevUI.Open<PerformanceMonitorPanel>(panel =>
    {
        // 回调到达，结束等待标记。
        _opening = false;
        // 等待时宿主可能已离场。
        if (_disposed)
        {
            // 请求实际关闭刚完成装配的面板。
            RevUI.Close<PerformanceMonitorPanel>();
            // 不再向过期界面写值。
            return;
        }
        // 核对本次是否真正拿到面板。
        if (panel == null)
        {
            // 缺面板明确报出实际 AB 映射排查入口。
            RevLog.Error("性能面板加载失败，请检查真实AB映射", "RevGame");
            // 失败就停在错误现场。
            return;
        }
        // 装配成功再发送本次数据。
        Publish();
    });
}
```

[GamePerformanceMonitor.cs · 第 60–88 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Automation/Diagnostics/GamePerformanceMonitor.cs#L60-L88)

## 🧪 把结果拿回来

✅ 连续请求开窗并在加载期退出。确认没有重开的窗口，失败有可定位的日志，重新进场打开后有有效数据。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/UI%E7%B3%BB%E7%BB%9F/UI%E7%B3%BB%E7%BB%9F%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/UI%E7%B3%BB%E7%BB%9F/UI%E7%B3%BB%E7%BB%9F%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
