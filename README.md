# Breast Cancer Diagnosis: Regression & Classification

Statistical analysis of the **Breast Cancer Wisconsin (Diagnostic)** dataset: 569 tumors described by 30 features computed from digitized images of cell nuclei (radius, texture, concavity, etc.).

The goal: find which features best separate **malignant** from **benign** tumors, and build a simple, interpretable classifier.

> University project (BUT Science des Données, semester 2), solo work by Ibrahim BENKHERFELLAH.
> The notebook is written in French.

## Key results

- **Best classifier**: logistic regression on 4 features (`radius_worst`, `concavity_worst`, `texture_worst`, `fractal_dimension_worst`): **95.61% accuracy** on the test set, **0 false negatives**, 2 false positives.
- **Two features almost do the job**: `radius_worst` + `texture_mean` already reach 95.61% accuracy, with 1 false negative. Adding more features does not raise accuracy, it only changes the type of errors.
- **Unsupervised check**: K-Means on the first two principal components finds two groups close to the real diagnosis (silhouette score 0.56), without using the labels.
- **Linear relations**: the multiple regression `concavity_mean ~ radius_mean + compactness_mean` reaches R² = 0.851.

In a medical setting, a false negative (telling a sick patient they are fine) is the costliest error, so models were compared on their confusion matrix, not only on accuracy.

## Method

1. **Exploratory analysis**: class balance, feature distributions by diagnosis, 2D and 3D scatter plots to spot discriminating features.
2. **Unsupervised classification**: PCA, then K-Means on the first two components, compared with the true diagnosis.
3. **Correlation and regression**: correlation matrix, Pearson test, simple then multiple linear regression.
4. **Logistic regression with exhaustive feature search**: every pair, triple and 4-tuple of features is trained on a train set and scored on a test set. The best combinations are compared through their confusion matrices.

## Limitations

Feature combinations were ranked on a single train/test split, and the best score is reported on that same split. This estimate is therefore optimistic. Cross-validation, or a separate validation set, would give a more reliable figure.

## Data

[Breast Cancer Wisconsin (Diagnostic)](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic), UCI Machine Learning Repository. A copy is stored in `data/data.csv`.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook breast_cancer_classification.ipynb
```

## License

All rights reserved: you can read this work, but copying or reusing it requires permission. See [LICENSE](LICENSE).
