# 公开实验与协议

这里保存可复现的开发场景、Schema、API 定义和非 LLM 代理夹具。正式研究的留出任务与答案由评测者在仓库外保管；公开样例不构成无泄漏排行榜。

## 文件分组

阅读顺序：先查 `interface.json` 的能力边界，再选渲染、HTTP、程序效率或代理改进协议。运行样例需要对应环境，源码研究需要 Git 与 SDK；产物校验不等于新的实验已执行。

| 位置 | 内容 | 运行入口 |
|---|---|---|
| `scenarios/` | 固定人口渲染、建筑、人物、面部、手部和界面回放 | `tools/evaluate.py` |
| `request.schema.json`、`predictions.schema.json`、`result.schema.json` | Godot 渲染请求、视觉预测和结果协议 v1 | `tools/evaluate.py describe` |
| `interface.json` | 可查询的能力与运行边界 | 渲染接口能力清单 |
| `online.openapi.json` | loopback HTTP 固定步进、路径查询与版本化实体分页观察 | `tools/online.py` |
| `efficiency-smoke.json` | 真实程序效率配对样例 | `tools/efficiency.py run` |
| `rsi-rounds.schema.json` | 程序性能历史与父链清单，保留历史文件名 | `tools/efficiency.py experiment/rounds` |
| `rsi-meta.schema.json`、`rsi-meta-smoke.json` | 代理自修改、留出迁移、分叉及方法撤销 | `tools/rsi_benchmark.py` |
| `sandbox-research-smoke.json` | 真实二叉堆源码实验、编译失败反馈及完整世界测量 | `tools/sandbox_research.py` |
| `rsi-budget-smoke.json` | 多尝试短预算非 LLM 控制实验 | `tools/rsi_efficiency_study.py` 分析归档 |
| `rsi-stateful-smoke.json` | 连续世界代码任务、两阶段课程与旧能力保留 | `tools/rsi_benchmark.py` 的 code 后端 |
| `rsi-code-smoke.json` | 实际 Python 候选效率与改进控制 | `tools/rsi_benchmark.py` 的 code 后端 |
| `agents/` | 策略和实际代码生成的非 LLM 集成夹具 | 代理协议示例 |

## 渲染样例

| 场景 | 内容 |
|---|---|
| `render-population` | 300 人、预演 3 天、每帧 2 tick，无截图，30 FPS 墙钟门槛 |
| `visual-architecture` | 五种住房与仓库的无标题裁切图与对象识别题 |
| `visual-characters` | 成人、儿童、鹿和狼的对象识别 |
| `visual-faces` | 面部近景，供人工表面检查 |
| `visual-face-frames` | 同肤色的男女成人外观，正面及三刻面；第 90 帧，模拟零步进 |
| `visual-arm-swing` | 同步正面、侧面与掌腕近景的空手启停／摆臂；冻结模拟，以 60 Hz 推进动画，含短循环连续采样；用于方向与衔接检查 |
| `visual-shoulder-elevation` | 两种成人外观的正侧背面，0–135° 抬起、保持、放下与休息；十二秒固定 60 Hz，冻结模拟，用于肩袖变形检查 |
| `visual-shoulder-motion` | 两种成人外观的同工具正面／工作臂侧面／背面肩肘近景，抬手、挥锤和返回携带；固定 60 Hz，冻结模拟 |
| `visual-handling-transitions` | 十二秒六格对照：实际靠近后拾取、工具／生活切换、双手搬运和交接；固定 60 Hz、冻结模拟，用于接触及中断检查 |
| `visual-motion` | 手锤携带、取出、劳动和回收的完整动作循环；第 30 帧起每 14 帧采样，模拟零步进 |
| `visual-social`、`visual-social-side` | 同一交谈、分享和进食控制器的正面／侧面；固定 60 Hz 与零模拟步进 |
| `visual-locomotion` | 同速度成人外观的启停／转向、双手搬运和持锤行走到工作；第 45/240/360/540 帧及 90–138 帧每两帧采样，模拟零步进，动画推进；用于外观检查，不是 RSI 或滑步评分 |
| `visual-work-effort` | 同一手锤、男女成人外观与良好／疲劳状态；第 90/180/260/360 帧，模拟零步进；动画仍推进 |
| `visual-landscape` | 种子 839102、40 人、冻结模拟的地表远近景；第 40/80 帧截图，无 FPS 门槛，用于人工检查材质与岸线 |
| `world-scenery-contacts` | 种子 839102、40 人、预运行两日，随后每帧推进一个模拟步。第 90 帧记录居民、鹿狼与实际场景，供人工检查水岸和地貌表现 |
| `visual-hands` | 锤、斧、锄的两次握持姿态 |
| `ui-modern-observation` | 自由运行 14 日后的新 UI、面部/手部/全身构图与设置交互 |
| `ui-portrait-window` | 展开人物观察窗、切换构图、拖动、返回档案与 Esc；第 90/130/170 帧截图，模拟零步进 |
| `ui-tool-library` | 默认工具库布局与 Esc 返回；第 90/150 帧截图，模拟零步进。最近工具的会话记录另以原生交互检查 |
| `world-living-paths` | 自由运行 14 日，聚焦实际踩踏最多的土地；不预画道路 |
| `world-living-homes` | 自由运行 14 日，选择实际入住人数最多的完工住房，回放近景按钮和住户链接，分别截取房屋与人物页 |
| `world-living-farms` | 150 人自由运行 14 日，聚焦真实完工农田，显示作物、劳动与地力读数 |
| `ui-portrait` | 人物构图、俯仰、复位和面板关闭顺序 |

```powershell
./tools/godot.ps1 -Mode build
python tools/evaluate.py run benchmarks/scenarios/visual-characters.json --output runs/evaluation/visual-example --audio-driver Dummy --max-fps 60
python tools/evaluate.py verify runs/evaluation/visual-example
```

渲染需要已构建的 Godot .NET 客户端与原生图形设备；纯 HTTP 和代理内核/代码后端不需要 Godot。各测量口径见 [渲染接口](../docs/development/benchmark.md)、[在线效率](../docs/development/online-efficiency.md)、[代理改进协议](../docs/development/rsi-improver.md)。

连续世界的运行与 HTML 报告见 [课程与代理实验](../docs/development/stateful-rsi.md)。报告先回放验证，不覆盖既有文件，不向代理暴露留出题目。

所有结果、失败记录、日志和临时图像保存在 `runs/` 的独立目录，不能覆盖或拆分具有产物哈希的实验目录。夹具通过只说明集成流程有效，不代表真实模型已展示 RSI。

`sandbox-research-comparison-smoke.json` 使用相同脚本的父/子/撤销三组空效应控制，运行方法与解释见 [真实研究对照](../docs/development/sandbox-research-comparison.md)。

同一配置可通过 `tools/sandbox_research_series.py` 进行多块重复对照，轮换顺序并检查逐世界退步、运行块区间和完整成本，见 [重复研究对照](../docs/development/sandbox-research-series.md)。冻结方法通过不等于递归自改进证据。

`sandbox-living-economy-smoke.json` 在真实源码研究中保护农业周期、地力、库存腐损和保存恢复语义，三个开发与三个留出世界跨越日界。适配器仍是非 LLM 夹具，不代表递归改进证据。

`scenarios/visual-model-details.json` 提供衣料、靴子、鹿、狼和两类住房的实际共享网格近景，语义区域标注居民、鹿、狼及住房。它用于检查几何与材质表现，不包含专用展示模型或模拟任务。

`scenarios/visual-animal-heads.json` 提供正式鹿狼模型的正侧面裁切；当前模型保留授权来源 UV，运行时鹿 18／狼 21 关节，`animalPresentation=articulated-paws-v12`，实际位移驱动步态标识为 `animalLocomotion=ground-distance-v1`。新旧资产需分别建立基线，不能将更换素材带来的耗时差异视为程序优化收益。

`scenarios/visual-wardrobe.json` 用同一身份的实际职业网格展示三种剪裁的正背面，便于观察衣身轮廓、卷袖、背包和下摆。模型使用世界共用网格，图册不实例化模拟居民。

`visual-female-wardrobe` 对照女性角色的三款衣装，`visual-female-portrait` 在固定世界中选择实际居民并拍摄面部与全身，`visual-forearm-frames` 和 `visual-wrist-motion` 分别用于静态截面外观和关节变形观察。完整画面和复现参数见 [实机图册](../docs/images/README.md)。

`scenarios/visual-ecology-details.json` 展示与世界共用的阔叶树、针叶树、蕨类、草叶、岩石和灌木，提供 `tree`、`fern`、`grass`、`rock`、`shrub` 标签与无标题裁切。新标签追加到公开对象选项，历史问题保留各自已归档的选项。

[visual-captured-stretch.json](scenarios/visual-captured-stretch.json) 是来源动作重定向的原生观察场景，采用 `captured-stretch` 面板，固定 60 Hz、零模拟步进。它用于查看 CMU 143_30 在当前模型上的双臂与手腕运动，来源与成本边界见[渲染评测](../docs/development/benchmark.md)，不作为 RSI 成绩。

`scenarios/visual-arm-articulation.json` 使用实际游戏上肢、分段前臂蒙皮和肩袖姿态缓存，固定步进观察抬臂、屈肘、翻掌与放下；它是视觉观察入口，不是效率或 RSI 评分。
