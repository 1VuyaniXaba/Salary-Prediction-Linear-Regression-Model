# Salary-Prediction-Linear-Regression-Model
Linear regression model that predicts salary from years of experience, built with Python, pandas and scikit-learn. R² of 0.90 on the test set.
# Salary Prediction with Linear Regression

A simple linear regression model that predicts salary from years of experience, built with Python, pandas and scikit-learn.

## Dataset

`Salary_Data.csv` has 30 records with two columns: `YearsExperience` and `Salary`.

## How it works

1. Load the data with pandas.
2. Split it into 80% training and 20% testing (`random_state=42`).
3. Fit `LinearRegression` on the training data.
4. Predict salaries for the test data and evaluate the results.

## Results (6 test records)

| Metric | Value |
| --- | --- |
| R² score | 0.90 |
| Mean absolute percentage error (MAPE) | 7.75% |
| Mean squared error | 49,830,096.86 |
| Root mean squared error | about 7,059 |

Fitted line: `Salary ≈ 9423.82 × YearsExperience + 25321.58`

The script also prints "Accuracy", calculated as 100 − MAPE. With such a small test set, treat these figures as indicative.

## Run it

```bash
pip install -r requirements.txt
python Salary_Prediction.py
```

Run the command from the project folder so the script can find the CSV file.

## Author

Vuyani Ashley Xaba ([@1VuyaniXaba](https://github.com/1VuyaniXaba))
