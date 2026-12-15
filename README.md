# HR-EDA-python-project
Performed Exploratory Data Analysis (EDA) on an HR dataset using Python to analyze employee demographics, salary distribution, job satisfaction, performance, and employee attrition.
This repository contains my Python projects focused on HR analytics and employee data analysis. These projects demonstrate how I use Python to inspect, clean, analyse, and visualise structured employee datasets to answer business questions.
About the Projects
The main objective is to use Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn to understand employee information, explore workforce patterns, and communicate data-driven findings.
Project 1: HR Analytics – Employee Attrition Analysis
Dataset: hr_analytics_dataset_1000_employees(1).xlsx
Main worksheet: HR_Data
Dataset size: 1,000 employee records and 25 columns
Project Objective
Analyse employee data to understand workforce composition and explore patterns related to employee attrition, job satisfaction, work-life balance, overtime, training, and promotions.
Dataset Information
The dataset contains fields such as:
- Employee_ID and Employee_Name
- Age, Gender, and Marital_Status
- Department and Job_Role
- Education and Education_Field
- Location and Hire_Date
- Experience_Years and Tenure_Years
- Job_Satisfaction and Work_Life_Balance
- Performance_Rating and Overtime
- Training_Hours_Last_Year and Leaves_Taken
- Promotion_Last_5_Years
- Attrition and Employment_Status
- Exit_Date
Python Tasks and Analysis

1. Data loading and inspection
   - Load the Excel workbook using Pandas.
   - Inspect the dataset using head(), shape, info(), and describe().
   - Review column names and data types.

2. Data cleaning
   - Check missing values using isna().sum().
   - Check duplicate rows and duplicate Employee_ID values.
   - Convert Hire_Date and Exit_Date to datetime format.
   - Validate numerical and categorical columns.
   - Investigate unusual or constant values before using them in analysis.

3. Exploratory Data Analysis (EDA)
   - Analyse employee distribution by department, job role, location, age, and gender.
   - Calculate active and resigned employee counts.
   - Calculate the overall attrition rate.
   - Compare attrition across departments and locations.
   - Explore attrition patterns by overtime, job satisfaction, work-life balance, and promotion status.
   - Analyse training hours and leave patterns.

4. Data visualisation
   - Use Matplotlib and Seaborn to create charts.
   - Create bar charts for department-wise employee counts and attrition.
   - Use count plots to compare employee categories.
   - Visualise job satisfaction, overtime, and workforce distribution.

Verified Dataset Observations
- The dataset contains 1,000 employee records.
- It contains 856 active employees and 144 employees marked as resigned.
- The overall attrition rate is 14.4%.
- The Exit_Date field is blank for active employees.
- The salary fields have the same value across all records in the supplied file. Therefore, they should be treated as a data-quality issue and not used for salary comparisons until corrected.
Important: Attrition patterns are descriptive associations in this dataset. They do not prove that a particular factor caused an employee to leave.
