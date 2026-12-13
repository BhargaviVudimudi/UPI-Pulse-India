# Data Dictionary

## `data/raw/upi.csv`

The raw monthly extract, 125 rows. Five columns as received.

| Column | Type | Description |
|---|---|---|
| `month` | string | Reporting month as `YYYY-MM` |
| `transactions` | integer | Total UPI transactions in the month |
| `value_inr_crore` | float | Total transaction value in ₹ crore |
| `source` | string | Publisher of the figures (NPCI) |
| `flag` | empty | Entirely empty; dropped during cleaning |

## `data/processed/upi_cleaned.csv`

125 rows, 5 columns. The raw file with the empty column dropped, columns renamed for
readability, and a real date added.

| Column | Type | Description |
|---|---|---|
| `month` | string | Reporting month as `YYYY-MM` |
| `transaction_count` | integer | Total UPI transactions in the month |
| `transaction_value_crore` | float | Total transaction value in ₹ crore |
| `data_source` | string | Publisher of the figures (NPCI) |
| `month_date` | date | First day of the reporting month |

## `data/processed/upi_analysis_ready.csv`

125 rows, 12 columns. The Power BI input.

| Column | Type | Origin | Description |
|---|---|---|---|
| `month` | string | Raw | Reporting month as `YYYY-MM` |
| `transaction_count` | integer | Raw | Total UPI transactions in the month |
| `transaction_value_crore` | float | Raw | Total transaction value in ₹ crore |
| `data_source` | string | Raw | Publisher of the figures (NPCI) |
| `month_date` | date | Engineered | First day of the month; join key to `Dim Date` |
| `year` | integer | Engineered | Calendar year |
| `transactions_billions` | float | Engineered | Volume in billions, readable on a chart axis |
| `mom_growth_pct` | float | Engineered | Month-over-month volume growth, as a percentage |
| `avg_transaction_value` | float | Engineered | Average ticket size in rupees for that month |
| `value_mom_growth_pct` | float | Engineered | Month-over-month value growth, as a percentage |
| `volume_growth_3m` | float | Engineered | Three-month rolling average of volume growth |
| `value_growth_3m` | float | Engineered | Three-month rolling average of value growth |

### Notes on the growth columns

They are stored as whole-number percentages, not decimals. A value of `12.5` means
12.5 per cent. The DAX measures divide by 100 before applying a percentage format.

Nulls at the top of the file are expected and correct. A month-over-month figure needs a
previous month, so row 1 is null for `mom_growth_pct` and `value_mom_growth_pct`. A
three-month rolling average needs three months, so rows 1 to 3 are null for
`volume_growth_3m` and `value_growth_3m`.

In the Power BI model all four growth columns are **hidden** and set to **average**
rather than sum, so nobody can drag a raw percentage column into a visual and silently
add percentages together.

### Derivations

```python
year                  = month_date.dt.year
transactions_billions = transaction_count / 1e9
mom_growth_pct        = transaction_count.pct_change() * 100
avg_transaction_value = transaction_value_crore * 1e7 / transaction_count
value_mom_growth_pct  = transaction_value_crore.pct_change() * 100
volume_growth_3m      = mom_growth_pct.rolling(3).mean()
value_growth_3m       = value_mom_growth_pct.rolling(3).mean()
```

One crore is 10,000,000 rupees, which is where the `1e7` in the average ticket size
comes from.

## `Dim Date` (Power BI calculated table)

4,018 rows, 01 Jan 2016 to 31 Dec 2026. Marked as the model's date table.

| Column | Type | Description |
|---|---|---|
| `Date` | date | Day grain primary key |
| `Year` | integer | Calendar year |
| `Month Number` | integer | 1 to 12. Hidden; sort column for `Month Name` |
| `Month Name` | string | Short month name, sorted by `Month Number` |
| `Month Year` | string | `MMM yyyy`, sorted by `Month Year Sort` |
| `Month Year Sort` | integer | `YYYYMM`. Hidden sort helper |
| `Quarter` | string | Q1 to Q4 |
| `Fiscal Year` | string | Indian fiscal year, April to March, e.g. `2026-27` |

The date table spans whole calendar years rather than stopping at the last month of data,
which is what time intelligence functions expect.

## Measures

| Measure | Folder | Format | Description |
|---|---|---|---|
| `Total Transactions` | KPI Measures | `#,0` | Sum of transaction count |
| `Total Transaction Value (Cr)` | KPI Measures | `#,0` | Sum of value in crore |
| `Average Transaction Value` | KPI Measures | `₹#,0.00` | Total value in rupees divided by total count |
| `Latest Month` | KPI Measures | text | Latest month in the selection, as `MMM yyyy` |
| `Latest Month Transactions` | KPI Measures | `#,0` | Transaction count for the latest month in the selection |
| `Latest Month Transaction Value (Cr)` | KPI Measures | `#,0.00` | Value in crore for the latest month in the selection |
| `Volume Growth %` | Growth Measures | `0.00%` | Average month-over-month volume growth |
| `Value Growth %` | Growth Measures | `0.00%` | Average month-over-month value growth |

The three `Latest Month` measures use `ALLSELECTED()` so they stay pinned to the latest
month inside a visual that is broken down by month, while still responding to slicers.
