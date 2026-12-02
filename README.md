# AI101-ML-Assignment-70177801

**Course:** AI-101 Introduction to Artificial Intelligence (Fall 2026)  
**Instructor:** Dr. Muhammad Awais (Department of Intelligent Systems, The University of Lahore)  
**Assignment:** Machine Learning on Three Data Modalities (Numerical, Mixed Numerical+Text, Unstructured Sequence-to-Sequence)

## Student Information

| Field | Details |
| :--- | :--- |
| **Student Name** | Muhammad Arham Rizwan |
| **Roll Number** | `70177801` |
| **Section** | `A` |
| **Graded Tasks (1 per pool)** | **`A2`**, **`B3`**, **`C2`** |
| **Bonus Tasks Completed** | **`A1`**, **`A3`**, **`B1`**, **`B2`**, **`C1`**, **`C3`** (All 9 tasks attempted) |
| **GitHub Repository** | https://github.com/arhamrizwan2006/AI101-ML-Assignment-70177801 |

---

## Tasks Overview, Results & Deliverables

| Pool | Task ID | Role | Title | Key Test-Set Result | Folder | Notebook | Report PDF (Target Path) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Pool A | **A1** | Bonus | Breast Cancer Diagnosis | SVM (RBF) CV F1 `0.9674`; Test F1 `0.9630` (30 feat) / `0.9756` (20 non-collinear); AUC `0.9927` | [A1_Breast_Cancer_Diagnosis/](A1_Breast_Cancer_Diagnosis/) | [A1_notebook.ipynb](A1_Breast_Cancer_Diagnosis/A1_notebook.ipynb) | [70177801_A1_Report.pdf](A1_Breast_Cancer_Diagnosis/report/70177801_A1_Report.pdf) *(pending)* |
| Pool A | **A2** | **Graded** | Concrete Compressive Strength | Gradient Boosting (Engineered 10) RMSE `4.251` MPa, MAE `2.818`, R² `0.9299` | [A2_Concrete_Strength/](A2_Concrete_Strength/) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177801_A2_Report.pdf](A2_Concrete_Strength/report/70177801_A2_Report.pdf) *(in progress)* |
| Pool A | **A3** | Bonus | Dry Bean Classification | SVM (RBF, `None`) Val Macro-F1 `0.9425`; Test Macro-F1 `0.9366`, Acc `0.9265` | [A3_Dry_Bean_Classification/](A3_Dry_Bean_Classification/) | [A3_notebook.ipynb](A3_Dry_Bean_Classification/A3_notebook.ipynb) | [70177801_A3_Report.pdf](A3_Dry_Bean_Classification/report/70177801_A3_Report.pdf) *(pending)* |
| Pool B | **B1** | Bonus | Fake Job Postings Detection | Linear SVM (Balanced) Val F1 `0.9160`; Test Fraud F1 `0.8478`, PR-AUC `0.9404`, Recall `0.9000` | [B1_Fake_Job_Postings/](B1_Fake_Job_Postings/) | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177801_B1_Report.pdf](B1_Fake_Job_Postings/report/70177801_B1_Report.pdf) *(pending)* |
| Pool B | **B2** | Bonus | Wine Review Score Prediction | Ridge (Combined, `alpha=1.0`) MAE `1.1476`, RMSE `1.4680`, R² `0.7746` | [B2_Wine_Review_Scores/](B2_Wine_Review_Scores/) | [B2_notebook.ipynb](B2_Wine_Review_Scores/B2_notebook.ipynb) | [70177801_B2_Report.pdf](B2_Wine_Review_Scores/report/70177801_B2_Report.pdf) *(pending)* |
| Pool B | **B3** | **Graded** | E-Commerce Clothing Ratings | Logistic Regression (Balanced) 5-class Macro-F1 `0.4930`, Acc `0.6341`, MAE `0.4501`; 3-class Macro-F1 `0.6579` | [B3_Clothing_Review_Ratings/](B3_Clothing_Review_Ratings/) | [B3_notebook.ipynb](B3_Clothing_Review_Ratings/B3_notebook.ipynb) | [70177801_B3_Report.pdf](B3_Clothing_Review_Ratings/report/70177801_B3_Report.pdf) *(pending)* |
| Pool C | **C1** | Bonus | English-to-Urdu NMT | BiGRU+Attn Beam(`k=4`) `5.16` BLEU / `20.09` chrF; `opus-mt-en-ur` `26.06` BLEU / `43.78` chrF | [C1_English_Urdu_Translation/](C1_English_Urdu_Translation/) | [C1_notebook.ipynb](C1_English_Urdu_Translation/C1_notebook.ipynb) | [70177801_C1_Report.pdf](C1_English_Urdu_Translation/report/70177801_C1_Report.pdf) *(pending)* |
| Pool C | **C2** | **Graded** | BBC XSum Summarisation | `t5-small` (Beam=4) ROUGE-1 `31.83`, R-2 `10.14`, R-L `24.67` (vs. BiGRU `16.26`, Lead-1 `16.99`) | [C2_News_Summarisation/](C2_News_Summarisation/) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70177801_C2_Report.pdf](C2_News_Summarisation/report/70177801_C2_Report.pdf) *(pending)* |
| Pool C | **C3** | Bonus | Flickr8k Image Captioning | ResNet-50 + Merge LSTM (`k=5` BLEU-4 `19.80`, `k=3` `19.78`) vs. EfficientNet-B0 (`k=3` `18.55`) | [C3_Image_Captioning/](C3_Image_Captioning/) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177801_C3_Report.pdf](C3_Image_Captioning/report/70177801_C3_Report.pdf) *(pending)* |

---

## Repository Structure

Each task folder follows the assignment layout:

```text
<TaskFolder>/
├── <TaskID>_notebook.ipynb          # Executed Jupyter notebook with all outputs saved
├── data/README.md                   # Dataset access & download instructions (raw data excluded via .gitignore)
├── figures/                         # Exported high-resolution EDA & evaluation plots
└── report/
    ├── 70177801_<TaskID>_Report.pdf # 2-page IEEE double-column report (+ disclosure/refs)
    └── source/                      # Editable .docx source document
```

Root files:
- [`AI_DISCLOSURE.md`](AI_DISCLOSURE.md) — Consolidated AI assistance and verification disclosure across all nine tasks.
- [`requirements.txt`](requirements.txt) — Exact pinned Python dependencies (`Python 3.14.3` used locally; compatible with Python 3.11+).
- [`.gitignore`](.gitignore) — Excludes downloaded datasets, model weights (`*.pt`, `*.h5`, `*.pkl`), caches, and virtual environments while tracking `data/README.md`.

---

## How to Run the Code

1. **Environment Setup (Python 3.11+ / `3.14.3` tested):**
   ```bash
   python -m venv venv
   # Windows: venv\Scripts\activate  |  Linux/macOS: source venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Download Datasets:**
   - Raw datasets and checkpoints are excluded from GitHub (`.gitignore`). Follow each task's `data/README.md` to download via `ucimlrepo`, `kaggle` CLI (for `B1`, `B2`, `B3`, `C3` — configure `KAGGLE_API_TOKEN` or `~/.kaggle/kaggle.json`), or Hugging Face `datasets` (`C1`, `C2`).
3. **Reproduce Experiments:**
   - **Pools A & B (`A1–B3`):** Run locally top-to-bottom in Jupyter with `SEED = 42`.
   - **Pool C (`C1–C3`):** Notebooks auto-detect CUDA (`RUN_GPU_TRAINING = torch.cuda.is_available()`); neural training and beam decoding were executed on Kaggle Tesla T4 GPU (`SEED = 42`). Self-contained Colab copies (`*_notebook_colab.ipynb`) are also included alongside the main executed notebooks.
