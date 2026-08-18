# Heart Disease Status Classification Using CDC BRFSS 2021

An end-to-end classical machine-learning project using the **CDC Behavioral Risk Factor Surveillance System (BRFSS) 2021**.

## Project question

**How well can a compact set of demographic, health, cardiometabolic, lifestyle, and healthcare-access indicators classify self-reported heart-disease status when direct target components are excluded?**

This is a **cross-sectional status-classification** problem, not a future cardiovascular-risk prediction task.

## Dataset

Source: **CDC BRFSS 2021 Annual Survey Data**

The raw survey contains hundreds of variables covering demographics, health conditions, lifestyle, healthcare access, and survey-derived indicators.

The validated modeling dataset used here contains:

| Item | Value |
|---|---:|
| Rows | 434,058 |
| Columns | 37 |
| Positive target rows | 35,323 |
| Negative target rows | 398,735 |
| Positive prevalence | 8.14% |

Target:

```text
HeartDisease = 1
respondent reports a history of myocardial infarction and/or coronary heart disease

HeartDisease = 0
respondent does not report that history
```

The raw XPT file is not included in the repository. The notebook expects:

```text
data/processed/brfss2021_clean.csv.gz
```

Official BRFSS 2021 source:
https://www.cdc.gov/brfss/annual_data/annual_2021.html

## Data preparation

The data required codebook-aware handling rather than a global missing-value replacement.

Key preparation decisions:

- remove rows only when the target is unknown;
- block direct target components `CVDINFR4` and `CVDCRHD4`;
- treat unknown/refused codes according to each variable's meaning;
- convert `PHYSHLTH = 88` and `MENTHLTH = 88` to zero days;
- apply cholesterol questionnaire skip logic before using `TOLDHI3`;
- convert `_BMI5` to regular BMI units;
- keep predictor missingness for imputation inside the modeling Pipeline.

A compact variable reference is available at:

```text
data/metadata/final_feature_dictionary.csv
```

## Methodology

```text
cleaned BRFSS data
→ validation and missingness review
→ stratified 80/20 train/test split
→ training-only EDA
→ Logistic Regression baseline
→ feature-set experiment
→ feature-engineering experiment
→ Random Forest comparison
→ 3-fold stratified cross-validation
→ GridSearchCV
→ training-only out-of-fold threshold selection
→ held-out test evaluation
```

### Models

- **Logistic Regression**
- **Random Forest**

The project intentionally favors a simple model when additional complexity does not provide a meaningful validation gain.

### Preprocessing Pipeline

Numeric features:

```text
median imputation
→ StandardScaler
```

Categorical features:

```text
constant missing category
→ OneHotEncoder(handle_unknown="ignore")
```

All learned preprocessing stays inside a Scikit-learn `Pipeline` to avoid preprocessing leakage during cross-validation.

## Imbalanced classification

Only about **8.14%** of respondents belong to the positive class, so raw accuracy is not sufficient for model assessment.

Metrics include:

- Accuracy
- Precision
- Recall
- F1
- ROC-AUC
- PR-AUC / Average Precision
- Confusion Matrix

The decision threshold is selected from **training-only out-of-fold probabilities** instead of using the default `0.5` threshold automatically.

## Held-out result

Locked Logistic Regression model:

| Metric | Score |
|---|---:|
| Accuracy | 0.8761 |
| Precision | 0.3331 |
| Recall | 0.5219 |
| F1 | 0.4067 |
| ROC-AUC | 0.8582 |
| PR-AUC | 0.3655 |

Confusion matrix:

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 72,366 | 7,381 |
| Actual 1 | 3,378 | 3,687 |

The threshold intentionally trades some majority-class accuracy for substantially better positive-class recall and F1.

## Key engineering decisions

- **Leakage prevention:** direct target components were excluded before modeling.
- **Training/test discipline:** target-guided EDA, feature decisions, tuning, and threshold selection were restricted to the training partition.
- **Categorical handling:** BRFSS integer codes were not treated as ordinary continuous numbers.
- **Correlation analysis:** Spearman correlation was limited to variables where numeric ordering is meaningful.
- **Feature engineering:** engineered variables were tested and rejected when they did not improve cross-validation.
- **Model simplicity:** Logistic Regression was retained when more complex classical models did not provide a compelling validation advantage.

## Repository structure

```text
brfss-heart-disease-classification/
├── README.md
├── requirements.txt
├── notebooks/
│   └── BRFSS_Heart_Disease_Classification.ipynb
├── data/
│   ├── metadata/
│   │   └── final_feature_dictionary.csv
│   └── processed/
│       ├── README.md
│       └── brfss2021_clean.csv.gz
└── outputs/
    ├── figures/
    └── metrics/
        ├── heldout_test_metrics.csv
        └── heldout_confusion_matrix.csv
```

## Run locally

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
pip install -r requirements.txt
```

Start Jupyter:

```powershell
jupyter notebook
```

Open:

```text
notebooks/BRFSS_Heart_Disease_Classification.ipynb
```

Then run:

```text
Restart Kernel
Run All
```

## Limitations

- BRFSS is a **cross-sectional, self-reported survey**.
- The target represents reported current/historical heart-disease status, not a future event.
- The project does not establish causal relationships.
- `CVDSTRK3` is not a direct target component, but it is disease-adjacent.
- Survey missingness and reporting noise remain part of the data.
- Model outputs should not be interpreted as clinical diagnosis or medical advice.

## Future work

Useful extensions would include:

- temporal/external validation on another BRFSS year;
- exploratory unsupervised profiling of respondent groups using appropriately encoded mixed data;
- probability calibration;
- stricter feature-set comparisons that exclude disease-adjacent variables;
- a genuinely longitudinal dataset if the goal changes to **future cardiovascular-event prediction**.
