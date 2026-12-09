# 水泥窑研究归档 | Cement Kiln Research Archive

本仓库是从保留的历史项目文件整理的检查副本，整理于 2026-12-09。项目已结束。归档沿用已有结果，整理期间没有重跑训练。

## 检查入口

- 二次风温：[因果修复报告](SECONDARY_AIR_REPORT.md) · [汇总指标](secondary_air_results.csv)
- 游离钙 fCaO：[实验结论](FCAO_REPORT.md) · [汇总指标](fcao_results.csv)
- [项目总结](POSTER_SUMMARY.md)
- [源码、方法及历史报告归档 ZIP](cement-kiln-research-archive.zip) · [包内文件清单与 SHA-256](archive_manifest.csv)

## 已存结果

严格因果 M3 使用 193 个特征预测未来第 1–30 分钟的二次风温均值。在 25,837 个历史测试分钟上，MAE 为 5.5373 °C，持续性基线为 7.1115 °C。

游离钙分析采用 1,709 条数值变化事件作为化验代理。EWMA 校正的历史测试 MAE 为 0.0998，CatBoost 为 0.1080，均为 DCS 原生数值口径。真实取样时间和工程单位待核实。六月属于已查看的历史检验。稳定的五级质量排序和生产部署效果仍未验证。

## 归档范围

ZIP 包含历次研究源码、部分配置、历史报告和汇总指标。来源中的个人路径及部分标识已脱敏。原始 DCS、逐样本数据与预测、模型权重及旧 Git 历史未纳入。完整复现需要另行获准的数据和模型。
