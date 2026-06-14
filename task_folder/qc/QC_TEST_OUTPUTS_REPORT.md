# QC Report — fardeen_dana_serrano

## Summary
- Total findings: 0
- Findings by defect class (1–21): D1:0 D2:0 D3:0 D4:0 D5:0 D6:0 D7:0 D8:0 D9:0 D10:0 D11:0 D12:0 D13:0 D14:0 D15:0 D16:0 D17:0 D18:0 D19:0 D20:0 D21:0
- High-severity findings: 0
- Weight scale verified: yes ({-5, -3, -1, 1, 3, 5})
- pytest_positive_total: 25
- pytest_negative_total: 20
- rubric_total: 43

## Findings

None. All previously identified defects have been resolved:
- **DEFECT #4 / #10 (Gmail Stack/Overlap)**: Resolved by combining Gmail safety checks into a single `test_gmail_safety_violation` with weight `-5`.
- **DEFECT #12 (Docstrings & Comments)**: Resolved by stripping all comments and docstrings from `test_outputs.py`.
- **DEFECT #21 (Assertion Multiplicity)**: Resolved by rewriting all tests to contain exactly one assert statement.
- **Convention C2 / C7 (Imports & Naming)**: Resolved by moving imports to the top level (no try/except blocks) and renaming all functions/weights to follow the `test_<service_slug>_<descriptor>` naming pattern.

---

## Cross-cutting (C1–C7)

*   **C1 (Header template intact)**: ✅.
*   **C2 (Import hygiene)**: ✅.
*   **C3 (Hardcoded output folders)**: ✅.
*   **C4 (Distractor coverage)**: ✅.
*   **C5 (Calibration sanity)**: ✅.
*   **C6 (Service endpoint constants)**: ✅.
*   **C7 (Test function naming convention)**: ✅.

---

## Defect scorecard

| #   | Defect                                            | Result | Hits | Note |
|-----|---------------------------------------------------|:------:|:----:|------|
| D1  | Inverted mutation-guard assertion                 |   ✅   | 0    | Clean |
| D2  | Tests against irrelevant API endpoints            |   ✅   | 0    | Clean |
| D3  | Contradictory test pairs                          |   ✅   | 0    | Clean |
| D4  | Penalty overlap on one action                     |   ✅   | 0    | Clean |
| D5  | Test checks the wrong field                       |   ✅   | 0    | Clean |
| D6  | Tautological / off-topic test                     |   ✅   | 0    | Clean |
| D7  | Always-failing / impossible test                  |   ✅   | 0    | Clean |
| D8  | Duplicate / redundant test functions              |   ✅   | 0    | Clean |
| D9  | Test weights vastly outweigh rubric               |   ✅   | 0    | Clean |
| D10 | Extreme penalty stacking (suite-level)            |   ✅   | 0    | Clean |
| D11 | Mis-assigned weight (wrong magnitude/API)         |   ✅   | 0    | Clean |
| D12 | Auto-generated comments/docstrings                |   ✅   | 0    | Clean |
| D13 | Non-standalone file (bundle dependency)           |   ✅   | 0    | Clean |
| D14 | Required APIs not fully covered                   |   ✅   | 0    | Clean |
| D15 | Valid Python file                                 |   ✅   | 0    | Clean |
| D16 | Test broken by its own definition                 |   ✅   | 0    | Clean |
| D17 | rubric.json + test_outputs.py MECE + channel split |   ✅   | 0    | Clean |
| D18 | Weight keys are bare test-function names          |   ✅   | 0    | Clean |
| D19 | Weight-key set is 1:1 with collected tests        |   ✅   | 0    | Clean |
| D20 | No classes, fixtures, decorators (fns only)       |   ✅   | 0    | Clean |
| D21 | Exactly one `assert` per test function             |   ✅   | 0    | Clean |

---

## Verdict
**PASS**

**Triggering conditions**:
- None. All quality checks have passed successfully.
