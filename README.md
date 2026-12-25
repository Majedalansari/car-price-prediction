# 🚗 Car Price Prediction Using Machine Learning

## Project Overview

A Machine Learning project that predicts used car selling prices using Linear Regression and Random Forest Regression.

## Dataset

- 301 used car records
- Manufacturing year
- Present price
- Kilometers driven
- Fuel type
- Seller type
- Transmission
- Ownership history

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Machine Learning Models

- Linear Regression
- Random Forest Regression

## Model Performance

| Model | R² Score | MAE | RMSE |
|---|---:|---:|---:|
| Linear Regression | 0.8490 | 1.2162 | 1.8652 |
| Random Forest | 0.9662 | 0.5873 | 0.8825 |

## Key Improvements

- Improved R² score from 0.8490 to 0.9662.
- Reduced RMSE by approximately 52.7%.
- Reduced prediction errors.
- No negative prices predicted by Random Forest on the test set.

## Project Files

- [Original Model](Car_Price_Prediction.ipynb)
- [Improved Model V2](Car_Price_Prediction_V2.ipynb)

## Conclusion

Random Forest outperformed Linear Regression on the current test set and was selected as the better-performing model for this project.

## Author

Majed Alansari
