# Data Professional Survey Dashboard (Power BI)

This project analyzes survey data from data professionals using Power BI. The report combines data cleaning in Power Query, modeling and calculated logic with DAX, and interactive dashboard design to extract role-based salary and satisfaction insights.

## Project Files

- powerbi-survey-raw-data.xlsx: Source survey dataset.
- powerbi-survey-dashboard.pbix: Power BI report file with model, measures, and visuals.
- powerbi-dashboard-preview.png: Final dashboard snapshot.

## Dashboard Preview

![Data Professional Survey Dashboard](powerbi-dashboard-preview.png)

## Objectives

- Compare average salary across data roles.
- Analyze participant distribution by region.
- Understand favorite programming languages by role.
- Compare salary outcomes by gender.
- Evaluate satisfaction with work-life balance and salary.

## Data Preparation

Data was cleaned and prepared from Excel using Power Query and DAX-supported logic.

- Removed unwanted columns from the raw source.
- Handled salary ranges and discretized ranges into analysis-ready categories.
- Extracted and trimmed multi-response fields where entries included "Other" plus free text.
- Standardized responses so "Other" categories are grouped consistently across multiple fields.
- Built bins and groups for cleaner segmentation and better readability in visuals.

## Modeling and Analysis Work

- Used DAX for calculated logic and aggregation in the report.
- Summarized response categories such as programming language preferences.
- Applied grouping and categorization to improve comparability across roles and regions.
- Enabled drill-down behavior for deeper exploration in visuals.

## Dashboard Highlights

Based on the final dashboard snapshot:

- Total participants: 630
- Average age: 29.87
- Highest average salary among shown roles: Data Scientist (94K)
- Salary satisfaction score: 4.27 out of 10
- Work-life balance satisfaction score: 5.86 out of 10

## Visuals Included

- Average Salary per Role (bar chart)
- Favorite Programming Language by Role (100% stacked column chart)
- Participants Region (treemap)
- Salary Comparison by Gender (donut chart)
- KPI cards for total participants and average age
- Gauge charts for work-life balance and salary happiness

## Tools Used

- Microsoft Excel
- Power Query
- DAX
- Microsoft Power BI Desktop

## How to Use

1. Open the PBIX file in Power BI Desktop.
2. Ensure the Excel file path is accessible if data refresh is required.
3. Refresh data and explore visuals using filters and drill-down.

## Notes

- Insights reflect the available survey sample and applied transformation logic.
- This repository is intended for portfolio and learning purposes.