# 📈 Stock Price Predictor

> **Author:** Parthivendra Singh  
> **License:** MIT  
> **Tech Stack:** Python · TensorFlow/Keras · LSTM · Flask · yFinance · scikit-learn · Matplotlib

A full-stack machine learning project that predicts stock price trends using a Long Short-Term Memory (LSTM) deep learning model, wrapped in an interactive Flask web application.

---

## 🖥️ Demo

![Application Preview](OutPut.gif)

---

## 🧠 Project Overview

This project combines deep learning and financial data analysis to forecast stock price movements. It fetches real-time historical data from Yahoo Finance, trains/applies an LSTM neural network, and surfaces predictions alongside Exponential Moving Average (EMA) charts through a clean, dark-mode-capable web UI.

**Core workflow:**
1. Fetch historical OHLCV data for any stock ticker via `yfinance`
2. Compute 20-, 50-, 100-, and 200-day EMAs for trend analysis
3. Scale and sequence the data for LSTM ingestion
4. Load a pre-trained LSTM model (`stock_dl_model.h5`) and run inference
5. Render EMA charts and a prediction vs. actual chart in the browser

---

## 📁 Repository Structure

```
stock-price-predictor/
│
├── Dataset/
│   └── Data.md                    # Notes on dataset source (Yahoo Finance)
│
├── Models/
│   ├── Stock_Price_Prediction.ipynb   # Full model training notebook
│   └── stock_dl_model.h5              # Pre-trained LSTM model weights
│
├── Website/
│   ├── app.py                     # Flask application entry point
│   ├── requirements.txt           # Python dependencies
│   ├── stock_dl_model.h5          # Model copy used by the web server
│   ├── static/                    # Generated charts & cached CSV datasets
│   └── templates/
│       └── index.html             # Jinja2 HTML template (dark/light mode)
│
├── OutPut.gif                     # Demo animation
├── LICENSE                        # MIT License
└── README.md                      # This file
```

---

## ⚙️ Model Architecture

The LSTM model was trained on Google (`GOOG`) stock data from **2000 to 2025**:

| Layer | Type | Units |
|-------|------|-------|
| 1 | LSTM | 50 |
| 2 | Dropout | 20% |
| 3 | LSTM | 60 |
| 4 | Dropout | 30% |
| 5 | LSTM | 80 |
| 6 | Dropout | 40% |
| 7 | LSTM | 120 |
| 8 | Dropout | 50% |
| 9 | Dense | 1 (output) |

- **Input window:** 100 days
- **Normalisation:** MinMaxScaler → `[0, 1]`
- **Train / Test split:** 70% / 30%
- **Loss function:** Mean Squared Error (MSE)
- **Optimiser:** Adam

---

## 🚀 Getting Started

### Prerequisites

- Python 3.9+
- pip

### 1. Clone the Repository

```bash
git clone https://github.com/parthivendra/stock-price-predictor.git
cd stock-price-predictor
```

### 2. Install Dependencies

```bash
cd Website
pip install -r requirements.txt
```

### 3. Run the Web Application

```bash
python app.py
```

Open your browser and navigate to `http://127.0.0.1:5000`.

---

## 📊 Features

| Feature | Description |
|---------|-------------|
| **Any Ticker** | Enter any valid Yahoo Finance ticker (e.g., `AAPL`, `MSFT`, `TSLA`) |
| **EMA Charts** | Visualise 20 & 50-day and 100 & 200-day Exponential Moving Averages |
| **LSTM Forecast** | Side-by-side plot of actual vs. predicted closing prices |
| **Descriptive Stats** | Summary statistics table for the selected stock |
| **CSV Export** | Download the full fetched dataset as a CSV file |
| **Dark Mode** | Toggle between light and dark themes |
| **Responsive UI** | Mobile-friendly layout via Bootstrap 5 |

---

## 📓 Notebook

The full end-to-end machine learning pipeline — from data ingestion to model evaluation — is documented in:

```
Models/Stock_Price_Prediction.ipynb
```

Open it in [Jupyter](https://jupyter.org/) or [Google Colab](https://colab.research.google.com/) (GPU recommended for training).

---

## 🗃️ Data Source

Historical stock data is sourced live from **Yahoo Finance** via the `yfinance` library.

> See [`Dataset/Data.md`](Dataset/Data.md) for details.

---

## 📦 Dependencies

```
numpy
pandas
matplotlib
tensorflow
flask
yfinance
scikit-learn
```

Install all at once:

```bash
pip install -r Website/requirements.txt
```

---

## 📄 License

This project is licensed under the **MIT License**.  
Copyright © 2026 **Parthivendra Singh**  
See [`LICENSE`](LICENSE) for the full text.

---

## 🙋‍♂️ Author

**Parthivendra Singh**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/parthivendra-singh-1b0475285/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/parthivendra)
