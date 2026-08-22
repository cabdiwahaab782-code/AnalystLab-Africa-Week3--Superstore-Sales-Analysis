# Power BI DAX Measures

```DAX
Total Sales = SUM('Superstore'[Sales])

Total Profit = SUM('Superstore'[Profit])

Total Orders = DISTINCTCOUNT('Superstore'[Order ID])

Total Customers = DISTINCTCOUNT('Superstore'[Customer ID])

Profit Margin = DIVIDE([Total Profit], [Total Sales])

Average Sales per Order = DIVIDE([Total Sales], [Total Orders])

Average Profit per Order = DIVIDE([Total Profit], [Total Orders])

Average Discount = AVERAGE('Superstore'[Discount])

Sales LY =
CALCULATE(
    [Total Sales],
    DATEADD('Calendar'[Date], -1, YEAR)
)

Sales Growth =
DIVIDE(
    [Total Sales] - [Sales LY],
    [Sales LY]
)

Profit LY =
CALCULATE(
    [Total Profit],
    DATEADD('Calendar'[Date], -1, YEAR)
)

Profit Growth =
DIVIDE(
    [Total Profit] - [Profit LY],
    [Profit LY]
)
```

## Calendar table

```DAX
Calendar =
ADDCOLUMNS(
    CALENDAR(
        MIN('Superstore'[Order Date]),
        MAX('Superstore'[Order Date])
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Year-Month", FORMAT([Date], "YYYY-MM")
)
```

Then create a relationship:
`Calendar[Date]` → `Superstore[Order Date]`
