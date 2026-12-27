# Power BI Analytics Portfolio

展示个人 Power BI 数据清洗、数据建模、DAX 指标构建与交互式看板能力。

## 核心能力
- **数据清洗（Power Query）**：Excel 日期序列转换、异常值 `#N/A` 清理、`-` 转 `null` 并修正数据类型、编码清洗与缺失维度归类
- **数据建模**：构建 `1:*` 单向一对多关系，处理重复主键与多对多关联问题
- **DAX 指标**：`SUM` / `DISTINCTCOUNT` / `DIVIDE` / `CALCULATE` / `CALCULATETABLE` / `VAR...RETURN` / `IN` / `NOT`
- **可视化与业务闭环**：KPI 卡片、趋势图、排行图、切片器联动、异常门店明细追踪

## 项目列表

### 01 门店单品未订货跟踪看板（Power BI）
- 业务问题：追踪门店对产品A/B的订货履约情况，识别近7天未订货门店，定位到二级负责人 → 管店人 → 门店，输出催订清单。
- 数据模型：`架构[脱敏门店编码] (1) → 数据库（脱敏）[脱敏门店编码] (*)`，单向筛选。
- 核心 DAX：活跃门店数、配送率、配送差异、7天未订货门店数。
- 项目目录：[01-store-reorder-tracking](01-store-reorder-tracking/)

![看板截图](01-store-reorder-tracking/images/overview.png)
