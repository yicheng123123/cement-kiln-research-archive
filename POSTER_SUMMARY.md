# Poster-ready content

## English title
Data-Driven Process Forecasting, Kiln-Condition Monitoring and Clinker Quality Soft Sensing

## English poster copy
### Background and objective
Cement burning couples thermal, combustion and material-flow dynamics. DCS data are frequent, while clinker-quality results are sparse. This study forecasts future 30-minute mean secondary-air temperature, establishes event-level fCaO baselines, and tests whether NOx, kiln current and temperature trends support monitoring and quality analysis.

### Data and methods
Saved audits report 2,920,209 DCS rows and 257 fields from 1 January to 18 June 2025 at approximately five-second intervals. The causal minute grid contains 243,360 rows and the five-minute grid 48,672 decision points. The fCaO cohort contains 1,709 numeric-change event proxies, split 1,195/256/258. The temperature branch uses one-way handling, valid-count-weighted minute aggregation and a frozen CatBoost. The fCaO branch compares persistence, CatBoost, EWMA residual correction and TCN. The kiln branch audits grade semantics, NOx quality and score drift.

### Secondary-air result
The strict-causal M3 193-feature CatBoost predicts the mean over future closed minutes +1 to +30. It achieved historical-test MAE 5.5373°C, RMSE 7.2130°C and R² 0.7995 on 25,837 minutes. Persistence MAE was 7.1115°C and the matched 67-feature replay MAE was 5.7297°C. June is a repeatedly viewed historical test.

### fCaO and kiln findings
EWMA residual correction achieved validation/test MAE 0.0968/0.0998 in DCS-native units. TCN-B validation averaged 0.0946 across three seeds, while historical-test MAE was 0.1029 and did not beat EWMA. fCaO event time is a record-time proxy. A near-zero-variance temperature-age feature amplified earlier score drift. Its isolation reduced saturation, but a stable five-grade fCaO ordering remained unvalidated. NOx showed limited, assumption-dependent association; predicted temperature change added no stable independent gain.

### Conclusion and limitations
Historical secondary-air forecasting and fCaO baselines are established. A validated five-grade quality map, stable process-to-fCaO gain, live integration and APC remain unproven. Sample timing, fCaO engineering units, NOx instrument identity and original grade semantics need confirmation before independent-month shadow evaluation.

## 中文对应说明
本项目基于REDACTED2025年历史DCS研究未来二次风温均值、fCaO数值变化事件和窑况监测。严格因果M3模型在未来第1–30个闭合分钟均值目标上，历史测试MAE为5.5373°C，低于Persistence的7.1115°C。fCaO事件是记录值变化代理，EWMA是利用此前已知误差进行的校正。近零方差年龄特征曾放大评分漂移，隔离后等级分布改善，但fCaO五级排序仍未验证。真实取样时间、工程单位、NOx仪表身份和原等级语义待核实。六月结果属于回顾性历史测试。

## Recommended figures and captions
- fig02_research_framework: Completed evidence branches and future APC are separated.
- fig05_secondary_air_forecast_trace: Earliest complete contiguous 48-hour test segment by fixed time rule.
- fig06_secondary_air_model_comparison: Matched validation and historical-test MAE under strict-causal M3 preprocessing.
- fig09_fcao_model_comparison: Event-level MAE; TCN values average three seeds.
- fig10_fcao_lab_timing: Sample-to-result timing remains partly unidentified.
- fig14_near_zero_variance_failure: Near-zero age-feature variance and score contribution before/after isolation.
- fig17_findings_future_work: Achievements, evidence gaps and next steps.

## Core values
- Source audit: 2,920,209 rows, 257 fields; minute grid 243,360; five-minute decisions 48,672.
- fCaO: 1,709 numeric-change proxies; train/validation/historical test 1,195/256/258.
- Secondary air test MAE: strict M3 5.5373°C; persistence 7.1115°C; matched Chapter 3 67-feature replay 5.7297°C.
- fCaO test MAE: EWMA 0.0998, CatBoost 0.1080, TCN-B mean 0.1029, DCS-native scale.
