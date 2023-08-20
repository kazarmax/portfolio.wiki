## KPI Dashboard

### Project goal
The dashboard aims to showcase essential business Key Performance Indicators (KPIs) and offer immediate insights into profit generation and areas of loss relative to sales performance.

Furthermore, it leverages the drill-down approach, enabling comprehensive analysis that seamlessly transitions from overarching business metrics to granular customer orders.

![Dashboard](https://github.com/kazarmax/portfolio/blob/main/Images/powerbi_dashboard_1.png)

### Data source and data model
Data for the dashboard were created in [this project](https://github.com/kazarmax/portfolio/wiki/SQL-Projects#data-modeling) and stored in PostgreSQL database.

The underlying data was organized into the dimensional model, where the _sales_ table plays the role of the _fact table_, and the remaining tables represent _dimension tables_.

![Data model](https://github.com/kazarmax/portfolio/blob/main/Images/data_model_powerbi.png)

### Dashboard structure
The following blocks are used in the dashboard:
+ Slice filters
  - Month
  - Year
+ KPI metrics, along with YoY comparison
  - Total sales
  - Total profit
  - Total customers
  - Sales per Customer
  - Total orders
  - Profit per Order
+ Charts
  - Sales and Profit by Region
  - Profit by State
  - Sales and Profit Dynamics (by year and month)
  - Sales and Profit by Product Category
  - Sales and Profit by Customer Segment

### Used DAX expressions

For `year_param` parameter:
```
year_param = CALCULATETABLE(
    VALUES('dw calendar'[year]),
    'dw calendar'[date_id] IN VALUES('dw sales'[order_date_id])
)
```

For `month_param` parameter:
```
month_param = CALCULATETABLE(
    VALUES('dw calendar'[month]),
    'dw calendar'[date_id] IN VALUES('dw sales'[order_date_id])
)
```

For `Customers CY` measure:
```
Customers CY = CALCULATE(
    DISTINCTCOUNT('dw sales'[customer_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Customers PY` measure:
```
Customers PY = CALCULATE(
    DISTINCTCOUNT('dw sales'[customer_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Customers YoY change` measure:
```
Customers YoY change = DIVIDE(([Customers CY] - [Customers PY]), [Customers PY], 0)
```

For `Orders CY` measure:
```
Orders CY = CALCULATE(
    DISTINCTCOUNT('dw sales'[order_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Orders PY` measure:
```
Orders PY = CALCULATE(
    DISTINCTCOUNT('dw sales'[order_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Orders YoY change` measure:
```
Orders YoY change = DIVIDE(([Orders CY] - [Orders PY]), [Orders PY], 0)
```

For `Profit CY` measure:
```
Profit CY = CALCULATE(
    SUM('dw sales'[profit]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Profit PY` measure:
```
Profit PY = CALCULATE(
    SUM('dw sales'[profit]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Profit YoY change` measure:
```
Profit YoY change = DIVIDE(([Profit CY] - [Profit PY]), [Profit PY], 0)
```

For `profit_per_order CY` measure:
```
profit_per_order CY = CALCULATE(
    SUM('dw sales'[profit])/DISTINCTCOUNT('dw sales'[order_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Profit per Order PY` measure:
```
Profit per Order PY = CALCULATE(
    SUM('dw sales'[profit])/DISTINCTCOUNT('dw sales'[order_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Profit per Order YoY change` measure:
```
Profit per Order YoY change = DIVIDE(([profit_per_order CY] - [Profit per Order PY]), [Profit per Order PY], 0)
```

For `Sales CY` measure:
```
Sales CY = CALCULATE(
    SUM('dw sales'[sales]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Sales PY` measure:
```
Sales PY = CALCULATE(
    SUM('dw sales'[sales]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Sales YoY change` measure:
```
Sales YoY change = DIVIDE('dw sales'[Sales CY] - 'dw sales'[Sales PY], 'dw sales'[Sales PY], 0)
```

For `sales_per_customer CY` measure:
```
sales_per_customer CY = CALCULATE(
    SUM('dw sales'[sales]) / DISTINCTCOUNT('dw sales'[customer_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]),
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `sales_per_customer PY` measure:
```
sales_per_customer PY = CALCULATE(
    SUM('dw sales'[sales]) / DISTINCTCOUNT('dw sales'[customer_id]),
    'dw calendar'[year] = SELECTEDVALUE(year_param[year]) - 1,
    'dw calendar'[month] = SELECTEDVALUE(month_param[month])
)
```

For `Sales per customer YoY change` measure:
```
Sales per customer YoY change = DIVIDE(('dw sales'[sales_per_customer CY] - 'dw sales'[sales_per_customer PY]), 'dw sales'[sales_per_customer PY], 0)
```
