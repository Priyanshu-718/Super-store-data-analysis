Sales Performance Dashboard using Power BI

This project presents an interactive Sales Performance Dashboard built using the Global Superstore dataset. The dashboard provides insights into sales, profit, discount patterns, and product performance across different regions, states, and categories.

Project Overview

The aim of the dashboard is to help business stakeholders identify high-performing and low-performing areas by analyzing sales and profit trends. The project consists of two report pages:

Overall Sales Summary Dashboard

Product and City Level Performance Dashboard

Dataset

Dataset used: Global Superstore Dataset (CSV format)

Contains fields like:
Order Date
State
City
Product Name
Category
Sub Category
Sales
Profit
Quantity
Discount

Key Features
Page 1: Sales Summary Dashboard

Total Sales
Total Profit
Total Quantity
Average Discount
Profit Margin

Sales by Sub Category
Profit by Region
Top 5 Products by Sales
Country and Quantity Map
State and Discount Map

Page 2: Product and City Performance

Top Cities by Quantity, Sales, and Average Profit
Bottom 10 Products by Sales
Profit by Sub Category

KPIs Used

Total Sales
Total Profit
Total Quantity
Average Discount
Profit Margin

DAX Measures

Total Sales = SUM(Orders[Sales])
Total Profit = SUM(Orders[Profit])
Total Quantity = SUM(Orders[Quantity])
Average Discount = AVERAGE(Orders[Discount])
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)

How Top 10 and Bottom 10 Products were Calculated

Top and bottom products were determined using the visual level filters in Power BI:
Product Name sorted by Sum of Sales
Filter type set to Top N with N set to 10

Navigation Buttons

Navigation between pages is enabled using action buttons.
Action set to Page Navigation and target set to the respective page.

Tools Used

Microsoft Power BI Desktop
Global Superstore Dataset
DAX for calculated measures

Project Goal

The goal is to help users identify sales trends, product performance, and geographical insights to support data-driven decisions such as discontinuing products, targeting regions, and optimizing category-wise sales strategies.

How to Use

Download the PBIX file
Open it in Power BI Desktop
Navigate using the buttons provided at the top
Interact with slicers and visuals to explore insights

Author

Priyanshu k Choubey
