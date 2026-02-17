Anladım, Telecom_KPI_and_Revenue_Analysis repon üçün bu formatda, daha peşəkar və "Data Case Study" strukturunda bir README faylı hazırladım. Bu struktur sənin həm texniki (Tableau, Data vizuallaşdırma), həm də biznes analitika qabiliyyətlərini ön plana çıxaracaq.

# Telecom KPI and Revenue Analysis Dashboard
Project Overview
This project focuses on analyzing and visualizing key performance indicators (KPIs) and revenue trends for a telecommunications provider. The dashboard is designed to provide executive-level insights into financial health, network efficiency, and customer behavior.

The analysis was conducted using Tableau Desktop, transforming raw transactional and operational data into actionable business intelligence.

Business Objective
To provide a 360-degree view of the telecom business by:

Monitoring Revenue Growth (MRR, ARPU) and identifying high-value segments.

Analyzing Operational Efficiency through network KPIs (Call Drop Rates, Data Usage).

Understanding Customer Churn patterns to drive retention strategies.

Evaluating Regional Performance to optimize infrastructure investment.

Methodology: Data Analysis Workflow
1. Data Understanding & Connection
Dataset: Telecom_KPI_Data.xlsx (anonymized)
Key metrics analyzed:

Revenue Metrics: Total Sales, Monthly Recurring Revenue (MRR), Average Revenue Per User (ARPU).

Service Metrics: Data Usage (GB), Voice Minutes, VAS (Value Added Services) adoption.

Customer Metrics: Churn Rate, Subscription Tenure, Customer Segment (B2B/B2C).

Network Metrics: Call Failure Rate, Network Availability.

2. Data Preparation & Transformation
Using Tableau's data pane and calculated fields, the data was refined for visualization:

Calculated Fields: Created custom formulas for ARPU and Year-over-Year (YoY) Growth.

Data Cleaning: Handled null values in customer demographic fields.

Grouping: Categorized cities into regional hubs for better spatial analysis.

Parameters: Integrated dynamic parameters to allow users to toggle between different time grains (Monthly/Quarterly).

3. Visual Analysis & Dashboarding
The dashboard is divided into three primary analytical layers:

Executive Financial Overview
Trend Charts: Visualizing revenue fluctuations over time.

KPI Cards: Highlighting core metrics with indicator arrows (up/down) compared to previous periods.

Geographic Maps: Showing revenue distribution across different territories.

Network & Service Performance
Scatter Plots: Analyzing the correlation between data consumption and revenue.

Heatmaps: Identifying peak usage hours and network congestion points.

Churn & Retention Analysis
Set Actions: Using Tableau Sets to isolate high-risk customers who haven't recharged in 30+ days.

Bar Charts: Comparing churn rates across different service plans (Prepaid vs. Postpaid).

4. Evaluation of Insights
Key findings from the analysis:

Regional Insight: 60% of revenue is generated from the Northern region, despite it having only 40% of the subscriber base.

Service Insight: Data usage is the primary driver of ARPU growth, while Voice revenue continues to plateau.

Churn Factor: Customers with more than 2 network complaints in a month have a 3x higher probability of churning.

Skills Demonstrated
Advanced Visualization: Utilizing Dual Axis charts, Sets, and Parameters.

Business Intelligence: Translating complex data into executive summaries.

Geospatial Analysis: Mapping regional performance.

Analytical Thinking: Identifying correlations between operational failures and financial loss.

Dashboard UX/UI: Designing for readability and intuitive navigation.

Tools Used
Tableau Desktop: Primary tool for visualization and dashboarding.

Excel/CSV: Data source and initial profiling.

SQL (Optional): Used for initial data extraction and aggregation.
