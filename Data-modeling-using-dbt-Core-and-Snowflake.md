## Project goal
Upload Superstore dataset source files to Snowflake and use dbt Core to transform and organize the data into the star schema dimensional model.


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

### Configuring connection to Snowflake

First, I created an account at https://www.snowflake.com/ and signed in.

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




















