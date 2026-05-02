# 📊 Data Exploration Prompts

Exploratory Data Analysis (EDA) is the first step in any Data Science project. Use these prompts to quickly understand the shape, quality, and relationships in your data.

---

## 1. Initial Dataset Overview

**Prompt:**
```
I have a dataset called [dataset name] with [number] rows and [number] columns. 
The columns are: [list column names and data types].
The target variable is [target column].

Give me a step-by-step EDA plan in Python using pandas and seaborn to fully understand this dataset before building a machine learning model.
```

**Example:**
```
I have a dataset called "customer_churn.csv" with 7,000 rows and 20 columns.
The columns include: CustomerID (int), Age (int), Tenure (int), MonthlyCharges (float),
TotalCharges (float), Churn (binary: 0/1), and 14 categorical service features.
The target variable is Churn.

Give me a step-by-step EDA plan in Python using pandas and seaborn to fully understand
this dataset before building a machine learning model.
```

---

## 2. Descriptive Statistics Interpretation

**Prompt:**
```
Here are the descriptive statistics for my dataset:

[paste output of df.describe()]

The dataset is about [brief description]. Interpret these statistics and highlight:
1. Any columns with unusual distributions
2. Potential outliers
3. Columns that may need scaling or transformation
```

---

## 3. Missing Value Analysis

**Prompt:**
```
My dataset has the following missing values:

[paste output of df.isnull().sum()]

The dataset is about [brief description] and has [number] rows.
For each column with missing values, suggest the best strategy to handle them (drop, fill with mean/median/mode, or impute with a model), and explain why.
```

---

## 4. Correlation Analysis

**Prompt:**
```
I want to understand the correlations between features in my dataset.
The target variable is [target column] and I have the following numeric columns:
[list numeric column names].

Write Python code using pandas and seaborn to:
1. Compute the correlation matrix
2. Plot a heatmap
3. Identify the top 5 features most correlated with the target variable
```

---

## 5. Categorical Feature Analysis

**Prompt:**
```
I have the following categorical columns in my dataset: [list column names with their cardinality].
The target variable is [target column].

Write Python code to:
1. Plot the value counts for each categorical column
2. Show the target variable distribution within each category
3. Identify any high-cardinality columns that may need special encoding
```

---

## 6. Outlier Detection

**Prompt:**
```
I want to detect outliers in my dataset. The numeric columns are:
[list numeric column names with their ranges or statistics].

Write Python code to:
1. Use box plots to visualize outliers for each numeric column
2. Apply the IQR method to identify outlier rows
3. Print a summary of how many outliers exist per column
```

---

## 7. Target Variable Distribution

**Prompt:**
```
My target variable is [target column]. It is a [classification/regression] problem.
Here is the distribution: [paste value_counts() or describe() output].

Analyze this distribution and tell me:
1. Whether the dataset is balanced or imbalanced
2. What implications this has for model training
3. Recommended strategies to address any imbalance
```

---

## 8. Time Series Exploration

**Prompt:**
```
I have a time series dataset with a date column called [date column] (format: [date format])
and a value column called [value column].

Write Python code to:
1. Parse and set the date as the index
2. Plot the time series
3. Decompose it into trend, seasonality, and residual components using statsmodels
4. Check for stationarity using the Augmented Dickey-Fuller test
```

---

## 9. Pairplot for Feature Relationships

**Prompt:**
```
I want to visualize pairwise relationships between the most important features in my dataset.
The target variable is [target column] and the key numeric features are:
[list 4-6 column names].

Write Python code using seaborn to create a pairplot colored by the target variable,
and explain what patterns to look for.
```

---

## 10. Automated EDA Report

**Prompt:**
```
Write Python code to generate an automated EDA report for a pandas DataFrame called `df`.
The report should include:
1. Shape and data types
2. Missing value counts and percentages
3. Descriptive statistics for numeric columns
4. Value counts for categorical columns (top 10 values)
5. Correlation matrix heatmap
6. Distribution plots for all numeric columns

Save the plots to a folder called 'eda_report/'.
```
