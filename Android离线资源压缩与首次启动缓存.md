[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/框架使用说明) › [资源加载系统](https://github.com/Yokino337088/Revolution/wiki/资源加载系统使用说明) · [看 RevGame 怎样出包和算体积](https://github.com/Yokino337088/RevGame/wiki/安卓包体优化-完整资源怎样无损压缩)

📦 玩家在家装好游戏，坐上没信号的地铁，第一次点开无尽模式。能不能直接开局？这取决于**资源是否全部随安装包交付，加载页能否先于缓存打开**。Revolution 的离线压缩把节省下载体积和运行时快速读取分成两步，第一步在出包机上做，第二步只用手机里的文件。

本文按 [Revolution 源码 cfa3dce](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4) 讲解。适合已经使用内置 RevAB 的 Android 项目。RevAB 是框架对 Unity AssetBundle（把图片、声音和预制体装在一起的资源文件，简称 AB）的构建和加载工具。想实现按需下载和热更新，请先看 [RevAsset](https://github.com/Yokino337088/Revolution/wiki/RevAsset)。

> 📷 本文复用 RevGame 已发布的游戏画面，帮助识别资源的使用位置。压缩验收依据是文件对照和 Unity 编辑器回执。图中没有展示本次 Android 安装包的真机运行结果。

## 🧭 先决定哪些文件不能等

![鸦鸦大厅的实际待机动画](https://raw.githubusercontent.com/wiki/Yokino337088/RevGame/media/technical-practice/evidence/lobby-recorded.gif)

*RevGame 大厅实录。角色和菜单出现之前，玩家需要先看到加载页。接入时应从更早出现的那张页面往下追依赖。*

🎯 先把原工程的启动过程画在纸上。玩家打开应用，Unity 先画加载面板，随后读表、预热图集、进入大厅。假如把加载页自己的字体也排进首次准备队列，最需要向玩家解释进度的时候，连字都还没准备好。**先保留遮罩能独立显示所需的整个集合**，进度条才有机会工作。

在 RevGame，入口叫 `ui_loading`。工具从它的同名 `.manifest` 文件读 Dependencies（该包还需要哪些包），沿每个名字继续查，直到没有新依赖。这样能找到加载图集、字库、背景材质以及材质用到的公共着色器。代码临时拼出的名字可能没有静态引用，接入者还要沿启动脚本检查，在命令里给每个额外入口重复传一次 `--keep`。

🔎 **“没有调查，没有发言权”**。先查一个真实包的去向。打开 `BuildManifest.json`，找到包名、文件长度和 SHA-256（用文件所有字节算出的摘要）。再看使用它的页面最早什么时候出现。启动已经需要的，保留原文件。进入玩法以后才需要的，才值得拿去比较压缩收益。这样做也能避免把一堆几乎压不动的小文件变成首次启动的负担。

## 🛠️ 拿一份已有资源做出候选

![远征第四章交火实录](https://raw.githubusercontent.com/wiki/Yokino337088/RevGame/media/battle-memory-20261204/campaign-48.png)

*远征第四章，画面里同时可见棋子、战斗特效和伤害字。交付时需要保住这些文件之间原有的名字和引用关系。*

🧰 准备同一版框架与 RevCLI、Python 3.11 和带完整性清单的 Android 构建目录。RevCLI 是项目随附的命令行工具。先打开原 Unity 工程，停在编辑态。下面用 RevGame 的实际目录演示，从仓库根执行。别的项目要替换工程路径、工具路径和加载页包名。

```powershell
$project = "RevGame_Client/UnityProject/RevGame.Unity"
$cli = "RevGame_Client/UnityProject/Revolution.RevCLI"
$source = "$project/Assets/StreamingAssets/Android"
$out = "$project/Library/RevOfflinePreview/Android"
python -B "$cli/revautomation/offline_bundle.py" $source $out --keep ui_loading
python -B "$cli/revautomation/offline_bundle.py" $source $out --verify
python "$cli/rev.py" --project $project --mode live call revab.offline-preview
python "$cli/rev.py" --project $project --mode live call revab.offline-status
```

📂 **输出目录必须是新目录**。第一次命令会先检查源清单，再复制文件并替换能节省体积的部分。第二次独立读取已经写出的内容，适合在交接后复核。最后两条命令分别启动 Unity 原生校验和查看进度。若返回 running 为真，等一会儿再查最后一条。不要在校验中途重新导入脚本，域重载会清空任务状态。

第一次操作时最容易把源目录和候选目录搞反。源目录名必须与主包文件名对应，路径下要有原始构建清单、主包、各业务包以及配套清单。已有候选请先确认归属并另存；工具拒绝覆盖旧目录。命令只制作交付副本，**不会替你生成 Android 安装包**。

## 🧱 一个包到底改了哪些字节

![无尽换景后的浅海棋盘](https://raw.githubusercontent.com/wiki/Yokino337088/RevGame/media/landscapes-20261212/shoal.png)

*无尽浅海旧版游戏画面。画面边缘的鱼、珊瑚和棋盘由游戏照常绘制，离线工具只处理承载这些资源的文件。*

🧩 UnityFS 是 Unity 存放资源块和节点目录的容器。目录记录内部文件的名称、偏移和长度。可以把它想成一本书的目录，书页按原顺序放，外面换个更紧的包装。工具拆开存储块后，直接使用原有数据，不需要知道一张纹理里哪一部分是海浪，也不用把声音再编码一遍。

[封装逻辑第 243–261 行](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4/Revolution.RevCLI/revautomation/offline_bundle.py#L243-L261) 先筛选，再写入。下面是其中连续五行，注释说明每句为什么放在这里。

```python
encoded = _pack(parts)                                      # 原有节点目录和数据改用整块 LZMA 存储
if len(encoded) + 8192 >= len(original):                    # 净省不到或恰好 8 KiB 时保留原包
    continue                                                # 目录副本里已经有原文件，无需补写
_describe(row, encoded, parts, _crc(source, name, parts[-1])) # 从原始内容核对 Unity CRC，再记下两套摘要
(output / name).write_bytes(encoded)                        # 只覆盖候选副本，文件名保持一致
```

🧮 这一版处理 UnityFS 8 的指定前置目录布局，只接收平铺的普通文件。源包小于 64 KiB、超过 64 MiB，或展开内容超过单包上限时会保留原包。无法按支持的布局读取的包也会跳过。这里的上限约束单个包，不能拿它当手机的峰值内存保证。

📑 [复核逻辑第 180–204 行](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4/Revolution.RevCLI/revautomation/offline_bundle.py#L180-L204) 先比较主包和每份依赖清单。业务包的文件摘要未变，可以直接通过这一项。摘要改变时，再从两边的文件分别解出版本头、内容散列、节点目录和数据，逐项判等。最后重建预计清单与实际清单比较。**仅在解开后内容相同且文件确实变小时接受替换**。因此可以沿用原来的逻辑地址、依赖哈希和资源生命周期。

## 🧪 复盘一次看起来像资源损坏的报错

![回忆录摊开的实际插画](https://raw.githubusercontent.com/wiki/Yokino337088/RevGame/media/lobby-book-flat-2026-12-06/yaya-reading-image.png)

*回忆录旧版游戏画面。书页是否正常是画面验收项；两份容器还原后有没有差一个字节，需要独立的内容检查。*

🧯 第一轮预览卡在 `atlas_boardstatus`。Unity 已经把发行文件转成运行缓存，随后却报 CRC 校验失败。CRC 是根据内容计算的校验值。旧检查把缓存路径交给 `GetCRCForAssetBundle`，这个接口需要查同名清单。临时文件只有内容，没有那张清单。拿不到数值就直接判坏，把检查工具本身的问题也算进去了。

**“通过实践而发现真理”**。我们把检查拆成两层。先从源清单取得期望值，再让引擎真正处理两次数据。LZMA 把整个数据流压紧，LZ4 则把数据切块，便于运行时读取。两次转码使用不同的目标格式，避免只触发文件复制。

```mermaid
flowchart LR
    A[发行用 LZMA] -->|原始 CRC| B[运行用 LZ4]
    B -->|再次使用原始 CRC| C[临时未压缩文件]
    C --> D[清理两份临时输出]
    D --> E[核验下一包]
```

✅ [原生校验实现](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4/RevolutionFrameWork_Unity/Assets/Revolution/Editor/RevResourceSystem/ABTool/Pipeline/RevOfflineBundleAudit.cs#L78-L125) 会等待当前操作完成，失败即停。RevGame 的实际回执为 `total=66`、`verified=66`、`running=false`、`passed=true`、`error` 为空。手机首次启动只需要第一段转换，第二段是编辑器额外的复核成本。

📐 用一个数字核对自己的理解。参与转换的 66 个包在仓库中合计 104,783,806 字节，交付时合计 74,647,305 字节。其余 59 个包合计 17,590,452 字节，两边相同。把后两项相加，正好是离线候选的 92,237,757 字节。若只用候选目录中最小的一组文件和原始目录比较，很容易把本来就要随包交付的文件漏算。

🧪 复核时还要回答一个问题，**安装包里的文件能不能交给这版 Unity 读取**？如果工具自己压完再自己解开，即使两边代码恰好犯了相同的错误，也可能报成功。所以要保存两个结果，一份证明展开后内容一致，另一份证明引擎能够读取并按原始校验值转码。换引擎版本或更新打包格式后，先重做这两项检查，再考虑让新版本进入发行流程。

## 📱 首次启动、断电与第二次启动

![游戏大厅的模式入口](https://raw.githubusercontent.com/wiki/Yokino337088/RevGame/media/technical-practice/evidence/lobby-full.png)

*大厅入口实录。首次缓存应在玩家操作这些入口之前完成。测试时先看准备状态，再分别进入各玩法。*

🔌 集成点放在加载遮罩就绪之后、读表之前。调用 `await RevOfflineBundles.PrepareAndroidAsync(progress, token);`，其中 progress 接收按包计数的完成比例，token 负责传达场景退出。只让启动流程中的一个调用者等这个任务。再次调用若遇到已有准备任务会直接返回，不能拿第二次返回当完成信号。

[运行时代码第 119–133 行](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4/RevolutionFrameWork_Unity/Assets/Revolution/Runtime/RevResourceSystem/Facade/RevOfflineBundles.cs#L119-L133) 决定了局部成功和整批就绪的区别。

```csharp
string destination = Path.Combine(folder, entry.sha256 + ".ab"); // 内容换版时得到不同的缓存名
await InstallAsync(root, entry, destination, token);              // 先把这一个包完整装好
paths.Add(entry.name, destination);                               // 写入本次任务的候选路径表
_created++;                                                      // 算入本次新建的数量
progress?.Invoke((float)paths.Count / _total);                     // 已复用和已新建的包都算进度
```

```mermaid
sequenceDiagram
    participant F as 启动流程
    participant A as 离线准备
    participant D as 本地缓存
    participant U as Unity
    F->>A: 遮罩已显示，开始准备
    A->>D: 核对文件与摘要
    loop 只处理未命中的包
        A->>U: 从本地 APK 提取并核对后转码
        U-->>A: 返回转码结果
        A->>D: 移入正式文件，再写摘要
    end
    A->>A: 复查取消状态与路径解析器
    A-->>F: 整批接管或回退到安装包
```

🧵 跟踪最后几行比跟踪进度条更重要。第 125 行再次检查取消，第 126–129 行确认没有其他模块在等待期间接管读取路径，第 130–132 行才发布路径表、安装解析器并标为就绪。进度到百分之百时可能还没走过这几行。业务要等准备入口返回，诊断再读状态，才能区别“最后一个文件写完”和“加载器开始使用新文件”。

💾 [文件写入和缓存检查](https://github.com/Yokino337088/Revolution/blob/cfa3dce6dacf8bdc94af7a0738d689aa3e7484b4/RevolutionFrameWork_Unity/Assets/Revolution/Runtime/RevResourceSystem/Facade/RevOfflineBundles.cs#L217-L299) 只操作专用目录 `persistentDataPath/RevOffline/lz4-v1`。提取到临时输入后核实长度与摘要，转码写入临时输出，成功后移动并写入缓存摘要。中途退出会等已经开始的原生转码收尾。断电留下的半份文件，下次检查会清掉；已经完整写入的文件可以复用。

🩺 开发环境执行无参数 GM `资源/离线首包状态`。看到 `ready` 要核对 `active=total`，并检查 `created+reused=total`。第二次启动同一版本时，预期主要由 reused 贡献。若出现 `fallback`，读日志区分磁盘写入、随包摘要、原生转码或解析器冲突。此时保留安装包读取路径，可能增加临时内存。遇到 `idle` 先确认是否在 Android 上调用、是否已有解析器或是否刚取消。`builtin` 表示本次使用内置路径，例如普通版清单没有离线标记。

🧭 迁移到其他项目时，先做一个包的内容对照，再验首屏依赖，再做断网冷启动和升级。**同时记录首次等待、第二次等待和缓存占用**。若项目要接管自定义热更新路径，先明确哪个模块持有解析器；若目标是少安装几章，应改用分包交付方案。把这两种问题分清，才知道下一步该改构建工具还是资源分组。
