# HR-Analytics-Dashboard
# HR Analytics Dashboard

## Project Overview

This project is a comprehensive HR Analytics solution built using **SQL, Python, and Power BI**. The goal of this project is to analyze employee attrition, salary trends, workforce distribution, and employee satisfaction through data cleaning, exploratory data analysis, and interactive dashboard visualizations.

The project demonstrates an end-to-end data analytics workflow, starting from raw data analysis in SQL and Python to building an interactive Power BI dashboard with DAX measures.

## Tools & Technologies Used

* **SQL** — Data querying and analysis
* **Python** — Data cleaning and exploratory analysis
* **Pandas, NumPy, Matplotlib** — Python libraries used
* **Jupyter Notebook** — Python analysis environment
* **Power BI** — Dashboard development
* **DAX** — KPI calculations and measures

## Project Workflow

1. Imported the HR employee attrition dataset.
2. Performed data cleaning and preprocessing using Python.
3. Wrote SQL queries to extract and analyze key business insights.
4. Created DAX measures for KPI calculations in Power BI.
5. Built a 3-page interactive dashboard for HR analysis.
6. Analyzed employee attrition, salary distribution, and satisfaction metrics.

## Key KPIs

* Total Employees
* Employees Left
* Active Employees
* Attrition Rate
* Average Salary
* Average Age

## Dashboard Pages

### Page 1: HR Analytics Dashboard

* Attrition by Department
* Attrition by Gender
* Attrition by Age Group
* Attrition by Job Role
* Attrition by Overtime
* Attrition by Education Field

### Page 2: Salary and Workforce Analysis

* Average Salary by Department
* Average Salary by Education Field
* Average Salary by Gender
* Average Salary by Job Role
* Average Salary by Age Group

### Page 3: Performance & Satisfaction Analysis

* Average Salary by Overtime
* Salary Distribution
* Average Job Satisfaction by Department
* Average Environment Satisfaction by Department
* Average Work-Life Balance by Department
* Salary Matrix by Department and Job Role

## DAX Measures Used

```DAX
Total Employees = COUNT(HR_Employee_Attrition[EmployeeNumber])

Employees Left = CALCULATE(COUNT(HR_Employee_Attrition[EmployeeNumber]), HR_Employee_Attrition[Attrition] = "Yes")

Active Employees = [Total Employees] - [Employees Left]

Attrition Rate = DIVIDE([Employees Left], [Total Employees], 0)

Average Salary = AVERAGE(HR_Employee_Attrition[MonthlyIncome])

Average Age = AVERAGE(HR_Employee_Attrition[Age])
```

## Key Insights

* The **Research & Development** department has the highest employee attrition.
* Employees working **overtime** show a higher attrition tendency.
* The **26-35 age group** has the highest attrition count.
* Salary varies significantly across different job roles and departments.
* Work-life balance and job satisfaction differ across departments.
* Education field has a noticeable impact on salary distribution.

## Repository Structure

```text
HR-Analytics-Dashboard/
│
├── HR_Analytics_Dashboard.pbix
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── HR_Analytics_SQL_Project.sql
├── HR Employee Attrition Analysis.ipynb
├── screenshots/
│   ├── Page1.png
│   ├── Page2.png
│   └── Page3.png
└── README.md
```

## Dashboard Screenshots

### Page 1: HR Analytics Dashboard

Add screenshot: `screenshots/Page1.png`

### Page 2: Salary and Workforce Analysis

Add screenshot: `screenshots/Page2.png`

### Page 3: Performance & Satisfaction Analysis

Add screenshot: `screenshots/Page3.png`

## How to Use

1. Download the `.pbix` file and open it in **Power BI Desktop**.
2. Explore the three interactive dashboard pages.
3. Review the SQL queries to understand the data extraction process.
4. Open the Jupyter Notebook to see the Python data analysis workflow.
5. Use the slicers and filters in Power BI to interact with the dashboard.

## Project Highlights

* Built a complete HR Analytics dashboard with **3 interactive pages**.
* Created multiple **DAX measures** for KPI calculations.
* Performed **SQL-based data analysis** for business insights.
* Used **Python** for data cleaning and exploratory analysis.
* Designed a professional Power BI dashboard with interactive visualizations.

## Author

**Ram Gopal**

Aspiring Data Analyst | SQL | Python | Power BI | Data Visualization

---

This project showcases my ability to perform **end-to-end data analysis**, including SQL querying, Python data processing, DAX calculations, and Power BI dashboard development.
