# Practical implementation walkthrough — Hourly Bike Rental Demand Prediction

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: all available hourly 2011–2012 observations, chronological 60/20/20, one-hour-ahead using known calendar only (optional past rentals separately).

## 2. Acquire actual data
- **[UCI Bike Sharing ZIP](https://archive.ics.uci.edu/static/public/275/bike%2Bsharing%2Bdataset.zip)** — Extract hour.csv and Readme.txt; ignore day.csv.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Install `pip install pandas scikit-learn matplotlib`. Open hour.csv with pandas; print shape and dtypes, build timestamp with `pd.to_datetime(df['dteday']) + pd.to_timedelta(df['hr'],unit='h')`. Sort, check duplicates, count missing calendar hours but do not assume absent hours have zero rentals.

### Step 2
Create 60/20/20 chronological boundaries over unique timestamps; record exact dates and label splits. Features: hr, weekday, holiday, workingday, month, season, year (known calendar). Exclude instant, casual, registered, cnt, contemporaneous observed weather, and future values. If adding lags, use timestamp join for exact prior hour only and document availability assumptions.

### Step 3
Build baseline median cnt by training weekday/hour (fallback training median); map validation/test keys, never recompute from test outcomes. Train a single random forest regressor or similar on training; tune one/two settings only using validation MAE; freeze model. Clip negatives with declared rule if applicable.

### Step 4
Predict same eligible test timestamps for both methods; calculate MAE, RMSE and high-demand MAE using threshold from train 90th percentile. Plot a full test week with actual and both forecasts, clearly show gaps. Verify five baseline median predictions from training data.

### Step 5
Export forecast table, metrics, plotted week and error review; discuss historical dataset scope and why system-level rental count cannot prescribe station redistribution.


## 4. Completion checkpoint

One valid hourly timestamp is constructed, duplicate/missing-hour profile obtained, and target leakage columns casual and registered are explicitly excluded.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
