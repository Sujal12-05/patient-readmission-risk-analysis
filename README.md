# Patient Readmission Risk Analysis

A Power BI dashboard analyzing 30-day hospital readmission risk across 70,000+ patient records (Diabetes 130-US Hospitals dataset), built with PostgreSQL for data processing and Power BI for visualization.

## Key Insight

Patients aged **90-100** with **9-13 medications** show the highest 30-day readmission risk (up to **14.95%**), notably higher than any other age band. Overall readmission rate across all 71,518 patients is **8.80%**.

## Dashboard

![Dashboard Screenshot](dashboard_screenshot.png)


## What's in this repo

- `/sql` — analytical SQL queries used to generate the summary tables (age-group breakdown, medication risk trend, top diagnoses, high-risk segment cross-tab)
- `/data` — cleaned dataset and query output CSVs used to build the dashboard
- `Patient_Readmission_Dashboard.pbix` — the Power BI dashboard file

## Approach

1. **Data cleaning**: Handled missing values, removed duplicates, and engineered a binary target variable for 30-day readmission from the raw Diabetes 130-US Hospitals dataset.
2. **Database design**: Loaded cleaned data into PostgreSQL and wrote 5 analytical SQL queries to surface risk patterns by age, medication count, and diagnosis.
3. **Dashboard**: Built an interactive Power BI dashboard with KPI cards, an age-based risk breakdown, a medication-risk trend line (filtered to reliable sample sizes), a top-10 diagnoses chart, and a high-risk segment table with conditional formatting.

## Tools

Excel · PostgreSQL · Power BI · SQL

## Author

Sujal Guttedar — [LinkedIn](https://linkedin.com/in/sujalguttedar)
