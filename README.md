# Student Dropout Classifier (Random Forest)

This project uses a Jupyter notebook to train and evaluate a **Random Forest classifier** for predicting student dropout risk.

## Notebook

- `dropout_classifier.ipynb`

## Dataset

- `student_dropout_dataset_v3.csv`

The target column is:

- `Dropout` (`0` = no dropout, `1` = dropout)

## What the Notebook Does

1. Loads and previews the dataset.
2. Splits features/target:
   - `X = df.drop('Dropout', axis=1)`
   - `y = df['Dropout']`
3. Builds preprocessing with `ColumnTransformer`:
   - Numeric features: `StandardScaler()`
   - Categorical features: `OneHotEncoder(handle_unknown='ignore')`
4. Trains a `RandomForestClassifier` with:
   - `n_estimators=200`
   - `max_depth=3`
   - `random_state=42`
5. Uses `train_test_split(test_size=0.2, random_state=42)`.
6. Evaluates with:
   - `classification_report`
   - `confusion_matrix`
   - `roc_auc_score`
   - ROC curve plot

## Reported Results (from current notebook output)

- Accuracy: **0.80**
- ROC AUC: **0.7997**
- Confusion Matrix:
  - `[[1508, 37], [367, 88]]`

Class-wise metrics:

- Class `0`: precision `0.80`, recall `0.98`, f1-score `0.88`
- Class `1`: precision `0.70`, recall `0.19`, f1-score `0.30`

## Requirements

Install these Python packages:

- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `jupyter`

Example:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## How to Run

1. Open this folder in a terminal.
2. Start Jupyter:

```bash
jupyter notebook
```

3. Open `dropout_classifier.ipynb`.
4. Run all cells from top to bottom.

## Project Files

- `dropout_classifier.ipynb` - full workflow (EDA, preprocessing, training, evaluation)
- `student_dropout_dataset_v3.csv` - input data
- `Random Forest.pptx` - presentation file
