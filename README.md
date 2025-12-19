# Instacart Market Basket Analysis (Association Rules)

This project applies **association rules mining** to the Instacart Online Grocery Basket dataset and compares
two algorithms: **Apriori** vs **FP-Growth**.

## Dataset
Kaggle: "InstaCart Online Grocery Basket Analysis Dataset" (yasserh)

## Highlights
- End-to-end data mining pipeline (EDA → preprocessing → transformation → mining → evaluation)
- Feature selection by frequency filtering to reduce noise and runtime
- Rule evaluation using support, confidence, and lift
- Runtime + output comparison across algorithms
- Ethical considerations

## How to run
1. Put the dataset CSVs inside `data/`
2. Open `project.ipynb`
3. Run cells top-to-bottom

## Tech
Python, pandas, scikit-learn, mlxtend, Jupyter Notebook
