# 上游来源快照

保存日期：2026-10-21（Asia/Shanghai）。

| 本仓库文件 | 来源仓库与路径 | 上游 Git blob SHA |
| --- | --- | --- |
| upstream/AmapAds.original.conf | ddgksf2013/Rewrite · AdBlock/AmapAds.conf | 053c9a4d92c2b5be3cb646d1ff03dd76c465ee41 |
| Scripts/amap.js | ddgksf2013/Scripts · amap.js | 578533ad02749c09431997fc3ab70421d51953da |
| Scripts/amdc.js | ddgksf2013/Scripts · amdc.js | caa80cafec68d2a90dd8326373ac7c7aa45ce55c |
| upstream/XiaoCanBaWangCan.original.snippet | fmz200/wool_scripts · QuantumultX/rewrite/split/partX/XiaoCanBaWangCan.snippet | e9e53b47c2f5621b3da93a6913d53868f247c2ff |

原版规则版本为 V1.0.28，文件内标注更新日期 2025-12-06；原版脚本的版本与日期保留在各文件头部。

原版规则对应提交：[316e223dd51f1d39a26fc130e1d25a4770feddf0](https://github.com/ddgksf2013/Rewrite/blob/316e223dd51f1d39a26fc130e1d25a4770feddf0/AdBlock/AmapAds.conf)。

脚本保存时上游分支提交：[0cddbb6bc31344315afba773ebb4e7ce29f7fd8f](https://github.com/ddgksf2013/Scripts/tree/0cddbb6bc31344315afba773ebb4e7ce29f7fd8f)；具体文件内容以表中的 Git blob SHA 为准。

高德规则与两份脚本均来自 @ddgksf2013。自定义配置保留全部原版匹配规则，只调整初始启用状态并替换脚本引用路径；原版备份和 JS 快照不作改动。没有自动拉取或覆盖自定义内容的更新任务。

本项目保留用户在 [patch-2 的提交 8362bdd9edd58b0b56557e6a90a4d5308e58ae9a](https://github.com/papillon06/QuantumultX-Rules/commit/8362bdd9edd58b0b56557e6a90a4d5308e58ae9a) 中启用 02～06 项的选择，并统一修正为 papillon06/QuantumultX-Custom 的订阅和脚本路径。

---

## 小蚕霸王餐（保存日期：2026-12-01）

- 原版规则对应提交：[36365164016f60f45d070f451e43d4be939cc4bb](https://github.com/fmz200/wool_scripts/blob/36365164016f60f45d070f451e43d4be939cc4bb/QuantumultX/rewrite/split/partX/XiaoCanBaWangCan.snippet)（文件内标注更新日期 `2026-11-11 21:17:23`）。
- 原规则作者：奶思（鸣谢派大星、ZenMoFiShi、sliverkissm）。
- 自定义版本 `AdBlock/XiaoCanBaWangCan.snippet` 注释了涉及主网关 `gw.xiaocantech.com` 的 `/rpc` 与 `/g/pa` 两条规则，并将 `gw.xiaocantech.com` 从 `hostname` 移除，用于排查掉登录问题。
