🧭 **先在你已经打开的 Edge 中选中被测标签页，再让 RevMCP 接手。** Revolution Edge 可以采集该页的内容和媒体地址，也能把玩家输入、RevGM 和 WebGL 帧时放到同一段测试计划中。 [扩展安装与命令说明](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Plugin/edge/README.md)

## 🖱️ 第一次怎样接通

1. 📌 **加载扩展。** 到 Edge 的扩展管理页启用「开发人员模式」，选择仓库 `Plugin/edge`。Windows Edge 的「加载解压缩的扩展」入口可以直接读该目录中的清单。 [Microsoft Edge 侧加载步骤](https://learn.microsoft.com/en-us/microsoft-edge/extensions/getting-started/extension-sideloading)
2. 🔌 **用项目的 RevMCP 启动本机转发。** 在 Revolution 仓库执行 `py -3 Revolution.RevMCP/rev_mcp.py --runtime-endpoint <绝对路径>/runtime.json edge-bridge`。进程会生成一份给扩展用的配对码和一份给 RevMCP 用的连接文件。
3. 🎮 **在目标页配对并绑定。** 要运行鼠标、键盘或触控时勾选「允许向此标签页发送玩家输入」。授权时 Edge 会显示调试提示，测试中的坐标以提示出现后的页面尺寸为准。
4. 🧪 **从 `rev_discover` 开始。** 把连接文件交给 `rev_bind`，先用 `web.target` 核对地址，再用 `web.viewport` 看画布尺寸。普通网页可以用 `web.capture` 读采集结果。Unity 测试页还会报告真实注册的 GM 和运行时动作。 [接线与输入示例](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Plugin/edge/README.md)

## 🎮 一次输入之后，怎样确认游戏真的执行了

🔎 **扩展回执只能证明浏览器接收了输入。** 比如模拟玩家加速滚轮、打开选关或接受奖励后，用项目已有的只读状态确认当前屏幕、资源和计数。**“没有调查，没有发言权”** 放在这里就是先拿到本次运行的状态变化，再说测试通过。

```mermaid
sequenceDiagram
    participant M as RevMCP
    participant R as 本机转发
    participant E as 已绑定的 Edge 标签
    participant G as Unity 画布
    M->>R: runtime.capabilities
    E->>R: 领取同一文档的请求
    E->>G: 查实际运行时动作与 GM
    G-->>M: 真实注册目录
    M->>E: web.input 输入序列
    E->>G: 通过浏览器输入发给页面
    M->>G: 经同一连接查询 GM 或实际状态
    G-->>M: 可断言的业务回执
    M->>E: finally 清理采样
```

📊 **性能取自同一个画布。** 先保证页面可见，再用 `web.frames.start` 和 `web.frames.stop` 读取绘制帧数、帧间隔 P95/P99 和慢帧。P95 是约 95% 的样本所在的帧时上限。窗口被隐藏、画布尺寸变化或溢出后，先看 `valid`，再决定这段数据能否用于比较。 [Revolution WebGL 帧采样](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Skills/revolution-framework/references/webgl-delivery.md#浏览器页内开发桥)

## 🧭 从自动开页开始一轮测试

📄 **配对成功即可打开浏览器里的测试标签页。** 用 `web.tab.open` 取得 Edge 分配的 `tabId`，用 `web.tab.state` 读地址与加载状态。回到后台可设 `active: false`。同一套动作覆盖前进、后退、刷新、切换、移动、复制、固定、静音、缩放和分组。 [Microsoft Edge 可用接口](https://learn.microsoft.com/en-us/microsoft-edge/extensions/developer-guide/api-support) · [RevMCP 标签页命令表](https://github.com/Yokino337088/Revolution/tree/main/Plugin/edge#自动打开和管理标签页)

🎮 **测试新页面前先绑定新文档。** 在扩展面板允许该网站的测试标签页自动绑定后，计划通过 `web.tab.bind` 访问加载完成的页面。使用 `waitFor: "revolution"` 会等到实际画布提供测试桥，随后 RevMCP 重读该页的 GM 和业务目录。重新加载会换掉旧文档，浏览器配对还可以继续关页、另开页或重新绑定。 [浏览器与文档的绑定实现](https://github.com/Yokino337088/Revolution/blob/main/Plugin/edge/background.js)

🧹 **用开页回执中的 `tabId` 收尾。** 把 `web.tab.close` 放在 `finally`，测试失败也会回收本轮打开的页。关闭用户手动加入的已有页面时要在该步骤明确确认。换页绑定失败后，计划里的游戏清理步骤也要核对绑定结果，避免将 GM 发给先前的文档。 [开页到关页的完整计划](https://github.com/Yokino337088/Revolution/blob/main/Plugin/edge/README.md#自动打开和管理标签页)

🧪 **回归核对了导航回执与重新绑定的顺序。** worker 接口用例跑过无绑定时开页、自动绑定授权网站、跨站跳转后拒绝未经授权的文档，以及关闭测试页后继续管理浏览器。RevMCP 计划用例核对换页后重新发现 GM、绑定失败时只回收本轮标签页、实际目录不允许时拒绝循环调用。 [worker 回归](https://github.com/Yokino337088/Revolution/blob/main/Plugin/tests/test_edge_worker.mjs) · [接线和计划回归](https://github.com/Yokino337088/Revolution/blob/main/Revolution.RevMCP/tests/test_edge_bridge.py)

## 🔧 成功、失败与重入

🧩 **输入绑定和一次操作各有自己的收尾。** 扩展绑定时确认标签页和文档；每段输入结束时松开按键及触点。关闭、刷新或导航会撤销该文档的绑定。转发器为每笔请求保留同一个身份，只有确认已经领走才可删除回执。取消和超时仍指向原请求。 [浏览器文档绑定](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Plugin/edge/background.js) · [本机转发实现](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Revolution.RevMCP/revmcp/edge_bridge.py)

🧪 **回归覆盖了身份隔离、真实回环协议和输入收尾。** 53 项 RevMCP 回归包含拒绝错误来源、查询实际目录、取消原工单及换页拒收迟到结果。Edge 输入协议回归验证按下、拖动、滚轮、组合键、文字和触控序列，以及在第一笔操作前拒绝非法坐标。用户浏览器中的端到端回执要以现场绑定后实际运行的结果为准。 [RevMCP 回归](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Revolution.RevMCP/tests/test_edge_bridge.py) · [Edge 输入回归](https://github.com/Yokino337088/Revolution/blob/704518239f1513ad73a72b3b6a7866efafa370a3/Plugin/tests/test_edge_input.mjs)
