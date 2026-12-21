# ML Mini-Projects — Scikit-learn

A set of end-to-end machine-learning mini-projects from data coursework at National Economics
University — solo work. Each notebook covers the full workflow: load → explore → prepare →
train → evaluate.

## Projects

| Notebook | Task | Models & metrics |
|----------|------|------------------|
| `Mini-project_1.ipynb` | Purchase prediction on the Social Network Ads dataset | Decision Tree & Random Forest classifiers, accuracy scoring |
| `Mini-Project 2-House_Price_Prediction.ipynb` | Regression on Melbourne housing prices | `RandomForestRegressor`, MAE and R² evaluation |
| `Mini-project 3-Insurance_Anti-Fraud_Detection.ipynb` | Insurance claim fraud detection | Decision Tree, Gaussian Naive Bayes, KNN and Random Forest compared with classification reports + confusion matrices |
| `navie.ipynb` | SMS spam detection (Naive Bayes) | `MultinomialNB` on raw text, accuracy + classification report |

## Datasets

Bundled with the notebooks so everything runs offline:

- `Social_Network_Ads.csv` — user demographics + purchase flag
- `melb_data.csv` — Melbourne house prices (~2,000 rows)
- `insurance_claims.csv` — vehicle insurance claims with fraud labels
- `spam.csv` — SMS messages labelled spam/ham

> Note: the CSV paths inside the notebooks are relative — run Jupyter from this folder.

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

> Coursework · National Economics University · solo projects
