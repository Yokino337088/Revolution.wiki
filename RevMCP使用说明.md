[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ AI 发出一条指令，回了 success。玩家到底有没有进场、棋局到底有没有清掉，还得问真实游戏。

**接单是接单。只有读到目标状态，用例才能交卷。**

📖 毛泽东在《实践论》写道“实践、认识、再实践、再认识”。先跑真实流程，再用可重复的验证收束结论。 [篇目与出处](https://news.12371.cn/2013/12/19/ARTI1387444613103395.shtml)

## 🧭 为什么这样设计

🛠️ RevMCP 以发现、调用与计划为通路。发现提供当前实例登记，调用返回真实结果，计划把等待、业务断言、截图与收尾串成同一个用例。

## 🚀 照着做一遍

1. 🎯 绑定实际工程或授权的测试 Player（打包后的独立游戏程序） 端点。先用 rev_discover 查真实接口。
2. 🎯 单步用 rev_call。多步用 rev_run，将等待、期望和超时都放进计划。
3. 🎯 在 finally 走本轮合法的退出入口，确认回到干净状态。实际证据用项目原有截图路径。

## 🧩 RevGame 的实际代码

🔎 RevGame 的第一章真实 AB（供游戏加载的资源包） 计划先等大厅稳定，最后从收尾入口返回并断言首页。下面是两个真实计划片段。 片段来自固定版本的源码，行上方是说明。

```jsonc
{
  // 向真实 Play 实例发出查询。
  "target": "game",
  // 使用实际登记的无尽状态入口。
  "action": "endless.state",
  // 等业务过渡终态，最长 60 秒。
  "until": {"path": "/data/transitioning", "equals": false, "timeoutSeconds": 60},
  // 稳定后确实位于大厅才继续。
  "expect": [{"path": "/data/screen", "equals": "Home"}]
},
```

[first-chapter-delivery.json · 第 5–10 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/tools/automation/first-chapter-delivery.json#L5-L10)

```jsonc
// 主步骤失败或成功都要走这组收尾。
"finally": [
  // 调用实际返回首页的入口。
  {"target": "game", "action": "endless.home"},
  {
    // 继续向同一个 Play 实例查询。
    "target": "game",
    // 读取真实状态。
    "action": "endless.state",
    // 等过渡结束。
    "until": {"path": "/data/transitioning", "equals": false, "timeoutSeconds": 60},
    // 确实回到 Home 才认清理完成。
    "expect": [{"path": "/data/screen", "equals": "Home"}]
  }
```

[first-chapter-delivery.json · 第 68–75 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/tools/automation/first-chapter-delivery.json#L68-L75)

## 🧪 把结果拿回来

✅ 在隔离 Play（Unity 编辑器里的运行模式） 执行用例，从等待稳定首页到实际进入后退出。核对每条真实状态和最后的 Home，先区分业务拒绝与连接故障。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
