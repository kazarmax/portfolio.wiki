## Project goal
Solve SQL exercises from popular online sources, such as DataLemur and HackerRank, to hone my SQL skills and make them even stronger.
I chose these platforms since they provide real-life questions and challenges from existing worldwide companies.


## Exercises

#### Active User Retention _(DataLemur)_
Assume you're given a table containing information on Facebook user actions. Write a query to obtain number of monthly active users (MAUs) in July 2022, including the month in numerical format "1, 2, 3".
Hint:
An active user is defined as a user who has performed actions such as 'sign-in', 'like', or 'comment' in both the current month and the previous month.
``` sql
SELECT
  EXTRACT(MONTH FROM curr_month.event_date) AS month,
  COUNT(DISTINCT curr_month.user_id)
FROM 
  user_actions AS curr_month
WHERE
  EXISTS (
        SELECT
            1
        FROM
            user_actions AS prev_month
        WHERE
            prev_month.user_id = curr_month.user_id
        AND EXTRACT(MONTH FROM prev_month.event_date) = EXTRACT(MONTH FROM curr_month.event_date - interval '1 month')
    )
  AND EXTRACT(MONTH FROM curr_month.event_date) = 7
  AND EXTRACT(YEAR FROM curr_month.event_date) = 2022
GROUP BY
  EXTRACT(MONTH FROM curr_month.event_date)
```

#### Y-on-Y Growth Rate _(DataLemur)_
Assume you're given a table containing information about Wayfair user transactions for different products. Write a query to calculate the [year-on-year growth rate](https://www.fundera.com/blog/year-over-year-growth) for the total spend of each product, grouping the results by product ID.
The output should include the year in ascending order, product ID, current year's spend, previous year's spend and year-on-year growth percentage, rounded to 2 decimal places.
``` sql
WITH product_sales AS (
  SELECT 
    date_part('year', transaction_date) AS year,
    product_id,
    SUM(spend) AS curr_year_spend
  FROM 
    user_transactions
  GROUP BY
    date_part('year', transaction_date),
    product_id
),
product_sales_yoy AS (
  SELECT
    year,
    product_id,
    curr_year_spend,
    LAG(curr_year_spend) OVER (
      PARTITION BY product_id 
      ORDER BY year) AS prev_year_spend
  FROM
    product_sales
)

SELECT
  year,
  product_id,
  curr_year_spend,
  prev_year_spend,
  ROUND(100.00 * (curr_year_spend - prev_year_spend) / prev_year_spend, 2) AS yoy_rate
FROM
  product_sales_yoy
```

#### Median Google Search Frequency _(DataLemur)_
Google's marketing team is making a Superbowl commercial and needs a simple statistic to put on their TV ad: the median number of searches a person made last year.

However, at Google scale, querying the 2 trillion searches is too costly. Luckily, you have access to the summary table which tells you the number of searches made last year and how many Google users fall into that bucket.

Write a query to report the median of searches made by a user. Round the median to one decimal point.
``` sql
SELECT 
  PERCENTILE_CONT(0.5) WITHIN GROUP(ORDER BY searches) AS median
FROM 
  (SELECT 
   searches,
   generate_series(1, num_users) AS index
   FROM search_frequency) user_searches
```

#### Advertiser Status _(DataLemur)_
You're provided with two tables: the advertiser table contains information about advertisers and their respective payment status, and the daily_pay table contains the current payment information for advertisers, and it only includes advertisers who have made payments.

Write a query to update the payment status of Facebook advertisers based on the information in the daily_pay table. The output should include the user ID and their current payment status, sorted by the user id.
``` sql
SELECT
  user_id,
  CASE
    WHEN paid IS NULL THEN 'CHURN'
    WHEN status = 'CHURN' AND paid IS NOT NULL THEN 'RESURRECT'
    WHEN status IS NULL AND paid IS NOT NULL THEN 'NEW'
    ELSE 'EXISTING'
  END AS new_status
FROM 
  advertiser FULL OUTER JOIN daily_pay USING(user_id)
ORDER BY 
  user_id
```

#### 3-Topping Pizzas _(DataLemur)_
You’re a consultant for a major pizza chain that will be running a promotion where all 3-topping pizzas will be sold for a fixed price, and are trying to understand the costs involved.

Given a list of pizza toppings, consider all the possible 3-topping pizzas, and print out the total cost of those 3 toppings. Sort the results with the highest total cost on the top followed by pizza toppings in ascending order.

Break ties by listing the ingredients in alphabetical order, starting from the first ingredient, followed by the second and third.
``` sql
SELECT
  CONCAT(p1.topping_name, ',', p2.topping_name, ',', p3.topping_name) AS pizza,
  p1.ingredient_cost + p2.ingredient_cost + p3.ingredient_cost AS total_cost
FROM
  pizza_toppings AS p1,
  pizza_toppings AS p2,
  pizza_toppings AS p3
WHERE
  p1.topping_name < p2.topping_name
  AND p2.topping_name < p3.topping_name
ORDER BY
  total_cost DESC,
  pizza ASC
```

#### Patient Support Analysis (Part 3) _(DataLemur)_
UnitedHealth Group has a program called Advocate4Me, which allows members to call an advocate and receive support for their health care needs – whether that's behavioural, clinical, well-being, health care financing, benefits, claims or pharmacy help.

Write a query to get the patients who made a call within 7 days of their previous call. If a patient called more than twice in a span of 7 days, count them as once.
``` sql
WITH call_history AS (
  SELECT
    policy_holder_id,
    call_received,
    EXTRACT(EPOCH FROM
    call_received - LAG(call_received) OVER( 
      PARTITION BY policy_holder_id
      ORDER BY call_received) 
    )/(60*60*24)  AS day_difference
  FROM callers
)
SELECT
  COUNT(DISTINCT policy_holder_id)
FROM call_history
WHERE day_difference <= 7
```

#### Patient Support Analysis (Part 4) _(DataLemur)_
UnitedHealth Group offers the Advocate4Me program, providing members with access to advocates who offer assistance and support for their healthcare needs, such as behavioural, clinical, well-being, health care financing, benefits, claims, and pharmacy-related inquiries.

To analyze the performance of the program, write a query to determine the month-over-month growth rate specifically for long-calls. A long-call is defined as any call lasting more than 5 minutes (300 seconds).

Output the year, month in numerical format and chronological order, along with the growth percentage rounded to 1 decimal place.
``` sql
WITH calls_count AS (
  SELECT 
    EXTRACT(YEAR FROM call_received) AS yr,
    EXTRACT(MONTH FROM call_received) AS mth,
    COUNT(case_id) AS cur_mth_calls,
    LAG(COUNT(case_id)) OVER(
      PARTITION BY EXTRACT(YEAR FROM call_received)
      ORDER BY EXTRACT(MONTH FROM call_received)
      ) AS prev_mth_calls
  FROM callers
  WHERE call_duration_secs > 300
  GROUP BY
    EXTRACT(YEAR FROM call_received),
    EXTRACT(MONTH FROM call_received)
)
SELECT
  yr,
  mth,
  ROUND(100.0 * 
  (cur_mth_calls - prev_mth_calls)/prev_mth_calls, 1) AS growth_pct
FROM calls_count
```

#### Repeated Payments _(DataLemur)_
Sometimes, payment transactions are repeated by accident; it could be due to user error, API failure or a retry error that causes a credit card to be charged twice.

Using the transactions table, identify any payments made at the same merchant with the same credit card for the same amount within 10 minutes of each other. Count such repeated payments.

Assumptions:

The first transaction of such payments should not be counted as a repeated payment. This means, if there are two transactions performed by a merchant with the same credit card and for the same amount within 10 minutes, there will only be 1 repeated payment.
``` sql
WITH trans_duplicates AS (
  SELECT
    merchant_id,
    EXTRACT(EPOCH FROM
    transaction_timestamp - LAG(transaction_timestamp) OVER(
      PARTITION BY merchant_id, credit_card_id, amount
      ORDER BY transaction_timestamp)
    ) / 60 AS minutes_diff
  FROM transactions
)
SELECT
  COUNT(merchant_id) AS payment_count
FROM trans_duplicates
WHERE minutes_diff <= 10
```

#### User's Third Transaction _(DataLemur)_
Assume you are given the table below on Uber transactions made by users. Write a query to obtain the third transaction of every user. Output the user id, spend and transaction date.
``` sql
WITH user_transactions AS (
SELECT
  user_id,
  spend,
  transaction_date,
  ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY transaction_date) AS transaction_order_num
FROM 
  transactions
)
SELECT
  user_id,
  spend,
  transaction_date
FROM 
  user_transactions
WHERE
  transaction_order_num = 3
```

#### Sending vs. Opening Snaps _(DataLemur)_
Assume you're given tables with information on Snapchat users, including their ages and time spent sending and opening snaps.
Write a query to obtain a breakdown of the time spent sending vs. opening snaps as a percentage of total time spent on these activities grouped by age group. Round the percentage to 2 decimal places in the output.
``` sql
SELECT 
  ag.age_bucket,
  ROUND(100.0 * SUM(CASE WHEN ac.activity_type = 'send' THEN ac.time_spent ELSE 0 END) / SUM(ac.time_spent), 2) AS send_timespent,
  ROUND(100.0 * SUM(CASE WHEN ac.activity_type = 'open' THEN ac.time_spent ELSE 0 END) / SUM(ac.time_spent), 2) AS open_timespent
FROM
  activities AS ac INNER JOIN age_breakdown AS ag USING(user_id)
WHERE
  ac.activity_type IN ('open', 'send') 
GROUP BY
  ag.age_bucket
```

#### Tweets' Rolling Averages _(DataLemur)_
Given a table of tweet data over a specified time period, calculate the 3-day rolling average of tweets for each user. Output the user ID, tweet date, and rolling averages rounded to 2 decimal places.
Notes:
A rolling average, also known as a moving average or running mean is a time-series technique that examines trends in data over a specified period of time.
In this case, we want to determine how the tweet count for each user changes over a 3-day period.
``` sql
SELECT
  user_id,
  tweet_date,
  ROUND(AVG(tweet_count) OVER (
          PARTITION BY user_id
          ORDER BY tweet_date 
          ROWS 2 PRECEDING)
    , 2) AS rolling_avg_3d
FROM tweets;
```

#### Highest-Grossing Items _(DataLemur)_
Assume you're given a table containing data on Amazon customers and their spending on products in different categorie, write a query to identify the top two highest-grossing products within each category in the year 2022. The output should include the category, product, and total spend.
``` sql
WITH sales AS (
SELECT
  category,
  product,
  SUM(spend) AS total_spend,
  ROW_NUMBER() OVER(PARTITION BY category ORDER BY SUM(spend) DESC) AS total_spend_rank
FROM 
  product_spend
WHERE
  date_part('year', transaction_date) = 2022
GROUP BY
  category,
  product
ORDER BY
  category )

SELECT
  category,
  product,
  total_spend
FROM
  sales
WHERE
  total_spend_rank IN (1, 2)
ORDER BY
  category,
  total_spend_rank
```

#### Top 5 Artists _(DataLemur)_
Assume there are three Spotify tables: artists, songs, and global_song_rank, which contain information about the artists, songs, and music charts, respectively.
Write a query to find the top 5 artists whose songs appear most frequently in the Top 10 of the global_song_rank table. Display the top 5 artist names in ascending order, along with their song appearance ranking.
Assumptions:
- If two or more artists have the same number of song appearances, they should be assigned the same ranking, and the rank numbers should be continuous (i.e. 1, 2, 2, 3, 4, 5).
- For instance, if both Ed Sheeran and Bad Bunny appear in the Top 10 five times, they should both be ranked 1st and the next artist should be ranked 2nd.
``` sql
WITH song_frq AS (
  SELECT
    song_id,
    COUNT(*) AS frq_at_top10
  FROM 
    global_song_rank
  WHERE
    rank <= 10
  GROUP BY
    song_id
),
artist_frq AS (
  SELECT 
    a.artist_name,
    SUM(sf.frq_at_top10) AS qty_at_top10
  FROM
    song_frq AS sf
      JOIN songs AS s USING(song_id)
      JOIN artists AS a ON s.artist_id = a.artist_id
  GROUP BY
    a.artist_name
),
artist_ranks AS (
  SELECT
    artist_name,
    DENSE_RANK() OVER(ORDER BY qty_at_top10 DESC) AS artist_rank
  FROM
    artist_frq
)
SELECT
  *
FROM
  artist_ranks
WHERE
  artist_rank <= 5
```

#### Supercloud Customer _(DataLemur)_
A Microsoft Azure Supercloud customer is a company which buys at least 1 product from each product category.
Write a query to report the company ID which is a Supercloud customer.
``` sql
SELECT 
  customer_id
FROM 
  customer_contracts JOIN Products USING(product_id)
GROUP BY
  customer_id
HAVING
  COUNT(DISTINCT product_category) = 
    (SELECT COUNT(DISTINCT product_category) FROM products)
```

#### Odd and Even Measurements _(DataLemur)_
Assume you're given a table with measurement values obtained from a Google sensor over multiple days with measurements taken multiple times within each day.
Write a query to calculate the sum of odd-numbered and even-numbered measurements separately for a particular day and display the results in two different columns. Refer to the Example Output below for the desired format.
Definition:
Within a day, measurements taken at 1st, 3rd, and 5th times are considered odd-numbered measurements, and measurements taken at 2nd, 4th, and 6th times are considered even-numbered measurements.
``` sql
WITH measurements_info AS (
  SELECT
    measurement_value AS value,
    measurement_time::DATE AS measurement_day,
    ROW_NUMBER() OVER(PARTITION BY measurement_time::DATE ORDER BY measurement_time) AS take_order 
  FROM 
    measurements
)

SELECT
  measurement_day,
  SUM(CASE WHEN take_order %2 != 0 THEN value ELSE 0 END) AS odd_sum,
  SUM(CASE WHEN take_order %2 = 0 THEN value ELSE 0 END) AS even_sum
FROM
  measurements_info
GROUP BY
  measurement_day
```

#### Histogram of Users and Purchases _(DataLemur)_
Assume you're given a table on Walmart user transactions. Based on their most recent transaction date, write a query that retrieve the users along with the number of products they bought.
Output the user's most recent transaction date, user ID, and the number of products, sorted in chronological order by the transaction date.
``` sql
WITH last_user_transactions AS (
  SELECT 
    product_id,
    user_id,
    transaction_date,
    FIRST_VALUE(transaction_date) OVER(PARTITION BY user_id ORDER BY transaction_date DESC) AS recent_payment_date
  FROM 
    user_transactions
)
SELECT
  recent_payment_date,
  user_id,
  COUNT(DISTINCT product_id) AS purchase_count
FROM
  last_user_transactions
WHERE
  transaction_date = recent_payment_date
GROUP BY
  recent_payment_date,
  user_id
ORDER BY
  recent_payment_date
```

#### Card Launch Success _(DataLemur)_
Your team at JPMorgan Chase is soon launching a new credit card. You are asked to estimate how many cards you'll issue in the first month.
Before you can answer this question, you want to first get some perspective on how well new credit card launches typically do in their first month.
Write a query that outputs the name of the credit card, and how many cards were issued in its launch month. The launch month is the earliest record in the monthly_cards_issued table for a given card. Order the results starting from the biggest issued amount.
``` sql
WITH card_launch AS (
  SELECT 
    *,
    MIN(issue_year) OVER(PARTITION BY card_name) AS launch_year
  FROM 
    monthly_cards_issued
)
SELECT 
  card_name,
  issued_amount
FROM card_launch
WHERE
  issue_year = launch_year
  AND issue_month = (
    SELECT MIN(issue_month) 
    FROM monthly_cards_issued AS m 
    WHERE 
      m.card_name = card_launch.card_name
      AND m.issue_year = card_launch.launch_year
  )
ORDER BY
  issued_amount DESC
```

#### International Call Percentage _(DataLemur)_
A phone call is considered an international call when the person calling is in a different country than the person receiving the call.
What percentage of phone calls are international? Round the result to 1 decimal.
Assumption:
- The caller_id in phone_info table refers to both the caller and receiver.
``` sql
SELECT
  ROUND(
    100.0 *
    SUM(CASE WHEN caller.country_id != receiver.country_id
          THEN 1 ELSE 0 END)
      /
    COUNT(*)
  , 1) AS international_calls_pct
FROM 
  phone_calls AS calls
    JOIN phone_info AS caller ON calls.caller_id = caller.caller_id
    JOIN phone_info AS receiver ON calls.receiver_id = receiver.caller_id
```

#### Spotify Streaming History _(DataLemur)_
You're given two tables containing data on Spotify users' streaming activity: `songs_history` which has historical streaming data, and `songs_weekly` which has data from the current week.

Write a query that outputs the user ID, song ID, and cumulative count of song plays up to August 4th, 2022, sorted in descending order.

Assume that there may be new users or songs in the `songs_weekly` table that are not present in the `songs_history` table.

Definitions:
 - `song_weeklytable` only contains data for the week of August 1st to August 7th, 2022.
 - `songs_history` table contains data up to July 31st, 2022. The query should include historical data from this table.

``` sql
WITH weekly_history_cte AS (
SELECT
  user_id,
  song_id,
  COUNT(listen_time) AS song_plays
FROM
  songs_weekly
WHERE DATE_TRUNC('day', listen_time) < '08/05/2022'
GROUP BY user_id, song_id)
SELECT
  COALESCE(sh.user_id, wh.user_id) AS user_id,
  COALESCE(sh.song_id, wh.song_id) AS song_id,
  COALESCE(sh.song_plays, 0) + COALESCE(wh.song_plays, 0) AS song_plays
FROM
  weekly_history_cte AS wh
FULL JOIN songs_history AS sh USING(user_id, song_id)
ORDER BY song_plays DESC
```

#### Mean, Median, Mode _(DataLemur)_
You're given a list of numbers representing the number of emails in the inbox of Microsoft Outlook users. Before the Product Management team can start developing features related to bulk-deleting email or achieving inbox zero, they simply want to find the mean, median, and mode for the emails.

Display the output of mean, median and mode (in this order), with the mean rounded to the nearest integer. It should be assumed that there are no ties for the mode.

``` sql
SELECT
  ROUND(AVG(email_count)) AS mean,
  PERCENTILE_CONT(0.5) WITHIN GROUP(ORDER BY email_count) AS median,
  MODE() WITHIN GROUP(ORDER BY email_count) AS mode
FROM inbox_stats
```

#### Pharmacy Analytics _(DataLemur)_
CVS Health is trying to better understand its pharmacy sales, and how well different drugs are selling.

Write a query to find the top 2 drugs sold, in terms of units sold, for each manufacturer. List your results in alphabetical order by manufacturer.

``` sql
WITH sales_cte AS (
SELECT
  manufacturer,
  drug,
  RANK() OVER(PARTITION BY manufacturer ORDER BY units_sold DESC) AS rnk
FROM pharmacy_sales)
SELECT
  manufacturer,
  drug AS top_drugs
FROM sales_cte
WHERE rnk <= 2
ORDER BY manufacturer
```

#### Fill Missing Client Data _(DataLemur)_
When accessing Accenture's retailer client's database, you observe that the category column in products table contains null values.

Write a query that returns the updated product table with all the category values filled in, taking into consideration the assumption that the first product in each category will always have a defined category value.

Assumptions:
 - Each category is expected to be listed only once in the column and products within the same category should be grouped together based on sequential product IDs.
 - The first product in each category will always have a defined category value.
    * For instance, the category for product ID 1 is 'Shoes', then the subsequent product IDs 2 and 3 will be categorised as 'Shoes'.
    * Similarly, product ID 4 is 'Jeans', then the following product ID 5 is categorised as 'Jeans' category, and so forth.

``` sql
WITH cat_num_cte AS (
SELECT
  product_id,
  category,
  name,
  COUNT(category) OVER(ORDER BY product_id) AS cat_num
FROM products)
SELECT
  product_id,
  COALESCE(
    category, 
    MAX(category) OVER(PARTITION BY cat_num)
  ) AS category,
  name
FROM cat_num_cte
```

#### Booking Referral Source _(DataLemur)_
The Airbnb marketing analytics team is trying to understand what are the most common marketing channels that lead users to book their first rental on Airbnb.

Write a query to find the top marketing channel and percentage of first rental bookings from the aforementioned marketing channel. Round the percentage to the closest integer. Assume there are no ties.

Marketing channel with null values should be incorporated in the percentage of first bookings calculation, but the top channel should not be a null value. Meaning, we cannot have null as the top marketing channel.

``` sql
WITH first_bookings_cte AS (
SELECT
  *,
  ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY booking_date) AS booking_no
FROM
  bookings
JOIN booking_attribution USING(booking_id))
SELECT
  channel,
  ROUND(100.0 * COUNT(*) / SUM(COUNT(*)) OVER()) AS first_booking_pct
FROM first_bookings_cte
WHERE booking_no = 1
GROUP BY channel
ORDER BY COUNT(channel) DESC
LIMIT 1
```

#### User Shopping Sprees _(DataLemur)_
In an effort to identify high-value customers, Amazon asked for your help to obtain data about users who go on shopping sprees. A shopping spree occurs when a user makes purchases on 3 or more consecutive days.

List the user IDs who have gone on at least 1 shopping spree in ascending order

``` sql
SELECT
  t1.user_id
FROM
  transactions AS t1
JOIN transactions AS t2 
  ON t1.user_id = t2.user_id
     AND t1.transaction_date = t2.transaction_date - INTERVAL '1 day'
JOIN transactions AS t3
  ON t1.user_id = t3.user_id
     AND t1.transaction_date = t3.transaction_date - INTERVAL '2 days'
ORDER BY t1.user_id
```

#### 2nd Ride Delay _(DataLemur)_
As a data analyst at Uber, it's your job to report the latest metrics for specific groups of Uber users. Some riders create their Uber account the same day they book their first ride; the rider engagement team calls them "in-the-moment" users.

Uber wants to know the average delay between the day of user sign-up and the day of their 2nd ride. Write a query to pull the average 2nd ride delay for "in-the-moment" Uber users. Round the answer to 2-decimal places.

Solution 1 - using `ARRAY_AGG` function
``` sql
SELECT
  ROUND(AVG(second_ride_delay), 2) AS average_delay
FROM
(
  SELECT
    CAST((ARRAY_AGG(ride_date ORDER BY ride_date))[2] AS date) - registration_date AS second_ride_delay
  FROM
    rides
  JOIN users USING(user_id)
  GROUP BY
    rides.user_id,
    registration_date
  HAVING 
    COUNT(ride_id) > 1
    AND MIN(ride_date) = registration_date
) AS in_the_moment_rides
```

Solution 2 - using `WINDOW` functions
``` sql
WITH ordered_rides AS (
SELECT
  user_id,
  ride_id,
  registration_date,
  ride_date,
  MIN(ride_date) OVER(PARTITION BY user_id ORDER BY ride_date) AS first_ride,
  row_number() OVER(PARTITION BY user_id ORDER BY ride_date) AS ride_order
FROM
  rides
JOIN users USING(user_id))
SELECT
  ROUND(AVG(ride_date - registration_date), 2) AS average_delay
FROM ordered_rides
WHERE 
  ride_order = 2
  AND first_ride = registration_date
```

#### LinkedIn Power Creators (Part 2) _(DataLemur)_
The LinkedIn Creator team is looking for power creators who use their personal profile as a company or influencer page. This means that if someone's Linkedin page has more followers than all the company they work for, we can safely assume that person is a Power Creator. Keep in mind that if a person works at multiple companies, we should take into account the company with the most followers.

Write a query to return the IDs of these LinkedIn power creators in ascending order.

Assumptions:
* A person can work at multiple companies.
* In the case of multiple companies, use the one with largest follower base.

Solution 1 - using WINDOW functions
``` sql
WITH followers_cte AS (
SELECT
  pp.profile_id,
  pp.followers AS profile_followers,
  ec.company_id,
  cp.followers AS company_followers,
  ROW_NUMBER() OVER(PARTITION BY profile_id ORDER BY cp.followers DESC) AS rnk
FROM
  personal_profiles AS pp
JOIN employee_company AS ec ON pp.profile_id = ec.personal_profile_id
JOIN company_pages AS cp ON cp.company_id = ec.company_id)
SELECT
  profile_id
FROM followers_cte
WHERE
  rnk = 1
  AND profile_followers > company_followers
ORDER BY profile_id
```

Solution 2 - using GROUP BY
``` sql
SELECT
  pp.profile_id
FROM
  personal_profiles pp
JOIN employee_company ec ON ec.personal_profile_id = pp.profile_id
JOIN company_pages cp ON cp.company_id = ec.company_id
GROUP BY pp.profile_id, pp.followers
HAVING pp.followers > MAX(cp.followers)
ORDER BY pp.profile_id
```

#### Unique Money Transfer Relationships _(DataLemur)_
You are given a table of PayPal payments showing the payer, the recipient, and the amount paid. A two-way unique relationship is established when two people send money back and forth. Write a query to find the number of two-way unique relationships in this data.

Assumption: A payer can send money to the same recipient multiple times.

``` sql
SELECT
  COUNT(payer_id) / 2 AS unique_relationships
FROM
  (SELECT payer_id, recipient_id FROM payments
   INTERSECT
   SELECT recipient_id, payer_id FROM payments) AS relationships
```

#### User Session Activity _(DataLemur)_
Assume you are given the table containing Twitter user session activities.

Write a query that ranks users according to their total session durations (in minutes) in descending order for each session type between the start date (2022-01-01) and the end date (2022-02-01).

Output the user ID, session type, and the ranking of the total session duration.

``` sql
SELECT
  user_id,
  session_type,
  RANK() OVER(PARTITION BY session_type ORDER BY SUM(duration) DESC) AS ranking
FROM
  sessions
WHERE
  start_date >= '2022-01-01' 
  AND start_date <= '2022-02-01'
GROUP BY
  user_id,
  session_type
```

#### Email Table Transformation _(DataLemur)_
Each Facebook user can designate a personal email address, a business email address, and a recovery email address.

Unfortunately, the table is currently in the wrong format, so you need to transform its structure to show the following columns (see example output): user id, personal email, business email, and recovery email. Sort your answer by user id in ascending order.

``` sql
SELECT
  user_id,
  MAX(CASE WHEN email_type = 'personal' THEN email END) AS personal,
  MAX(CASE WHEN email_type = 'business' THEN email END) AS business,
  MAX(CASE WHEN email_type = 'recovery' THEN email END) AS recovery
FROM users
GROUP BY user_id
ORDER BY user_id
```

#### Photoshop Revenue Analysis _(DataLemur)_
For every customer that bought Photoshop, return a list of the customers, and the total spent on all the products except for Photoshop products.

Sort your answer by customer ids in ascending order.

``` sql
SELECT
  customer_id,
  SUM(revenue) - SUM(CASE WHEN product = 'Photoshop' THEN revenue ELSE NULL END) AS revenue
FROM
  adobe_transactions
GROUP BY customer_id
HAVING SUM(revenue) - SUM(CASE WHEN product = 'Photoshop' THEN revenue ELSE NULL END) IS NOT NULL
ORDER BY customer_id
```

#### Sales Team Compensation _(DataLemur)_
As the Sales Operations Analyst at Oracle, you have been tasked with assisting the VP of Sales in determining the final compensation earned by each salesperson for the year. The compensation structure includes a fixed base salary, a commission based on total deals, and potential accelerators for exceeding their quota.

Each salesperson earns a fixed base salary and a percentage of commission on their total deals. Also, if they beat their quota, any sales after that receive an accelerator, which is just a higher commission rate applied to their commissions after they hit the quota.

Write a query that calculates the total compensation earned by each salesperson. The output should include the employee ID and their corresponding total compensation, sorted in descending order. In the case of ties, the employee IDs should be sorted in ascending order.

Assumptions:
* A salesperson is considered to have hit their target (quota) if their total deals meet or exceed the assigned quota.
* If a salesperson does not meet the target, their compensation package consists of the fixed base salary and a commission based on the total deals.
* If a salesperson meets the target, their compensation package includes
   * The fixed base salary,
   * A commission on target (quota), and
   * An additional commission, including any accelerator on the remaining balance of the total deals (total deals - quota). The accelerator represents a higher commission rate for sales made beyond the quota.

``` sql
SELECT
  employee_id,
  CASE
    WHEN SUM(deal_size) < quota 
      THEN base + commission * SUM(deal_size)
      ELSE base + commission * quota + commission * (SUM(deal_size) - quota) * accelerator
    END AS total_compensation
FROM 
  employee_contract
JOIN deals USING(employee_id)
GROUP BY
  employee_id,
  base,
  quota,
  accelerator,
  commission
ORDER BY
  total_compensation DESC,
  employee_id
```

#### Average Deal Size (Part 2)  _(DataLemur)_
Assuming Salesforce operates on a per user (per seat) pricing model, we have a table containing contracts data.

Write a query to calculate the average annual revenue per Salesforce customer in three market segments: SMB, Mid-Market, and Enterprise. Each customer is represented by a single contract. Format the output to match the structure shown in the Example Output section below.

Assumptions:
* Yearly seat cost refers to the cost per seat.
* Each customer is represented by one contract.
* The market segments are categorized as:
   * SMB (less than 100 employees)
   * Mid-Market (100 to 999 employees)
   * Enterprise (1000 employees or more)
* The terms "average deal size" and "average revenue" refer to the same concept which is the average annual revenue generated per customer in each market segment.

``` sql
WITH customer_segments AS (
  SELECT
    *,
    CASE
      WHEN employee_count < 100 THEN 'SMB'
      WHEN employee_count <= 999 THEN 'Mid-Market'
      ELSE 'Enterprise'
    END AS segment
  FROM
    customers
  LEFT JOIN contracts USING(customer_id)
),
segment_avg_revenue AS (
  SELECT
    segment,
    SUM(num_seats * yearly_seat_cost) 
        / COUNT(DISTINCT customer_id) AS avg_revenue
  FROM customer_segments
  GROUP BY segment
)
SELECT
  (SELECT avg_revenue FROM segment_avg_revenue WHERE segment = 'SMB') AS smb_avg_revenue,
  (SELECT avg_revenue FROM segment_avg_revenue WHERE segment = 'Mid-Market') AS mid_avg_revenue,
  (SELECT avg_revenue FROM segment_avg_revenue WHERE segment = 'Enterprise') AS enterprise_avg_revenue
```

#### Repeat Purchases on Multiple Days _(DataLemur)_
Assume you are given the table below containing information on user purchases. Write a query to obtain the number of users who purchased the same product on two or more different days. Output the number of unique users.

``` sql
SELECT COUNT(user_id) AS repeat_purchasers
FROM (
  SELECT
    user_id
  FROM purchases
  GROUP BY user_id
  HAVING COUNT(DISTINCT purchase_date::DATE) > 1) t
```

#### Compensation Outliers _(DataLemur)_
Your team at Accenture is helping a Fortune 500 client revamp their compensation and benefits program. The first step in this analysis is to manually review employees who are potentially overpaid or underpaid.

An employee is considered to be potentially overpaid if they earn more than *2 times the average salary* for people with the same title. Similarly, an employee might be underpaid if they earn less than *half of the average* for their title. We'll refer to employees who are both underpaid and overpaid as compensation outliers for the purposes of this problem.

Write a query that shows the following data for each compensation outlier: employee ID, salary, and whether they are potentially overpaid or potentially underpaid.

``` sql
WITH average_title_salary AS (
SELECT
  *,
  CASE
    WHEN salary > 2 * AVG(salary) OVER(PARTITION BY title)
      THEN 'Overpaid'
    WHEN salary < 0.5 * AVG(salary) OVER(PARTITION BY title)
      THEN 'Underpaid'
  END AS status
FROM employee_pay)
SELECT
  employee_id,
  salary,
  status
FROM average_title_salary
WHERE status IS NOT NULL
```

#### Marketing Touch Streak _(DataLemur)_
As a Data Analyst on Snowflake's Marketing Analytics team, your objective is to analyze customer relationship management (CRM) data and identify contacts that satisfy two conditions:
* Contacts who had a marketing touch for three or more consecutive weeks.
* Contacts who had at least one marketing touch of the type 'trial_request'.

Marketing touches, also known as touch points, represent the interactions or points of contact between a brand and its customers.

Your goal is to generate a list of email addresses for these contacts.

``` sql
WITH weekly_stats AS (
  SELECT
    *,
    DATE_TRUNC('week', event_date) AS event_week,
    LAG(DATE_TRUNC('week', event_date)) OVER(PARTITION BY contact_id ORDER BY event_date) AS lag_event_week,
    LEAD(DATE_TRUNC('week', event_date)) OVER(PARTITION BY contact_id ORDER BY event_date) AS lead_event_week
  FROM marketing_touches
  JOIN crm_contacts USING(contact_id)
  WHERE
    contact_id IN (SELECT contact_id FROM marketing_touches 
      WHERE event_type = 'trial_request')
)
SELECT
  DISTINCT email
FROM weekly_stats
WHERE
  lag_event_week = event_week - INTERVAL '1 week'
  AND lead_event_week = event_week + INTERVAL '1 week'
```

#### Consecutive Filing Years _(DataLemur)_
Intuit, a company known for its tax filing products like TurboTax and QuickBooks, offers multiple versions of these products.

Write a query that identifies the user IDs of individuals who have filed their taxes using any version of TurboTax for three or more consecutive years. Each user is allowed to file taxes once a year using a specific product. Display the output in the ascending order of user IDs.

``` sql
WITH annual_stats AS (
  SELECT
    user_id,
    filing_date,
    SPLIT_PART(product, ' ', 1) AS product_name,
    EXTRACT(year FROM filing_date) AS filing_year,
    LAG(EXTRACT(year FROM filing_date)) OVER(PARTITION BY user_id ORDER BY filing_date) AS lag_filing_year,
    LEAD(EXTRACT(year FROM filing_date)) OVER(PARTITION BY user_id ORDER BY filing_date) AS lead_filing_year
  FROM filed_taxes
  WHERE SPLIT_PART(product, ' ', 1) = 'TurboTax'
)
SELECT 
  DISTINCT user_id
FROM annual_stats
WHERE
  lag_filing_year = filing_year - 1
  AND lead_filing_year = filing_year + 1

```

#### Average Vacant Days _(DataLemur)_
The strategy team in Airbnb is trying to analyze the impact of Covid-19 during 2021. To do so, they need you to write a query that outputs the average vacant days across the AirBnbs in 2021. Some properties have gone out of business, so you should only analyze rentals that are currently active. Round the results to a whole number.

Assumptions:
* `is_active` field equals to 1 when the property is active, and 0 otherwise.
* In cases where the check-in or check-out date is in another year other than 2021, limit the calculation to the beginning or end of the year 2021 respectively.
* Listing can be active even if there are no bookings throughout the year.

``` sql
WITH vacant_days_cte AS (
  SELECT
    listing_id,
    365 - COALESCE(
      SUM(
        CASE WHEN checkout_date > '12/31/2021' THEN '12/31/2021'
          ELSE checkout_date END
        -
        CASE WHEN checkin_date < '01/01/2021' THEN '01/01/2021' 
          ELSE checkin_date END)
      ,0 ) AS total_vacant_days
  FROM
    listings
  LEFT JOIN bookings USING(listing_id)
  WHERE
    is_active = 1
    AND (EXTRACT(YEAR FROM checkin_date) = 2021 
         OR EXTRACT(YEAR FROM checkout_date) = 2021)
    OR checkin_date IS NULL
  GROUP BY listing_id
)
SELECT ROUND(AVG(total_vacant_days)) AS avg_vacant_days
FROM vacant_days_cte
```

#### Same Week Purchases _(DataLemur)_
You are given the two tables containing information on Etsy’s user signups and purchases. Write a query to obtain the percentage of users who signed up and made a purchase within 7 days of signing up. The result should be rounded to the nearest 2 decimal places.

Assumptions:
* Signups who didn't buy any products yet should also count as part of the percentage of users who signed up and made a purchase within 7 days of signing up
* If the signup date is on 06/21/2022 and the purchase date on 06/26/2022, then the user makes up part of the percentage of users who signed up and purchased within the 7 days of signing up.

``` sql
SELECT
  ROUND(
    100.0 * COUNT(DISTINCT up.user_id) 
          / COUNT(DISTINCT s.user_id)
  , 2) AS single_purchase_pct
FROM
  signups AS s
LEFT JOIN user_purchases AS up USING(user_id)
WHERE
  purchase_date IS NULL
  OR 
  purchase_date BETWEEN signup_date AND signup_date + INTERVAL '7 days'
```

#### Follow-Up Airpod Percentage _(DataLemur)_
The Apple retention team needs your help to investigate buying patterns. Write a query to determine the percentage of buyers who bought AirPods directly after they bought iPhones. Round your answer to a percentage (i.e. 20 for 20%, 50 for 50) with no decimals.

Clarifications:
* The users were interested in buying iPhones and then AirPods, with *no intermediate purchases* in between.
* Users who buy iPhones and AirPods at the same time, with the iPhone logged first, can still be counted.

``` sql
WITH lead_products AS (
  SELECT
    customer_id,
    product_name,
    LEAD(product_name) OVER(PARTITION BY customer_id ORDER BY transaction_id) AS next_product
  FROM transactions
)
SELECT 
  ROUND(
    100.0 *
    COUNT(DISTINCT customer_id)
    /
    (SELECT COUNT(DISTINCT customer_id) FROM transactions)
  ) AS follow_up_percentage
FROM lead_products
WHERE
  product_name = 'iPhone'
  AND next_product = 'AirPods'
```

#### User Concurrent Sessions _(DataLemur)_
Assume you're given a table containing information about user sessions, including the start and end times of each session. Write a query to retrieve the user session(s) that occur concurrently with the other user sessions.

Output the session ID and the number of concurrent user sessions, sorted in descending order.

Assumptions:
* Concurrent sessions are defined as sessions that overlap with each other. For instance, if session 1 starts before session 2, session 2's start time should fall either before or after session 1's end time.
* Sessions with identical start and end times should not be considered concurrent sessions.

``` sql
SELECT
  s1.session_id AS session_id,
  COUNT(s2.session_id) AS concurrent_sessions
FROM sessions s1
JOIN sessions s2
  ON s1.session_id <> s2.session_id
  AND 
    (
      (s2.start_time < s1.start_time AND s2.end_time > s1.start_time)
      OR
      (s2.start_time > s1.start_time AND s2.end_time < s1.end_time)
      OR
      (s2.start_time < s1.end_time AND s2.end_time > s1.end_time)
    )
GROUP BY s1.session_id
ORDER BY concurrent_sessions DESC
```

#### Monthly Merchant Balance _(DataLemur)_
Say you have access to all the transactions for a given merchant account. Write a query to print the cumulative balance of the merchant account at the end of each day, with the total balance reset back to zero at the end of the month. Output the transaction date and cumulative balance.

``` sql
WITH balance_cte AS (
  SELECT
    DATE_TRUNC('month', transaction_date) AS month,
    DATE_TRUNC('day', transaction_date) AS day,
    SUM(
      CASE 
        WHEN type = 'deposit' THEN amount
        WHEN type = 'withdrawal' THEN -amount
      END) AS balance
  FROM transactions
  GROUP BY
    DATE_TRUNC('month', transaction_date),
    DATE_TRUNC('day', transaction_date)
)
SELECT
  day,
  SUM(balance) OVER(PARTITION BY month ORDER BY day) AS c
FROM balance_cte
ORDER BY day
```

#### Bad Delivery Rate _(DataLemur)_
The Growth Team at DoorDash wants to ensure that new users, who make orders within their first 14 days on the platform, have a positive experience. However, they have noticed several issues with deliveries that result in a bad experience.

These issues include:
* Orders being completed incorrectly, with missing items or wrong orders.
* Orders not being received due to incorrect addresses or drop-off spots.
* Orders being delivered late, with the actual delivery time being 30 minutes later than the order placement time. Note that the `estimated_delivery_timestamp` is automatically set to 30 minutes after the `order_timestamp`.

Write a query that calculates the bad experience rate for new users who signed up in June 2022 during their first 14 days on the platform. The output should include the percentage of bad experiences, rounded to 2 decimal places.

``` sql
SELECT
  ROUND( 100.0 *
    COUNT(
      CASE 
        WHEN status IN ('completed incorrectly', 'never received')
          OR actual_delivery_timestamp > estimated_delivery_timestamp
        THEN order_id ELSE NULL END) 
      /
    COUNT(order_id),
  2) AS bad_experience_pct
FROM
  orders o  
JOIN customers c USING(customer_id)
JOIN trips t USING(trip_id)
WHERE
  DATE_TRUNC('month', signup_timestamp) = '06/01/2022'
  AND order_timestamp <= signup_timestamp + INTERVAL '14 days'
```

#### Page Recommendation _(DataLemur)_
Write a query to recommend a page to a user. A recommendation is based on a page liked by user friends. Assume you have two tables: a two-column table of users and their friends, and a two-column table of users and the pages they liked.

Assumptions:
* Only recommend the top page to the user, and do not recommend pages that were already liked by the user.
* Top page is defined as the page with the highest number of followers.

Output the user id and page recommended. Order the result in ascending order by user id.

``` sql
with friends as (
  select
    user_id, friend_id
  from friendship
  union 
  select
    friend_id, user_id
  from friendship
),
recommendations as (
  select 
    f.user_id,
    p.page_id as friend_page,
    COUNT(p.page_id) as friend_page_likes,
    RANK() over(PARTITION BY f.user_id order by COUNT(p.page_id) desc) AS rank
  from 
    friends f
  join page_following p on f.friend_id = p.user_id
  where p.page_id not in (select page_id from page_following pf where pf.user_id = f.user_id)
  group by f.user_id, p.page_id
)
select 
  user_id,
  friend_page as page_recommended
from recommendations
where rank = 1
order by user_id
```

#### Reactivated Users  _(DataLemur)_
Imagine you're provided with a table containing information about user logins on Facebook in 2022. Write a query that determines the number of reactivated users for a given month. Reactivated users are those who were inactive the previous month but logged in during the current month.

Output the month in numerical format along with the count of reactivated users.

Here's some important assumptions to consider:
* The `user_logins` table only contains data for the year 2022 and there are no missing dates within that period.
* For instance, if a user whose first login date is on 3 March 2022, we assume that they had previously logged in during the year 2021. Although the data for their previous logins is not present in the `user_logins` table, we consider these users as reactivated users.

``` sql
SELECT
  EXTRACT(MONTH FROM login_date) AS mth,
  COUNT(DISTINCT user_id)
FROM user_logins ul1
WHERE NOT EXISTS
  (
   SELECT 1
   FROM user_logins ul2
   WHERE ul2.user_id = ul1.user_id
   AND EXTRACT(MONTH FROM ul1.login_date)
    = EXTRACT(MONTH FROM ul2.login_date + INTERVAL '1 month')
  )
GROUP BY EXTRACT(MONTH FROM login_date)
ORDER BY mth
```

#### ... _(DataLemur)_
...

``` sql
...
```

#### ... _(DataLemur)_
...

``` sql
...
```

#### ... _(DataLemur)_
...

``` sql
...
```

#### ... _(DataLemur)_
...

``` sql
...
```

#### ... _(DataLemur)_
...

``` sql
...
```

#### Google Maps Flagged UGC _(DataLemur)_
As a Data Analyst on the Google Maps User Generated Content team, you and your Product Manager are investigating user-generated content (UGC) – photos and reviews that independent users upload to Google Maps.

Write a query to determine which type of place (`place_category`) attracts the most UGC tagged as "off-topic". In the case of a tie, show the output in ascending order of `place_category`.

``` sql
WITH cte AS (
SELECT
  place_category,
  COUNT(content_id) AS tag_qty
FROM
  place_info
JOIN maps_ugc_review USING(place_id)
WHERE content_tag = 'Off-topic'
GROUP BY place_category)
SELECT
  place_category
FROM cte
WHERE tag_qty = (SELECT MAX(tag_qty) FROM cte)
ORDER BY
  tag_qty DESC, place_category
```

#### Page With No Likes _(DataLemur)_
Assume you're given two tables containing data about Facebook Pages and their respective likes (as in "Like a Facebook Page").
Write a query to return the IDs of the Facebook pages that have zero likes. The output should be sorted in ascending order based on the page IDs.

``` sql
SELECT
  page_id
FROM 
  pages 
WHERE
  NOT EXISTS (
    SELECT page_id 
    FROM page_likes
    WHERE pages.page_id = page_likes.page_id
  )
```

#### Histogram of Tweets _(DataLemur)_
Assume you're given a table Twitter tweet data, write a query to obtain a histogram of tweets posted per user in 2022. Output the tweet count per user as the bucket and the number of Twitter users who fall into that bucket.
In other words, group the users by the number of tweets they posted in 2022 and count the number of users in each group.
``` sql
WITH tweets_num_by_user AS 
(SELECT 
  user_id,
  COUNT(tweet_id) AS tweet_count
FROM 
  tweets
WHERE
  tweet_date BETWEEN '01/01/2022' AND '12/31/2022'
GROUP BY
  user_id)

SELECT
  tweet_count AS tweet_bucket,
  COUNT(user_id) AS users_num
FROM 
  tweets_num_by_user
GROUP BY
  tweet_count
ORDER BY
  tweet_count
```

#### Laptop vs. Mobile Viewership _(DataLemur)_
Assume you're given the table on user viewership categorised by device type where the three types are laptop, tablet, and phone.
Write a query that calculates the total viewership for laptops and mobile devices where mobile is defined as the sum of tablet and phone viewership. Output the total viewership for laptops as *laptop_reviews* and the total viewership for mobile devices as *mobile_views*.
``` sql
SELECT 
  SUM(CASE WHEN device_type = 'laptop' THEN 1 ELSE 0 END) AS laptop_views,
  SUM(CASE WHEN device_type IN('phone', 'tablet') THEN 1 ELSE 0 END) AS mobile_views
FROM 
  viewership 
```

#### Data Science Skills _(DataLemur)_
Given a table of candidates and their skills, you're tasked with finding the candidates best suited for an open Data Science job. You want to find candidates who are proficient in Python, Tableau, and PostgreSQL.
Write a query to list the candidates who possess all of the required skills for the job. Sort the output by candidate ID in ascending order.
``` sql
SELECT 
  candidate_id
FROM 
  candidates
WHERE
  skill IN ('Python', 'Tableau', 'PostgreSQL')
GROUP BY
  candidate_id
HAVING
  COUNT(skill) = 3
```

#### Average Post Hiatus (Part 1) _(DataLemur)_
Given a table of Facebook posts, for each user who posted at least twice in 2021, write a query to find the number of days between each user’s first post of the year and last post of the year in the year 2021. Output the user and number of the days between each user's first and last post.
``` sql
SELECT 
  user_id,
  DATE_PART('day', MAX(post_date) - MIN(post_date)) AS days_between
FROM 
  posts
WHERE
  DATE_PART('year', post_date::DATE) = 2021
GROUP BY
  user_id
HAVING
  COUNT(post_id) > 1
```

#### Teams Power Users _(DataLemur)_
Write a query to identify the top 2 Power Users who sent the highest number of messages on Microsoft Teams in August 2022. Display the IDs of these 2 users along with the total number of messages they sent. Output the results in descending order based on the count of the messages.
``` sql
SELECT 
  sender_id,
  COUNT(message_id) AS message_count
FROM 
  messages
WHERE
  sent_date BETWEEN '08/01/2022' AND '08/31/2022'
GROUP BY
  sender_id
ORDER BY
  message_count DESC
LIMIT 2
```

#### Duplicate Job Listings _(DataLemur)_
Assume you're given a table containing job postings from various companies on the LinkedIn platform. Write a query to retrieve the count of companies that have posted duplicate job listings.
Definition:
Duplicate job listings are defined as two job listings within the same company that share identical titles and descriptions.
``` sql
SELECT
  COUNT(*) AS duplicate_companies
FROM
  (SELECT
    company_id,
    title,
    description,
    COUNT(job_id)
  FROM 
    job_listings
  GROUP BY
    1,2,3
  HAVING
    COUNT(job_id) > 1) t
```

#### Average Review Ratings _(DataLemur)_
Given the reviews table, write a query to retrieve the average star rating for each product, grouped by month. The output should display the month as a numerical value, product ID, and average star rating rounded to two decimal places. Sort the output first by month and then by product ID.
``` sql
SELECT
  DATE_PART('month', submit_date) AS mth,
  product_id AS product,
  ROUND(AVG(stars), 2) AS avg_stars
FROM 
  reviews
GROUP BY
  DATE_PART('month', submit_date), 
  product_id
ORDER BY
  mth, product
```

#### App Click-through Rate (CTR) _(DataLemur)_
Assume you have an events table on Facebook app analytics. Write a query to calculate the click-through rate (CTR) for the app in 2022 and round the results to 2 decimal places.
``` sql
SELECT
  app_id,
  ROUND(100.0 * SUM(CASE WHEN event_type = 'click' THEN 1 ELSE 0 END)
  / SUM(CASE WHEN event_type = 'impression' THEN 1 ELSE 0 END), 2) AS ctr
FROM 
  events
WHERE
  EXTRACT(YEAR FROM timestamp) = 2022
GROUP BY
  app_id
```

#### Second Day Confirmation _(DataLemur)_
Assume you're given tables with information about TikTok user sign-ups and confirmations through email and text. New users on TikTok sign up using their email addresses, and upon sign-up, each user receives a text message confirmation to activate their account.
Write a query to display the user IDs of those who did not confirm their sign-up on the first day, but confirmed on the second day.
Definition: action_date refers to the date when users activated their accounts and confirmed their sign-up through text messages.
``` sql
SELECT
  DISTINCT user_id
FROM 
  emails 
JOIN texts USING(email_id)
WHERE
  signup_action = 'Confirmed'
  AND
  action_date = signup_date + INTERVAL '1 day'
```

#### Patient Support Analysis _(DataLemur)_
UnitedHealth has a program called Advocate4Me, which allows members to call an advocate and receive support for their health care needs – whether that's behavioural, clinical, well-being, health care financing, benefits, claims or pharmacy help.
Write a query to find how many UHG members made 3 or more calls. _case_id_ column uniquely identifies each call made.
``` sql
SELECT
  COUNT(policy_holder_id) AS member_count
FROM
  (SELECT 
    policy_holder_id,
    COUNT(case_id)
  FROM callers
  GROUP BY policy_holder_id
  HAVING COUNT(case_id) >= 3) AS call_records
```

#### Patient Support Analysis (Part 2) _(DataLemur)_
UnitedHealth Group has a program called Advocate4Me, which allows members to call an advocate and receive support for their health care needs – whether that's behavioural, clinical, well-being, health care financing, benefits, claims or pharmacy help.
Calls to the Advocate4Me call centre are categorised, but sometimes they can't fit neatly into a category. These uncategorised calls are labelled “n/a”, or are just empty (when a support agent enters nothing into the category field).
Write a query to find the percentage of calls that cannot be categorised. Round your answer to 1 decimal place.
``` sql
SELECT
  ROUND (100.0 *
    COUNT(CASE WHEN (call_category IS NULL OR call_category = 'n/a') THEN case_id END) 
    /
    COUNT(case_id)
  , 1) AS call_percentage
FROM
  callers
```

#### Final Account Balance _(DataLemur)_
Given a table containing information about bank deposits and withdrawals made using Paypal, write a query to retrieve the final account balance for each account, taking into account all the transactions recorded in the table with the assumption that there are no missing transactions.account.
``` sql
SELECT
  account_id,
  SUM(CASE WHEN transaction_type='Deposit' THEN amount END) -
  SUM(CASE WHEN transaction_type='Withdrawal' then amount END) AS final_balance
FROM
  transactions
GROUP BY
  account_id
```

#### QuickBooks vs TurboTax _(DataLemur)_
Intuit provides a range of tax filing products, including TurboTax and QuickBooks, available in various versions.
Write a query to determine the total number of tax filings made using TurboTax and QuickBooks. Each user can file taxes once a year using only one product.

``` sql
SELECT
  SUM(CASE WHEN product LIKE 'TurboTax%' THEN 1 ELSE 0 END) AS turbotax_total,
  SUM(CASE WHEN product LIKE 'QuickBooks%' THEN 1 ELSE 0 END) AS quickbooks_total
FROM
  filed_taxes
```

#### ApplePay Volume _(DataLemur)_
Visa is analysing its partnership with ApplyPay. Calculate the total transaction volume for each merchant where the transaction was performed via ApplePay.
Output the merchant ID and the total transactions. For merchants with no ApplePay transactions, output their total transaction volume as 0. Display the result in descending order of the transaction volume.

``` sql
SELECT
  merchant_id,
  SUM(CASE WHEN LOWER(payment_method) = 'apple pay' 
    THEN transaction_amount ELSE 0 END) AS total_transaction
FROM transactions
GROUP BY merchant_id
ORDER BY total_transaction DESC
```

#### Subject Matter Experts _(DataLemur)_
You are tasked with identifying Subject Matter Experts (SMEs) at Accenture based on their work experience in specific domains. An employee qualifies as an SME if they meet either of the following criteria:

 - They have 8 or more years of work experience in a single domain.
 - They have 12 or more years of work experience across two different domains.

Write a query to return the employee IDs of all the subject matter experts at Accenture.

``` sql
SELECT 
  employee_id
FROM
  employee_expertise
GROUP BY employee_id
HAVING
  SUM(years_of_experience) >= 8 AND COUNT(DISTINCT domain) = 1
  OR
  SUM(years_of_experience) >= 12 AND COUNT(DISTINCT domain) = 2
```

#### Highest Number of Products _(DataLemur)_
Assume that you are given the table below containing information on various orders made by eBay customers. Write a query to obtain the user IDs and number of products purchased by the top 3 customers; these customers must have spent at least $1,000 in total.

Output the user id and number of products in descending order. To break ties (i.e., if 2 customers both bought 10 products), the user who spent more should take precedence.

``` sql
SELECT
  user_id,
  COUNT(product_id) AS product_num
FROM
  user_transactions
GROUP BY user_id
HAVING SUM(spend) >= 1000
ORDER BY
  product_num DESC,
  SUM(spend) DESC
LIMIT 3
```

#### Who Made Quota? _(DataLemur)_
As a data analyst on the Oracle Sales Operations team, you are given a list of salespeople’s deals, and the annual quota they need to hit.

Write a query that outputs each employee id and whether they hit the quota or not ('yes' or 'no'). Order the results by employee id in ascending order.

Definitions:
 - `deal_size`: Deals acquired by a salesperson in the year. Each salesperson may have more than 1 deal.
 - `quota`: Total annual quota for each salesperson.

``` sql
SELECT
  d.employee_id,
  CASE WHEN SUM(deal_size) >= quota THEN 'yes' ELSE 'no' END AS made_quota
FROM
  deals AS d   
JOIN sales_quotas AS s USING(employee_id)
GROUP BY
  d.employee_id,
  quota
ORDER BY
  d.employee_id
```

#### Title _(DataLemur)_
Description

``` sql

```