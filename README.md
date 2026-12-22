# Stroke Prediction with Machine Learning

Comparison of eight classification algorithms for predicting stroke from patient health and demographic data.

## Context
Machine Learning Group Project in the scope of CS 251 Machine Learning course at the American University of Armenia.

**Team:** Milena Sargsyan (BSDS, AUA), Sona Avagyan (BSCS, AUA).

## Dataset
[Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) from Kaggle: 5,110 patients, 10 predictive features. Only 249 patients (4.9%) had a stroke.

## Approach
- Exploratory data analysis
- Median imputation of missing BMI values and encoding of categorical features
- Stratified 80/20 train-test split, with feature scaling for kNN, logistic regression and SVM
- Balanced class weights for logistic regression, decision tree, SVM and random forest

## Results (test set)

| Model | Accuracy | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 75.1% | 0.80 | 0.24 | 0.84 |
| Random Forest | 82.1% | 0.60 | 0.25 | 0.83 |
| Decision Tree | 65.3% | 0.84 | 0.19 | 0.82 |
| LDA | 94.9% | 0.10 | 0.16 | 0.82 |
| QDA | 87.9% | 0.42 | 0.25 | 0.81 |
| Naive Bayes | 86.6% | 0.46 | 0.25 | 0.80 |
| SVM | 75.5% | 0.72 | 0.22 | 0.79 |
| kNN | 95.0% | 0.02 | 0.04 | 0.61 |

We selected **logistic regression**: it had the highest ROC-AUC and caught 80% of stroke cases. Accuracy alone is misleading here, since predicting "no stroke" for everyone would score about 95%.

## Limitations
- Precision is low for all models, so there are many false positives.
- Hyperparameters were compared on the test set; cross-validation on the training set would give a less biased estimate.
- This is a course project, not a medical tool.

## How to run
1. Download the CSV from Kaggle into a `data/` folder.
2. `pip install -r requirements.txt`
3. `jupyter notebook Group_project.ipynb`, then run all cells.

📊 [Presentation slides](presentation.pdf)
