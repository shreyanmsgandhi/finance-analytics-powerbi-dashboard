# Data Dictionary

The report uses two CSV tables, joined on `customer_id`. The data is a scaled-down sample of a fictional bank.

| Table | Role | Rows | Columns | Primary key |
|---|---|---|---|---|
| `finance_transactions` | Fact table (changes constantly) | 50,000 after cleaning (50,069 raw) | 15 | `transaction_id` |
| `customers` | Dimension table (changes slowly) | 5,000 | 11 | `customer_id` |

**Relationship:** `customers[customer_id]` (one) → `finance_transactions[customer_id]` (many).
Transactions cover **1 Jan 2023 – 30 Apr 2026**. Transactions come from 3,983 of the 5,000 customers, and every transaction matches a customer record.

---

## 1. `finance_transactions`

| Column | Type | Description | Notes |
|---|---|---|---|
| `transaction_id` | Text | Unique ID of each transaction | Primary key. 69 duplicates were removed |
| `transaction_date` | Date (dd-mm-yyyy) | Day the transaction happened | Joins to the Calendar Table |
| `account_id` | Text | Customer's account identifier | About 7,990 distinct accounts |
| `customer_id` | Text | Customer who made the transaction | Foreign key to `customers` |
| `transaction_type` | Text | Purpose of the transaction | Bill Payment, Card Payment, Deposit, Fee Charge, Interest Credit, Investment, Loan EMI, Refund, Transfer, Withdrawal |
| `channel` | Text | How it was made | ATM, Auto Debit, Branch, Mobile App, Net Banking, POS, UPI |
| `merchant_category` | Text | What the money was spent on | Bank Charges, Education, Entertainment, Food Delivery, Fuel, Groceries, Healthcare, Insurance, Mutual Fund, Rent, Salary, Shopping, Travel, Utilities |
| `amount` | Decimal | Transaction amount in ₹ | Range ₹25 – ₹312,586 after cleaning |
| `fee_amount` | Decimal | Fee or gateway charge on the transaction | 24 nulls |
| `tax_amount` | Decimal | Tax charged on the transaction | No nulls |
| `currency` | Text | Currency | Always INR |
| `transaction_status` | Text | Outcome | Success, Failed, Pending |
| `is_fraud` | Text | Flagged as fraud | Yes / No (630 flagged "Yes") |
| `risk_score` | Whole number | Bank's risk score | 1 – 100 |
| `reference_no` | Text | Unique reference number | Alphanumeric, unique per row |

## 2. `customers`

| Column | Type | Description | Notes |
|---|---|---|---|
| `customer_id` | Text | Unique ID of each customer | Primary key |
| `fisrt_name` | Text | First name | Column name is misspelled in the source file |
| `second_name` | Text | Last name | |
| `gender` | Text | Gender | Female, Male |
| `date_of_birth` | Date (dd-mm-yyyy) | Date of birth | 1960 – 2004 |
| `city` | Text | City | 20 cities |
| `state` | Text | State | 13 states and union territories |
| `occupation` | Text | Occupation | Business Owner, Freelancer, Retired, Salaried, Self Employed, Student |
| `customer_segment` | Text | Customer group | Retail, Premium, SME, Corporate, Wealth |
| `annual_income` | Decimal | Yearly income in ₹ | ₹180,000 – ₹5,026,136 |
| `join_date` | Date (dd-mm-yyyy) | Date the customer joined the bank | Jan 2018 – Mar 2026 |

---

## 3. Data quality issues and how they were handled

| Table | Issue | Rows affected | Handling |
|---|---|---|---|
| `finance_transactions` | Duplicate `transaction_id` | 69 | Removed duplicates (first record kept) |
| `finance_transactions` | Negative `amount` | 9 | Absolute value |
| `finance_transactions` | Null `fee_amount` | 24 | Replaced with column average (₹14.52) |
| `finance_transactions` | Extra spaces in `channel` | 5 | Trim |
| `finance_transactions` | Mixed-case `currency` ("inr", "inR") | 605 | Upper case |
| `customers` | First and last name in two columns | All | Merged into `Customer Name` |
| `finance_transactions` | `channel` typo "M@bile App" | 765 | **Not fixed in the dashboard**. `channel` is not used in any visual, so results are unaffected. Fix with Replace Values: "M@bile App" → "Mobile App" |

## 4. Calculated table and columns (Power BI)

| Name | Where | Definition |
|---|---|---|
| `Calendar Table` | Calculated table | `CALENDAR(MIN(transaction_date), MAX(transaction_date))`, one row per day |
| `Year`, `Month`, `Month number` | Calendar Table columns | Year, 3-letter month name, month number (used to sort months) |
| `Customer Name` | `customers` column | First name + space + second name |

All DAX measures are in [`../measures.dax`](../measures.dax).
