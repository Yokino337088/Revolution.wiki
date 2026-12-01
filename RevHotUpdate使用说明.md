[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 发布到一半，玩家已经收到新清单，却要排队等图片上传。新版本一开门，里面还有一半是空的。

**先验证一整批资源齐备，版本才能激活。**

📖 借《党委会的工作方法》的办法看这一步。同时发生的事要配合，交接时按明确节奏来。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ RevHotUpdate 用清单比较版本，下载候选内容并校验后再切换生效目录。资源加载方还用原逻辑地址。拆分下载、候选和激活阶段，坏链路可以回到可工作的版本。

## 🚀 照着做一遍

1. 🎯 按框架扩展文档配置 RevHotUpdate，先用仓库的本地 CDN 演示跑清单和资源请求。
2. 🎯 发布时先核验清单对应的全部候选包与摘要，再上传资源并最后公布清单。
3. 🎯 在目标 Player（打包后的独立游戏程序） 测首次安装、下载中断和候选坏包。验证旧版本仍能读取，激活路径只在校验成功后改变。

## 🧩 RevGame 的实际代码

🔎 RevGame 当前这条启动路径使用原生资源策略，本例用实际初始化说明扩展将来接在哪里。可运行的热更接线见下方框架示例。 片段来自固定版本的源码，行上方是说明。

```csharp
// 编辑器时读取当前项目的本地资源约定。
#if UNITY_EDITOR
// 设置已经采用的原生资源根。
RevEditorResPolicy.ResRoot = "Assets/GameRes/";
// 为 Editor 验收保持后台运行。
Application.runInBackground = true;
#endif
// 应用项目的横屏布局配置。
RevUISetting.CanvasOrientation = RevUICanvasOrientation.Landscape;
// 设置同一套设计分辨率。
RevUISetting.ReferenceResolution = UI.GameBattleLayout.DesignResolution;
// 项目要求遮罩点击不绕开结算和奖励。
RevUISetting.ClickMaskClosesTop = false;
// 通过已有统一入口初始化框架与资源策略。
RevInitialize.Initialize();
```

[GameBootstrap.cs · 第 37–47 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/Bootstrap/Startup/GameBootstrap.cs#L37-L47)

## 🧪 把结果拿回来

✅ 先跑一次完整下载，再故意中断或用损坏候选验证是否能保留可运行版本。RevGame 的资料仅作为原生 AB（供游戏加载的资源包） 基线。

📦 RevGame 的代码示例说明当前原生 AB 接线。要实跑热更，请用 [Revolution 的 RevHotUpdate 演示和本地 CDN](https://github.com/Yokino337088/Revolution/tree/fee92688b6a8959acf2f053a054138923c7b9163/RevolutionFrameWork_Unity/Assets/Revolution.Demo/RevHotUpdate.Demo)。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E7%83%AD%E6%9B%B4%E6%96%B0/RevHotUpdate%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E7%83%AD%E6%9B%B4%E6%96%B0/RevHotUpdate%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
