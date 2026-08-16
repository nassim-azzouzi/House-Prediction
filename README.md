# California Housing Price Prediction 🏠

A personal machine learning project where I practice data preprocessing, model evaluation, and compare a baseline linear model with a tree-based ensemble on the California Housing dataset.


## Results Summary

| Model | $R^2$ (Explained Variance) | MAE (Avg Error) | RMSE |
|---|:---:|:---:|:---:|
| **Linear Regression** | 57.58% | $53,320 | $74,558 |
| **Random Forest** | **80.51%** | **$32,754** | **$50,534** |



## Key Learnings

* **Linear Regression struggles with non-linear geography:** A linear model assumes a flat relationship across the state, missing local price clusters. It also generated impossible negative price predictions.
* **Random Forest captures spatial patterns naturally:** By combining `Latitude` and `Longitude` splits, the ensemble model easily isolates high-value coastal areas and cuts the average prediction error by over $20,500.
* **Dataset quirks matter:** Plotting residuals helped me spot the artificial $500,000 price ceiling present in the original dataset.
