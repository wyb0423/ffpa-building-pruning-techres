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

不要在没有主包或 Tech & Res 时启用本兼容包。
# ffpa-building-pruning-techres
