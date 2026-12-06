# Prompt log - Group 21

ChatGPT assisted with exploring new ideas, cleaning code and verifying results. We used it interactively, without our own agents or MCP integrations.

The following prompts are summaries of technical requests from the project discussions, not verbatim transcripts. Individual attribution still needs confirmation.

## P1 - Data preparation

Load UCI dataset 350. Check the 30,000 clients, 23 features, IDs, missing values and unusual categories. Keep a stratified 60/20/20 split. Do not use the target or ID as a feature. Fit preprocessing on training data only.

Result: we kept repeated profiles from different clients, grouped unusual categories and kept negative bills. The notebook checks the dimensions, IDs and target.

## P2 - Model selection

Use logistic regression and decision trees. Compare the models using AP rather than just accuracy. Use five stratified folds on the training set for GridSearchCV. Include scaling, encoding and feature selection inside the pipeline. Compare on validation, not test.

Result: C = 0.1 and tree depth = 10, minimum leaf size = 100. We also tested class weighting and feature selection.

## P3 - Ensembles and thresholds

Compare Random Forest and Soft Voting using the same split. Select the model on validation AP. Find an F1 threshold with out-of-fold training probabilities, not test labels.

Result: Random Forest had the highest validation AP (0.5331). The selected threshold was 0.28. The threshold CV is not fully nested with the grid search.

## P4 - Statistical and economic evaluation

Compare LR and RF using 1,000 paired bootstrap resamples of the test clients. Use the same sampled indices for both models and skip samples with only one class. Report 95% intervals. Select cost-sensitive thresholds on training OOF scores and treat FN/FP costs as hypothetical.

Result: the AP difference is 0.0498, with a 95% interval of [0.0324, 0.0648]. At a cost ratio of 5, threshold 0.28 reduces the assumed cost by 21.4% relative to the default decision.

## P5 - Code review

Keep the four weeks in one notebook. Use simple scikit-learn calls, short Markdown and relative paths. Remove unnecessary code without changing the experiments. Check the report against the actual notebook outputs.

Result: a standalone notebook and an updated report. See AI_AUDIT.md for the checks.
