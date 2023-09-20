## Personal Weight Loss Monitor dashboard

### Project goal
I decided to lose some excess weight and started my burning journey.
I created a personal Weight Loss Monitor dashboard using Tableau to make this process transparent and data-driven.

Besides bringing transparency, I wanted to answer the following questions:
* Total weight I burnt so far?
* Remained weight to burn?
* Average weekly burn weight in kg?
* How long in days I've been on the journey?
* How long in days it will take to the goal?
* Target date forecast to understand my journey finish? 
* Are there weekdays at risk when I gain weight instead of burning? If so, what they are?
* Is there an opportunity to finish earlier?

### Project solution architecture

<img width="750" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/4af78e41-81a1-4454-b69f-8cb49be415c4">

#### Components:
* **Telegram bot** - I implemented Telegram bot for a convenient way to collect weight measures and store them to Google Sheets in a few clicks
* **Google Cloud Platform (GCP)** - used to host [Python code](https://github.com/kazarmax/weight_loss_monitor/blob/main/wlmonitor-tgbot.py) for the Telegram bot and enabling Google Sheet API
* **Compute Engine** - component of the GCP I used to create virtual machine for hosting and running [Python code](https://github.com/kazarmax/weight_loss_monitor/blob/main/wlmonitor-tgbot.py) for the Telegram bot
* **Python code** - I wrote [Python script](https://github.com/kazarmax/weight_loss_monitor/blob/main/wlmonitor-tgbot.py) to power the Telegram bot and connect it with Google Sheets
* **Google Sheets API** - RESTful interface inside GCP used to read and append collected weight measures to Google Sheets
* **Google Sheets** - spreadsheet application used to store weight measures data
* **Tableau Public** - BI tool used to create dashboard and make it publicly available

### Telegram bot

<img width="300" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/0c71f66c-d04f-4f1c-b827-63e8ba80dcdf">


### Dashboard public URL
[Link to the dashboard in Tableau Public](https://public.tableau.com/app/profile/kazarmax/viz/PersonalWeightLossMonitor/Dashboard)

<img width="850" alt="image" src="https://github.com/kazarmax/portfolio/blob/main/Images/personal_weight_loss_monitor.jpg">


### Dashboard structure
The following blocks are used in the dashboard:
+ Filters
  - user selection
+ Metrics
  - Total burnt
  - Left to burn
  - Burnt per week (avg)
  - Spent days
  - Left days forecast
  - Target date forecast
+ Charts
  - Avg Weight and Change Per Week (kg)
  - Weight Day-over-day Change (kg)
  - Avg loss per day of week
  - Top 5 max and min loss
+ What-if burn more weekly

### Used features

* Parameters
* Calculated fields
* LOD
* Dynamic visibility of worksheet used in the dashboard based on the parameter value
* Parameter actions
* What-if block that allows to input custom weekly burn rate and see predicted remaining days to the goal and predicted target date

<img width="205" alt="image" src="https://github.com/kazarmax/portfolio/assets/3416261/f3946a35-3885-47b8-923d-5ae7ed2d83f0">

### Results
The dashboard helped me answer all the questions I had. Thanks to it, I didn't give up.
Slowly but surely I'm moving toward my goal. Moreover, I understand when it seems to finish and how I can accelerate.


## Superstore KPI Dashboard

### Project goal
The dashboard aims to showcase essential business KPIs and provide quick insights into where a business gets profit and where it loses.

![Dashboard](https://github.com/kazarmax/portfolio/blob/main/Images/Superstore_dashboard_Tableau.jpg)

### Dashboard public URL
[Link to the dashboard in Tableau Public](https://public.tableau.com/app/profile/kazarmax/viz/SuperstoreProfit_16873254879460/Dashboard)

### Data source
Data for the dashboard were created in [this project](https://github.com/kazarmax/portfolio/wiki/SQL-Projects#data-modeling) and stored in PostgreSQL database deployed on Amazon RDS.

![PostgreSQL_source](https://github.com/kazarmax/portfolio/blob/main/Images/postgresql_source.jpg)

### Dashboard structure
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


## Discount Policy Efficiency Investigation Dashboard
The Superstore dataset was used in the project.

### Project goal and business questions
The main goal of the dashboard is to get an understanding of whether the current discount policy in the company is effective or not.
More precisely, it allows to get answers to the following questions:
* Is there a relationship between discounted sales and profit?
* Are discounted orders more or less profitable than non-discounted ones?
* How much is the company profiting or losing based on discounted sales?

![Dashboard](https://github.com/kazarmax/portfolio/blob/main/Images/Superstore_Discount_Policy_Efficiency_Dashboard.jpg)

### Dashboard Public URL
[Link to the dashboard in Tableau Public](https://public.tableau.com/app/profile/kazarmax/viz/DiscountPolicyEfficiencyInvestigation/Dashboard)

### Received insights and main conclusions 
According to the results of the analysis, conducted with the dashboard, the following insights and conclusions were made:
 - Overall, the current discount policy in the company is NOT effective as it leads to the loss of profit.
 - There is a strong negative correlation between the discount level and the company's profit. 
   - The more the discount, the less the profit. 
   - That means discounted orders are less profitable than non-discounted ones.
   - Orders with discounts of more than 30% generate negative profit 
 - Based on discounted sales, the company lost 12% ($35,000) of its total profit from 2011 to 2014.

The recommendation to the company is to consider revising its discount policy, with the aim of reducing discounts to an acceptable level to maximize both sales and profit.

### Dashboard structure
The following blocks are used in the dashboard:
+ KPI metrics
  - Total profit
  - Total sales
  - Profit ratio
+ Filters
  - Year
  - Discount range
  - Product category
  - Customer segment
+ Charts
  - Discount size by region and state
  - Sales and Profit for Discounted vs Non-discounted orders
  - Customer discounted orders
  - Profit ratio by discount range


## Airline Customer Satisfaction Dashboard
Customer Satisfaction Analysis in the Airline Industry based on the passengers' survey results.

The following dataset from Kaggle was used for the project - https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction

### Project goal and business questions
The project aims to analyze the airline passenger satisfaction dataset obtained from Kaggle to identify the factors influencing customer satisfaction and understand the characteristics of the most and least satisfied customer segments. The aim is to assist airline companies in enhancing their services and improving customer experiences by uncovering valuable insights.

The main questions to answer:
* Which customer segments are the MOST satisfied and what are the primary factors behind their satisfaction?
* Which customer segments are the LEAST satisfied and what are the primary factors behind their dissatisfaction?

![Dashboard](https://github.com/kazarmax/portfolio/blob/main/Images/Airline_Customer_Satisfaction_Dashboard.jpg)

### Dashboard Public URL
[Link to the dashboard in Tableau Public](https://public.tableau.com/app/profile/kazarmax/viz/customer_satisfaction_16859818862340/AirlineCustomerSatisfaction)

### Key takeaways and recommendations
According to the results of the analysis, conducted with the dashboard, the main insights and answers to the key questions of the project are:
* 43% - customer satisfaction rate (45,025 out of 103,904 customers)
* The satisfied are older on average (49 years vs 38 years)
* The satisfied fly further on average (1,887 km vs 790 km)
* The most satisfied customer segments are Business class passengers with business travel types (72% satisfied)
* The least satisfied are Eco class, Personal travel type (90% dissatisfied)
* Gender, Departure Delay, and Arrival Delay do not noticeably affect the passenger satisfaction

Services to improve for the satisfied:
* Inflight wifi service
* Ease of Online booking
* Gate location
* Food, and drink 

Services to improve for the dissatisfied:
All except Inflight service, and Baggage handling

Recommendations:
* Plan and conduct qualitative research to get the reasoning of why Eco class and Personal travel type passengers are so dissatisfied (90% rate)
Consider improving the services listed above

### Dashboard structure
The following blocks are used in the dashboard:
+ Key metrics
  - Satisfaction rate
  - Total passengers
  - Average age
  - Average flight distance
+ Charts
  - Gender, Customer type, Type of travel, and Class pie charts
  - Flight distance histogram
  - Age histogram
  - Passenger satisfaction by services
