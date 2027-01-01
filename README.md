# Data Cleaning, Classification Metrics and Polynomial Regression

This project presents a practical machine learning workflow using Python. It focuses on data quality, exploratory analysis, classification metrics and polynomial regression.

The notebook works with two different datasets.

The first dataset is used to demonstrate data cleaning and exploratory data analysis. It contains four numerical features and a binary target label. The analysis checks data quality, removes duplicate and incomplete records, detects outliers and studies the distribution of the target classes.

The second dataset is used to study a non-linear relationship between an input variable `t` and a target function `f(t)`. Polynomial regression models with different degrees are compared to identify a suitable model for representing the relationship.

The project is designed to show how raw data can be cleaned, analysed and transformed into useful statistical and machine learning insights.

---

## Project Objectives

The main objectives of this project are:

- Inspect the quality and structure of raw datasets
- Identify missing values and duplicate records
- Detect potential outliers using the IQR method
- Clean the data before performing analysis
- Explore feature distributions using charts
- Analyse the distribution of binary classes
- Calculate class probabilities
- Calculate Gini impurity
- Calculate entropy
- Calculate the misclassification rate
- Study relationships between numerical features
- Compare polynomial models with different degrees
- Evaluate a polynomial regression model
- Analyse model residuals
- Present the results using clear visualisations

---

## Project Workflow

The project follows a structured data analysis process:

1. Import the required Python libraries
2. Load the first dataset
3. Perform data quality checks
4. Detect and remove duplicate rows
5. Handle missing target labels
6. Detect and remove outliers
7. Explore the cleaned dataset
8. Calculate classification-related metrics
9. Load the second dataset
10. Explore the relationship between `t` and `f(t)`
11. Compare polynomial regression degrees
12. Train a degree-four polynomial regression model
13. Evaluate the model using regression metrics
14. Analyse the residuals
15. Create and save visualisations

---

# Dataset 1

## Dataset Description

The first dataset contains four numerical input features and one binary target label.

The input features are:

- `X1`
- `X2`
- `X3`
- `X4`

The target column is:

```text
Label
