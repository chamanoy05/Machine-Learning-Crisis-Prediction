# Machine Learning for Early Prediction of Financial Crises

BSc thesis, Economics with Data Science, University of Cassino and Southern Lazio (2025-2026).
Supervisor: Prof. Mario Rosario Guarracino.

## Question
Can machine learning flag financial crises early, compared with logistic regression?

## Data
[Jordà-Schularick-Taylor Macrohistory Database](https://www.macrohistory.net/database/), licensed
[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
Cite: Jordà, Schularick and Taylor (2017), "Macrofinancial History and the New Business Cycle Facts",
NBER Macroeconomics Annual 31. The data is not included here: download it from the link above.

## Method
R and Quarto with tidymodels. Logistic Regression, Random Forest, XGBoost and KNN, on raw and engineered
features, evaluated with stratified 10-fold cross-validation repeated 5 times.

## Results (engineered features)
| Model | ROC AUC | Crisis years detected | Crisis precision |
|---|---|---|---|
| Random Forest | 0.708 | 64% | 6% |
| Logistic Regression | 0.635 | 57% | 5% |

Crisis detection and precision are computed from the confusion matrices, with crisis as the positive class.
The thesis text reports 69.5% "sensitivity" for Random Forest; that figure is the share of non-crisis years
correctly identified.

## Limitations
- Random cross-validation mixes past and future years, so scores are likely optimistic for real forecasting.
- Low precision means most warnings are false alarms.
