# Movie-Box-Office-Revenue-Predictions
This project predicts movie box office revenue using machine learning. It uses pre-release information such as budget, runtime, genre, production details and release date to identify factors associated with box office revenue. Audience ratings, vote counts and popularity are explored during EDA but are excluded from the models because they are collected after release and would cause data leakage. The project follows a complete machine learning workflow: data exploration, preprocessing, feature engineering, missing-value imputation, feature selection, hyper-parameter tuning and final test-set evaluation.


Technologies and Libraries: Python 3, Jupyter Notebook/ Google Colab, Panda for data manipulation, NumPy for numerical computation, Matplotlib and Seaborn for visualisation, Scikit-learn for pipelines, feature selection, tuning and evaluation.


Data, Data Source: TMDB Raw Movie Dataset (2010-2025)-17978 Record| Zenodo, The analysis uses 'movies_raw.csv'(17978 rows x 16 columns).
Installation and Requirements: pip install pandas, lumpy, Matplotlib, Seaborn, scikit-learn, Jupyter or create a 'requirements.txt' containing: Pandas, NumPy, Matplotlib, Seaborn, scikit-learn


Model Evaluation: R^2 : proportion of revenue variation explained. RMSE: average error that penalises large misses more heavily. MAE: average absolute error in dollars. Training and validation R^2 are compared to detect overfitting. The final test set also reports R^2 on the log scale.


Key Results Final test-set performance: Random Forest: R^2 0.5728, RMSE $108.5M, MAE $35.8M, r^2 (log scale) 0.5608, Linear Regression: R^2 0.4579, RMSE $122.2M, MAE $41.3M, R^2(log scale), 0.5116. Lasso Regression: R^2 0.4553, RMSE $122.5M, MAE $41.3M, R^2 (log scale) 0.5114


Conclusion This project applies machine learning to movie box office revenue prediction using only pre-release information. Through EDA, careful handling of missing financial data, feature engineering, feature selection and hyper-parameter tuning, it shows that a tuned Random Forest generalises best on unseen movies, while the liner models give a simpler but weaker baseline.
