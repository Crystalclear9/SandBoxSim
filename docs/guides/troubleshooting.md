# 故障排查

独立游戏包、源码工具链、导入缓存和实验产物分别排查。文中命令默认从仓库根目录运行。

先区分环境、构建、资源导入和游戏规则问题。所有命令从仓库根目录运行；保留首条错误及其前后的日志，后续连锁报错通常无法单独定位原因。

## 环境与构建

本机开发环境可以按需卸载。若独立包可以启动而源码构建提示工具缺失，先按安装指南恢复 SDK 与 .NET 编辑器；不要删除存档或修改模拟配置来修复工具缺失。

| 现象 | 处理 |
|---|---|
| `pwsh` 无法运行 | 安装或使用 PowerShell 7；`Play-3D.cmd` 调用的是 `pwsh.exe` |
| 找不到 .NET SDK | 运行 `tools/install-sdk.ps1`，或将 `SANDBOXSIM_DOTNET_ROOT` 设置为本机 SDK 根目录 |
| Linux/macOS 报 `Cannot find drive C` | 检查旧脚本或残留环境变量中的 Windows 路径；使用当前构建脚本和本机 SDK 目录 |
| 找不到 Godot | 设置 `GODOT_EXE` 或 `-GodotPath` 为 .NET 编辑器可执行文件；macOS 可以传 `.app`，不传 ZIP 或普通安装目录 |
| Godot 项目无法构建 C# | 确认是 Godot 4.7.2 .NET，且能找到 .NET 8 SDK；普通编辑器不包含 C# 支持 |
| 并行构建在受限环境失败 | 去掉 `-ParallelBuild`，以串行构建确认错误；保留构建日志 |
| 改代码后编辑器仍显示旧行为 | 用 `tools/godot.ps1 -Mode run` 或 `-Mode test` 构建 Debug；仅 Release 构建不足以更新编辑器 |
| 图标、纹理或脚本引用缺失 | 检查 `res://` 路径、文件大小写、`.uid` 和 `.import`；通过 Godot 脚本重新导入 |

日志可以这样保存：

```powershell
New-Item -ItemType Directory -Path runs/logs -Force | Out-Null
./tools/godot.ps1 -Mode test *> runs/logs/godot-test.log
./tools/build.ps1 -Mode build -Configuration Release -Channel sdk *> runs/logs/core-build.log
```

SDK 路径应指向含 `sdk/` 与 dotnet 主机的根目录。引擎路径应指向可执行文件。安装位置及跨平台设置见 [安装与启动](getting-started.md)。

## 游戏行为

| 现象 | 先检查 |
|---|---|
| 世界没有继续变化 | 是否暂停；荒野自然作用需要跨过游戏日界 |
| 顶部有食物，某个居民仍饥饿 | 储备的可达性、分布、个人库存与采集/进食行动 |
| 地表粮食很多，顶部储备为零 | 顶部只统计已采集物资，地表节点仍需采集 |
| 居民迟迟没有建造 | 查看居民需求、当前行为、可达土地和材料；住房由自主决策触发，客户端没有委托开工入口 |
| 工具使用后无法观察平移 | Esc 回到观察模式；绘制工具的左键保留连续干预，中键可以平移 |
| 人物定位到另一个居民 | 开发时检查是否把实体槽位当成稳定人物编号缓存 |

居民自主建造见 [聚落与居民](settlements.md)，生态关系见 [生态变化](ecology.md)，模拟与会话边界见 [架构](../development/architecture.md)。

## 存档问题

先复制原存档，再尝试恢复。核心存档版本不匹配会明确拒绝载入；不要覆盖或手改原档。只看核心摘要无法判断荒野作用的续跑是否一致，需要同时检查客户端元数据。Console 只继续核心模拟，不继续执行图形会话的荒野作用。

相关规则见 [存档与确定性](../development/saving.md) 与 [版本更新](updating.md)。

## 本机服务与渲染评测

Windows HTTP 服务依赖系统 HTTP 监听能力。若启动报 `HttpListenerException`，先保留原始错误，在正常用户终端用相同命令确认监听权限与系统 HTTP 服务状态。不要为运行实验自动修改系统服务、URL ACL 或证书库。该错误不代表会话测试或实际 HTTP 冒烟已经通过。

若项目私有主机无法启动 HTTP 服务，而已有系统 .NET 8 主机可以，可在本次终端设置 `SANDBOXSIM_DOTNET_ROOT` 指向该已有主机所在目录，再运行 `tools/online.py`。该设置不安装软件或修改系统配置；记录实际运行时身份后重新测试，不能沿用另一运行时的性能结论。

Godot 若报 `Failed to read the root certificate store`，属于本机引擎读取证书库失败；即使画面已生成，渲染评测器仍会拒绝把含引擎错误的记录标为通过。运行日志使用项目内路径，避免与玩家目录的日志轮转冲突。不要把人工看过截图当成完整 benchmark 验证。 本机兼容渲染还可能出现 GLES3 `_save_to_cache` / `f.is_null()` 着色器缓存写入错误；画面可生成并不等于无错误评测通过。应保留引擎日志定位可写缓存路径，不自动修改玩家目录或系统配置。

## 提供可复现的信息

记录操作系统、PowerShell、SDK、Godot 版本与 Git 提交，再说明种子、初始人数、场景、速度、工具和落点。列出预期结果与实际结果，附必要日志、存档副本或临时截图。排查截图放在 `.tools/tmp/<主题>/`，正式配图放在 `docs/images/`。

```powershell
pwsh --version
git rev-parse --short HEAD
git status --short
```

工具链完整路径属于本机设置；提交说明时不需要公开用户目录或其他私人文件。

---

[文档导航](../README.md) · [环境配置](getting-started.md) · [项目首页](../../README.md)
