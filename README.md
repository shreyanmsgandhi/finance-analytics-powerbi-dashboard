# Finance Analytics Dashboard (Power BI)

**Period covered:** January 2023 – April 2026 (40 months)
**Tool:** Microsoft Power BI (data modelling, DAX, interactive report design)
**Credit:** Built following a YouTube Power BI finance analytics tutorial, with my own analysis, insights and write-up.

![Dashboard preview](images/amount_2025.png)

## 1. Project Overview

A financial organization needs one place to monitor transactions, customer behaviour, fees, taxes and transaction performance across business segments and regions. Management found it hard to track:

- Overall transaction growth and year-over-year (YoY) performance
- Monthly trends in transaction amounts
- Successful vs failed transactions
- Customer segment contribution
- State-wise performance
- Transaction-type profitability
- Gender-based customer analysis

This project delivers a two-page interactive Power BI report that answers these questions.

## 2. Report Structure

**Page 1 – Transactions (summary dashboard)**
- KPI cards, six visuals and slicers.
- A **Dynamic Measure** switcher changes every visual between Total Amount, Total Fees, Total Tax and Total Transactions, so one page gives four views.

**Page 2 – Detailed grid (drill-through)**
- Record-level table of Transaction ID, Customer Name, Date, Type, Status, Gender, Segment, State, Amount and Tax.
- Reached by drilling through from the summary page, with a back button to return.

### Screenshots

**Summary page: Total Amount view (Dynamic Measure = Total Amount)**

| 2023 | 2024 |
|---|---|
| ![2023](images/amount_2023.png) | ![2024](images/amount_2024.png) |
| **2025** | **2026 (Jan–Apr)** |
| ![2025](images/amount_2025.png) | ![2026](images/amount_2026.png) |

**Dynamic Measure switcher: the same page for Fees, Tax and Transactions (2025 shown)**

| Total Fees | Total Tax | Total Transactions |
|---|---|---|
| ![Fees](images/fees_2025.png) | ![Tax](images/tax_2025.png) | ![Transactions](images/transactions_2025.png) |

*The 2023–2026 versions of each measure are in the `images/` folder (`fees_2023.png`, `tax_2024.png` and so on).*

**Detail page (drill-through grid)**

![Drill-through detail](images/drill_through_detail.png)

## 3. Key Numbers (Jan 2023 – Apr 2026)

| Metric | Value |
|---|---|
| Total Amount | ₹455.53M |
| Total Transactions | 50.00K |
| Average Transaction Value | ₹9.11K |
| Total Fees | ₹726.24K |
| Total Tax | ₹130.74K |

| Year | Amount | Transactions | Success rate |
|---|---|---|---|
| 2023 | ₹137.07M | 15.03K | 85.6% |
| 2024 | ₹135.62M | 15.03K | 85.0% |
| 2025 | ₹137.53M | 14.94K | 85.4% |
| 2026 (Jan–Apr) | ₹45.32M | 4.99K | 85.9% |

## 4. Key Insights

1. **Flat, stable business.** Yearly value stays at about ₹135–138M and about 15K transactions, with no real growth. Average transaction value stays near ₹9.0–9.2K.
2. **About 15% of transactions are not successful.** Roughly 10% fail (about ₹14M a year) and about 4% stay pending. The rate has barely changed in 40 months, which suggests a structural cause.
3. **Loan EMI and Transfer drive about 55% of value.** In 2025, Loan EMI was ₹40.0M and Transfer ₹36.2M, followed by Deposit at ₹20.3M.
4. **Retail is the core segment.** It brings ₹74–76M a year (about 55%). Premium and SME are the next best growth opportunities, while Corporate and Wealth are small.
5. **Maharashtra leads every year** (₹20M in 2023, ₹22M in 2025), followed by Karnataka, Gujarat and Tamil Nadu. Smaller states contribute only ₹5–6M.
6. **Seasonality.** Monthly value swings between about ₹10M and ₹12.5M. February is a recurring dip (the lowest month in 2024 and 2026), the lowest month is October in 2023 and September in 2025, and May is the peak in 2023 and 2024 (July in 2025).
7. **Balanced gender split.** Women account for 51.1% of value in 2023, rising to 52.8% in 2025.
8. **Fees and tax are growing faster than value in 2026.** Fees are up about 7.2% and tax about 7.1% while amount is down 1.2%. This is worth investigating by transaction type and segment.

## 5. Recommendations

- Investigate the causes of failed and pending transactions, the largest recoverable value.
- Protect Loan EMI and Transfer flows, since the business depends on them.
- Grow Premium and SME customers and expand in smaller states.
- Plan campaigns and support for the low months.
- Break down the 2026 fee and tax increase before drawing conclusions.

## 6. How It Was Built

### Data
- **Two tables:** `Finance Transactions` (fact) and `Customers` (dimension), based on a scaled-down sample of a fictional bank.
- **Transactions:** about 50K rows and 15 columns (ID, date, account and customer ID, type, channel, merchant category, amount, fee, tax, currency, status, fraud flag, risk score, reference number). The raw file had 50,069 rows, including 69 duplicate Transaction IDs, leaving exactly 50,000 unique transactions.
- **Customers:** 5,000 rows and 11 columns (name, gender, date of birth, city, state, occupation, segment, annual income, join date).

### Data cleaning (Power Query)
| Issue found | Fix |
|---|---|
| 69 duplicate Transaction IDs (primary key) | Removed duplicates |
| Extra spaces in Channel Type | Trim |
| 9 negative values in Amount | Absolute value |
| 24 null values in Fee Amount | Replaced with the column average (₹14.52) |
| Mixed "INR" / "inr" in Currency | Converted to upper case |
| First and last name in separate columns | Merged into `Customer Name` |

Checks run before cleaning: data types, column quality and distribution, and key uniqueness.

### Data model
- Star schema: `Customers` (1) → `Finance Transactions` (many) on Customer ID.
- `Calendar` table (1) → `Finance Transactions` (many) on date. It is generated with `CALENDAR(MIN(date), MAX(date))`, covering 1 Jan 2023 to 30 Apr 2026 with no missing dates.

### Key DAX measures
Full list in [`measures.dax`](measures.dax).

```DAX
Total Amount = SUM(finance_transactions[amount])

Total Transactions = COUNT(finance_transactions[transaction_id])

PY Amount = CALCULATE([Total Amount], SAMEPERIODLASTYEAR('Calendar Table'[Date]))

YoY % Amount =
VAR Curr = [Total Amount]
VAR Prev = [PY Amount]
RETURN
    IF ( ISBLANK ( Prev ), BLANK (), DIVIDE ( Curr - Prev, Prev ) )
```
- **Measures built:** Total Amount, Fees, Tax, Transactions and Average Transaction Value, each with a prior-year (`PY`) measure and a `YoY %` measure.
- **Dynamic Measure:** a field parameter that lets one set of visuals switch between Amount, Fees, Tax and Transactions.
- **Calendar Table:** `CALENDAR(MIN(date), MAX(date))` with Year, Month and Month-number columns (the month number is used to sort months correctly).
- `SAMEPERIODLASTYEAR` compares like with like: Jan–Apr 2026 is compared with Jan–Apr 2025, not the full year. For 2023 there is no earlier year, so `ISBLANK` returns a blank and the card shows a dash.

### Design
Custom 1800 × 950 canvas, left navigation panel, a logo and a custom icon for each KPI card (see `assets/`), multi-row KPI cards with YoY reference labels, a single-select Year slicer, ₹ formatting, and a drill-through detail page with CSV export.

### Assumptions to note
- Only 9 amounts were negative and 24 fees were null, so neither choice changes the totals materially. Negative amounts were converted with absolute value, and null fees were filled with the average. In a real project I would confirm both with the business first, since a negative amount could be a refund or reversal.

## 7. Skills Demonstrated

Power BI · Power Query data cleaning · DAX measures (time intelligence) · Data modelling · Calendar table · KPI design · Dynamic measure switching · Drill-through reports · Business storytelling

## 8. Files

- `Finance_Analytics.pbix` – Power BI report
- `docs/data_dictionary.md` – every column of both tables, data quality issues and how they were handled
- `measures.dax` – all DAX measures, the field parameter and the calendar table
- `assets/` – logo and KPI icons used in the report design
- `images/` – 17 dashboard screenshots (4 measures × 4 years, plus the drill-through page)
