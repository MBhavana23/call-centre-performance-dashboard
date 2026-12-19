# Call Centre Performance Dashboard (Power BI)

A 3-page Power BI report analysing 5,000 calls from a fictional telecom call centre ("PhoneNow") for Q1 2021 (January to March). It gives a call centre manager and team leads a clear view of call volumes, answer and resolution rates, wait times and customer satisfaction, with practical recommendations.

**Author:** Bhavana Mamidi · [LinkedIn](https://www.linkedin.com/in/bhavanamamidi1)
**Tools:** Power BI Desktop, Power Query, DAX
**Data:** public call centre dataset (`01 Call-Center-Dataset.xlsx`): 5,000 rows, 10 columns, 8 agents, 5 call topics

---

## Headline KPIs

| Total calls | Answer rate | Resolution rate | Avg speed of answer | Avg handle time | Avg satisfaction |
|---|---|---|---|---|---|
| 5,000 | 81.1% | 89.9% | 67.5 s | 224.9 s | 3.40 / 5 |

## Report pages

1. **Overview**: KPI strip, daily call trend, calls and answer rate by hour, calls by weekday, calls by topic. Filters for month, agent and topic.
2. **Agent performance**: an agent scorecard with conditional formatting, and an agent quadrant (calls answered vs average handle time, with team-average lines).
3. **Insights & recommendations**: what the data shows and what the manager should do next.

![Overview](1-Overview.png)
![Agent performance](2-Agent-performance.png)
![Insights](3-Insights.png)

## Key findings

1. **About 1 in 5 calls goes unanswered**: 946 of 5,000 calls were abandoned (answer rate 81.1%).
2. **The answer rate drops at lunchtime**: 78.8% at 12:00, the lowest of the day, against about 81.5% in other hours.
3. **Monday and Saturday are the busiest days** (770 and 768 calls), and Saturday has the lowest answer rate (79.9%).
4. **Resolution is strong at 89.9%**, but Streaming, the most common topic (1,022 calls), has the lowest resolution rate (88.4%).
5. **Satisfaction is average**: 3.40 out of 5, with 49.9% of answered calls rated 4 or 5.
6. **Agents perform consistently**: Becky and Martha are the most efficient (above-average volume with shorter calls); the gaps between agents are small.

## Recommendations

1. Stagger lunch breaks so cover stays full between 12:00 and 13:00.
2. Add cover on Saturdays and Mondays.
3. Create a knowledge-base article for Streaming issues.
4. Targeted coaching: answer speed for one agent (71.0 s vs the 67.5 s average) and resolution for another (88.9%).
5. Track satisfaction weekly, aiming to raise the share of calls rated 4 or 5.

## How it was built

**Data preparation (Power Query)**
- Set correct data types; converted Time and AvgTalkDuration from date/time to time.
- Added *Talk Duration (sec)* with a custom column, plus *Hour* and *Day Name* columns.
- Kept the 946 null values in speed, talk time and rating: they are unanswered calls, and removing them would inflate the answer rate and hide abandoned calls.

**Data model**
- A Calendar table built with DAX (`CALENDAR` + `ADDCOLUMNS`), marked as the date table, with month and weekday sorted by number.
- One-to-many relationship from Calendar[Date] to Calls[Date].

**DAX measures (10)**
```DAX
Total Calls = COUNTROWS ( Calls )
Calls Answered = CALCULATE ( [Total Calls], Calls[Answered (Y/N)] = "Yes" )
Calls Abandoned = [Total Calls] - [Calls Answered]
Answer Rate % = DIVIDE ( [Calls Answered], [Total Calls] )
Calls Resolved = CALCULATE ( [Total Calls], Calls[Resolved] = "Yes" )
Resolution Rate % = DIVIDE ( [Calls Resolved], [Calls Answered] )
Avg Speed of Answer (s) = AVERAGE ( Calls[Speed of answer (In sec)] )
Avg Handle Time (s) = AVERAGE ( Calls[Talk Duration (sec)] )
Avg Satisfaction = AVERAGE ( Calls[Satisfaction rating] )
High Satisfaction % = DIVIDE ( CALCULATE ( [Calls Answered], Calls[Satisfaction rating] >= 4 ), [Calls Answered] )
```
Resolution rate is divided by answered calls, not all calls, because an abandoned call can never be resolved.

## Data notes

- The 18:00 hour is excluded from the hour chart: it has only 14 calls, all logged at closing time, too few to compare fairly.
- The last two days of March (25 and 27 calls) are well below the daily average of about 56 and should be checked before drawing conclusions.
- The agent quadrant uses a zoomed axis; all agents are within about 12 seconds of each other on handle time.

## Files

| File | What it is |
|---|---|
| `Call Centre Dashboard.pbix` | The Power BI report (open with Power BI Desktop, free) |
| `Call Centre Dashboard.pdf` | PDF export of all 3 pages |
| `1-Overview.png`, `2-Agent-performance.png`, `3-Insights.png` | Page screenshots |
| `01 Call-Center-Dataset.xlsx` | Source data |
