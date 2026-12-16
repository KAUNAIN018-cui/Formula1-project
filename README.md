# Formula 1 Data Analysis

Exploratory analysis of the Formula 1 World Championship dataset (1950–2020), including driver/constructor statistics and scikit-learn regression/classification models.

**Dataset:** [Formula 1 World Championship (1950–2020)](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020) on Kaggle. It isn't included in this repo.

## Run locally

```bash
pip install -r requirements.txt
# Download the dataset from the Kaggle link above and unzip the CSVs into ./data
jupyter notebook f1_analysis.ipynb
```

On Kaggle the notebook reads the attached dataset directly. Elsewhere it reads from `./data`; set the `F1_DATA_DIR` environment variable to use a different folder.

The saved outputs come from the original Kaggle run. Kaggle keeps the dataset updated, so re-running it on newer data gives slightly different numbers.

See [`f1_analysis.ipynb`](f1_analysis.ipynb).

**Stack:** Python, pandas, scikit-learn, Matplotlib, circlify
