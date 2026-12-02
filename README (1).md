# SkillCraft Technology – Task 01: Excel Sales Dashboard

## Project overview
An Excel-based analysis of the Sample Superstore dataset, focused on sales and profitability across categories, regions, months, sub-categories, and customer segments.

## Dataset
- Source file: `Sample_-_Superstore[2].csv` (provided by the user)
- Rows: 9,994
- Columns: 21
- Exact duplicate rows found: 0
- Missing values: 0

## Tools
- Microsoft Excel / Excel Online
- Python (used to prepare and validate the workbook and dashboard visuals)

## Data preparation
- Trimmed surrounding whitespace in text fields.
- Converted Order Date and Ship Date to date values.
- Converted numeric measures to numeric data types.
- Checked for missing values and exact duplicate rows.
- Preserved all non-duplicate source records.

## Dashboard metrics
- Total Sales: $2,297,200.86
- Total Profit: $286,397.02
- Unique Orders: 5,009
- Profit Margin: 12.47%

## Workbook contents
- `Dashboard`: KPI cards and charts.
- `Cleaned Data`: cleaned dataset formatted as an Excel Table.
- `Analysis`: category, region, sub-category, monthly, and segment summaries.
- `Read Me`: project notes and usage guidance.

## Interactivity note
The workbook contains charts and analysis summaries. Native Excel PivotTable slicers are not embedded in this generated workbook. If slicers are explicitly required, create PivotTables from the `SalesData` table in Excel and add slicers for Category, Region, or Segment (feature availability varies by Excel version).

## Files
- `Excel_Sales_Dashboard.xlsx`
- `Dashboard_Preview.png`
