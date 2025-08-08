# House Price Prediction - Advanced Regression

## Project Overview
This project tackles the Kaggle "House Prices: Advanced Regression Techniques" competition. The objective was to develop a regression model to accurately predict the sale price of houses based on 79 explanatory variables. A complete data cleaning, feature engineering, and modeling pipeline was constructed, culminating in an XGBoost Regressor model that achieved a Root Mean Squared Error (RMSE) of approximately $24,967.

## Key Features
* **Comprehensive Data Cleaning:** Handled over 19 features with missing data through strategic amputation and imputation.
* **Advanced Feature Engineering:** Transformed a dataset of mixed data types into a fully numerical matrix using one-hot encoding, expanding the feature set from 77 to 287 columns.
* **High-Performance Modeling:** Trained and evaluated a powerful XGBoost Regressor, a state-of-the-art model for tabular data.

## Methodology
1.  **Data Triage:** Identified and dropped columns with over 80% missing data.
2.  **Strategic Imputation:** Filled missing numerical data with the median and meaningful categorical data with the string 'None'.
3.  **Feature Translation:** Converted all categorical features into a numerical format using one-hot encoding (`pd.get_dummies`).
4.  **Model Training:** Trained an `XGBoost Regressor` on the cleaned and encoded data.
5.  **Evaluation:** Measured model performance using Root Mean Squared Error (RMSE).