# Concrete Compressive Strength Prediction

A machine learning regression project focused on predicting the compressive strength of concrete based on its constituent materials and curing age.

## Project Overview

This project explores different supervised machine learning regression algorithms to predict concrete compressive strength.

The objective is to understand how concrete composition influences compressive strength and evaluate the performance of different regression approaches.

## Dataset

- Total observations: 1,030
- Input features: 8
- Target variable: Concrete Compressive Strength (MPa)
- Missing values: None

### Features

- Cement
- Blast Furnace Slag
- Fly Ash
- Water
- Superplasticizer
- Coarse Aggregate
- Fine Aggregate
- Age

## Algorithms Implemented

- Linear Regression
- Stochastic Gradient Descent Regression
- Ridge Regression
- Lasso Regression

## Techniques Used

- Exploratory Data Analysis (EDA)
- Correlation Analysis
- Feature Scaling
- Feature Engineering
- GridSearchCV
- Cross-Validation
- Model Evaluation

## Evaluation Metrics

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Objective

To explore and compare regression algorithms while understanding the impact of preprocessing, regularization, hyperparameter tuning, and feature engineering on predictive performance.

## Model Performance Results

The following table compares the performance of different regression models on the test dataset using RMSE, MAE, and R² score.

### Feature-Engineered Models

| Model | RMSE ↓ | MAE ↓ | R² Score ↑ |
|---|---:|---:|---:|
| Linear Regression | 9.8716 | 7.8368 | 0.6218 |
| SGD Regression | 10.2211 | 8.1252 | 0.5946 |
| Ridge Regression | 9.8702 | 7.8356 | 0.6219 |
| Lasso Regression | **9.7845** | **7.7538** | **0.6285** |

### Best Performing Model

Among the four models evaluated, **Lasso Regression** achieved the best results, with an RMSE of 9.7845, MAE of 7.7538, and R² score of 0.6285.

Feature engineering and hyperparameter tuning helped improve Lasso Regression's performance compared to its original baseline.

*Note: Lower RMSE and MAE indicate better predictive accuracy, while a higher R² score indicates better explanatory performance.*
