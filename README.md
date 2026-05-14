# Project Title:
Hospital Cost Analysis & Patient Case Insights – New York State SPARCS Dataset
Project Description:
This project analyzes inpatient hospital discharge data from the New York State SPARCS (Statewide Planning and Research Cooperative System) dataset. The analysis focuses on understanding the relationship between different patient cases, hospital costs, charges, and key factors such as length of stay, severity of illness, and demographics across various counties in New York State.
Key Objectives:

Investigate cost and charge patterns across different hospital counties and case types
Analyze the impact of Length of Stay, Severity of Illness, and patient demographics on hospital costs
Identify high-cost case types (especially Multiple Significant Trauma and Pre-MDC)
Provide data-driven insights on cost efficiency and patient behavior

What I Did:

Performed extensive data cleaning and feature engineering (including creation of Total Revenue equivalent using charges vs costs)
Conducted Exploratory Data Analysis on costs by county, admission type, age group, and case severity
Built Linear Regression models to understand the relationship between Length of Stay and Total Costs
Created visualizations to show cost distribution, skewness, and key trends
Compared cost vs charge behavior between counties (e.g., Westchester, Monroe, Bronx)

Key Findings:

Hospital costs vary significantly by county and case type, with Multiple Significant Trauma and Pre-MDC cases being among the most expensive.
Length of Stay is a statistically significant predictor of Total Costs (each additional day increases cost by approximately $3,128 on average in trauma cases), but explains only ~32% of cost variation.
Clear differences exist between counties: some focus on high-volume lower-severity cases, while others handle more complex, high-cost cases.
Cost data is heavily right-skewed, with most cases having moderate costs and a small number of extreme high-cost cases driving up averages.

Technical Skills Demonstrated:

Data cleaning and feature engineering in Python (pandas)
Exploratory Data Analysis and visualization (Seaborn & Matplotlib)
Linear Regression using scikit-learn
Statistical interpretation (R-squared, p-values, skewness, kurtosis)
Deriving actionable insights from complex healthcare data

Business Impact & Recommendations:
Recommended that hospitals optimize resource allocation by better forecasting high-cost cases (especially trauma) and reviewing pricing strategies between charges and actual costs. Understanding cost drivers can help improve operational efficiency and financial planning across different counties.
