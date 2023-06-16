## Excel projects
### Superstore Analytical Dashboard
The dashboard aims to provide quick insights and show where a business gets profit and where it loses.

#### Source file
[Link to the source Excel file with Dashboard](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Superstore_dashboard.xlsx)

#### Dashboard structure
The following blocks are used in the dashboard:
+ Slice filters
  - Month
  - Region
  - Customer segment
  - Product category
+ KPI metrics, along with YoY comparison
  - Total sales
  - Total profit
  - Total customers
  - Sales per Customer
  - Total orders
  - Profit per Order
+ Charts
  - Sales and Profit Dynamics
  - Profit by States
  - Sales and Profit by Product Category
  - Top 5 Profitable Customers by Segment

#### Dashboard appearance
![Analytical dashboard](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Images/Superstore_dashboard_Excel.jpg)

#### Excel features used

A *.csv* file with Superstore raw data was used as a source for creating the dashboard.

The following Excel features were used to prepare the data for analysis.

##### XLOOKUP()
Used to pull data about regional managers from a different sheet:

    =XLOOKUP([@Region],People!B:B,People!A:A,"")

Used to pull data about returned orders from a different sheet:

    =XLOOKUP([@[Order ID]],Returns!B:B,Returns!A:A,"No")

##### TEXT()
Used to modify the date field format

    =TEXT([@[Order Date]],"yyyy-mm (mmm yyyy)")

##### COUNTIF()
Used to create a new field for calculating the unique number of orders in the dataset because Excel does not support this feature.

    =1/COUNTIF([Order ID],[@[Order ID]])

##### Pivot tables
Used to calculate various metrics for KPIs and how they change year to year

![Pivot tables](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Images/pivot_tables.png)

##### Calculated fields in Pivot tables
Used to create new metrics such as *Sales per Customer* and *Profit per Order* based on existing data.

![Calculated field](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Images/calculated_field.png)

##### Conditional formatting
Used to color KPI metrics based on their trend, green for growing, and red for dropping.

![Conditional formatting](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Images/conditional_formatting.png)

##### PivotTable options
Unchecked the *Autofit column widths on update* option to optimize the performance of pivot tables used

![Performance optimization](https://github.com/kazarmax/DataLearnHW/blob/main/Module_1/Images/performance_optimization.png)


## Tableau projects

## PowerBI projects
