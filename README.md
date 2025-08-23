# customer_behaviour_dashboard
An interactive dashboard analysing payment behaviour on Olist, a Brazilian eCommerce platform. Built in Power BI using real-world data sourced from Kaggle.

## 📊 Project Overview

This report explores payment trends and order behaviour using the **Payment Order Table** from Olist. The goal was to understand how customers pay, how many installments are used, and what patterns emerge across orders.

## 🔍 Analytical Process

This project is broken into three analytical stages:
1. **Payment Value by Type** – Which methods generate the most revenue?
2. **Sequential Payments by Type** – How often are multiple payment steps used?
3. **Installments and Order Behavior** – How do payment types vary across installment plans?

Each stage includes a visual breakdown, methodology, and insights to support marketing and operational decisions.

## Stage One: Payment Value by Type

This stage explores which payment methods contribute most to total revenue on the Olist platform.

### 🔍 Steps Taken
- Extracted data from the Payment Order Table (Kaggle)
- Converted CSV to Excel and verified data quality
- Imported into Power BI Desktop
- Aggregated `payment_value` by `payment_type`
- Filtered out undefined or irrelevant types

### 📊 Visualisation
![Stage One – Payment Value](Payment%20Type.png)

### 💡 Insights
- Credit cards account for the majority of total payment value
- Boleto and voucher payments contribute a smaller share of revenue
- Debit card usage is minimal

- ## Stage Two: Sequential Payments by Type

This stage analyzes the number of payment steps per order and how they vary by payment method.

### 🔍 Steps Taken
- Used the `payment_sequential` column to count payment steps
- Aggregated by `payment_type` to compare behaviour across methods
- Created a bar chart to visualise frequency of sequential payments

### 📊 Visualisation
![Stage Two – Sequential Payments](Payment%20Sequential.png)

### 💡 Insights
- Vouchers feature prominently in sequential payments, accounting for 13.2% of all payment steps
- Credit card and debit card payments are less frequent in multi-step transactions
- Voucher use may indicate installment behavior or promotional incentives

- ## Stage Three: Installments and Order Behavior

This stage explores the use of payment installments on Olist and how they vary by payment type.

### 🔍 Steps Taken
- Aggregated `order_id` by `payment_installments` and `payment_type`
- Filtered and grouped data to focus on relevant installment behaviors
- Created a stacked bar chart to visualise proportion of installments by payment method

### 📊 Visualisation
![Stage Three – Installments by Type](Payment%20Installments.png)

### 💡 Insights
- Vouchers are more common in one-shot payments compared to credit cards
- Credit cards designed for structured installment plans
- Strong potential for using vouchers as a marketing lever to boost spending



## 🛠️ Tools Used
- Power BI DAX, Desktop & Service
- Excel

## Data Source

This dashboard uses the Payment Order Table from the [Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), available on Kaggle.


## 👩‍💻 Author
**Doreen Olu Abara** - Junior Data Analyst with a passion for visual storytelling, stakeholder reporting, and data-driven service improvement.
