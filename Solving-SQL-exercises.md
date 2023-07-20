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

