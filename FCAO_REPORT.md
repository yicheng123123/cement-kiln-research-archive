# fCaO 预测改进阶段最终判断

## 冻结基线

保存模型测试回放及严格as-of Persistence复现通过。242特征CatBoost：validation MAE 0.103005、RMSE 0.130417、R² 0.565201；test MAE 0.108025、RMSE 0.133271、R² 0.477388。Persistence test MAE 0.117085。事件/时间差异见BASELINE_AND_TIME_AUDIT.md。历史test此前已查看，不是新blind验收。

## P1误差来源

训练OOF前向块显示早期两块误差方向接近零，后两块持续过预测，且后一块误差升高；这支持时间漂移/工况变化下的偏差为候选来源。大变化、缺失、成分年龄组结果见ERROR_DIAGNOSIS.md和error_by_group.csv；相关性不能认作因果。标签时间仍是数值更新事件代理，真实化验时间未知。

## P2偏差校正

状态：RUN_EWMA_FORWARD_GAIN_CONFIRMED。见BIAS_CORRECTION_REPORT.md及bias_correction_metrics.csv。

## P3原料字段

状态：RAN_ONE_PREDECLARED_FINENESS_GROUP。单组细度 ablation MAE：validation 0.103005→0.107344，historical test 0.108025→0.106385。只作一次预声明小组评估，test不参与特征筛选；actual sampling/availability time仍未核实。

## 后续建议

现在最值得做的一步是核实fCaO及出磨细度的取样、结果、写回/可见时间语义。统计最优lag不能替代事实。当前不训练TCN/GRU/Transformer；只有时间语义清楚后，才考虑用同一事件和严格as-of窗口做小型TCN对照，问题限定为是否能从原始序列顺序稳定降低前向验证MAE和大变化尾部误差。

最小现场核实项：fCaO值、样品编号、取样时间、结果时间、写回时间、瞬时样/混合样及覆盖时段；细度80/45/200的单位口径、采样时间、结果可见时间和写入时间。