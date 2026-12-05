# SQL: Data Wrangling, Product Analytics and A/B Testing

SQL work on an e-commerce event database: checking data quality, counting users, building analysis tables, and analysing an A/B test end to end.

**Author:** [Raghda Al-Taei](https://www.linkedin.com/in/raghda-merry-al-taei-030738120)

## Contents
| Folder | What's inside |
|---|---|
| `1- SQL_Basic/` | My notes on relational vs. transactional models, ER diagrams and core SQL, plus a personal SQL cheat sheet |
| `2-SQL_Data_Wrangling_and_AB_Testing/Module 1/` | Data-quality checks: error codes, flexible date formats, unreliable data and NULLs, counting new users per day |
| `2-SQL_Data_Wrangling_and_AB_Testing/Module 4/` | A/B testing: test assignments, building a test metric, and analysing results |
| `.../Module 4/Final project/` | **End-to-end A/B test analysis** (see below) |

## Highlight: item-level A/B test analysis
`AB_Testing_Final_Assignment.sql`
- Audits an assignment table against the expected schema and identifies missing fields (for example, the test start date).
- Reshapes the QA table to match the production assignments table.
- Computes **30-day order and view binary metrics** per test variant with conditional aggregation.
- Compares variants to judge the experiment's outcome.

## Skills shown
`SELECT` / `JOIN` / `GROUP BY` · `CASE WHEN` conditional aggregation · subqueries · date handling · data-quality validation · experiment metrics

**Tools:** SQL (PostgreSQL dialect) · Mode Analytics
