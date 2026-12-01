[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 一次建十个对象，第九个配置错了。留下八个半成品，下一次重试只会把场景搞得更乱。

**一批修改认一个目标。失败回滚本批对象，成功留下能验证的场景。**

📖 毛泽东在《党委会的工作方法》写道“学会‘弹钢琴’”。同时发生的事要配合，交接时按明确节奏来。 [篇目与出处](https://news.12371.cn/2016/02/25/ARTI1456354051355105.shtml)

## 🧭 为什么这样设计

🛠️ 通用编辑器动作将用户输入转成受控的对象、组件、布局和场景修改。目标场景、父节点和 Undo（Unity 的撤销记录） 在执行之前设定，失败路径负责撤回本轮已创建的节点。

## 🚀 照着做一遍

1. 🎯 按实际编辑器发现 scene.compose 等动作，先明确场景、父节点和组件字段。
2. 🎯 将对象树交给项目 RevCLI。收到结果后用只读查询核对对象层级或具体属性。
3. 🎯 在隔离场景准备一份失败输入。确认本批未留下半成品，完整成功后再按授权保存。

## 🧩 RevGame 的实际代码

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

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E4%B8%8ERevMCP%E9%80%9A%E7%94%A8Unity%E6%89%A9%E5%B1%95%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)
