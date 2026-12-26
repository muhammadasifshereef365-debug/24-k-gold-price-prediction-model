# 🥇 Intelligent Indian Gold Price Prediction System

### A Confidence-Based, Multi-Model Approach to Predicting Gold Price Direction

## 🌟 Project Overview

This project aims to predict the **direction of Indian gold price movements** — whether gold prices are likely to increase or decrease on the next trading day.

Instead of focusing only on predicting the exact future price, our primary objective is to achieve reliable directional predictions.

The central idea is simple:

> If the predicted price movement is sufficiently large compared with the model's historical prediction error, there is a stronger indication that the actual price will move in the predicted direction.

To achieve this, we developed a multi-level prediction system combining time-series forecasting, regression models, prediction-error analysis, and broader financial market information.

---

## 💡 The Core Idea

Our system follows a hierarchical prediction strategy.

It first attempts to predict Indian gold prices directly. If the predicted movement is not sufficiently large relative to the model's observed prediction error, the system examines additional financial indicators.

This avoids relying blindly on a single prediction when the expected movement is too small or uncertain.

## 1. 🇮🇳 Direct Indian Gold Price Prediction — N-BEATS

The first level uses an N-BEATS deep learning model trained on historical Indian gold prices.

- **Model:** N-BEATS
- **Input:** Historical Indian gold prices.
- **Output:** Predicted next-day Indian gold price.
- **Objective:** Determine whether the next-day price is likely to increase or decrease.

### Our MAPE-Based Directional Decision Strategy

We evaluate the model using Mean Absolute Percentage Error (MAPE).

**MAPE formula:**

```text
MAPE (%) = (100 / n) × Σ |(Actual Price - Predicted Price) / Actual Price|
```

Where:
- `n` = Number of observations.
- `Actual Price` = Actual observed gold price.
- `Predicted Price` = Model's predicted gold price.

Suppose our model has an observed MAPE of approximately 2%.

Consider the following example:

| Parameter | Value |
|---|---:|
| Previous gold price | ₹1,30,000 |
| Predicted next-day price | ₹1,34,000 |
| Observed MAPE | 2% |
| Lower error-adjusted estimate | ₹1,31,320 |

Using the observed MAPE as an error margin:

```text
Lower Estimate = Predicted Price × (1 - MAPE / 100)
```

Therefore:

```text
Lower Estimate = 134000 × (1 - 0.02)
               = ₹1,31,320
```

Since even this lower estimate is above yesterday's price of ₹1,30,000, the predicted increase remains intact under this error-margin assumption.

This is the central principle behind our directional prediction strategy.

The system evaluates whether the predicted movement is sufficiently large compared with the model's observed error.

**We prioritize directional correctness over exact price accuracy.**

*Note: MAPE represents average historical prediction error, not a guaranteed maximum error or a statistically calibrated prediction interval. The error-adjusted range is an empirical decision heuristic that we evaluate against real-world observations.*

---

## 2. 🌍 International Gold Price and USD/INR Prediction

If the direct Indian gold prediction does not satisfy our directional confidence criterion, the system moves to the second level.

Indian gold prices are strongly influenced by two major external components:

1. International gold prices.
2. The USD/INR exchange rate.

The approximate relationship is:

```text
Indian Gold Price ≈ International Gold Price × USD/INR
                    + Local Costs, Duties and Taxes
```

We therefore use two independently trained models.

### International Gold Price Predictor

- **Model:** Linear Regression
- **Purpose:** Predict international gold price movements.
- **Role:** Provide an additional indicator of global gold-market direction.

### USD/INR Exchange Rate Predictor

- **Model:** Lasso Regression
- **Purpose:** Predict the INR value of one US Dollar.
- **Role:** Estimate the contribution of currency movements to Indian gold prices.

The outputs of these models are examined to assess whether international gold movements and currency movements support the expected Indian gold-price direction.

---

## 3. 🌐 Broader Market and Geopolitical Analysis

If the available statistical predictions still do not provide sufficient confidence, the system can incorporate recent external market developments.

Examples include:

- Geopolitical conflicts and wars.
- Sudden changes in crude oil prices.
- Inflation and interest-rate expectations.
- Global economic instability.
- Financial crises and unexpected market events.

These factors can influence gold demand and market sentiment.

For example, geopolitical uncertainty may increase demand for gold as a safe-haven asset. However, the direction and magnitude of the response depend on the broader economic environment.

This final level provides additional context when historical price patterns and the two external financial indicators are insufficient.

---

## 🔄 Overall System Architecture

```text
                Historical Indian Gold Prices
                            |
                            v
                    N-BEATS Model
                            |
                            v
                   Predict Next-Day Price
                            |
                            v
                  Evaluate MAPE-Based
                  Directional Criterion
                            |
                 +----------+----------+
                 |                     |
              Confident             Uncertain
                 |                     |
                 v                     v
          Accept Direction      International Gold
                                Price Prediction
                                        +
                                   USD/INR
                                Prediction Model
                                        |
                                        v
                              Evaluate Combined
                                Market Direction
                                        |
                              +---------+---------+
                              |                   |
                           Confident           Uncertain
                              |                   |
                              v                   v
                       Accept Direction     External Market
                                            & Geopolitical
                                               Analysis
                                                  |
                                                  v
                                           Final Assessment
```

The system is designed to distinguish between a confident prediction and an uncertain prediction rather than presenting every forecast as equally reliable.

---

## 📊 Model Performance

We use Mean Absolute Percentage Error (MAPE) to evaluate the average relative prediction error.

For an intuitive comparison, we calculate:

```text
MAPE-based Score = 100 - MAPE
```

| Model | MAPE | MAPE-based Score |
|---|---:|---:|
| 🇮🇳 Indian Gold — N-BEATS | 2.062535% | **97.937465%** |
| 🌍 International Gold — Linear Regression | 0.890940% | **99.109060%** |
| 💵 USD/INR — Lasso Regression | 0.295201% | **99.704799%** |

These are MAPE-based scores, not conventional directional accuracy percentages.

Our primary evaluation objective is to assess how reliably the system predicts the actual direction of gold price movements using real-world observations.

---

## 🎯 Why Directional Accuracy Matters More

Predicting an exact gold price is difficult because financial markets are affected by continuously changing conditions.

However, for many applications, correctly identifying whether the price will increase or decrease is more important than predicting the exact closing price.

Consider two possible predictions:

- **Prediction A:** ₹1,34,000 when the actual price is ₹1,33,500.
- **Prediction B:** ₹1,31,000 when the actual price is ₹1,33,500.

Prediction A has a smaller numerical error and correctly identifies the upward movement.

Our approach therefore emphasizes:

1. Correct prediction of price direction.
2. Sufficient separation between predicted and previous prices.
3. Evaluation of historical prediction errors.
4. Avoiding directional predictions when the estimated error could reverse the predicted movement.
5. Using additional financial information when the direct model is uncertain.

**The ultimate objective is to maximize directional prediction accuracy while maintaining meaningful prediction coverage.**

---

## 🛠️ Models and Technologies

| Component | Model / Technology |
|---|---|
| Indian Gold Price | N-BEATS |
| International Gold Price | Linear Regression |
| USD/INR Exchange Rate | Lasso Regression |
| Data Processing | NumPy, Pandas |
| Deep Learning | PyTorch |
| Statistical Modelling | Scikit-learn |
| Visualization | Matplotlib |
| Development | Python, Jupyter Notebook |

---

## 📂 Project Repositories

The project is divided into two repositories.

### 1. Model Training Repository

Contains the notebooks and source code used to train and evaluate:

- Indian gold N-BEATS model.
- International gold Linear Regression model.
- USD/INR Lasso Regression model.

**Training Repository:** [Add Training Repository URL]

### 2. Prediction Repository

Contains the trained models, preprocessing artifacts, and prediction notebook.

It loads the trained models and applies the multi-level prediction strategy to estimate the next-day Indian gold price direction.

**Prediction Repository:** [Add Prediction Repository URL]

---

## 🔬 Future Research and Improvements

- Improve directional accuracy through specialized time-series models.
- Calibrate prediction intervals using historical out-of-sample errors.
- Develop market-regime detection methods.
- Incorporate crude oil, inflation, and interest-rate data.
- Integrate news and geopolitical event analysis.
- Evaluate performance during sudden market disruptions.
- Optimize the relationship between prediction accuracy and coverage.
- Compare the hierarchical strategy against individual models through rigorous backtesting.

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes. Historical performance does not guarantee future results. Gold prices can change unexpectedly due to market conditions and external events.

Predictions are not guaranteed trading signals or financial advice.

---

## 🚀 Our Vision

**We are not simply trying to predict the price of gold. We are trying to identify its direction with the highest possible reliability by combining mathematical forecasting, historical prediction errors, and financial market information.**

*Time-Series Forecasting × Statistical Analysis × Financial Intelligence*
