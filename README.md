# Diabetes Classification — SVM Model

## Description

A compact project that trains a linear Support Vector Machine (SVM) on a diabetes dataset to predict whether an individual has diabetes. The included Jupyter notebook shows data loading, preprocessing (standard scaling), train/test split, model training, evaluation (accuracy), and a single-sample prediction example.

## Files

- `diabetes.csv` — dataset (place in project root)
- `Diabetes.ipynb` — Jupyter notebook with the full workflow

## Requirements

- Python 3.8+
- See `requirements.txt` for a minimal dependency list.

## Installation

Create a virtual environment and install dependencies:

```bash
python -m venv venv
venv\Scripts\activate    # Windows
pip install -r requirements.txt
```

## Usage

1. Start Jupyter and open the notebook:

```bash
jupyter notebook Diabetes.ipynb
```

2. Run cells in order. The notebook:

- Loads `diabetes.csv`
- Splits features/target and standardizes features with `StandardScaler`
- Trains `sklearn.svm.SVC(kernel='linear')`
- Evaluates with `accuracy_score` and prints accuracy
- Demonstrates a single-sample prediction

## Reproducibility

Set a `random_state` in `train_test_split` if you want reproducible train/test splits.

## Contributing

- Try other classifiers, add cross-validation, and report additional metrics (precision, recall, F1, confusion matrix).
