# Credit Default Risk Analysis | Excel

## Project Overview

This project analyses historical credit card customer data to investigate repayment behaviour and identify patterns associated with the risk of payment default.

Using Microsoft Excel, the project explores customer characteristics, credit limits, repayment history, outstanding balances, and previous payments to support an understanding of credit risk.

The analysis uses the **Default of Credit Card Clients** dataset from the UCI Machine Learning Repository.

## Business Problem

Financial institutions face the challenge of managing credit risk while providing customers with access to credit.

When customers fail to meet their repayment obligations, financial institutions may experience increased losses and financial uncertainty.

Understanding historical repayment behaviour and customer characteristics can help credit risk teams identify patterns associated with default and improve monitoring and risk-management decisions.

This project uses historical customer data to explore factors associated with credit card payment default.

## Business Problem Questions

The project investigates the following questions:

1. What proportion of customers defaulted on their payments?
2. How does default behaviour vary across credit limits?
3. Is repayment history associated with future default?
4. How do outstanding bill amounts differ between default and non-default groups?
5. How do previous payment amounts compare across customer groups?
6. Are there differences in default rates across age groups?
7. Which customer characteristics and repayment patterns deserve further risk investigation?

## Dataset Information

- **Dataset:** Default of Credit Card Clients
- **Source:** UCI Machine Learning Repository
- **Research context:** Credit card clients in Taiwan
- **Observations:** 30,000
- **Features:** 23 explanatory variables
- **Target variable:** Default payment next month

**Original dataset:**  
https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients

**Dataset DOI:**  
https://doi.org/10.24432/C55S3H

**Licence:** Creative Commons Attribution 4.0 International (CC BY 4.0).


## Dataset Variables

The dataset includes information relating to:

- Customer identification
- Credit limits
- Gender
- Education
- Marital status
- Age
- Six months of repayment status
- Six months of bill statement amounts
- Six months of previous payment amounts
- Default payment next month

The target variable represents whether a customer defaulted on payment in the following month:

- `1` = Default
- `0` = No default

The repayment-status variables use coded values. Their original meanings should be retained when preparing the analysis. For example, the UCI documentation describes `-1` as payment made duly and positive values as different levels of payment delay.

## Data Preparation and Cleaning

The following preparation activities were conducted:

- Inspecting the dataset structure and column headings.
- Checking for missing values and duplicate records.
- Reviewing the customer ID field.
- Confirming the coding of categorical variables.
- Reviewing repayment-status codes.
- Checking credit limits and bill statement amounts.
- Validating the target variable.
- Creating age groups and credit-limit categories where appropriate.
- Preparing calculated fields and summary tables.

## Analysis and Excel Techniques Used

- Data cleaning and validation
- Excel formulas
- IF and COUNTIF functions
- SUMIF and AVERAGEIF functions
- PivotTables and PivotCharts
- Conditional formatting
- Customer segmentation
- Repayment behaviour analysis
- Default-rate calculations
- Dashboard development

## Key Performance Indicators

The analysis can include:

- Total customers analysed
- Number of customers who defaulted
- Number of customers who did not default
- Overall default rate
- Default rate by credit-limit category
- Default rate by age group
- Default rate by repayment-status category
- Average credit limit
- Average bill statement amount
- Average previous payment amount

**Default rate calculation:**

`Default Rate = (Number of Defaulting Customers / Total Customers) × 100`

## Key Findings

*Insert the actual findings calculated in the Excel workbook.*

- **Overall default rate:** [Insert verified percentage]
- **Credit-limit analysis:** [Insert finding]
- **Repayment behaviour:** [Insert finding]
- **Bill statement analysis:** [Insert finding]
- **Customer age analysis:** [Insert finding]
- **Previous payment analysis:** [Insert finding]

## Business Recommendations

Based on the verified analysis, potential recommendations may include:

- Strengthening repayment monitoring for customer groups with elevated historical default rates.
- Reviewing repayment behaviour when assessing customer risk.
- Investigating patterns in outstanding balances and previous payments.
- Using customer segmentation to support more targeted risk monitoring.
- Reviewing credit-risk policies using additional evidence and appropriate validation.

These recommendations are exploratory and should not be treated as a standalone credit approval or rejection model.

## Important Disclaimer

This project is intended for educational and portfolio purposes. The dataset is historical and relates to a specific research population in Taiwan. Findings should not be generalised to all financial institutions or customer populations.

The analysis identifies historical associations and does not establish causation. It is not a validated credit-scoring model and should not be used to make real-world lending decisions.
