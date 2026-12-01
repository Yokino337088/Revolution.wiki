[框架使用说明](https://github.com/Yokino337088/Revolution/wiki/%E6%A1%86%E6%9E%B6%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E)

⚡ 窗口写着 Hold on，项目到底卡住还是在压图？先看真实进程、桥接心跳和当前工单。

**连接靠在线证据。重开一个窗口解决不了正在运行的工单。**

📖 借《反对本本主义》的办法看这一步。定位从现场记录开始。 [篇目与出处](https://www.12371.cn/2012/08/10/ARTI1344592797863461.shtml)

## 🧭 为什么这样设计

🛠️ RevCLI 面向一个明确的工程。已有在线编辑器就用 live 读状态，启动路径复用就绪窗口并保留日志。连接后才能对照注册表执行制作、导入和编译。

## 🚀 照着做一遍

1. 🎯 在工程根显式传 --project。先走 doctor 或 editor status，查实际编辑器与桥接。
2. 🎯 需要重新建立连接时用 connect，读取状态、步骤和错误。编辑器仍开着时，核对正在导入、编译还是有用户工单。
3. 🎯 连接后用实际注册的制作命令。修改代码走 refresh、重编、等待与对应编译回执。

## 🧩 RevGame 的实际代码

🔎 RevGame 随工程维护的 RevCLI 实现先尝试复用当前图形编辑器。工程打开而桥接没就绪时会把问题报出来，让人有处查。 片段来自固定版本的源码，行上方是说明。

```python
# 读取该工程已经发布的桥接端点。
endpoint = self.endpoint()
# 已有图形编辑器时优先复用。
if endpoint and not endpoint.get("batchMode"):
    # 等待它真正就绪，并标明这是现存实例。
    return dict(self.wait_ready(), alreadyOpen=True)
# 另外检查工程是否已经被编辑器打开。
if self._editor_open():
    # 窗口在而桥接不可用时，提示查编译或已有操作。
    raise RevError("工程已打开但桥接未就绪。请先处理 Unity 编译错误，或等待当前操作完成。")
# 需要新开时才确定该项目的 Unity 路径。
editor = find_unity(self.project, self.unity)
# 准备自动化工作目录。
self.root.mkdir(parents=True, exist_ok=True)
# 给本次启动日志生成独立文件名。
log = self.root / ("launch-" + uuid.uuid4().hex + ".log")
# 按指定工程启动图形编辑器并记录日志。
process = subprocess.Popen([str(editor), "-projectPath", str(self.project), "-logFile", str(log)], cwd=self.project, shell=False)
```

[client.py · 第 508–516 行](https://github.com/Yokino337088/RevGame/blob/083838f919faf9deec5f14318a94526a3191e2b4/RevGame_Client/UnityProject/Revolution.RevCLI/revautomation/client.py#L508-L516)

## 🧪 把结果拿回来

✅ 先验证已打开的工程不会启动第二个实例，再从正常关闭的工程启动，看同一路径的窗口、桥接和编译结果。

📚 需要完整接口与平台细节时，沿工程使用说明继续读。 [工程网页说明](https://yokino337088.github.io/Revolution/%E8%87%AA%E5%8A%A8%E5%8C%96%E5%B7%A5%E5%85%B7/RevCLI%E5%85%A8%E9%93%BE%E8%B7%AF%E5%BC%80%E5%8F%91%E4%B8%8E%E9%87%8D%E5%90%AF%E8%BF%9E%E6%8E%A5%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.html)
