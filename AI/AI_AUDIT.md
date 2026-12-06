# AI audit - Group 21

These are issues found in earlier AI-assisted versions and during the final review. Individual ownership of the checks needs confirmation.

| Issue | Correction | Check |
|---|---|---|
| Earlier Excel loading failed because the required reader was missing. | Use the UCI Python API instead. | The saved notebook shows 30,000 rows, 25 columns including ID and target, and no missing values. |
| Several pipelines shared the same mutable preprocessing object. Refitting one pipeline could change another. | Use `clone(preprocessing)` for each pipeline. | Checked the constructors. Each pipeline now has its own transformer. |
| GridSearchCV could silently continue after a failed candidate. | Set `error_score="raise"`. | The four grid searches now stop on an error instead of ignoring it. |
| `predict()` and `p >= 0.5` were treated as identical in earlier code. They can differ at a tie. | Use `predict()` for the default decision and `>=` for custom thresholds. | The saved default RF confusion matrix has 204 FP and 872 FN. Its cost is calculated from these counts. |
| The previous report used some old data counts and benchmark results. | Update the tables and figures from the executed notebook. | 224 unusual education codes, 37 marriage codes, 2,322 negative bills; RF inference time 12.9652 ms/1,000 clients. |
| The test target array overwrote the full target variable `y`. | Rename it `y_true` in the bootstrap and error analysis. | The full target remains available and the bootstrap uses the same test indices for both models. |

## Statistical checks

- ID and target are excluded from X. The split is stratified and preprocessing is inside the CV pipelines.
- AP is used for model selection because 22.12% of the clients default. ANOVA scores rank features; they are not interpreted as significance tests.
- Thresholds come from training OOF predictions. The test set was already used in earlier versions, so this is not a new blind evaluation.
- Bootstrap intervals measure uncertainty on the test sample, conditional on fitted models. The cost ratios are hypothetical.

The saved UCI outputs were reviewed and the final code was syntax-checked. The small packaging changes have not been rerun on UCI.
