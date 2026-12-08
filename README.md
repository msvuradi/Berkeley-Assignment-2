project = What drives the price of a car?

## Overview
This project analyzes used-car listings to identify factors associated with asking prices and build a pricing model for a used-car dealership.

## Methodology
- Removed duplicate VINs while retaining listings without a VIN.
- Filtered implausible prices, model years, and odometer readings.
- Engineered vehicle age, miles per year, clean-title status, and a high-mileage indicator.
- Split the data into training and test sets (80/20).
- Compared an L2-regularized linear model with a HistGradientBoosting regressor, using log-transformed prices.
- Evaluated performance with MAPE, MAE, RMSE, and R².

## Results
The HistGradientBoosting model performed best on the test set:

| Model | MAPE | MAE | RMSE | R² |
|---|---:|---:|---:|---:|
| HistGradientBoosting | 24.49% | $3,065 | $5,604 | 0.8263 |
| L2-regularized linear model | 31.08% | $4,082 | $7,327 | 0.7030 |

Permutation importance identified vehicle age and odometer as the strongest measured price drivers. Use model estimates as pricing guidance, with additional review for unusual or high-value vehicles.

## Files
- dealership_model_evaluation.png`: model comparison and feature-importance charts.
- data/vehicles.csv`: input dataset
- images/crisp.png
- images/Kurt.jpeg
