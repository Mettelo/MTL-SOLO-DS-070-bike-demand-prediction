# Acceptance criteria — MTL-SOLO-DS-070

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Time split | Check chronological ordering and no overlapping timestamps. | Train before validation before test; no test tuning. |
| T2 — Leakage | Inspect input columns and five lag timestamps. | No casual/registered/current target/future weather; lags known before target. |
| T3 — Missing-hour fixture | Check gap and duplicate treatment with labelled fixture. | No next-row substitution for exact hour; explicit exclusions. |
| T4 — Metrics check | Independently calculate five errors and baseline median. | MAE/RMSE and baseline agree at declared tolerance. |
| T5 — Rerun | Repeat frozen split/model seed. | Same row IDs and metrics within tolerance. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
