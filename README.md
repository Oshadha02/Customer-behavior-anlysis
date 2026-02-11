# Customer Shopping Behavior Analysis

This project analyzes customer shopping behavior using transactional data from **3,900 purchases** across multiple product categories. The goal is to uncover insights into **spending patterns, customer segments, product preferences, and subscription behavior** to support better business decisions.

---

## Project Highlights
- **Dataset size:** 3,900 rows × 18 columns  
- **Missing values:** 37 missing values in `review_rating`  
- **Work completed:**
  - Python data cleaning + feature engineering
  - SQL business analysis (10 key questions)
  - Power BI interactive dashboard

---

## Dataset Summary
The dataset includes:
- **Customer demographics:** age, gender, location, subscription status  
- **Purchase details:** item purchased, category, purchase amount, season, size, color  
- **Shopping behavior:** discount applied, previous purchases, purchase frequency, review rating, shipping type  

---

## Tools & Technologies
- **Python:** pandas (EDA, cleaning, feature engineering)
- **SQL:** analytical queries (revenue, segments, product ranking, etc.)
- **Power BI:** interactive dashboard (KPIs + visuals)

---

## Data Cleaning & Feature Engineering (Python)
Key steps performed:
- Checked structure and summary stats (`info()`, `describe()`)
- **Handled missing values:** filled missing `review_rating` using **median rating per product category**
- Renamed columns to **snake_case**
- Feature engineering:
  - `age_group` created by binning ages
  - `purchase_frequency_days` created from purchase behavior
- Removed redundancy:
  - Verified `discount_applied` vs `promo_code_used` and **dropped `promo_code_used`**
- Prepared the cleaned dataset for SQL analysis

---

## SQL Analysis (Business Questions)
The SQL analysis answers questions such as:
1. Revenue by gender  
2. High-spending discount users (discounted purchases above average spend)  
3. Top 5 products by average rating  
4. Standard vs Express shipping average spend comparison  
5. Subscribers vs non-subscribers (avg spend + total revenue)  
6. Most discount-dependent products (top 5 by discounted purchase %)  
7. Customer segmentation: New / Returning / Loyal  
8. Top 3 products per category  
9. Repeat buyers & subscriptions (>5 purchases vs subscription likelihood)  
10. Revenue by age group  

---

## Power BI Dashboard
The dashboard visualizes:
- Total customers
- Average purchase amount
- Average review rating
- Subscription split
- Revenue and sales breakdowns by category and age group

---

## Business Recommendations
- **Boost subscriptions:** improve benefits to increase subscription value  
- **Loyalty strategy:** retention matters most (large loyal segment)  
- **Smarter discounts:** use targeting/thresholds to protect margin  
- **Promote hero category:** clothing is the top revenue category; consider bundles to raise AOV  
- **Target high-value groups:** express-shipping customers spend more; tailor campaigns accordingly  

---

## Repository Structure
```text
.
├── data_cleaning_modeling.ipynb          # Python notebook (cleaning + analysis)
├── customer_shopping_behavior.csv        # Dataset
├── customer_behavior_power_bi.pbix       # Power BI dashboard
├── Customer_behavior_pdf.pdf             # Report (PDF)
├── Customer_behavior_word.docx           # Report (Word)
└── README.md                             # Project documentation

---

## How to Run (Quick Start)
1. Open `data_cleaning_modeling.ipynb` in Jupyter Notebook / VS Code.
2. Ensure the dataset file `customer_shopping_behavior.csv` is in the same folder.
3. Run cells top-to-bottom to reproduce cleaning + analysis.

---

## Notes
- If you want to view the dashboard without Power BI editing, check the report PDF for visuals.   

---

## Author
- Oshadha
