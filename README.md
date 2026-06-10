# House Price Prediction Using Machine Learning

## Project Overview

This project aims to predict house prices based on various property features using Machine Learning techniques. The objective is to analyze the factors affecting house prices, build predictive models, and provide recommendations for customers based on property characteristics.

---

## Problem Statement

The real estate market is influenced by several factors such as house quality, living area, garage capacity, basement size, and construction year. The goal of this project is to develop a machine learning model that can accurately predict house prices and identify the most influential factors affecting property value.

---

## Objectives

### Task 1: Data Analysis

* Perform exploratory data analysis (EDA).
* Identify missing values, outliers, and feature relationships.
* Generate insights from the dataset.

### Task 2: Machine Learning Model

* Build multiple regression models to predict house prices.
* Compare model performance using evaluation metrics.
* Identify important features affecting house prices.

### Task 3: Customer Recommendations

* Provide recommendations based on price, area, and house features.
* Assist customers in making informed purchasing decisions.

---

## Dataset Features

The dataset contains various house-related attributes such as:

* Overall Quality
* Living Area (GrLivArea)
* Basement Area
* Garage Capacity
* Year Built
* Lot Area
* Number of Rooms
* Neighborhood
* Sale Price (Target Variable)

---

## Data Preprocessing

The following preprocessing techniques were applied:

* Handling missing values
* Outlier detection and treatment
* Log transformation of SalePrice
* Categorical variable encoding
* Feature selection
* Train-Test split

---

## Exploratory Data Analysis

EDA was performed to understand the data and identify key trends.

### Key Findings

* Overall Quality has a strong positive impact on house prices.
* Larger living areas are associated with higher selling prices.
* Houses with larger garages and basements tend to have higher market values.
* Newer houses generally command higher prices.

---

## Machine Learning Models

The following regression models were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. XGBoost Regressor

---

## Evaluation Metrics

The models were evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

## Model Comparison
| Model                   | MAE         | MSE          | RMSE        | R² Score   |
| ----------------------- | ----------- | ------------ | ----------- | ---------- |
| Linear Regression       | 0.00750     | 0.000196     | 0.01401     | 0.8219     |
| Decision Tree (Tuned)   | 0.01140     | 0.000224     | 0.01495     | 0.7974     |
| Random Forest (Tuned)   | 0.00754     | 0.000132     | 0.01148     | 0.8807     |
| XGBoost (Tuned)         | **0.00704** | **0.000114** | **0.01068** | **0.8967** |


---

## Feature Importance

Feature importance analysis revealed that the following features significantly influence house prices:

* Overall Quality
* Ground Living Area
* Garage Capacity
* Basement Area
* Year Built

These features play a major role in determining property value.

---

## Customer Recommendations

### Budget Buyers

* Consider houses with moderate quality ratings.
* Smaller living areas generally offer lower prices.
* Older properties may provide better affordability.

### Premium Buyers

* Focus on high-quality houses with larger living areas.
* Newer constructions tend to have higher market value.
* Properties with garages and basements provide additional value.

### Investment Buyers

* Prioritize properties with strong quality ratings and larger living spaces.
* Consider neighborhoods with higher appreciation potential.

---

## Challenges Faced

* Handling missing values in the dataset.
* Managing skewness in the target variable.
* Detecting and treating outliers.
* Selecting the most relevant features.
* Comparing multiple machine learning models.
* Preventing overfitting and improving model generalization.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Feature Engineering
5. Data Preprocessing
6. Model Building
7. Model Evaluation
8. Feature Importance Analysis
9. Customer Recommendations
10. Final Conclusion

---

## Conclusion

Multiple machine learning models were evaluated for house price prediction. XGBoost demonstrated the best performance by achieving the highest predictive accuracy and strongest generalization on unseen data. Feature importance analysis showed that house quality, living area, garage capacity, and basement size are the primary drivers of house prices.

The developed model can assist buyers, sellers, and real estate professionals in estimating property values and making data-driven decisions.

---
