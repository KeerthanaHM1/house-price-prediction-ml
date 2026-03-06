# House Price Prediction using Machine Learning

## Project Overview
This project builds a regression model to predict house prices using various housing features such as area, bedrooms, bathrooms, stories, parking, and other attributes.

## Dataset
House Price Prediction Dataset  
https://www.kaggle.com/datasets/bhanupratapbiswas/house-price-prediction

## Project Steps
1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Data Preprocessing (Encoding and Scaling)
5. Model Training
6. Model Evaluation
7. Model Saving

## Models Used
- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Evaluation Metrics
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)

## Residual Analysis
Residual plots were used to analyze prediction errors and evaluate model performance.

## Best Model
Random Forest Regressor performed best for this dataset.

## Example Prediction

```python
import joblib
import pandas as pd

model = joblib.load("house_price_model.pkl")

sample = X_test[:1]

prediction = model.predict(sample)

print("Predicted Price:", prediction)
