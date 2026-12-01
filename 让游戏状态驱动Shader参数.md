[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 十枚棋子共用一份材质，只让其中一枚受击变色。若整队跟着一起闪，先找出谁把某一枚的状态写成了全队默认值。

**状态归业务，画面归对象。谁接管参数，谁负责还原。**

📖 毛泽东在《整顿党的作风》写道“有的放矢”。先确定目标对象与实际参数，每次提交都得对得上。 [篇目与出处](https://www.12371.cn/2021/02/01/ARTI1612139878347284.shtml)

📖 先动手跑一个参数，再看战斗背景和剧情的真实代码。六段源码都注明了对应提交。

## 🧩 它解决什么问题，为什么放进框架

- 🎨 **让同一份材质画出不同对象的状态。** Shader 决定怎么画，材质保存这套画法的默认值。要给某个对象单独改颜色或进度，就往它的 Renderer（Unity 实际负责画这个对象的组件）交一份参数覆盖。其它对象继续用自己的值。
- 🧹 **把装配、更新和归还连起来。** 属性编号、参数块、事件退订和复位分散在表现代码里。只漏一个环节，就可能换章还读到旧图，或让下一次出池继承上一局的颜色。现在可以把这一整段交给同一个表现宿主管。
- 🎚️ **保留项目自己的表现规则。** RevGame 决定哪章用哪张图、什么时候开烘焙、时间是秒数还是 0 到 1 的进度。框架提供稳定的写入和释放动作，现有 RevModel 的状态通知、RevEvent 的业务事件、RevScope 的作用域回收都能接进来。

## 🚀 从一个参数跑起来

1. 🔎 打开对象正在用的 Shader，确认它声明了一个 Float 或 Range 属性，而且真正用它绘制。下面用 `_Cutoff` 举例。实际项目也可以换成发光强度或透明度的名字。
2. 🎛️ 把下面的脚本存成 `CutoffExample.cs` 并挂到物体上，把真正的 Renderer 拖到 `target` 字段。项目已有 Revolution，本例使用 `using Revolution;`。
3. ▶️ 进 Play 后会先提交 `0.4f`。再从现有表现事件调用 `SetCutoff` 改值。停用时看它是否恢复原样。

```csharp
using Revolution;  // 使用框架的 Shader 参数门面和绑定类型。
using UnityEngine; // 使用 Unity 的 Renderer、组件和 Inspector 字段。

public sealed class CutoffExample : MonoBehaviour // 把这个脚本挂到控制画面的对象上。
{
    [SerializeField] private Renderer target;       // 把实际使用目标 Shader 的 Renderer 拖到这里。
    private static readonly int CutoffId = RevShader.Id("_Cutoff"); // 缓存 Shader 里已有的属性编号。
    private RevShaderBinding _shader;               // 持有本次启用期间的参数写入权。

    private void OnEnable()                         // 对象启用或从池里取出时执行。
    {
        _shader = RevShader.Bind(target);           // 接管目标 Renderer，并记下原来的覆盖。
        SetCutoff(0.4f);                           // 给一个可见的初值，便于先确认接线。
    }

    public void SetCutoff(float value)              // 其他表现代码可以在值变化时调用。
    {
        if (_shader == null)                       // 停用或回池后，直接忽略迟到的值。
        {
            return;
        }
        _shader.Parameters.SetFloat(CutoffId, Mathf.Clamp01(value)); // 先把 0 到 1 的值写进缓冲。
        _shader.Apply();                            // 再把这组参数一次提交给 Renderer。
    }

    private void OnDisable()                         // 关对象或回池时执行，下一次启用会重新绑定。
    {
        _shader?.Dispose();                         // 退订模型，并把原覆盖交还给 Renderer。
        _shader = null;                             // 清空这次的句柄。
    }
}
```

💡 **填写和提交分两步。** `SetFloat` 先改缓冲，`Apply` 再把这份数据交给 Unity。一次要传颜色、向量和纹理时，先填完，再提交一次。`Id` 得到的整数只在当前进程有效。配置表、Prefab 或存档继续写 Shader 属性名。

### 📣 已经有业务状态时怎么接

如果业务已经在用 `RevModelStore<float>`，把它的只读 `View` 交给 `Follow`。下方是上面那个例子的事件接线，`model` 由原有业务宿主持有，`_shader` 已经完成绑定。

```csharp
// 把这段放在已执行 Bind、且业务模型已经就绪的位置。
_shader.Follow(model.View, (block, value) =>
{
    block.SetFloat(CutoffId, Mathf.Clamp01(value)); // 只把已提交的状态换算成画面参数。
}); // Follow 会沿同一次回调先应用初值，此后由状态变化触发。

// 模型的持有者根据玩法结果提交新值，此时当前对象自动更新。
model.Set(0.75f);
```

🔄 **同值重复提交由 RevModel 跳过。** `StopFollowing()` 只退订，保留眼前的画面。`Dispose()` 退订并还原接管前的覆盖。已经有 RevEvent 的瞬时效果，可以继续在原事件回调里填写参数并调用一次 `Apply()`。一个槽上不断变化的输入都交给同一个表现宿主汇总。

## 🛠️ 三种用法怎么选

| 手边的场景 | 用法 | 什么时候归还 |
| --- | --- | --- |
| 一个对象，点击、受击或模型变化会改它的效果 | `RevShader.Bind`，按需要手动 `Apply` 或通过 `Follow` 接模型 | 关闭、退场或回池时 `Dispose`，让原覆盖回来 |
| 已有表现帧或很多对象共用材质 | `RevShaderBlock`；复用同一块缓冲，填好再 `ApplyTo(renderer)` | 统一写入方先用 `RevShader.ClearOverrides` 清 Renderer，再清缓冲、归还素材 |
| RawImage（Unity UI 中直接显示一张纹理的组件）要写自己的材质 | `RevShader.OwnMaterial(template)`；装配时复制一份，通过租约的 `Material` 设值 | UI 先解除材质和贴图引用，之后 `Dispose` 材质租约与本轮素材 |

🧭 Unity 在接收参数块时复制内容，所以一块缓冲能依次给多个目标提交。更换完全不同的一组参数前调用 `Clear()`，避免把上一个目标的字段顺带提交过去。`Clear()` 清的是本地缓冲，已经送到 Renderer 的覆盖得用 `ClearOverrides` 或由绑定恢复。多材质对象可以用从零开始的槽号，某个材质槽的覆盖优先于整 Renderer 的覆盖。 [Unity 属性块及提交优先级](https://docs.unity3d.com/2022.3/Documentation/ScriptReference/Renderer.SetPropertyBlock.html)

🎯 常用的参数都有对应写法。Float 或 Range 用 SetFloat，真正的 ShaderLab Integer 用 SetInteger，颜色用 SetColor，UV 矩形、方向和权重用 SetVector，纹理用 SetTexture。状态拥有者只负责业务数值，属性名、单位和颜色空间由表现代码同 Shader 对齐。

🏠 如果整个战斗域已经用 `RevScope` 管理寿命，可把绑定交给 `scope.Own(RevShader.Bind(renderer))`。域结束时会释放绑定。单个池对象需要在域内反复启用和停用时，由对象自身在回池时归还。

🛠️ 可以先把 RevShaderBlock 声明为组件的普通字段，再到 Unity 主线程的启用或表现阶段读写。底层参数块到第一次实际读取或写入才创建。这个安排来自演示实测，Unity 会拒绝在组件构造阶段创建原生参数块。 [原生缓冲初始化源码](https://github.com/Yokino337088/Revolution/blob/fee92688b6a8959acf2f053a054138923c7b9163/RevolutionFrameWork_Unity/Assets/Revolution/Runtime/RevShader/RevShaderBlock.cs#L15-L19)

## ⚔️ RevGame 实践一 · 章节战斗背景

🎲 RevGame 用进回合事件接到同一条世界背景路线。**换章时选真实图片和本章 Shader 参数。进入战斗后，已有的表现帧只更新随时间或画幅变化的值。** 下面的代码摘自已推送版本，逐行说明谁在写参数、什么时候提交，以及退出时谁来归还。

### ① 先接进回合事件

📣 这段解释了参数从哪里来。场景视图接 `PhaseEnterPrepare`，从战斗服务读取章号。项目的加载路线接好新图和材质后会调用 `UploadChapterStyle`，再归还旧章租约（负责持有和释放该章资源的句柄）。

```csharp
// 表现对象初始化时保存之前的背景状态，再接入准备回合事件。
private void InitializeChapterBackground()
{
    // 找到棋盘视图，换背景后由它接收背景深度平面的变化。
    _backgroundBoard = boardRoot == null ? null : boardRoot.GetComponent<BoardView>();

    // 有世界背景时才读取初始材质和变换。
    if (backgroundRenderer != null)
    {
        // 记录退出时要交还给 Renderer 的共享材质。
        _originalBackgroundMaterial = backgroundRenderer.sharedMaterial;
        // 入场可能会调整缩放，保存原缩放。
        _originalBackgroundScale = backgroundRenderer.transform.localScale;
        // 布局也可能挪动世界背景，保存原位置。
        _originalBackgroundPosition = backgroundRenderer.transform.position;
    }
    // 用本视图作为监听所有者，收到「进入准备回合」才走下面的入口。
    RevEvent.AddEventListener<int>(Events.PhaseEnterPrepare, OnChapterPrepare, owner: this);
}
// 事件带回合号。背景实际想知道的是当前章节。
private void OnChapterPrepare(int round)
{
    // 从现有服务查当前流程。
    GameFlow flow = RevServices.Get<GameFlow>();

    // 只有战斗页面的准备回合会触发世界背景接线。
    if (flow != null && flow.Screen == GameScreen.Battle)
    {
        // 从战斗读取章号，进入项目自己的资源加载和参数提交路线。
        ApplyChapterBackground(RevServices.GetRequired<IBattleService>().Chapter);
    }
}
```

退场时 `GamePresentation` 用相同的 `owner: this` 归属移除事件。 [订阅和入口源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.Chapters.cs#L124-L144) · [新资源交接](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.Chapters.cs#L227-L246) · [退场移除观察](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.cs#L470)

### ② 章背景就绪后提交第一次

🎨 这里最容易漏的是 `_ChapterTex`。它是章节 Shader 真正读取的原画字段。只在材质里留默认纹理，或者把第一章整页图集当一张独立原画，都可能让画面取错。项目在这里把图和控制参数一起填写，再把第一章自己的图集区域补齐。

```csharp
// 新章节资源就绪后，把这一章的初始参数一次交给世界背景。
private void UploadChapterStyle()
{
    // 第一次用时才准备缓冲，后面章节复用。
    if (_backgroundProperties == null)
    {
        // 创建 C# 缓冲对象，底层 Unity 参数块在首次实际读写时创建。
        _backgroundProperties = new RevShaderBlock();
    }
    // 填新章节之前清掉上一章的覆盖，例如只给沼泽使用的开关。
    _backgroundProperties.Clear();
    // 第一章的 Sprite 来自图集，取图集页纹理。其它章走本章独立原画。
    Texture2D artTexture = _activeBackgroundChapter == 1 ? _currentBackground.Sprite.texture : _currentBackground.Texture;
    // 把真实原画绑定给 Shader 采样的 _ChapterTex，避免只取白色默认图。
    _backgroundProperties.SetTexture(ChapterTextureId, artTexture);
    // 用非缩放秒数给 Shader 提供当前场景时钟。
    _backgroundProperties.SetFloat(EffectTimeId, Time.unscaledTime);
    // 传入棋盘区域的背景保护强度。
    _backgroundProperties.SetFloat(BoardProtectionId, backgroundBoardProtection);
    // 用 Sprite 的原始宽高比矫正背景画幅。
    _backgroundProperties.SetFloat(AspectId, _currentBackground.Sprite.rect.width / _currentBackground.Sprite.rect.height);
    // -1 是项目约定，表示使用正常运行时钟。
    _backgroundProperties.SetFloat(PreviewTimeId, -1f);
    // 只有当前背景启用了沼泽流动网格时才写对应标志。
    if (_currentBackground.HasSwampFlowGrid)
    {
        // 标志属于世界绘制节点，剧情会按它自己的材质初值工作。
        _backgroundProperties.SetFloat(ChapterBackgroundLease.SwampVertexFlowId, 1f);
    }
    // 取已经装配且与当前章节匹配的动效图集。
    Texture2D motion = GetCurrentMotionAtlas();
    // 根据平台、设备档位、章号和图集格式选本章的默认着色方式。
    _defaultBakedBackground = ChapterBackgroundMotionBake.ShouldUseInWorld(
        Application.platform, GameBattleDevicePolicy.Current.Tier, _activeBackgroundChapter, motion);
    // 存在适合尝试的图集时，再提交是否启用它。
    if (motion != null)
    {
        // 1 走预烘焙动效，0 走实时效果，选择依据仍由 RevGame 决定。
        _backgroundProperties.SetFloat(ChapterBackgroundMotionBake.EnabledId, _defaultBakedBackground ? 1f : 0f);
    }
    // 填完本组数值后交给当前背景 Renderer。
    _backgroundProperties.ApplyTo(backgroundRenderer);
    // 重置已提交的 UV 缓存，让图集区域能为新章节重新写入。
    _lastBackgroundUv = Vector4.zero;

    // 只有第一章需要在这里补上原画在图集页中的矩形。
    if (_activeBackgroundChapter == 1)
    {
        // 走专用 UV 路径，让 Shader 能从整页定位这一张原画。
        UpdateBackgroundAtlasUv();
    }
}
```

[章节背景初次落参源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.Chapters.cs#L285-L320) · [第四章 Shader 属性定义](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameShader/Background/Chapter04_Swamp_Shader.shader#L8-L37)

### ③ 战斗中每帧复用同一块

⏱️ 背景需要连续的秒数和入场进度，所以这里跟随项目已有表现帧。布局先给出棋盘区域，Shader 再根据 `_BoardRect` 知道屏幕的哪一块是棋盘。纹理已经在换章时填好，每帧集中提交需要变化的一组数。

```csharp
// 已有的表现帧调用，沿用上一步建立的同一块参数缓冲。
private void UpdateChapterFrame(GameBattleLayout.Regions areas, Vector2 screenSize)
{
    // 场景还没有接到章节背景时跳过。
    if (_currentBackground == null)
    {
        // 不对尚未装配的目标落参。
        return;
    }
    // 每次填当前非缩放时间，让背景动效自然前进。
    _backgroundProperties.SetFloat(EffectTimeId, Time.unscaledTime);
// 开发环境加上强度对照入口，用同一幅场景做验证。
#if UNITY_EDITOR || DEVELOPMENT_BUILD || REV_AUTOMATION
    // 显式预览值有效就用它，否则读当前材质原本的强度。
    _backgroundProperties.SetFloat(StrengthId, _previewBackgroundStrength >= 0f ? _previewBackgroundStrength : _currentBackground.Material.GetFloat(StrengthId));
#endif
    // 把入场的已过时间变成 0 到 1。最短分母是 0.1 秒。
    _backgroundProperties.SetFloat(TransitionId, Mathf.Clamp01((Time.unscaledTime - _backgroundArrivalTime) / Mathf.Max(0.1f, backgroundArrivalSeconds)));
    // 从现有布局结果拿到棋盘区域。
    Rect board = areas.Board;
    // 把棋盘的位置和大小换成随屏幕宽高归一化的四个数。
    _backgroundProperties.SetVector(BoardRectId, new Vector4(board.x / screenSize.x, board.y / screenSize.y, board.width / screenSize.x, board.height / screenSize.y));
    // 时间、转场和棋盘范围在同一组提交中落到世界背景。
    _backgroundProperties.ApplyTo(backgroundRenderer);
}
```

[章节表现帧源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.Chapters.cs#L323-L337)

### ④ 离场时把两份引用都归还

🧹 Unity 绘制端已经收到一份覆盖，本地缓冲还留着一份准备好的数据。先解除两个位置上的贴图引用，再把章节资源还给项目。这样下一次入场不会借着上一章的参数。

```csharp
// 结束或换回原背景时，先把绘制侧归还，再处理资源所有权。
private void RestoreOriginalBackground()
{
    // 渲染节点还活着时才恢复它的属性。
    if (backgroundRenderer != null)
    {
        // 解除世界绘制对象对章节 Sprite 的引用。
        backgroundRenderer.sprite = null;
        // 回到场景原有的共享材质。
        backgroundRenderer.sharedMaterial = _originalBackgroundMaterial;
        // 还原场景初始的比例。
        backgroundRenderer.transform.localScale = _originalBackgroundScale;
        // 还原初始放置位置。
        backgroundRenderer.transform.position = _originalBackgroundPosition;
        // 清掉这个 Renderer 上已经提交的覆盖，包括原画纹理引用。
        RevShader.ClearOverrides(backgroundRenderer);
    }
    // 也清空 C# 缓冲里的引用。它与 Renderer 上的覆盖是两份数据。
    _backgroundProperties?.Clear();
    // 绘制引用解除后，才释放章节通过租约持有的资源。
    _currentBackground?.Dispose();
    // 让后续表现帧知道当前背景已结束。
    _currentBackground = null;
    // 清掉活动章号，等待下一次真实入场。
    _activeBackgroundChapter = 0;
    // 下次图集接入时重新计算 UV。
    _lastBackgroundUv = Vector4.zero;
    // 本场景结束后归还调用方持有的缓冲。
    _backgroundProperties = null;
    // 下一次入场重新按实际平台和资源选动效路径。
    _defaultBakedBackground = false;
}
```

[世界背景释放源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/GamePresentation.Chapters.cs#L356-L374)

## 💬 RevGame 实践二 · 剧情 RawImage

🖼️ 剧情面板也展示同一章的原画。它有自己的画幅裁切、时钟和入场设置，所以在 `BindChapter` 里从章节材质模板复制一份，给 RawImage 单独设值。战斗世界和剧情界面各自由自己的宿主完成接线。

```csharp
// 场景或章节预览的资源就绪后，用同一个入口准备剧情画面。
private void BindChapter(Material source, Sprite sprite, Texture texture, int chapter)
{
    // 普通原画取整张图片。图集中 Sprite 取所在区域的四条边。
    Vector4 uv = sprite == null ? new Vector4(0, 0, 1, 1) : DataUtility.GetOuterUV(sprite);
    // 记录原画宽高比。图集中的图按 Sprite 的尺寸算，不按整页算。
    _sourceAspect = sprite == null ? (float)texture.width / texture.height : sprite.rect.width / sprite.rect.height;
    // 先把实际图片交给 RawImage。
    _image.texture = texture;
    // 把四条边换成 RawImage 使用的左下角、宽和高。
    _image.uvRect = new Rect(uv.x, uv.y, uv.z - uv.x, uv.w - uv.y);
    // 从借用的章节模板复制专用材质，当前面板持有这份租约。
    _chapterMaterial = RevShader.OwnMaterial(source);
    // 取出要交给 UI 的实际材质副本。
    Material chapterMaterial = _chapterMaterial.Material;
    // 填上 RawImage 的主纹理输入。
    chapterMaterial.SetTexture("_MainTex", texture);
    // 把同一张图交给章节 Shader 实际取样的 _ChapterTex。
    chapterMaterial.SetTexture("_ChapterTex", texture);
    // 第一章原画来自图集，需要下一行提供图集页中的区域。
    if (chapter == 1)
    {
        // 写 _ArtUvRect 的起点与宽高，让采样落在本章原画内。
        chapterMaterial.SetVector("_ArtUvRect", new Vector4(uv.x, uv.y, uv.z - uv.x, uv.w - uv.y));
    }
    // 第二到第六章按独立原画的参数接线。
    else
    {
        // 传入本次原画宽高比。
        chapterMaterial.SetFloat("_Aspect", _sourceAspect);
        // 剧情直接按已入场的背景显示，转场量设为 1。
        chapterMaterial.SetFloat("_Transition", 1);
        // 预览覆盖值设为 -1，让画面取正常时钟。
        chapterMaterial.SetFloat("_PreviewTime", -1);
    }
    // 当前 Shader 声明了棋盘保护参数才填写。
    if (chapterMaterial.HasProperty("_BoardProtection"))
    {
        // 剧情不需要棋盘区域暗底，保护强度在本副本上置 0。
        chapterMaterial.SetFloat("_BoardProtection", 0);
    }
    // 当前 Shader 声明场景时钟才给它设置默认值。
    if (chapterMaterial.HasProperty("_EffectTime"))
    {
        // -1 让剧情 Shader 进入它的时钟回退路径。
        chapterMaterial.SetFloat("_EffectTime", -1);
    }
    // 纹理与显示参数都齐备后，再让 RawImage 使用这份材质。
    _image.material = chapterMaterial;
}
```

面板关闭时把引用按反顺序交还。**先让 UI 放开材质和图片，再归还专用材质和剧情借用的资源。**

```csharp
// 面板关闭和回池共用的归还入口。
public void Release()
{
    // 使上一次异步加载的代号失效，防止晚到图片写到回池面板。
    _generation++;
    // 下次打开之前，等新背景真实就绪才显示。
    Ready = false;
    // RawImage 仍存活时，先移除它对本轮资源的引用。
    if (_image != null)
    {
        // 让 UI 停止借用原画。
        _image.texture = null;
        // 让 UI 停止使用本轮材质副本。
        _image.material = null;
    }
    // 大厅或九路神殿的独立材质是另一条借用路径。
    if (_standaloneMaterial != null)
    {
        // 沿实际记录的章节找到这份借用资源的逻辑地址。
        var (root, name) = StandaloneMaterial(Chapter);
        // 归还独立背景登记的手动资源引用。
        RevResManager.Release(root, name, RevResLifetime.Manual);
        // 清空句柄，允许重复调用 Release。
        _standaloneMaterial = null;
    }
    // 销毁已由 RawImage 解绑的专用材质副本。
    _chapterMaterial?.Dispose();
    // 面板再次启用时可为新背景重新装配。
    _chapterMaterial = null;
    // 如果这是一次独立章节预览，归还它实际持有的素材租约。
    _chapterLease?.Dispose();
    // 解除该租约，避免重复释放。
    _chapterLease = null;
}
```

[剧情设参源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/StoryBackdrop.cs#L120-L150) · [剧情关闭源码](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/GameScripts/View/Scene/StoryBackdrop.cs#L166-L185)

## 🧪 不改项目也能跑的演示

在 Revolution 工程打开 `Assets/Revolution.Demo/RevAutomation.Demo/RevAutomationDemo.unity`。开发态进 Play 后在 GM（开发和测试用的指令入口）逐条执行。

1. 🎚️ `Shader演示/上色 0.875`。两块面片仍用同一份材质，左边跟随模型变暖，右边还是蓝色。
2. ↩️ `Shader演示/还原`。左边恢复接管前的青色。测试会再提交一次模型值，画面保持还原后的状态。
3. 🧹 `Shader演示/清理`。回收这轮面片、材质和模型。RevMCP 可以查 `demo.shader.state` 读回实际参数和清理结果。

| 状态驱动后 | 解绑还原后 |
| --- | --- |
| ![左块橙色，右块蓝色](assets/revshader/charged.png) | ![左块青色，右块仍蓝色](assets/revshader/restored.png) |

✅ **实测选的是 Unity Editor、Windows DX11、Built-in 管线。** 重复提交 `0.875` 后，投影累计仍是 2 次。两张图右侧中心像素同为 RGB (46, 102, 227)，输入 `1.5` 也被拒绝。框架另验了材质槽还原和自有材质隔离。RevGame 的六章背景走真实 AB（把游戏素材装在一起供加载的资产包），**260 条断言通过**。第四章剧情预览打开和关闭时，真实贴图、材质引用均为 **0 → 1 → 0**。 [框架实测示例源码](https://github.com/Yokino337088/Revolution/commit/fee92688b6a8959acf2f053a054138923c7b9163) · [RevGame 接入版本](https://github.com/Yokino337088/RevGame/commit/083838f919faf9deec5f14318a94526a3191e2b4)

## 🔎 碰到这些现象先查哪里

| 现象 | 排查入口 |
| --- | --- |
| 改了值，画面没反应 | 确认属性名、类型、Shader 读值路径、实际 Renderer，以及对应的 `Apply` 是否执行 |
| 一改颜色，旁边的对象也变色 | 查共享模板是否被直接修改，以及有没有两个脚本写同一槽 |
| 对象回池后还带着上次颜色 | 查当前绑定是否在停用时 `Dispose`。自管缓冲时确认已经清了实际 Renderer 覆盖 |
| 世界背景白了一块，剧情里却有图 | 分别查两个绘制目标采样的纹理和本地 UV（纹理坐标）。章节原画看 `_ChapterTex`，第一章图集再看 `_ArtUvRect` |
| 改完属性块后想确认是否更快 | 在目标设备和管线上用同一画面、同样本量对照批次与整帧。属性块会影响 SRP Batcher（URP/HDRP 的一种渲染批处理机制），要实际比较。 |

📌 要进项目时，从完整视图模板开始。Shader 的关键字、Pass、混合和深度写入仍按自己的材质与管线配置管理。 [C# 模板](https://github.com/Yokino337088/Revolution/blob/fee92688b6a8959acf2f053a054138923c7b9163/Skills/revolution-framework/templates/RevShaderFloatView.cs.txt) · [Skill 开发规范](https://github.com/Yokino337088/Revolution/blob/fee92688b6a8959acf2f053a054138923c7b9163/Skills/revolution-framework/references/revshader.md) · [框架使用说明源文档](https://github.com/Yokino337088/Revolution/blob/fee92688b6a8959acf2f053a054138923c7b9163/Revolution.Document/着色参数/RevShader使用说明.md) · [架构解析](https://github.com/Yokino337088/Revolution/blob/fee92688b6a8959acf2f053a054138923c7b9163/Revolution.Document/着色参数/RevShader架构解析.md)

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E7%9D%80%E8%89%B2%E5%8F%82%E6%95%B0/RevShader%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E7%9D%80%E8%89%B2%E5%8F%82%E6%95%B0/RevShader%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
