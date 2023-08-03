## Project goal

Build a data warehouse using Amazon Redshift, employ dimensional data modeling to organize data from the Superstore dataset, and populate the data warehouse. Deploy Tableau Server on a Linux VM in Azure, connecting it to the data warehouse for data analysis and visualization. 

**Analytical solution architecture**

<img width="720" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/f6cafdf2-8606-413f-be32-3a6b63141c6c">

## Project phases

The project comprises the following phases:
1. [Creating datawarehouse using Amazon Redshift](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#1-creating-datawarehouse-using-amazon-redshift)
2. [Populating datawarehouse with raw data from Superstore dataset](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#2-populating-datawarehouse-with-raw-data-from-superstore-dataset)
3. [Creating dimensional data model diagram](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#3-creating-dimensional-data-model-diagram)
4. [Reorganizing and transforming raw data in staging area to conform to dimensional data model](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#4-reorganizing-and-transforming-raw-data-in-staging-area-to-conform-to-dimensional-data-model)
5. [Creating Linux based virtual machine in Microsoft Azure to host Tableau Server](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#5-creating-linux-based-virtual-machine-in-microsoft-azure-to-host-tableau-server)
6. [Downloading, installing, configuring and running Tableau Server Lunux](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#6-downloading-installing-configuring-and-running-tableau-server-lunux)
7. [Publishing KPI dashboard from Tableau Desktop to Tableau Server and Connecting to Amazon Redshift DW](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#7-publishing-kpi-dashboard-from-tableau-desktop-to-tableau-server-and-connecting-to-amazon-redshift-dw)
8. [Installing Tableau Server tabcmd command-line utility on Amazon Redshift host](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#8-installing-tableau-server-tabcmd-command-line-utility-on-amazon-redshift-host)
9. [Executing commands with tabcmd to remotely perform administration tasks with Tableau Server](https://github.com/kazarmax/portfolio/wiki/Deployment-scenario:-Amazon-Redshift-DW-and-Tableau-Server-Linux-in-MS-Azure#9-executing-commands-with-tabcmd-to-remotely-perform-administration-tasks-with-tableau-server)


### 1. Creating datawarehouse using Amazon Redshift

Using AWS Management Console (https://aws.amazon.com/), navigate to the the Amazon Redshift service and use "Create Cluster" button to create cluster.

<img width="618" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/6d5d0321-12d6-4e6a-a065-3d1a2f85c602">

Make it publicly accessible. Then configure VPC security group settings (inbound rules) to restrict access to the cluster and specify which specific instances and devices can connect to it.

On the General information page for the created cluster, copy the connection details: endpoint url, port number and database name.

### 2. Populating datawarehouse with raw data from Superstore dataset

I will use staging area in DW to store raw data from the Superstore dataset as is.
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

### 3. Creating dimensional data model diagram

The process of data modeling involves the systematic design and creation of a conceptual, logical, and physical representation of data structures, relationships, and rules within a given domain. It serves as a blueprint for organizing and structuring data in a way that supports efficient data management, analysis, and retrieval.

Below I created conceptual, logical and physical models using [SqlDBM](https://sqldbm.com/)
In this project:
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


### 4. Reorganizing and transforming raw data in staging area to conform to dimensional data model

> File with full transforming script [from_stg_to_dw.sql](https://github.com/kazarmax/portfolio/blob/main/SQL/from_stg_to_dw.sql)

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
FROM (
    SELECT DATEADD(day, num, DATE '2000-01-01') AS date
    FROM (
        SELECT ROW_NUMBER() OVER () - 1 AS num
        FROM stl_scan
        LIMIT 10958 -- Number of days between 2000-01-01 and 2030-01-01
    ) AS nums
) AS t;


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

### 5. Creating Linux based virtual machine in Microsoft Azure to host Tableau Server

#### Creating virtual machine

Sign in to the Azure portal (https://portal.azure.com/), choose 'Virtual machines' service and click 'Create' button to create virtual machine.
Assign public IP address to it to make it publicly accessible

<img width="700" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/e0ce4cd4-e6c1-4e09-90da-4f55d2840df7">

VM parameters:
- OS: Linux (ubuntu 20.04)
- vCPUs: 8 
- RAM: 32 GiB
- Public IP
- OS disk: Standard SSD LRS, 64Gb

Write down public IP address, user name, and password. They will be used to connect to VM by ssh.


#### Configuring network settings
In the settings of the created VM, open Networking menu to configure network settings (inbound port rules). This is required to restrict access to VM from the internet and allow access from specific hosts and ports only.

Add two inbound port rules to be able to connect to VM using SSH (port 22) and HTTP (port 80) or HTTPS (port 443). Provide specific IP addresses or subnets.

<img width="609" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/76d52db9-0e71-4586-90d7-cf6c04fc1748">

Write down VM's public IP address, user name, and user password, as they will be required to connect to VM via SSH.


### 6. Downloading, installing, configuring and running Tableau Server Lunux

#### Connecting to linux VM via SSH

Having Windows laptop, I use Putty to connect to linux hosts

<img width="338" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/bcf90fa0-df8b-440e-b082-0146bb22b0a6">

Specify VM's public IP address, choose SSH connection type, and port 22. Press Open, enter VM's user name and user password to connect.


#### Downloading, installing and running Tableau Server Linux

Updates the local package database 
```
sudo apt-get update
```

Upgrade the installed packages to their latest available versions 
```
sudo apt-get upgrade
```

Install the package `gdebi-core`. It is used to to install .deb packages and their dependencies. The -y option automatically answers "Yes" to any prompts during the installation, so it won't ask for confirmation before installing `gdebi-core`.
```
sudo apt-get -y install gdebi-core
```

Download Tableau Server .deb installation package
```
wget https://downloads.tableau.com/esdalt/2022.1.15/tableau-server-2022-1-15_amd64.deb
```

Install the downloaded Tableau Server package
```
sudo gdebi -n tableau-server-2022-1-15_amd64.deb
```

Initialize Tableau Server's Tableau Services Manager (TSM) component and accept the End User License Agreement (EULA).
```
sudo /opt/tableau/tableau_server/packages/scripts.20221.23.0615.1427/initialize-tsm --accepteula
```

Login to Tableau Server
```
tsm login -u user -p password
```

Activate a trial license for Tableau Server
```
tsm licenses activate --trial
```

Generate a registration file in JSON format
```
tsm register --template > /home/vmlinuxtableau_admin/registration_file.json 
```

Fill in the registration file:
```
 registration_file.json
{
  "zip" : "",
  "country" : "",
  "city" : "",
  "last_name" : "",
  "industry" : "",
  "eula" : "Yes",
  "title" : "",
  "company_employees" : "",
  "phone" : "",
  "company" : "",
  "state" : "",
  "opt_in" : "",
  "department" : "",
  "first_name" : "",
  "email" : ""
}
```

Fill in the the registration file and register Tableau Server using it:
```
tsm register --username 'VM_admin_user_name' --password 'VM_admin_user_password' --file /home/vmlinuxtableau_admin/registration_file.json
```

Import server configuration settings into Tableau Server 
```
tsm settings import -f /opt/tableau/tableau_server/packages/scripts.20221.23.0615.1427/config.json
```

Apply the configurations made in the previous steps
```
tsm pending-changes apply
```

Initialize and start Tableau Server
```
tsm initialize --start-server --request-timeout 1800
```

Create the Tableau Server administrator account
```
tabcmd initialuser --server 'localhost:80' --username 'tableau_admin' --password 'sdP32ZyAe#1'
```

Check Tableau Server status. It should show `Status: RUNNING`
```
tsm status
```

If everything is done correctly, you should be able to type in you VM's public IP in browser and see Tableau Server Sign In page. 

<img src="https://github.com/kazarmax/portfolio/assets/3416261/ef5ac30a-724f-48ca-81ca-20b8ec2a31a1" alt="Image" width="700">

Use your Tableau Server administrator account credentials to sign in.


#### Downloading and installing ODBC driver for Amazon Redshift

It is required to enable Tableau Server to connect to Amazon Redshift DW.

Download ODBC driver for Amazon Redshift from the official site
```
wget https://s3.amazonaws.com/redshift-downloads/drivers/odbc/1.4.65.1000/AmazonRedshiftODBC-64-bit-1.4.65.1000-1.x86_64.deb
```

Install the driver
```
sudo apt install ./AmazonRedshiftODBC-64-bit-1.4.65.1000-1.x86_64.deb
```

Create and configure the `.odbc.ini` file in the home directory by issuing `nano .odbc.ini` and filling the file as follows:
```
[ODBC Data Sources]
Amazon_Redshift_x64=Amazon Redshift (x64)

[Amazon Redshift (x64)]
Driver=/opt/amazon/redshiftodbc/lib/64/libamazonredshiftodbc64.so #path to the installed driver
Host=<Your Amazon Redshift Host Name>
Port=<Your Amazon Redshift Port Number>
Database=<<Your Amazon Redshift Database name>
locale=en-US
```

Create and configure the `/etc/odbcinst.ini` file by issuing `sudo nano /etc/odbcinst.ini`.
Fill in the `/etc/odbcinst.ini` file as follows:
```
[ODBC Drivers]
Amazon Redshift (x64)=Installed

[Amazon Redshift (x64)]
Description=Amazon Redshift ODBC Driver(64-bit)
Driver=/opt/amazon/redshiftodbc/lib/64/libamazonredshiftodbc64.so
```

Edit the `.bashrc` file by issuing `nano .bashrc` and add the following two strings in the end of the file:
```
export ODBCINI=~/.odbc.ini
export ODBCSYSINI=/etc
```

Run to apply changes in the current shell session
```
source ~/.bashrc
```

Restart Tableau Server to apply changes
```
tsm restart
```

Check Tableau Server status. It should show `Status: RUNNING`
```
tsm status
```

Validate correct installation of the driver.
If everything is done correctly, you should see the following form by choosing the Amazon Redshift connector.

<img src="https://github.com/kazarmax/portfolio/assets/3416261/fec0a4de-3f52-4762-b1d0-0a9b7a446697" width="500">

Otherwise, you will see an error message about missing driver for Amazon Redshift.


### 7. Publishing KPI dashboard from Tableau Desktop to Tableau Server and Connecting to Amazon Redshift DW

#### Signing-in to Tableau Server from Tableau Desktop

Open Tableau Desktop, select Server, then Sign In, enter VM's public IP in format http://<VM Public IP>, click Connect.

If everything is done correctly, you will see `Signed in to <VM's public IP> (Default)` in the Server menu

<img src="https://github.com/kazarmax/portfolio/assets/3416261/1c043e0d-11b0-496e-8cc1-06a72f0a800b" alt="Image" width="700">


#### Publishing KPI dashboard to Tableau Server

Open workbook with KPI dashboard, click Server -> Publish Workbook, select which sheets from workbook to publish, and click Publish.

If everything is done correctly, in Tableau Server you will see published dashboard

<img src="https://github.com/kazarmax/portfolio/assets/3416261/93d87c4f-05b9-40f7-827f-e7a029bd1238" alt="Image" height="600">

Make sure that the published dashboard is connected to Amazon Redshift DW. It should look as follows:

<img src="https://github.com/kazarmax/portfolio/assets/3416261/b4ea8fd9-a9d2-487e-8e07-b2c74f542cb9" alt="Image" width="700">


### 8. Installing Tableau Server tabcmd command-line utility on Amazon Redshift host

#### Installing tabcmd

Tabcmd is a command-line utility provided by Tableau Software that allows to interact with Tableau Server and perform administrative tasks remotely.

In AWS Management Console, navigate to the the Amazon Redshift service and open AWS CloudShell

Download tableau-tabcmd installation package.
```
wget https://downloads.tableau.com/esdalt/2022.1.15/tableau-tabcmd-2022-1-15.noarch.rpm
```

Install the package
```
sudo yum install tableau-tabcmd-2022-1-15.noarch.rpm
```

Verify successful installation by checking tabcmd version. It should show `Tableau Server Command Line Utility -- 20221.23.0615.1427`
```
tabcmd version
``` 
<img src="https://github.com/kazarmax/portfolio/assets/3416261/c48c6e05-4399-4329-a629-70648c2383a3" alt="Image" width="500">


### 9. Executing commands with tabcmd to remotely perform administration tasks with Tableau Server

Perform the following remote tasks using tabcmd command line interface from Amazon Redshift host:
 - Get a list of all commands
 - Get help about concrete command 
 - Connect to tableau server
 - Refresh extract for the KPI dashboard
 - Download png file with dashboard 

Get a list of all available tabcmd commands
```
tabcmd help commands 
```

Get help info about `addusers` command
```
tabcmd help addusers
```

Connect to Tableau Server. It should end with 'Succeeded' message
```
tabcmd login -s http://<VM public IP> -u <tableau server admin user name> -p <tableau server admin password>
```

<img src="https://github.com/kazarmax/portfolio/assets/3416261/03d60eea-719b-4ba8-a338-3fa60ee7184e" alt="Image" width="600">


Refresh extract 
```
tabcmd refreshextracts --workbook "Superstore_profit_analytical_dashboard_redshift" --project "KPI dashboards"
```

<img src="https://github.com/kazarmax/portfolio/assets/3416261/abf68f75-86a2-41d0-9e2f-fb1350b7c0dd" alt="Image" width="600">


Download png file with dashboard 
```
tabcmd export "Superstore_profit_analytical_dashboard_redshift/Dashboard" --png -f "./dash.png"
```

<img src="https://github.com/kazarmax/portfolio/assets/3416261/d3f617fe-4948-4ebd-a677-7e0e6cb7edbd" alt="Image" width="600">

