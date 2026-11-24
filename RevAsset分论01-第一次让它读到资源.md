📦 用一份文本做第一次实验。目标是从游戏实际读到 `Hello RevAsset`，先在编辑器模拟验证一次，再用真实 AB 验证一次。

## 🧰 安装并选择后端

项目需要 Unity 2022.3 LTS、含资源后端装配接口的 Revolution 框架本体，以及 `Revolution.RevAsset` 扩展。通过 Unity Package Manager（Unity 的包安装面板）分别添加下列 Git URL，或按同仓库安装说明将包放进工程。 [源码安装说明](https://github.com/Yokino337088/Revolution/blob/main/RevolutionFrameWork_Unity/Assets/Revolution.RevAsset/README.md)

```text
https://github.com/Yokino337088/Revolution.git#package
https://github.com/Yokino337088/Revolution.git?path=/RevolutionFrameWork_Unity/Assets/Revolution.RevAsset#main
```

1. 退出 Play。打开 **Revolution.Tools → 资源 → RevAsset**。
2. 在「项目设置」选择 **项目资源后端 → RevAsset**，先打开「编辑器模拟」。内容包名和应用兼容代号初次实验可用默认值。
3. 在工程内创建 `Assets/GameRes/Config/Notice.txt`，写入 `Hello RevAsset`，等 Unity 完成导入。

## 🔎 先看预览，再让游戏读一次

1. 打开「分包规则」。检查「逻辑路径根目录」是 `Assets/GameRes`。其采集规则也要覆盖这个目录，可用默认的「沿用原生标签或按目录」。
2. 点「预览分包」，切到「逻辑地址」，确认有 **`Config/Notice`**。该地址相对于配置的根目录，默认去掉文件扩展名。
3. 在已完成 `RevInitialize.Initialize()` 的业务入口执行下面的代码。若项目有初始化入口，在它之后调用。使用完后退出 `RevScope`（资源跟随的一段业务生命周期），它会归还这次引用。

```csharp
using Revolution;
using UnityEngine;

public static class RevAssetNoticeExample
{
    public static void Read()
    {
        using (RevScopeHandle scope = RevScope.Enter("RevAssetGuide"))
        {
            TextAsset notice = RevResManager.Load<TextAsset>("Config/", "Notice");
            Debug.Log(notice == null ? "找不到 Config/Notice" : notice.text);
        }
    }
}
```

✅ Play 后实际控制台输出 `Hello RevAsset`，说明地址和业务读取入口接通了。

## 从模拟切到真实首包

1. 退出 Play，在「构建与发布」选择本机目标。例如 Windows 编辑器使用 **StandaloneWindows64**。内容版本可用 `1.0.0`，发布序号用 `1`。第一次测试将「首包标签」留空，带齐这批采集到的资源。
2. 点 **构建并准备首包**。核对结果中的目标平台、包数和地址数。可用「打开产物目录」查看构建结果。
3. 返回「项目设置」关闭「编辑器模拟」。再次进入 Play，确认顶部项目模式是 **RevAsset · 原生 AB**，控制台仍输出同一段文本。正式 Player（独立运行的成品）由 Unity 构建时注入所选平台的首包。

📌 Windows 上测试 Android 资源时，桌面编辑器回归和移动端实包回归要各用各自的目标包。先核对本机模式和实际平台，再查纹理和依赖。

[返回 RevAsset 目录](https://github.com/Yokino337088/Revolution/wiki/RevAsset) · [接着整理分包](https://github.com/Yokino337088/Revolution/wiki/RevAsset%E5%88%86%E8%AE%BA02-%E8%AE%A9%E6%AF%8F%E4%BB%BD%E7%B4%A0%E6%9D%90%E7%9F%A5%E9%81%93%E8%87%AA%E5%B7%B1%E5%9C%A8%E5%93%AA%E4%B8%AA%E5%8C%85)
