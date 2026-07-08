# Real Estate Price Estimation with k-NN

This project explores a real estate dataset and builds a k-Nearest Neighbors (k-NN) classifier to categorize properties as high-value or standard-value based on housing features.

## Project Overview

The workflow in [real_estate_price_estimate_knn.ipynb](real_estate_price_estimate_knn.ipynb) includes:

- Exploratory Data Analysis (EDA)
- Data visualization and feature relationship analysis
- Data preprocessing and target creation
- k-NN model training and evaluation
- Hyperparameter tuning with Grid Search
- Performance metrics such as accuracy, confusion matrix, and ROC/AUC

## Files

- [real_estate_price_estimate_knn.ipynb](real_estate_price_estimate_knn.ipynb) — main analysis notebook
- [kNN_Real_Estate_Dataset_Sample.csv](kNN_Real_Estate_Dataset_Sample.csv) — sample dataset used in the notebook

## Requirements

Install the following Python packages before running the notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

1. Open the project folder in VS Code.
2. Launch Jupyter Notebook or VS Code Notebook support.
3. Open [real_estate_price_estimate_knn.ipynb](real_estate_price_estimate_knn.ipynb).
4. Run the cells sequentially.

## Dataset Description

The dataset contains housing-related attributes such as:

- longitude and latitude
- housing median age
- total rooms and bedrooms
- population and households
- median income
- median house value

## Notes

This notebook is intended as a practical example of supervised machine learning using the k-NN algorithm for classification tasks.
