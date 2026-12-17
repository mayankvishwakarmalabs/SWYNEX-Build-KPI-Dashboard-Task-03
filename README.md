# 📊 Retail Profitability: Management KPI Dashboard

**Data Analyst Internship · Curriculum V2 · Task 03**


## 🎯 Headline results (Region = All, Month = All)

| 💰 Net sales | 📈 Gross profit | 🧮 Margin | ↩️ Return rate |
|:---:|:---:|:---:|:---:|
| **699,180** | **244,663** | **35.0%** | **8.1%** |

483 orders · 1 January to 30 May 2026 · amounts in currency units

## ✨ Features

- 🔎 Region and Month dropdown filters
- 🗂️ Four KPI cards with a date range
- 📉 Monthly trend (follows Region)
- 🏷️ Category margin (follows Region and Month)
- 🌍 Regional comparison (follows Month)
- ✅ Reconciliation and validation sheets



## 🧹 Data cleaning

Region and category text is trimmed and proper-cased first. No values are imputed.

| Rule | Rows |
|---|---:|
| Raw records | 525 |
| Duplicates removed | −25 |
| Invalid dates removed | −10 |
| Missing unit price removed | −7 |
| **Rows analysed** | **483** |

## KPI definitions

| KPI | Formula |
|---|---|
| Net sales | quantity × unit_price, non-returned orders |
| Gross profit | net sales − (quantity × unit_cost), non-returned orders |
| Margin % | gross profit ÷ net sales |
| Return rate | returned orders ÷ included orders |

## Validation

| ID | Test | Observed | Result |
|---|---|---|:---:|
| T01 | All regions and months | 699,180 · 483 orders | ✅ |
| T02 | Empty selection (2026-12) | 0 orders, margin n/a, no-data message | ✅ |
| T03 | Invalid and duplicate rows | 42 of 525 excluded | ✅ |
| T04 | North, 2026-01 | 20 orders · 20,150 net · 7,512.47 gross profit | ✅ |


## 📁 Project files

| File | Purpose |
|---|---|
| `retail-sales-raw.csv` | Original input |
| `Task03_KPI_Dashboard.xlsx` | Dashboard, cleaning, reconciliation and tests |
| `validation-results.csv` | Test log |
| `dashboard-validation-completed.xlsx` | All and North reconciliation |
| `dashboard Screenshot` | Dashboard snapshot |


## Assumptions and limitations

- A returned order is treated as a full return with no cost retained.
- No discount, tax or currency information is provided.
- Filters are dropdowns, not PivotTable slicers.
- `Clean_Data` formulas cover exactly 525 rows, and expected values apply to this dataset only.
- The workbook has not yet been tested in Microsoft Excel.

## 🔁 Reproduce

Paste the supplied CSV values into `Raw_Data` rows 2–526, keeping the column order. Then check that the **Reconciliation** sheet shows PASS.

![pizzahut logo](https://github.com/mayankvishwakarmalabs/SWYNEX-Build-KPI-Dashboard-Task-02-/blob/main/Screenshot%202026-12-17%20112858.png)
