# 🏗️ Gold Price Prediction — Model Training Repository

### Training the models behind our gold-price prediction system

Welcome to the **Model Training Repository** of our Gold Price Prediction Project!

This repository contains the source code, notebooks, and experiments used to develop and train the three machine learning models that power our gold-price prediction system.

Our approach combines deep learning and traditional statistical machine learning to model different factors influencing the Indian gold price.

---

## 🎯 Project Overview

Our system uses three independently trained models:

### 1. 🇮🇳 Indian Gold Price Predictor — N-BEATS

A deep learning model based on the **N-BEATS architecture**, trained to predict gold prices in the Indian market.

- **Model:** N-BEATS
- **Objective:** Predict Indian gold prices.
- **Approach:** Time-series forecasting.
- **Output:** Predicted Indian gold price.

### 2. 🌍 International Gold Price Predictor — Linear Regression

A Linear Regression model trained to forecast international gold prices.

- **Model:** Linear Regression
- **Objective:** Predict international gold prices.
- **Approach:** Regression-based prediction.
- **Output:** Predicted international gold price.

### 3. 💵 USD/INR Exchange Rate Predictor — Lasso Regression

A Lasso Regression model trained to predict the exchange rate between the US Dollar and the Indian Rupee.

- **Model:** Lasso Regression
- **Objective:** Predict the USD/INR exchange rate.
- **Approach:** Regularized regression.
- **Output:** Predicted INR value for 1 USD.




## ⚙️ Technologies Used

- **Python** — Main programming language
- **NumPy & Pandas** — Data processing and numerical computation
- **Scikit-learn** — Regression models and preprocessing
- **PyTorch** — Deep learning implementation
- **Matplotlib** — Data visualization
- **Jupyter Notebook** — Model development and experimentation

---

## 🔬 Training Workflow

Each model is developed and trained independently through its respective notebook.

The general workflow is:

1. Load and explore the historical dataset.
2. Clean and preprocess the data.
3. Perform feature engineering and prepare time-series inputs where required.
4. Train the corresponding machine learning model.
5. Evaluate model performance.
6. Save the trained model and required preprocessing artifacts.

The resulting model artifacts are used by our separate prediction repository.

---

## 🔗 Related Repository

The trained models are integrated into our main prediction system.

**Prediction Repository:** [Add your prediction repository URL here]

The prediction repository loads the saved models and combines their outputs to generate Indian gold-price predictions, including the associated confidence-interval analysis.

---

## 🚀 Purpose of This Repository

This repository focuses exclusively on **model development, training, and evaluation**.

It is kept separate from the prediction repository to maintain a modular and reproducible project structure.

- **Training Repository:** Develops, trains, and evaluates the models.
- **Prediction Repository:** Loads the trained models and performs predictions.

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes. Model predictions are based on historical data and statistical patterns. They do not guarantee future market movements and should not be treated as financial advice.

---

**Built with Python, Mathematics, Statistics, and Machine Learning.**
