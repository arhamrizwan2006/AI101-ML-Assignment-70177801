# XSum (Extreme Summarisation) Dataset (Task C2)

- **Source:** Hugging Face — `EdinburghNLP/xsum`
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** Narayan, S., Cohen, S. B., & Lapata, M. (2018). Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization. *EMNLP 2018*.
- **Licence:** MIT / BBC News research terms (per Hugging Face dataset card)

## How to Download

### Using Hugging Face `datasets` (used directly in `C2_notebook.ipynb`)
```python
from datasets import load_dataset

xsum = load_dataset("EdinburghNLP/xsum")
```
Subset sizes used in `C2_notebook.ipynb` (drawn with `SEED = 42`): `20,000` train / `1,000` validation / `1,000` test.
