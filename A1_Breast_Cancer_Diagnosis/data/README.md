# Breast Cancer Wisconsin (Diagnostic) Dataset (Task A1)

- **Source:** UCI Machine Learning Repository (Dataset ID: `17`) / `sklearn.datasets.load_breast_cancer()`
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1995). *Breast Cancer Wisconsin (Diagnostic)*. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B.
- **License:** CC BY 4.0

## How to Download

### Option 1: Using `scikit-learn` (used directly in `A1_notebook.ipynb`)
```python
from sklearn.datasets import load_breast_cancer

data = load_breast_cancer(as_frame=True)
X = data.data
# Note: sklearn encodes 0=malignant, 1=benign; remap so malignant=1 (positive), benign=0
y = (data.target == 0).astype(int)
```

### Option 2: Using `ucimlrepo`
```python
from ucimlrepo import fetch_ucirepo

bc = fetch_ucirepo(id=17)
X = bc.data.features
y = (bc.data.targets.iloc[:, 0] == "M").astype(int)
```
