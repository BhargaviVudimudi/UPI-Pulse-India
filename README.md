# UPI Pulse India

End-to-end data analytics on India's Unified Payments Interface, from raw NPCI monthly
data to an interactive Power BI dashboard.

**Python · Pandas · Matplotlib · Power BI · DAX**

![UPI Pulse India dashboard](images/01-dashboard.png)

---

## Overview

UPI Pulse India analyses monthly UPI transaction data from **July 2016 to November 2026**
to answer a simple question: how did UPI actually grow, and what does that growth look
like once you separate volume from value?

The project runs the full analytics path. Python and Pandas handle collection, validation
and feature engineering. The cleaned dataset is exported as an analysis-ready CSV. Power BI
then models it and presents the findings as a dashboard built for quick reading, with
slicers for anyone who wants to dig in.

## Key findings

| Metric | Result |
|---|---|
| Reporting period | Jul 2016 to Nov 2026 |
| Monthly records | 125 |
| Total transactions | 920.19 billion |
| Total transaction value | ₹1,310 lakh crore (₹131,001,707 crore) |
| Overall average transaction value | ₹1,423.64 |
| Latest reporting month | November 2026 |
| November 2026 transactions | 24.72 billion |

## Insights

### 1. Growth has decayed in a textbook curve, and the decay is remarkably smooth

Average month-over-month volume growth by year:

| Year | 2017 | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|---|---|---|---|---|
| Avg MoM growth | 48.9% | 13.2% | 6.7% | 5.1% | 6.4% | 4.7% | 3.8% | 2.9% | 2.3% | 1.3% |

Every year except 2021 is lower than the one before it. That is not a slowdown in
adoption, it is arithmetic: 1.3 per cent of 24 billion is 312 million extra transactions
in a single month, around three quarters of everything UPI processed in the whole of
2017 (429 million). Percentage growth is the wrong lens once the base is this large.

### 2. Value now grows slower than volume, and that single crossover is the whole story

Year-on-year growth, complete years only:

| Year | Volume growth | Value growth | Gap |
|---|---|---|---|
| 2018 | 773.0% | 927.2% | value ahead |
| 2019 | 188.0% | 213.6% | value ahead |
| 2020 | 75.0% | 84.5% | value ahead |
| 2021 | 105.2% | 111.3% | value ahead |
| 2022 | 91.1% | 75.9% | **volume ahead** |
| 2023 | 58.9% | 45.2% | volume ahead |
| 2024 | 46.4% | 34.9% | volume ahead |
| 2025 | 32.6% | 21.4% | volume ahead |

2022 is the inflection point. Before it, each new year brought bigger payments as well as
more of them. After it, transaction count pulls ahead of value every single year and the
gap widens. People are not sending more money through UPI, they are sending it in more,
smaller pieces. The 2026 year-to-date figures hold the pattern: volume up 23.6 per cent
against the same eleven months of 2025, value up only 19.3 per cent.

### 3. Average ticket size has fallen by a third since 2021

| Year | 2018 | 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | Nov 2026 |
|---|---|---|---|---|---|---|---|---|---|
| Average transaction | ₹1,563 | ₹1,703 | ₹1,794 | ₹1,848 | ₹1,701 | ₹1,555 | ₹1,433 | ₹1,313 | ₹1,260 |

The peak was 2021 at ₹1,848. It has fallen every year since, down 29 per cent in four
years. The early history is even more extreme: October 2016 averaged ₹4,857 a
transaction, because at that point UPI was a handful of people moving real sums.

A falling average here is a success signal, not a weakness. It is what happens when a
rail moves from occasional transfers to buying tea. The number to watch is whether it
stabilises around ₹1,200 or keeps sliding, because the second case changes the economics
for everyone processing these payments.

### 4. COVID cost two months, not a year

| Month | Volume | MoM |
|---|---|---|
| Feb 2020 | 1.33 bn | +1.6% |
| Mar 2020 | 1.25 bn | -6.0% |
| Apr 2020 | 1.00 bn | **-19.8%** |
| May 2020 | 1.23 bn | +23.5% |
| Jun 2020 | 1.34 bn | +8.3% |

April 2020 is the single worst month in the whole series. Volume was back above its
pre-lockdown level within two months, and 2020 still closed 75 per cent up on 2019 at
2.23 billion transactions in December. The shock is sharp and completely reversed, which
tells you the drop was suppressed activity rather than lost users.

### 5. The calendar matters more than anyone expects

Average month-over-month volume growth by calendar month, 2021 onwards:

| | Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Avg MoM | +1.7% | **-3.5%** | **+14.9%** | -0.4% | +3.8% | +0.6% | +7.3% | +5.1% | +0.4% | **+8.8%** | -2.2% | +7.4% |

Three patterns, consistent across six years:

- **March is the biggest month, every year, by a wide margin.** That is the Indian
  financial year end, when tax payments, settlements and business transfers land.
- **October spikes, November falls back.** Festive season spending, then the hangover.
- **February always drops.** It has 28 days. Any month-over-month comparison that ignores
  day count will read February as a decline when daily activity may have risen.

This is why a month-over-month number on its own is close to meaningless for UPI, and why
the three-month rolling average in this project exists.

### 6. Where it actually stands

| Milestone | Reached |
|---|---|
| First 1 billion month | Oct 2019 |
| First 5 billion month | Mar 2022 |
| First 10 billion month | Aug 2023 |
| First 20 billion month | Aug 2025 |

1 to 5 billion took 29 months. 5 to 10 took 17. 10 to 20 took 24. The doubling time
stopped shrinking around 2023.

Through 2026 monthly volume has oscillated between 20.4 and 25.5 billion with an average
month-over-month change of 1.3 per cent. The peak month is October 2026 at 25.47 billion,
and November fell back 2.95 per cent to 24.72 billion. At this point the month-to-month
movement is mostly calendar effects around a slow upward drift, which is what a mature
rail looks like.

## Tech stack

| Tool | Purpose |
|---|---|
| Python 3.12 | Data processing and analysis |
| Pandas | Cleaning, transformation, feature engineering |
| Matplotlib | Exploratory visualisation |
| Jupyter Notebook | Analysis environment |
| Visual Studio Code | Development environment |
| Power Query | Data preparation inside Power BI |
| Power BI Desktop | Data modelling and dashboard |
| DAX | Measures and KPI logic |

## Architecture

![Tech stack and end-to-end project flow](documentation/project-architecture.png)

Six stages: NPCI monthly data, development in Python and Jupyter, cleaning and
validation with Pandas, feature engineering and exploratory analysis, handoff to Power BI
through an analysis-ready CSV, and the dashboard itself.

## Data quality checks

Every check below runs in the notebook and is asserted before the data reaches Power BI:

- 125 monthly records, 125 unique months
- No missing months in the sequence
- No duplicate months
- No missing values in the cleaned dataset
- No negative transaction counts or values
- No zero transaction counts or values
- Chronological ordering verified

The notebook fails loudly rather than quietly producing a wrong chart.

## Data model

![Data model](images/02-data-model.png)

A small star schema:

- **`upi_analysis_ready`** is the fact table, one row per month.
- **`Dim Date`** is a DAX calculated date dimension covering 01 Jan 2016 to 31 Dec 2026,
  marked as the model's official date table. It carries Year, Month Name, Month Year,
  Quarter and an Indian fiscal year column (April to March), with sort-by columns so
  months order correctly rather than alphabetically.
- **`measure`** is a dedicated measure table holding no data, organised into two display
  folders: KPI Measures and Growth Measures.

The pre-computed growth columns from the Python stage are hidden from the field list and
set to average rather than sum, so percentages can never be accidentally added together
in a visual.

## DAX measures

**Totals**

```dax
Total Transactions = SUM( upi_analysis_ready[transaction_count] )

Total Transaction Value (Cr) = SUM( upi_analysis_ready[transaction_value_crore] )

Average Transaction Value =
DIVIDE(
    [Total Transaction Value (Cr)] * 10000000,
    [Total Transactions]
)
```

**Latest reporting month**

The naive version of this measure, `MAX(month_date)` evaluated directly, returns each
row's own month inside a visual that breaks the data down by month, so every row shows
its own count instead of the latest one. `ALLSELECTED` removes the row-level filter while
keeping the slicer selection, which is what a KPI card actually needs.

```dax
Latest Month Transactions =
VAR LatestMonth =
    CALCULATE(
        MAX( upi_analysis_ready[month_date] ),
        ALLSELECTED()
    )
RETURN
    CALCULATE(
        SUM( upi_analysis_ready[transaction_count] ),
        ALLSELECTED(),
        upi_analysis_ready[month_date] = LatestMonth
    )
```

`Latest Month Transaction Value (Cr)` follows the same pattern against
`transaction_value_crore`, and `Latest Month` returns the same date formatted as
`MMM yyyy` for the card title, so the number and its label can never disagree.

**Growth**

```dax
Volume Growth % = DIVIDE( AVERAGE( upi_analysis_ready[mom_growth_pct] ), 100 )

Value Growth %  = DIVIDE( AVERAGE( upi_analysis_ready[value_mom_growth_pct] ), 100 )
```

## Dashboard

**KPI cards** — Total UPI Transactions, Total Transaction Value, Average Transaction
Value, Latest Reporting Month.

**Visuals** — UPI Transaction Volume Trend (line), UPI Transaction Value Trend (line),
Top 10 Months by Transaction Value (horizontal bar), UPI Volume vs Value Growth
(clustered column, filtered to 2018 onwards because the 2016 and 2017 percentages run
into the hundreds and flatten everything else).

**Slicers** — Date range, Year.

**Palette**

| Role | Hex |
|---|---|
| Dark teal | `#174B48` |
| Teal | `#087F78` |
| Orange | `#F28C28` |
| Background | `#F4F7F6` |
| White | `#FFFFFF` |
| Secondary text | `#687B7A` |

## Validation

![Data validation page](images/03-data-validation.png)

The report carries a second page that puts each DAX measure next to the raw column it is
derived from, month by month, so the model can be checked against the Python output
without leaving Power BI. Every headline figure ties out exactly:

| Check | Power BI | Python |
|---|---|---|
| Total transactions | 920,187,450,000 | 920,187,450,000 |
| Total value (crore) | 131,001,707.14 | 131,001,707.14 |
| Average transaction value | ₹1,423.64 | ₹1,423.64 |
| Nov 2026 transactions | 24,715,000,000 | 24,715,000,000 |

## Exploratory charts

The notebook produces eight charts, saved to [`visuals/`](visuals/):

| File | Chart |
|---|---|
| `01_monthly_volume_trend.png` | Monthly transaction volume |
| `02_monthly_value_trend.png` | Monthly transaction value |
| `03_top10_growth_months.png` | Top 10 months by volume growth |
| `04_avg_transaction_value.png` | Average transaction value over time |
| `05_volume_vs_value_growth_full.png` | Volume vs value growth, full period |
| `06_volume_vs_value_growth_2018.png` | Volume vs value growth, 2018 onwards |
| `07_rolling_3m_growth.png` | Three-month rolling growth |
| `08_annual_growth.png` | Annual growth |

## The analysis as it was built

The exports above are the clean versions. Below are the original captures taken while the
analysis was being written in VS Code, with the Pandas and Matplotlib code sitting right
above each output.

**Monthly transaction volume**

![Monthly UPI transaction growth in VS Code](visuals/original-screenshots/01-monthly-volume-growth.png)

**Top 10 months by growth**

![Top 10 months with highest UPI growth in VS Code](visuals/original-screenshots/02-top10-growth-months.png)

**Average transaction value**

![Monthly average UPI transaction value in VS Code](visuals/original-screenshots/03-avg-transaction-value.png)

**Volume against value growth, full period**

![UPI transaction volume vs value growth in VS Code](visuals/original-screenshots/04-volume-vs-value-growth-full.png)

**Volume against value growth, 2018 onwards**

![UPI volume vs value growth 2018 onwards in VS Code](visuals/original-screenshots/05-volume-vs-value-growth-2018.png)

**Three-month rolling growth**

![UPI three-month average growth trends in VS Code](visuals/original-screenshots/08-rolling-3m-growth-full.png)

**Annual growth**

![Annual UPI transaction growth in VS Code](visuals/original-screenshots/07-annual-growth.png)

## Repository structure

```
UPI-Pulse-India/
├── data/
│   ├── raw/
│   │   └── upi.csv                       raw NPCI monthly extract
│   └── processed/
│       ├── upi_cleaned.csv               cleaned, renamed, typed
│       └── upi_analysis_ready.csv        125 rows, 12 columns
├── notebooks/
│   └── 01_UPI_Data_Collection.ipynb      full pipeline, outputs included
├── powerbi/
│   └── UPI Analysis.pbix
├── visuals/                              Matplotlib chart exports
│   └── original-screenshots/             live VS Code captures from the analysis
├── images/                               Power BI screenshots
├── documentation/
│   ├── data_dictionary.md
│   └── project-architecture.png
├── README.md
├── requirements.txt
└── .gitignore
```

## Reproducing this

```bash
git clone https://github.com/BhargaviVudimudi/UPI-Pulse-India.git
cd UPI-Pulse-India
pip install -r requirements.txt
jupyter notebook notebooks/01_UPI_Data_Collection.ipynb
```

Run all cells. The notebook reads `data/raw/upi.csv`, rewrites both processed CSVs and
regenerates every chart in `visuals/`.

Then open `powerbi/UPI Analysis.pbix` in Power BI Desktop. If it prompts for the source,
go to Home, Transform data, Data source settings and repoint the query at your local
`data/processed/upi_analysis_ready.csv`.

## Data source

Monthly UPI transaction statistics published by the National Payments Corporation of
India (NPCI). Check NPCI's terms before redistributing the raw data, and keep anything
you are not permitted to republish out of the repo.

## About

Built by **Bhargavi Vudimudi**. Feedback and issues are welcome.
