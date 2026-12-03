# FFPA Building Pruning Tech & Res Compatibility — Agent 指南

## 1. 范围

本 Mod 只拥有 `FFPA — Low-Workforce Building Pruning` 的 Tech & Res 建筑扩展：

- Mod ID：`com.wyb.ffpa-building-pruning-techres`
- Victoria 3：`1.15.*`
- 依赖：`com.wyb.ffpa-building-pruning` 1.*、`tech.res` 1.*

## 2. 唯一运行时文件和接口

`common/scripted_effects/ffpa_building_pruning_techres_effects.txt` 只允许定义：

- `REPLACE:ffpa_prune_private_optional_buildings`
- `REPLACE:ffpa_prune_government_optional_buildings`

两者复用主包的单建筑扫描 effect。不得复制 JE、按钮、trigger、message、on_action、通知收尾、持久变量初始化或原版建筑清单。

## 3. 清单规则

- 私有和公有清单必须各 28 个、集合一致、无重复；
- 每个 ID 必须存在于当前 Tech & Res 最终 `common/buildings` 数据库，包括 `REPLACE_OR_CREATE`；
- 不加入基础设施、本地商品或自动重建建筑，除非先评估死循环；
- 不改变主包的 20% occupancy、利润、补贴或所有权规则。

## 4. 验证

- metadata 可解析且只声明主包和 Tech & Res 两项依赖；
- 运行时只有两个 `REPLACE:` 顶层键；
- 28 个 ID 均存在于 Tech & Res，且不与主包 44 个原版 ID 重复；
- 脚本括号、字符串和顶层结构正常；
- 与主包联合加载时立即扫描和半年扫描都经过兼容 hook，通知仍只发送一次。

未经明确要求，不执行 Git 提交或破坏性工作树操作。交付时区分静态确认与仍需游戏内验证的结论。
