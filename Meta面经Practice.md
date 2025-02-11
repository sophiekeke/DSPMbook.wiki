
![image](https://github.com/user-attachments/assets/0cd0cd52-6feb-47d2-9040-e8e1955604a4)

Counting Unique Conversations in the Last Week
A conversation is defined as a unique sender-receiver pair, regardless of direction. This query counts how many unique conversations occurred in the last full week (Monday-Sunday).

1st

-- how many unique threads (conversation) in last week？
WITH Conversation AS (
    SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp
    UNION ALL
    SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP
    UNION ALL
    SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP
    UNION ALL
    SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP
    UNION ALL
    SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP
    UNION ALL
    SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP
    UNION ALL
    SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP
    UNION ALL
    SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP
    UNION ALL
    SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP
    UNION ALL
    SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP
),
con_key AS (
    SELECT 
        CASE WHEN sender < receiver THEN sender || '_' || receiver ELSE receiver || '_' || sender END AS con_key,
        *
    FROM Conversation
    WHERE tp >= dateadd('week', -1, date_trunc('week', '2024-02-14'::date))
    AND tp < date_trunc('week', '2024-02-14'::date)
)
SELECT COUNT(DISTINCT con_key) AS unique_conv FROM con_key;

Has Reaction Conversation Percentage
This query calculates the percentage of conversations that contain at least one reaction.

2nd
-- has reaction conversation percentage?
WITH con_key AS (
    SELECT 
        CASE WHEN sender < receiver THEN sender || '_' || receiver ELSE receiver || '_' || sender END AS con_key,
        has_reaction
    FROM Conversation
    WHERE tp >= dateadd('week', -1, date_trunc('week', '2024-02-14'::date))
    AND tp < date_trunc('week', '2024-02-14'::date)
)
SELECT 
    COUNT(DISTINCT CASE WHEN has_reaction = 1 THEN con_key END) AS r_conv,
    COUNT(DISTINCT con_key) AS unique_conv,
    ROUND(COUNT(DISTINCT CASE WHEN has_reaction = 1 THEN con_key END) * 100.0 / COUNT(DISTINCT con_key), 2) AS perc
FROM con_key;

Average Time from First Conversation to First Use of Reaction
This query calculates the average number of days from the first message in a conversation to the first reaction.

3rd
average time for first conversation till 1st use of reaction?

WITH con_key AS (
    SELECT 
        CASE WHEN sender < receiver THEN sender || '_' || receiver ELSE receiver || '_' || sender END AS con_key,
        tp,
        has_reaction
    FROM Conversation
),
avg_day AS (
    SELECT 
        con_key, 
        MIN(tp) AS first_con, 
        MIN(CASE WHEN has_reaction = 1 THEN tp END) AS first_r,
        DATEDIFF('day', MIN(tp), MIN(CASE WHEN has_reaction = 1 THEN tp END)) AS day_len
    FROM con_key
    GROUP BY con_key
)
SELECT AVG(day_len) AS avg_day FROM avg_day;


followup：如何看有reaction的对话比没有reaction的更加active
Are Conversations with Reactions More Active?
To determine if conversations with reactions are more active, we analyze:

Message count per conversation
Conversation duration
Response time between messages


Comparing Message Count
WITH flag AS (
    SELECT 
        con_key, 
        MAX(has_reaction) AS has_r, 
        COUNT(message_id) AS msg_cnt
    FROM con_key
    GROUP BY con_key
)
SELECT has_r, AVG(msg_cnt) AS avg_msg_cnt FROM flag GROUP BY has_r;


Comparing Conversation Duration
WITH flag AS (
    SELECT 
        con_key, 
        MAX(has_reaction) AS has_r, 
        MIN(tp) AS min_tp, 
        MAX(tp) AS max_tp
    FROM con_key
    GROUP BY con_key
)
SELECT has_r, AVG(DATEDIFF('day', min_tp, max_tp)) AS avg_day FROM flag GROUP BY has_r;


Comparing Response Time
    
WITH flag AS (
    SELECT 
        con_key,
        tp,
        MAX(has_reaction) OVER (PARTITION BY con_key) AS has_r,
        LAG(tp) OVER (PARTITION BY con_key ORDER BY tp) AS prev_tp,
        DATEDIFF('second', LAG(tp) OVER (PARTITION BY con_key ORDER BY tp), tp) AS time_between
    FROM con_key
)
SELECT has_r, AVG(time_between) / 60.0 AS avg_min_between FROM flag WHERE prev_tp IS NOT NULL GROUP BY has_r;


Conclusion
To determine if conversations with reactions are more active, we compare:

Number of messages per conversation → More messages suggest more engagement.
Conversation duration → Longer durations suggest sustained activity.
Response time between messages → Faster responses indicate more engagement.
If conversations with reactions show higher message counts, longer durations, and shorter response times, then they are indeed more active than those without reactions.



![image](https://github.com/user-attachments/assets/2bd13c90-6fa6-4fe6-8ad2-fcf631f79d99)

Oculus:
table1：用户在Oculus上每个app的使用时间(虚拟现实)
| user_id | date | app_id | session_id | duration. .и
table2: 是app的信息(虚拟现实分类)
| app_id | app_name | app_category|
app_category 有social，game，home。。。
Q1: What's the most used app in the last 30 days? . 1point 3 acres
Q2: What's the times spent percentage for each app category in the past 30 days? . 1point 3 acres
Q3: Here is a hypothesis, people who use "social" compared to people who use "game" category are more engaged on a regular basis. How to approve it? 比如，我们想知道’game’ category 的user是不是比’home’的要active，你怎么测量？我就自己定义的Number of active days by category这样的。



You can clarify with stakeholders whether they define "most used" as:

Most users (app popularity)
Most duration (app engagement)
Most sessions (frequency of use)





with table1 as (SELECT 1 AS user_id, '2024-02-10'::DATE AS tdate, 101 AS app_id, 1001 AS session_id, 120 AS duration
UNION ALL
SELECT 2, '2024-02-10', 102, 1002, 300
UNION ALL
SELECT 1, '2024-02-11', 103, 1003, 180
UNION ALL
SELECT 3, '2024-02-11', 101, 1004, 90
UNION ALL
SELECT 2, '2024-02-12', 102, 1005, 150
UNION ALL
SELECT 1, '2024-02-12', 103, 1006, 240
UNION ALL
SELECT 4, '2024-02-12', 104, 1007, 60),
table2 as 
(SELECT 101 AS app_id, 'Oculus Social' AS app_name, 'social' AS app_category
UNION ALL
SELECT 102, 'VR Racing' AS app_name, 'game' AS app_category
UNION ALL
SELECT 103, 'Oculus Home' AS app_name, 'home' AS app_category
UNION ALL
SELECT 104, 'VR Shooter' AS app_name, 'game' AS app_category)
,base as (
select distinct t2.app_category as app_category, sum(t1.duration) over (partition by t2.app_category) as app_duration
,sum(t1.duration) over () as total_duration

from table1 t1
inner join table2 t2 on t1.app_id = t2.app_id
where datediff('day',tdate,'2024-03-01'::date)<=30
)

select app_category, round(app_duration *100.0/ total_duration,2) as prec_duration
from base 
order by prec_duration desc
 



with table1 as (SELECT 1 AS user_id, '2024-02-10'::DATE AS tdate, 101 AS app_id, 1001 AS session_id, 120 AS duration
UNION ALL
SELECT 2, '2024-02-10', 102, 1002, 300
UNION ALL
SELECT 1, '2024-02-11', 103, 1003, 180
UNION ALL
SELECT 3, '2024-02-11', 101, 1004, 90
UNION ALL
SELECT 2, '2024-02-12', 102, 1005, 150
UNION ALL
SELECT 1, '2024-02-12', 103, 1006, 240
UNION ALL
SELECT 4, '2024-02-12', 104, 1007, 60),
table2 as 
(SELECT 101 AS app_id, 'Oculus Social' AS app_name, 'social' AS app_category
UNION ALL
SELECT 102, 'VR Racing' AS app_name, 'game' AS app_category
UNION ALL
SELECT 103, 'Oculus Home' AS app_name, 'home' AS app_category
UNION ALL
SELECT 104, 'VR Shooter' AS app_name, 'game' AS app_category)
,base as (
select distinct t2.app_category as app_category, sum(t1.duration) over (partition by t2.app_category) as app_duration
,sum(t1.duration) over () as total_duration

from table1 t1
inner join table2 t2 on t1.app_id = t2.app_id
where datediff('day',tdate,'2024-03-01'::date)<=30
)


Q3: Here is a hypothesis, people who use "social" compared to people who use "game" category are more engaged on a regular basis. How to approve it? 

engage: use longer duration, use more frequently, have more users
avg durantion per user, avg session per user

-- for past x month, clarify the time window
with table1 as (SELECT 1 AS user_id, '2024-02-10'::DATE AS tdate, 101 AS app_id, 1001 AS session_id, 120 AS duration
UNION ALL
SELECT 2, '2024-02-10', 102, 1002, 300
UNION ALL
SELECT 1, '2024-02-11', 103, 1003, 180
UNION ALL
SELECT 3, '2024-02-11', 101, 1004, 90
UNION ALL
SELECT 2, '2024-02-12', 102, 1005, 150
UNION ALL
SELECT 1, '2024-02-12', 103, 1006, 240
UNION ALL
SELECT 4, '2024-02-12', 104, 1007, 60),
table2 as 
(SELECT 101 AS app_id, 'Oculus Social' AS app_name, 'social' AS app_category
UNION ALL
SELECT 102, 'VR Racing' AS app_name, 'game' AS app_category
UNION ALL
SELECT 103, 'Oculus Home' AS app_name, 'home' AS app_category
UNION ALL
SELECT 104, 'VR Shooter' AS app_name, 'game' AS app_category),
base as (
select  t2.app_category as app_category, sum(t1.duration) as duration
,count(distinct t1.user_id) as user_cnt
,count(distinct t1.session_id) as session_cnt
from table1 t1
inner join table2 t2 on t1.app_id = t2.app_id
where datediff('day',tdate,'2024-03-01'::date)<=30
group by 1
--order by sum(t1.duration) desc
)
select app_category
,  user_cnt
, case when user_cnt >0 then duration/user_cnt else 0 end as avg_duration_per_user
, case when user_cnt >0 then session_cnt/user_cnt else 0 end as avg_session_cnt_per_user
from base



