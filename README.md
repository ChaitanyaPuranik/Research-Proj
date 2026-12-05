# White Wine Alcohol Prediction (Regression)

Predicting the alcohol content of white Vinho Verde wine from its physicochemical properties, using the [UCI Wine Quality dataset](https://archive.ics.uci.edu/ml/datasets/Wine+Quality) (white wine file).

**Notebook:** [`02_regression.ipynb`](02_regression.ipynb) (runs on Google Colab; it downloads the dataset automatically)

## Video Presentation

[PASTE YOUR YOUTUBE OR LOOM LINK HERE](PASTE-LINK-HERE)

## Abstract

This project predicts the alcohol content (% vol) of white Vinho Verde wine from its physicochemical properties, using the UCI Wine Quality dataset (4,898 samples, 3,961 after removing 937 duplicate records). Alcohol was treated as a regression target, with the remaining 11 variables as predictors. Fourteen regression algorithms were compared using 10-fold cross-validation on an 80/20 train/test split. The best individual models were Hist Gradient Boosting, SVR and Random Forest, which were then hyperparameter-tuned and combined into voting and stacking ensembles. The stacked ensemble performed best and achieved R² = 0.931, RMSE = 0.322 and MAE = 0.236 on the held-out test set. A mean-prediction baseline reached an RMSE of 1.23. Feature importance analysis showed that density was by far the strongest predictor, followed by residual sugar, consistent with the physical relationship between ethanol, sugar and density.

## Method summary

- Data cleaning: no missing values; 937 duplicate rows dropped before splitting.
- Preprocessing: `StandardScaler` inside a scikit-learn `Pipeline` (fit on training folds only).
- Model comparison: 14 regressors, 10-fold CV, metrics MAE / MSE / RMSE / R².
- Tuning: `RandomizedSearchCV` on the top 3 models.
- Ensembles: voting and stacking; final model chosen by CV RMSE.
- Evaluation: held-out test set, residual plots, permutation feature importance.

## Run it

Open `02_regression.ipynb` in Google Colab (or Jupyter) and run all cells. Requires `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `joblib`.

## License

MIT, see [LICENSE](LICENSE).
