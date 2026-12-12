# FFPA — Building Pruning: Tech & Res Compatibility

`FFPA — Low-Workforce Building Pruning` 的可选 Tech & Res 兼容包。

## 依赖

- `FFPA — Low-Workforce Building Pruning` 1.*
- `[1.15] Tech & Res` 1.*

推荐顺序：

```text
Victoria 3 → Tech & Res → FFPA Building Pruning → 本兼容包
```

## 行为

本兼容包只替换主包公开的两个 optional effect，为私有和公有扫描分别加入相同的 28 种 Tech & Res 建筑。

它不创建新的 JE、按钮、设置变量、on_action 或通知。立即扫描、半年扫描、资格判定和通知收尾全部由主包状态机负责，因此一次扫描最多发送一次对应通知。

## 兼容性复查

在测试档中选择一座只属于扩展清单的建筑，保留一座原版建筑作对照。

| 加载组合 | 应有结果 |
|---|---|
| 主包与 Tech & Res，未启用本兼容包 | 两个扩展入口为空操作，主包仍能扫描原版建筑。 |
| 再启用本兼容包并放在主包之后 | 私有和公有清单都增加相同的 28 种建筑。每类扫描仍由主包统一通知。 |
| 又有一个后置 Mod 替换相同入口 | 核对最终定义。两个 `REPLACE` 不会自动把清单合并。 |

核对清单时要沿着加载顺序查建筑定义。例如，`building_copper_mine` 由原版 `03_mines.txt` 定义，Tech & Res 用 `INJECT` 修改它。使用 Firefall 组合时还要检查 `ztr_resources_buildings.txt` 最终由哪个包提供。只查 Tech & Res 新建的建筑会漏掉这种情况。

若只有扩展建筑被漏扫，先检查主包入口和最终建筑 ID，再看该实例是否通过主包的资格条件。每次切换组合都要完整重启。

不要在没有主包或 Tech & Res 时启用本兼容包。
