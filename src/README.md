# 源码入口

四个工程共享 .NET 8 目标；内核保持独立，3D 客户端另由 Godot .NET SDK 构建。

| 工程 | 入口与主要目录 | 构建方式 |
|---|---|---|
| `SandBoxSim.Core` | `Simulation.cs`，`World/`、`Agents/`、`Systems/`、`Pathing/`、`Save/` | SDK 或 Roslyn csc |
| `SandBoxSim.Console` | `Program.cs`，`Online/`、TUI 与输出组件 | SDK 或 Roslyn csc |
| `SandBoxSim.Tests` | 项目自带测试运行器与分主题用例 | `tools/test.ps1` |
| `SandBoxSim.Godot` | `project.godot`，`MainGame*.cs`、`WorldView3D*.cs`、`NatureModels*.cs`、`assets/` | `tools/godot.ps1` |

`SandBoxSim.sln` 包含 Core、Console 和 Tests，Godot 工程单独维护。`bin/`、`obj/` 和 `.godot/` 是本机生成文件，不提交。

## 从功能找到文件

先按职责找工程，再读分文件实现；图形入口不属于根解决方案。清理本地环境后，恢复步骤见 [安装与启动](../docs/guides/getting-started.md)，已有独立游戏包仍可单独运行。

| 功能 | 源码入口 |
|---|---|
| tick、小时和日界 | `SandBoxSim.Core/Simulation.cs` |
| 地形、资源与压实 | `SandBoxSim.Core/World/World.cs`、`Tile.cs`，`ResourceSystem.cs` |
| 居民选择与执行 | `SandBoxSim.Core/Systems/AiSystem.cs`、`ActionSystem.cs` |
| 保存与恢复 | `SandBoxSim.Core/Save/` |
| HTTP 固定步进 | `SandBoxSim.Console/Online/StepApi.cs`、`HttpService.cs` |
| 图形会话与自由工具 | `SandBoxSim.Godot/MainGame.Play.cs`、`MainGame.Interface.cs` |
| 世界手记与观察 | `SandBoxSim.Godot/MainGame.Notebook.cs`、`MainGame.Operations.cs` |
| UI 配色、字体与状态反馈 | `SandBoxSim.Godot/HudStyle.cs`、`HudButtonDetail.cs`、`HudBevel.cs` |
| 镜头、地表和天气 | `SandBoxSim.Godot/WorldView3D.cs`、`WorldView3D.Surface.cs`、`WorldView3D.Relief.cs`、`WorldView3D.Atmosphere.cs` |
| 树石放置、角色绕行与采集站位 | `SandBoxSim.Godot/WorldView3D.SceneryTraversal.cs`、`WorldView3D.ScenerySupport.cs`、`NatureModels.ScenerySupport.cs` |
| 岸边站位、饮水反馈与草叶接触 | `SandBoxSim.Godot/WorldView3D.AnimalBanks.cs`、`WorldView3D.ShoreInteractions.cs`、`WorldView3D.VegetationContacts.cs` |
| 建筑增量同步与贴地石基 | `SandBoxSim.Godot/WorldView3D.Buildings.cs` |
| 扫描表面与建筑材质 | `SandBoxSim.Godot/ScannedSurfaces.cs`、`NatureModels.ScannedCraft.cs`、`assets/materials/scanned/` |
| 人物姿态与握持 | `SandBoxSim.Godot/ResidentRig.cs`、`ResidentRig.HandPose.cs` |
| 成人动作风格与作业轨迹 | `SandBoxSim.Godot/ResidentRig.MotionStyle.cs`，由 `ResidentRig.cs` 的行走、工作与交互路径使用 |
| 网格、材质和草丛 | `SandBoxSim.Godot/NatureModels*.cs` |
| 连续上衣与草束屋面 | `SandBoxSim.Godot/NatureModels.GarmentSkin.cs`、`NatureModels.Thatch.cs`、`assets/models/garments/` |
| 动物近景毛束 | `SandBoxSim.Godot/NatureModels.Coat.cs`、`NatureModels.OrganicAssets.cs`、`AnimalRig.cs` |
| 解剖前臂与腕口 | `SandBoxSim.Godot/NatureModels.Forearm.cs`、`assets/models/human/human-forearm.mesh.json` |
| 面部与人物肖像 | `SandBoxSim.Godot/NatureModels.Face.cs`、`NatureModels.CharacterSurface.cs`、`ResidentPortrait.cs`、`MainGame.PortraitWindow.cs` |
| 固定场景评测 | `SandBoxSim.Godot/MainGame.Evaluation.cs` |

`ProjectCatalog`、`LandProjects`、`SettlementBlueprint`、`WorldTrial` 等保留历史 SDK 能力；正常图形游戏不加载或推进其任务流程。修改自由探索体验从当前 `MainGame` 与 `WildPlaces` 入口进入。

研究控制器在工程外的 `tools/`，公开场景和代理示例在 `benchmarks/`。`sandbox_research.py` 将 Core、Console、Tests 和配置复制到独立实验目录，在候选快照上应用修改和编译；不会自动改变这里的主源码。研究入口见 [源码研究](../docs/development/sandbox-research.md) 和 [工具索引](../tools/README.md)。

工程规则见 [项目架构](../docs/development/architecture.md)，日常操作见 [开发指南](../docs/development/developer-guide.md)，文件提交范围见 [目录管理](../docs/development/repository-layout.md)。
