# QA Deviation Trend Analysis

Trend analysis of 600 pharmaceutical deviations across three manufacturing sites, carried out from the perspective of a QA data analyst. The project combines data validation, exploratory analysis and risk-based prioritisation to answer one question: **where should Quality Assurance focus first?**

> **Note:** all data in this project is synthetic. Sites, products and deviations are fictitious. The project demonstrates the analytical method, not the state of a real site.

## Key result

**Recurring deviations rarely trigger a CAPA.** The CAPA decision is driven almost entirely by severity, not by recurrence. 81 of 87 recurring Minor deviations have no CAPA, including 23 of 30 recurring deviations caused by unclear procedures. As a result, the same deviations keep coming back:

```
Procedure is unclear → Deviation rated Minor → No CAPA is opened → SOP is not revised → Deviation recurs
```

Where CAPAs do exist, they work: 87% of assessed CAPAs were effective. The gap lies in triggering them.

![Recurring rate by root cause](charts/recurring_by_root_cause.png)

## Business questions

| # | Question |
|---|---|
| Q1 | Which sites, departments, products and deviation categories generate the most deviations? |
| Q2 | Are there meaningful trends over time? |
| Q3 | Which deviation types are associated with longer closure times or overdue investigations? |
| Q4 | Are there recurring or root-cause patterns that require CAPA or management attention? |
| Q5 | Which areas should QA prioritise for further investigation? |

## Data

- **600 deviations**, January 2024 – June 2026
- **3 sites** (Basel, Kaiseraugst, Visp), 5 departments, 4 products, 7 deviation categories
- **17 fields**, including severity, root cause, recurrence, CAPA status, effectiveness check, closure days and target closure days

The full data dictionary is included in the Excel file (sheet `Data_Dictionary`).

## Approach

1. **Validate** – completeness, duplicates, data types, category labels and logical consistency between related columns
2. **Analyse** – counts, shares and rates by site, department, product, category, severity and root cause, using only reliable group sizes
3. **Prioritise** – combine risk indicators (severity, overdue rate, recurring rate) by site and category, and rank actions by scope, strength of evidence and potential impact

## Data validation

The dataset is complete (no missing values, no duplicate IDs, consistent labels), but checks between related columns revealed three data-integrity issues:

| Issue | Records | Handling in the analysis |
|---|---|---|
| Target closure time does not match severity | 9 | Corrected overdue status used (4 deviations were wrongly flagged as overdue) |
| Open CAPAs that already have an effectiveness result | 33 of 40 | CAPA effectiveness analysed on closed CAPAs only |
| CAPA closed while the investigation is still open | 6 | Flagged for review |

The original data was never overwritten; corrections are stored in separate columns so they remain traceable.

## Key findings

| Section | Finding | Evidence |
|---|---|---|
| Q1 | Basel generates almost half of all deviations | 285 of 600 (47.5%) |
| Q1 | Manufacturing accounts for half of all critical deviations | 14 of 28, compared to 36.7% of all deviations |
| Q1 | Material deviations are notably frequent in Visp Manufacturing | 27% vs. 6–10% at other sites (11 cases) |
| Q2 | The deviation burden is stable over time | ~20 per month; Jan–Jun: 127 / 129 / 120 (2024–2026) |
| Q2 | No reliable seasonal pattern | Only July was consistently lower (13 in 2024 and 2025) |
| Q3 | Overdue closures are systemic, not category-specific | 40% overall; 33–45% across all categories |
| Q3 | Minor deviations are overdue more often than Major | 44% vs. 26%; Minor median closure (28 days) sits right at the 30-day target |
| Q4 | Human error is the most frequent root cause | 22.3%; a further 8.8% remain Unknown |
| Q4 | Procedure unclear has the highest recurring rate | 30.6% vs. 18.8% overall |
| Q4 | Recurrence does not trigger a CAPA | Recurring deviations receive a CAPA less often than non-recurring ones (27% vs. 34%) |
| Q5 | Kaiseraugst – Equipment closes late most often | 81% overdue (31 deviations), twice the overall rate |
| Q5 | Basel – Laboratory has the most severe deviations | 54% Major / Critical (37 deviations), twice the overall rate |

![Monthly deviations with 3-month rolling average](charts/monthly_trend.png)

## Recommendations

| Priority | Area | Recommended action |
|---|---|---|
| 1 | CAPA process | Make recurrence an automatic CAPA trigger regardless of severity; revise SOPs behind Procedure unclear deviations |
| 2 | Data integrity | Correct the 48 inconsistent records; add system rules that prevent invalid status combinations |
| 3 | Kaiseraugst – Equipment | Investigate the causes of delayed closure (resources, spare parts, ownership) |
| 4 | Basel – Laboratory | Review laboratory deviations for common causes |
| 5 | Minor closure target | Review whether the 30-day target is realistic, or whether Minor deviations are deprioritised |

**To monitor:** critical and Material deviations in Visp, investigation quality (Human error and Unknown root causes), lower deviation counts in July.

## Limitations

- **Synthetic data:** the findings illustrate the method and do not describe a real organisation.
- **No production volume:** without batch numbers per site or product, counts cannot be converted into true deviation rates. Basel's high count may simply reflect higher output.
- **Small groups:** results for Critical deviations and for some site–category combinations rest on few cases and are not interpreted. Combinations with fewer than 15 deviations were excluded from the risk table.
- **Short time span:** 2.5 years of data are not enough to confirm seasonal effects.

## Repository structure

```
├── Analysis.ipynb                                # Full analysis: validation, Q1–Q5, recommendations
├── QA_Deviation_Trend_Analysis_Project.xlsx      # Synthetic dataset, data dictionary, project brief
├── QA_Deviation_Trend_Analysis.pptx              # 12-slide summary presentation
├── charts/                                       # Exported charts used in this README
└── README.md
```

## How to run

```bash
pip install pandas matplotlib openpyxl jinja2 jupyter
jupyter notebook Analysis.ipynb
```

`openpyxl` is needed to read the Excel file, `jinja2` for the colour-coded risk table in Q5.

## Tools and skills

- **Python:** pandas (groupby, crosstab, aggregation, filtering, rolling averages), matplotlib
- **Data quality:** validation of completeness, consistency and workflow logic, with documented corrections
- **GMP / QA concepts:** deviation management, root cause analysis, CAPA and effectiveness checks, data integrity
- **Communication:** findings translated into prioritised, actionable recommendations
