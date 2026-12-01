[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 测试都跑完了，临时截图和工单还堆在库里，下一个人连哪张图属于自己的用例都要猜。

**谁领结果，谁确认消费。临时证据用完就回收。**

📖 借《党委会的工作方法》的办法看这一步。互相通知，要有明确的发送者、结果和接收人。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ 正常请求优先走内存。执行端保存有期限的请求身份和回执。客户端确认领取后释放大结果，短时身份负责避免断线重试造成重复执行。旧文件通道和截图分别按各自的消费点清理。

## 🚀 照着做一遍

1. 🎯 从连好的 RevMCP 用内联计划执行，并按同一个请求身份领取结果。断线后先查原请求。
2. 🎯 看当前存储时，按项目通道用 RevCLI 查编辑器的 storage.status。要看可清理范围时用 storage.prune 的默认预览。
3. 🎯 有正式报告需求就在 rev_run 显式指定报告目录。游戏状态的恢复写进 finally，调用者自己创建的临时输入由调用者收尾。

## 🧩 RevGame 的实际代码

🔎 这是 RevGame 所带框架快照的运行时确认入口。接收端拿到终态之后，清正文、留一个已领取标记。 片段来自固定版本的源码，行上方是说明。

```csharp
// 客户端拿请求 ID 确认已经读完结果。
public bool Ack(string id)
{
    // 在同一把锁内读取和更新工单。
    lock (_gate)
    {
        // 只确认已存在且已完成的工单。
        if (!_jobs.TryGetValue(id, out Job job) || job.finishedTicks == 0) { return false; }
        // 释放回执正文，保留已确认标记并回报成功。
        job.response = null; job.acknowledged = true; return true;
    }
}
```

[RevAutomationMemoryJobs.cs · 第 83–90 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/Revolution/Runtime/RevAutomation/Core/RevAutomationMemoryJobs.cs#L83-L90)

## 🧪 把结果拿回来

✅ 保存成功及失败两类回执。确认响应领取后不再占用大 payload，仍在执行或还没过领取期限的工单仍受保护。历史 Windows 验证条件和清理范围见工程原文。

📚 操作细节与既有验证见工程原文。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E5%86%85%E5%AD%98%E9%80%9A%E9%81%93%E4%B8%8E%E7%BC%93%E5%AD%98%E4%BF%9D%E7%95%99%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E5%86%85%E5%AD%98%E9%80%9A%E9%81%93%E4%B8%8E%E7%BC%93%E5%AD%98%E4%BF%9D%E7%95%99%E8%AF%B4%E6%98%8E.md)
