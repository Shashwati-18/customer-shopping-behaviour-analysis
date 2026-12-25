# Customer Shopping Behaviour Analysis

An end-to-end data analytics project that explores how customers shop, what drives revenue, and where a retail business can improve. The project combines data cleaning in Python, stakeholder-focused SQL analysis in PostgreSQL, and an interactive one-page Power BI dashboard.

## Business Questions

- Which product categories generate the most revenue?
- Which individual products should the business stock more?
- How do sales change across seasons?
- What share of customers are subscribed?
- How do purchase amount and review ratings vary across customer groups?

## Dataset

The dataset contains shopping records for approximately **3.9K customers**, including age group, gender, category, item purchased, purchase amount, location, size, colour, season, review rating, subscription status, shipping type, discount applied, payment method and previous purchases.

## Tools Used

- **Python / Pandas** — data cleaning and consistency checks
- **PostgreSQL (pgAdmin)** — storing the cleaned dataset and answering stakeholder questions with SQL
- **Power BI** — interactive dashboard, KPI cards, slicers and visual analysis
- **Microsoft Excel** — initial data inspection

## Workflow

1. **Data cleaning:** checked the dataset for inconsistencies and standardised values.
2. **Missing values:** handled null values, including mean imputation for numeric fields.
3. **Database loading:** transferred the cleaned dataset into PostgreSQL using pgAdmin.
4. **SQL analysis:** wrote queries to answer stakeholder and vice-president-level questions about revenue, categories, products, seasons and customer behaviour.
5. **Dashboard:** built a one-page interactive Power BI dashboard with filters for subscription status, gender, category and shipping type.

## Dashboard Highlights

- KPI cards for number of customers, average purchase amount and average review rating
- Revenue by category
- Top 5 products by revenue
- Sales by season
- Subscription share: **27% subscribed, 73% not subscribed**
- Average purchase amount: **$59.76**
- Average review rating: **3.75**

## Key Observations

- **Clothing** is the highest-revenue category, followed by Accessories, Footwear and Outerwear.
- Sales are broadly stable across seasons, with **Summer slightly lower** than the other seasons, suggesting a possible seasonal promotion opportunity.
- Only **27% of customers are subscribed**, making subscription growth a potential revenue opportunity.
- The top products are close in revenue, so the business does not depend on one single hero product.

## Project Files

Project files such as the cleaned dataset, SQL queries and dashboard screenshots will be added to this repository.

Suggested structure:

```text
customer-shopping-behaviour-analysis/
├── data/
├── sql/
├── dashboard/
├── notebooks/
└── README.md
```

## Skills Demonstrated

Data cleaning, missing-value handling, exploratory data analysis, SQL querying, PostgreSQL, Power BI dashboard design, KPI reporting and translating data into business observations.

## Author

**Shashwati Aware**  
Final-year B.E. Artificial Intelligence and Data Science student  
GitHub: https://github.com/Shashwati-18  
LinkedIn: https://www.linkedin.com/in/shashwati-aware-933b26248/
