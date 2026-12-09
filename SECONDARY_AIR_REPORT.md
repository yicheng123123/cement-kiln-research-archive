# 二次风温未来信息泄漏修复及严格因果复测

## 最终状态

**PASS_WITH_EXTERNAL_TIMESTAMP_LIMITATION**

PASS状态限于DCS记录时间语义。原始数据未提供仪表实际可用时间或原料化验结果接收/写回时间。

## 冻结定义与样本

- 数据：原始Parquet 2,920,209行、257列，日期范围2025-01-01至2025-06-18。
- 输入：固定193特征名与顺序；标签为预测时刻之后30个闭合分钟的二次风温均值，窗口为[forecast_time, forecast_time+30min)，至少24/30有效。
- prediction_time=forecast_time；last_available_complete_minute=prediction_time−1min，对应完整数据区间[prediction_time−1min,prediction_time)。时间戳恰等于prediction_time的5秒记录归入下一分钟。
- train/validation/historical test=131,970/44,606/25,837，同一事件ID、目标与运行门禁。
- 保存cohort交叉训练/验证边界窗口数=0；逐门禁重建索引是否与保存cohort完全一致=True。候选边界排除数见label_window_boundary_audit.csv。
- CatBoost固定159树、depth6、learning_rate0.05、RMSE、seed20250926、L2=5、NaN Min；不搜索配置。

## 修复内容

旧流程在历史序列上对短于60秒缺口使用未来端点双向线性插值，并根据完整缺失段跨度决定60–1800秒前向填充，超过1800秒不填。审计历史计数为38,289个线性填补单元，573个线性值端点晚于对应分钟cutoff；2,074个前填单元中1,849个填补分类依赖cutoff之后端点。这些是单元格计数，不等于样本数。

新流程逐测点保存最近有效值和时间。每条5秒记录到达时仅用当前及过去观测处理；截至当前连续缺失不超过1800秒时前向保持，超过则NaN。原60秒阈值只区分双端插值与前填，因果版明确取消该区分，不能声称与旧填补完全一致。未来端点不参与填补分类，也不会回写历史状态。温度非法范围和哨兵在当前记录处确定。3分钟平滑与5/15/30/60分钟窗口使用尾随统计，center=False。

分钟均值改为每分钟每字段累计有效值sum/count，跨chunk合并sum和count，而不是对批均值再取均值。状态/标签列沿用原字段规则；模型过程信号按已冻结的mean规则聚合，标签仍从旧冻结样本读取，不以新聚合重构监督目标。

## M0/M1/M2/M3模型比较

|配置|填补|聚合|Validation MAE|Historical test MAE|Test RMSE|Test R2|Test bias|
|---|---|---|---:|---:|---:|---:|---:|
|M0|旧|旧|6.568630|5.579669|7.417230|0.787952|-0.245656|
|M1|严格单向|旧|6.520096|5.521634|7.176356|0.801501|0.041491|
|M2|旧|正确加权|6.538321|5.616102|7.448162|0.786180|-0.372718|
|M3|严格单向|正确加权|6.545890|5.537313|7.213039|0.799466|0.048737|

M0复现旧测试MAE：5.579669°C；从同一旧矩阵加载模型的逐样本预测最大差为0。M1/M2/M3只在train拟合。

## 实际受影响输入样本

受影响定义：该样本至少一个193输入特征相对M0变化，绝对容差1e-6或NaN模式变化。数量来自逐样本feature matrix diff，而非旧单元格审计：

- M1仅修复填补：39,904条样本。
- M2仅修复聚合：6,398条样本。
- M3两项修复：45,049条样本。
- 逐特征、split计数：prediction_dependency_audit.csv；逐样本清单：affected_samples.csv；实际值例子：leakage_examples.csv。

## B0/B1/B2基线

- B0当前值保持；B1仅使用二次风温自身的24个冻结历史特征训练CatBoost；B2为完整M3 193特征。
- Test MAE：B0=7.111537，B1=5.923691，B2=5.537313。
- M3相对B1 优于；完整Val/Test MAE/RMSE/R2/Bias见baseline_comparison.csv。Chapter3 67-feature基线如模型schema适配则在M3首67列回放，结果也在该表。
- June是反复查看过的历史测试数据，仅为冻结配置后的回顾性检查，不是新的blind validation。

## 测试证据

- 未来追加/未来扰动：100个真实May cutoff；扰动预测截止后的过程与成分数据，并替换未来cluster快照。所有特征变化数合计0；M0/M3预测最大变化0/0；full matrix与截至cutoff重算一致=True。
- 真实流式与单块回放：8个有真实缺失的过程变量；逐分钟NaN模式和数值对比见streaming_replay_metrics.csv。
- Chunk invariance：5k/25k/50k/100k/全量单批，对M2/M3共10项，全部通过=True；缺失位置与有效计数须完全一致，数值容差1e-8。细节见chunk_invariance.csv。
- 特征名字禁用项命中数=0。主要因果证据是按cutoff截断、扰动后未来过程/成分/cluster不影响输入与预测。
- composition median/age/cluster转换器沿用train-only拟合的冻结转换器；cluster按available_time backward as-of。DCS记录时间不等于外部确认的接收时间。

## 保护文件和复现

原始模型、旧193特征矩阵和历史预测的SHA-256运行前后保持一致：True。M3模型、B1模型及M3组合变换器均保存在本目录。

运行方式：

    .\.secondary_air_repro_env\Scripts\python.exe .\secondary_air_streaming_causal_fix\run_causal_repair.py

真实在线部署还需核实传感器数据到达时间、成分化验接收时间和质量码语义，并用新的未来月份盲验证。当前结果不能称为production-ready。
