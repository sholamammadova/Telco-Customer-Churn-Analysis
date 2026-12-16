
# Telco Customer Churn Analysis | Power BI

## Project Overview

This project analyzes customer churn in a telecommunications company using Power BI. The main objective is to identify customer segments with high churn rates, evaluate potential revenue loss, and provide actionable business recommendations to improve customer retention.

## Dashboard Preview

![Customer Churn Dashboard](Dashboard.png)

## Tools & Technologies

- Power BI Desktop
- Power Query
- DAX
- Data Cleaning & Transformation
- Data Visualization
- Business Intelligence

## Dataset

The IBM Telco Customer Churn dataset contains information about 7,043 customers and 21 original attributes, including:

- Customer demographics
- Contract types
- Customer tenure
- Internet and phone services
- Payment methods
- Monthly and total charges
- Customer churn status

## Data Preparation

- Checked for duplicate customer IDs and missing values.
- Corrected data types and decimal formatting.
- Replaced 11 missing TotalCharges values with zero for customers with zero tenure.
- Created customer tenure groups.
- Created age and monthly charge categories.
- Created a dedicated table for DAX measures.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Customers | 7,043 |
| Churned Customers | 1,869 |
| Retained Customers | 5,174 |
| Churn Rate | 26.54% |
| Retention Rate | 73.46% |
| Average Monthly Charges | $64.76 |
| Average Tenure | 32.4 months |
| Potential Monthly Revenue Loss | $139,130.85 |
| Total Customer Charges | $16,056,168.70 |

## Key Findings

- **Contract Type:** Month-to-month customers have a churn rate of 42.71%, compared to only 2.83% for two-year contract customers.
- **Customer Tenure:** Customers with 0–12 months of tenure have the highest churn rate of 47.44%.
- **Internet Service:** Fiber optic customers have a churn rate of 41.89%, compared to 18.96% for DSL customers.
- **Payment Method:** Electronic check users have the highest churn rate of 45.29%.
- **Revenue Impact:** Churned customers represent approximately $139,131 in potential monthly revenue loss.
- **Customer Distribution:** Month-to-month customers account for 88.55% of all churned customers.

## Business Recommendations

- Encourage customers to switch to long-term contracts through targeted offers.
- Improve onboarding and customer support during the first 12 months.
- Investigate pricing, service quality, and customer satisfaction among fiber optic users.
- Encourage automatic payment methods.
- Prioritize customer segments with historically high churn rates for retention campaigns.

## Dashboard Features

- 9 dynamic KPI cards
- 5 analytical visualizations
- Interactive filters by gender, contract type, and age group
- Customer segmentation analysis
- Revenue impact analysis
- Consistent dashboard design

## Project Files

| File | Description |
|---|---|
| Telco_Customer_Churn_Analysis.pbix | Interactive Power BI dashboard |
| Telco_Customer_Churn.csv | Original dataset |
| Dashboard.png | Dashboard preview |

## How to Use

1. Download the PBIX file.
2. Open it in Power BI Desktop.
3. Explore the dashboard using the interactive slicers.
4. Update the data source path if a data refresh is required.

## Conclusion

This project demonstrates how customer data can be transformed into meaningful business insights using Power BI.

The analysis identifies customer segments with higher observed churn rates and provides recommendations to support customer retention and revenue protection.

The findings represent observed relationships rather than proven causes of customer churn.

## Author

**Shola Mammadova**

Data Analyst | Excel | Power BI | SQL | Python

[GitHub Profile](https://github.com/sholamammadova)
