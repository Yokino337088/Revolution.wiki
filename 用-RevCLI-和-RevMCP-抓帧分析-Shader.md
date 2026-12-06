🎨 在 Unity 的 Game 视图里看见一块颜色、轮廓或透明边异常时，**先找到实际画出它的事件，再查该事件用了哪个 Pass、绑了哪张贴图、执行了什么混合与深度状态**。Revolution 可以把这些实际读数和项目 Shader 的源码行放到一份回执里。

这套入口参考 RenderDoc 的事件浏览和管线状态检查，直接读取当前 Unity Editor Play 的本地 Frame Debugger。每次调用取得当前的一帧，事件号在对应帧内有效。 [RenderDoc 事件浏览](https://github.com/baldurk/renderdoc/blob/v1.x/docs/window/event_browser.rst) · [RenderDoc 管线状态](https://github.com/baldurk/renderdoc/blob/v1.x/docs/window/pipeline_state.rst) · [Unity 2022.3 帧事件信息](https://docs.unity3d.com/2022.3/Documentation/Manual/frame-debugger-window-event-information.html)

## 🧪 从 RevCLI 走一遍

在打开的 Unity 中进入 Play，显示本地 Game 视图。打开终端，把 `$project` 指向当前工程，把 `$rev` 指向相邻的 `Revolution.RevCLI/rev.py`。

```powershell
python $rev --project $project --mode live commands --live --query ta.
python $rev --project $project --mode live --confirm ta frame-events --set limit=32
python $rev --project $project --mode live --confirm --full ta frame-analyze --set "eventIndex=$event" --set bindingLimit=16
```

1. 🔎 从 `ta frame-events` 的回执找阶段或对象，把这条的 `index` 填进 `$event`。
2. 🎯 `ta frame-analyze` 对本轮选中的事件取明细，`selected` 显示具体事件。也可传 `query` 匹配事件类型、阶段、对象名或层级路径。
3. 🖼️ 想看该步的颜色输出时加 `--set preview=true`。回执给出预览可用性。可用时加 `--save <PNG路径>` 保存实际颜色目标。

![Framework 测试场景中选中的真实颜色目标](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/assets/technical-art/frame-analysis-event.png)

图中是 Windows、Unity 2022.3.15f1c1、Built-in、Direct3D11 下由 **第 1 个 Mesh 事件**输出的 **384 × 216** 颜色目标。整帧共 **6 条**事件。方块是测试 Shader 按 UV 绘制出来的结果，可用来验证事件和代码位置是否配对。

## 🧰 在 RevMCP 取得同样的证据

用 `rev_bind` 绑定当前 Unity 工程，再调 `rev_discover(target: "editor", query: "ta.")`。使用下面的 `rev_call` 参数，将对象名或事件号换成当前帧的真实值。

```json
{
  "target": "editor",
  "action": "ta.frame-analyze",
  "arguments": {
    "query": "FrameProof TargetQuad",
    "bindingLimit": 12,
    "preview": true
  },
  "confirm": true,
  "full": true
}
```

📷 选中的实际颜色目标可读时，MCP 同时返回图片和结构化回执。固定测试场景中，从 Codex 插件导出目录启动的 RevMCP 返回了 **384 × 216 PNG**，与 RevCLI 保存的同一绘制目标字节一致。两条路径都指向事件 1 的 `FRAME_PROOF` Pass。

| 字段 | 用来回答的问题 |
| --- | --- |
| `frame`、`selected`、`objectPath` | 这次是哪个绘制，前后还有哪些事件，实际关联了谁。 |
| `renderTarget`、`geometry` | 画进了哪张目标纹理，格式、尺寸、索引数量和实例数是多少。 |
| `blend`、`raster`、`depth`、`stencil` | 实际混合、写通道、剔除、深度和模板如何配置。 |
| `bindings` | 该次绘制绑定了哪些纹理、关键字、数值、矩阵和缓冲。每类都有总数和截断标记。 |
| `source` | 当前 Pass 在哪个 ShaderLab 文件里，由哪几行声明。 |

## 🔗 确定应改哪一段 Shader

用 `source.resolution` 先判断定位依据。`frameInstance` 表示按帧事件里的 Shader 实例追到项目资产。`hintNameMatch` 和 `nameMatch` 表示找到了同名代码候选，应再核对实际 Pass 和包版本。独立查源码可调用 **`ta.shader-source`**，传 Assets 或 Packages 中的 Shader 或材质路径。行号从 1 开始，SubShader 和 Pass 从 0 开始。

在实测中，事件给出的 Pass 为 **`FRAME_PROOF`**，源文件范围为 **第 12–39 行**，第 16–18 行分别声明 `Cull Off`、`ZWrite On` 与 `ZTest LEqual`，与帧里的 **`Off`、写深度 `1` 和 `LessEqual`** 对上。纹理表中还可查到这一笔的 **`_MainTex`** 实际绑定 **`UnityWhite`（4×4）**。要改透明边或遮罩时，先复核对应纹理和混合，再沿 `#pragma fragment` 找输出通道。

```mermaid
flowchart LR
    A["RevCLI 或 RevMCP<br/>ta.frame-analyze"] --> B["RevTaFrame<br/>等待真实事件表"]
    B --> C["选择要读的这一次绘制"]
    C --> D["RevTaFrameAnalysis<br/>确认回放位置与事件下标一致"]
    D --> E["回读渲染状态、资源及可用颜色目标"]
    D --> F["RevTaShaderSource<br/>对照资产、Pass 和源行"]
    E --> G["返回同一轮证据并归还调试状态"]
    F --> G
```

[抓帧会话](https://github.com/Yokino337088/Revolution/blob/7aecee25d0439c396d127eba3b421321fd486506/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevTechnicalArt/RevTaFrame.cs#L84) · [事件数据与目标预览](https://github.com/Yokino337088/Revolution/blob/7aecee25d0439c396d127eba3b421321fd486506/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevTechnicalArt/RevTaFrameAnalysis.cs) · [ShaderLab 源码定位](https://github.com/Yokino337088/Revolution/blob/7aecee25d0439c396d127eba3b421321fd486506/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevTechnicalArt/RevTaShaderSource.cs#L40)

## 📖 在 RevGame 的项目书追到纸面 Shader

从大厅打开「项目开源」，等待书本摊平。在这次实测的 **16 条帧事件**中，**第 11 条**是 Canvas 叠加阶段绘制纸面的一笔。用该次的事件号和 `Canvas.RenderOverlays` 核对所选绘制，再传 `source: "Assets/GameShader/YayaMemories/YayaBookPaper.shader"` 对照工程源码。

![RevGame 项目书的完整画面](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/assets/technical-art/frame-analysis-revgame-screen.png)

🔎 实际 Shader 为 **`RevGame/YayaMemories/PaperCurl`**，**`_MainTex` 绑定 `OpenBook`**，混合状态为 **`SrcAlpha / OneMinusSrcAlpha`**。发行资源中的 Shader 用同名工程源码作定位，回执标为 `hintNameMatch`。Unity 的 **`<Unnamed Pass 0>`** 对应源码里未写 `Name` 的 Pass，已定位到 **第 22–182 行**。 [实测对应的 Shader 源码](https://github.com/Yokino337088/RevGame/blob/0719111ca29837508dedc537a38364468748a372/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameShader/YayaMemories/YayaBookPaper.shader#L22)

![RevGame 第 11 条事件完成时的颜色目标](https://raw.githubusercontent.com/wiki/Yokino337088/Revolution/assets/technical-art/frame-analysis-revgame-paper.png)

🪶 这张是第 11 条事件回放后的预览。原目标 **1920 × 1080**，预览等比缩到 **1024 × 576**。上面的完整界面有标题和按钮，这一步的颜色目标上只有纸面。定位文字层、遮罩和叠加边缘时，可以用事件顺序解释这些差异。 [RevGame 同步提交](https://github.com/Yokino337088/RevGame/commit/0719111ca29837508dedc537a38364468748a372)

## 🛠️ 现场排错

- 🎮 帧列表为空时，确认工程处于 Editor Play，Game 标签能出图，Frame Debugger 当前没有被另一个操作占用。
- 🔎 事件号和 `query` 对不上时重新浏览这一次的帧。固定测试中，用真实事件号搭配错误对象名验证了拒绝路径，错误返回后 Play 恢复为原来的运行状态。原先已暂停的 Play 在抓帧后仍保持暂停。
- 🖼️ `previewStatus` 为 `unavailable` 时，先看 `previewReason` 和 `renderTarget`。某些背缓冲、深度或非二维目标仍有事件数据可查。
- ⏱️ 要比较实际 GPU 时间，用 `ta.profile` 在统一输入和尺寸下比较离屏 Pass，或在目标设备采集整帧。帧事件数量、绘制批次、颜色目标与 GPU 时长分别用各自的证据说明。

[Revolution 技术美术技能及参数](https://github.com/Yokino337088/Revolution/blob/7aecee25d0439c396d127eba3b421321fd486506/Skills/revolution-ta/references/frame-analysis.md)
