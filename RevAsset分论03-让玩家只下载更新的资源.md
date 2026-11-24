活动公告只改了几个字，玩家再次打开游戏时，不需要重下一整套素材。**RevAsset 用文件内容的指纹认出已经有的包，下载并校验真正缺少的那部分。**

## 🔏 先准备可信的发布入口

1. 打开「构建与发布」，展开「签名发布」，点「生成发布密钥」。把私钥文件存到项目目录之外。它负责给发布文件签字，构建机器在需要时选择它。面板会把公钥写进项目，玩家端用公钥检查签名。
2. 到「项目设置 → 更新频道」填写 **发布目录 URL**，例如 `https://cdn.example.com/game/windows`。频道（游戏检查指定平台资源版本的线上目录）必须能取到 `channel.json` 以及它引用的目录和对象。需要启动后自动检查时开启同一分组里的选项。
3. 使用与已安装 App 一致的资源包名、目标平台和应用兼容代号。改资源内容时提高发布序号，例如从 `1` 到 `2`，内容版本可从 `1.0.0` 到 `1.0.1`。

## 生成并部署更新

🧰 在「签名发布」选中私钥并点 **构建并签名发布**。这会生成可部署的产物。控制台流水线也可以调用同一构建入口。下面在 RevCLI 所在目录运行，例子中的绝对路径需要替换为当前工程与私钥的位置。

```powershell
python rev.py --project G:/Work/MyGame --mode live revasset plan --limit 10
python rev.py --project G:/Work/MyGame --mode live revasset build --target StandaloneWindows64 --version 1.0.1 --revision 2 --no-builtin --signing-key-path C:/secure/revasset-private.xml
```

| 产物 | 部署顺序与作用 |
| --- | --- |
| `objects/` | 先上传原生 AB。文件名是内容摘要（文件内容的指纹），相同内容可以复用。 |
| `catalogs/` | 上传版本目录。它记录每个地址和资源包的关系。 |
| `channel.json` | **最后替换**。这是客户端找当前发布版本的入口，保留短缓存或重新验证。 |

CDN（就近提供下载的分发服务）支持 HTTP Range（从文件的某个字节继续下载）时，可利用已经下载的部分继续接收。有新文件到达之前，应用仍能用旧版完整资源。

## ✅ 安装完成后确认新版真的生效

- 用 `RevAsset.UpdateAsync()` 等待完整更新。查看回执里的已下载、已复用和是否安装。也可用开发态 `revasset.download` 发起，再查 `revasset.status`。
- **安装与生效是两步。** 下一次启动会装配已安装的版本。运行中等旧页面和资源租约（记录谁还在用的引用）退出，用 `RevAsset.TryActivateInstalled()` 激活。返回成功后再读取实际新内容。
- 本地回退调用 `RevAsset.RollbackInstalled()`，再按同样方式在空闲交接点装配或重启。线上要退回旧内容时，用更高发布序号重新签发该内容。

在 Windows 的真实 AB 样例中，五个包只变动了一份。更新复用了四个包，断点续传后的实际接收量是 606 字节。坏签名和坏包均保留了可用版本，关域后切换并成功回滚。 [已发布的实测案例](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/RevAsset/%E8%B5%84%E6%BA%90%E7%83%AD%E6%9B%B4%E6%96%B0%E5%A6%82%E4%BD%95%E5%AE%89%E5%85%A8%E6%8D%A2%E7%89%88.md)

[返回 RevAsset 目录](https://github.com/Yokino337088/Revolution/wiki/RevAsset) · [用清单验收](https://github.com/Yokino337088/Revolution/wiki/RevAsset%E6%80%BB%E7%BB%93)
