# 本地环境与运行目录

项目分为源码资料、可运行包、离线素材输入和按需开发环境。Git 提交描述源码版本；本机安装的工具和生成的输出不随推送上传。

## 按使用方式选择环境

| 使用方式 | 必须保留或准备 | 不要求安装 |
|---|---|---|
| Windows 成品游玩 | `Play-3D.cmd` 与完整 `artifacts/game/windows/` | SDK、Godot 编辑器、Blender、Python 虚拟环境 |
| 内核与 HTTP 开发 | PowerShell 7、.NET 8 SDK；在线工具另用 Python 3.10+ | Godot 与 Blender |
| 图形开发与重新导出 | .NET 8 SDK、Godot 4.7.2 .NET；Windows 导出还需匹配的 Mono 模板 | Blender，除非重建素材 |
| 离线素材重建 | 对应原始输入、转换脚本及脚本要求的 Blender/Python 依赖 | 在线服务 |
| 文档维护 | Git、PowerShell 7 | SDK、Godot、Blender |

Windows 独立包包含 EXE 及相邻的 `data_SandBoxSim.Godot_windows_x86_64/`；两者必须一起保留或移动。它自带游戏运行时与正式资源，不能将数据目录当作重复 DLL 缓存删除。Console 输出仍需要 .NET 8 运行环境。

## 目录职责

| 目录 | 内容与生命周期 |
|---|---|
| `src/`、`tools/`、`config/`、`benchmarks/` | 源码、可复用工具、配置与公开协议，提交 Git |
| `docs/` | 当前说明、正式配图、原始任务书与素材来源，提交 Git |
| `.tools/sources/`、`.tools/animal-sources/`、`.tools/garment-sources/` | 离线素材输入；不因卸载工具而丢弃唯一来源 |
| `.tools/net8/`、`.tools/godot-4.7.2/` | 按需安装的 SDK、编辑器与导出模板，可在退出相关进程后卸载 |
| `.tools/blender-版本/`、`.tools/ci-linux/` | 可选建模工具与平台验证环境，仅对应工作需要时保留 |
| `.tools/nuget-packages/`、`.tools/nuget-http-cache/` | 构建依赖与下载缓存；删除后下次构建需要重新还原 |
| `.tools/preferences/` | 卸载便携工具时需要保留的私人配置，不提交 Git |
| `.tools/godot-state/` | 本机游戏偏好和运行缓存，设置与缓存应分别处理 |
| `.tools/tmp/<主题>/`、`.tools/export-staging/` | 一次性开发采样、日志与导出暂存 |
| `artifacts/game/`、`artifacts/Debug/`、`artifacts/Release/` | 独立包与内核/Console 构建输出；保留使用中的完整运行版本 |
| `bin/`、`obj/`、`.godot/` | 可重新生成的源码构建和导入数据 |
| `runs/saves/` | 玩家世界和会话存档，不作为开发垃圾处理 |
| `runs/evaluation/`、`runs/experiments/` | 使用者选择保留的完整研究产物 |

## 恢复源码开发环境

从仓库根目录执行：

```powershell
./tools/install-sdk.ps1
./tools/setup-godot.ps1
./tools/godot.ps1 -Mode build
```

只开发内核时执行 SDK 安装和 `./tools/build.ps1 -Mode build -Configuration Release -Channel sdk` 即可。Godot 导出模板按 [构建与运行](build.md) 准备；Blender 仅在重建素材时按转换文档要求放在项目内。在线与评测 Python 工具主要使用标准库；个别离线测量脚本另需 Pillow 等依赖，按具体工具说明准备，不要求统一建立虚拟环境。

安装入口不修改系统 SDK、用户 PATH 或共享编辑器。卸载便携编辑器前，可将 `editor_data` 内需要保留的设置文件放到 `.tools/preferences/godot-editor/`；重新安装同版本后再复制回对应便携目录，勿把旧缓存覆盖到新引擎。

## 设置与存档

游戏偏好写入 Godot 的 `user://interface.cfg`，实际位置由平台解析。Windows 项目启动器使用 `.tools/godot-state/config/Godot/app_userdata/SandBoxSim/`，Linux 使用项目内 XDG 目录，macOS 沿用平台用户目录。Windows 可只读回退到原用户目录中的界面设置。世界与会话由保存对话框选择位置，规则见 [存档与确定性](saving.md)。

缓存可以重建，存档和私人设置需要明确保留。研究复现依赖完整请求、源码身份、结果及产物关联；需要继续研究的归档由使用者选择保留。正式配图在 `docs/images/`，运行素材在客户端 `assets/`。

清理时先结束相关进程，验证绝对路径及目录边界，并排除符号链接和 junction。移入回收站便于撤销，但仍占用磁盘空间；永久删除后才释放相应空间。项目外只处理能明确归属本会话的中间产物，保留其他会话、配置和历史。

[目录职责](repository-layout.md) · [构建与运行](build.md) · [文档导航](../README.md)
