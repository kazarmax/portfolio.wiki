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

