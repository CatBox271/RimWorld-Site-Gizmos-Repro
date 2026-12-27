# 远古城市废墟与 Delta-V：轨道设施缺少操作按钮

RimWorld 1.7.5041 rev1065。登陆 Odyssey 废弃轨道平台（`OpportunitySite_AbandonedPlatform`）后，世界地图上仍有「定居」，但原版「放大」和 Delta-V「应急删除轨道地点」同时消失。

两份存档的模组列表仅相差「远古城市废墟」，对应地点均已生成地图。

- [异常：启用远古城市废墟](./存档/异常-启用远古城市废墟.rws) · 轨道枢纽ζ
- [正常：未启用远古城市废墟](./存档/正常-未启用远古城市废墟.rws) · 新星轨道设施IX

**冲突位置**：`AncientMarket_Libraray.Site_GetGizmos_Patch` 的 Prefix 替换了 `Site.GetGizmos()` 的返回值并返回 `false`，跳过了 `MapParent.GetGizmos()`。原版的「放大」和 Delta-V 通过 Postfix 追加的「应急删除轨道地点」都依赖这次调用。
