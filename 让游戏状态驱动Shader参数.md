🎮 **受击时让一枚棋子变亮、转场时让背景慢慢亮起来，都需要 C# 把游戏状态交给 Shader。** RevShader 把这段接线抽进框架。同一张材质可以继续分给很多对象，其中一个对象能拥有自己的颜色或进度。

## 🧩 为什么会需要这个模块

🔎 RevGame 的战斗背景会在换章时交接图片和烘焙图，在战斗中更新画面时钟与棋盘范围。剧情面板用同一种 Shader 画满屏原画，却要自己保存一份 UI 材质。Boss 等特效还有另一种常见情况。几十个对象共用材料，每个对象只有时间、颜色与形状不同。

🧹 这些代码容易重复制作参数块、忘记退订，或者回池后带着上次的颜色。于是我们把工作拆给三个实际所有者。业务负责状态，表现层负责把状态翻译成参数，RevShader 负责把一组参数交给一个明确的绘制目标并处理恢复。

## 🎚️ 从一条参数开始

在 Shader 的属性里找到名字，例如 `_Cutoff`。在对象启用时绑定、值变时提交、停用时归还。

```csharp
// 字段里缓存编号，下面三步放进已有视图的相应生命周期。
private static readonly int CutoffId = RevShader.Id("_Cutoff");

var shader = RevShader.Bind(renderer);
shader.Parameters.SetFloat(CutoffId, 0.4f);
shader.Apply();
// 对象停用或回池时调用。
shader.Dispose();
```

📣 **如果已有 RevModel（框架的只读状态视图与变更通知），可以让画面跟着模型走。** `shader.Follow(model.View, (block, value) => block.SetFloat(CutoffId, value))` 会先把当前值画出来，随后每次新状态提交才更新。已有 RevEvent 的回调也可以填参数后一次 Apply。属性号在装配时取得，模板和生产代码都能一眼看清数据流向。 [使用说明](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/着色参数/RevShader使用说明.md)

## 🛠️ 为什么有两种提交方法

| 手边的场景 | 选哪条 |
| --- | --- |
| 一个对象或一个模型联动 | `RevShader.Bind` 管原值、跟随和归还 |
| 同类特效多，或者本来就有表现帧 | 同一块 `RevShaderBlock` 填好再提交，该销毁的素材仍由项目资源租约归还 |
| UI 要改自己的材质 | `RevShader.OwnMaterial` 克隆一次，UI 解绑后归还 |

⏱️ 参数块是 Unity 绘制一个对象时可以选用的覆盖表。Unity 提交时复制表，一块缓冲可以轮流写不同对象。一个绘制槽的参数应该由同一个宿主统一写入。采用 URP 或 HDRP 时，属性块可能影响合批，需要用该管线的实际场景对照。 [架构解析](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/着色参数/RevShader架构解析.md) · [Unity 属性块](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/MaterialPropertyBlock.html)

## 🧪 自己跑一遍

在框架项目的 `RevAutomationDemo` 场景中进入开发态 Play。执行 `Shader演示/上色 0.875`，左边色块会趋向暖色，右边保留共享材质的蓝色。执行 `Shader演示/还原`，左边恢复接管前的青色。最后执行 `Shader演示/清理`。使用 RevMCP 时，可从 `demo.shader.state` 查真实 Renderer 的发布值、共享材质和复位状态。

## ✅ 实测中看见了什么

🎨 左右共用一份材质。模型从 0.25 更新到 0.875 时，只有左边变暖。以同一个值再提交一次，投影执行次数仍为 2。解除绑定后左边恢复青色。模型又提交了另一个值，画面继续保持已恢复状态。随后可以重新绑定，最终清理后两个色块都已归还。

| 跟随状态后 | 还原后 |
| --- | --- |
| ![左边变橙，右边保留蓝色](assets/revshader/charged.png) | ![左边恢复青色，右边仍是蓝色](assets/revshader/restored.png) |

🧪 测试用 Unity Windows DX11 实际画面和 Renderer 读回一起核对。输入 1.5 被拒绝，材质槽还原为原覆盖，自有材质的写入没有改到模板。两张图右色块中心像素都是 RGB (46, 102, 227)。

🛠️ 第一次把缓冲声明为一个组件字段时，实测发现 Unity 对构造期间创建原生属性块有限制。模块改为在主线程第一次实际读取或写入时创建底层块，因此可以先准备普通 C# 字段，再在启用后填写。

## 🎲 在 RevGame 中怎么用

世界背景保留项目自己的进回合通知。换章时，表现层取真实原画、UV 和动效条件，用一份 RevShaderBlock 提交。战斗中的时间和棋盘范围也用这块缓冲更新。退场时先清 Renderer 和缓冲，再归还章节资源。

剧情 RawImage 走 RevShader.OwnMaterial。它拿到当前面板专用的材质副本，关闭时先让 RawImage 解除引用，再释放副本和图片。战斗与剧情分别负责自己的参数和资源寿命。

🧪 **隔离 Play 用真实 AB 跑六章背景，260 条断言通过。** 覆盖换章、GPU 画面动态、停止动效、多画幅和退场回收。另打开第四章剧情，确认沼泽纹理与材质各持有 1 个引用。关闭预览后两项都回到 0。 [RevGame 实际接入](https://github.com/Yokino337088/RevGame/commit/083838f919faf9deec5f14318a94526a3191e2b4) · [框架源码与可运行示例](https://github.com/Yokino337088/Revolution/commit/fee92688b6a8959acf2f053a054138923c7b9163)
