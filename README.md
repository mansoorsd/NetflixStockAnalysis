# Netflix Stock Analysis

This repository contains a Jupyter notebook that analyzes historical Netflix (`NFLX`) stock data from 2002 to 2022. The notebook covers data inspection, basic cleaning, exploratory visualizations, year-based trend analysis, and a simple linear regression model that estimates the closing price from the opening price.

## Project Contents

- `netflix stock analysis.ipynb`: main notebook with the full analysis
- `pyproject.toml`: lightweight project metadata and dependencies

## Analysis Overview

The notebook is organized into the following sections:

1. Data loading
2. Data inspection and cleaning
3. Distribution analysis for opening and closing prices
4. Early-period stock snapshot
5. Monthly trend analysis for 2020
6. Overall time-series analysis across the full dataset
7. Linear regression modeling and evaluation

## Dataset

The analysis uses the Kaggle dataset:

- Dataset: `meetnagadia/netflix-stock-price-data-set-20022022`
- File used: `NFLX.csv`

The notebook currently loads the data from a Kaggle-style path and also includes a `kagglehub` download cell. If you run this locally, make sure the dataset is available and update the file path if needed.

## Requirements

- Python 3.9+
- Jupyter Notebook or Google Colab

Install the dependencies with:

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn kagglehub notebook
```

## Running The Notebook

1. Open `netflix stock analysis.ipynb` in Jupyter or Colab.
2. Ensure the dataset is accessible.
3. Run the cells in order.

## Notes

- This project is intended for exploratory analysis and basic modeling.
- The regression model is a simple baseline, not a production-grade forecasting system.
- The notebook uses only the `Open` price to predict the `Close` price, so its scope is intentionally limited.
