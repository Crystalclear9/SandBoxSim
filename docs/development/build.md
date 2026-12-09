# 构建与运行

源码构建与成品游玩按各自环境运行。工具链不随 Git 提交；本机环境不存在时先恢复安装，再执行构建。

以下命令从仓库根目录运行，使用 PowerShell 7。

## 构建工程

本机未保留 SDK 或编辑器时，先运行 `./tools/install-sdk.ps1` 和 `./tools/setup-godot.ps1`。仅内核开发只需要 SDK；普通 Windows 成品游玩使用完整独立包。环境与素材输入的区别见 [本地环境说明](local-storage.md)。

```powershell
# Core、Console 与测试：.NET 8 SDK
./tools/build.ps1 -Mode build -Configuration Release -Channel sdk -ParallelBuild

# Godot C# 客户端
./tools/godot.ps1 -Mode build -Configuration Release

# 图形运行与编辑器
./tools/godot.ps1 -Mode run
./tools/godot.ps1 -Mode editor
```

Core、Console 与测试另支持 `-Channel csc`，适用于已有 .NET 运行时与 Roslyn 编译器的环境；Godot 使用其 .NET SDK。自动通道通过 `-Channel auto` 选择。SDK 探测、平台可执行名称与默认安装位置集中在 `tools/build-lib.ps1`。

`-ParallelBuild` 开启并行构建；不传时使用串行模式。构建输出位于 `artifacts/<Configuration>` 和项目的 `bin/obj`；Godot 缓存位于客户端 `.godot` 目录，均不提交。

`SandBoxSim.sln` 包含 Core、Console 和 Tests，图形工程单独通过 Godot 脚本构建。 `src/SandBoxSim.Godot/SandBoxSim.Godot.sln` 提供编辑器和原生导出的解决方案入口，包含图形客户端及 Core；自包含 ExportDebug/ExportRelease 配置允许恢复官方 NuGet 运行时包。`godot.ps1` 的 run、editor、test 使用 Debug，因为编辑器加载 Debug 程序集；`-Mode build -Configuration Release` 单独生成 Release，不启动编辑器。

`tools/dev.ps1 -SkipRun` 是 Core/Console 的构建与测试流程；不包含图形启动。图形开发使用 `godot.ps1 -Mode editor`。

## 独立游戏导出

Windows 导出使用与 Godot 4.7.2 .NET 编辑器匹配的 Mono 模板。将模板解压在项目 `.tools/godot-4.7.2/templates/`，其中应包含 `windows_release_x86_64.exe`；已有模板可通过 `-TemplatePath` 指定。模板和 SDK 属于项目本地开发依赖，不提交 Git。

```powershell
./tools/export-game.ps1
# 可选：指定已有的编辑器与对应 Mono Windows 模板
./tools/export-game.ps1 -GodotPath $env:GODOT_EXE -TemplatePath './.tools/godot-4.7.2/templates/windows_release_x86_64.exe'
```

脚本解析 SDK 并设置子进程的 `PATH`/`DOTNET_ROOT`，在项目内的新暂存目录导出；结束后原样恢复导出预设。Godot 有时退出 0 但报告程序集构建失败，因此同时检查日志、完整数据目录和导出包的实际 `--self-test`。首次导出会解析并建立游戏自身的用户配置目录与编辑器快照子目录，不移动已有配置；编辑器进程有可配置的超时上限，避免包装进程退出后仍一直等待。只有通过后才将完整暂存包移入 `artifacts/game/windows/`；发布前把旧包移到同级备份，替换失败时恢复旧包，成功后删除备份，避免覆盖复制留下过期 DLL。此过程不支持并发导出，发布时请先退出游戏；进程被强制终止时可能留下同级 `.previous-*` 备份，目录切换并非断电事务。失败的导出不会替换现有游戏包，暂存目录随后清理。所有 `ERROR:`、程序集构建失败及带警告的失败导出均拒绝发布，不豁免证书错误。日志位于 `.tools/game-export*.log`。

EXE 与相邻 `data_SandBoxSim.Godot_windows_x86_64/` 共同构成自包含游戏，不能只复制 EXE。网格、贴图与素材署名嵌入 PCK；普通游玩不依赖 SDK、编辑器或 Blender。`Play-3D.cmd` 优先启动该包；源码修改后需重新导出。

当前自动导出入口在 Windows 上导出并运行 Windows 成品自检。Linux/macOS 仍使用相应 Godot 预设，需在各自系统独立导出和启动验证；三平台源码 CI 不等于三平台发行包都已验证。导出日志判定回归可独立运行 `./tools/test-godot-export.ps1`。

## 命令行模拟

```powershell
# 交互 TUI
./tools/run.ps1

# 指定种子与居民，运行 30 天
./tools/run.ps1 -Mode headless -Seed 839102 -Days 30 -Agents 40

# 同种子重放摘要
./tools/run.ps1 -Mode digest -Seed 839102 -Days 30 -Agents 40

# 定期快照与多种子模拟
./tools/run.ps1 -Mode snapshot -Days 30 -Agents 40 -SnapshotDays 5
./tools/run.ps1 -Mode batch -SeedRange 1..5 -Days 30 -Agents 40
```

`-ConfigPath` 指定模拟配置，`-Width/-Height` 设置地图，`-OutDir` 指定输出目录。默认运行数据放在 `runs/`，包含统计、事件、模拟记录、摘要与地图快照。Console 运行内核，不继续执行图形会话的荒野日界作用。

## 测试

```powershell
./tools/test.ps1 -Configuration Release -Channel sdk
./tools/test.ps1 -Filter TerrainImpactTests -Configuration Release
./tools/test.ps1 -Filter WildPlaces -Configuration Release
./tools/godot.ps1 -Mode test
./tools/test-build.ps1
python tools/fetch-surface-materials.py --verify
./tools/check-docs.ps1
git diff --check
```

自带测试运行器支持名称过滤、通过/失败/跳过统计和失败退出码。客户端自检覆盖只读观察、保存、旧任务字段忽略、自由工具、模型、鼠标手势与窗口布局。图形改动还应检查实际窗口；无头自检不替代画面检查。

测试通过 `tools/test.ps1` 执行项目自带运行器，`dotnet test` 不会代替它。文档检查不需要 SDK 或 Godot，但默认使用 Git 枚举当前 Markdown 文件；检查本地文件是否存在、大小写是否一致，不检查外部网址与页内锚点。

各类修改需要的验证范围见 [开发指南](developer-guide.md)，运行资料位置见 [文件管理](repository-layout.md)。

## 渲染采样

可复现研究采样采用 [评测接口与实验运行](benchmark.md) 的帧预算、固定步长和墙钟入口。以下为保留的旧演示采样方式，不能与新协议结果直接比较。


图形客户端支持有界的实际世界采样。先构建 Debug 并设置 `GODOT_EXE`，从仓库根目录运行：

```powershell
$samplePath = Join-Path (Get-Location).Path 'runs/render-sample.json'
& $env:GODOT_EXE --path src/SandBoxSim.Godot -- --agents=300 --demo-days=3 --panel=field --benchmark-seconds=20 "--benchmark-output=$samplePath"
```

前五秒作为预热，不计入平均帧率；输出包含平均帧率、引擎进程时间监视器均值、绘制调用和图元数量，以及实际人口、tick、建筑与事件。内置检查线为 30 FPS，低于此值返回非零退出码。对照时保持窗口、渲染器、场景、人口与推进速度一致；单次本机样本不代表跨平台性能。JSON 和日志放在 `runs/`，不作为正式配图提交。

## 持续集成

`.github/workflows/ci.yml` 在 Windows、Linux 和 macOS 上检查文档链接、构建与运行核心回归，并在 Linux 上运行确定性和模拟检查；`godot.yml` 检查图形构建、资源导入和客户端自检。服务端执行结果以 GitHub 对相应提交的检查为准。

安装工具链见 [安装与启动](../guides/getting-started.md)，目录职责见 [项目架构](architecture.md)。

## 跨平台覆盖

内核 CI 在 Windows、Ubuntu 和 macOS 运行构建、脚本回归、完整测试与文档路径大小写检查。Godot CI 在同三平台下载校验过的 .NET 编辑器，执行 Release 构建、资源导入和 headless 客户端自检；它验证初始化与交互状态，不等于三平台显卡下的像素或性能一致。

外部评测的 Python 测试、PowerShell 引擎路径测试和扫描表面原始文件的离线大小/SHA-256 校验也在三个平台运行，覆盖 `.exe`、Linux 二进制和 macOS `.app/Contents/MacOS/Godot`。Ubuntu 额外使用 Xvfb/Mesa 软件显示执行原生截图、问题生成和产物验证；这是接口冒烟，不设硬件 FPS 门槛。Windows/macOS 的原生显示、不同 GPU/驱动及 ARM64 设备的实机表现仍需分别运行；x64 通过不能推导所有架构都已实测。

在线控制 CI 在三个平台启动两份真实 .NET HTTP 服务，检查鉴权、并发幂等、版本冲突、独立寻路判题、配对效率及两轮证据驱动器，保留 JSON/日志 artifact。服务无需 Godot；详情见 [在线控制与效率实验](online-efficiency.md)。CI 检查协议正确性，不跨机器比较速度，也不代表真实模型已产生 RSI。

引擎启动默认目录为当前仓库的 `.tools/godot-4.7.2`，可用 `GODOT_EXE` 或 `-GodotPath` 覆盖；显式路径无效会报错。SDK 的 Windows 旧路径仍由 `test-build.ps1` 验证不会导致非 Windows 的盘符崩溃。CI 运行与当前代码版本应对照同一个提交 SHA，不能把旧版通过记录当成新提交的验证结果。

## 文档整理的检查范围

仅调整说明与本机输出分类时，执行文档链接、文件大小写、Markdown 结构与 Git 空白检查即可；工程、资源和工具路径保持一致。移动源码、修改协议或模拟状态时，按 [开发指南](developer-guide.md) 执行对应实际回归。当前 CI 的结果需查看具体提交，文档不能把配置了检查等同于该提交已通过。

连续世界代码实验在三平台 CI 执行两阶段非 LLM 夹具、旧能力回放和 HTML 报告，并归档证据；不要求夹具通过递归能力筛选线。入口见 [连续世界实验](stateful-rsi.md)。

## 纹理导入维护

使用 `./tools/godot.ps1 -Mode test -ReimportTextures` 可在真实编辑器生命周期中重建模型与扫描表面的 mip 链，并检查实际缓存；独立包导出也自动执行。它不要求 Blender，不修改原始 PNG/JPG 像素。

## 运行目录与 TLS 证书

Windows 的 `godot.ps1`、`export-game.ps1`、`evaluate.py` 和 `Play-3D.cmd` 将子进程的 `APPDATA`、`LOCALAPPDATA` 指向仓库 `.tools/godot-state/config` 与 `cache`。Linux 开发入口设置项目内 XDG config/data/cache；macOS 保留平台用户目录，不替换 HOME。这些设置不修改系统环境变量；PowerShell 入口在完成或报错时恢复调用者的相关环境变量，Python 入口使用子进程环境副本。游戏可只读回退到原 Windows 用户目录的 `interface.cfg`，保留原有动效偏好；新设置写入当前游戏用户目录，不移动旧配置或存档。

游戏显式读取随包提供的 Mozilla CA 证书包，文件、日期、数量、SHA-256、MPL 2.0 许可及对应固定版本源文件见[运行证书资源](../../src/SandBoxSim.Godot/assets/runtime/README.md)。TLS 验证保持启用，不安装系统根证书。证书包需要随安全维护更新；未来加入联网功能时，应明确私有／企业 CA 的配置要求。

仓库内带 `_sc_` 标记的便携编辑器使用独立的编辑器 TLS 设置。工具为其空证书设置填入项目证书包，保留已有私人证书选择和其他偏好；不会修改项目外的共享编辑器。`setup-godot.ps1`、`godot.ps1` 和导出入口执行此配置。使用外部编辑器时，证书设置由该安装的使用者管理。

`evaluate.py` 对引擎日志中的 `ERROR:` 继续严格拒绝：退出码为 0、截图完整或完成阶段已记录，都不能掩盖引擎错误。若手动绕过启动器而出现缓存目录或系统证书库访问错误，应检查实际运行目录和证书配置；不要放宽评测规则。`tools/test-godot-runtime.ps1` 检查配置范围、私人设置保留及证书完整性，客户端自检还核对实际证书解析和导出包内许可。

## 引擎日志与自检完成

`godot.ps1` 对资源导入和结束后的引擎日志同时检查退出码与错误行。即使退出为 0 或已打印成功标记，`ERROR:`、`SCRIPT ERROR:`、`SHADER ERROR:` 仍判定失败；`-Mode test` 还必须包含 `GODOT_SELF_TEST_PASS:`。这避免着色器编译失败被后续几何自检掩盖。对应回归随 `./tools/test-godot-export.ps1` 运行，不影响玩家存档。

## 字体与跨平台启动

中文和符号字体随项目和导出包提供，运行不需要安装系统中文字体。Godot 导入字体资源后，正文、标题、数字和世界标签均使用同一组带许可的文件；字体的系统回退关闭。Linux 原生视觉 CI 只安装软件显示和 Mesa，不额外安装中文字体。`INTERFACE_FONTS_PASS` 表示实际字形、文本排版、等宽数字与资源哈希检查通过，后续错误日志仍会使运行失败。

肩袖和动作的局部迭代可运行 `./tools/godot.ps1 -Mode test -ResidentMotionOnly`，它在不创建模拟世界和 UI 的情况下检查捕捉重定向与真实空闲接入、来源肩部表面、肩肘朝向、屈肘平面、摆动／扭转分配、姿态表面、法线、袖口、衣料运动，以及进食／饮水／交谈的 60/120 Hz 手肘轨迹，并以 `RESIDENT_MOTION_TEST_PASS` 单独标识范围。默认 `./tools/godot.ps1 -Mode test` 继续执行全部客户端自检；发布包还会执行完整的导出包自检。该开关只接受 `-Mode test`。

人物专项检查还覆盖前臂三十六个区间、腕部五个区间的连续旋转支撑，以及肘／腕端点、截面、暂停和 LOD 恢复；完整客户端检查继续验证实际手柄接触和左右手镜像。`--panel=arm-articulation` 提供同一实现的动态近景，公开评测配置为 `benchmarks/scenarios/visual-arm-articulation.json`。


上臂与慢速关节回归使用 `./tools/godot.ps1 -Mode test -UpperArmFlexOnly`，覆盖来源曲面接续、男女三款衣装双臂的小角度腕／肘更新、480 帧旋转参考、肩袖实际三角面、五类游玩动作和暂停。身体来源与颈肩场另由 `-BodyFramesOnly` 检查，腕口与工具接触由 `-HandContinuityOnly` 检查；完整导出包仍运行全部客户端自检。

---

[文档导航](../README.md) · [本地环境职责](local-storage.md) · [项目首页](../../README.md)
