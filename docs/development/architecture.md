# 项目架构

先按 Core、Console、Godot、Tests 定位状态归属，再沿调用路径阅读。显示动画与观察接口不写入模拟规则。

## 工程分层

| 工程 | 职责 | 依赖 |
|---|---|---|
| `SandBoxSim.Core` | 世界、实体、行动、资源、生态、社会、事件与存档 | .NET BCL |
| `SandBoxSim.Console` | TUI、命令行模拟、统计、报告、PNG 与在线 HTTP 控制 | Core |
| `SandBoxSim.Godot` | 3D 场景、输入、界面、观察与游戏会话 | Core、Godot .NET SDK |
| `SandBoxSim.Tests` | 自带测试框架与行为、确定性、存档回归 | Core、Console |

Core 不依赖图形引擎；Console 和测试可通过 SDK 或 Roslyn csc 构建。图形客户端负责把玩家选择转换为正式干预，不以界面数字代替模拟状态。

Console 的 `Online/StepApi.cs` 管理调用者驱动的独立内核会话、版本和幂等回复；`HttpService.cs` 只负责 loopback HTTP、鉴权、限额和串行调度，不启动表现层或后台模拟时钟。外部 Python 控制器与效率/多轮证据驱动器位于 `tools/online.py`、`tools/efficiency.py`，协议与指标见 [在线控制与效率实验](online-efficiency.md)。

```mermaid
flowchart LR
    UI[界面与输入] --> Session[MainGame 会话]
    Session --> Core[Simulation 与正式干预]
    Core --> View[3D 场景 / 小地图 / 检查器]
    Core --> Console[命令行与运行输出]
    Core --> Save[核心存档]
    Session --> Meta[客户端元数据]
    Meta --> Save
```

## 目录与职责

Core 中 `Foundation` 提供配置、数学、随机数和基础数据；`World` 存储地块与建筑；`Agents` 存储人物与动物；`Systems` 承载行为和世界规则；`Pathing` 提供寻路；`History` 与 `Save` 记录事件与持久化状态。

| 文件 | 作用 |
|---|---|
| `MainGame.cs` / `MainGame.Play.cs` | 会话创建、时间推进、存档、干预与自由探索 |
| `MainGame.Interface.cs` | 主界面、布局和人物信息 |
| `HudStyle.cs` / `HudBevel.cs` / `HudButtonDetail.cs` | 炭灰配色、字体、面板边线与状态过渡；不读取材质图集作为 UI 背景 |
| `ResidentRig.cs` / `ResidentRig.HandPose.cs` | 真实动作的表现状态、工具收纳、肘腕求解与连续手部蒙皮驱动 |
| `ResidentPortrait.cs` | 独立 3D 肖像与旋转、缩放输入 |
| `BuildingPortrait.cs`、`HudSymbols.cs` | 独立建筑展示、悬停转向与概览/操作符号；静止预览缓存 |
| `MainGame.Operations.cs` / `MainGame.Notebook.cs` | 观察、人物关注和世界手记样式 |
| `WorldView3D*.cs` | 镜头、地形、实体、天气与风险表现 |
| `NatureModels*.cs` | 可复用几何、人物、动物与建筑组合 |
| `ProjectCatalog.cs` / `LandProjects.cs` | 历史 SDK 系统，当前客户端不加载或推进 |
| `ActionSystem.cs` / `BuildingSystem.cs` | 居民自主施工、材料消费与已建建筑的运行 |
| `ConstructionOrders.cs` | 保留的 SDK 直接建造事务，当前客户端没有委托入口 |
| `SettlementBlueprint.cs` | 历史 SDK 蓝图观察系统，当前客户端不推进 |
| `WildPlaces.cs` / `NatureModels.WildPlaces.cs` | 种子地貌、自然作用、地点手记与 3D 外观；由图形会话推进 |
| `WorldTrial.cs` / `WorldAlerts.cs` | 历史 SDK 系统，当前客户端不使用 |

上表中的客户端文件位于 `src/SandBoxSim.Godot`，规则文件位于 `src/SandBoxSim.Core/Systems`。

## 时间与会话

`Simulation` 按 tick 推进内核；图形会话的 `AdvanceWorld` 按日界拆分推进，仅更新模拟与荒野地貌；客户端已删除委托、工程、试炼和蓝图流程。高倍速仍处理每个日界。直接调用内核 `Tick` 不会执行图形会话的荒野日界作用。

## 地表状态与实验工具

`Tile.FootTraffic` 是持久化内核状态：实际移动与作业通过世界入口记录接触，小时恢复，资源与植被系统读取压实。存档 v4 和状态摘要包含该值。`WorldView3D` 的共享顶点、河岸曲线、材质贴图与草丛是只读表现，显示细分不会增加模拟格子。

`WorldView3D.Surface.cs` 根据地形、湿度、岸线和踩踏混合扫描表面，并把实际河床高度传给水面材质。`ScannedSurfaces.cs` 缓存纹理及打包法线/粗糙度，`NatureModels.ScannedCraft.cs` 复用这些资源绘制建筑。`WorldView3D.Buildings.cs` 的坡地石基属于显示几何，不会整平内核土地或改变通行。

`WorldView3D.SceneryTraversal.cs` 根据实测树干和山石包络分配格角落点，并保留正交格中心通路。内核位置决定显示目标，人物与动物的显示步在邻近树石阻挡时尝试局部绕行。采集站位取自同格的有效资源，站位和绕行都采样显示地形。找不到局部干路或跳过多个模拟步时，显示位置同步到目标。

鹿狼靠岸时按自身足部跨度检查站位。草叶弯折读取实际显示位置，饮水涟漪读取执行中的饮水状态和岸边落点。长期土地变化依旧由内核记录的行走与作业接触决定。见 [地形与场景接触](../guides/terrain-and-traces.md)。

`evaluate.py` 管理 Godot 渲染产物；`efficiency.py` 比较真实 HTTP 程序成本；`rsi_benchmark.py` 管理代理自修改、后代与撤销对照。`rsi_code.py` 和 `rsi_code_worker.py` 执行实际 Python 候选。它们在 Console/Core 之外组织实验，不改变正常游戏的操作流程，也不提供对不可信候选的安全隔离。

`sandbox_research.py` 管理独立源码快照、开发世界剖析、候选编译与语义检查，再调用真实服务配对；`sandbox_research_report.py` 展示假设、源码差异与世界观察。`rsi_efficiency_study.py` 对完成的代理归档做成本分析。实验目录保存候选和构建产物，主工程不会自动采用它们；[源码研究协议](sandbox-research.md) 与 [代理自修改协议](rsi-improver.md) 各自维护版本和证据。

## 状态与观察边界

镜头、图层、人物检查和地图查询保持只读，不消耗模拟随机流。动画与天气光照读取内核状态；建筑外观由位置和种子决定，不改变造价、床位和产量。自然住房布局是可保存规则，新图形世界开启，旧存档与命令行默认沿用原设置。

稳定人物身份用于关注、改名、家庭与人生档案，不能把可复用的实体槽位当作永久身份。富文本中的用户名称须转义。

扩展数据见 [配置](configuration.md)，恢复与续跑契约见 [存档与确定性](saving.md)，验证入口见 [构建与运行](build.md)。

荒野地貌仅在新建图形世界初始化，使用种子与固定整数混合生成，不消耗运行中的模拟随机流。每日涵养与结果读取真实条件；生成的资源计入实际节点，额外有机生长计入再生总量。地点和日界进度保存于客户端元数据，Console 不执行这一层。

---

[文档导航](../README.md) · [开发入口](developer-guide.md) · [项目首页](../../README.md)
