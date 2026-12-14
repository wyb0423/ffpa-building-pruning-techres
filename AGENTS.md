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

- 私有和公有清单必须各 28 个、顺序一致、无重复
- 每个 ID 都要在最终建筑库中有有效定义。区分原始定义、`REPLACE_OR_CREATE`、`REPLACE` 与只修改已有对象的 `INJECT`。
- 不加入基础设施、本地商品或自动重建建筑，除非先评估死循环；
- 不改变主包的 20% occupancy、利润、补贴或所有权规则。

### 上游变动时的检查顺序

1. 从启用清单追踪主包两个空扩展入口、这里的 `REPLACE` 和所有后置同名定义。检查主包单建筑 effect 的 `BUILDING` 参数及调用作用域。更新后不能仅凭文件仍存在判断挂接成功。
2. 按最终 `common/buildings` 数据库核对两份集合。保留有效的 `REPLACE_OR_CREATE` 定义，发现改名、移除、与主包重合或自动重建类型时，先查明对应关系和副作用。不得为消除引用错误自行补建上游对象。
3. 对照未启用、已启用和后置同名覆盖三种组合。每组同时跟踪原版与扩展建筑，分别检查私有和公有入口。计数变化需解释差集和来源，并同步更新文档基线。调度、通知和本轮标记始终由主包负责。

## 4. 验证

按 [README](README.md#兼容性复查) 分别运行主包检查、独立组合检查和实际播放集检查。主包维护唯一的验证脚本，扩展只维护两个入口。

- metadata 可解析且只声明主包和 Tech & Res 两项依赖；
- 运行时只有两个 `REPLACE:` 顶层键；
- 按原版、Tech & Res 和实际后置覆盖合并后的建筑库核对全部 28 个 ID。与主包的 44 个 ID 交集必须为空。
- 脚本括号、字符串和顶层结构正常；
- 与主包联合加载时立即扫描和半年扫描都经过兼容 hook，通知仍只发送一次。

完成已批准的改动后按仓提交。仅在用户要求时推送。交付时区分离线检查与仍待实机验收的结论。
