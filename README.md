# RimWorld 1.7：远古城市废墟与 Delta-V 的轨道地点按钮冲突

[下载复现存档（右键另存为 .rws）](https://raw.githubusercontent.com/CatBox271/RimWorld-Site-Gizmos-Repro/main/Site-Gizmos-Repro.rws)

[下载正常对照档（右键另存为 .rws）](https://raw.githubusercontent.com/CatBox271/RimWorld-Site-Gizmos-Repro/main/Site-Gizmos-Control.rws)

| 存档 | 远古城市废墟 | 单选地点 | 实测结果 |
|---|---|---|---|
| Repro | 开启 | 轨道枢纽 ζ（Quest 13） | 缺少放大和应急删除 |
| Control | 关闭 | 新星轨道设施 IX（Quest 7） | 两个按钮均显示 |

两档记录的模组 ID 和加载顺序仅差下表的第 7 项。它们是同类任务的不同地点，不是同一现场的前后快照。请按各自存档的模组列表加载；正常档中也已生成地图，直接跳转至新星轨道设施 IX 即可对比。

正常档 SHA-256：`b47488d0451340368fab1cc5d8a869f56c08da79d3ad8e6c09737ae138614ac9`

## 读档复现

1. 将存档放在 RimWorld 的 `Saves` 目录，按下方列表加载模组，读取测试档。无需修改主档。
2. 在任务列表中找到 **轨道枢纽 ζ**（Quest 13），跳转并单选轨道设施。存档中地图已经生成（`Map_2` → `WorldObject_124`），不用重新登陆或等待过期。
3. 查看底部操作栏。实际：有「查看任务」「定居」，缺少原版「放大」及 Delta-V「应急删除轨道地点」。预期：两个按钮均可见。只观察即可，不要确认永久删除。

从新档复现：用开发者模式生成 `OpportunitySite_AbandonedPlatform`，派人登陆，切回世界地图单选该地点。对照时可在另一测试环境仅移除远古城市废墟，重新生成同类任务比较。不要在长期主档上卸载模组。

## 存档记录的加载顺序

RimWorld **1.7.5041 rev1065**。以下是复现档的实际配置，不代表每一项都是必要条件。

1. Harmony
2. Core、Royalty、Ideology、Biotech、Anomaly、Odyssey
3. Adaptive Storage Framework
4. RimExodus Framework
5. Launch into empty space
6. [RimExodus: Delta-V [ALPHA]](https://steamcommunity.com/sharedfiles/filedetails/?id=3844207954)（`rimexodus.deltav.alpha`）
7. [远古城市废墟 / Ancient urban ruins](https://steamcommunity.com/sharedfiles/filedetails/?id=3316062206)（`xmb.ancienturbanruins.mo`）

## 代码定位与修复建议

原版 `Site.GetGizmos()` 先枚举 `base.GetGizmos()`，再提供「定居」。父类 `MapParent.GetGizmos()` 在已有地图时提供「放大」，Delta-V 则通过这个父类方法的 Harmony Postfix 追加应急删除入口。

远古城市废墟的 `AncientMarket_Libraray.Site_GetGizmos_Patch` 用 Prefix 替换返回值并返回 `false`。其自定义实现重新生成了部分按钮，但未保留父类调用。因此「定居」仍在，而上述两个入口一起消失。其他依赖同一父类调用添加按钮的模组也可能受影响，并非所有使用 Harmony 的模组都会受影响。

建议保留原版调用链，以 Postfix 为本模组的特定地点追加按钮。若必须替换，请将替换范围限定到本模组自己的地点。

本报告仅涉及按钮缺失，不涉及地图归档、袭击或点击删除后的异常。

存档 SHA-256：`d3d72c8f1755f0e6e8cf4db2a025a322f4ec0320d242c71131c2b8a2c4062b3e`
