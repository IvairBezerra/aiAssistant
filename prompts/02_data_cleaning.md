# 🧹 Data Cleaning & Preprocessing Prompts

Clean data is the foundation of reliable models. Use these prompts to identify and fix data quality issues efficiently.

---

## 1. Missing Value Imputation Strategy

**Prompt:**
```
I have a dataset with the following columns and missing value percentages:
[column_name]: [percentage]% missing, data type: [type]

For each column, recommend and implement the best imputation strategy in Python using
pandas or scikit-learn's SimpleImputer / IterativeImputer. Explain your reasoning for each choice.
```

---

## 2. Removing Duplicate Records

**Prompt:**
```
I suspect my dataset has duplicate rows. Write Python code to:
1. Detect and count exact duplicate rows
2. Detect near-duplicate rows based on columns [list key columns]
3. Remove duplicates while keeping the most recent record (based on column [date column])
4. Print a before/after summary
```

---

## 3. Fixing Inconsistent Categories

**Prompt:**
```
My column [column name] should only contain the values [list expected values], but it has
inconsistencies. Here is a sample of the actual values: [paste sample].

Write Python code to standardize this column by:
1. Converting to lowercase/uppercase
2. Stripping whitespace
3. Mapping known variations to the correct label
4. Flagging or replacing unexpected values with NaN
```

---

## 4. Handling Outliers

**Prompt:**
```
My column [column name] has the following statistics:
min=[value], Q1=[value], median=[value], Q3=[value], max=[value], mean=[value], std=[value]

This column represents [what the column means in business context].
Recommend and implement a strategy to handle outliers. Options to consider:
- IQR-based removal
- Winsorization (capping at percentiles)
- Log transformation
- Keeping them if they represent valid extreme cases

Write the Python code and explain your choice.
```

---

## 5. Data Type Conversion

**Prompt:**
```
My pandas DataFrame has the following columns with incorrect data types:
[column_name]: currently [current type], should be [expected type]
...

Write Python code to:
1. Convert each column to the correct type
2. Handle conversion errors gracefully (e.g., coerce invalid values to NaN)
3. Verify the conversions were successful
```

---

## 6. Encoding Categorical Variables

**Prompt:**
```
I need to encode categorical features for a machine learning model.
My categorical columns are:
- [column1]: nominal, [number] unique values
- [column2]: ordinal with order [value1 < value2 < value3]
- [column3]: nominal with high cardinality ([number] unique values)

Write Python code to apply the appropriate encoding for each:
- One-Hot Encoding for low-cardinality nominal features
- Ordinal Encoding for ordinal features
- Target Encoding or frequency encoding for high-cardinality features
```

---

## 7. Feature Scaling

**Prompt:**
```
I am training a [model type, e.g., logistic regression / k-NN / neural network].
My numeric features and their ranges are:
[column_name]: min=[value], max=[value]
...

Which scaling method should I use (StandardScaler, MinMaxScaler, RobustScaler)?
Write Python code using scikit-learn to apply the chosen scaler only to the training set
and transform both train and test sets correctly (avoiding data leakage).
```

---

## 8. Parsing Dates and Creating Time Features

**Prompt:**
```
I have a date column called [column name] with the format [format, e.g., YYYY-MM-DD].
Write Python code to:
1. Parse this column as a datetime
2. Extract: year, month, day of week, quarter, is_weekend, days_since_reference
3. Calculate the difference (in days) between [date column] and another date column [column2]
4. Drop the original date column after extraction
```

---

## 9. Handling Imbalanced Classes

**Prompt:**
```
My binary classification dataset has a class imbalance:
- Class 0: [count] samples ([percentage]%)
- Class 1: [count] samples ([percentage]%)

The target column is [column name]. Write Python code to address this imbalance using:
1. Oversampling with SMOTE (from imbalanced-learn)
2. Undersampling with RandomUnderSampler
3. Class weights in the model

Show a before/after class distribution plot for each method and explain the trade-offs.
```

---

## 10. Building a Preprocessing Pipeline

**Prompt:**
```
I want to build a reusable preprocessing pipeline in scikit-learn for my dataset.
The features are:
- Numeric columns: [list columns]
- Categorical columns (low cardinality): [list columns]
- Categorical columns (high cardinality): [list columns]

Numeric columns need: median imputation + StandardScaler
Low-cardinality categoricals need: constant imputation + OneHotEncoder
High-cardinality categoricals need: constant imputation + OrdinalEncoder

Write a ColumnTransformer + Pipeline that handles all of these steps in a single fit/transform call.
```
