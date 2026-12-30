# Getting started — Hourly Bike Rental Demand Prediction

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python, pandas, scikit-learn, matplotlib/Jupyter optional; no cloud, paid data or weather API. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://scikit-learn.org/stable/auto_examples/applications/plot_time_series_lagged_features.html> · <https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset>.

## First session (30–90 minutes excluding downloads/install)

1. **[UCI Bike Sharing dataset](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)** — Select Download and extract hour.csv and Readme.txt; use hourly file only, not day.csv. Dataset describes Capital Bikeshare 2011–2012.
   - Rights: CC BY 4.0; credit Hadi Fanaee-T, DOI 10.24432/C5W894.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open hour.csv, create timestamp from dteday and hr, verify cnt and identify leaking component columns.

### Direct access and exact file selection

- **[UCI Bike Sharing ZIP](https://archive.ics.uci.edu/static/public/275/bike%2Bsharing%2Bdataset.zip)** — Extract hour.csv and Readme.txt; ignore day.csv.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: all available hourly 2011–2012 observations, chronological 60/20/20, one-hour-ahead using known calendar only (optional past rentals separately).

### First five practical steps
1. Install `pip install pandas scikit-learn matplotlib`. Open hour.csv with pandas; print shape and dtypes, build timestamp with `pd.to_datetime(df['dteday']) + pd.to_timedelta(df['hr'],unit='h')`. Sort, check duplicates, count missing calendar hours but do not assume absent hours have zero rentals.
2. Create 60/20/20 chronological boundaries over unique timestamps; record exact dates and label splits. Features: hr, weekday, holiday, workingday, month, season, year (known calendar). Exclude instant, casual, registered, cnt, contemporaneous observed weather, and future values. If adding lags, use timestamp join for exact prior hour only and document availability assumptions.
3. Build baseline median cnt by training weekday/hour (fallback training median); map validation/test keys, never recompute from test outcomes. Train a single random forest regressor or similar on training; tune one/two settings only using validation MAE; freeze model. Clip negatives with declared rule if applicable.
4. Predict same eligible test timestamps for both methods; calculate MAE, RMSE and high-demand MAE using threshold from train 90th percentile. Plot a full test week with actual and both forecasts, clearly show gaps. Verify five baseline median predictions from training data.
5. Export forecast table, metrics, plotted week and error review; discuss historical dataset scope and why system-level rental count cannot prescribe station redistribution.

**Stop-and-check:** One valid hourly timestamp is constructed, duplicate/missing-hour profile obtained, and target leakage columns casual and registered are explicitly excluded.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Sort timestamps and detect missing/duplicate hours; use real hourly offset not next available row. Freeze chronological boundaries 60/20/20 (no test tuning).

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze UCI Bike Sharing hour.csv, 2011–2012, chronological 60/20/20 split by timestamp; target total rentals cnt at an hour; forecast one hour ahead using calendar known in advance plus past rentals only; optional observed weather as explicitly retrospective scenario, not core forecast. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How accurate is the one-hour-ahead count forecast compared with a historical calendar baseline?
2. When and how badly are high-demand hours missed?
3. Would the result support a limited planning pilot and what additional data are needed?

## Days 2–5 — Build

Build train-only hour-of-week median baseline (fallback train median for absent hour). Define prediction time and known calendar inputs; optional lag 1/24 only if observed before target, no future imputation.

Train one regression model (e.g. random forest/gradient boosting), fit preprocessing on training only, select settings on validation. Clip negative forecasts to zero under declared policy for both methods if needed.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: config/time_split.json; evaluation/forecasts.csv: timestamp,actual_cnt,baseline_cnt,model_cnt,eligible,reason; outputs/metrics.csv, outputs/forecast_week.png.

## Days 5–8 — Validate

Score held-out rows on identical timestamps; report MAE/RMSE, high-demand MAE using training-derived 90th percentile, coverage; graph one test week and examine five errors.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time split | Check chronological ordering and no overlapping timestamps. | Train before validation before test; no test tuning. |
| T2 — Leakage | Inspect input columns and five lag timestamps. | No casual/registered/current target/future weather; lags known before target. |
| T3 — Missing-hour fixture | Check gap and duplicate treatment with labelled fixture. | No next-row substitution for exact hour; explicit exclusions. |
| T4 — Metrics check | Independently calculate five errors and baseline median. | MAE/RMSE and baseline agree at declared tolerance. |
| T5 — Rerun | Repeat frozen split/model seed. | Same row IDs and metrics within tolerance. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | MAE | Mean absolute count error; report both methods; proposed ≥5% relative improvement if baseline>0. |
| K2 | RMSE | Root mean squared count error; same test population. |
| K3 | Peak MAE | MAE for test hours at/above training cnt 90th percentile; report threshold and count. |
| K4 | Coverage | Scored test hours / eligible held-out hours; account for missing/lag exclusions, no future imputation. |

## Final days — Handover

Recommend a monitored trial/rework; old aggregate historical data cannot prove current or station-specific demand.

- **D1 — Discovery and governance:** source manifest and config/time_split.json
- **D2 — Implementation:** analysis/bike_demand.ipynb or scripts, baseline and regression
- **D3 — Measured results:** evaluation/forecasts.csv, outputs/metrics.csv, forecast_week.png
- **D4 — Validation:** test results and lag/baseline checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No station redistribution optimisation or real-time weather forecast claim; historical aggregate data, no production deployment.

**Interpretation example (not project results):** Illustrative: actual 100 and 160; forecast 110 and 140; MAE=15 rentals, RMSE≈15.81 rentals.
