# ⚙️ Feature Engineering Prompts

Good features are more valuable than complex models. Use these prompts to generate creative, domain-aware, and statistically sound features.

---

## 1. Brainstorm New Features

**Prompt:**
```
I am working on a [problem type: classification/regression] problem.
The dataset is about [domain, e.g., customer churn, house prices, loan default].
The current features are: [list column names and their meaning].
The target variable is [target column].

Suggest 10 new features I could engineer from the existing columns to improve model performance.
For each feature, explain the intuition behind it and provide the Python/pandas code to create it.
```

---

## 2. Polynomial and Interaction Features

**Prompt:**
```
I want to create polynomial and interaction features for my model.
The most important numeric features are: [list column names].
The target is [target column].

Write Python code using sklearn's PolynomialFeatures (degree=2) to:
1. Generate polynomial and interaction features
2. Show which new features were created
3. Evaluate whether these new features improve performance with a simple linear model
4. Warn about the risk of overfitting when using many polynomial features
```

---

## 3. Aggregation Features for Grouped Data

**Prompt:**
```
My dataset has a grouping column [group column] (e.g., customer ID, store ID).
I want to create aggregation features based on this group.
The columns I want to aggregate are: [list column names].

Write Python code to:
1. Compute group-level statistics: mean, median, std, min, max, count
2. Merge these aggregations back to the main DataFrame
3. Create ratio features (e.g., individual value / group mean)
```

---

## 4. Text Feature Extraction

**Prompt:**
```
I have a text column called [column name] that contains [brief description of content].
The task is [classification/regression] with target [target column].

Write Python code to extract features from this text column using:
1. TF-IDF vectorization (top [number] features)
2. Average word embeddings (using a pre-trained model or spaCy)
3. Basic statistics: word count, character count, average word length, number of special characters

Show how to combine these text features with the rest of the DataFrame.
```

---

## 5. Binning Continuous Variables

**Prompt:**
```
I want to bin the continuous column [column name] which represents [what it means].
The distribution is: min=[value], mean=[value], max=[value].

Write Python code to:
1. Apply equal-width binning (pd.cut)
2. Apply equal-frequency (quantile) binning (pd.qcut)
3. Apply custom domain-based bins: [list cut points]
4. Compare how each binning strategy distributes the data across bins
5. Encode the bins as ordinal integers or one-hot encoded columns
```

---

## 6. Lag and Rolling Window Features (Time Series)

**Prompt:**
```
I have a time series dataset sorted by [date column] for each entity [group column, if any].
The value column is [value column].

Write Python code to create:
1. Lag features: lag_1, lag_7, lag_30 (previous 1, 7, and 30 periods)
2. Rolling window features: 7-day rolling mean, 7-day rolling std, 30-day rolling mean
3. Difference features: value - lag_1 (first-order difference)
4. Ensure no data leakage by shifting values correctly
```

---

## 7. Feature Selection with Importance Scores

**Prompt:**
```
I have [number] features and want to select the most important ones for my model.
The target column is [target column] (this is a [classification/regression] problem).

Write Python code to:
1. Train a RandomForestClassifier/Regressor on all features
2. Plot feature importances (bar chart, descending)
3. Select the top [number] features
4. Use Recursive Feature Elimination (RFE) as an alternative
5. Compare model performance before and after feature selection
```

---

## 8. Principal Component Analysis (PCA)

**Prompt:**
```
I have [number] numeric features that may be highly correlated.
The target column is [target column].

Write Python code to:
1. Standardize the features
2. Apply PCA and plot the explained variance ratio (scree plot)
3. Determine how many components are needed to explain 95% of the variance
4. Transform the dataset and create a new DataFrame with the PCA components
5. Visualize the first two principal components colored by the target variable
```

---

## 9. Encoding High-Cardinality Categorical Features

**Prompt:**
```
I have a high-cardinality categorical column [column name] with [number] unique values.
The target variable is [target column] (binary classification).

Compare and implement the following encoding techniques in Python:
1. Target encoding (mean of target per category, with k-fold cross-validation to avoid leakage)
2. Frequency encoding (replace category with its frequency/count)
3. Binary encoding (using category_encoders library)

Evaluate which encoding leads to the best cross-validated AUC score with logistic regression.
```

---

## 10. Automated Feature Engineering with Featuretools

**Prompt:**
```
I want to automate feature engineering for my relational dataset.
I have the following tables:
- [table1]: [description, primary key, foreign keys]
- [table2]: [description, primary key, foreign keys]

Write Python code using featuretools to:
1. Define the entity set and relationships
2. Run deep feature synthesis (DFS) to generate features
3. Print the top 20 generated features and their definitions
4. Save the feature matrix to a CSV file
```
