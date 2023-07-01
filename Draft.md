## Data Modeling

### Project goal
The project has the goal to transform and organize raw data from the Superstore dataset to conform to a dimensional data model using PostgreSQL.

_Data from the Superstore dataset were used in this project._

### About dimensional modeling
Dimensional modeling is a data structure technique developed by Ralph Kimball and is optimized for data storage in a data warehouse. The main goal of dimensional modeling is to provide a structure that facilitates faster retrieval and analysis of data.
In dimensional modeling, data is organized into two main types of tables: fact tables and dimension tables, as you mentioned.

### Project phases

The project comprises the following steps:
1. Create a staging area in the database and store the raw data in it as is. 
The staging area acts as a landing zone where all raw data is initially stored, then transformed, and validated before being integrated into the final storage or reporting structure.
2. Create Conceptual, Logical and Physical data model diagrams
3. Write SQL scripts to create and fill new tables based on the physical data model diagram.
4. Write SQL scripts to calculate business metrics using the newly created tables



## Calculating business metrics
The project aims to calculate KPIs and other business metrics that showcase how effectively the business is functioning and provide an understanding of where the business gets profit and where it loses using SQL.

_Data from the Superstore dataset were used in this project._

### 1. Creating tables and inserting data
The following are the SQL scripts used to create tables in PostgreSQL: orders, people, and returns.

In order to logically group these tables, I create a schema for them.

``` sql
CREATE SCHEMA datalearn;
```

#### 1.1 Creating the orders table

> File with full script [creating_orders_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_orders_table.sql)

``` sql
-- Creating table "orders"
DROP TABLE IF EXISTS datalearn.orders;
CREATE TABLE datalearn.orders(
   row_id        INTEGER  NOT NULL PRIMARY KEY 
  ,order_id      VARCHAR(14) NOT NULL
  ,order_date    DATE  NOT NULL
  ,ship_date     DATE  NOT NULL
  ,ship_mode     VARCHAR(14) NOT NULL
  ,customer_id   VARCHAR(8) NOT NULL
  ,customer_name VARCHAR(22) NOT NULL
  ,segment       VARCHAR(11) NOT NULL
  ,country       VARCHAR(13) NOT NULL
  ,city          VARCHAR(17) NOT NULL
  ,state         VARCHAR(20) NOT NULL
  ,postal_code   INTEGER 
  ,region        VARCHAR(7) NOT NULL
  ,product_id    VARCHAR(15) NOT NULL
  ,category      VARCHAR(15) NOT NULL
  ,subcategory   VARCHAR(11) NOT NULL
  ,product_name  VARCHAR(127) NOT NULL
  ,sales         NUMERIC(9,4) NOT NULL
  ,quantity      INTEGER  NOT NULL
  ,discount      NUMERIC(4,2) NOT NULL
  ,profit        NUMERIC(21,16) NOT NULL
);

--  Setting the ISO 8601 format to be used for date and time values
set datestyle to 'ISO, MDY';

-- Inserting data into the table
-- The whole script with all the rows is in the creating_orders_table.sql file
INSERT INTO datalearn.orders(row_id,order_id,order_date,ship_date,ship_mode,customer_id,customer_name,segment,country,city,state,postal_code,region,product_id,category,subcategory,product_name,sales,quantity,discount,profit) VALUES (1,'CA-2018-152156','11/08/2018','11/11/2018','Second Class','CG-12520','Claire Gute','Consumer','United States','Henderson','Kentucky',42420,'South','FUR-BO-10001798','Furniture','Bookcases','Bush Somerset Collection Bookcase',261.96,2,0,41.9136);

```

#### 1.2 Creating the people table

> File with script [creating_people_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_people_table.sql)

``` sql
-- Creating the "people" table
DROP TABLE IF EXISTS datalearn.people;
CREATE TABLE datalearn.people(
   person VARCHAR(17) NOT NULL PRIMARY KEY
  ,region VARCHAR(7) NOT NULL
);

-- Inserting data into the table
INSERT INTO datalearn.people(person,region) VALUES ('Anna Andreadi','West');
INSERT INTO datalearn.people(person,region) VALUES ('Chuck Magee','East');
INSERT INTO datalearn.people(person,region) VALUES ('Kelly Williams','Central');
INSERT INTO datalearn.people(person,region) VALUES ('Cassandra Brandow','South');
```

#### 1.3 Creating the returns table

> File with full script [creating_returns_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_returns_table.sql)

``` sql
-- Creating the "returns" table
DROP TABLE IF EXISTS datalearn.returns;
CREATE TABLE datalearn.returns(
   returned   Boolean NOT NULL
  ,order_id   VARCHAR(14) NOT NULL
);

-- Inserting data into the table 
-- The whole script with all the rows is in the creating_returns_table.sql file
INSERT INTO datalearn.returns(returned,order_id) VALUES (TRUE,'CA-2016-100762');
```

### 2. Calculating KPIs and business metrics
The following are the SQL scripts used to calculate KPIs and different business metrics based on the data in the created tables.

> File with script [calculating_metrics.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/calculating_metrics.sql)

#### 2.1 KPIs overview

Script:
``` SQL
SELECT 
	ROUND(SUM(sales)) AS total_sales,
	ROUND(SUM(profit)) AS total_profit,
	COUNT(DISTINCT customer_id) AS total_customers,
	ROUND(SUM(sales) / COUNT(DISTINCT customer_id)) AS sales_per_customer,
	COUNT(DISTINCT order_id) AS total_orders,
	ROUND(SUM(profit) / COUNT(DISTINCT order_id)) AS profit_per_order,
	ROUND(AVG(discount), 2) avg_discount,
	ROUND(SUM(profit) / SUM(sales), 2) AS profit_ratio
FROM 
	datalearn.orders
WHERE
	EXTRACT(YEAR FROM order_date) = 2019
	AND EXTRACT(MONTH FROM order_date) = 11;
```
Output:
```
total_sales|total_profit|total_customers|sales_per_customer|total_orders|profit_per_order|avg_discount|profit_ratio|
-----------+------------+---------------+------------------+------------+----------------+------------+------------+
     118448|        9690|            216|               548|         261|              37|        0.16|        0.08|
```

#### 2.2 KPIs overview with year-over-year change

Script:
``` SQL
-- KPIs overview with year-over-year change 
WITH metrics AS (
  SELECT 
    EXTRACT(YEAR FROM order_date) AS YEAR,
    EXTRACT(MONTH FROM order_date) AS MONTH,
    SUM(sales) AS total_sales,
    SUM(profit) AS total_profit,
    COUNT(DISTINCT customer_id) AS total_customers,
    SUM(sales) / COUNT(DISTINCT customer_id) AS sales_per_customer,
    COUNT(DISTINCT order_id) AS total_orders,
    SUM(profit) / COUNT(DISTINCT order_id) AS profit_per_order,
    AVG(discount) AS avg_discount,
    SUM(profit) / SUM(sales) AS profit_ratio
  FROM 
    datalearn.orders
  GROUP BY
    EXTRACT(YEAR FROM order_date),
    EXTRACT(MONTH FROM order_date)
)
SELECT
  cur.YEAR,
  cur.MONTH,
  ROUND(cur.total_sales) AS total_sales,
  ROUND((cur.total_sales - prev.total_sales) / prev.total_sales, 3) * 100 AS total_sales_yoy,
  ROUND(cur.total_profit) AS total_profit,
  ROUND((cur.total_profit - prev.total_profit) / prev.total_profit, 3) * 100 AS total_profit_yoy,
  cur.total_customers,
  ROUND(1.0 *(cur.total_customers - prev.total_customers) / prev.total_customers, 3) * 100 AS total_customers_yoy,
  ROUND(cur.sales_per_customer) AS sales_per_customer,
  ROUND((cur.sales_per_customer - prev.sales_per_customer) / prev.sales_per_customer, 3) * 100 AS sales_per_customer_yoy,
  cur.total_orders,
  ROUND(1.0 *(cur.total_orders - prev.total_orders) / prev.total_orders, 3) * 100 AS total_orders_yoy,
  ROUND(cur.profit_per_order) AS profit_per_order,
  ROUND((cur.profit_per_order - prev.profit_per_order) / prev.profit_per_order, 3) * 100 AS profit_per_order_yoy,
  ROUND(cur.avg_discount, 3) * 100 AS avg_discount,
  ROUND((cur.avg_discount - prev.avg_discount) / prev.avg_discount, 3) * 100 AS avg_discount_yoy,
  ROUND(cur.profit_ratio, 3) * 100 AS profit_ratio,
  ROUND((cur.profit_ratio - prev.profit_ratio) / prev.profit_ratio, 3) * 100 AS profit_ratio_yoy
FROM metrics AS cur
LEFT JOIN metrics AS prev
	ON cur.YEAR = prev.YEAR + 1 AND cur.MONTH = prev.MONTH
ORDER BY 
	cur.YEAR,
	cur.MONTH;
```

#### 2.3 Sales and profit dynamics by month

Script:
``` SQL
SELECT 
	EXTRACT(YEAR FROM order_date) AS YEAR,
	EXTRACT(MONTH FROM order_date) AS MONTH,
	ROUND(SUM(sales)) AS total_sales,
	ROUND(SUM(profit)) AS total_profit
FROM 
	datalearn.orders
GROUP BY
	EXTRACT(YEAR FROM order_date),
	EXTRACT(MONTH FROM order_date)
ORDER BY
	YEAR,
	MONTH;
```

Output:
```
year|month|total_sales|total_profit|
----+-----+-----------+------------+
2016|    1|      14237|        2450|
2016|    2|       4520|         862|
2016|    3|      55691|         499|
2016|    4|      28295|        3489|
2016|    5|      23648|        2739|
2016|    6|      34595|        4977|
2016|    7|      33946|        -841|
2016|    8|      27909|        5318|
2016|    9|      81777|        8328|
2016|   10|      31453|        3448|
2016|   11|      78629|        9292|
2016|   12|      69546|        8984|
2017|    1|      18174|       -3281|
2017|    2|      11951|        2814|
2017|    3|      38726|        9732|
2017|    4|      34195|        4187|
2017|    5|      30132|        4668|
2017|    6|      24797|        3336|
2017|    7|      28765|        3289|
2017|    8|      36898|        5356|
2017|    9|      64596|        8209|
2017|   10|      31405|        2817|
2017|   11|      75973|       12475|
2017|   12|      74920|        8017|
2018|    1|      18542|        2825|
2018|    2|      22979|        5005|
2018|    3|      51716|        3612|
2018|    4|      38750|        2978|
2018|    5|      56988|        8662|
2018|    6|      40345|        4750|
2018|    7|      39262|        4433|
2018|    8|      31115|        2062|
2018|    9|      73410|        9329|
2018|   10|      59688|       16243|
2018|   11|      79412|        4011|
2018|   12|      96999|       17885|
2019|    1|      43971|        7140|
2019|    2|      20301|        1614|
2019|    3|      58872|       14752|
2019|    4|      36522|         933|
2019|    5|      44261|        6343|
2019|    6|      52982|        8223|
2019|    7|      45264|        6953|
2019|    8|      63121|        9041|
2019|    9|      87867|       10992|
2019|   10|      77777|        9275|
2019|   11|     118448|        9690|
2019|   12|      83829|        8483|
```

#### 2.4 Profit by state

Script:
``` SQL
-- Profit by state for specified period
SELECT 
	state,
	ROUND(SUM(profit)) AS total_profit
FROM 
	datalearn.orders
WHERE 
	EXTRACT(YEAR FROM order_date) = 2017
	AND EXTRACT(MONTH FROM order_date) = 12
GROUP BY
	state
ORDER BY
	total_profit DESC
```

Output:
```
state         |total_profit|
--------------+------------+
Delaware      |        5119|
New York      |        4665|
California    |        1922|
Washington    |        1629|
Kentucky      |        1626|
Maryland      |        1449|
Indiana       |        1318|
Florida       |         578|
Michigan      |         209|
South Carolina|         197|
Wisconsin     |         126|
Massachusetts |         125|
Georgia       |         118|
Missouri      |          79|
New Mexico    |          72|
Minnesota     |          58|
Mississippi   |          43|
Virginia      |          33|
Colorado      |          31|
Kansas        |          26|
Alabama       |          24|
Iowa          |          22|
Oklahoma      |          19|
New Jersey    |          12|
Utah          |           9|
South Dakota  |           7|
Tennessee     |           2|
Arkansas      |           1|
Oregon        |          -1|
Illinois      |        -154|
Arizona       |        -219|
Pennsylvania  |        -954|
Ohio          |       -1026|
Texas         |       -3227|
North Carolina|       -4247|
```

#### 2.5 Top-5 profitable customers by segment

Script:
``` SQL
-- Top-5 profitable customers by segment for specified period
WITH profit_by_customer AS
	(SELECT 
		segment,
		customer_name,
		ROUND(SUM(profit)) AS total_profit,
		ROW_NUMBER() OVER(PARTITION BY segment ORDER BY SUM(profit) DESC) AS rating
	FROM
		datalearn.orders
	WHERE
		EXTRACT(YEAR FROM order_date) = 2019
		AND EXTRACT(MONTH FROM order_date) = 11
	GROUP BY
		segment,
		customer_name)
SELECT
	segment,
	customer_name,
	total_profit
FROM 
	profit_by_customer
WHERE
	rating <=5;
```

Output:
```
segment    |customer_name   |total_profit|
-----------+----------------+------------+
Consumer   |Hunter Lopez    |        5040|
Consumer   |Ted Trevino     |         423|
Consumer   |Dave Kipp       |         354|
Consumer   |Carlos Daly     |         344|
Consumer   |Sarah Foster    |         248|
Corporate  |Brian Moss      |        1065|
Corporate  |Thomas Boland   |         830|
Corporate  |Justin Deggeller|         635|
Corporate  |Deirdre Greer   |         531|
Corporate  |Frank Hawley    |         433|
Home Office|Tonja Turnell   |         906|
Home Office|Adam Bellavance |         442|
Home Office|Frank Merwin    |         426|
Home Office|Harold Pawlan   |         285|
Home Office|Nancy Lomonaco  |         282|
```

#### 2.6 Sales and profit by product category

Script:
``` SQL
-- Sales and profit by product category for specified period
SELECT 
	category,
	subcategory,
	ROUND(SUM(sales)) AS total_sales,
	ROUND(SUM(profit)) AS total_profit
FROM 
	datalearn.orders
WHERE 
	EXTRACT(YEAR FROM order_date) = 2019
	AND EXTRACT(MONTH FROM order_date) = 11
GROUP BY
	category,
	subcategory
ORDER BY
	category,
	total_sales DESC;
```

Output:
```
category       |subcategory|total_sales|total_profit|
---------------+-----------+-----------+------------+
Furniture      |Chairs     |      14561|         954|
Furniture      |Tables     |      13659|       -1176|
Furniture      |Furnishings|       6714|         823|
Furniture      |Bookcases  |       2123|        -194|
Office Supplies|Storage    |      11911|        1384|
Office Supplies|Appliances |       6746|        1021|
Office Supplies|Binders    |       6491|        -973|
Office Supplies|Paper      |       3621|        1547|
Office Supplies|Art        |       1387|         312|
Office Supplies|Envelopes  |        519|         232|
Office Supplies|Supplies   |        452|         -67|
Office Supplies|Labels     |        208|          92|
Office Supplies|Fasteners  |        138|          61|
Technology     |Phones     |      17407|        2563|
Technology     |Copiers    |      12360|        5427|
Technology     |Machines   |      11761|       -4496|
Technology     |Accessories|       8390|        2181|
```

#### 2.7 Total sum of returned orders vs total sales

Script:
``` SQL
-- Total sum of returned orders vs total sales
SELECT 
	ROUND(SUM(sales)) AS total_sales,
	ROUND(SUM(CASE WHEN r.returned IS NOT NULL THEN sales END)) AS returned_orders_sum,
	ROUND(SUM(CASE WHEN r.returned IS NOT NULL THEN sales END) / SUM(sales), 2) AS share_of_returned_sales
FROM 
	datalearn.orders o 
LEFT JOIN datalearn."returns" r USING(order_id)
```

Output:
```
total_sales|returned_orders_sum|share_of_returned_sales|
-----------+-------------------+-----------------------+
    2297201|             180504|                   0.08|
```




