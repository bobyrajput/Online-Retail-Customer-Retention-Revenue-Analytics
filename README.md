# Online Retail Customer Retention & Revenue Analytics

## Project Overview

This project analyzes the UCI Online Retail II dataset to understand customer purchasing behavior, revenue concentration, customer retention, product returns, and potential revenue recovery opportunities.

The primary business question is:

**Which customers generate the most revenue, which customers are becoming inactive, and how much revenue is potentially at risk?**

The project combines SQL, Python, and Power BI to transform raw transaction data into actionable business insights.

## Business Objectives

- Clean and prepare the retail transaction dataset.
- Analyze sales performance and revenue trends.
- Identify high-value customers and revenue concentration.
- Measure repeat purchasing and customer cohort retention.
- Segment customers using RFM analysis.
- Identify potentially at-risk customer revenue.
- Analyze cancellations and returned products.
- Estimate potential revenue recovery through win-back scenarios.

## Dataset

**Source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

**License:** CC BY 4.0

**Period covered:** December 2009 – December 9, 2011

The dataset contains online retail transactions, including invoice numbers, product codes, descriptions, quantities, invoice dates, prices, customer IDs, and countries.

The transaction values are analyzed in GBP (£).

## Tools & Technologies

| Tool | Purpose |
|---|---|
| MySQL | Data validation, SQL analysis, aggregations and customer segmentation |
| Python | Data cleaning, RFM analysis, cohort analysis and visualizations |
| Pandas | Data manipulation and transformation |
| Matplotlib / Seaborn | Exploratory data visualizations |
| Power BI | Interactive business intelligence dashboard |
| Excel | Initial data inspection and validation |

## Project Workflow

### 1. Data Cleaning and Preparation

The two source sheets were combined and prepared for analysis.

Key cleaning steps:

- Removed 34,335 exact duplicate transaction rows, excluding the source-sheet identifier from the duplicate comparison.
- Retained 1,033,036 transaction rows after deduplication.
- Classified product and non-product transactions.
- Identified cancellation transactions.
- Created a valid-price indicator.
- Calculated line-level revenue.
- Extracted year, month, year-month, and weekday fields.
- Retained missing Customer IDs rather than deleting otherwise usable transaction records.

Key data quality results:

| Metric | Result |
|---|---:|
| Rows after deduplication | 1,033,036 |
| Product transaction rows | 1,027,631 |
| Non-product rows | 5,405 |
| Missing Customer IDs | 235,151 |
| Missing Customer ID percentage | 22.76% |
| Cancellation rows | 19,104 |
| Valid-price rows | 1,027,017 |
| Identified active customers | 5,853 |

Missing Customer IDs were excluded from customer-level analysis but retained in transaction-level analysis where appropriate.

### 2. SQL Analysis

MySQL was used to validate the cleaned dataset and perform business analysis.

Key SQL analyses included:

- Revenue by country.
- Monthly sales performance.
- Top customers by revenue.
- Customer revenue concentration.
- Repeat customer rate.
- Cohort retention.
- RFM customer segmentation.
- Revenue-at-risk calculations.
- Recovery scenarios.
- Monthly cancellation/return analysis.
- Top returned products.

Reusable views were created for customer RFM, monthly returns, and monthly sales.

### 3. Python Analysis

Python and Pandas were used for additional analytical processing.

Key outputs:

- Customer RFM segmentation.
- Cohort retention analysis.
- Monthly returns analysis.
- Top returned products.
- Customer revenue concentration.
- Revenue-at-risk and recovery scenarios.

Generated analytical files:

- `customer_rfm.csv`
- `monthly_returns.csv`
- `top_returned_products.csv`
- `cohort_retention.csv`
- `recovery_scenarios.csv`

These outputs were saved under `data/processed/python_analysis/`.

### 4. Power BI Dashboard

The Power BI report contains three interactive pages.

**Page 1 – Executive Overview**

- Gross Sales
- Net Revenue
- Returns Value
- Average Order Value
- Total Sales Invoices
- Active Customers
- Monthly Sales Trend
- Revenue by Country
- Top 10 Customers

**Page 2 – Customers & Retention**

- Active Customers
- Repeat Customers
- Repeat Customer Rate
- Top 10% Revenue Share
- Top 20% Revenue Share
- Customer Cohort Retention Matrix
- Customer Distribution by Segment
- Revenue by Customer Segment

**Page 3 – Segments & Revenue Risk**

- Revenue at Risk
- Recovery 10%, 20%, and 30% Scenarios
- At-risk Customer Count
- Customer Segment Distribution
- Revenue by Segment
- Win-back Scenarios
- Top Returned Products
- Monthly Returns

## Key Business Results

| KPI | Result |
|---|---:|
| Gross Sales | £19.66M |
| Returns Value | £716.84K |
| Net Revenue | £18.94M |
| Sales Invoices | 39,536 |
| Average Order Value | £497.29 |
| Active Customers | 5,853 |
| Repeat Customers | 4,234 |
| Repeat Customer Rate | 72.34% |
| Top 10% Customer Revenue Share | 63.90% |
| Top 20% Customer Revenue Share | 77.17% |
| Revenue at Risk | £443.15K |
| At-risk Customers | 153 |

## Customer Segmentation

The Python-generated RFM analysis produced the following customer segments:

| Segment | Customers |
|---|---:|
| Champions | 1,279 |
| Loyal Customers | 702 |
| At Risk | 829 |
| Potential Loyalists | 1,531 |
| Hibernating | 1,512 |
| **Total** | **5,853** |

RFM analysis uses Recency, Frequency, and Monetary value to group customers according to their purchasing behavior.

**Methodology note:** The SQL RFM analysis was also performed independently. SQL and Python segment counts differ because their scoring methods handle tied values differently. The Python-generated RFM output is used consistently for the Power BI customer segment visuals.

## Revenue-at-Risk Methodology

Revenue at risk was estimated by identifying customers who:

- Have an RFM monetary score of 5.
- Have recency greater than 90 days.
- Generated qualifying product sales during the trailing 12-month period from December 10, 2010 to December 9, 2011.

This produced 153 qualifying customers and £443,154.29 in associated revenue.

Illustrative recovery scenarios:

| Scenario | Potential Recovery |
|---|---:|
| 10% | £44,315.43 |
| 20% | £88,630.86 |
| 30% | £132,946.29 |

These scenarios are hypothetical recovery estimates, not guaranteed future revenue.

## Project Structure

```text
retail-project/
│
├── data/
│   ├── raw/
│   └── processed/
│       ├── online_retail_clean.csv
│       └── python_analysis/
│           ├── customer_rfm.csv
│           ├── monthly_returns.csv
│           ├── top_returned_products.csv
│           ├── cohort_retention.csv
│           └── recovery_scenarios.csv
│
├── Online_Retail_Customer_Analytics.pbix
├── README.md
└── findings.md
```

SQL scripts and Python notebooks/scripts can also be included in their respective folders when organizing the repository for publication.

## Business Recommendations

1. **Prioritize high-value customers:** Protect Champions and Loyal Customers through personalized engagement and loyalty initiatives.
2. **Launch targeted win-back campaigns:** Focus on high-value inactive customers instead of sending broad discounts to the entire customer base.
3. **Monitor revenue concentration:** A large share of revenue comes from a relatively small group of customers, creating customer-dependency risk.
4. **Investigate product cancellations:** Review products with unusually high cancellation values and transaction patterns.
5. **Improve customer identification:** Reduce missing Customer IDs to strengthen customer-level reporting and retention analysis.

## Limitations

- Approximately 22.76% of transaction rows have missing Customer IDs, limiting customer-level analysis.
- The dataset ends on December 9, 2011; December 2011 is a partial month.
- Cancellation transactions are used as a proxy for returns/cancellations; they do not necessarily represent confirmed physical returns or refunds.
- Revenue recovery scenarios are illustrative assumptions rather than predictive forecasts.
- Cohort results for later customer groups are incomplete because fewer subsequent months are available.
- RFM segment counts can differ between SQL and Python because of differences in scoring and tie handling.
- No customer acquisition cost, marketing expenditure, or campaign outcome data is available.

## Conclusion

This project demonstrates how transaction-level retail data can be transformed into customer, revenue, retention, and risk insights using SQL, Python, and Power BI.

The analysis identifies revenue concentration, repeat purchasing patterns, customer segments, cancellation trends, and potential revenue recovery opportunities. The resulting dashboard provides a business-oriented view of retail performance and supports more focused customer retention decisions.

## Author

Boby Rajput

**Tools:** MySQL | Python | Pandas | Power BI
