# OPUS-100 English–Urdu Dataset (Task C1)

- **Source:** Hugging Face — `Helsinki-NLP/opus-100` (config: `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** Zhang, B., Williams, P., Titov, I., & Sennrich, R. (2020). Improving massively multilingual neural machine translation and zero-shot translation. *ACL 2020*.

## How to Download

### Using Hugging Face `datasets` (used directly in `C1_notebook.ipynb`)
```python
from datasets import load_dataset

en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
