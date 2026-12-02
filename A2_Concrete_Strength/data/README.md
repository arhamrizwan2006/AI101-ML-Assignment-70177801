# Concrete Compressive Strength Dataset (Task A2)

- **Source:** UCI Machine Learning Repository (Dataset ID: `165`)
- **URL:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation:** Yeh, I-Cheng (1998). *Concrete Compressive Strength*. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67.
- **License:** CC BY 4.0

## How to Download

### Option 1: Using `ucimlrepo` (used directly in `A2_notebook.ipynb`)
```python
from ucimlrepo import fetch_ucirepo

concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```

### Option 2: Manual Download
Download `Concrete_Data.xls` from the UCI repository URL above and place it inside this `data/` directory (ignored by Git via `.gitignore`).
