🏡 California Housing Price Prediction using Machine Learning
📌 Project Overview

This project aims to predict California housing prices using machine learning techniques. The analysis includes data preprocessing, feature engineering, exploratory data analysis (EDA), model training, hyperparameter optimization, and model evaluation.

The project was developed as part of a data science and machine learning study using Python.

📊 Dataset
Dataset: California Housing Prices
Source: Kaggle
Target Variable: Median House Value
🛠 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Missingno
Scikit-learn
XGBoost
📈 Data Preprocessing

The following preprocessing steps were applied:

Missing value detection
Median imputation
One-Hot Encoding
Outlier detection using IQR
Feature Engineering
Standardization (StandardScaler)

New features created:

Rooms per Household
Bedrooms per Room
Population per Household
📊 Exploratory Data Analysis

Visualizations include:

Histograms
Boxplots
Correlation Analysis
Scatter Plots
Geographic Distribution
Missing Value Analysis
🤖 Machine Learning Models

The following regression models were trained and compared:

Linear Regression
Random Forest Regressor
XGBoost Regressor

Hyperparameter optimization was performed using GridSearchCV.

📉 Model Performance
Model	R² Score
Linear Regression	0.63
Random Forest	0.82
XGBoost	0.82
🎯 Project Outcomes
Data cleaning and preprocessing
Feature engineering
Model comparison
Hyperparameter tuning
Performance evaluation
Machine learning workflow implementation
