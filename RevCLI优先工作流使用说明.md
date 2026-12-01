[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 改导入配置是编辑器操作，角色真实落子是 Play（Unity 编辑器里的运行模式） 业务。把两个阶段塞进一次盲发，出了错很难定位。

**先认阶段，再送命令。RevGame 编辑器走 RevCLI，Play 业务走 RevMCP。**

📖 借《矛盾论》的办法看这一步。先抓决定交付成败的那一步。 [篇目与出处](https://news.12371.cn/2017/08/29/ARTI1504001209326173.shtml)

## 🧭 为什么这样设计

🛠️ RevCLI 的效率来自把编辑器短动作落在同一个目标工程里。Play 测试使用实际注册入口、状态断言与退出清理。分工明确才能分辨请求接受、装配和真实结果。

## 🚀 照着做一遍

1. 🎯 确认目标工程和编辑态。用 RevCLI live 查询真实注册和编译状态。
2. 🎯 同一编辑器完成制作动作，核对实际写入和对应编译回执。
3. 🎯 进入 Play 后用 RevMCP 查真实接口并按项目规则调用。用真实状态判定结果。

## 🧩 RevGame 的实际代码

🔎 RevGame 背景模式动作把编辑态配置和下一次 Play 的装配分开。 片段来自固定版本的源码，行上方是说明。

```csharp
// 公开声明编辑器可发现的动作及参数。
[RevAutomationAction("game.background.mode", Keys = new[] { "enabled" }, Description = "仅在编辑态保存下次Play的资源模式，不提前初始化运行时单例")]
// 进入目标工程内的配置处理。
public static object Mode(RevAutomationRequest request)
{
    // 检查是否已经进入或即将进入 Play。
    if (EditorApplication.isPlayingOrWillChangePlaymode)
    {
        // 目标状态不对立刻给出恢复路径。
        throw new InvalidOperationException("请先完整退出Play再切换模式");
    }
    // 读取本轮的布尔参数。
    bool enabled = JsonUtility.FromJson<ModeOptions>(request.payloadJson).enabled;
    // 只保存下一次 Play 会读取的环境设置。
    EditorPrefs.SetBool("Revolution.Res.UseABInEditor", enabled);
    // 回执说明改动作用于下一次进入。
    return new BuildResult { text = "下次Play UseABInEditor=" + enabled };
}
```

[GameChapterBackgroundAutomation.cs · 第 110–122 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/Editor/RevGame/ResourceBuild/GameChapterBackgroundAutomation.cs#L110-L122)

## 🧪 把结果拿回来

✅ 编辑态设置背景资源模式后，使用隔离 Play 核对真实 AB（供游戏加载的资源包） 状态。让模式切换动作在 Play 被明确拒绝，再核对用户数据。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E4%BC%98%E5%85%88%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E4%BC%98%E5%85%88%E5%B7%A5%E4%BD%9C%E6%B5%81%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
