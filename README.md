# Forex AI Prediction System

A machine learning-based Forex prediction and trading-signal system built with **Python, LightGBM, technical indicators, and historical Forex data**.

The system processes historical currency-pair data, generates technical-analysis features, trains a LightGBM classification model, evaluates its performance through out-of-sample testing and backtesting, and generates **BUY, SELL, or HOLD** signals for selected currency pairs.

> **Disclaimer:** This project is for educational and research purposes only. It is not financial advice and should not be used as the sole basis for real-money trading decisions.

---

## 🚀 Features

* Historical Forex data preprocessing
* Multiple currency-pair support
* Technical indicator generation
* LightGBM-based binary classification
* Chronological 80/20 train-test split
* Model performance evaluation
* Trading strategy backtesting
* Win rate and profit factor calculation
* Maximum drawdown calculation
* Equity curve visualization
* BUY / SELL / HOLD signal generation
* Stop Loss and Take Profit calculation
* Risk/Reward ratio support
* Model and feature metadata saving/loading

---

## 🧠 How It Works

The overall pipeline is:

```text
Historical Forex Data
        ↓
Data Preprocessing
        ↓
Technical Feature Engineering
        ↓
Train / Test Split
        ↓
LightGBM Model Training
        ↓
Model Evaluation
        ↓
Backtesting
        ↓
Forex Signal Generation
        ↓
BUY / SELL / HOLD
        ↓
Stop Loss & Take Profit
```

---

## 📊 Technical Features

The model uses the following features:

* Open
* High
* Low
* Close
* SMA 20
* SMA 50
* Distance from SMA 20
* RSI 14
* MACD
* MACD Signal
* ATR 14

### Target

The model predicts whether the closing price will increase over the next **3 days**.

```text
Target = 1 → Future close > Current close
Target = 0 → Future close <= Current close
```

---

## 🤖 Machine Learning Model

The project uses **LightGBM Classifier**.

Main configuration:

```text
n_estimators = 300
learning_rate = 0.03
max_depth = 6
subsample = 0.8
colsample_bytree = 0.8
random_state = 42
```

The dataset is divided chronologically:

```text
80% → Training
20% → Testing
```

A chronological split is used to maintain the time-series nature of Forex data.

---

## 📈 Model Evaluation

The system evaluates the model using:

* Accuracy
* Precision
* Recall
* F1 Score
* Classification Report
* Confusion Matrix

It also performs a simple out-of-sample trading backtest using the generated predictions.

### Backtesting Metrics

The backtesting section calculates:

* Total trading signals
* Win Rate
* Profit Factor
* Maximum Drawdown
* Cumulative Strategy Return
* Equity Curve

---

## 💹 Trading Signal Generation

The system generates signals based on the predicted probability of price increase.

```text
Probability >= 0.55
        ↓
      BUY

Probability <= 0.45
        ↓
      SELL

0.45 < Probability < 0.55
        ↓
   NO TRADE / HOLD
```

For BUY and SELL signals, Stop Loss and Take Profit levels are calculated using **ATR-based volatility**.

The default Risk/Reward Ratio is:

```text
1 : 1.5
```

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* LightGBM
* Joblib
* pandas-ta-classic
* Matplotlib
* Seaborn
* Google Colab
* Google Drive

---

## 📁 Project Structure

```text
Forex-AI-Prediction-System/
│
├── forex_signal_model.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

The trained model, feature metadata, processed test dataset, and original Forex dataset are kept outside the Git repository because they can be large and the notebook currently uses Google Drive for storage.

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Forex-AI-Prediction-System.git
cd Forex-AI-Prediction-System
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

The notebook is designed to run in **Google Colab**.

### 1. Upload the dataset

Place the required dataset in the root of your Google Drive:

```text
MyDrive/
└── ALL_PAIRS_DAILY_2005_present.csv
```

### 2. Open the notebook

Open:

```text
forex_signal_model.ipynb
```

in Google Colab.

### 3. Run the setup cells

The notebook will:

* Install required packages
* Mount Google Drive
* Load the dataset
* Preprocess the Forex data
* Generate technical indicators

### 4. Train the model

The trained model is saved to:

```text
MyDrive/
└── Forex_AI_System/
    ├── forex_lgb_model.pkl
    ├── feature_columns.json
    └── test_dataset.csv
```

### 5. Generate predictions

Example:

```python
query_forex_signal("EURUSD")
```

Other examples:

```python
query_forex_signal("GBPUSD")
query_forex_signal("USDJPY")
```

The system returns:

* Current price
* BUY / SELL / HOLD recommendation
* Model confidence
* Stop Loss
* Take Profit
* Risk/Reward ratio
* RSI
* ATR

---

## ⚠️ Limitations

This project is an experimental machine-learning system and has several limitations:

* Forex markets are highly dynamic and difficult to predict.
* The model relies primarily on historical price and technical features.
* Fundamental economic events are not included in the current pipeline.
* Transaction costs, spreads, slippage, and commissions are not fully modeled in the backtest.
* The current strategy is not a fully automated live-trading system.
* Backtesting performance does not guarantee future performance.

---

## 🔮 Future Improvements

Potential improvements include:

* Adding Forex fundamental/economic indicators
* Adding news and sentiment analysis
* Using more advanced time-series models
* Hyperparameter optimization
* Walk-forward validation
* Better risk-management techniques
* More realistic spread and transaction-cost modeling
* Multi-timeframe analysis
* Live Forex data integration
* Real-time prediction dashboard
* Automated trading integration with MetaTrader 5

---

## 📌 Project Status

**Status:** Experimental / Research Project

The current version focuses on historical-data-based prediction, model evaluation, backtesting, and Forex signal generation.

---

## 👨‍💻 Author

**Jamiur Rahman**

Computer Science & Engineering
Bangladesh

---

## 📄 License

This project is intended for educational and research purposes.
