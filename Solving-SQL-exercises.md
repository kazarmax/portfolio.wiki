## Project goal
Solve SQL exercises from popular online sources, such as DataLemur and HackerRank, to hone my SQL skills and make them even stronger.
I chose these platforms since they provide real-life questions and challenges from existing worldwide companies.

_All SQL scripts used in this project are stored [here](TO INSERT LINK)._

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
