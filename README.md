# Cash Flow & Cost Tracking — Bank and Finance Benchmark

Structured 4-sheet Excel benchmark and counterparty risk tiering workbook covering **217 Bank & Finance entities** (`41 Banks`, `176 Finance`) from a **2,354-row** consolidated financial dataset (cut-off date: `01-07-2024`).

**Workbook File:** `Cash_Flow_Cost_Tracking_BankFinance_Benchmark_JihanDewana.xlsx`

## Data Source

- **Dataset:** Financial Sheets (`pacificrm/financial-sheets`) on Kaggle — [https://www.kaggle.com/datasets/pacificrm/financial-sheets/code](https://www.kaggle.com/datasets/pacificrm/financial-sheets/code)
- **Cut-off Date:** `01-07-2024`

## Workbook Architecture

- **`Overview`**: Scope, cut-off date (`01-07-2024`), Power Query cleaning pipeline, data scaling/working-capital rules, sheet map, and core field groups.
- **`Master_Data`**: Consolidated foundational table (`2,354` clean entity rows) filtered on `join_key` (removing `__NA__` and incomplete records).
- **`Bank_Finance_Benchmark`**: `217`-entity cohort (`Banks` vs. `Finance`), row-level `Fincon_Risk_Tier` classification, and FinCon data/control notes.
- **`Benchmark_Analysis`**: Executive takeaways, segment benchmark summary, cost/leverage/distress risk lens, counterparty risk tiering summary, and control notes.

## Key Cohort Snapshot (Cut-off: `01-07-2024`)

| Segment | Entities | Median ROE | Median ROA | Median D/E | Median Quick Ratio | Median Altman Z |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Banks** | 41 | 15.35% | 1.21% | 7.86 | 2.84 | 0.79 |
| **Finance** | 176 | 8.61% | 3.11% | 0.15 | 1.97 | 2.30 |
| **Total / Overall** | **217** | **10.69%** | **2.25%** | **0.84** | **2.31** | **1.88** |

## Counterparty Risk Tiering Summary

- **Tier 1 - Low Risk**: `54` entities (`24.88%` — `13` Banks, `41` Finance) -> Scalable onboarding, standard commercial terms, routine monitoring.
- **Tier 2 - Moderate / Watch**: `63` entities (`29.03%` — `8` Banks, `55` Finance) -> Capped exposure, tighter settlement cycles, periodic checks.
- **Tier 3 - High Risk**: `93` entities (`42.86%` — `20` Banks, `73` Finance) -> Strict limits, collateral/upfront terms, tight reconciliation.
- **Unclassified / Check Data**: `7` entities (`3.23%` — `0` Banks, `7` Finance) -> Hold onboarding until missing core ratios are verified.

## Data Hygiene & Control Rules

- **Source Scaling**: `ROE` and `ROA` are scaled by `10,000x` in source feeds; `Debt to Equity`, `Quick Ratio`, and `Altman Z Score` are scaled by `100x`.
- **Working Capital Days (`DPO`, `DRO`, `DIO`)**: Intentionally `NULL`/blank where structurally inapplicable to banking and finance business models.
- **Altman Z Interpretation**: Treated as a comparative control flag alongside profitability, leverage, and liquidity rather than a standalone default verdict—especially for banks where deposit/funding leverage lowers Z-scores.
