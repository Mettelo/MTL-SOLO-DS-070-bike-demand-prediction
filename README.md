# Hourly Bike Rental Demand Prediction

**MTL-SOLO-DS-070 · Mettelo Solo Project · Data Science / Machine Learning · Intermediate · 7–10 days · One participant**

## 1. What you are building

A bike-sharing operator wants to anticipate aggregate hourly rentals to support staffing and resource planning, without station-level data.

**Stakeholder:** Bike-sharing operations planner (simulated professional assignment).

**Business decision:** Does a calendar-based one-hour-ahead model outperform a simple historical baseline enough to justify further testing?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [UCI Bike Sharing ZIP](https://archive.ics.uci.edu/static/public/275/bike%2Bsharing%2Bdataset.zip)
- [UCI dataset card](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)



1. **[UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)** — Select Download and extract hour.csv and Readme.txt; use hourly file only, not day.csv. Dataset describes Capital Bikeshare 2011–2012.
   - Rights: CC BY 4.0; credit Hadi Fanaee-T, DOI 10.24432/C5W894.

### Direct access and exact file selection

- **[UCI Bike Sharing ZIP](https://archive.ics.uci.edu/static/public/275/bike%2Bsharing%2Bdataset.zip)** — Extract hour.csv and Readme.txt; ignore day.csv.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** dteday, hr, cnt target; workingday, holiday, weekday, season, month; past cnt only when available at forecast issue; casual and registered components sum to target and must be excluded; check missing hours.

**Scope:** UCI Bike Sharing hour.csv, 2011–2012, chronological 60/20/20 split by timestamp; target total rentals cnt at an hour; forecast one hour ahead using calendar known in advance plus past rentals only; optional observed weather as explicitly retrospective scenario, not core forecast.

**First checkpoint:** Open hour.csv, create timestamp from dteday and hr, verify cnt and identify leaking component columns.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How accurate is the one-hour-ahead count forecast compared with a historical calendar baseline?
2. When and how badly are high-demand hours missed?
3. Would the result support a limited planning pilot and what additional data are needed?

## 4. How to complete the project

1. **Explore and scope:** Sort timestamps and detect missing/duplicate hours; use real hourly offset not next available row. Freeze chronological boundaries 60/20/20 (no test tuning).
2. **Prepare data:** Build train-only hour-of-week median baseline (fallback train median for absent hour). Define prediction time and known calendar inputs; optional lag 1/24 only if observed before target, no future imputation.
3. **Build and analyse:** Train one regression model (e.g. random forest/gradient boosting), fit preprocessing on training only, select settings on validation. Clip negative forecasts to zero under declared policy for both methods if needed.
4. **Evaluate and validate:** Score held-out rows on identical timestamps; report MAE/RMSE, high-demand MAE using training-derived 90th percentile, coverage; graph one test week and examine five errors.
5. **Recommend and hand over:** Recommend a monitored trial/rework; old aggregate historical data cannot prove current or station-specific demand.

**Recommended path:** Default: all available hourly 2011–2012 observations, chronological 60/20/20, one-hour-ahead using known calendar only (optional past rentals separately).

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One valid hourly timestamp is constructed, duplicate/missing-hour profile obtained, and target leakage columns casual and registered are explicitly excluded.

**Tools:** Python, pandas, scikit-learn, matplotlib/Jupyter optional; no cloud, paid data or weather API.

**Learning resources:** <https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html> · <https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** source manifest and config/time_split.json
- **D2 — Implementation:** analysis/bike_demand.ipynb or scripts, baseline and regression
- **D3 — Measured results:** evaluation/forecasts.csv, outputs/metrics.csv, forecast_week.png
- **D4 — Validation:** test results and lag/baseline checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | MAE | Mean absolute count error; report both methods; proposed ≥5% relative improvement if baseline>0. |
| K2 | RMSE | Root mean squared count error; same test population. |
| K3 | Peak MAE | MAE for test hours at/above training cnt 90th percentile; report threshold and count. |
| K4 | Coverage | Scored test hours / eligible held-out hours; account for missing/lag exclusions, no future imputation. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: actual 100 and 160; forecast 110 and 140; MAE=15 rentals, RMSE≈15.81 rentals.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-DS-070-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No station redistribution optimisation or real-time weather forecast claim; historical aggregate data, no production deployment.

---
**Mettelo — Built for What’s Next**
