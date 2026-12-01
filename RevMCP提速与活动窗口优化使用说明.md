[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 想查一个 GM，先把整座仓库的接口塞给客户端。结果光读目录就花了一半时间。

**先缩小你要查的范围，再决定要多少证据。**

📖 毛泽东在《党委会的工作方法》写道“胸中有‘数’”。用同口径数据交代情况。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ RevMCP 的发现可按目标和关键词过滤，再分页返回总数。默认轻量回执减少无关传输，活动窗口按项目流程查看真实耗时和工单。

## 🚀 照着做一遍

1. 🎯 用 rev_discover 指定 target、query 和 limit。要看后续结果再移动 offset。
2. 🎯 只在确实需要时读取完整契约、截图或长结果。用同一工单验证实际响应。
3. 🎯 比较工具耗时前固定工程、动作和冷热态，同时确认业务结果一致。

## 🧩 RevGame 的实际代码

🔎 RevGame 随工程同步的 RevMCP 会先过滤动作与 GM，再切分页，并报告本次总数。 片段来自固定版本的源码，行上方是说明。

```python
# 定位到发现工具调用。
if name == "rev_discover":
    # 先验证输入契约。
    validate(arguments, DISCOVER_SCHEMA)
    # 获得已绑定工程的实际发现结果。
    result = self.hub.discover(token)
    # 按照是否要求全量与是否指定筛选条件走过滤。
    if not arguments.get("full") or any(key != "full" for key in arguments):
        # 读目标类型和规范化关键词。
        target, query = arguments.get("target"), arguments.get("query", "").casefold()
        # 集中定义动作与命令的匹配方法。
        def matches(spec, kind):
            # 目标类型相符，名称或说明中还要包含关键词。
            return (not target or target == kind) and query in (spec.get("id", spec.get("name", "")) + " " + spec.get("description", "")).casefold()
        # 过滤普通动作。
        actions = [s for s in result["actions"] if matches(s, s["target"])]
        # 以 gm 类型过滤项目命令。
        commands = [s for s in result["commands"] if matches(s, "gm")]
        # 读本次需要跳过的条目数。
        offset = arguments.get("offset", 0)
        # 使用请求页大小，默认 20。
        limit = arguments.get("limit", 20)
        # 按照偏移与条数切出实际页。
        result = dict(result, actions=actions[offset:offset + limit], commands=commands[offset:offset + limit],
                      # 把筛选后的总数和分页条件交回客户端。
                      actionTotal=len(actions), commandTotal=len(commands), offset=offset, limit=limit)
```

[server.py · 第 130–142 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/Revolution.RevMCP/revmcp/server.py#L130-L142)

## 🧪 把结果拿回来

✅ 用同一项目查同一个关键词、同一页大小。记总数和单次回执大小，工具时延与实际渲染性能分别看。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%8F%90%E9%80%9F%E4%B8%8E%E6%B4%BB%E5%8A%A8%E7%AA%97%E5%8F%A3%E4%BC%98%E5%8C%96%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)
