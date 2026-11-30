🎮 **直接说你要做什么，Codex 会按任务找技能。** 说“修 Boss 特效穿帮，在安卓手机跑一遍测 P95，再写进 Wiki”，它就能找到技术美术、安卓接线、性能、业务回归和写 Wiki 的入口。P95 用毫秒表示，约 95% 的帧间隔都在这个时长以内。

## 🧭 从一句需求到几个阶段

🔎 先按用户要的结果和当前工程选一个主技能。后来发现瓶颈在贴图，或修完要进 Play，再用对应技能接上。各阶段沿用同一个问题和证据，例如把修前暴露的棋格、实际触发的招式和修后截图连起来。

| 直接这样说 | 对应入口 |
| --- | --- |
| 大厅加竖屏设置窗口，绑按钮，进 Play 看返回和重进 | 框架开发、Unity 编辑器操作、真实业务验证 |
| 修 Boss 特效，低端安卓测掉帧，最后写复盘 | 技术美术、安卓真机连接、固定负载采样、业务验证、Wiki |
| 更新普通 AB，生成安卓测试包，项目不用 RevAsset | 现有的框架分包与 RevCLI 出包 |

🧩 **用户点名的技能优先。** 例如 `只用 $revolution-ta` 会把本轮候选收窄到技术美术。项目使用 StoryBook 时沿现有故事入口，使用原生 AB 时沿现有分包入口。 [全部技能的联动表](https://github.com/Yokino337088/Revolution/blob/e1279a7937aa840bc618c91ab3495f488a5a4b53/Skills/revolution-workflow/SKILL.md)

## 🔔 插件怎么帮忙

💬 Codex 自己可以看技能描述并选用合适的技能。插件启动时提供项目入口，每次用户提交请求时再运行一个钩子（Codex 接到这条消息时运行的小程序），把符合本轮需求的技能名和现行文件路径交给 Codex。说法不在规则里时，Codex 继续根据原句及技能描述判断。 [Codex 技能](https://learn.chatgpt.com/docs/build-skills) · [Codex 钩子](https://learn.chatgpt.com/docs/hooks)

🏠 两个插件同时装在 RevGame 时，由 RevGame 负责提示，优先找仓库内的技能。RevCLI 负责编辑器操作，RevMCP 负责 Play 业务验证。启动 Play、构建、安装和发布都要沿用项目规则及当轮授权。 [共享路由源码](https://github.com/Yokino337088/Revolution/blob/e1279a7937aa840bc618c91ab3495f488a5a4b53/Plugin/hooks/skill_routing.py)

## 🧪 这次怎么验证

🖥️ 在 Windows 用两个插件清单里实际登记的命令输入同一句 Boss 真机测试需求，都找到了对应的 5 个技能文件。还在 RevGame 仓库根和 Unity 子目录分别检查，只有项目插件给出提示，出安卓包的示例保留了原生 AB 链路。

✅ 插件回归 17 项、Android 工具回归 10 项通过。测试覆盖任务同时涉及多个技能、明确点名、排除 RevAsset、旧 StoryBook 与 Gal 的分流、无关任务以及 RevGame 的 Play 通道。 [Codex 插件校验记录](https://github.com/Yokino337088/Revolution/actions/runs/46467184144)

🔄 插件版本是 Revolution `0.9.33` 和 RevGame `0.1.15`。已有客户端更新到这两个版本后，在 Codex 审核新版钩子，再开会话即可使用。 [官方插件发布提交](https://github.com/Yokino337088/Revolution/commit/911cc089b0ad68fb74775590d941fb067e426b51) [RevGame 同步提交](https://github.com/Yokino337088/RevGame/commit/47e3035ebbfafda93c869f652065f454943b144f)
