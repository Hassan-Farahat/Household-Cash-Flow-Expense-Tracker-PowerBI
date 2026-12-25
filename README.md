# Household Cash Flow & Expense Tracker (Power BI)

An interactive, app-style Power BI analytics project analyzing household income, expenses, transfers, and savings behavior (2015–2018) using a Kimball-style Star Schema.

- **Source Dataset:** Daily Household Transactions (`2,461` records, `2015–2018`)
- **Currency Standardization:** Indian Rupee (`₹` / INR, 2-decimal precision)

---

## Project Overview

Rather than a standard report layout, this project is designed as a **6-page app** with custom `BACK` / `NEXT` navigation buttons and a consistent dark fintech UI:

1. **Home:** App landing screen with direct icon navigation to each section.
2. **Overview:** Executive KPIs (`Total Income`, `Total Expense`, `Total Transfer-Out`, `Net Cash Flow`, `Savings Rate`), monthly trend, and Top 5 expense categories.
3. **Spending:** `Category` → `Subcategory` treemap breakdown, monthly spending heatmap, and quick insight summary.
4. **Cash Flow & Transfers:** Expense and Transfer-Out breakdown by payment mode, plus the monthly `Savings Rate` trend.
5. **Transactions:** Interactive, searchable ledger table with slicers for `Note_Flag` (`Has Note` / `Empty`) and `TransactionType`.
6. **About Model:** Technical showcase of the Star Schema diagram and key engineering choices.

---

## Data Model & Architecture

Built on a clean **Star Schema** in Power BI with **1-to-many (`1:*`)**, **single-direction** relationships:

- **Fact Table:** `FactTransactions` (foreign keys hidden from report view; redundant text columns dropped in Power Query).
- **Dimension Tables:**
  - `DimDate` (marked as Date table; `Month` sorted by `MonthNum`)
  - `DimCategory` (`Category`, `Subcategory`)
  - `DimMode` (`Mode`)
  - `DimTransactionType` (`TransactionType`)
- **Surrogate Keys:** Integer `*Key` columns used across all relationships.
- **Measures Layer:** Centralized `_Measures` table with core DAX metrics (`Total Income`, `Total Expense`, `Total Transfer-Out`, `Net Cash Flow`, `Savings Rate`) and explicit `₹` dynamic formatting for positive, negative, and zero values.

---

## Key Insights (2015–2018)

| Metric | Total |
| :--- | :--- |
| **Total Income** | `₹3,042,397.35` (`₹3.04M`) |
| **Total Expense** | `₹1,957,390.53` (`₹1.96M`) |
| **Total Transfer-Out** | `₹1,770,780.90` (`₹1.77M`) |
| **Net Cash Flow** | `-₹685,774.08` (`-₹685.77K`) |
| **Overall Savings Rate** | `35.66%` |

- **Cash Flow Note:** Negative overall `Net Cash Flow` (`Total Income - Total Expense - Total Transfer-Out`, particularly in 2017–2018) is driven by `Transfer-Out` transactions (investments and account transfers), not overspending.
- **Savings Trend:** Annual `Savings Rate` reached **`47.31%`** in 2018.

---

## Tools Used

- **Power BI Desktop** (Power Query, Star Schema Modeling, DAX, App-Style UI)
- **Data Format:** CSV (`Daily Household Transactions`)