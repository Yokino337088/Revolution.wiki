[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 工具说“调用完成”，可这句话是哪次工单的？同一个资源名到底从哪个根目录生成？先把这两条记录对齐。

**动作查工单，资源查生成源。靠猜出来的路径迟早找不到文件。**

📖 借《反对本本主义》的办法看这一步。定位从现场记录开始。 [篇目与出处](https://www.12371.cn/2012/08/10/ARTI1344592797863461.shtml)

## 🧭 为什么这样设计

🛠️ 实时活动保留请求阶段与结构化结果，生成路径沿项目实际资源根和配置生成。诊断记录与生产内容各有用途，写明实际动作、结果和生效路径。

## 🚀 照着做一遍

1. 🎯 在允许的开发场景打开活动窗口，按工单和阶段读取需要的记录。
2. 🎯 查资源配置与实际 AssetDatabase 路径，沿正式的映射和生成入口更新。
3. 🎯 核对日志关闭、动作失败与生成结果的真实状态。临时证据按项目目录约定归还。

## 🧩 RevGame 的实际代码

🔎 RevGame 的 RevMCP 活动收尾只保存所需证据，查询活动本身只保留摘要。资源生成从项目明确的 GameRes 根开始。 片段来自固定版本的源码，行上方是说明。

```python
# 同一次活动返回后进入终态上报。
def finish(self, ticket, response=None, error=None):
    """上报一次完成或失败，保留开始时的身份和步骤上下文。"""
    # 没有订阅票据时直接返回。
    if ticket is None:
        # 日常操作可以无活动记录。
        return
    # 取开始时的活动标识与计时起点。
    row, started = ticket
    # 统一处理缺回执情况。
    response = response or {}
    # 用真实返回和错误共同判定成功。
    success = not error and bool(response.get("success"))
    # 识别取消或超时类异常。
    cancelled = error and type(error).__name__ in ("RevCancelled", "KeyboardInterrupt", "TimeoutError")
    # 默认保留这次实际结果。
    result = response
    # 活动查询的结果本身包含日志，不能又把整份账本复制进账本，否则递归膨胀。
    # 如果这次动作是在查活动日志。
    if row.get("action") == "editor.activity":
        # 只写成功与条目数，避免把账本完整抄进自己。
        result = {"success": response.get("success"), "total": response.get("data", {}).get("total")}
    # 写入成功、失败或取消的最终状态。
    self.write(dict(row, state="Cancelled" if cancelled else "Succeeded" if success else "Failed",
                    # 记录从本次开始到结束的毫秒数。
                    elapsedMs=(time.monotonic() - started) * 1000,
                    # 限长保存真实返回消息。
                    message=safe_text(str(error) if error else response.get("message", "调用完成"), 512),
                    # 附实际错误类型或错误字段。
                    error=type(error).__name__ if error else response.get("error", ""),
                    # 保留可追查的工单号。
                    jobId=response.get("id", ""),
                    # 生成有上限的结果摘要。
                    resultJson=safe_text(json.dumps(safe_value(result), ensure_ascii=False, default=str), 8192)))
```

[activity.py · 第 73–90 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/Revolution.RevMCP/revmcp/activity.py#L73-L90)

```csharp
// 取得项目实际使用的 AB 构建配置。
ABBuildConfig config = ABBuildConfig.Instance;
// 定下本项目的真实资源根。
config.resRoot = "Assets/GameRes";
// 按已有标记收集。
config.markMode = ABMarkMode.ScanExisting;
// 打开未标记检查，后续由项目配置定义各路径处理方式。
config.checkUnmarkedAssets = true;
```

[GameResourceBuild.cs · 第 76–79 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/Editor/RevGame/ResourceBuild/GameResourceBuild.cs#L76-L79)

## 🧪 把结果拿回来

✅ 对一次正式动作核对开始、完成、工单和耗时。另查同一资源的已生成地址与实际资源映射是否对应。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%B4%BB%E5%8A%A8%E6%97%A5%E5%BF%97%E4%B8%8E%E7%94%9F%E6%88%90%E8%B7%AF%E5%BE%84%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [工程 Markdown](https://github.com/Yokino337088/Revolution/blob/main/Revolution.Document/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%B4%BB%E5%8A%A8%E6%97%A5%E5%BF%97%E4%B8%8E%E7%94%9F%E6%88%90%E8%B7%AF%E5%BE%84%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)
