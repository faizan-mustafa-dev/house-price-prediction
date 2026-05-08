# 🏠 House Price Prediction ML Project

## 🎯 Problem Statement

The goal of this project is to predict house prices based on various features such as area, quality, number of rooms, and location. Accurate price prediction helps in real estate valuation and decision-making for buyers, sellers, and investors.

## 📌 Overview

This project builds a machine learning pipeline to predict house prices using regression models. It includes data preprocessing, feature engineering, exploratory data analysis (EDA), model training, evaluation, and model selection.

## 📊 Dataset
- Source: Kaggle House Prices Dataset  
- Number of Features: 29 selected features  
- Target Variable: SalePrice  
- Includes both numerical and categorical features  

## ⚙️ Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Joblib  

## 🧠 Machine Learning Models Used
Linear Regression
Ridge Regression
Lasso Regression
Polynomial Regression

## 🏆 Model Performance Comparison
Model	R² Score
Linear Regression	~0.906
Ridge Regression	~0.906
Lasso Regression	~0.906
Polynomial Regression	-388 (Severe Overfitting)

## 🏆 Best Model
Linear Regression was selected as the final model due to:
Best balance of performance and simplicity
Similar performance to Ridge and Lasso
High interpretability

## 📈 Workflow
1. Data Understanding  
2. Exploratory Data Analysis (EDA)  
3. Missing Value Handling  
4. Outlier Detection and Removal  
5. Feature Encoding (One-Hot Encoding)  
6. Feature Scaling (StandardScaler)  
7. Model Training  
8. Model Evaluation  
9. Model Comparison  
10. Final Model Selection  

## 🔍 Key Insights
House price is strongly influenced by Overall Quality and Living Area
Ridge and Linear Regression performed almost identically
Lasso did not significantly improve performance due to already well-prepared features
Polynomial Regression severely overfitted due to feature explosion
Feature scaling improved stability of regression models

## 📂 Project Structure
```
house-price-prediction/
│
├── data/
│   ├── raw/
│   ├── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_data_cleaning.ipynb
│   ├── 04_model_training.ipynb
│
├── src/
├── models/
├── reports/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 💾 Results Summary
Achieved ~90% R² score with Linear Regression
Ridge and Lasso showed similar performance
Polynomial Regression failed due to overfitting

## 🚀 Future Improvements
Deploy model using Flask API
Build interactive web UI for predictions
Try advanced models like XGBoost / Random Forest
Perform hyperparameter tuning

## 📊 Key Results Summary
- Best Model: Linear Regression  
- Final R² Score: ~0.906  
- Ridge and Lasso showed no major improvement  
- Polynomial Regression heavily overfitted  
- Feature scaling improved model stability  

## 📌 Author
Machine Learning Project — Built for learning and portfolio purposes.
