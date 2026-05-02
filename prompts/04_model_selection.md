# 🤖 Model Selection Prompts

Choosing the right algorithm saves time and leads to better results. Use these prompts to reason about model selection systematically.

---

## 1. Algorithm Selection Advisor

**Prompt:**
```
I am working on a [classification/regression/clustering] problem.
Here is a summary of my dataset:
- Number of samples: [number]
- Number of features: [number] (numeric: [n], categorical: [n])
- Target variable: [description]
- Class balance (if classification): [balanced/imbalanced, ratios]
- Data has time ordering: [yes/no]
- Interpretability requirement: [high/medium/low]
- Training time constraint: [fast/no constraint]

Recommend the top 3 machine learning algorithms I should try, explaining the pros and cons
of each for my specific situation. Include any assumptions or limitations I should be aware of.
```

---

## 2. Comparing Algorithms Side-by-Side

**Prompt:**
```
I want to compare multiple algorithms on my [classification/regression] dataset.
The evaluation metric I care most about is [metric: accuracy, AUC, RMSE, etc.].
I will use cross-validation with [number] folds.

Write Python code using scikit-learn to:
1. Train and evaluate the following models: Logistic Regression, Decision Tree, Random Forest,
   Gradient Boosting, and SVM
2. Plot a bar chart comparing cross-validated scores for each model
3. Print the mean and standard deviation of each model's score
```

---

## 3. Bias-Variance Trade-off Analysis

**Prompt:**
```
I am choosing between a simple model (high bias, low variance) and a complex model
(low bias, high variance) for my dataset.

The dataset has [number] samples and [number] features.
My current model [model name] has:
- Training score: [value]
- Validation score: [value]

Explain the bias-variance trade-off in this context and suggest:
1. Whether I am overfitting or underfitting
2. Which model complexity to try next
3. How regularization can help

Write Python code to plot a learning curve to visualize the trade-off.
```

---

## 4. Decision Tree vs. Ensemble Methods

**Prompt:**
```
I want to understand when to use a single Decision Tree versus ensemble methods
(Random Forest, Gradient Boosting, XGBoost).

My dataset has [number] samples and [number] features.
Interpretability is [important/not important].
Training time is [a concern/not a concern].

Compare these approaches for my use case, and write Python code to:
1. Train all four models
2. Visualize the decision tree (max_depth=3)
3. Plot feature importances for Random Forest and Gradient Boosting
4. Compare their cross-validated scores
```

---

## 5. Linear vs. Non-Linear Models

**Prompt:**
```
I need to decide whether to use a linear model (Logistic Regression, Linear SVM, Ridge)
or a non-linear model (Random Forest, XGBoost, Kernel SVM) for my problem.

My dataset: [brief description]
I plotted the target vs. the top feature and observed: [linear/non-linear relationship].

Explain the key criteria for choosing between linear and non-linear models, and write Python
code to quickly test both, comparing their performance on a validation set.
```

---

## 6. Model Selection for Imbalanced Data

**Prompt:**
```
My dataset has a significant class imbalance (Class 0: [percentage]%, Class 1: [percentage]%).
I need to select the best model and evaluation strategy.

Write Python code to:
1. Compare Logistic Regression, Random Forest, and XGBoost
2. Use stratified k-fold cross-validation
3. Evaluate using: Precision, Recall, F1-score, and AUC-ROC
4. Tune the decision threshold for each model
5. Plot the ROC curves for all models on the same chart
```

---

## 7. AutoML for Baseline Model Selection

**Prompt:**
```
I want to quickly find a good baseline model using AutoML.
My dataset has [number] samples and [number] features.
The task is [classification/regression] with target [target column].

Write Python code using [TPOT / auto-sklearn / LazyPredict] to:
1. Automatically search for the best model and preprocessing pipeline
2. Print the top 5 models and their scores
3. Save the best pipeline for later use
```

---

## 8. Model Selection for Time Series

**Prompt:**
```
I am working on a time series forecasting problem.
The dataset has daily data from [start date] to [end date] for [what is being forecasted].
The time series shows [trend: yes/no, seasonality: yes/no, irregular spikes: yes/no].

Compare the following approaches:
1. ARIMA / SARIMA (statsmodels)
2. Prophet (Facebook)
3. Gradient Boosting with lag features (LightGBM)
4. LSTM (if time allows)

Explain which is best suited for my data characteristics and write Python code to
train and evaluate each using walk-forward validation.
```

---

## 9. Choosing Between Classification and Regression Framing

**Prompt:**
```
My target variable is [description of target].
It currently has the distribution: [paste describe() or value_counts()].

I am unsure whether to frame this as a classification or regression problem.
For example, should I predict the exact value or bin it into categories?

Explain the trade-offs between the two framings for my use case and recommend the best approach.
If I bin into categories, suggest appropriate bin boundaries.
```

---

## 10. Model Complexity vs. Training Data Size

**Prompt:**
```
I have [number] labeled training samples. I want to know whether I have enough data
to train a complex model like a deep neural network, or whether I should stick to
simpler models.

Write Python code to:
1. Plot learning curves for a Simple Model (Logistic Regression) and a Complex Model (Random Forest)
2. Show how performance changes as training set size increases
3. Determine the point of diminishing returns (where more data stops helping)
4. Based on the curves, recommend whether to collect more data or tune the existing model
```
