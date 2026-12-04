# S&P 500 Next-Day Direction Prediction

This project predicts whether the S&P 500 index will close higher on the next
trading day. It compares logistic regression and Random Forest with an
always-up baseline.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

## Run the final notebook

Open [the final notebook](notebooks/SP500_Final.ipynb) in Jupyter or VS Code,
select the `.venv` Python kernel, and run all cells in order. The notebook reads
the included `data/raw/sp500_index.csv` and handles data cleaning, feature
engineering, model training, and evaluation.

The notebook saves generated files under `data/processed/` and `outputs/`.

## Target

- `1`: the next trading day's closing price is higher than the current close.
- `0`: the next trading day's closing price is equal to or lower than the
  current close.

## Data split

The modeling rows are divided chronologically:

- 70% training
- 15% validation
- 15% test

Scaling is not applied to the full dataset. Models that require scaling must
fit the scaler using the training split only.
