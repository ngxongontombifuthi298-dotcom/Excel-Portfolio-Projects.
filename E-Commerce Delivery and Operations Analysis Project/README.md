# E-Commerce Delivery and Operations Analysis | Excel

## Project Overview

This project analyses a Brazilian e-commerce marketplace dataset to investigate order performance, delivery operations, customer experience, seller performance, and product sales.

Using Microsoft Excel, the project combines multiple related datasets to create an overview of the marketplace's operational and commercial performance.

The analysis uses the **Brazilian E-Commerce Public Dataset by Olist**, published on Kaggle.

## Business Problem

E-commerce businesses depend on efficient order processing, reliable delivery operations, satisfied customers, and strong seller performance.

Delays, cancellations, poor customer reviews, and inefficient fulfilment processes can negatively affect customer experience and business performance.

This project investigates historical marketplace data to identify operational patterns, evaluate delivery performance, and explore factors associated with customer satisfaction.

## Business Problem Questions

The project investigates:

1. How many orders were placed during the available period?
2. How does order volume change over time?
3. What proportion of orders were delivered, cancelled, or remained in other statuses?
4. How long does delivery typically take?
5. How often are orders delivered later than the estimated delivery date?
6. Which product categories generate the highest sales?
7. Which customer locations contribute most to orders?
8. How do customer review scores vary?
9. Is there an observable relationship between delivery performance and customer reviews?
10. Which operational areas may require improvement?
    
## Dataset Information

- **Dataset:** Brazilian E-Commerce Public Dataset by Olist
- **Source:** Kaggle
- **Business context:** Brazilian e-commerce marketplace
- **Coverage:** Historical marketplace activity, primarily 2016–2018
- **Format:** Multiple related CSV files

**Original dataset:**  
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**Licence:** CC BY-NC-SA 4.0, as stated by the dataset source. Review the licence conditions before redistributing adapted data.

## Dataset Tables

The dataset contains several related files:

| Dataset file | Description |
|---|---|
| `olist_orders_dataset.csv` | Order information and timestamps |
| `olist_customers_dataset.csv` | Customer location information |
| `olist_order_items_dataset.csv` | Products and sellers associated with orders |
| `olist_order_payments_dataset.csv` | Payment information |
| `olist_order_reviews_dataset.csv` | Customer review information |
| `olist_products_dataset.csv` | Product details |
| `olist_sellers_dataset.csv` | Seller information |
| `olist_geolocation_dataset.csv` | Geographic information |
| `product_category_name_translation.csv` | Product category translations |

## Data Preparation and Cleaning

The dataset contains multiple related tables, the project required careful data preparation and joining.

The preparation process includes:

- Importing the CSV files into Excel or Power Query.
- Inspecting column names and data types.
- Checking missing values and duplicate records.
- Converting order timestamps into appropriate date formats.
- Translating product category names where required.
- Connecting orders to customers.
- Connecting order items to products and sellers.
- Connecting payments and reviews to orders.
- Creating delivery-duration calculations.
- Preparing summary tables for dashboard reporting.

## Analysis and Excel Techniques

- Power Query data transformation
- Data cleaning and validation
- Multi-table data modelling
- Table relationships and joins
- PivotTables and PivotCharts
- Date and time calculations
- Delivery performance analysis
- Product category analysis
- Customer review analysis
- KPI reporting
- Interactive dashboard development

## Key Performance Indicators

The dashboard can include:

- Total orders
- Delivered orders
- Cancelled orders
- Order delivery rate
- Average delivery time
- Late delivery rate
- Average review score
- Total product sales
- Revenue by product category
- Orders by customer location

## Key Findings

*Insert verified findings from the completed Excel analysis.*

- **Order performance:** [Insert finding]
- **Delivery performance:** [Insert finding]
- **Late deliveries:** [Insert finding]
- **Product categories:** [Insert finding]
- **Customer reviews:** [Insert finding]
- **Geographical performance:** [Insert finding]

## Business Recommendations

Recommendations should be based on the results of the analysis. Potential areas for improvement include:

- Investigating sellers or regions associated with longer delivery times.
- Reviewing fulfilment processes where late deliveries are more frequent.
- Monitoring product categories with strong demand.
- Investigating low customer review scores.
- Improving delivery communication and customer service.
- Monitoring order cancellations and other unsuccessful order outcomes.
- 

## Disclaimer

This project is intended for educational and portfolio purposes. The dataset is historical and anonymised. The analysis reflects the available records and does not represent Olist's current operational performance.
