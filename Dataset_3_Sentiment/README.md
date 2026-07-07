# Social Media Sentiment

Social posts, engagement fields, and fine-grained emotion labels.

## Dataset

- Original file: `3) Sentiment dataset.csv`
- Rows x columns: 710 x 13
- Target/focal variable: `Sentiment`
- Recommended analysis: Text Dataset, NLP

## Contents

- `data/`: untouched original dataset copy
- `cleaned/`: cleaned CSV, descriptive statistics, missing-value and outlier tables
- `notebooks/`: Jupyter/Google Colab-compatible notebook
- `scripts/`: standalone dataset runner
- `plots/`: 300-dpi PNG charts
- `dashboard/`: interactive Plotly HTML dashboard
- `report/`: PDF report, metrics, profiles and machine-learning tables

## Run

From the project root:

```bash
python3 Dataset_3_Sentiment/scripts/analyze_dataset.py
```

The script uses relative project discovery and needs no code changes. Install dependencies with `pip install -r requirements.txt`.

## Method notes

The cleaned file retains human-readable categorical labels. Categorical encoding occurs inside leakage-safe scikit-learn pipelines. Eligible continuous feature outliers are winsorized at IQR fences; targets and identifier-like fields are excluded. Random state is fixed at 42 for reproducibility.
