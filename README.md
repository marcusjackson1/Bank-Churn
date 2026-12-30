# Bank Customer Churn Prediction
Which model best predicts which bank customers will leave, and why?

## Results
- Gradient boosting performed best on the test set (F1 0.637, ROC-AUC 0.890, PR-AUC 0.729).
- Logistic regression caught 38% of churners, compared with 56% for gradient boosting.
- Lowering the threshold to 0.30 raised cross-validated recall from 0.557 to 0.716.
- Age and number of products were the most important features.

## Data
Kaggle Playground Series S4E1 (synthetic data): https://www.kaggle.com/competitions/playground-series-s4e1
Download `train.csv` and place it where the notebook expects it.

## How to run
Run `pip install -r requirements.txt`, then run the notebook.
