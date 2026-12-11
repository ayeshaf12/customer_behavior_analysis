Customer Shopping Behavior Analysis
End-to-end analysis of 3,900 customer purchases using Python (VS Code), SQL Server (SSMS), and Power BI to uncover spending patterns, customer segments, product preferences, discount behavior, and subscription insights for smarter business decisions.
Tools: Python · pandas · SQL Server · SQL Server Management Studio (SSMS) · Power BI
Table of contents
Project overview
Dataset
Tools and technologies
Workflow
Business questions and key findings
Power BI dashboard
Business recommendations
Project structure
How to run
Skills demonstrated
Author
License
Project overview
This project analyzes 3,900 customer purchases across product categories to understand how customers shop and where revenue comes from. It follows a complete analytics workflow: data cleaning and feature engineering in Python, structured business analysis in SQL Server, and an interactive dashboard in Power BI.
The analysis answers ten business questions covering revenue by gender and age group, high-value discount users, top-rated and discount-dependent products, shipping preferences, subscription behavior, customer segmentation, best-selling products by category, and repeat-buyer behavior.
Dataset
Item
Detail
Rows
3,900
Columns
18
Missing values
37 in Review Rating
Mean age
44.07 years
Mean purchase amount
$59.76
Mean review rating
3.75
Feature group
Fields
Customer demographics
Age, Gender, Location, Subscription Status
Purchase details
Item Purchased, Category, Purchase Amount (USD), Season, Size, Color
Shopping behavior
Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type, Payment Method
Tools and technologies
Tool
Purpose
Python (VS Code)
Data cleaning, exploration, and feature engineering with pandas
SQLAlchemy + pyodbc
Loading the cleaned data into SQL Server
SQL Server (SSMS)
T-SQL analysis answering ten business questions
Power BI Desktop
Interactive dashboard and visual reporting
Workflow
1. Data preparation in VS Code (Python / pandas)
Loaded customer_shopping_behavior_dataset.csv with pd.read_csv().
Explored the data with df.info() and df.describe(include='all').
Filled the 37 missing Review Rating values with the median rating of each product category.
Standardized column names to snake_case, for example purchase_amount_usd.
Created age_group with pd.qcut() using four labels: Young Adult, Adult, Middle-aged, and Senior.
Created purchase_frequency_days from frequency_of_purchases using the mapping below.
Verified that discount_applied and promo_code_used were identical, then dropped promo_code_used as redundant.
Loaded the cleaned data into the customer table in the customer_behavior database using SQLAlchemy and pyodbc.
Frequency of purchases
Days
Weekly
7
Fortnightly
14
Bi-weekly
14
Monthly
30
Quarterly
90
Every 3 months
90
Annually
365
2. Business analysis in SQL Server Management Studio
Ran ten T-SQL queries (Q1-Q10) against the customer table, using aggregation, GROUP BY, TOP, CASE, common table expressions (CTEs), and the ROW_NUMBER() window function. The full queries are in customer_shopping_behavior_dataset.sql.
3. Dashboard in Power BI
Built an interactive Customer Behavior Dashboard in Power BI Desktop from the cleaned data. See Power BI dashboard below.
Business questions and key findings
#
Business question
Key finding
Q1
What is the total revenue by gender?
Male: $157,890; Female: $75,191
Q2
Which discount users spent at or above the average purchase amount?
839 customers
Q3
Which are the top 5 products by average review rating?
Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Skirt 3.78
Q4
How does average purchase amount compare for Standard vs. Express shipping?
Express: $60.48; Standard: $58.46
Q5
Do subscribers spend more than non-subscribers?
No. Subscribers: 1,053 customers, $59.49 average, $62,645 revenue. Non-subscribers: 2,847 customers, $59.87 average, $170,436 revenue
Q6
Which 5 products have the highest share of discounted purchases?
Hat 50.00%, Sneakers 49.66%, Coat 49.07%, Sweater 48.17%, Pants 47.37%
Q7
How are customers segmented by previous purchases?
Loyal: 3,116; Returning: 701; New: 83
Q8
What are the top products in each category?
Category leaders: Jewelry (171 orders), Blouse (171), Jacket (163), Sandals (160)
Q9
Are repeat buyers (more than 5 previous purchases) likely to subscribe?
Repeat buyers: 958 subscribed vs. 2,518 not subscribed
Q10
What is the revenue contribution of each age group?
Young Adult: $62,143; Middle-aged: $59,197; Adult: $55,978; Senior: $55,763
Notes on interpretation:
Male customers generated more total revenue in Q1, while the Q5 result shows that subscribers do not spend more per purchase than non-subscribers.
In Q7, customers were segmented as New (1 previous purchase), Returning (2-10 previous purchases), and Loyal (more than 10 previous purchases).
Q8 ranks the top 3 products within each category using ROW_NUMBER(); the table above lists the leading product in each category.
Power BI dashboard
The Customer Behavior Dashboard (customer_shopping_behavior.pbix) presents the main results visually:
KPI cards: 3.9K customers, $59.76 average purchase amount, and 3.75 average review rating.
Subscription breakdown donut: 27% subscribers and 73% non-subscribers.
Revenue and sales breakdowns by product category and by age group.
Slicers for subscription status, gender, category, and shipping type.
<!-- Add a dashboard screenshot to the repository and uncomment the line below. -->
<!-- !Customer Behavior Dashboard -->
Business recommendations
Boost subscriptions: Promote exclusive benefits for subscribers, since subscribers currently do not spend more per purchase than non-subscribers.
Customer loyalty programs: Reward repeat buyers to move more customers into the Loyal segment.
Review discount policy: Balance the sales boost from discounts with margin control, especially for the most discount-dependent products.
Product positioning: Highlight top-rated and best-selling products in campaigns.
Targeted marketing: Focus efforts on high-revenue age groups and express-shipping users.
Project structure
customer_behavior_analysis/
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_shopping_behavior_dataset.sql
├── customer_shopping_behavior.pbix
├── customer_shopping_behavior_dataset.csv
└── README.md
Adjust the filenames above if the files in your repository are named differently.
How to run
Prerequisites
Python with pandas, SQLAlchemy, and pyodbc
SQL Server with SQL Server Management Studio (SSMS)
ODBC Driver 17 for SQL Server
Power BI Desktop
Steps
Install the Python packages:
   pip install pandas sqlalchemy pyodbc
Create a SQL Server database named customer_behavior.
In the notebook, set your SQL Server instance name, for example YOUR_SERVER\SQLEXPRESS, then run Customer_Shopping_Behavior_Analysis.ipynb in VS Code. This cleans the data and loads it into the customer table.
Open customer_shopping_behavior_dataset.sql in SSMS and run the Q1-Q10 queries against the customer_behavior database.
Open customer_shopping_behavior.pbix in Power BI Desktop to explore the dashboard.
Skills demonstrated
Data cleaning and exploratory data analysis with Python and pandas
Missing-value handling and feature engineering
Loading data into SQL Server with SQLAlchemy and pyodbc
T-SQL querying with aggregation, CTEs, CASE, and window functions
Customer segmentation and business-question-driven analysis
Interactive dashboard design in Power BI
Author
<!-- Replace the placeholders below with your name and profile links. -->
[Your Name]
GitHub: [your GitHub profile link]
LinkedIn: [your LinkedIn profile link]
License
<!-- Suggested: add an MIT LICENSE file to the repository and keep the line below. -->
This project is licensed under the MIT License. See the LICENSE file for details.
