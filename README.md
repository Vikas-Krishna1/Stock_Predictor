# Stock Market Direction Predictor

A Python-based machine learning project that analyzes historical S&P 500 market data and uses a Random Forest classifier to estimate the direction of the next trading day's market close.

The project explores financial time-series data, feature engineering, supervised learning, and model evaluation through an interactive Jupyter Notebook.

## Overview

Stock Predictor implements an end-to-end machine learning workflow using historical market data retrieved through Yahoo Finance.

The model frames market prediction as a binary classification problem:

- **1 — Up:** The next trading day's closing price is higher than the current closing price.
- **0 — Not up:** The next trading day's closing price is unchanged or lower.

The goal is to explore whether historical market information can provide useful signals for classifying short-term market direction.

## Features

- Historical S&P 500 data retrieval using Yahoo Finance.
- Financial time-series preprocessing with Pandas.
- Exploration of historical market behavior.
- Feature preparation using OHLCV market data.
- Next-trading-day direction target construction.
- Random Forest classification.
- Model training and testing.
- Prediction generation and performance evaluation.
- Visual analysis using Matplotlib.

## Machine Learning Approach

### Data Source

The project retrieves historical S&P 500 index data using the Yahoo Finance ticker:

`^GSPC`

The notebook requests the available historical data and works with daily market observations.

### Input Features

The model uses standard market data fields:

| Feature | Description |
|---|---|
| Open | Opening index value |
| High | Highest index value during the session |
| Low | Lowest index value during the session |
| Close | Closing index value |
| Volume | Reported trading volume |

### Prediction Target

The target represents whether the next trading day's close is higher than the current close.

This transforms the problem into a binary classification task rather than attempting to predict an exact future index value.

### Model

The project uses Scikit-learn's `RandomForestClassifier` with the following configuration:

```python
RandomForestClassifier(
    n_estimators=200,
    min_samples_split=100,
    random_state=1
)
```

The model combines multiple decision trees to generate a classification based on historical market features.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Jupyter Notebook | Interactive development and experimentation |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations |
| yfinance | Historical market data retrieval |
| Scikit-learn | Random Forest classification |
| Matplotlib | Data visualization |

## Project Structure

```text
Stock_Predictor/
│
├── stock_trader.ipynb   # Main machine learning notebook
├── README.md            # Project documentation
└── .gitignore           # Files excluded from version control
```

## Getting Started

### Prerequisites

- Python 3.10 or newer recommended
- Git
- Jupyter Notebook or JupyterLab

### 1. Clone the Repository

```bash
git clone https://github.com/Vikas-Krishna1/Stock_Predictor.git
cd Stock_Predictor
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it:

**macOS / Linux**

```bash
source .venv/bin/activate
```

**Windows**

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install pandas numpy yfinance scikit-learn matplotlib jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `stock_trader.ipynb` and execute the notebook cells in order.

## Workflow

The notebook follows this general process:

```text
Yahoo Finance
     |
     v
Historical S&P 500 Data
     |
     v
Data Exploration
     |
     v
Preprocessing and
Target Construction
     |
     v
Random Forest Classifier
     |
     v
Market Direction Prediction
     |
     v
Model Evaluation
```

## Scope and Limitations

This is an educational machine learning project, not a production trading system.

Important limitations include:

- Historical patterns do not reliably predict future market behavior.
- Market conditions can change over time.
- Classification performance does not establish investment profitability.
- Model evaluation depends on the quality of the train/test methodology.
- The notebook does not constitute a live trading platform or automated execution system.

Future improvements could include walk-forward validation, additional technical indicators, probability calibration, benchmark comparisons, and more rigorous out-of-sample evaluation.

## Future Development

Potential extensions include:

- Moving averages and momentum indicators.
- RSI and MACD feature engineering.
- Hyperparameter optimization.
- Time-series cross-validation.
- Comparison with logistic regression and gradient boosting.
- Improved prediction reporting and visualization.
- A separate interactive application for exploring model results.

## Disclaimer

This project is intended for educational and research purposes only. It does not provide financial advice, investment recommendations, or guarantees of future market performance. Model predictions should not be treated as a basis for financial decisions.

## Author

**Vikas Krishna**  
GitHub: [Vikas-Krishna1](https://github.com/Vikas-Krishna1)
