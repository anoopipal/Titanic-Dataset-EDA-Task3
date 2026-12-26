# Titanic Dataset – Exploratory Data Analysis (EDA) | Task 3

## Project Overview
This project performs Mini Exploratory Data Analysis (EDA) on the Titanic dataset as part of the Data Science with Python Internship – Task 3.

The main objective is to clean the dataset, analyze passenger survival patterns, and create meaningful visualizations using Python.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Dataset
The Titanic dataset contains passenger information such as:
- Passenger Class
- Gender
- Age
- Fare
- Family Information
- Embarkation Port
- Survival Status

**Dataset Size:** 891 Rows and 12 Original Columns.

## Data Cleaning
- Filled missing Age values using the mean.
- Removed the irrelevant Cabin column.
- Created AgeGroup column.
- Created FamilySize column using SibSp + Parch.

## Analysis Performed
1. Survival Rate by Age Group.
2. Survival Rate by Embarkation Port.
3. Survival Rate by Family Size.

## Visualizations
- Age Distribution Histogram.
- Correlation Heatmap.
- Survival by Family Size Bar Plot.

## Key Insights
- Overall survival rate was **38.38%**.
- Children had the highest age-group survival rate of **57.97%**.
- Cherbourg (C) had the highest embarkation-port survival rate of **55.36%**.
- Passengers with a family size of 3 had the highest survival rate of **72.41%**.

## Project File
`Titanic_EDA_Task3.ipynb`

## Learning Outcomes
- Understanding Exploratory Data Analysis (EDA).
- Handling missing values through imputation.
- Using Pandas groupby operations.
- Creating new features using feature engineering.
- Building visualizations using Matplotlib and Seaborn.
- Extracting meaningful insights from data.

## Conclusion
This project helped improve practical understanding of data cleaning, data analysis, feature engineering, and data visualization using Python.

---

**Internship:** Data Science with Python  
**Task:** Task 3 – Mini Exploratory Data Analysis (EDA)
