# ✈️ Aviation Flight Delay Analysis

## 📌 Project Overview

**Aviation Flight Delay Analysis** is a data analytics project focused on analyzing airline flight operations, identifying flight delay patterns, understanding cancellation trends, and evaluating airline performance.

The project uses aviation datasets containing flight details, airline information, and airport locations. It involves data cleaning, data transformation, exploratory data analysis, KPI development, and interactive dashboard creation using multiple data analytics tools.

The objective is to transform raw aviation data into meaningful business insights that can help understand flight operational performance and delay trends.

## 🎯 Project Objectives

- Analyze flight delay patterns across different airlines and airports.
- Compare weekday and weekend flight statistics.
- Identify monthly flight cancellation trends.
- Analyze flight delays across states and cities.
- Evaluate airline performance based on departure and arrival delays.
- Develop interactive dashboards and reports for business decision-making.

## 📂 Dataset Information

The project uses three CSV datasets:

| Dataset | Description |
|---|---|
| `airlines.csv` | Contains airline codes and airline names. |
| `airports.csv` | Contains airport names, cities, states, countries, and geographical coordinates. |
| `flights_part_1.csv` | Contains flight operational details and delay information. |
| `flights_part_2.csv` | Additional flight records split from the main dataset. |

**Dataset Domain:** Aviation  
**Dataset Format:** CSV  
**Dataset Size:** 10 lakh+ records (as specified in the project brief).

### Important Dataset Columns

- YEAR, MONTH, DAY
- DAY_OF_WEEK
- AIRLINE
- FLIGHT_NUMBER
- ORIGIN_AIRPORT
- DESTINATION_AIRPORT
- DEPARTURE_DELAY
- ARRIVAL_DELAY
- DISTANCE
- CANCELLED
- DIVERTED
- CANCELLATION_REASON

## 🛠️ Tools & Technologies

### 1. Microsoft Excel
- Data cleaning and preprocessing.
- Handling large datasets using the Excel Data Model and Power Pivot.
- Creating calculated columns and DAX measures.
- Pivot tables and Pivot charts.
- KPI development and interactive dashboard creation.

### 2. SQL (MySQL)
- Data extraction and manipulation.
- Filtering and sorting flight records.
- Joining airline, airport, and flight datasets.
- Aggregate functions and GROUP BY analysis.
- Subqueries and Common Table Expressions (CTEs).
- Window functions for analytical insights.

### 3. Power BI
- Data transformation using Power Query.
- Data modeling and relationship management.
- Creating calculated columns and DAX measures.
- KPI cards and interactive visualizations.
- Building analytical dashboards with slicers and filters.

### 4. Tableau
- Data visualization and exploratory analysis.
- Creating interactive charts and dashboards.
- Geographical analysis of flight delays.
- Comparing airline operational performance.
- Presenting analytical findings through visual storytelling.

## 📊 Key Performance Indicators (KPIs)

The project focuses on the following business requirements:

1. **Weekday vs Weekend Flight Statistics:** Analyze and compare the total number of flights operating on weekdays and weekends.

2. **JetBlue Airways Monthly Cancellations:** Calculate the total number of cancelled flights for JetBlue Airways on the first date of every month.

3. **Geographical Flight Delay Analysis:** Analyze flight delays on a weekly, state-wise, and city-wise basis, including airline details.

4. **Airline Performance Analysis:** Identify the number of airlines with no departure or arrival delays for flights covering distances between 2,500 and 3,000 miles.

## 🔄 Project Workflow

1. **Data Collection:** Gather airline, airport, and flight datasets in CSV format.
2. **Data Cleaning:** Handle missing values, inconsistent formats, and data quality issues.
3. **Data Transformation:** Prepare datasets for analysis and create required calculated fields.
4. **Data Modeling:** Establish relationships between flight, airline, airport, and calendar data.
5. **Exploratory Data Analysis:** Identify trends and patterns in flight operations.
6. **KPI Development:** Calculate key business metrics using SQL, Excel, and DAX.
7. **Data Visualization:** Develop dashboards using Excel, Power BI, and Tableau.
8. **Business Insights:** Interpret findings and communicate analytical results.

## 📈 Expected Business Outcomes

- Better understanding of airline delay patterns.
- Identification of cancellation trends.
- Comparison of weekday and weekend flight operations.
- Geographical understanding of flight delays.
- Evaluation of airline operational performance.
- Data-driven insights to support aviation business decisions.

## 📁 Repository Structure

```text
Aviation-Flight-Delay-Analysis/
│
├── Dataset/
│   ├── airlines.csv
│   ├── airports.csv
│   ├── flights_part_1.csv
│   └── flights_part_2.csv
│
├── Excel/
│   ├── Aviation_Analysis.xlsx
│   └── Dashboard/
│
├── SQL/
│   └── Aviation_Analysis.sql
│
├── PowerBI/
│   └── Aviation_Dashboard.pbix
│
├── Tableau/
│   └── Aviation_Dashboard.twbx
│
├── Screenshots/
│   └── Dashboard_Preview.png
│
└── README.md
```

*Note: The repository structure is a suggested organization. File names can be updated according to the actual files in the repository.*

## 💡 Key Learning Outcomes

- Practical experience working with large-scale datasets.
- Understanding of data cleaning and data modeling techniques.
- Hands-on experience with SQL queries and analytical functions.
- Developing dashboards and KPIs using Excel and Power BI.
- Creating interactive visualizations using Tableau.
- Translating business requirements into meaningful analytical solutions.

## 👨‍💻 Project Details

**Project Name:** Aviation Flight Delay Analysis

**Domain:** Aviation / Data Analytics

**Project Type:** End-to-End Data Analytics Project

**Tools:** Microsoft Excel, MySQL, Power BI, Tableau

**Dataset Format:** CSV

---

⭐ **If you find this project useful, feel free to explore the repository and share your feedback!**
