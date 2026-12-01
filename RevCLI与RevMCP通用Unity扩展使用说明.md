[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 一次建十个对象，第九个配置错了。留下八个半成品，下一次重试只会把场景搞得更乱。

**一批修改认一个目标。失败回滚本批对象，成功留下能验证的场景。**

📖 “要产生好的音乐，十个指头的动作要有节奏，要互相配合。” —— 毛泽东《党委会的工作方法》

🔎 先把依赖和交接排清楚，每一步走到位再交下一步。

## 🧭 为什么这样设计

🛠️ 通用编辑器动作将用户输入转成受控的对象、组件、布局和场景修改。目标场景、父节点和 Undo（Unity 的撤销记录） 在执行之前设定，失败路径负责撤回本轮已创建的节点。

## 🚀 照着做一遍

1. 🎯 按实际编辑器发现 scene.compose 等动作，先明确场景、父节点和组件字段。
2. 🎯 将对象树交给项目 RevCLI。收到结果后用只读查询核对对象层级或具体属性。
3. 🎯 在隔离场景准备一份失败输入。确认本批未留下半成品，完整成功后再按授权保存。

## 🧩 RevGame 框架快照里的编辑器动作实现

🔎 这是 RevGame 正式随框架同步的编辑器动作实现。它把同一批新增对象登记在同一个 Undo 组里。 片段来自固定版本的源码，行上方是说明。

```csharp
// 开始一个独立的撤销组。
Undo.IncrementCurrentGroup();
// 保留这批修改对应的撤销编号。
int undoGroup = Undo.GetCurrentGroup();
// 记录本次成功创建过的对象。
var created = new List<GameObject>();
// 后面将返回完成的真实节点。
List<NodeSpec> all;
// 修改阶段有自己的失败收尾。
try
{
    // 向已核对的目标场景构建整棵树。
    all = BuildGraph(roots, parent, destination, created);
    // 将实际创建的对象纳入 Unity Undo。
    foreach (GameObject go in created) { Undo.RegisterCreatedObjectUndo(go, "Revolution Automation Compose"); }
    // 完成后合并成一个可撤消的一批。
    Undo.CollapseUndoOperations(undoGroup);
}
// 失败时处理已经创建的部分。
catch
{
    // 只清理本次记录的对象。
    foreach (GameObject go in created) { if (go != null) { Object.DestroyImmediate(go); } }
    // 让调用方拿到原失败原因。
    throw;
}
// 成功装配后标记实际场景已修改。
EditorSceneManager.MarkSceneDirty(destination);
```

[RevAutomationWorld.cs · 第 142–157 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/RevGame.Unity/Assets/Revolution/Editor/RevAutomation/RevAutomationWorld.cs#L142-L157)

## 🧪 把结果拿回来

✅ 先建一棵小树，核对层级和 Undo。再让一个组件配置故意不合法，确认本批创建结果已撤回，原对象不受影响。

## 🔩 把它接进实际工程

🛠️ 通用动作先预检对象、资源和权限，成功提交为可撤销操作。失败时回滚这批创建的东西。复用场景对象的引用用同批内解析，持久资产按路径回读。RevGame 编辑器阶段的调用从项目 RevCLI 发送。

| 阶段 | 怎么接 | 这一阶段交什么结果 |
| --- | --- | --- |
| 选目标 | 发现在线编辑器能力。确认 scene、parent 与要编辑的 Prefab。 | 绝对路径、目标场景和对象身份能对应上。 |
| 组装 | 把节点、变换、组件、属性和同批引用放成一份请求，使用有 schema 的动作。 | 每个对象在本批中有可回查的路径。 |
| 提交 | 检查返回对象数和创立清单，完成场景或资产保存。 | 停用再重开还能读到正确结构。 |
| 验错 | 让一个引用或字段刻意无效，验证创建批原子回滚；有用户对象时只核对它仍在。 | 失败后本批对象数回到起点。 |

### 🔎 对照父对象和目标场景

```csharp
// 按当前动作 schema 解析整棵对象树。
var roots = ParseRoots(request);
// 取得目标工作区和场景选项。
var p = RevAutomationEditorOptions.Read(request);
// 解析已有父节点。
Transform parent = RevAutomationWorkspace.Parent(p.parent);
// 定位实际想写入的场景。
Scene scene = RevAutomationWorkspace.FindScene(p.scene);
// 父对象所在场景与显式场景矛盾时在创建前拒绝。
if (parent != null && !string.IsNullOrEmpty(p.scene) && parent.gameObject.scene != scene) { throw new ArgumentException("parent 与 scene 不一致"); }
// 选定唯一目的场景给后续批次。
Scene destination = parent != null ? parent.gameObject.scene : scene;
```

[RevAutomationWorld.cs · 第 135–140 行](https://github.com/Yokino337088/RevGame/blob/01d6ebf1a58d88454f502f232f31ea00763476cc/RevGame_Client/UnityProject/RevGame.Unity/Assets/Revolution/Editor/RevAutomation/RevAutomationWorld.cs#L135-L140)

## 🔎 排错与验收

| 现场现象 | 先查哪里 | 通过要看到什么 |
| --- | --- | --- |
| 节点跑到另一个场景 | 检查 parent 实际所在 scene 和请求指定的 scene。 | 提交前就能报告冲突。 |
| 材质写入后显示异常 | 核对实际 Shader、属性类型和生效 Renderer。 | 对象实际使用本轮提交的属性。 |
| 失败还留下半棵树 | 复核这批创建集合及失败清理分支。 | 同场只剩提交前已有内容。 |

## 📚 工程完整操作与 API 参考

### 先用一句话

用 RevCLI 发现并调用实际的编辑器接口。进入 RevGame 的 Play 后用 RevMCP 验证业务。

搭建场景“在指定场景里创建 Cube，设置世界位置和局部缩放，读回确认正确。不要覆盖我的场景，临时对象做完清理。”
调整材质“查这份材质真实 Shader 属性，克隆一份再改颜色；保留原件和 GUID，给我读回结果及实际画面。不存在的属性请明确报错。”

这两件事都走 Unity 正常 API、Undo/Prefab 规则与资产保存链，不是改 YAML，也不是让 AI 随意执行 C#。

### 现有与新增能力

不是推倒旧工具。原有编辑器、游戏、资源与测试入口保留，再补高频缺项。

| 领域 | 覆盖 | 本轮变化 |
| --- | --- | --- |
| 场景 / 层级 | list/open/new/save/close/active/hierarchy | 保留，未保存内容保护不变。 |
| 对象 / 组件 | 查找、创建、复制、父子关系、序列化读写、类型发现、增删组件 | 新增 `gameobject.primitive`、`transform.get/set`。 |
| 资产 / Importer / Prefab | 资产查询、创建、复制、移动、删除、导入配置；Prefab 创建、实例化、读写 | 保留 GUID、序列化与目标不覆盖约束。 |
| Shader / 材质 | 真实 Shader 发现与材质类型化属性操作 | 新增 `shader.list`、`material.inspect/create/clone/set`。 |
| 设置 / Console / 测试 / 构建 | 项目设置、编译诊断、Test Runner、平台切换、Player 构建 | 保留最终结果、零测试失败、真实 BuildReport。 |
| 游戏 / GM / UI / 性能 | 本局注册、EventSystem UI、截图、断言、清理、Player 会话与采样 | 沿用原链；本轮不是玩法或目标设备性能升级。 |
| AI 工具层 | 统一发现/调用/计划、显式外部 CLI | 短能力缓存、按需目录与紧凑模式；活动窗口虚拟化。 |

新增动作先由 Unity 注册，CLI 清单与参数类型同步，MCP 自动暴露。清单存在不等于旧编辑器已安装；以目标工程的实时 capabilities 为准。

### 原始体与三维变换

不再让 AI 猜 m_LocalPosition 等序列化字段，直接表达 Unity 坐标语义。

| 动作 | 参数 | 结果 / 拒绝边界 |
| --- | --- | --- |
| gameobject.primitive | type、name；可选 parent、scene | Cube/Sphere/Capsule/Cylinder/Plane/Quad 六种公开名称；真实 Mesh/Renderer/Collider、Undo。父节点与场景不一致、非法类型或缺名字先拒绝。 |
| transform.get | id 或 objectPath；可选 scene | 世界/局部位置、Euler、Quaternion、局部缩放、lossyScale、父节点和目标身份。 |
| transform.set | id/objectPath/scene、space、position、eulerAngles、localScale | space=local/world；position/eulerAngles 三项有限数字；localScale 始终局部。所有参数预检，支持 Undo、Prefab override 和场景 dirty。 |

```json
{
  "target": "editor",
  "action": "gameobject.primitive",
  "arguments": {"type": "Cube", "name": "PreviewCube"}
}
```

```json
{
  "target": "editor",
  "action": "transform.set",
  "arguments": {
    "id": "<创建结果里的当次ID>",
    "space": "world",
    "position": [1, 2, 3],
    "eulerAngles": [0, 45, 0],
    "localScale": [1, 1, 1]
  }
}
```

局部缩放不等于世界缩放父节点有缩放时，世界位置需逆变换。零缩放父节点不可逆，直接拒绝；不靠写出 NaN 或“看起来差不多”完成操作。单次参数中有坏字段，不能先改其它字段。

根 Prefab 实例 Transform 的位置/旋转是 Unity 的默认 override。验收时要按该语义检查实际 PropertyModifications；排除默认 override 的查询不能证明修改没被记录。Undo 支持对象变换，但不代表磁盘资产创建可以撤销。

### Shader 和材质

先查声明，再按类型改。错误拼写、错误纹理或未知关键字不能把材质改到一半。

| 动作 | 参数 | 用途 |
| --- | --- | --- |
| shader.list | query、offset、limit（1..500） | 查询资产与当前已加载 Shader 名、路径、supported 与 findable。创建/切换材质选 findable=true；可见的编辑器私有名称不一定能被 Shader.Find 解析，不声称列全未加载内置 Shader。 |
| material.inspect | path | Shader、类型化属性、关键字、renderQueue；只读 Assets/Packages 中现存 .mat。 |
| material.create | path、shader | 按真实 Shader 名创建新的 .mat；父目录需存在，不覆盖。 |
| material.clone | path、destination | 克隆到新 .mat，源资产与其 GUID 不变，不覆盖目标。 |
| material.set | path；可选 shader、properties、renderQueue、enableKeywords、disableKeywords | 候选材质完整预检后修改原件并保存，支持 Undo，空修改拒绝。 |

**Float / Range**有限数字，Single 范围**Int**Int32 整数，不接受小数或 bool**Color / Vector**四项有限数字数组**Texture**资产路径或 null，纹理维度须匹配

```json
{
  "target": "editor",
  "action": "material.set",
  "arguments": {
    "path": "Assets/Materials/Preview.mat",
    "properties": {"_Color": [0.2, 0.6, 1.0, 1.0]},
    "renderQueue": -1
  }
}
```

例子只适用于声明了 `_Color` 的 Shader。实际属性名从 inspect 读取。renderQueue 为 -1..5000，-1 继承 Shader；关键字必须存在于该 Shader 的局部 keywordSpace，同一关键字不能同时启用和禁用。

不正确逐个改源材质 → 最后才发现纹理类型错误 → 源件已部分污染；用 Renderer.material 无意克隆一堆材质。当前做法所有试写在候选副本 → 预检名称、类型、维度、关键字、队列及输出预算 → 一次提交源件 → 保存并读回。

材质创建/克隆是磁盘资产操作，不承诺 Undo；临时资产应通过已授权的 asset.delete 清理。Shader.isSupported 与属性读回不能替代目标平台编译或真实画面验证。

### AI 正确操作流程

省往返，不省身份、权限和后置验证。

记录现场→发现接口→查询预检→受控修改→读回 / 清理

1. 明确 --project；记录 scene.list、dirty、Play、选择。不替换未保存场景，不改用户包源/编辑器版本。
2. 新版 rev_discover 支持 target/query/offset/limit，旧版使用空参数。每次返回的对象 ID 有会话寿命，重载后重新查。
3. 先 get/inspect 判断目标、类型、属性和可写性，再用精确参数操作。资产用相对 Assets 路径，禁止越界、目录链接写入和已有目标覆盖。
4. 同步步骤可 batch；编译、Play、构建、测试及运行时跨帧保留顺序计划等待。失败不重放变更。
5. 读回值、数量、身份、GUID、保存状态；实际测试加断言和 finally。临时件清理，永久编辑保留。
6. 视觉要求交真实截图/动态 GIF。纯规则测试明确视觉未执行，不能把 transform.set 成功写成“画面正确”。

### CLI、MCP 与 Skill

同一 Unity 入口可以由 CLI 与 MCP 调用，复杂参数优先 JSON，别让 shell 改坏中文或数组。

从仓库根目录，供 AI/CI 使用：

```powershell
python Revolution.RevCLI/rev.py --project RevolutionFrameWork_Unity --mode live call transform.set --json transform.json
python Revolution.RevMCP/rev_mcp.py --project RevolutionFrameWork_Unity call editor material.inspect --json material.json
python Revolution.RevMCP/rev_mcp.py --project RevolutionFrameWork_Unity --compact-tools serve
```

参数文件就是对应动作的 arguments 对象，不包外层 target/action。MCP 调用则使用上面的完整对象。

新增框架 Skill：`Skills/revolution-unity-editor/`。复制完整目录到项目 Agent 的 skills 目录，例如 `.codebuddy/skills/` 或 `.codex/skills/`。**它负责通用编辑器操作**；玩法架构继续用 revolution-framework，游戏业务测试用 revolution-ai-automation，性能归因用 revolution-performance。

Skill 包含按任务选动作、三维对象与材质配方、Prefab 默认 override、按需发现和少往返、Undo/清理及边界。不安装参考工具的二进制，不改用户 Agent 的认证配置。

### 参考工具与边界

参考强项是明确命令、可组合批量、工作流技能和广泛编辑器覆盖；这里采用设计思路，不整包复制。

本轮保留现有业务测试、AB/导表、运行时与 Player 能力，并补三维对象和材质/Shader两个高频操作域。没有为了“看起来一样强大”开放任意 C# 或 shell 执行，也没有把未验证功能写成完成。

| 状态 | 领域 |
| --- | --- |
| 现有覆盖 | 场景、对象/组件、资产/Importer、Prefab、设置、Console、测试、构建、UGUI、GM、Player。 |
| 本轮新增 | 原始体、local/world变换；Shader发现、材质读取/创建/克隆/类型化修改；低延迟目录与窗口优化。 |
| 未扩展/未宣称等价 | 任意脚本执行、Terrain/Tilemap、动画/Timeline编辑器、第三方插件全集、Android设备控制等。 |
| 验收边界 | Python回归、Unity编译/Test Runner、实际MCP与窗口采样分别报告；属性与规则通过不等于全部场景画面或目标设备通过。 |

最终覆盖、首次失败与修正见 [本轮验证记录](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/%E9%AA%8C%E8%AF%81%E8%AE%B0%E5%BD%95/RevMCP%E6%8F%90%E9%80%9F%E4%B8%8EUnity%E6%89%A9%E5%B1%95%E9%AA%8C%E8%AF%81_2026-10-31.html)。调用速度与窗口使用方式见 [提速与活动窗口优化](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevMCP%E6%8F%90%E9%80%9F%E4%B8%8E%E6%B4%BB%E5%8A%A8%E7%AA%97%E5%8F%A3%E4%BC%98%E5%8C%96%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)；完整基础接口见 [自动化工具使用说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/Revolution%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)。

📚 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E4%B8%8ERevMCP%E9%80%9A%E7%94%A8Unity%E6%89%A9%E5%B1%95%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)
