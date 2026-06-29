# House Price Prediction using Machine Learning

## Overview
This project predicts house prices using machine learning regression models. It includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and prediction on new house data.

## Features
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature engineering
- Log transformation of the target variable
- Label encoding and feature scaling
- Model comparison
- House price prediction

## Models Used
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor (Best Model)

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

## How to Run
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
3. Open the Jupyter Notebook and run all cells.
4. Use the saved model (`house_price_model.pkl`) to make predictions on new data.

## Results
Gradient Boosting Regressor achieved the best overall performance among the evaluated models and was selected as the final model for house price prediction.
