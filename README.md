Customer Shopping Behavior Analysis
An end-to-end data analysis project exploring customer shopping patterns using transactional data from 3,900 purchases across multiple product categories.
Overview
This project uncovers insights into spending patterns, customer segments, product preferences, and subscription behavior to guide strategic business decisions.

Dataset

- Rows: 3,900 | Columns: 18
- Key features: Customer demographics, purchase details, shopping behavior (discounts, ratings, shipping)

Tech Stack

- Python — Data cleaning & EDA (pandas)
- PostgreSQL — Business queries & SQL analysis
- Power BI — Interactive dashboard

Project Workflow

1. Data Cleaning — Handled missing values, standardized column names, dropped redundant features
2. Feature Engineering — Created age_group and purchase_frequency_days columns
3. SQL Analysis — Answered 10 business questions including revenue by gender, customer segmentation, top products by category, and subscription behavior
4. Dashboard — Built an interactive Power BI dashboard with filters for subscription status, gender, category, and shipping type

Key Findings

- Male customers generated ~2× the revenue of female customers ($157,890 vs $75,191)
- 80% of customers fall in the "Loyal" segment (3,116 out of 3,900)
- Young Adults are the highest-revenue age group ($62,143)
- Only 27% of customers have active subscriptions, yet their average spend is comparable to non-subscribers
- Hat, Sneakers, and Coat have the highest discount dependency (~50%)

Business Recommendations

- Promote exclusive subscriber benefits to grow the 27% subscriber base
- Reward repeat buyers to accelerate movement into the "Loyal" segment
- Review discount policy on high-dependency products to protect margins
- Focus marketing on Young Adult and Middle-aged segments
