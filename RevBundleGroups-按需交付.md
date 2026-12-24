# 📥 RevBundleGroups 如何与离线缓存共用资源路径

将 `endless_arena` 从首包移出后，入口图集也可能依赖可选文件。业务要在**预加载图集之前**调用 `RevBundleGroups.EnsureGroupAsync`。Android 先调用 `RevOfflineBundles.PrepareAndroidAsync`，完成后调用 `RevBundleGroups.InitializePlayerAsync`。顺序颠倒会使离线缓存错过路径注册。

```mermaid
flowchart TD
 A[安装包内 BuildManifest] --> B{存在 delivery}
 B -->|否| C[原有本地加载器]
 B -->|是| D[保留已有路径解析器]
 D --> E[入口请求分组]
 E --> F[核对文件长度和 SHA256]
 F -->|缺失| G[下载临时段并校验]
 G -->|失败| H[保留有效文件供重试]
 G -->|通过| I[一次提交整组路径]
 F -->|全部命中| I
 I --> J[预加载图集和玩法]
```

**资源目录固定到提交**。临时下载支持 Range，源站返回完整文件时重新写入。设置页主动更新时验证 RSA 签名和兼容摘要。包名、核心文件、依赖图或映射不兼容时要求更新客户端。新清单在全部下载完成后才写入，重启生效，避免运行中混用两个版本。

## 🔎 RevGame 的接入记录

[框架实现](https://github.com/Yokino337088/Revolution/commit/9b6c8c0) 已通过 RevGame 的 Unity 脚本编译。两平台各 125 个 AB，精简目录各保留 99 个；回收交付副本后各 253 个原件和清单均通过核对。设备断网、掉线恢复和冷启动仍需以具体签名成品验收。[发行步骤](https://github.com/Yokino337088/RevGame/wiki/Full-与-Lite-首包交付)
