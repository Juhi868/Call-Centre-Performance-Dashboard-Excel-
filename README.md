<img width="1773" height="805" alt="image" src="https://github.com/user-attachments/assets/96a00fb3-fa4c-4d19-bc7c-faee59a07493" /># Call Centre Performance Dashboard

An interactive Excel dashboard that analyses 1,000 customer service calls handled by five representatives across three cities. I built it to turn a raw call log into a clear view of call volume, revenue, call handling and customer satisfaction, with the whole report filtering by representative through a single slicer.

[Dashboard preview](images/dashboard.png)
<img width="887" height="403" alt="Dashboard png" src="https://github.com/user-attachments/assets/c238b775-2658-4fdc-a96b-fcc70f2a9ff2" />

## Objective

A call centre manager needs quick answers to a few practical questions. I designed the dashboard around them:

- How many calls were handled, and how much purchase value did they generate?
- How does call volume change by month and by day of the week?
- How do the representatives compare on calls, revenue and customer ratings?
- How satisfied are customers, and how many give a top rating?
- How do callers break down by gender and city?
- Which customers contribute the most revenue in each city?

## Key Metrics

| Metric | All representatives |
|---|---|
| Total calls | 1,000 |
| Total purchase amount | 96,623 |
| Total call duration | 89,850 |
| Average satisfaction rating | 3.89 / 5 |
| 5-star calls | 307 |

## Dashboard Components

- KPI cards: call count, total amount, total duration, average rating and 5-star calls
- Call trend: monthly call volume
- Calls by day of week
- Calls and purchase amount by representative
- Caller gender by city: Cincinnati, Cleveland and Columbus
- Satisfaction rating distribution
- Customer-by-representative revenue matrix: grouped by city and formatted with conditional formatting
- Representative slicer that updates the KPIs and charts, with a photo card for the selected rep

## Workbook Structure

| Sheet | Contents |
|---|---|
| `customer center report` | The finished dashboard: KPI cards, charts, slicer and revenue matrix |
| `pivots` | Nine PivotTables and the helper ranges that feed the charts and KPIs |
| `Data` | Source data in two tables: `calls` (1,000 rows) and `customers` (15 rows) |
| `Assets` | Representative IDs and images used for the rep cards |

## Data

**`calls` table** (one row per call)

| Column | Description |
|---|---|
| Call number | Unique call identifier |
| Customer ID | Key linking to the `customers` table |
| Duration | Length of the call |
| Representative | R01 to R05 |
| Date of Call | Date the call took place (FY 2023) |
| Purchase Amount | Value of the purchase made on the call |
| Satisfaction Rating | Customer rating on a 1 to 5 scale |
| FY | Financial year, derived from the date |
| Day of week | Derived from the date |
| Duration Bucket | Call length grouped into categories |
| Rating rounded | Satisfaction rating rounded to a whole number |

**`customers` table** (one row per customer)

| Column | Description |
|---|---|
| Customer ID | Unique customer key |
| Gender | Male or Female |
| Age | Customer age |
| City | Cincinnati, Cleveland or Columbus |

The tables are related through Customer ID, which allows call data to be analysed by customer gender and city.

## Excel Techniques Used

- PivotTables to aggregate by month, weekday, representative, city, gender and rating
- Six charts built from the PivotTables and helper ranges
- Slicer on Representative to filter the full dashboard
- Excel Tables and a relationship between `calls` and `customers`
- Derived columns using formulas (day of week, financial year, duration bucket, rounded rating)
- Helper ranges that return `#N/A` for unselected reps so the chart highlights only the selected one
- Conditional formatting on the revenue matrix
- Dashboard layout, consistent colour palette and representative image cards

## Sample Findings

With representative R03 selected, the dashboard shows 207 calls worth 20,872 in purchases, an average rating of 3.86 and 60 five-star calls.

- R02 handled the most calls (218), but R03 generated the highest purchase value (20,872), so call volume and revenue do not move together.
- For R03, call volume peaks in October (30 calls) and March (28), and is lowest in December (9).
- Cleveland has the highest call volume (389 calls) and the largest purchase value (37,849), followed by Columbus (32,713) and Cincinnati (26,061).
- Cleveland callers are predominantly female (326 female, 63 male), while Columbus skews male (206 male, 129 female).

## How to Use

1. Download `07_sample-data-excel-portfolio-project.xlsx` from this repository.
2. Open it in desktop Microsoft Excel (2016 or later).
3. Go to the `customer center report` sheet.
4. Select a representative in the slicer to filter the KPIs and charts.
5. Open the `pivots` sheet to see how each visual is built, or `Data` to view the source tables.

Slicers, embedded images and the data model may not display correctly in Excel for the web or Google Sheets, so the desktop version is recommended.

## Repository Structure

```
.
├── 07_sample-data-excel-portfolio-project.xlsx
├── images/
│   └── dashboard.png
└── README.md
```

## Possible Improvements

- Add a date timeline slicer and city and gender slicers
- Include average handling time and calls per representative per day
- Add target versus actual comparisons for rating and revenue
- Rebuild the dashboard in Power BI or Tableau for comparison

