# Requirements traceability — MTL-SOLO-DS-070

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Sort timestamps and detect missing/duplicate hours; use real hourly offset not next available row. Freeze chronological boundaries 60/20/20 (no test tuning). | D1 | AC1 | T1 plus artefact |
| R2 — Build train-only hour-of-week median baseline (fallback train median for absent hour). Define prediction time and known calendar inputs; optional lag 1/24 only if observed before target, no future imputation. | D2 | AC2 | T2 plus artefact |
| R3 — Train one regression model (e.g. random forest/gradient boosting), fit preprocessing on training only, select settings on validation. Clip negative forecasts to zero under declared policy for both methods if needed. | D2 | AC2 | T3 plus artefact |
| R4 — Score held-out rows on identical timestamps; report MAE/RMSE, high-demand MAE using training-derived 90th percentile, coverage; graph one test week and examine five errors. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend a monitored trial/rework; old aggregate historical data cannot prove current or station-specific demand. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
