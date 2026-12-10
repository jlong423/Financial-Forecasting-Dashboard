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
Year<br>
Month<br>
Region<br>
Department<br>

Business Questions Answered<br>
Is revenue meeting budget expectations?<br>
Which regions are driving profitability?<br>
How are expenses trending over time?<br>
What is the projected financial outlook?<br>
Are we expected to exceed or miss budget targets?<br>

Skills Demonstrated<br>
Data Cleaning<br>
Data Modeling<br>
Financial Analysis<br>
Business Intelligence Reporting<br>
DAX Measure Development<br>
Variance Analysis<br>
Dashboard Design<br>
Forecasting Techniques<br>
Power BI Visualization<br>
Dashboard Preview<br>


Revenue Analysis<br>
<img width="500" height="250" alt="Total Rev   Budget Rev" src="https://github.com/user-attachments/assets/ccc1429b-5153-454a-a7ea-e80633bff7e3" />

Revenue Variance<br>
<img width="500" height="250" alt="Rev Variance" src="https://github.com/user-attachments/assets/c550bd44-d3a4-4411-a084-9c8ec5dcedce" />

Future Enhancements<br>
Scenario Analysis (Best Case / Worst Case)<br>
Additional Forecast Years<br>
Automated Data Refresh<br>
Department-Level Forecasting<br>
Forecast Accuracy Tracking<br>

Author:
Justin Long

Aspiring Data Analyst focused on Power BI, SQL, Financial Analytics, and Business Intelligence solutions.

LinkedIn: https://www.linkedin.com/in/justin-long-4b39218b/ 
