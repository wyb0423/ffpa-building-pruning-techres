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

私有和公有扫描分别加入下列 28 种建筑，两个扩展入口保持相同顺序。

- 数字与工业 14：办公楼、软件、互动媒体、数据中心、电商物流、合金、电子、电池、处理器、电脑组装、机器人、飞机、制药、消费电子。
- 资源与农业 8：水处理、铝土、铜、普通矿物、高级矿物、天然气、稀土、水培。
- Tech & Res 内置的 Morgenroete 兼容建筑 6：铀矿、歌剧院、出版、乐器、炼油、合成橡胶。

本包只替换主包的两个扩展入口。立即扫描、半年调度、资格判定和通知收尾全部由主包负责，每类扫描最多通知一次。

## 兼容性复查

联合检查使用主包的 `tests/check_pruning.py`。在本仓目录，将 `BASE` 指向主包、`GAME` 指向游戏数据目录、`TECHRES` 指向 Tech & Res、`LOAD` 指向当前 `content_load.json`。前两项适合独立测试，第三项检查实际启用组合。

```sh
python3 "$BASE/tests/check_pruning.py" --game-root "$GAME"
python3 "$BASE/tests/check_pruning.py" --game-root "$GAME" --techres-root "$TECHRES" --extension-root .
python3 "$BASE/tests/check_pruning.py" --game-root "$GAME" --load-order "$LOAD" --extension-root .
```

另在新局选择一座只属于扩展清单的建筑，保留一座原版建筑作对照。

| 加载组合 | 应有结果 |
|---|---|
| 主包与 Tech & Res，未启用本兼容包 | 两个扩展入口为空操作，主包仍能扫描原版建筑。 |
| 再启用本兼容包并放在主包之后 | 私有和公有清单都增加相同的 28 种建筑。每类扫描仍由主包统一通知。 |
| 又有一个后置 Mod 替换相同入口 | 核对最终定义。两个 `REPLACE` 不会自动把清单合并。 |

核对清单时要沿着加载顺序查建筑定义。例如，`building_copper_mine` 由原版 `03_mines.txt` 定义，Tech & Res 用 `INJECT` 修改它。使用 Firefall 组合时还要检查 `ztr_resources_buildings.txt` 最终由哪个包提供。只查 Tech & Res 新建的建筑会漏掉这种情况。

若只有扩展建筑被漏扫，先检查主包入口和最终建筑 ID，再看该实例是否通过主包的资格条件。每次切换组合都要完整重启。

不要在没有主包或 Tech & Res 时启用本兼容包。
