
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

