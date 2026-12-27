# SLA License Insights: A Data-Driven Approach

## 1. Introduction
This project focuses on analysing New York State Liquor Authority (SLA) license application data using Python. The analysis explores application statuses, business categories, geographical distribution, and monthly trends to identify meaningful patterns and insights.

## 2. Dataset Overview
- **Dataset Name:** Current_SLA_Pending_Licenses.csv
- **Source:** [New York State Open Data](https://data.ny.gov/Economic-Development/Current-SLA-Pending-Licenses/f8i8-k2gm/about_data)
- **Original Dataset Size:** 3,103 rows × 16 columns
- **Cleaned Dataset Size:** 3,059 rows × 18 columns
- **Time Period:** 2023–2026

## 3. Problem Statement
The project aims to understand the distribution and trends of pending SLA license applications. By analysing application statuses, business categories, counties, and monthly patterns, the project seeks to identify areas with high application volumes and provide insights that support better monitoring and decision-making.

## 4. Project Objectives
- Analyse the distribution of application statuses.
- Identify the most common business categories.
- Examine application distribution across counties.
- Compare business categories with application statuses.
- Identify monthly application trends.
- Explore relationships and patterns within the dataset.
- Present meaningful insights through visualisations.

## 5. Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 6. Data Cleaning
The dataset was prepared for analysis through the following steps:
- Removed records with missing Received Date values.
- Replaced missing text values with "Unknown".
- Removed extra spaces from text columns.
- Standardised state names.
- Checked for duplicate records and duplicate Application IDs.
- Converted Received Date into datetime format.
- Created Received Year and Received Month columns for time-based analysis.

## 7. Exploratory Data Analysis (EDA)
The following analyses were performed:

1. Application Status Analysis
2. Business Category Analysis
3. County-wise Application Analysis
4. Statistical Summary
5. Business Category vs Application Status
6. County vs Application Status
7. Business Category vs County
8. GroupBy and Pivot Table Analysis
9. Correlation Analysis
10. Monthly Application Trends
11. Outlier Analysis

## 8. Data Visualisation
Visualisations were created using Matplotlib and Seaborn to present the findings clearly.

Key visualisations include:
- Application status distribution
- Business category distribution
- County-wise application distribution
- Business category and application status comparisons
- Monthly application trends
- Correlation heatmap
- Outlier analysis plots

## 9. Key Findings
- IntakeComplete has the highest number of applications, with 1,216 records, followed by Under Review with 1,043.
- Restaurants lead the business categories with 1,167 applications, followed by Grocery Stores with 904.
- New York County has the highest application volume with 627 records, followed by Kings County with 456 and Queens County with 356.
- Restaurants and Grocery Stores together account for approximately 67.7% of applications.
- November records the highest monthly application frequency, with 608 applications.
- IntakeComplete and Under Review show a strong positive correlation (0.99) across counties.
- Potential outliers were identified in the application timeline distribution.

## 10. Recommendations
1. Regularly monitor application status distributions.
2. Pay attention to Restaurants and Grocery Stores due to their high application volumes.
3. Monitor application activity in New York, Kings, and Queens counties.
4. Analyse monthly trends regularly to identify changes in application volume.
5. Improve application date accuracy and data completeness.
6. Repeat the analysis using updated datasets to track changes over time.

## 11. Conclusion
This project demonstrates how Python-based data cleaning, exploratory data analysis, and visualisation can transform raw SLA license application data into meaningful insights. The analysis highlights patterns in application statuses, business categories, geographical distribution, and monthly trends.

## 12. Project Details
- **Project Type:** Data Analytics | Exploratory Data Analysis (EDA)
- **Domain:** New York State Liquor Authority (SLA)
- **Language:** Python
