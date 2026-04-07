# Excel-Sales-Dashboard-Analysis
Hands on Excel project showcasing data analysis, KPI development, and dashboard visualisation for customer and sales insights.

# Excel Mini Project – Customer, Sales & Delivery Analytics

## Overview
This project focuses on analyzing customer, product, order, and sales data using Microsoft Excel. The objective is to generate meaningful KPIs, perform data transformations, and build an interactive dashboard using pivot tables and charts.

## Dataset
- File: `M2S7_Excel_Mini_Project_data.xlsx`
- Contains customer, order, product, and delivery-related data.

## Key Operations Performed

### Data Cleaning & Transformation
- Created **Days to Deliver** column (Delivery_Date - Order_Date)
- Created **Amount** column (Price × Quantity)
- Generated **Discount_Percent** based on Coupon_Code:
  - FLAT8 → 8%
  - FLAT10 → 10%
  - FLAT15 → 15%
  - FLAT20 → 20%
  - DEL0 → 0% delivery charge
- Calculated:
  - **Discounted Amount**
  - **Amount with Delivery Charge**
- Combined **First_Name + Last_Name → Full_Name**
- Generated **Delivery_Status**:
  - Late
  - In Time
  - Before Time

## KPIs Generated

### Customer KPIs
- Total Unique Customers
- Highest Order Amount Customer
- Average Customer Age

### Order & Delivery KPIs
- Total Orders Placed
- Average Delivery Time
- Orders with Zero Delivery Charge

### Product KPIs
- Total Unique Products
- Most Ordered Product
- Product with Highest Sales (Post Discount + Delivery)

### Sales KPIs
- Total Sales Amount
- Total Discount Given
- Amount After Discount
- Final Amount (After Discount + Delivery)

## Visualizations (Using Pivot Tables & Charts)

- Top 10 Customers by Sales (Bar Chart)
- Top 7 Products Distribution (Donut Chart)
- City-wise Orders (Funnel Chart)
- City-wise Sales (Bar Chart)
- Coupon Usage Distribution (Pie Chart)
- Month & Gender-wise Sales (Clustered Bar Chart)

## Dashboard
An interactive Excel dashboard was created with:
- Filters (Slicers)
- Dynamic charts
- Clean layout for business insights

## Tools Used
- Microsoft Excel
  - Pivot Tables
  - Charts
  - Formulas
  - Data Cleaning Techniques

## Learning Outcomes
- Hands-on experience with Excel analytics
- Understanding business KPIs
- Data visualization techniques
- Dashboard building
