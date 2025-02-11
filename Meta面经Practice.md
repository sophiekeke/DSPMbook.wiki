
![image](https://github.com/user-attachments/assets/0cd0cd52-6feb-47d2-9040-e8e1955604a4)


1st

-- how many unique threads (conversation) in last week？
`with Conversation as`
`(SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp`
`UNION ALL`
`SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP`
`UNION ALL`
`SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 11, 'D', 'F', 0, '2024-02-10 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 12, 'F', 'D', 1, '2024-02-13 22:00:00'::TIMESTAMP`
`),`
`con_key as (`
`select case when sender < receiver then sender||'_'||receiver else receiver||'_'||sender end as con_key`
`,* from Conversation`
`--this way has Feb 4, and date_trunc starts from Feb 5`
`--where DATEDIFF('week',tp,'2024-02-14'::date)=1`

`where TP>= dateadd('week',-1,date_trunc('week','2024-02-14'::date))`
`and TP < date_trunc('week','2024-02-14'::date)`
`-- where TP>= date_trunc('week','2024-02-14'::date) - interval '7 days'`
`-- and TP< date_trunc('week','2024-02-14'::date)`
`)`

`--select count(distinct con_key) as unique_conv from con_key`
`select * from con_key`



2nd
-- has reaction conversation percentage?
`with Conversation as`
`(SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp`
`UNION ALL`
`SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP`
`UNION ALL`
`SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 11, 'D', 'F', 0, '2024-02-10 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 12, 'F', 'D', 1, '2024-02-13 22:00:00'::TIMESTAMP`
`),`
`con_key as (`
`select case when sender < receiver then sender||'_'||receiver else receiver||'_'||sender end as con_key`
`,* from Conversation`
`--this way has Feb 4, and date_trunc starts from Feb 5`
`--where DATEDIFF('week',tp,'2024-02-14'::date)=1`

`where TP>= dateadd('week',-1,date_trunc('week','2024-02-14'::date))`
`and TP < date_trunc('week','2024-02-14'::date)`
`-- where TP>= date_trunc('week','2024-02-14'::date) - interval '7 days'`
`-- and TP< date_trunc('week','2024-02-14'::date)`
`)`
`--has reaction conversation percentage?`
`select count(distinct case when has_reaction=1 then con_key end) as r_conv`
`,count(distinct con_key) as unique_conv `
`, round(r_conv * 100.0 / unique_conv, 2) AS perc`
`from con_key`
`-- select * `
`-- from con_key`
`-- order by TP`

`--select * from con_key`


3rd
average time for first conversation till 1st use of reaction?

`-- how many unique threads (conversation) in last week？`
`with Conversation as`
`(SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp`
`UNION ALL`
`SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP`
`UNION ALL`
`SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 11, 'D', 'F', 0, '2024-02-10 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 12, 'F', 'D', 1, '2024-02-13 22:00:00'::TIMESTAMP`
`),`
`con_key as (`
`select case when sender < receiver then sender||'_'||receiver else receiver||'_'||sender end as con_key`
`,* from Conversation`
`--this way has Feb 4, and date_trunc starts from Feb 5`
`--where DATEDIFF('week',tp,'2024-02-14'::date)=1`
`-- where TP>= date_trunc('week','2024-02-14'::date) - interval '7 days'`
`-- and TP< date_trunc('week','2024-02-14'::date)`
`),`
`--avg day`
`avg_day as (`
`select  con_key, min(tp) as first_con, min(case when has_reaction=1 then tp end) as first_r`
`,datediff('day',first_con,first_r) as day_len`
`from con_key`
`group by 1`
`)`
`select avg(day_len) as avg_day from avg_day`


followup：如何看有reaction的对话比没有reaction的更加active


`-- followup：whether has reaction is more active?`
`--clarify what is more active? more messager, longer conversation time? `
`with Conversation as`
`(SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp`
`UNION ALL`
`SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP`
`UNION ALL`
`SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP`
`UNION ALL`
`SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 11, 'D', 'F', 0, '2024-02-10 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 12, 'F', 'D', 1, '2024-02-13 22:00:00'::TIMESTAMP`
`UNION ALL`
`SELECT 13, 'G', 'D', 0, '2024-02-14 22:00:00'::TIMESTAMP`
`),`
`con_key as (`
`select case when sender < receiver then sender||'_'||receiver else receiver||'_'||sender end as con_key`
`,* from Conversation`
`--this way has Feb 4, and date_trunc starts from Feb 5`
`--where DATEDIFF('week',tp,'2024-02-14'::date)=1`
`-- where TP>= date_trunc('week','2024-02-14'::date) - interval '7 days'`
`-- and TP< date_trunc('week','2024-02-14'::date)`
`),`
 `flag as `
 `(select con_key,max(has_reaction) as has_r, count(messageid) as msg_cnt`
 `from con_key`
 `group by 1`
 `)`
 `--conversation more message count`
 `--Hypothesis: If a conversation has reactions, it might have more messages exchanged.`
 `select has_r, avg(msg_cnt) as avg_msg_cnt`
 `from flag`
 `group by 1`


`--or more conversation duration`
`--Hypothesis: Conversations with reactions may last longer.`

`flag as `
`(select con_key,max(has_reaction) as has_r, min(TP) as min_TP`
`,max(TP) as max_TP`
`from con_key`
`group by 1)`
`select has_r`
`,avg(datediff('day',min_TP,max_TP)) as avg_day`
`from flag`
`group by 1`


--or the response time is shorter

`-- followup：whether has reaction is more active?`
    `--clarify what is more active? more messager, longer conversation time? `
    `with Conversation as`
    `(SELECT 1 AS message_id, 'A' AS sender, 'B' AS receiver, 0 AS has_reaction, '2024-02-01 10:00:00'::TIMESTAMP AS tp`
    `UNION ALL`
    `SELECT 2, 'A', 'B', 1, '2024-02-01 10:05:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 3, 'B', 'A', 0, '2024-02-01 10:10:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 4, 'C', 'D', 0, '2024-02-02 12:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 5, 'D', 'C', 0, '2024-02-02 12:05:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 6, 'A', 'B', 0, '2024-02-03 14:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 7, 'C', 'D', 1, '2024-02-04 16:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 8, 'E', 'F', 0, '2024-02-05 18:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 9, 'F', 'E', 1, '2024-02-06 20:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 10, 'A', 'B', 1, '2024-02-07 22:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 11, 'D', 'F', 0, '2024-02-10 22:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 12, 'F', 'D', 1, '2024-02-13 22:00:00'::TIMESTAMP`
    `UNION ALL`
    `SELECT 13, 'G', 'D', 0, '2024-02-14 22:00:00'::TIMESTAMP`
        `UNION ALL`
    `SELECT 14, 'D', 'G', 0, '2024-02-18 22:00:00'::TIMESTAMP`
    `),`
    `con_key as (`
    `select case when sender < receiver then sender||'_'||receiver else receiver||'_'||sender end as con_key`
    `,* from Conversation`
    `--this way has Feb 4, and date_trunc starts from Feb 5`
    `--where DATEDIFF('week',tp,'2024-02-14'::date)=1`
    `-- where TP>= date_trunc('week','2024-02-14'::date) - interval '7 days'`
    `-- and TP< date_trunc('week','2024-02-14'::date)`
    `)`


    
` --conversation more message count`
 `--Hypothesis: If a conversation has reactions, it might have more messages exchanged.`
    `-- flag as `
    `-- (select con_key,max(has_reaction) as has_r, count(messageid) as msg_cnt`
    `-- from con_key`
    `-- group by 1`
    `-- )`
    `-- --conversation more message count`
    `-- select has_r, avg(msg_cnt) as avg_msg_cnt`
    `-- from flag`
    `-- group by 1`
    
`--or more conversation duration`
`--Hypothesis: Conversations with reactions may last longer.`
    `-- flag as `
    `-- (select con_key,max(has_reaction) as has_r, min(TP) as min_TP`
    `-- ,max(TP) as max_TP`
    `-- from con_key`
    `-- group by 1)`
    `-- select has_r`
    `-- ,avg(datediff('day',min_TP,max_TP)) as avg_day`
    `-- from flag`
    `-- group by 1`
    
`--avg response time is shoter`
`,flag as `
    `(`
    `select con_key,*,max(has_reaction) over (partition by con_key) as has_r,`
    `lag(TP) over (partition by con_key order by TP) as prev_TP,`
    `datediff('second',prev_TP,TP) as time_between`
    `from con_key)`
    
    `select   has_r`
    `, avg(time_between)/60.0 as avg_min_between`
    `from flag`
    `where prev_TP is not null`
    `group by 1`


Overall Conclusion
To determine if conversations with reactions are more active, you should compare:

Number of messages per conversation → More messages suggest more engagement.
`Conversation duration → Longer duration suggests sustained activity.`
`Response time between messages → Faster responses indicate more engagement.`
`If conversations with reactions show higher message counts, longer durations, and shorter response times, then they are indeed more active than those without reactions.`

