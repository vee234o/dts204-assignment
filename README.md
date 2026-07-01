# House Price Prediction — Simple Linear Regression

A simple linear regression model that predicts house sale prices from living area (sqft).

## Dataset

[House Sales in King County, USA](https://www.kaggle.com/datasets/harlfoxem/housesalesprediction) from Kaggle.

Download `kc_house_data.csv` and place it in the root of this repo before running the notebook.

## Project Structure

```
├── house_price_linear_regression.ipynb
├── kc_house_data.csv          # download from Kaggle (not tracked)
└── README.md
```

## What's covered

- Exploratory data analysis
- Train / test split (80/20)
- Training a linear regression model with scikit-learn
- Evaluation: R², MAE, RMSE
- Visualizations: regression line, predicted vs actual, residuals

## Requirements

```
pandas
numpy
matplotlib
scikit-learn
```

Install with:

```bash
pip install pandas numpy matplotlib scikit-learn
```

## Usage

```bash
jupyter notebook house_price_linear_regression.ipynb
```

## Results

| Metric | Test Set |
|--------|----------|
| R²     | ~0.49    |
| MAE    | ~$128K   |
| RMSE   | ~$197K   |

The model uses `sqft_living` as the only feature. Adding more features would improve accuracy.
