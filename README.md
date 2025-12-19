# Instacart Association Rules (Apriori vs FP-Growth)

This project mines association rules from real grocery orders (Instacart dataset) to discover products that are frequently bought together.
I compare **Apriori** and **FP-Growth** in terms of runtime and the rules they produce.

## Dataset
Kaggle dataset (yasserh): https://www.kaggle.com/datasets/yasserh/instacart-online-grocery-basket-analysis-dataset

The dataset files are **not included** in this repo because they exceed GitHub’s size limits.
To run the notebook, download the dataset from Kaggle and place the CSV files in a folder named `data/`.

Expected files inside `data/`:
- orders.csv
- order_products__prior.csv
- products.csv
- aisles.csv
- departments.csv

## How to run
Open `project.ipynb` and run the cells from top to bottom.

## Tools
Python, pandas, scikit-learn, mlxtend