# Project brief — MTL-SOLO-DS-070

**Hourly Bike Rental Demand Prediction** | Data Science / Machine Learning | 7–10 days | Intermediate | Solo

## Commission
A bike-sharing operator wants to anticipate aggregate hourly rentals to support staffing and resource planning, without station-level data.

Stakeholder: Bike-sharing operations planner. Decision: Does a calendar-based one-hour-ahead model outperform a simple historical baseline enough to justify further testing?

## Scope
UCI Bike Sharing hour.csv, 2011–2012, chronological 60/20/20 split by timestamp; target total rentals cnt at an hour; forecast one hour ahead using calendar known in advance plus past rentals only; optional observed weather as explicitly retrospective scenario, not core forecast.

## Required questions
1. How accurate is the one-hour-ahead count forecast compared with a historical calendar baseline?
2. When and how badly are high-demand hours missed?
3. Would the result support a limited planning pilot and what additional data are needed?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Sort timestamps and detect missing/duplicate hours; use real hourly offset not next available row. Freeze chronological boundaries 60/20/20 (no test tuning).
- R2: Build train-only hour-of-week median baseline (fallback train median for absent hour). Define prediction time and known calendar inputs; optional lag 1/24 only if observed before target, no future imputation.
- R3: Train one regression model (e.g. random forest/gradient boosting), fit preprocessing on training only, select settings on validation. Clip negative forecasts to zero under declared policy for both methods if needed.
- R4: Score held-out rows on identical timestamps; report MAE/RMSE, high-demand MAE using training-derived 90th percentile, coverage; graph one test week and examine five errors.
- R5: Recommend a monitored trial/rework; old aggregate historical data cannot prove current or station-specific demand.

## Data
1. **[UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)** — Select Download and extract hour.csv and Readme.txt; use hourly file only, not day.csv. Dataset describes Capital Bikeshare 2011–2012.
   - Rights: CC BY 4.0; credit Hadi Fanaee-T, DOI 10.24432/C5W894.

## Output contract
config/time_split.json; evaluation/forecasts.csv: timestamp,actual_cnt,baseline_cnt,model_cnt,eligible,reason; outputs/metrics.csv, outputs/forecast_week.png.

## Acceptance and handover
- **D1 — Discovery and governance:** source manifest and config/time_split.json
- **D2 — Implementation:** analysis/bike_demand.ipynb or scripts, baseline and regression
- **D3 — Measured results:** evaluation/forecasts.csv, outputs/metrics.csv, forecast_week.png
- **D4 — Validation:** test results and lag/baseline checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | MAE | Mean absolute count error; report both methods; proposed ≥5% relative improvement if baseline>0. |
| K2 | RMSE | Root mean squared count error; same test population. |
| K3 | Peak MAE | MAE for test hours at/above training cnt 90th percentile; report threshold and count. |
| K4 | Coverage | Scored test hours / eligible held-out hours; account for missing/lag exclusions, no future imputation. |

No station redistribution optimisation or real-time weather forecast claim; historical aggregate data, no production deployment.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
