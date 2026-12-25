# Task 04: Present quantified recommendations (Retail profitability, simulated)

Ranks three margin improvements for a simulated retail business and estimates the gross profit impact of each. Deliverables: a decision memo and a 6-slide presentation, with validation evidence.

> All data is **synthetic practice data** supplied by the internship (SWYNEX Technologies). No credentials or personal information are used. Scenario figures are illustrative estimates, not guarantees.

## What is in this folder

```
task04/
├── README.md                                   this file
├── recommendations.ipynb                       all calculations (Cells 1-7)
├── Retail_Profitability_Recommendations.pptx   presentation (6 slides, with speaker notes)
├── decision_memo (exported file)               one-page decision memo
├── data/
│   ├── clean_transactions.csv                  validated input (483 rows, from Task 01)
│   ├── retail-sales-raw.csv                    original supplied input (525 rows, untouched)
│   └── data-dictionary.csv                     column definitions
├── output/
│   ├── recommendations.xlsx                    ranked recommendations with estimates and ranges
│   └── validation.csv                          validation tests T01-T04 (expected, observed, evidence)
└── evidence/                                   screenshots of the notebook outputs
```

## Inputs

| File | Rows | Use |
|---|---|---|
| `data/retail-sales-raw.csv` | 525 | Original supplied input (not edited) |
| `data/clean_transactions.csv` | 483 | Working input, produced in Task 01 from the raw file |
| `data/data-dictionary.csv` | - | Column meanings |

Columns: `order_id, date, region, category, quantity, unit_price, unit_cost, returned` (plus `revenue` in the clean file). Dates run from **2026-01-01 to 2026-05-30**. Regions: East, North, South, West. Categories: Accessories, Electronics, Home, Office.

## Workflow: original to output

1. **Raw input:** `retail-sales-raw.csv` (525 records).
2. **Task 01, clean:** remove 25 exact duplicates and quarantine 17 rows with an invalid date or missing unit price, leaving **483 clean orders** (525 = 25 + 17 + 483). Category names are trimmed and set to Title Case.
3. **Task 02 and Task 03, analyse and report:** KPIs by month, region and category, then a Power BI dashboard reconciled to the analysis.
4. **Task 04, recommend:**
   - Cell 1: load the clean file and rebuild the KPIs (net sales 699,180.00, cost 454,517.12, gross profit 244,662.88, 39 returned orders). These must match Tasks 2 and 3.
   - Cell 2: measure what returns cost (39 returned orders, 55,790 sales value, 20,567.19 gross profit forgone).
   - Cell 3: scenario 1, South returns.
   - Cell 4: scenario 2, South unit costs.
   - Cell 5: scenario 3, price change on the 120 and 250 price tiers.
   - Cell 6: rank the three scenarios and save `output/recommendations.xlsx`.
   - Cell 7: run the validation tests and save `output/validation.csv`.
5. **Outputs:** decision memo and presentation, built from the numbers in `output/recommendations.xlsx`.

## KPI definitions (same as Tasks 02 and 03)

| KPI | Definition |
|---|---|
| Net sales | sum of quantity x unit_price on **non-returned** orders |
| Cost | sum of quantity x unit_cost on the same orders |
| Gross profit | net sales - cost |
| Gross margin | gross profit / net sales |
| Return rate | returned orders / all orders |

Amounts are in currency units; the currency is not specified in the source data.

## Observed findings

| # | Finding | Values |
|---|---|---|
| 1 | South returns the most | 11 returned orders, 21,820 sales value, 8,488.89 gross profit forgone; return rate 9.73% |
| 2 | South earns the least margin | 33.57% against 34.99% overall, on 142,400 net sales |
| 3 | The 120 and 250 price tiers are weakest | 33.57% and 33.56% margin on 173,450 net sales (194 sold orders) |

## Ranked recommendations (scenario estimates)

| Rank | Action | Assumption | Estimated gain | Range |
|---|---|---|---|---|
| 1 | Cut South returns by 25% | Recovered orders earn the same margin as the returned orders they replace | 2,122.22 | 848.89 to 4,244.44 (10% to 50% cut) |
| 2 | Lower South unit costs by 2% | Prices and volumes stay the same | 1,891.81 | 945.91 to 2,837.72 (1% to 3% cut) |
| 3 | Raise price 2% on the 120 and 250 tiers | Volume falls 3%; unit cost per item unchanged | 1,618.37 | 384.62 to 3,469.00 (volume loss 5% to 0%) |

Ranking is by estimated gross profit gain in the headline case. The three together total about 5,632 (2.3% of gross profit), which is an **upper bound**, because the two South actions touch the same orders.

Formulas:
- Scenario 1: reduction x gross profit of returned South orders (8,488.89).
- Scenario 2: cost reduction x cost of non-returned South orders (94,590.51).
- Scenario 3: gain = new gross profit - old gross profit, where new net sales = old x (1 + price rise) x (1 - volume loss) and new cost = old x (1 - volume loss), on the 120 and 250 tiers (base net sales 173,450, cost 115,231.32).

## Validation

Saved in `output/validation.csv`; PASS or FAIL is computed in code, not typed.

| ID | Test | Expected | Observed | Result |
|---|---|---|---|---|
| T01 | Normal input | 2122.22 | 2122.22 | PASS |
| T02 | Missing or empty input | ValueError: input has no rows | ValueError: input has no rows | PASS |
| T03 | Constraint violation (reduction of 150%) | ValueError: reduction must be between 0 and 1 | ValueError: reduction must be between 0 and 1 | PASS |
| T04 | Reconciliation to Task 02 gross profit | 244662.88 | 244662.88 | PASS |

Documented constraints: the returns reduction must be between 0 and 1, and the input table must have at least one row.

## Assumptions and decisions

- Returned orders are excluded from net sales and cost, and counted in the return rate.
- A recovered (not returned) order is assumed to earn the same margin as the returned order it replaces.
- The price scenario assumes volume falls 3% in the headline case, and shows 0% and 5% as the range.
- Scenario estimates cover the same five months as the data (January to May 2026).
- Headline figures are rounded to the cent; the 4,244.44 upper bound for scenario 1 is a half-cent rounding case.

## Setup (how to reproduce)

1. Install Python 3 with `pandas`, `numpy` and `openpyxl`, and open the notebook in VS Code or Jupyter.
2. Put the three data files in `data/`, and create an empty `output/` folder.
3. Open `recommendations.ipynb` and run Cells 1 to 7 in order. Cell 1 should print `(483, 9)` and `699180.0 454517.12 244662.88`, then `39`.
4. Check that `output/recommendations.xlsx` and `output/validation.csv` were created.

## Limitations

- The data is synthetic and covers only five months, so seasonal effects are not captured.
- The estimates rest on stated assumptions, with no real price-sensitivity or supplier-cost data.
- The two South actions overlap, so the total is an upper bound and not the sum of independent gains.
- The currency is not specified, so amounts have no currency symbol.
- Small groups (for example one region and category pair has only a few orders) make some percentages unreliable.
