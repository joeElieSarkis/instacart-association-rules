# Instacart Market Basket Analysis
## Association Rules Mining (Apriori vs FP-Growth)

This project applies **association rules mining** to real-world grocery transaction data from Instacart.
The goal is to discover **products that are frequently purchased together** and to compare two classic
frequent itemset mining algorithms:

- **Apriori**
- **FP-Growth**

The comparison focuses on:
- runtime performance,
- number of frequent itemsets and rules,
- rule quality (support, confidence, lift),
- and interpretability of the discovered patterns.

This repository contains the implementation for a **CENG 646 – Data Mining (Fall 2025)** course project.

---

## Dataset

**Instacart Online Grocery Basket Analysis Dataset**  
Source: Kaggle (uploader: yasserh)  
https://www.kaggle.com/datasets/yasserh/instacart-online-grocery-basket-analysis-dataset

The dataset contains anonymized grocery orders along with product, aisle, and department metadata.
It is well suited for market basket analysis and association rule mining.

### Data availability

The dataset files are **not included** in this repository because they exceed GitHub’s size limits.

To run the notebook, download the dataset from Kaggle and place the CSV files in a local folder named
`data/` (next to the notebook).

Expected files inside `data/`:
- `orders.csv`
- `order_products__prior.csv`
- `products.csv`
- `aisles.csv`
- `departments.csv`

---

## How to run

1. (Recommended) Create and activate a virtual environment.
2. Install dependencies:
```bash 
pip install -r requirements.txt
```
3. Open the notebook:
```bash
jupyter notebook project.ipynb
```
4. Run all cells from top to bottom.

## Project structure

- `project.ipynb`  
  Complete Jupyter notebook including:
  - introduction and problem context  
  - dataset description  
  - preprocessing and transformation  
  - association rule mining (Apriori and FP-Growth)  
  - evaluation and comparison  
  - ethical considerations  
  - concluding remarks  

- `requirements.txt`  
  List of required Python packages.

- `.gitignore`  
  Prevents committing large data files and notebook artifacts.

---

## Reproducibility notes

- Due to the large size of the original dataset, association rule mining is performed on a
  **reproducible sample of transactions**.
- All sampling steps use a fixed `random_state`.
- A short **hyperparameter sensitivity analysis** is included in the notebook to justify
  the chosen support and confidence thresholds.

---

## Tools and libraries

Python, pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, mlxtend

---

## Reference

Instacart Online Grocery Basket Analysis Dataset, Kaggle:  
https://www.kaggle.com/datasets/yasserh/instacart-online-grocery-basket-analysis-dataset


