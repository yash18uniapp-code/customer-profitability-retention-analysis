# customer-profitability-retention-analysis
Advanced Excel customer profitability and retention analysis using RFM segmentation, cohort analysis, CLV modelling and an interactive dashboard


Customer Profitability & Retention Analysis (Excel)

Which customers are valuable, and which are becoming less engaged? An advanced Excel analysis for a fictional UK B2B office supplies distributor, Harbourline Office Supplies. It segments ~360 business accounts by revenue and profit, measures repeat buying and cohort retention, estimates customer lifetime value and produces a ranked list of at-risk accounts for account managers.


Headline results (synthetic data, default assumptions)
Finding	Result
Profit concentration	18% of customers (66 accounts) earn 80% of net profit; top 10% earn 67%
Most valuable segments	Champions + Loyal = 48% of customers but 74% of net profit
Vanity accounts	8% of customers, 15% of revenue, only 9% of profit (avg discount 14.5% vs 5.9% for Stars)
Cohort retention	64% of a cohort still ordering in month 3, 56% in month 6, 46% in month 12
At-risk accounts	24 At risk + 9 Watch = £32.8k annual profit at stake
Hidden risk	12 of the At-risk accounts are still rated Champions/Loyal by RFM, so a fixed recency rule misses them
Win-back pool	47 Likely-lost accounts earned £90.8k historically
What makes it different
At-risk logic uses each customer's own rhythm (days since last order / their typical gap), not a fixed 90-day rule.
Profit, not revenue: net profit includes discounts, COGS and a cost-to-serve per order, which is what exposes "vanity" accounts.
Action list, not just charts: top 25 accounts ranked by annual profit at stake, with a suggested next step and account manager.
No macros, no pasted values: 156k live formulas. Change an assumption and everything recalculates.
Self-checking: a reconciliation cell proves the monthly view ties to the customer view (difference = 0).
Workbook map
Sheet	Purpose
Dashboard	KPI cards, industry dropdown filter, RFM snapshot, 6 charts, one-line answer
Documentation	Problem, data, method, live findings, recommendations, limitations
Assumptions	All thresholds and CLV inputs (blue cells)
Raw_Data, Products	11,895 order lines, 4,189 orders, price list
Customer_Master	One row per account: revenue, profit, orders, recency, avg gap, discount, rhythm status
RFM_Segmentation	R/F/M scores 1-5, seven segments
Profitability_Matrix	Revenue vs margin quadrants and scatter
Pareto_Analysis	80/20 curves for profit and revenue
Repeat_Purchase	Repeat rate, order bands, order-to-order progression, by industry
Cohort_Retention, Activity_Matrix	Monthly acquisition cohorts and retention heatmap
CLV_Model	Historical and predicted lifetime value by customer and segment
At_Risk_Accounts	Ranked call list, status summary, by account manager
Monthly_Trend	Revenue, profit, orders, new and active customers
Excel skills demonstrated

SUMIFS / COUNTIFS / AVERAGEIFS, MINIFS / MAXIFS, INDEX-MATCH (incl. SUMIFS(INDEX(range,0,MATCH()))), SUMPRODUCT, PERCENTRANK / PERCENTILE, LARGE, EDATE, nested IF logic, named ranges, data validation (dropdown), conditional formatting (heatmap, data bars, status colours), combo / scatter / bar / line charts, input vs formula colour coding, and a documented assumptions sheet.

How to use
Open Customer_Profitability_Retention_Analysis.xlsx in Excel 2019 / Microsoft 365 (MINIFS/MAXIFS need 2019+).
Start on Dashboard; use the Industry filter (cell C4).
Change thresholds on Assumptions (cost to serve, target margin, at-risk multiples, retention by segment) and watch everything update.
Open At_Risk_Accounts for the weekly call list.
Data note

The dataset is synthetic, generated in Python with a fixed seed and deliberately seeded behaviours (loyal, steady, occasional, discount-heavy, stalling, churned and one-time customers). Company and customer names are fictional. The analysis method is real; the findings are illustrative.

Limitations

Cost to serve is a flat per-order assumption. Segment retention rates used in CLV are judgemental and should be calibrated on real history. Cohorts are small (about 15-25 customers), so month-to-month cohort differences are noisy.
