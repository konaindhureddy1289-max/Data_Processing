1)Problem Statement:
Given a raw customer dataset containing missing values,duplicate records,categorical variables,and numerical features on different scales.
The goal is to clean and preprocess the data so it becomes suitable for machine learning moddels.

2)Dataset Description: 
This dataset contains the following coloumns:
customer_id ->Unique id for cudstomer
age ->Customer age(contains missing values)
city ->Customer city(categorical,contains missing values)
gender ->Customer gender(categorical)
annual_income(Income in INR)

3)Tasks Performed:
Task 1: Data Cleaning
Filled missing values of age using median
Filled missing values of city by using mode
Remove the duplicate rows
4)Task 2: Encoding
Applied One-Hot Encoding on city
Applied Label Encoding on gender
Task 3:Feature Scaling
Applied MinMax Scaling
Applied Standardization

5)Technologies used:
Python
pandas
Numpy
scikit-learn

6)Output:
Cleaned data withoutt missing values
Duplicate free
Fully numerical
Scaled for machine learning

7)How to Run:
pip install pandas numpy scikit-learn
Run  in notebook:
jupyter notebook

8)Conclusion:
This demonstrate a complete data processing pipeline including cleaning,encoding,scaling,which is a critical step before machine learing models.
