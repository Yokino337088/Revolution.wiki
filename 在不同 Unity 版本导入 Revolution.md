# 在不同 Unity 版本导入 Revolution

📦 **先在自己的 Unity 工程导入框架，再按项目目标验证。** Revolution 核心包面向 Unity 2021.3 LTS 及以上，API Compatibility Level 使用 .NET Standard 2.1。仓库自带开发工程记录的是团队的编辑器版本，业务宿主使用自己的版本和输入设置。 [安装说明](https://github.com/Yokino337088/Revolution/blob/main/RevolutionFrameWork_Unity/Assets/Revolution/README.md)

## 🧩 安装方式与输入

1. 📥 在 Package Manager 中使用发行分支 Git URL，或把发行包放在工程 `Assets/Revolution`。UPM 会解析官方 uGUI 依赖。用 `Assets` 安装时，在宿主中确认已安装 `com.unity.ugui`。
2. 🎮 项目如果选旧 Input Manager 或 Both，RevInput 沿用旧键位与命名轴。如果仅选新 Input System，适配程序集把键鼠、触摸和标准手柄状态送入同一个快照。框架自动创建的 EventSystem 随宿主设置选输入模块。
3. 🔎 引入框架后等 Unity 导入完成，再查询 RevCLI 的编辑器状态。UPM 的本地包、嵌入包和清单声明都可以识别。实际命令仍以当前在线实例登记的能力为准。 [RevCLI](https://github.com/Yokino337088/Revolution/tree/main/Revolution.RevCLI)

## 🧪 怎么证明这一版可用

🧩 **在干净工程里验，避免旧项目缓存替框架补齐依赖。** 自动验证从已发布 package 的锚点找到真正的源码提交。按版本组合导入框架及可选模块，确认默认 UI 资源、EventSystem 输入模块和新输入键盘快照。验收进程只编译和导入，游戏 Player、平台 SDK、图形后端和实际 AB 仍按目标项目分别验证。 [导入验证定义](https://github.com/Yokino337088/Revolution/blob/main/.github/workflows/unity-package-compatibility.yml) · [RevGame 的版本回执](https://github.com/Yokino337088/RevGame/actions/workflows/revgame-revolution-compatibility.yml)

📋 **实际验证记录**

| 宿主 | 核对内容 | 回执 |
| --- | --- | --- |
| 2022.3.5f1 国际版 | 新工程通过 UPM 导入核心与扩展，并测试新输入键盘按住与释放。 | 本地编辑器返回 `2022.3.5f1 upm new`。 |
| 2022.3.15f1c1 中国版 | RevGame 更新正式发行包，主动完整重编译。 | 本次请求对应 `finished=true`、`failed=false`，Console 错误为 0。 |
| GitHub 托管 Unity 首轮矩阵 | 国际版 2022.3 和 Unity 6 通过；2021.3 检出帧时间 API 差异。 | [首轮的三组运行](https://github.com/Yokino337088/RevGame/actions/runs/47129114698) |
| 时间戳补丁复验 | 2021.3 编译继续推进到编辑器程序集，查到了图集和固定画布接口差异。 | [补丁后的三组运行](https://github.com/Yokino337088/RevGame/actions/runs/47131244694) |
| 最终矩阵 | 源码 `4136b8b`，对应 `a87ae88` 发行包。2021.3.45f1、2022.3.15f1 和 6000.0.62f1 三组通过。 | [最终的三组运行](https://github.com/Yokino337088/RevGame/actions/runs/47132893139) |

🔎 **2021.3 采样使用它提供的原生时间戳。** 首轮报告 `FrameTiming.frameStartTimestamp` 在 2021.3 不存在。修复在该版本使用 `cpuTimePresentCalled` 对同一帧的采样去重。时间戳为零时保留缺样语义，2022.1 及以上继续使用帧开始时间戳。 [2021.3 编译失败证据](https://github.com/Yokino337088/RevGame/actions/runs/47129114698/job/144333739785) · [兼容修复](https://github.com/Yokino337088/Revolution/commit/bcf3f18)

🧩 **图集按版本读取同一个字段。** 2021.3 从 `SpriteAtlasAsset` 读取 Include In Build，新版从 Importer 读取。旧引擎只有一种 V2 模式。Wiki 固定分辨率的 Game View 预设控制需要 2022.2 及以上的公开 `PlayModeWindow` API。旧版使用普通 Game View 画面采集。 [编辑器接口修复](https://github.com/Yokino337088/Revolution/commit/4136b8b)

🧪 框架维护者可以在兼容性工作流中手动填写 Revolution `main` 上的完整源码 SHA，先验证候选，再把发行版本同步到业务工程。留空时读取 RevGame 的实际安装版本。

```mermaid
flowchart LR
    S[框架源码提交] --> P[正式 package 导出]
    P --> G[RevGame 安装版本锚点]
    G --> M[矩阵按同一源码创建干净宿主]
    M --> E[检查编译 资源和输入]
    G --> R[RevGame 在线编辑器编译]
```

🔧 **输入差异先看宿主开关。** 只启用新输入时，需要实际安装 Input System。通用旧轴和键位仍有映射，自定义轴、平台专用手柄编号、小游戏 SDK 和构建模块依项目配置。版本更新或更换 SDK 后，先保留原工程版本，另用隔离工程验证，再决定升级。 [Unity 升级说明](https://docs.unity3d.com/6000.0/Documentation/Manual/upgrade-project.html)
