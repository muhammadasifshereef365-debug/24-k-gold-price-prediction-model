# 🧠 Trained Models & Artifacts

This directory contains the trained machine learning and statistical models developed for the **Gold Price Prediction Project**.

Each model is independently trained and evaluated for a specific financial forecasting task. The saved model artifacts are used by the prediction pipeline to generate forecasts without requiring retraining.

---

## 📊 Model Collection

### 1. 🇮🇳 N-BEATS — Indian Gold Price Prediction

**Objective:** Predict the price of gold in the Indian market.

- **Model:** N-BEATS (Neural Basis Expansion Analysis for Time Series)
- **Target:** Indian Gold Price
- **Purpose:** Time-series forecasting of domestic gold prices.
- **Artifacts:**
  - Trained N-BEATS model checkpoint
  - Associated scaler for data preprocessing

The scaler is required to transform input data into the same scale used during model training and to reverse the transformation of predictions when necessary.

### 2. 💵 Lasso Regression — USD/INR Exchange Rate Prediction

**Objective:** Forecast the exchange rate of the Indian Rupee against the US Dollar.

- **Model:** Lasso Regression (L1 Regularization)
- **Target:** USD/INR exchange rate
- **Purpose:** Predict the INR value corresponding to 1 USD.
- **Artifact:** Serialized `.pkl` model file.

### 3. 🌍 Linear Regression — International Gold Price Prediction

**Objective:** Forecast the international market price of gold.

- **Model:** Linear Regression
- **Target:** International Gold Price
- **Purpose:** Estimate movements in the international gold market.
- **Artifact:** Serialized `.pkl` model file.

---

## 📁 Directory Structure

```text
models/
│
├── nbeats/
│   ├── model.keras
│   └── scaler.pkl
│
├── lasso/
│   └── dollar_inr_window30.pkl
│
├── regression/
│   └── international gold_model_linear_regression_window5.pkl
│
└── README.md
```


## ⚙️ Model Usage

The saved artifacts are intended to be loaded by the project's prediction pipeline.

The prediction notebook loads the trained models and their required preprocessing components to generate forecasts.

**No model retraining is required for standard inference**, provided the required model artifacts and compatible dependencies are available.

---

## 📌 Important Notes

- Each model addresses a different component of the gold-price forecasting problem.
- The N-BEATS model requires its associated scaler for consistent preprocessing and inverse transformation.
- The regression models must receive input features in the same format and order used during training.
- Model artifacts should be used with compatible library versions and preprocessing configurations.

---

**Project:** Gold Price Forecasting Using Time-Series and Statistical Learning Models

**Repository:** [Gold Price Prediction](https://github.com/asifshereef48)

