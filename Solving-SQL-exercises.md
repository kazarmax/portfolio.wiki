### Project goal
Solve SQL exercises from popular online sources, such as DataLemur and HackerRank, to hone my SQL skills and make them even stronger.

_All SQL scripts used in this project are stored [here](TO INSERT LINK)._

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



