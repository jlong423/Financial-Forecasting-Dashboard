# Financial-Forecasting-Dashboard
Financial Forecasting Dashboard

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/acdd8660-427b-489f-822c-b10992e4ba98" />

Overview<br>
The Financial Forecasting Dashboard is a Power BI project designed to analyze historical financial performance, compare actual results against budgeted targets, and project future financial outcomes. The dashboard combines Actuals, Budget, and Forecast Assumptions datasets to provide business stakeholders with actionable insights for planning and decision-making.

This project demonstrates data analytics, financial reporting, data modeling, and dashboard development skills commonly used by Data Analysts and Financial Analysts.

Project Objectives
Track Revenue, Operating Expenses, and Profit
Compare Actual vs Budget performance
Forecast future financial results
Identify financial trends and variances
Provide interactive reporting and drill-down capabilities
Support data-driven business decisions
Tools & Technologies
Power BI
Power Query
DAX (Data Analysis Expressions)
CSV Data Sources
Data Modeling
Dataset Structure
Actuals.csv
Contains historical financial transactions and performance metrics.

Column	Description
Date	Transaction Date
Revenue	Actual Revenue
Opex	Operating Expenses
Department	Business Unit
Region	Geographic Region
Budget.csv
Contains planned financial targets.

Column	Description
Date	Budget Period
BudgetRevenue	Planned Revenue
BudgetOpex	Planned Expenses
Forecast_Assumptions.csv
Contains growth assumptions used in forecasting calculations.

Column	Description
Year	Forecast Year
RevenueGrowthPct	Expected Revenue Growth
OpexGrowthPct	Expected Expense Growth
Data Model
The dashboard uses a star-schema style model:

Date Table <br>
    | <br>
    ├── Actuals <br>
    ├── Budget <br>
    └── Forecast Assumptions <br>
    
The Date Table serves as the central dimension table used for time intelligence calculations and filtering.

Key Metrics
Revenue
Measures total sales generated during the reporting period.

Total Revenue =
SUM(Actuals[Revenue])
Operating Expenses
Measures total business expenses.

Total Opex =
SUM(Actuals[Opex])
Profit
Calculates profitability.

Total Profit =
SUM(Actuals[Revenue]) -
SUM(Actuals[Opex])
Budget Variance
Measures performance against budget targets.

Revenue Variance =
[Total Revenue] -
SUM(Budget[BudgetRevenue])
Dashboard Features<br>
Executive KPI Cards<br>
Total Revenue<br>
Total Expenses<br>
Total Profit<br>
Budget Variance<br>
Trend Analysis<br>
Revenue Trends<br>
Expense Trends<br>
Profit Trends<br>
Forecasting<br>
Future Revenue Projections<br>
Future Expense Projections<br>
Forecasted Profitability<br>
Interactive Filtering<br>

Users can filter by:<br>
* Year<br>
* Month<br>
* Region<br>
* Department<br>
Business Questions Answered<br>
Is revenue meeting budget expectations?<br>
Which regions are driving profitability?<br>
How are expenses trending over time?<br>
What is the projected financial outlook?<br>
Are we expected to exceed or miss budget targets?<br>
Skills Demonstrated
Data Cleaning
Data Modeling
Financial Analysis
Business Intelligence Reporting
DAX Measure Development
Variance Analysis
Dashboard Design
Forecasting Techniques
Power BI Visualization
Dashboard Preview
Executive Summary
Add screenshot here

Revenue Analysis
Add screenshot here

Forecasting View
Add screenshot here

Future Enhancements
Scenario Analysis (Best Case / Worst Case)
Additional Forecast Years
Automated Data Refresh
Department-Level Forecasting
Forecast Accuracy Tracking

Author:
Justin Long

Aspiring Data Analyst focused on Power BI, SQL, Financial Analytics, and Business Intelligence solutions.

LinkedIn: https://www.linkedin.com/in/justin-long-4b39218b/ 
