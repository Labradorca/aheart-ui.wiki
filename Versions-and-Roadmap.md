# 版本与路线

本页整理于 2026-11-16。后续版本以 [Release 列表](https://github.com/Labradorca/aheart-ui/releases) 为准。

## v1.x 交付

| 版本 | 范围 |
| --- | --- |
| 核心 1.1.1 | Card 严格类型与默认按钮悬停对比度修复，作为稳定回退基线 |
| 核心 1.2.0 | Button / Modal / Select 按需入口、显式 CSS、兼容入口 |
| 核心 1.3.0；AI / DND 1.1.0 | Combobox、浮层迁移、Resolver、领域包按需入口及迁移指南 |

v2 前的 v1.x 交付已收尾。完整范围和证据入口见 [v1.x 收尾记录](https://github.com/Labradorca/aheart-ui/blob/master/docs/guide/v1x-closeout.md)、[v1.2.0 Release](https://github.com/Labradorca/aheart-ui/releases/tag/v1.2.0) 和 [v1.3.0 Release](https://github.com/Labradorca/aheart-ui/releases/tag/v1.3.0)。

## v2 后续工作

v2 后续将单独开分支推进。Primitive / Compound、根入口破坏性切换、dist 布局以及 v2 Beta / RC 决策不属于上述 v1.x 完成交付范围。规划不代表功能已经发布。

历史 M0–M4 文件保留当时状态；判断当前交付状态时优先阅读收尾记录与对应 Release。

## 验证说明

本地检查、远端 CI、文档部署、npm 安装和发布证据分别记录。物理 iOS Safari 真机测试已取消，状态为 Cancelled / N/A，不表述为通过。
