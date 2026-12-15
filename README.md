# Sales Performance & Customer Satisfaction Analysis

An Excel project that cleans a messy 2023 sales sheet with Power Query and turns it into an interactive dashboard of sales by country, month and customer rating.

## Business Questions

- Which countries bring in the most sales?
- Which months and quarters are strongest and weakest?
- How are customers rating their orders, and does delivery time affect the rating?

## Dataset

- 101 orders from January to December 2023, across 5 countries: UAE, Kuwait, KSA, Egypt and Qatar
- Columns (in Arabic): customer name, email, phone, country, order date, delivery date, rating, sales
- Ratings: Excellent, Very Good, Good, Poor
- This is a practice dataset with synthetic customers, not real company data

## Workflow

### 1. Data Cleaning (Power Query)
- Standardized country names, for example unifying different spellings of KSA
- Trimmed extra spaces from text fields
- Converted date text into real dates for time analysis

### 2. Data Modeling (Pivot Tables)
- Built pivot tables by country, month, quarter and rating

### 3. Dashboard
- `DASHBOARD` sheet with 3 pivot charts: countries ranked by sales (bar), monthly sales (line) and rating split (pie)
- Slicers for country and rating, plus a timeline for order date

## Key Findings

| Metric | Value |
|---|---|
| Total sales | 60,578 |
| Orders | 101 |
| Average order value | ~600 |
| Top country | UAE, 26.5% of sales |
| Lowest country | Qatar, 12.3% of sales |

- **Country:** UAE (26.5%), Kuwait (23.0%) and KSA (20.8%) bring in about 70% of sales.
- **Seasonality:** Q3 was the strongest quarter (19,166) and Q4 the weakest (9,706). February (10,700) and August (9,953) were the peak months.
- **Satisfaction:** 50 of 101 orders were rated Excellent or Very Good, and 17 were rated Poor.
- **Delivery time and rating:** Orders rated Poor had the longest delivery time, a median of 91 days, against 20.5 days for Very Good orders.

## Data Quality Note

23 orders have a delivery date earlier than the order date. They were left out of the delivery-time analysis, so the delivery finding is based on 78 orders.

## Recommendations

- Look into delivery delays first, since they line up with the Poor ratings.
- Use Q3 and the February and August peaks to plan stock and campaigns.
- Review why Qatar sales are lower before investing more there.

## Tools

Excel · Power Query · Pivot Tables · Pivot Charts · Slicers · Timeline

## Files

- `Sales Performance & Customer Satisfaction Analysis.xlsx`: cleaned data (`Sales_2023`) and the dashboard (`DASHBOARD`)

## Author

**Hassan Kona**  
GitHub: [7aone00](https://github.com/7aone00)
