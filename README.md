# Group 6 Final Project: Job Change of Data Scientists

**Research question:** To what extent can demographic, educational, and professional characteristics predict a data scientist's likelihood of seeking a new employment opportunity, and which factors contribute most to this prediction?

**Dataset:** [HR Analytics: Job Change of Data Scientists](https://www.kaggle.com/datasets/arashnic/hr-analytics-job-change-of-data-scientists) (Kaggle)

## Repository Contents

This repository contains our data (training set and held-out reporting set), a descriptive analysis notebook, each member's individual modeling notebook, a final notebook that evaluates the best model on the reporting set, and our final report.

### Section 1: Software and Platform

- **Python:** 3.13 (Chloe's notebook was run on 3.12.3)
- **Jupyter notebooks** (.ipynb)
- **Packages:** pandas 2.3.3, numpy 2.4.3, scikit-learn 1.8.0, matplotlib 3.10.8, seaborn 0.13.2, PyTorch 2.14.1 (only used in Chloe's notebook)
- **Operating system:** macOS

```
pip install pandas numpy scikit-learn matplotlib seaborn torch
```

All notebooks read the data from `../data/`, so run them from inside the `NOTEBOOKS` folder. Chloe's notebook takes the longest to run, since its grid search trains 108 hyperparameter combinations × 5 folds.

### Section 2: Map of Documentation

```
team6-final/
├── README.md
├── final_report.pdf                      1-2 page report of our results
├── data/
│   ├── og_df.csv                         original Kaggle data (19,158 people)
│   ├── train_dataset.csv                 training set (15,326 people), used for all modeling
│   └── test_dataset.csv                  reporting set (3,832 people), only used in Final_Reporting_Set_Eval
├── NOTEBOOKS/
│   ├── Descriptive_Analysis.ipynb        summary statistics and exploratory plots (training set only)
│   ├── Student1_Namitha_Tholasi.ipynb    logistic regression and SVM
│   ├── Student2_Ethan_Ooi.ipynb          Random Forest and HistGradientBoosting
│   ├── Student3_Chloe_Wang.ipynb         PyTorch neural network (one-hidden-layer MLP), threshold optimization, permutation importance
│   └── Final_Reporting_Set_Eval.ipynb    compares CV results of all 5 models, fits the best (Random Forest), evaluates on the reporting set
└── OUTPUT/                               empty, all figures and tables are inline in the notebooks
```

### Section 3: Group Member Responsibilities

| Group Member | Assignment | Models | Notebook |
|---|---|---|---|
| Namitha Tholasi | Student 1 | Penalized Logistic Regression (Elastic Net) and Support Vector Machine (RBF kernel) | `NOTEBOOKS/Student1_Namitha_Tholasi.ipynb` |
| Ethan Ooi | Student 2 | Two ensemble methods: Random Forest (bagging) and Histogram-based Gradient Boosting (boosting) | `NOTEBOOKS/Student2_Ethan_Ooi.ipynb` |
| Chloe Wang | Student 3 | Neural network in PyTorch: Multi-Layer Perceptron (one ReLU hidden layer, sigmoid output) with a tuned classification threshold | `NOTEBOOKS/Student3_Chloe_Wang.ipynb` |
