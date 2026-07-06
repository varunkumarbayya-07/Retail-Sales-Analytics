# Retail Sales Analytics
## Project Overview
This project analyzes retail sales data to uncover business insights using Python. It includes data cleaning, exploratory data analysis (EDA), data visualization, and an interactive dashboard to help understand sales performance, customer behavior, and profitability.
## Objectives
- Clean and preprocess the retail sales dataset.
- Perform exploratory data analysis (EDA).
- Create meaningful visualizations.
- Build an interactive dashboard.
- Generate business insights to support decision-making.
## Technologies Used
- Python
- Pandas
- Matplotlib
- Plotly
- Jupyter Notebook
- VS Code
- Git
- GitHub
## Dataset

The project uses the Superstore Sales dataset, which contains information about:

- Orders
- Customers
- Products
- Sales
- Profit
- Discounts
- Shipping Details
- Regions and Categories

The dataset is used to analyze sales performance, customer behavior, and business profitability.
## Project Structure

Retail-Sales-Analytics/
│
├── data/
│   ├── raw/
│   └── cleaned/
│       └── superstore_cleaned.csv
│
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_Visualization.ipynb
│   └── 04_Dashboard.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore.
## Data Cleaning

The following data cleaning steps were performed:

- Removed duplicate records.
- Removed leading and trailing spaces from text columns.
- Converted date columns to datetime format.
- Verified and corrected data types.
- Saved the cleaned dataset for further analysis.
## Exploratory Data Analysis (EDA)

The following analyses were performed:

- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Sales by Category
- Sales by Region
- Sales by Segment
- Top Customers
- Top Products
## Visualizations

The project includes the following visualizations:

1. Sales by Category
2. Profit by Category
3. Sales by Region
4. Sales by Segment
5. Top 10 Customers by Sales
6. Top 10 Products by Sales
7. Monthly Sales Trend
8. Monthly Profit Trend
9. Discount vs Profit
10. Sales Distribution
11. Quantity Distribution
12. Profit by Ship Mode
## Dashboard

An interactive dashboard was developed using Plotly to provide a quick overview of business performance.

The dashboard includes:

- Total Sales
- Total Profit
- Total Orders
- Total Customers
- Sales by Category
- Sales by Region
- Monthly Sales Trend
- Top 10 Products
- Top 10 Customers
- Discount vs Profit
## Key Business Insights

- Technology generated the highest sales among all categories.
- The West region achieved the highest sales performance.
- A small number of customers contributed significantly to total sales.
- Higher discounts were often associated with lower profits.
- Monthly sales trends revealed seasonal variations in business performance.
## Future Improvements

- Build a web-based dashboard using Streamlit.
- Add advanced forecasting models for future sales prediction.
- Integrate real-time sales data.
- Deploy the project on GitHub Pages or a cloud platform.
## Conclusion

This project demonstrates the complete data analytics workflow, from data cleaning and exploratory data analysis to visualization and dashboard development. It provides actionable business insights and showcases practical skills in Python, data analysis, and interactive reporting.
