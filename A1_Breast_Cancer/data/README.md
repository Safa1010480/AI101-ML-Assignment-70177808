# Data: A1 Breast Cancer Wisconsin (Diagnostic)

- Source: UCI Machine Learning Repository, dataset id 17 (Wolberg, Street, Mangasarian). https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- No download needed: the notebook loads it with `sklearn.datasets.load_breast_cancer()`.
- 569 samples, 30 numeric features, no missing values.
- scikit-learn codes malignant as 0; the notebook recodes the target to malignant = 1, benign = 0.
- Licence: as stated on the UCI page.
