[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ Editor 跑得顺，只说明编辑器这次跑得顺。要交独立包上的性能答卷，就让玩家将来要启动的那个进程上场。

**测哪个包，就先认哪个包的身份。少一项条件，平均数也站不住。**

📖 毛泽东在《党委会的工作方法》写道“胸中有‘数’”。用同口径数据交代情况。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ 把构建、会话身份、业务负载和帧采样各自验证。IL2CPP 是 Unity 把脚本编成原生程序的后端。性能验收测试包可以使用非 Development 配置，明确打开自动化和帧时统计，正式发行关掉诊断入口。

## 🚀 照着做一遍

1. 🎯 按项目流程准备目标平台的 AB（供游戏加载的资源包） 与场景。RevGame 的 Windows 本机诊断走项目 RevCLI。记录构建目标、Build ID 和真实构建回执。
2. 🎯 让 RevCLI 启动本次独立 Player（打包后的独立游戏程序），RevMCP 绑定本次返回的 runtimeEndpoint。先发现能力，再查 runtime.identity 和 game.performance.state。
3. 🎯 用实际支持的动作准备固定负载并等到就绪，再采样。结束后读取同一采样编号的帧数和 p95，确认清理并停止本次进程。

## 🧩 RevGame 的实际代码

🔎 RevGame 在允许诊断的构建分支登记常驻监看和独立性能会话。以下是该条件分支内部的四行装配。 片段来自固定版本的源码，行上方是说明。

```csharp
// 把性能监视器的寿命交给启动宿主。
RevServices.Register<RevGame.Automation.GamePerformanceMonitor, RevGame.Automation.GamePerformanceMonitor>(owner: this);
// 立刻实例化，挂上监看所需入口。
RevServices.GetRequired<RevGame.Automation.GamePerformanceMonitor>();
// 另登记独立负载和验收会话。
RevServices.Register<RevGame.Automation.GamePlayerPerformanceSession, RevGame.Automation.GamePlayerPerformanceSession>(owner: this);
// 在首个自动化请求前准备好会话对象。
RevServices.GetRequired<RevGame.Automation.GamePlayerPerformanceSession>();
```

[GameBootstrap.cs · 第 147–150 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Bootstrap/Startup/GameBootstrap.cs#L147-L150)

## 🧪 把结果拿回来

✅ 报告写明构建、分辨率、焦点、负载和预热。p95 表示约 95% 的整帧耗时处在这条线以内。没有有效 GPU 样本时记为缺样。本文的构建示例适用于 Windows 独立 Player。

📚 [RevGame 独立性能会话源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Automation/Diagnostics/GamePlayerPerformanceSession.cs) · [RevMCP 使用说明](https://github.com/Yokino337088/Revolution/wiki/RevMCP%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

📚 操作细节与既有验证见工程原文。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/%E7%8B%AC%E7%AB%8BPlayer%E6%9E%84%E5%BB%BA%E4%B8%8E%E6%80%A7%E8%83%BD%E8%87%AA%E5%8A%A8%E5%8C%96.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/%E7%8B%AC%E7%AB%8BPlayer%E6%9E%84%E5%BB%BA%E4%B8%8E%E6%80%A7%E8%83%BD%E8%87%AA%E5%8A%A8%E5%8C%96.md)
