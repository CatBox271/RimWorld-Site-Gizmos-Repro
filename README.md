作者你好，我发现远古城市废墟与 RimExodus: Delta-V 存在兼容性问题，并且还可能和其他所有依赖 Harmony 对 MapParent.GetGizmos() 进行补丁来添加地点操作按钮的 Mod 产生冲突。

原因是远古城市废墟重写了 Site.GetGizmos()，但没有保留对 base.GetGizmos() 的调用，导致原版的放大按钮和其他 Mod 添加的按钮一起消失了。

打开存档看太空地图里的轨道枢纽ζ和新星轨道设施IX的对比，启用了远古城市废墟mod的地图选中后不会显示应该有的UI。

- [异常：启用远古城市废墟](./存档/异常-启用远古城市废墟.rws) · 轨道枢纽ζ
- [正常：未启用远古城市废墟](./存档/正常-未启用远古城市废墟.rws) · 新星轨道设施IX

**冲突位置**：`AncientMarket_Libraray.Site_GetGizmos_Patch` 的 Prefix 替换了 `Site.GetGizmos()` 的返回值并返回 `false`，跳过了 `MapParent.GetGizmos()`。原版的「放大」和 Delta-V 通过 Postfix 追加的「应急删除轨道地点」都依赖这次调用。

![轨道枢纽ζ](screenshots/site.png)

![Mod 选项](screenshots/mods.png)

![开发者模式下的轨道枢纽ζ](screenshots/dev.png)
