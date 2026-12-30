# Business case study — Hourly Bike Rental Demand Prediction

## Client and situation
Bike-sharing operations planner is the simulated commissioner, not a real engagement or endorsement. A bike-sharing operator wants to anticipate aggregate hourly rentals to support staffing and resource planning, without station-level data.

## Objective and decision
Does a calendar-based one-hour-ahead model outperform a simple historical baseline enough to justify further testing?

## Scope and assumptions
UCI Bike Sharing hour.csv, 2011–2012, chronological 60/20/20 split by timestamp; target total rentals cnt at an hour; forecast one hour ahead using calendar known in advance plus past rentals only; optional observed weather as explicitly retrospective scenario, not core forecast. Data represent their documented release and coverage; verify actual schema and values. Timebox 7–10 days, one participant, no paid service.

## Questions
1. How accurate is the one-hour-ahead count forecast compared with a historical calendar baseline?
2. When and how badly are high-demand hours missed?
3. Would the result support a limited planning pilot and what additional data are needed?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | MAE | Mean absolute count error; report both methods; proposed ≥5% relative improvement if baseline>0. |
| K2 | RMSE | Root mean squared count error; same test population. |
| K3 | Peak MAE | MAE for test hours at/above training cnt 90th percentile; report threshold and count. |
| K4 | Coverage | Scored test hours / eligible held-out hours; account for missing/lag exclusions, no future imputation. |

## Limitations
No station redistribution optimisation or real-time weather forecast claim; historical aggregate data, no production deployment.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
