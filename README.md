# Social Network Ads Prediction

Predicts whether a user will buy a product after seeing a social network ad, from their gender, age and estimated salary.

**Built with:** Python, Pandas, scikit-learn, Seaborn, Gradio

## Approach

1. Checked for missing values and duplicates, and dropped the user ID
2. Added an age-to-salary ratio feature
3. Built a pipeline with `StandardScaler` and `RandomForestClassifier`
4. Tuned it with 5-fold `GridSearchCV`
5. Wrote a small Gradio interface for trying predictions

## Results

The dataset has 400 rows; 80 were held out for testing.

| Metric | Score |
|---|---|
| Cross-validation accuracy, before tuning | 0.884 |
| Cross-validation accuracy, after tuning | 0.909 |
| Test accuracy | 0.875 |
| Test F1, purchased | 0.83 |

Best parameters: `n_estimators=200`, `max_depth=5`, `min_samples_split=5`.

## Run it

Open `social_network_ads_prediction.ipynb` in Google Colab, upload `Social_Network_Ads.csv` to `/content/`, and run the cells in order. The dataset is not included in this repository.
