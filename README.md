# NBA Playoff Game Predictor

## Overview

This project uses machine learning to predict NBA playoff game outcomes using advanced team statistics collected through the NBA API.

The model was trained on 10 NBA seasons (2014-15 to 2023-24), covering 831 playoff games. Team performance metrics such as Offensive Rating, Defensive Rating, Net Rating, Pace, and True Shooting Percentage were engineered into predictive features and used to train a Logistic Regression classifier.

The final model achieved approximately **67% backtested accuracy** when predicting the 2024 NBA Playoffs using only historical data from previous seasons.

---

## Objectives

* Collect and process historical NBA playoff data
* Engineer meaningful basketball analytics features
* Train and evaluate machine learning models
* Explore which team metrics contribute most to playoff success
* Build a foundation for future sports analytics projects

---

## Technologies Used

* Python
* NBA API
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

---

## Dataset

### Playoff Games

* Seasons: 2014-15 through 2023-24
* Total playoff games: 831
* Data source: NBA API

### Team Statistics

Advanced team metrics used include:

* Offensive Rating (OFF_RATING)
* Defensive Rating (DEF_RATING)
* Net Rating (NET_RATING)
* Pace (PACE)
* True Shooting Percentage (TS_PCT)

---

## Feature Engineering

For each playoff game, home and away team statistics were merged and transformed into differential features:

* OFF_RATING_DIFF
* DEF_RATING_DIFF
* NET_RATING_DIFF
* PACE_DIFF
* TS_PCT_DIFF

These features represent the difference between home and away team performance metrics.

---

## Model

### Logistic Regression

The initial model was trained using Logistic Regression due to its interpretability and suitability for binary classification tasks.

Target variable:

* 1 = Home Team Win
* 0 = Home Team Loss

---

## Model Evaluation

### Backtesting Approach

To simulate a real-world prediction environment:

Training Seasons:

* 2014-15 to 2022-23

Testing Season:

* 2023-24 Playoffs

### Results

| Metric            | Result |
| ----------------- | ------ |
| Backtest Accuracy | 67.1%  |
| Test Games        | 82     |

---

## Key Findings

Feature importance analysis showed:

1. True Shooting Percentage Difference (TS_PCT_DIFF)
2. Net Rating Difference (NET_RATING_DIFF)
3. Defensive Rating Difference (DEF_RATING_DIFF)

were the strongest predictors of playoff game outcomes.

Pace Differential contributed relatively little predictive value.

---

## Visualizations

The project includes:

* Confusion Matrix
* Feature Importance Analysis
* Model Evaluation Metrics

---

## Future Improvements

Planned enhancements include:

* Rest day differential features
* Rolling last-10-game performance metrics
* Elo ratings
* Random Forest and XGBoost model comparisons
* Streamlit web application for live predictions
* Real-time playoff game prediction dashboard

---

## Disclaimer

This project was created for educational and portfolio purposes. Predictions are not intended for betting or financial decision-making.

<img width="792" height="470" alt="image" src="https://github.com/user-attachments/assets/3e6eaae0-2072-44ec-92b8-5bf7e604b38c" />
