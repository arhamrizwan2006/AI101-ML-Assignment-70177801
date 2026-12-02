# Flickr8k Dataset (Task C3)

- **Source:** Kaggle — `adityajn105/flickr8k`
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** Hodosh, M., Young, P., & Hockenmaier, J. (2013). Framing image description as a ranking task: Data, models and evaluation metrics. *JAIR*, 47, 853–899.

## How to Download

### Using the Kaggle CLI
```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```
This downloads `Images/` (`8,091` images) and `captions.txt` (`40,455` captions) into `C3_Image_Captioning/data/` (ignored by Git via `.gitignore`).
