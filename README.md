作者你好，我发现远古城市废墟与 RimExodus: Delta-V 存在兼容性问题，并且还可能和其他所有依赖 Harmony 对 MapParent.GetGizmos() 进行补丁来添加地点操作按钮的 Mod 产生冲突。

原因是远古城市废墟重写了 Site.GetGizmos()，但没有保留对 base.GetGizmos() 的调用，导致原版的放大按钮和其他 Mod 添加的按钮一起消失了。

打开存档看太空地图里的轨道枢纽ζ和新星轨道设施IX的对比，启用了远古城市废墟mod的地图选中后不会显示应该有的UI。

- [异常：启用远古城市废墟](./存档/异常-启用远古城市废墟.rws) · 轨道枢纽ζ
- [正常：未启用远古城市废墟](./存档/正常-未启用远古城市废墟.rws) · 新星轨道设施IX

**冲突位置**：`AncientMarket_Libraray.Site_GetGizmos_Patch` 的 Prefix 替换了 `Site.GetGizmos()` 的返回值并返回 `false`，跳过了 `MapParent.GetGizmos()`。原版的「放大」和 Delta-V 通过 Postfix 追加的「应急删除轨道地点」都依赖这次调用。

## 同类轨道设施的按钮对比

**图 1｜正常：未启用远古城市废墟。** 选中新星轨道设施IX，右下角依次是「放大」「定居」「应急删除轨道地点」。后两张轨道枢纽ζ的截图里，「定居」左右的两个按钮都不见了。

![新星轨道设施IX的正常操作栏](screenshots/normal.png)

**图 2｜异常：启用远古城市废墟。** 和图 1 一样开着开发者模式。选中轨道枢纽ζ后，开发者按钮仍在，但紧接着就是「定居」，左边少了原版的「放大」，右边少了 Delta-V 的「应急删除轨道地点」。

![开发者模式下的轨道枢纽ζ](screenshots/dev.png)

**图 3｜关闭开发者模式后，两个按钮仍然缺失。** 同一个轨道枢纽ζ，「查看任务」后面只剩「定居」。

![轨道枢纽ζ](screenshots/site.png)

**图 4｜异常档的 Mod 选项。** 可以同时看到「RimExodus: Delta-V」和「远古城市废墟」的设置入口。

![Mod 选项](screenshots/mods.png)
