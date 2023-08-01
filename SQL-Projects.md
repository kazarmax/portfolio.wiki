## Dimensional Data Modeling (Data Warehousing)

### Project goal
The project has the goal to transform and organize raw data from the Superstore dataset to build a data warehouse based on PostgreSQL database that follows dimensional data model.

**Analytical solution architecture**

The data warehouse based on Amazon Redshift will be a part of the following analytical solution.

<img width="570" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/d8b3e09a-2d32-4940-b429-7a80245d3689">

_All SQL scripts used in this project are stored [here](https://github.com/kazarmax/portfolio/tree/main/SQL)._

_Data from the Superstore dataset were used in this project._

### About dimensional modeling
Dimensional modeling is a data structure technique developed by Ralph Kimball. It is optimized for data storage in a data warehouse. The main goal of dimensional modeling is to provide a structure that facilitates faster retrieval and analysis of data in business intelligence and reporting systems.
In dimensional modeling, data is organized into two main types of tables: fact tables and dimension tables. 

### Project phases

The project comprises the following phases:
1. Create a staging area in the database and store the raw data in it as is. 
2. Create Conceptual, Logical and Physical data model diagrams.
3. Write SQL scripts to create and fill new tables based on the physical data model diagram.
4. Write SQL scripts to calculate business metrics using the newly created tables.

#### Creating staging area
The staging area acts as a landing zone where all raw data is initially stored, then transformed, and validated before being integrated into the final storage or reporting structure.

In order to logically group tables in the staging area, I create a schema for them.

##### Creating schema
``` sql
CREATE SCHEMA stg;
```

##### Creating and filling 'orders' table
> File with full script [creating_orders_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_orders_table.sql)

``` sql
-- Creating table "orders"
DROP TABLE IF EXISTS stg.orders;
CREATE TABLE stg.orders(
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
  ,postal_code   VARCHAR(50) -- make it varchar, not integer, as some start with zero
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

-- Inserting data into the table
-- The whole script with all the rows is in the creating_orders_table.sql file
INSERT INTO stg.orders(row_id,order_id,order_date,ship_date,ship_mode,customer_id,customer_name,segment,country,city,state,postal_code,region,product_id,category,subcategory,product_name,sales,quantity,discount,profit) VALUES (1,'CA-2018-152156','11/08/2018','11/11/2018','Second Class','CG-12520','Claire Gute','Consumer','United States','Henderson','Kentucky',42420,'South','FUR-BO-10001798','Furniture','Bookcases','Bush Somerset Collection Bookcase',261.96,2,0,41.9136);
```

##### Creating and filling 'people' table

> File with script [creating_people_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_people_table.sql)

``` sql
-- Creating the "people" table
DROP TABLE IF EXISTS stg.people;
CREATE TABLE stg.people(
   person VARCHAR(17) NOT NULL PRIMARY KEY
  ,region VARCHAR(7) NOT NULL
);

-- Inserting data into the table
INSERT INTO stg.people(person,region) VALUES ('Anna Andreadi','West');
INSERT INTO stg.people(person,region) VALUES ('Chuck Magee','East');
INSERT INTO stg.people(person,region) VALUES ('Kelly Williams','Central');
INSERT INTO stg.people(person,region) VALUES ('Cassandra Brandow','South');
```

##### Creating and filling 'returns' table

> File with full script [creating_returns_table.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/creating_returns_table.sql)

``` sql
-- Creating the "returns" table
DROP TABLE IF EXISTS stg.returns;
CREATE TABLE stg.returns(
   returned   Boolean NOT NULL
  ,order_id   VARCHAR(14) NOT NULL
);

-- Inserting data into the table 
-- The whole script with all the rows is in the creating_returns_table.sql file
INSERT INTO stg.returns(returned,order_id) VALUES (TRUE,'CA-2016-100762');
INSERT INTO stg.returns(returned,order_id) VALUES (TRUE,'CA-2016-100867');
INSERT INTO stg.returns(returned,order_id) VALUES (TRUE,'CA-2016-102652');
```

#### Creating data model diagrams

The process of data modeling involves the systematic design and creation of a conceptual, logical, and physical representation of data structures, relationships, and rules within a given domain. It serves as a blueprint for organizing and structuring data in a way that supports efficient data management, analysis, and retrieval.

Below I created conceptual, logical and physical models using [SqlDBM](https://sqldbm.com/)

According to the description of dimensional modeling [above](https://github.com/kazarmax/portfolio/wiki/SQL-Projects#about-dimensional-modeling), 
in this project:
* the fact table will be the 'sales' table 
* the dimension tables will be:
  * products 
  * customers
  * shipping
  * returns
  * calendar
  * geo
  * regions
  * region_managers

##### Conceptual data model
![Conceptual_data_model](https://github.com/kazarmax/portfolio/blob/main/Images/conceptual_data_model.png "Conceptual data model")

##### Logical data model
![Logical_data_model](https://github.com/kazarmax/portfolio/blob/main/Images/logical_data_model.png "Logical data model")

##### Physical data model
![Physical_data_model](https://github.com/kazarmax/portfolio/blob/main/Images/physical_data_model.png "Physical data model")

#### Reorganizing data to conform data model
I wrote SQL scripts to create and fill new tables based on the physical data model diagram.

> File with script [from_stg_to_dw.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/from_stg_to_dw.sql)

In order to logically group new tables, I create a schema for them.

``` sql
CREATE SCHEMA dw;
```

Creating and filling new tables
``` sql
-- 1 Creating table dw.customers
DROP TABLE IF EXISTS dw.customers CASCADE;
CREATE TABLE dw.customers
(
 id   		 INTEGER PRIMARY KEY,
 customer_id VARCHAR(8) NOT NULL,
 name 		 VARCHAR(22) NOT NULL
);

-- Deleting rows
TRUNCATE TABLE dw.customers;

-- 1 Generating id for customers and inserting rows from orders
INSERT INTO dw.customers 
SELECT
	100 + ROW_NUMBER() OVER(),
	customer_id,
	customer_name 
FROM 
	(SELECT DISTINCT customer_id, customer_name FROM stg.orders) sub;

-- Checking
SELECT * FROM dw.customers;


-- 2 Creating table dw.regions
DROP TABLE IF EXISTS dw.regions CASCADE;
CREATE TABLE dw.regions
(
 id  INTEGER PRIMARY KEY,
 name VARCHAR(7) NOT NULL
);

-- Deleting rows
TRUNCATE TABLE dw.regions;

-- 2 Filling table dw.regions
INSERT INTO dw.regions
SELECT
	110 + ROW_NUMBER() OVER(),
	region
FROM
	(SELECT DISTINCT region FROM stg.orders) sub;

-- Checking
SELECT * FROM dw.regions;


-- 3 Creating table dw.region_managers
DROP TABLE IF EXISTS dw.region_managers CASCADE;
CREATE TABLE dw.region_managers
(
 id        INTEGER PRIMARY KEY,
 name      VARCHAR(17) NOT NULL,
 region_id INTEGER NOT NULL,
 CONSTRAINT fk_region FOREIGN KEY (region_id) REFERENCES dw.regions (id)
);

-- Deleting rows
TRUNCATE TABLE dw.region_managers;

-- 3 Filling table dw.region_managers
INSERT INTO dw.region_managers
SELECT 
	1000 + ROW_NUMBER() over(),
	p.person,
	r.id
FROM stg.people p
JOIN dw.regions r ON p.region = r.name;

-- Checking
SELECT * FROM dw.region_managers;


-- 4 Creating table dw.geo
DROP TABLE IF EXISTS dw.geo CASCADE;
CREATE TABLE dw.geo
(
 id          INTEGER PRIMARY KEY,
 country     VARCHAR(13) NOT NULL,
 city        VARCHAR(17) NOT NULL,
 state       VARCHAR(20) NOT NULL,
 region_id   INTEGER NOT NULL,
 postal_code VARCHAR(20) NULL,
 CONSTRAINT fk_region FOREIGN KEY (region_id) REFERENCES dw.regions (id)
);

-- Deleting rows
TRUNCATE TABLE dw.geo;

-- 4 Filling table dw.geo
INSERT INTO dw.geo
SELECT 
	100 + ROW_NUMBER() OVER(), -- generate id starting FROM 100
	country,
	city,
	state,
	r.id,
	postal_code
FROM
	(SELECT DISTINCT country, city, state, region, postal_code FROM stg.orders) AS o
INNER JOIN dw.regions r ON o.region = r.name;

-- Checking
SELECT * FROM dw.geo;

-- Data quality check
SELECT DISTINCT country, city, state, region_id, postal_code FROM dw.geo
WHERE country IS NULL OR city IS NULL OR region_id IS NULL OR postal_code IS NULL;

-- City Burlington, Vermont doesn't have postal code. Fill the postal code for it
UPDATE dw.geo 
SET postal_code = '05401'
WHERE city = 'Burlington' AND postal_code IS NULL;

-- Update the same missing postal code in source file
UPDATE stg.orders 
SET postal_code = '05401'
WHERE city = 'Burlington' AND postal_code IS NULL;


-- 5 Creating table dw.calendar
DROP TABLE IF EXISTS dw.calendar CASCADE;
CREATE TABLE dw.calendar
(
 date_id	INTEGER PRIMARY KEY,
 year       INTEGER NOT NULL,
 quarter    INTEGER NOT NULL,
 month      INTEGER NOT NULL,
 week       INTEGER NOT NULL,
 date		DATE    NOT NULL,
 week_day	VARCHAR(20) NOT NULL
);

-- Deleting rows
TRUNCATE TABLE dw.calendar;
-- Inserting data
INSERT INTO dw.calendar
SELECT 
	to_char(date, 'yyyymmdd')::int AS date_id,
	EXTRACT(YEAR FROM date)::int AS YEAR,
	EXTRACT(QUARTER FROM date)::int AS quarter,
	EXTRACT(MONTH FROM date)::int AS MONTH,
	to_char(date, 'WW')::int AS week,
	date::DATE,
	to_char(date, 'dy') AS week_day
FROM GENERATE_SERIES(DATE '2000-01-01',
                     DATE '2030-01-01',
                     INTERVAL '1 day') as t(date);

-- Checking
SELECT * FROM dw.calendar;


-- 6 Creating table dw.shipping
DROP TABLE IF EXISTS dw.shipping CASCADE;
CREATE TABLE dw.shipping
(
 id        INTEGER PRIMARY KEY,
 ship_mode VARCHAR(14) NOT NULL
);

-- Deleting rows
TRUNCATE TABLE dw.shipping;
-- Inserting data
INSERT INTO dw.shipping
SELECT 
	100 + ROW_NUMBER() OVER() AS id,
	ship_mode
FROM (SELECT DISTINCT ship_mode FROM stg.orders) t;

-- Checking
SELECT * FROM dw.shipping;


-- 7 Creating table dw.products
DROP TABLE IF EXISTS dw.products CASCADE;
CREATE TABLE dw.products
(
 id          INTEGER PRIMARY KEY,
 product_id	 VARCHAR(50) NOT NULL,
 name        VARCHAR(127) NOT NULL,
 category    VARCHAR(15) NOT NULL,
 subcategory VARCHAR(11) NOT NULL,
 segment     VARCHAR(11) NOT NULL
);

-- Deleting rows
TRUNCATE TABLE dw.products;
-- Inserting data
INSERT INTO dw.products
SELECT
	100 + ROW_NUMBER() over() AS id,
	product_id,
	product_name,
	category,
	subcategory,
	segment
FROM (SELECT DISTINCT product_id, product_name, category, subcategory, segment FROM stg.orders) t;

-- Checking
SELECT * FROM dw.products;


-- 8 Creating table dw.sales
DROP TABLE IF EXISTS dw.sales CASCADE;
CREATE TABLE dw.sales
(
 id          INTEGER PRIMARY KEY,
 order_id    VARCHAR(25) NOT NULL,
 order_date_id  INTEGER NOT NULL,
 ship_date_id   INTEGER NOT NULL,
 sales       NUMERIC(9,4) NOT NULL,
 profit      NUMERIC(21,16) NOT NULL,
 quantity    INTEGER NOT NULL,
 discount    NUMERIC(4,2) NOT NULL,
 product_id  INTEGER NOT NULL,
 customer_id INTEGER NOT NULL,
 ship_id     INTEGER NOT NULL,
 geo_id      INTEGER NOT NULL,
 CONSTRAINT fk_geo FOREIGN KEY (geo_id) REFERENCES dw.geo (id),
 CONSTRAINT fk_customer FOREIGN KEY (customer_id) REFERENCES dw.customers (id),
 CONSTRAINT fk_product FOREIGN KEY (product_id) REFERENCES dw.products (id),
 CONSTRAINT fk_shipping FOREIGN KEY (ship_id) REFERENCES dw.shipping (id)
);

-- Deleting rows
TRUNCATE TABLE dw.sales;
-- Inserting data
INSERT INTO dw.sales
SELECT
	100 + ROW_NUMBER() over() AS id,
 	order_id,
 	to_char(order_date, 'yyyymmdd')::int AS order_date_id,
	to_char(ship_date, 'yyyymmdd')::int AS ship_date_id,
 	sales,
 	profit,
 	quantity,
 	discount,
 	product.id AS product_id,
 	customer.id AS customer_id,
 	shipping.id AS ship_id,
 	geo.id AS geo_id
FROM stg.orders AS orders 
INNER JOIN dw.products AS product ON 
 	orders.product_id = product.product_id
 	AND orders.product_name = product.name 
 	AND orders.category = product.category
 	AND orders.subcategory = product.subcategory
 	AND orders.segment = product.segment
INNER JOIN dw.customers AS customer ON orders.customer_name = customer.name 
INNER JOIN dw.shipping AS shipping ON orders.ship_mode = shipping.ship_mode 
INNER JOIN dw.geo AS geo ON 
 	orders.country = geo.country 
 	AND orders.city = geo.city 
 	AND orders.state = geo.state 
 	AND orders.postal_code = geo.postal_code;

-- Checking
SELECT * FROM dw.sales;


-- 9 Creating table dw.returns
DROP TABLE IF EXISTS dw.returns CASCADE;
CREATE TABLE dw.returns(
  order_id   VARCHAR(14) PRIMARY KEY
);

-- Deleting rows
TRUNCATE TABLE dw.returns;
-- Inserting data
INSERT INTO dw.returns
SELECT DISTINCT order_id FROM stg.RETURNS;

-- Checking
SELECT * FROM dw.returns;
```

#### Calculating business metrics
Based on data in the newly created tables, I wrote SQL scripts to calculate KPIs and other business metrics that showcase how effectively the business is functioning and provide an understanding of where the business gets profit and where it loses.

> File with script [calculating_metrics_on_dw.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/calculating_metrics_on_dw.sql)

##### KPIs overview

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
	dw.sales s
INNER JOIN dw.calendar c ON s.order_date_id = c.date_id 
WHERE
	c.year = 2019
	AND c.month = 11;
```

##### KPIs overview with year-over-year change 

``` SQL
-- KPIs overview with year-over-year change 
WITH metrics AS (
  SELECT 
    c.year AS YEAR,
    c.month AS MONTH,
    SUM(sales) AS total_sales,
    SUM(profit) AS total_profit,
    COUNT(DISTINCT customer_id) AS total_customers,
    SUM(sales) / COUNT(DISTINCT customer_id) AS sales_per_customer,
    COUNT(DISTINCT order_id) AS total_orders,
    SUM(profit) / COUNT(DISTINCT order_id) AS profit_per_order,
    AVG(discount) AS avg_discount,
    SUM(profit) / SUM(sales) AS profit_ratio
  FROM dw.sales s
  INNER JOIN dw.calendar c ON s.order_date_id = c.date_id 
  GROUP BY
    c.year,
    c.month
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

##### Sales and profit dynamics by month

``` SQL
-- Sales and profit by month 
SELECT 
	c.year AS YEAR,
	c.month AS MONTH,
	ROUND(SUM(sales)) AS total_sales,
	ROUND(SUM(profit)) AS total_profit
FROM 
	dw.sales s
INNER JOIN dw.calendar c ON s.order_date_id = c.date_id 
GROUP BY
	c.year,
	c.month
ORDER BY
	c.year,
	c.month;
```

##### Profit by state

``` SQL
-- Profit by state for specified period
SELECT 
	g.state,
	ROUND(SUM(s.profit)) AS total_profit
FROM 
	dw.sales s
INNER JOIN dw.geo g ON s.geo_id = g.id 
INNER JOIN dw.calendar c ON s.order_date_id = c.date_id 
WHERE 
	c.year = 2019
	AND c.month = 11
GROUP BY
	g.state
ORDER BY
	total_profit DESC;
```

##### Top-5 profitable customers by segment

``` SQL
-- Top-5 profitable customers by segment for specified period
WITH profit_by_customer AS
	(SELECT 
		p.segment,
		c.name AS customer_name,
		ROUND(SUM(s.profit)) AS total_profit,
		ROW_NUMBER() OVER(PARTITION BY p.segment ORDER BY SUM(s.profit) DESC) AS rating
	FROM
		dw.sales s
	INNER JOIN dw.products p ON s.product_id = p.id
	INNER JOIN dw.customers c ON s.customer_id = c.id
	INNER JOIN dw.calendar cl ON s.order_date_id = cl.date_id
	WHERE
		cl.year = 2019
		AND cl.month = 11
	GROUP BY
		p.segment,
		c.name)
SELECT
	segment,
	customer_name,
	total_profit
FROM 
	profit_by_customer
WHERE
	rating <=5;
```

##### Sales and profit by product category

``` SQL
-- Sales and profit by product category for specified period
SELECT 
	p.category,
	p.subcategory,
	ROUND(SUM(s.sales)) AS total_sales,
	ROUND(SUM(s.profit)) AS total_profit
FROM 
	dw.sales s 
INNER JOIN dw.products p ON s.product_id = p.id
INNER JOIN dw.calendar c ON s.order_date_id = c.date_id 
WHERE 
	c.year = 2019
	AND c.month = 11
GROUP BY
	p.category,
	p.subcategory
ORDER BY
	p.category,
	total_sales DESC;
```

##### Total sum of returned orders vs total sales

``` SQL
-- Total sum of returned orders vs total sales
SELECT 
	ROUND(SUM(s.sales)) AS total_sales,
	ROUND(SUM(CASE WHEN r.order_id IS NOT NULL THEN sales END)) AS returned_orders_sum,
	ROUND(SUM(CASE WHEN r.order_id IS NOT NULL THEN sales END) / SUM(sales), 2) AS share_of_returned_sales
FROM 
	dw.sales s
LEFT JOIN dw.returns r USING(order_id);
```
