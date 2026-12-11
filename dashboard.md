# Duka Electronics H1 2026: Live Sales Dashboard

**Public link (anyone with the link can view):**
https://lookerstudio.google.com/reporting/8158a508-1e21-4ecc-9d82-fe5a6cc265bf

The dashboard was built in Looker Studio, which Google now calls Data Studio. It uses the same Duka Electronics data as the board report.

## What it shows

| Area | Component | Detail |
|---|---|---|
| Top | Filter controls | A **date-range control** and a **channel drop-down** (In-store, Online, Phone order); every chart responds to both |
| Top | Three scorecards | **Total revenue** (SUM of revenue: KES 71,792,500), **Orders** (COUNT DISTINCT of order_id: 1,000) and **Average order value**, a calculated field `SUM(revenue) / COUNT_DISTINCT(order_id)` (KES 71,793) |
| Middle | Trend | Time series of revenue by `order_date` at **Month** granularity, titled "Monthly revenue peaked in April (KES 13.5M) and fell in May and June" |
| Bottom | Breakdowns | Sorted bar charts of revenue **by branch** ("Nairobi generates 36% of all revenue") and **by product** ("Laptops bring in 58% of revenue"), with data labels |
| Footer | Source box | Data source, period, units and refresh frequency |

PLP redberry (`#8E0000`) is used as the highlight colour, and every chart has an insight title. The totals match the pandas results in `board_report.ipynb` exactly.

## Screenshots

**Scorecards, filter controls and monthly trend**

![Dashboard overview: controls, scorecards and monthly trend](figures/dashboard_overview.jpg)

**Branch and product breakdowns with source line**

![Dashboard breakdowns: revenue by branch and by product](figures/dashboard_breakdowns.jpg)

## How it was built

1. `board_report.ipynb` exports `duka_dashboard_data.csv` with ISO dates (Section 4.17).
2. A Google Sheet, *Duka dashboard data (PLP Week 4)*, loads that CSV from this repository with `=IMPORTDATA("https://raw.githubusercontent.com/cikukabiru-bit/plp-da-a4-student-eda-and-board-report/main/duka_dashboard_data.csv")`, so the dashboard stays in step with the committed data. The `order_date` column is formatted as a date.
3. In Looker Studio: **Blank report → Google Sheets** data source, a calculated field for average order value, three scorecards, a monthly time series, two sorted bar charts, a date-range control and a channel drop-down, insight titles, PLP colours and a source text box.
4. **Share → Link settings → Unlisted (anyone with the link can view)**. This is acceptable because the data is synthetic course data; it would never be appropriate for real customer data.
