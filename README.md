📊 HR Workforce Analytics Dashboard – Power BI 
📌 Project Overview

This project consists of building a professional interactive HR dashboard using Power BI to analyze workforce data, employee retention, and turnover trends.

The objective is to transform raw HR datasets into a clean analytical data model, create advanced DAX KPIs, and design a multi-page interactive dashboard for decision-makers.

This project demonstrates key Data Analyst skills including:

Data cleaning and preparation

Data modeling using Star Schema

DAX calculations

Interactive dashboard design

Business-oriented HR analytics

📁 Dataset

The project uses two datasets:

1️⃣ People Data

Contains employee information such as:

Employee ID

Full Name

Gender

Race

Date of Birth

Marital Status

Education

Salary

Location (City / Country)

2️⃣ People Employment History

Contains employment-related data:

Department

Sub Department

Job Level

Manager hierarchy

Hire Date

Termination Date

Termination Type

Termination Reason

Remote / On-site status

🧹 Data Preparation

Data preparation was performed using Power Query.

Main steps included:

Importing CSV datasets

Cleaning missing or inconsistent values

Standardizing column formats

Creating calculated columns such as Age

Converting salary fields to Currency type

Normalizing employee status (Active / Inactive)

Cleaning manager hierarchy identifiers

Source tables were grouped into a Source Tables folder to keep the model organized.

🧱 Data Modeling

A Star Schema model was implemented to improve performance and analytical clarity.

Fact Table

People Fact

Contains measurable employee data used for analysis.

Dimension Tables

The following 8 dimension tables were created:

Dimension	Description
Department Dim	Department and sub-department information
Job Level Dim	Employee job levels
Termination Dim	Termination type and reason
Demographic Dim	Gender, race, and age group
Education Dim	Education level
Location Dim	City and country
Marital Dim	Marital status
Manager Dim	Manager hierarchy (Level 1 → Level 4)

Relationships were created using primary and foreign keys, ensuring proper filter direction and cardinality.

📐 Key DAX Measures

A dedicated _Measures table was created to store all DAX measures.

Main KPIs implemented:

All Employees

Total number of employees.

All Employees = COUNTROWS('People Fact')
Employees Left

Employees who have a termination date.

Employees Left =
CALCULATE(
COUNTROWS('People Fact'),
NOT(ISBLANK('People Fact'[Term Date]))
)
Headcount

Number of active employees.

Headcount =
CALCULATE(
[All Employees],
'People Fact'[Active] = "Yes"
)
Turnover Rate

Percentage of employees who left the company.

Turnover =
DIVIDE(
[Employees Left],
[All Employees]
)
Retention Rate

Percentage of employees retained.

Retention =
1 - [Turnover]
📊 Dashboard Pages

The dashboard contains three analytical pages.

1️⃣ Headcount Analysis

This page focuses on workforce distribution.

KPIs

Total Headcount

Visualizations

Headcount by Department

Headcount by Job Level

On-site vs Remote employees

Map of employees by City

Demographics:

Gender distribution

Race distribution

Age groups

Education level

Marital status

Filters (Slicers)

Age

Gender

Race

Department

Education

Job Level

Location

2️⃣ Retention Analysis

This page analyzes employee retention patterns.

KPIs

Overall Retention Rate

Starting Headcount

Ending Headcount

Visualizations

Retention by Department

Retention by Job Level

Slope Chart for retention comparison

This allows HR teams to identify departments with high or low retention rates.

3️⃣ Turnover Analysis

This page focuses on employee departures.

KPIs

Overall Turnover Rate

Visualizations

Turnover Trend (Line Chart)

Employees who left (Table)

Turnover by Department

Turnover by Job Level

Termination Type (Voluntary / Involuntary)

Termination Reason analysis

This helps organizations understand why employees leave.

🎛 Interactive Features

The dashboard includes several advanced interactive components:

Filter Panel

A custom slicer panel activated by a hamburger button.

Users can filter data by:

Age

Gender

Race

Department

Education

Job Level

Implemented using Bookmarks and Selection Pane.

Tooltips

A dedicated tooltip page shows additional information such as:

Employee Name

Hire Date

Salary

Salary values include conditional formatting to highlight high and low salaries.

Navigation

A Landing Page provides navigation buttons to access:

Headcount Analysis

Retention Analysis

Turnover Analysis

Buttons include hover effects for improved UX.

🎨 Dashboard Design

The dashboard follows professional design principles:

Limited color palette (Orange / Gray / White)

Clean layout structure

KPI cards placed at the top

Main charts centered

Secondary charts below

Consistent fonts and spacing

Minimal borders for modern design

🛠 Tools Used

Power BI

Power Query

DAX

Star Schema Data Modeling

🎯 Key Skills Demonstrated

This project demonstrates the following Data Analyst competencies:

Data cleaning and transformation

Analytical data modeling

DAX KPI creation

Interactive dashboard development

Business intelligence visualization

UX-oriented dashboard design

📂 Repository Contents
HR-Workforce-Analytics-Dashboard
│
├── data
│   ├── people_data.csv
│   └── people_employment_history.csv
│
├── dashboard
│   └── HR_Workforce_Analytics.pbix
│
└── README.md
📈 Business Value

This dashboard enables HR teams to:

Monitor workforce size and structure

Identify departments with high turnover

Analyze retention patterns

Understand demographic workforce trends

Support data-driven HR decisions

👨‍💻 Author

Data Analyst Project
Built as part of a Power BI Data Analytics training program."# HR-Workforce-Analytics" 
