## Project goal
Solve SQL exercises from popular online sources, such as DataLemur and HackerRank, to hone my SQL skills and make them even stronger.
I chose these platforms since they provide real-life questions and challenges from existing worldwide companies.


## Exercises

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

