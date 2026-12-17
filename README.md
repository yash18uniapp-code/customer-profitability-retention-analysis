# customer-profitability-retention-analysis
Advanced Excel customer profitability and retention analysis using RFM segmentation, cohort analysis, CLV modelling and an interactive dashboard


# Customer Profitability & Retention Analysis | Excel

**Which customers are valuable, and which are becoming less engaged?**

An advanced Excel analytics project built around a fictional UK B2B office supplies distributor, *Harbourline Office Supplies*. The workbook analyses approximately 360 business accounts to evaluate customer profitability, purchasing behaviour and retention. It combines RFM segmentation, cohort analysis, customer lifetime value (CLV) modelling and a dynamic at-risk scoring framework to support account management decisions.

## Dashboard Preview

<img width="716" height="620" alt="Screenshot 2026-12-17 at 2 14 39 PM" src="https://github.com/user-attachments/assets/bbbc2b99-b547-4f21-b57e-86ea2a08560d" />


## Key Findings

*Based on synthetic data and default model assumptions.*

| Analysis | Finding |
|---|---|
| Profit Concentration | 18% of customers (66 accounts) generate 80% of net profit; the top 10% generate 67%. |
| Customer Segments | Champions and Loyal customers represent 48% of accounts and 74% of net profit. |
| Discount Profitability | Vanity accounts contribute 15% of revenue but only 9% of profit, with average discounts of 14.5% compared with 5.9% for Stars. |
| Cohort Retention | Customer retention stands at 64% in month 3, 56% in month 6 and 46% in month 12. |
| At-Risk Accounts | 24 At-Risk and 9 Watch accounts are flagged, representing an estimated £32.8k annual profit run-rate. |
| Hidden Customer Risk | 12 At-Risk accounts are still classified as Champions or Loyal under traditional RFM segmentation. |
| Win-Back Opportunity | 47 Likely Lost accounts generated £90.8k in historical profit. |

## Key Features

**1. Customer Segmentation & Profitability**
- RFM scoring using Recency, Frequency and Monetary value.
- Seven customer segments based on purchasing behaviour.
- Revenue-versus-margin analysis to distinguish high-value and low-margin accounts.
- Pareto analysis of customer revenue and profit concentration.

**2. Retention & Customer Behaviour**
- Repeat purchase analysis across customer groups and industries.
- Monthly cohort retention analysis and activity heatmaps.
- Customer-level purchasing frequency and recency tracking.

**3. Customer Lifetime Value (CLV)**
- Historical customer profitability analysis.
- Assumption-based CLV estimates using annual profit run-rate, segment retention assumptions and discounting.
- Customer and segment-level value comparisons.

**4. At-Risk Customer Identification**
- Compares days since the last order against each customer's typical purchasing interval.
- Uses configurable Watch, At-Risk and Likely-Lost thresholds.
- Generates a ranked account management call list with suggested actions.

## What Makes the Model Different

- **Individual purchasing patterns:** Customer risk is assessed against each account's typical ordering frequency rather than a universal inactivity threshold.
- **Profitability-focused analysis:** Accounts are evaluated using revenue after discounts, cost of goods sold and an assumed cost-to-serve per order.
- **Actionable outputs:** A ranked list highlights accounts requiring attention, their estimated profit exposure and suggested next steps.
- **Dynamic Excel model:** Over 156,000 live formulas, with no macros or pasted analytical outputs.
- **Reconciliation checks:** Built-in checks compare monthly and customer-level results to identify inconsistencies.

## Workbook Structure

| Worksheet | Description |
|---|---|
| Dashboard | Interactive KPI dashboard, industry filter, customer segments and charts. |
| Documentation | Project methodology, findings, recommendations and limitations. |
| Assumptions | Editable cost, margin, risk and CLV assumptions. |
| Raw_Data | 11,895 order-line records. |
| Products | Product catalogue and pricing information. |
| Customer_Master | Customer-level revenue, profit, orders and purchasing behaviour. |
| RFM_Segmentation | Recency, Frequency and Monetary scoring with seven customer segments. |
| Profitability_Matrix | Customer revenue and margin analysis. |
| Pareto_Analysis | Customer revenue and profit concentration. |
| Repeat_Purchase | Repeat ordering patterns and customer order bands. |
| Cohort_Retention | Monthly acquisition cohorts and retention analysis. |
| Activity_Matrix | Customer purchasing activity heatmap. |
| CLV_Model | Historical and estimated customer lifetime value. |
| At_Risk_Accounts | Ranked customer risk list and account management actions. |
| Monthly_Trend | Monthly revenue, profit, orders and customer activity. |

## Excel Techniques Demonstrated

- **Formulas:** SUMIFS, COUNTIFS, AVERAGEIFS, MINIFS, MAXIFS, SUMPRODUCT, INDEX-MATCH and PERCENTRANK.
- **Data Analysis:** RFM segmentation, Pareto analysis, cohort retention, profitability analysis and CLV modelling.
- **Dashboard Development:** KPI cards, Pivot-style summaries, charts, dynamic filtering and conditional formatting.
- **Model Design:** Named ranges, data validation, editable assumptions, input/formula colour coding and reconciliation checks.

## How to Use

1. Download `Customer_Profitability_Retention_Analysis.xlsx`.
2. Open the workbook using Excel 2019 or Microsoft 365.
3. Start with the **Dashboard** worksheet.
4. Use the industry dropdown in cell C4 to filter the customer overview.
5. Visit the **Assumptions** worksheet to adjust model inputs and risk thresholds.
6. Open **At_Risk_Accounts** to explore the prioritised customer call list.

## Dataset & Assumptions

The project uses a synthetic dataset generated in Python with a fixed random seed. It contains 11,895 order lines, 4,189 orders and approximately 360 fictional B2B customers, covering December 2024 to November 2026.

Customer behaviours were deliberately generated to represent different purchasing patterns, including loyal, steady, occasional, discount-heavy, stalling, churned and one-time customers.

The analysis framework is designed to demonstrate practical commercial analytics. Reported findings are illustrative and should not be interpreted as actual business performance.

## Limitations

- Cost-to-serve is modelled as a flat cost per order rather than a customer-specific operating cost.
- CLV estimates depend on assumed segment retention rates and discounting inputs.
- Cohort sizes are relatively small (approximately 15–25 customers), making month-to-month comparisons sensitive to individual customer behaviour.
- The model would require calibration against actual transaction and cost data before being used for operational decisions.

---

**Tools:** Microsoft Excel | Advanced Formulas | Data Analysis | Financial Modelling | Dashboard Development
