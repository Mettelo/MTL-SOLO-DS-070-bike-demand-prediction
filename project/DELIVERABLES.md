# Deliverables — MTL-SOLO-DS-070

- **D1 — Discovery and governance:** source manifest and config/time_split.json
- **D2 — Implementation:** analysis/bike_demand.ipynb or scripts, baseline and regression
- **D3 — Measured results:** evaluation/forecasts.csv, outputs/metrics.csv, forecast_week.png
- **D4 — Validation:** test results and lag/baseline checks
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Minimum evidence |
|---|---|
| D1 | Actual source links/version/date/hash/licence; scope, stakeholder, grain, field mapping, actual input counts and assumptions; predeclared sample/splits/thresholds where relevant. |
| D2 | Runnable implementation or editable project; reproducible configuration, input/output paths, transformation decisions and clear failure messages. Implement the specific contract below. |
| D3 | Actual measured K1–K4, numerator/denominator/units and quality exceptions; editable table and labelled visual(s), no invented values. |
| D4 | Executed T1–T5, expected vs observed evidence, independently recomputed checks, defects and retest. |
| D5 | One-page sponsor decision, 3 measured findings, 2 next actions, one uncertainty, scope boundary, runbook with instructions for source acquisition, setup, run/refresh and checks. |
| D6 | Evidence index D1–D6, AC1–AC6, T1–T5, K1–K4; review access, exact commit/tag, assistance attribution. |

## Contract
config/time_split.json; evaluation/forecasts.csv: timestamp,actual_cnt,baseline_cnt,model_cnt,eligible,reason; outputs/metrics.csv, outputs/forecast_week.png.

Equivalent paths/tools allowed only if evidence map and contract are preserved. Use labelled fixtures only for testing. Output should not contain unrestricted redistribution of data contrary to licence.
