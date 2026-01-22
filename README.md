# Housing Price Prediction – End-to-End Machine Learning Project

## Problem Statement
Predict median house prices in California using demographic and geographic features.

## Dataset
California Housing Dataset  
Target variable: `median_house_value`

## Approach
- Data exploration and preprocessing
- Train–test split to avoid data leakage
- Feature engineering (imputation, scaling, encoding)
- Model comparison:
  - Linear Regression
  - Decision Tree
  - Random Forest
- Hyperparameter tuning using GridSearchCV
- Feature importance analysis
- Final evaluation on unseen test set

## Results
- Linear Regression RMSE: ~68K
- Decision Tree RMSE: ~68K (overfitting)
- Random Forest RMSE (final): ~48K

## Key Insights
- Median income is the strongest predictor
- Location significantly influences house prices
- Ensemble models generalize better

## Tech Stack
Python, NumPy, Pandas, Scikit-learn, Matplotlib

