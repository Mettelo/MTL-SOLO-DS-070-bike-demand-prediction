# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Score held-out rows on identical timestamps; report MAE/RMSE, high-demand MAE using training-derived 90th percentile, coverage; graph one test week and examine five errors.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time split | Check chronological ordering and no overlapping timestamps. | Train before validation before test; no test tuning. |
| T2 — Leakage | Inspect input columns and five lag timestamps. | No casual/registered/current target/future weather; lags known before target. |
| T3 — Missing-hour fixture | Check gap and duplicate treatment with labelled fixture. | No next-row substitution for exact hour; explicit exclusions. |
| T4 — Metrics check | Independently calculate five errors and baseline median. | MAE/RMSE and baseline agree at declared tolerance. |
| T5 — Rerun | Repeat frozen split/model seed. | Same row IDs and metrics within tolerance. |
