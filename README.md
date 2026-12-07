# Water Quality Prediction and Analysis

Machine learning pipeline that predicts whether a water sample is potable (safe to drink) from nine physicochemical measurements.

**This is a screening aid, not a laboratory safety test.** Predictions should never replace official water testing.

## Dataset

`water_potability.csv`: 3,276 water samples with these columns:

- `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`
- `Potability`: the label, 0 = non-potable, 1 = potable

Missing values appear in `ph`, `Sulfate`, and `Trihalomethanes`.

## What the project does

1. Inspects the data: shape, duplicates, missing values, and class balance.
2. Splits the data into stratified train and test sets (80/20). The test set is held out.
3. Compares Logistic Regression, Decision Tree, Random Forest, and Gradient Boosting using 5-fold stratified cross-validation on the training set only.
4. Evaluates the models once on the held-out test set.
5. Saves the selected pipeline and runs a sample prediction.

Median imputation (and scaling, where used) sits inside the pipeline, so preprocessing never sees test data.

## Results (held-out test set)

Random Forest was selected by cross-validated F1 and gave these test results:

| Metric   | Score |
|----------|-------|
| Accuracy | 0.640 |
| Precision | 0.545 |
| Recall | 0.469 |
| F1-score | 0.504 |
| ROC-AUC | 0.674 |

Roughly half of the potable samples are missed, so the model is not reliable enough to use alone.

## Files

- `water_quality_corrected.ipynb`: the full notebook with outputs and plots
- `water_quality_corrected.py`: the same workflow as a script
- `water_potability.csv`: the dataset
- `requirements.txt`: Python packages needed

## How to run

```bash
pip install -r requirements.txt
jupyter notebook water_quality_corrected.ipynb
```

Or run the script from the project folder:

```bash
python water_quality_corrected.py
```

Running either one saves `best_water_potability_pipeline.joblib` in the project folder.

## Limitations

- The dataset has no microbiological indicators (such as E. coli or coliform bacteria), heavy metals (lead, arsenic, mercury), or pesticides.
- The classes overlap heavily, so the model misses many potable samples.
- Results come from a single dataset and have not been validated on other water sources.
