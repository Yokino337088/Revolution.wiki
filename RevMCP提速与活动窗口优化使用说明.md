[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 想查一个 GM，先把整座仓库的接口塞给客户端。结果光读目录就花了一半时间。

**先缩小你要查的范围，再决定要多少证据。**

📖 “任何质量都表现为一定的数量，没有数量也就没有质量。” —— 毛泽东《党委会的工作方法》

🔎 把样本、单位和成功条件说到可以复算的程度。

## 🧭 为什么这样设计

🛠️ RevMCP 的发现可按目标和关键词过滤，再分页返回总数。默认轻量回执减少无关传输，活动窗口按项目流程查看真实耗时和工单。

## 🚀 照着做一遍

1. 🎯 用 rev_discover 指定 target、query 和 limit。要看后续结果再移动 offset。
2. 🎯 只在确实需要时读取完整契约、截图或长结果。用同一工单验证实际响应。
3. 🎯 比较工具耗时前固定工程、动作和冷热态，同时确认业务结果一致。

## 🧩 RevGame 所带 RevMCP 的真实分发实现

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

## 🔩 把它接进实际工程

🛠️ 把协议往返、业务实际等待、日志与截图生成分开统计。常规发现按目标与关键词分页，紧凑结果带够信息，跨帧业务仍按真实完成的时序跑。报告和图片放到确实需要的轮次。

| 阶段 | 怎么接 | 这一阶段交什么结果 |
| --- | --- | --- |
| 立口径 | 同一编辑器/Player、同一只读动作、相同轮数与负载。计时从调用开始到拿到对应结果。 | 比较条件能够复做。 |
| 缩范围 | 发现时传目标与关键词，需要后续证据才请求完整返回。 | 目录响应只包含当前任务必须的动作。 |
| 成批 | 稳定的只读或编辑器批处理事务可以合并。复杂 Play 用例交给 rev_run 实际等待与清理。 | 缩减往返后业务结果一致。 |
| 复测 | 分别观察活动窗口开关、截图和常规调用，记录分位数和失败。 | 明确收益来自哪个阶段。 |

### 🔎 读动作和长计划走不同路径

```python
# 直接调用工具沿自己的 schema 验证。
elif name == "rev_call":
    # 检查调用所需目标、动作和参数。
    validate(arguments, CALL_SCHEMA)
    # 下发一次真实动作并取回结果。
    result = self.hub.call(arguments["target"], arguments["action"], arguments.get("arguments", {}), arguments.get("confirm", False), token)
# 计划调用进入保留断言、清理和按需报告的路径。
elif name == "rev_run":
    # 先验证完整计划的包装约定。
    validate(arguments, RUN_SCHEMA)
    # 实际运行计划及对应证据流程。
    result = run_with_reports(self.hub, arguments["plan"], token)
    # 查看宿主是否提供安卓计划汇报。
    report_android = getattr(self.hub, "report_android_plan", None)
    # 宿主具备时才做对应汇报。
    if report_android:
        # 让安卓宿主使用已经得到的计划结果。
        report_android(result)
```

[server.py · 第 143–151 行](https://github.com/Yokino337088/RevGame/blob/01d6ebf1a58d88454f502f232f31ea00763476cc/RevGame_Client/UnityProject/Revolution.RevMCP/revmcp/server.py#L143-L151)

## 🔎 排错与验收

| 现场现象 | 先查哪里 | 通过要看到什么 |
| --- | --- | --- |
| 一次查询还是慢 | 分开检查有无重复初始化、发现、活动轮询或报告处理。 | 去掉无关工作后真实结果保持一致。 |
| 批次比单次少了状态 | 核对跨帧动作是否需要 until 或独立回读。 | 业务阶段一一对应。 |
| 窗口开启就抖 | 查可见列表预算、活跃订阅和上一轮积压。 | 关窗后停止采集，开窗仍可追完整动作。 |

## 📚 工程完整操作与 API 参考

### 先让 AI 做什么

日常入口是常驻 RevMCP，CLI 是 AI 执行、CI 与排障的兜底，不要求你先背命令。

直接说“检查当前工程的 RevMCP 调用延迟。记录冷调用、20 次稳态样本和活动窗口开关状态；不要改场景或停止我的 Play。解释卡在 Python、Unity tick 还是动作自身。”
更新要更新两端Python 服务更新后重启对应 MCP 会话；Unity 桥更新后等待编译完成。只换 Python，旧编辑器不会突然拥有新增能力。始终显式选择目标工程。

### 调用慢在哪里

不是给轮询数字多减几个零。一次普通查询曾包含三次 Unity 往返和无关图像报告工作。

旧路径发现全部 Editor → 发现 Play 才有的运行时 → 执行动作 → 每次查询也生成 HTML，扫描共享报告目录。新路径按目标查目录 → 普通 Editor 短缓存复用 → 每次真实执行目标动作 → 直接返回执行结果，用户明确要求时才在项目文档目录生成 HTML。

| 改动 | 约束没有消失 |
| --- | --- |
| Editor 能力说明缓存最多 2 秒 | 以 session、domainId 域代际、Play、暂停、编译、导入状态为键；变更、失败和显式 discover 后失效。Session 继续保留跨重载工单，domainId 单独变化。旧桥没有域字段仍受两秒上限约束。只缓存说明，不缓存业务结果。 |
| Editor 调用不再先查运行时；CLI 会话操作不先查 Editor | 目标能力仍需真实注册。GM/game 保留本局实时目录校验。 |
| Runtime 工单轮询 5ms → 20ms → 50ms 退让 | 只 GET 同一 request ID；取消/超时仍收尾，绝不重新 POST 变更。不是零延迟承诺。 |
| 按需导出报告 | 普通查询和计划直接返回结果。明确要求报告时只使用本次测试的必要画面。 |

Unity 主线程仍是边界空闲 Editor tick、导入、编译、AB/Player 构建及动作自身耗时仍可能占主要时间。没有把 Unity 变更并发化，也没有用第二个 batch Unity 绕过忙状态。

### 紧凑工具目录

项目注册了几百项能力时，不必在每次握手把所有工具描述都塞给模型。

可选 `--compact-tools` 只暴露三个稳定工具：`rev_discover`、`rev_call`、`rev_run`。**真实能力没有被删除**，AI 按关键词找需要的能力，再通过统一入口调用。默认仍保留全部动态工具，兼容旧配置。

AI / CI 连接参考以下路径相对仓库根目录。MCP 客户端需要固定路径时使用自己的配置，不写他人的机器路径。

```powershell
python Revolution.RevMCP/rev_mcp.py --project RevolutionFrameWork_Unity --compact-tools serve
```

```json
{
  "target": "editor",
  "query": "transform",
  "offset": 0,
  "limit": 20
}
```

上面的 JSON 是 rev_discover 参数，不是 rev_call 参数。空参数保留旧版完整发现；筛选返回 actionTotal/commandTotal 与分页位置，不丢 unavailable 原因。

紧凑模式 tools/list 不请求 Unity；第一次真正调用仍需连接并发现目标，冷启动要单独统计。需要逐动作按钮式工具列表时，省略该开关。

### 批量与计划怎么选

可以少往返，不能把“尚未完成”假装成“同帧完成”。

| 需求 | 选什么 |
| --- | --- |
| 多个允许的同步检查/编辑 | `batch.call`，最多 64 步，默认遇错停止，每步仍校验参数与确认。 |
| 点击 → 等界面 → GM → 断言 → 清理 | `rev_run`，保留等待、业务后置与 finally。 |
| Play/编译重载/测试/构建/运行时跨帧 | 专用动作和顺序计划，不塞进同步 batch；拒绝原因要保留。 |

```json
{
  "target": "editor",
  "action": "batch.call",
  "arguments": {
    "steps": [
      {"action": "editor.status"},
      {"action": "scene.list"},
      {"action": "ab.config"}
    ],
    "stopOnError": true
  }
}
```

禁止“重试”变成重放超时不代表没执行。先查原工单及副作用；不能重新提交新 ID 的删除、点击、GM、构建或资源修改来碰运气。

### 活动窗口为什么不卡整页

窗口还是记录目的、参数、结果和 GM；但没必要每个 GUI 事件都重新解释全部记录。

**可见记录**最近最多 500 条**日志流**最近最多 64 个 JSONL 文件**读取预算**每次 Poll 共用 256 KiB / 128 行**刷新节奏**250ms 检查；无变化不主动持续 Repaint

- 读取预算属于整次刷新，不再是每文件 256 KiB，积压分批消化，轮转避免单个 Agent 独占。
- 复用读缓冲、记录文件偏移和时间；未变文件不重复开流解析，半行中文 UTF-8 等下一次补完整。
- 开始/结束事件合并后缓存标题、用途、原始动作、搜索文本和 GUIContent；筛选改变才重建筛选结果。
- 缓存文字高度，以累计高度定位视口，只为屏幕内记录创建按钮。详情、复制、GM 识别与清空视图继续保留。
- OnGUI 不做日志磁盘读取；清空只清视图，不删除原始证据。窗口不通过 MCP 自我查询，不产生日志递归。

实时不等于一帧读完整个历史突发大量日志时分多次刷新追上。预算限制保护编辑器；不能把它说成“无限日志、零 GC”。

`editor.activity` 同样复用游标并有界补齐（单次最多8批，批间20ms软预算，不含筛选/摘要、不是硬期限）。返回 `pending`/`totalIsFinal`/`invalidLines`/`polls`/`scope`；积压时只读重查继续进度，不能拿首批 total 当完整账本。完整性只针对最近64流、新流尾部256KiB、最多500条的当前视图，不覆盖全部历史，半行和无效行不计入total。

### 实测口径与复测

以下是 2026-10-31 同一 RevGame 编辑器的只读样本，不是玩法 FPS。

| 同层对照 | 改前 | 改后 |
| --- | --- | --- |
| Server.call → Unity，12 次 mean | 1465.0ms | 354.3ms |
| 同 12 次 median | 1240.8ms | 190.3ms |
| 全部调用成功 | 12/12 | 12/12 |

这组均值耗时下降约 **75.8%**，中位数下降约 **84.7%**。所有冷调用和长尾都包含在均值里，不只挑最快的一次。原底层 RevClient 同环境 12 次 mean 200.1ms；它不是 MCP 层的改前值。

另跑真实 MCP stdio → Unity 20 次，mean 475.6ms、median 278.2ms；tools/list 989.0ms、第一条冷调用 2833.1ms。此轮没有同口径改前 stdio 样本，因此**不计算其加速倍数**。窗口开关和整机卡顿必须另外验收。

```powershell
python Revolution.RevMCP/tests/benchmark_unity.py --project RevolutionFrameWork_Unity --samples 20 --output .codex/work/mcp-benchmark/stdio.json
```

脚本只读 editor.status，不启动/停止 Unity，不改场景。保留全部样本、冷调用、mean、median、P95。不同工程、窗口状态或后台负载不能直接相减。明确指定输出时将采样数据放在项目忽略目录。公开报告使用相对路径。

窗口及新增能力的最终回归见 [本轮验证记录](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/%E9%AA%8C%E8%AF%81%E8%AE%B0%E5%BD%95/RevMCP%E6%8F%90%E9%80%9F%E4%B8%8EUnity%E6%89%A9%E5%B1%95%E9%AA%8C%E8%AF%81_2026-10-31.html)；未实测的图形交互与设备项在那里明确列出。

### 升级与故障排查

先区分 Python 服务版本、Unity 桥版本和实际业务执行耗时。

1. 更新 RevCLI 与 RevMCP，增量更新目标工程中的 Automation 桥和活动窗口，保留项目自定义接线与生成物。
2. 等 Unity 编译完成，检查 compilation/Console。重启对应 Python MCP 会话；需要紧凑模式再加 compact-tools。
3. 让 AI 按关键词发现一个新动作，再查询已存在的只读动作，核对实际返回，不用离线清单宣布升级成功。
4. 调用仍慢：先测底层与 MCP 两层，再分开窗口开关；长构建、导入和编译可能阻塞主线程，别删证据或强杀用户编辑器。
5. 目录失效或 session 变化：重新发现；失败不能自动重放。测试计划、取消和 finally 规则不变。

继续阅读：[通用 Unity 扩展](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E4%B8%8ERevMCP%E9%80%9A%E7%94%A8Unity%E6%89%A9%E5%B1%95%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [活动日志与生成路径](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%B4%BB%E5%8A%A8%E6%97%A5%E5%BF%97%E4%B8%8E%E7%94%9F%E6%88%90%E8%B7%AF%E5%BE%84%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html) · [完整 MCP 教程](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)。

📚 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%8F%90%E9%80%9F%E4%B8%8E%E6%B4%BB%E5%8A%A8%E7%AA%97%E5%8F%A3%E4%BC%98%E5%8C%96%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)
