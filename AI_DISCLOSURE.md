# AI Use Disclosure

**Course:** AI-101 Introduction to Artificial Intelligence (Fall 2026)  
**Student Name:** Muhammad Arham Rizwan  
**Roll Number:** `70177801`  
**Section:** `A`  
**GitHub Repository:** https://github.com/arhamrizwan2006/AI101-ML-Assignment-70177801

---

## Summary of AI Assistance & Student Verification

In accordance with Section 7 of the assignment brief (*Use of AI Tools — Allowed, With Disclosure*), generative AI tools were used exclusively as an engineering and drafting aid, while all experiments, debugging, GPU runs, and result verifications were performed and checked by me:

### 1. Pool A & Pool B Tasks (`A1`, `A2`, `A3`, `B1`, `B2`, `B3`)
- **AI Contribution (`Antigravity / Gemini 4 Hydrogen`):** Generated initial notebook cell templates, leak-free `scikit-learn` / `ColumnTransformer` preprocessing pipelines, hyperparameter `GridSearchCV` / validation tuning loops, plotting scripts, and analytical summary drafts.
- **Student Execution & Verification:** I executed all six Pool A and Pool B notebooks locally from top to bottom on the corresponding UCI (`A1`, `A2`, `A3`) and Kaggle (`B1`, `B2`, `B3`) datasets (`SEED = 42`), checked that scaling/imputation/vectorisation fit strictly on training folds without leakage, confirmed CV/validation-only model selection, and verified every reported metric, table, figure, and error example directly against saved cell outputs.

### 2. Pool C Sequence-to-Sequence Tasks (`C1`, `C2`, `C3`)
- **AI Contribution (`Antigravity / Gemini 4 Hydrogen`):** Generated initial code structure — specifically the OPUS-100 five-filter cleaning pipeline and SentencePiece BPE setup (`C1`), XSum sampling/abstractiveness statistics and Lead-1/`t5-small` scaffolding (`C2`), Flickr8k image-level split and CNN feature-extraction utilities (`C3`), PyTorch encoder–decoder / `BiGRUSeq2Seq` / `MergeCaptioner` architectures, and greedy/beam decoding loops, as well as post-execution analysis and report drafts strictly grounded in saved outputs.
- **Student Execution, Debugging & Verification:** I personally ran, debugged, and verified the Pool C notebooks end-to-end on Kaggle Tesla T4 GPU — including fixing a `NameError` from a missing import, diagnosing a stuck Kaggle run, handling Kaggle API authentication issues (e.g. Flickr8k dataset credential setup), and verifying all final results (sacreBLEU/chrF tables, attention heatmaps, ROUGE scores, 20-sample hallucination audit, BLEU-1..4 tables, distinct-word counts, and captioned examples) directly against the actual executed outputs.

### 3. Repository Configuration & IEEE Two-Column Reports
- **AI Contribution (`Antigravity / Gemini 4 Hydrogen`):** Assisted with boilerplate formatting for `.gitignore`, pinned `requirements.txt`, `data/README.md` instructions, root `README.md`, and IEEE two-column `.docx` / `.pdf` report layout templates formatted from each task's own verified notebook outputs.
- **Student Verification:** Every metric, table entry, figure, qualitative example, and reference in every report matches the corresponding executed notebook output.

All experiments, results, and analysis in this repository and in all task reports were produced, checked, and verified by me, and I take full responsibility for this work.
