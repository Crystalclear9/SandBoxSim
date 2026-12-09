# 模拟配置

配置属于可复用项目资料。运行日志、工具路径和私人界面偏好分别由输出目录、环境变量与 Godot 用户目录管理。

[sim.default.json](sim.default.json) 是命令行模拟的显式默认参数；字段与代码默认值定义于 [SimConfig.cs](../src/SandBoxSim.Core/Foundation/SimConfig.cs)。

```powershell
./tools/run.ps1 -Mode headless -Agents 40 -Days 30 -ConfigPath config/sim.default.json
```

已有存档保存自己的有效规则，载入后不会自动换成此文件的新默认值。图形新世界可设置客户端起始条件，例如开启自然住房布局；它与命令行默认值分开。

配置中不保存工具链路径、API 令牌或个人设置。Godot 项目设置属于 `project.godot`，界面动态偏好位于本机 `user://interface.cfg`；已移除的历史工程配方不属于当前客户端运行资源。

字段语义和覆盖规则见 [配置说明](../docs/development/configuration.md)，有效状态的保存见 [存档说明](../docs/development/saving.md)，环境参数见 [安装与启动](../docs/guides/getting-started.md)。
