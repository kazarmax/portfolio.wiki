## Project goal
Upload Superstore dataset source files to Snowflake and use dbt Core to transform and organize the data into the star schema dimensional model.

**Tools used**

* Snowflake
* dbt Core
* git
* VS Code (IDE)


**Data lineage**

_Generated in VS Code_

<img width="800" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/234b601d-c9ba-4e2d-9c8f-df94f5824b15">


## Project phases

The project comprises the following phases:
1. [test](https://test)


### Installing and configuring dbt Core and environment on laptop

_Prerequisites: Prior to installing dbt Core, I downloaded and installed git, python, pip and venv._

Create a new virtual environment
```
python3 -m venv dbt-env
```

Activate the environment
```
dbt-env\Scripts\activate
```

Install dbt adapter for Snowflake. It installs dbt-core and dbt-snowflake
```
pip install dbt-snowflake
```

Initialize a dbt project
I created the directory "dbt_superstore_project" for the project, then opened a terminal and navigated to that directory.  

```
dbt init dbt_superstore_project
```

Initialize a git project 

```
git init
```

On Github, I created a repository with the project name "dbt_superstore_project". In the <> Code settings, copied the path to it `https://github.com/kazarmax/dbt_superstore_project.git`

Set the remote URL for my local repository to point to my GitHub repository:

```
git remote add origin https://github.com/kazarmax/dbt_superstore_project.git
```

Push my local repository to GitHub:

```
git add *  
git commit -m "Initial commit"  
git branch -M main  
git push -u origin main
```

### Loading raw data into Snowflake 

First, I created an account at https://www.snowflake.com/ and signed in.

Below are the steps to load three Superstore data source files to Snowflake: supestore_orders.csv, supestore_people.csv, supestore_returns.csv

In Snowflake, create a new SQL worksheet and run the following commands:

create a new virtual warehouse

``` sql
create warehouse wh_superstore;
```

create a database for raw data

``` sql
create database raw;
```

create a database for dbt models

``` sql
create database analytics;
```

create schema for the `raw` database

``` sql
create schema raw.superstore;
```

Create tables for the raw data

`orders` table (will store data from the `supestore_orders.csv` source file)

``` sql
CREATE TABLE raw.superstore.orders(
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
  ,postal_code   VARCHAR(50)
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
```

`sales_managers` table (will store data from the `supestore_people.csv` source file)

``` sql
CREATE TABLE raw.superstore.sales_managers(
   person VARCHAR(17) NOT NULL PRIMARY KEY
  ,region VARCHAR(7) NOT NULL
);
```

`returned_orders` table (will store data from the `supestore_returns.csv` source file)

``` sql
CREATE TABLE raw.superstore.returned_orders(
   returned   Boolean NOT NULL
  ,order_id   VARCHAR(14) NOT NULL
);
```

Create internal stage in Snowflake to store source data files by running the following SQL commands:

``` sql
USE DATABASE raw;
USE SCHEMA superstore;
CREATE STAGE file_stage;
```

Load the .csv source files to the stage in the Snowflake interface

<img width="800" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/821b41ad-1fb8-4b23-a4fd-65ddb9f38014">

Fill in the created tables with data from the uploaded .csv source files

``` sql
-- Loading data into the 'orders' table 
copy into raw.superstore.orders
from @file_stage/supestore_orders.csv
file_format = (
    type = 'CSV'
    field_delimiter = '|'
    skip_header = 1
    ); 
```

``` sql
-- Loading data into the 'sales_managers' table
copy into raw.superstore.sales_managers
from @file_stage/supestore_people.csv
file_format = (
    type = 'CSV'
    field_delimiter = '|'
    skip_header = 1
    ); 
```

``` sql
-- Loading data into the 'returned_orders' table
copy into raw.superstore.returned_orders
from @file_stage/supestore_returns.csv
file_format = (
    type = 'CSV'
    field_delimiter = '|'
    skip_header = 1
    );
```

### Configuring connection to Snowflake

Fill in the `profiles.yml` file in the `~/.dbt/` directory using the Snowflake account settings

``` yml
dbt_superstore_project:
  outputs:
    dev:
      account: nb11111.ca-central-1.aws
      database: analytics
      password: my_password
      role: dev role
      schema: dbt_superstore_mkazartsev
      threads: 1
      type: snowflake
      user: snowflake_user
      warehouse: wh_superstore
  target: dev
```

Check connection. In the dbt project directory, in terminal, run

```
dbt debug
```
In case the previous steps were made correctly and the `profiles.yml` file was filled in properly, it shows `Connection test: OK connection ok`

<img width="300" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/90e47775-7ca0-472a-bea4-c525d636d910">


### Creating models in dbt

#### Declaring the sources

Create a new YML file `models/staging/src_superstore.yml` and fill it in to declare the sources. Also, provide basic description for tables and id columns, along with `not-null` generic tests to ensure id columns in the source tables do not have missing values.

``` yml
version: 2

sources:
    - name: superstore
      description: Data from Superstore dataset
      database: raw
      schema: superstore
      tables:

          - name: orders
            description: Raw orders data
            columns:
              - name: order_id
                description: Order identifier
                tests:
                  - not_null
              - name: customer_id
                description: Identifier of customer who made the order
                tests:
                  - not_null
              - name: product_id
                description: Identified of the product in the order
                tests:
                  - not_null
          
          - name: returned_orders
            description: Raw data for returned orders
            columns:
              - name: order_id
                description: Order identifier
                tests:
                  - not_null

          - name: sales_managers
            description: Raw data for regional sales managers
```

#### Creating staging models

For each of the source tables, create a staging model for light transformation, cleaning and standardizing purposes.

For the  `orders` table

``` sql
-- models\staging\stg_orders.sql
select
     row_id
    ,order_id
    ,order_date
    ,ship_date
    ,ship_mode
    ,customer_id
    ,customer_name
    ,segment
    ,country
    ,city
    ,state
    ,case when city = 'Burlington' and postal_code is null then '05401' else postal_code end as postal_code -- clean piece of data
    ,region
    ,product_id
    ,category as product_category
    ,subcategory as product_subcategory
    ,product_name
    ,sales
    ,quantity
    ,discount
    ,profit

from {{ source('superstore', 'orders') }}
```

For the `returned_orders` table

``` sql
-- models\staging\stg_returned_orders.sql
select
     distinct order_id

from {{ source('superstore', 'returned_orders') }}
```

For the `sales_managers` table

``` sql
-- models\staging\stg_sales_managers.sql
select
     person as manager_name
    ,region

from {{ source('superstore', 'sales_managers') }}
```

Create a new YML file `models/staging/stg_superstore.yml` and fill it in to declare the staging models. Also, provide basic description for models and columns.

``` yml
version: 2

models:
  - name: stg_sales_managers
    description: Staged data of regional sales managers
    columns: 
      - name: manager_name
        description: First name and last name of regional sales managers
      - name: region
        description: Region a sales manager responsible for
  
  - name: stg_returned_orders
    description: Staged data of returned orders. Has just 1 field with ID of return order.
    columns:
      - name: order_id
        description: Identifier of returned order
  
  - name: stg_orders
    description: Staged data of orders.
``` 

Edit the `dbt_project.yml` file to configure the materialization settings so that the staging models are materialized as view and the marts models are materialized as table by adding the following block at the end of the file:

``` yml
models:
  superstore:
    staging:
      +materialized: view
    marts:
      +materialized: table
```

Run the `dbt build` command in the dbt project directory to run the created models and tests for them.
In case everything was done correctly in the previous steps, you should see the `Completed successfully` message as a result of the command and created views in Snowflake for the staging models.

<img width="800" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/8e06c80d-5595-480f-b311-165b5bbd614b">




