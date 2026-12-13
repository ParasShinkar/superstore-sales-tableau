# Superstore Sales Analytics (Tableau)

Two Tableau workbooks built on the Superstore sales dataset: a chart-type practice workbook with 17 worksheets, and a dashboard workbook that combines four worksheets into one dashboard.

> **Course context:** <!-- Edit: say whether this was built following a course, and what you added yourself. -->

## Business question
Which regions, product categories and shipping modes generate sales, and where is profit being lost?

## Data (`data/sample_superstore_sales.xls`)
| Sheet | Rows | Contents |
|---|---|---|
| `Orders` | 8,399 | Order ID, order and ship dates, priority, quantity, sales, discount, ship mode, profit, unit price, shipping cost, customer, location, segment, product category / sub-category / name |
| `Returns` | 572 | Order ID and return status |
| `Users` | 8 | Regional manager by region |

- **Period:** 1 Jan 2009 to 30 Dec 2012, with 5,496 distinct orders.
- **Quality:** the only missing values are 63 in `Product Base Margin`. There are no duplicate row IDs.
- **Currency:** not stated in the file.
- **Source and licence:** this is a sample dataset commonly used for Tableau practice. <!-- Add the source link and check its terms before making the repo public. -->

## Workbooks
**`tableau/superstore_charts.twbx`: chart gallery (17 worksheets)**
Column, Stacked Column, Stacked Column 100%, Stacked Bar, Stacked Bar 100%, Area, Line, Scatter Plot, Pie, Tree Map, Donut, Lollipop, Funnel, Packed Bubble, Symbol Map, Filled Map, and a Filters worksheet. It has no dashboard and shows chart-building skills.

**`tableau/superstore_dashboard.twbx`: dashboard**
Four worksheets (Bar Chart, Line Chart, Pie Chart, Scatter Plot) combined in `Dashboard 1`. It includes a calculated field, `Grouping Based on Unit Price`: unit price up to 2,500 is group A, up to 5,000 is group B, and above that is group C.

Both packaged workbooks embed a data extract, so they open without the Excel file.

## Findings computed from the dataset
Calculated directly from the `Orders` sheet.

| Metric | Value |
|---|---|
| Total sales | 14,915,601 |
| Total profit | 1,521,768 |
| Profit margin | 10.2% |
| Units sold | 214,777 |
| Orders returned | 572 returns, 10.4% of distinct orders |

| Region | Sales | Profit | Margin |
|---|---|---|---|
| Central | 4,699,167 | 481,891 | 10.3% |
| West | 3,649,748 | 299,518 | 8.2% |
| East | 3,416,467 | 317,852 | 9.3% |
| South | 3,150,219 | 422,507 | 13.4% |

| Product category | Sales | Profit | Margin |
|---|---|---|---|
| Technology | 5,984,248 | 886,314 | 14.8% |
| Furniture | 5,178,591 | 117,433 | 2.3% |
| Office Supplies | 3,752,762 | 518,022 | 13.8% |

- Furniture has nearly as much sales as Technology but only a 2.3% margin. The Tables sub-category lost about 99,000 in total.
- Delivery Truck shipping earns a 4.3% margin, compared with 14.7% for Regular Air.
- About half of order lines (50.8%) are loss-making, with combined losses of about 1.10 million.
- West has the lowest margin (8.2%) and South the highest (13.4%).

## Limitations
- Sample dataset: findings show how to analyse the data, not real-business conclusions.
- Differences between groups are associations and do not show cause. Margin gaps could come from product mix, discounts or shipping costs.
- The Returns sheet lists returned orders only, so it can't give a return rate by product without more data.

## Repository structure
```
data/      sample_superstore_sales.xls
tableau/   superstore_charts.twbx, superstore_dashboard.twbx
```

## Author
Paras Shinkar
