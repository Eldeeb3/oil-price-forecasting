# Oil Price Forecasting

Forecasting daily Europe Brent crude oil prices in Python, comparing ARIMA, Prophet, and LSTM models.

## Dataset

- Daily Brent spot prices in USD per barrel, May 1987 to April 2025
- 9,636 daily records after cleaning
- File: `data/oil_prices.csv`

## What the notebook does

1. Loads the CSV, parses dates, sorts the records, and removes missing values
2. Plots the full price history
3. Splits the data by time: first 80% for training (7,708 rows), last 20% for testing (1,928 rows)
4. Trains ARIMA(5,1,0), Prophet, and LSTM models
5. Compares them using RMSE

## Results

| Model | RMSE (USD) | Forecast type |
|---|---|---|
| ARIMA (5,1,0) | 22.97 | Whole test period at once |
| Prophet | 82.23 | Whole test period at once |
| LSTM (60-day window) | 2.72 | One day ahead, using actual previous prices |

ARIMA had a much lower error than Prophet on the long-range forecast.

The LSTM result is not directly comparable with the other two. It predicts only the next day and sees the real prices from the previous 60 days, which is a much easier task.

## Limitations

- The LSTM scaler was fitted on the full dataset, so some test information reached the training step
- There is no simple baseline yet, such as using yesterday's price as the forecast

## Project structure

```
data/oil_prices.csv
notebooks/analysis.ipynb
outputs/oil_prices_trend.png
README.md
```

## How to run

```bash
git clone https://github.com/Eldeeb3/oil-price-forecasting.git
cd oil-price-forecasting
pip install pandas numpy matplotlib scikit-learn statsmodels prophet tensorflow jupyter
jupyter notebook notebooks/analysis.ipynb
```

## Tools

Python, pandas, NumPy, Matplotlib, scikit-learn, statsmodels, Prophet, TensorFlow/Keras, Jupyter Notebook
