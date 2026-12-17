# 📊 Retail Profitability: Management KPI Dashboard

**Data Analyst Internship · Curriculum V2 · Task 03**

![Excel](https://img.shields.io/badge/Excel-Dashboard-217346) ![Validation](https://img.shields.io/badge/Validation-4%2F4%20passed-brightgreen) ![Data](https://img.shields.io/badge/Data-Synthetic-blue) ![Task 02](https://img.shields.io/badge/Task%2002%20check-Pending-orange)

> An Excel dashboard with Region and Month filters, reconciled KPI totals and documented test evidence. The data is a fictional practice case.

---

## 🎯 Headline results (Region = All, Month = All)

| 💰 Net sales | 📈 Gross profit | 🧮 Margin | ↩️ Return rate |
|:---:|:---:|:---:|:---:|
| **699,180** | **244,663** | **35.0%** | **8.1%** |

483 orders · 1 January to 30 May 2026 · amounts in currency units (none specified in the source)

## ✨ Features

- 🔎 Region and Month dropdown filters
- 🗂️ Four KPI cards with a date range
- 📉 Monthly trend (follows Region)
- 🏷️ Category margin (follows Region and Month)
- 🌍 Regional comparison (follows Month)
- ✅ Reconciliation and validation sheets

## 🔄 Workflow

```mermaid
flowchart LR
  A[retail-sales-raw.csv] --> B[Raw_Data] --> C[Clean_Data] --> D[Dashboard] --> E[Reconciliation] --> F[Validation]
```

## 🚀 How to use

1. Open `Task03_KPI_Dashboard.xlsx` and go to the **Dashboard** sheet.
2. Pick a **Region** (cell B3) and a **Month** (cell E3).
3. Set both to **All** to reset.
4. Choose **2026-12** to see the no-data state.

## 🧹 Data cleaning

Region and category text is trimmed and proper-cased first. No values are imputed.

| Rule | Rows |
|---|---:|
| Raw records | 525 |
| Duplicates removed | −25 |
| Invalid dates removed | −10 |
| Missing unit price removed | −7 |
| **Rows analysed** | **483** |

## 📐 KPI definitions

| KPI | Formula |
|---|---|
| Net sales | quantity × unit_price, non-returned orders |
| Gross profit | net sales − (quantity × unit_cost), non-returned orders |
| Margin % | gross profit ÷ net sales |
| Return rate | returned orders ÷ included orders |

## 🧪 Validation

| ID | Test | Observed | Result |
|---|---|---|:---:|
| T01 | All regions and months | 699,180 · 483 orders | ✅ |
| T02 | Empty selection (2026-12) | 0 orders, margin n/a, no-data message | ✅ |
| T03 | Invalid and duplicate rows | 42 of 525 excluded | ✅ |
| T04 | North, 2026-01 | 20 orders · 20,150 net · 7,512.47 gross profit | ✅ |

Expected values come from a separate Python (pandas) calculation. Workbook formulas were recalculated in LibreOffice.

## 📁 Project files

| File | Purpose |
|---|---|
| `retail-sales-raw.csv` | Original input |
| `Task03_KPI_Dashboard.xlsx` | Dashboard, cleaning, reconciliation and tests |
| `validation-results.csv` | Test log |
| `dashboard-validation-completed.xlsx` | All and North reconciliation |
| `dashboard-evidence.pdf` | Dashboard snapshot |

## 🛠️ Tools

Microsoft Excel workbook format · Python (openpyxl, pandas) · LibreOffice

## ⚠️ Assumptions and limitations

- A returned order is treated as a full return with no cost retained.
- No discount, tax or currency information is provided.
- **Reconciliation to Task 02 is pending**, as its totals were not supplied.
- Filters are dropdowns, not PivotTable slicers.
- `Clean_Data` formulas cover exactly 525 rows, and expected values apply to this dataset only.
- The workbook has not yet been tested in Microsoft Excel.

## 🔁 Reproduce

Paste the supplied CSV values into `Raw_Data` rows 2–526, keeping the column order. Then check that the **Reconciliation** sheet shows PASS.
