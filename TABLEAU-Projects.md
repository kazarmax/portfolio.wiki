## Discount Policy Efficiency Investigation Dashboard

_The Superstore dataset was used in the project._

The main goal of the dashboard is to get an understanding of whether the current discount policy in the company is effective or not.
More precisely, it allows to get answers to the following questions:
* Is there a relationship between discounted sales and profit?
* Are discounted orders more or less profitable than non-discounted ones?
* How much is the company profiting or losing based on discounted sales?

![Dashboard](https://github.com/kazarmax/portfolio/blob/main/Images/Superstore_Discount_Policy_Efficiency_Dashboard.jpg)

### Dashboard Public URL
[Link to the dashboard in Tableau Public](https://public.tableau.com/app/profile/kazarmax/viz/DiscountPolicyEfficiencyInvestigation/Dashboard)

### Received Insights and Main Conclusions 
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

