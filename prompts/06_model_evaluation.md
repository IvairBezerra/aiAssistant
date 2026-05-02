# 📏 Model Evaluation Prompts

Evaluation goes beyond accuracy. Use these prompts to deeply understand your model's performance, diagnose failures, and build trust with stakeholders.

---

## 1. Classification Metrics Deep Dive

**Prompt:**
```
My binary classification model produces the following results on the test set:
- Accuracy: [value]
- Precision: [value]
- Recall: [value]
- F1-score: [value]
- AUC-ROC: [value]
- Confusion matrix: [[TP, FP], [FN, TN]]

The positive class represents [what it means, e.g., "customer will churn"].
The cost of a false negative is [high/low] because [reason].
The cost of a false positive is [high/low] because [reason].

Interpret these metrics in business terms and recommend what to optimize.
```

---

## 2. ROC Curve and AUC

**Prompt:**
```
I have trained [number] classification models and want to compare their ROC curves.
The models are: [list model names].
The test set has [number] samples with class distribution [Class 0: n, Class 1: n].

Write Python code to:
1. Compute the ROC curve for each model
2. Plot all curves on the same chart with AUC in the legend
3. Shade the area under each curve
4. Mark the optimal threshold point (Youden's J statistic)
5. Print the AUC and optimal threshold for each model
```

---

## 3. Confusion Matrix Analysis

**Prompt:**
```
Write Python code to:
1. Plot a normalized confusion matrix for a multi-class classifier with classes: [list class names]
2. Print precision, recall, and F1-score per class
3. Identify which classes are most confused with each other
4. Plot a heatmap of class confusion probabilities
5. Suggest strategies to improve performance on the worst-performing class
```

---

## 4. Precision-Recall Curve

**Prompt:**
```
I am working on an imbalanced classification problem where the positive class is [percentage]%
of the data.

Write Python code to:
1. Plot the Precision-Recall curve for my model
2. Compute Average Precision (AP)
3. Find the threshold that maximizes F1-score
4. Plot the F1-score vs. threshold curve
5. Explain why the Precision-Recall curve is more informative than ROC for imbalanced data
```

---

## 5. Regression Metrics

**Prompt:**
```
My regression model predicts [target variable]. Here are its performance metrics:
- MAE: [value]
- RMSE: [value]
- R² score: [value]
- The target variable has mean=[value] and std=[value]

Interpret these metrics in business terms. What does an RMSE of [value] mean for this problem?
Write Python code to:
1. Plot predicted vs. actual values
2. Plot the residuals histogram
3. Plot residuals vs. predicted values (to detect heteroscedasticity)
4. Identify and flag the top 10 worst predictions
```

---

## 6. Cross-Validation Score Analysis

**Prompt:**
```
My model's cross-validation scores across [number] folds are:
[list of scores, e.g., [0.82, 0.79, 0.85, 0.81, 0.83]]

Write Python code to:
1. Print mean ± std of the scores
2. Plot a bar chart of scores per fold
3. Perform a statistical test (t-test) to check whether Model A [scores] significantly
   outperforms Model B [scores]
4. Explain what high variance between folds might indicate
```

---

## 7. Feature Importance and SHAP Analysis

**Prompt:**
```
I want to understand what drives my [model name] predictions.
The model is trained on [number] features for [classification/regression] with target [target column].

Write Python code to:
1. Plot bar-chart feature importances (built-in for tree models)
2. Compute SHAP values using the shap library
3. Plot a SHAP summary plot (beeswarm)
4. Show a SHAP waterfall plot for a single prediction
5. Explain in plain language what the top 3 features contribute to a prediction
```

---

## 8. Calibration of Probability Estimates

**Prompt:**
```
My classification model outputs probabilities but I am not sure if they are well-calibrated.
The model is [model name] trained on [number] samples.

Write Python code to:
1. Plot a calibration curve (reliability diagram) for the model
2. Compare it to a perfectly calibrated model
3. Apply Platt Scaling and Isotonic Regression to calibrate the model
4. Re-plot the calibration curve after calibration
5. Compare AUC and Brier Score before and after calibration
```

---

## 9. Model Comparison Statistical Test

**Prompt:**
```
I have cross-validated performance scores for two models:
- Model A ([model name]): [list of scores from each fold]
- Model B ([model name]): [list of scores from each fold]

The metric is [metric name].

Write Python code to:
1. Perform a paired t-test to determine if the difference is statistically significant
2. Compute the effect size (Cohen's d)
3. Plot the score distributions for both models as box plots
4. Summarize whether Model A or B is better and with what confidence
```

---

## 10. Diagnosing Overfitting vs. Underfitting

**Prompt:**
```
My model shows the following results:
- Training score: [value]
- Validation score: [value]

The gap is [large/small]. Write Python code to:
1. Plot learning curves (training and validation score vs. training size)
2. Diagnose whether the model is overfitting, underfitting, or well-fitted
3. Suggest 3 concrete next steps to address the issue (e.g., more data, regularization,
   simpler model, more features)
4. Implement the most promising fix and show the improvement in the learning curve
```
