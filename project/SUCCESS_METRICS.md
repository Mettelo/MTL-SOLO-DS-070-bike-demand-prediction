# Measurable success outcomes — MTL-SOLO-DS-070

Does a calendar-based one-hour-ahead model outperform a simple historical baseline enough to justify further testing?

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | MAE | Mean absolute count error; report both methods; proposed ≥5% relative improvement if baseline>0. |
| K2 | RMSE | Root mean squared count error; same test population. |
| K3 | Peak MAE | MAE for test hours at/above training cnt 90th percentile; report threshold and count. |
| K4 | Coverage | Scored test hours / eligible held-out hours; account for missing/lag exclusions, no future imputation. |

Report actual values, exact denominator and unit, calculation query/script, release and filter, exceptions and comparisons. Missing metric is unavailable, not zero. Proposed targets are not results; if model misses target explain retain/rework decision. Independent manual/source spot checks required.

**Worked illustration:** Illustrative: actual 100 and 160; forecast 110 and 140; MAE=15 rentals, RMSE≈15.81 rentals.

Record all results in final submission; no unsupported generalisation. No station redistribution optimisation or real-time weather forecast claim; historical aggregate data, no production deployment.
