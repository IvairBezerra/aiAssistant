# 🏋️ Model Training & Hyperparameter Tuning Prompts

Training a model correctly and finding the right hyperparameters can make the difference between a mediocre and a great model. Use these prompts to get actionable code and guidance.

---

## 1. Basic Model Training Template

**Prompt:**
```
Write a complete Python script to train a [model name, e.g., Random Forest Classifier] on my dataset.
The features are stored in a DataFrame called `X` and the target is `y`.

The script should:
1. Split data into 80% train / 20% test with stratification (for classification) and random_state=42
2. Train the model with default hyperparameters
3. Evaluate on the test set using [metric: accuracy, AUC, RMSE, etc.]
4. Print a classification report (if classification) or regression metrics (if regression)
5. Save the trained model to 'model.pkl' using joblib
```

---

## 2. Grid Search for Hyperparameter Tuning

**Prompt:**
```
I want to tune the hyperparameters of a [model name] using Grid Search.
The model is for [classification/regression] with the evaluation metric [metric].

Write Python code to:
1. Define a parameter grid covering: [list key hyperparameters, e.g., n_estimators, max_depth, etc.]
2. Run GridSearchCV with [number]-fold cross-validation
3. Print the best hyperparameters and best cross-validated score
4. Retrain on the full training set with the best parameters
5. Evaluate on the held-out test set
```

---

## 3. Random Search for Hyperparameter Tuning

**Prompt:**
```
I want to use RandomizedSearchCV to tune a [model name] efficiently.
I have [number] features and [number] training samples.
The metric is [metric].

Write Python code to:
1. Define distributions for the following hyperparameters: [list hyperparameters]
2. Run RandomizedSearchCV with n_iter=[number] and [number]-fold CV
3. Compare the time taken versus GridSearchCV on a small parameter grid
4. Plot the distribution of scores across random search iterations
```

---

## 4. Bayesian Optimization for Hyperparameter Tuning

**Prompt:**
```
I want to use Bayesian Optimization to efficiently search hyperparameters for [model name].
The metric I am optimizing is [metric].

Write Python code using [Optuna / scikit-optimize / hyperopt] to:
1. Define the search space for: [list hyperparameters and their ranges]
2. Run [number] optimization trials
3. Plot the optimization history (score vs. trial number)
4. Print the best hyperparameters and best score
5. Show how this compares to a random search baseline
```

---

## 5. Cross-Validation Strategies

**Prompt:**
```
I want to properly evaluate my model using cross-validation.
My dataset has [number] samples. The task is [classification/regression].
Special considerations: [e.g., time ordered data / stratification needed / grouped data]

Write Python code demonstrating these cross-validation strategies:
1. K-Fold (k=[number])
2. Stratified K-Fold (for classification)
3. TimeSeriesSplit (for time series)
4. GroupKFold (for grouped data, grouped by [column])

Explain which one is most appropriate for my situation and why.
```

---

## 6. Regularization Tuning

**Prompt:**
```
I am training a [Logistic Regression / Ridge / Lasso / ElasticNet] model.
I want to find the right regularization strength.

Write Python code to:
1. Train the model with a range of regularization values: [e.g., C or alpha from 0.001 to 1000]
2. Plot training vs. validation score as regularization strength varies
3. Identify the optimal value that minimizes overfitting
4. Explain the difference between L1 (Lasso) and L2 (Ridge) regularization and when to use each
```

---

## 7. Early Stopping for Gradient Boosting

**Prompt:**
```
I am training a [XGBoost / LightGBM / CatBoost] model and want to use early stopping
to avoid overfitting.

Write Python code to:
1. Split data into train / validation / test sets
2. Train the model with early stopping (patience = [number] rounds)
3. Plot the training and validation loss curves vs. number of trees
4. Mark the optimal number of trees on the plot
5. Evaluate the final model on the test set
```

---

## 8. Training a Neural Network with Keras

**Prompt:**
```
I want to train a neural network for [classification/regression] on tabular data.
The input has [number] features and the target is [description].

Write Python code using Keras/TensorFlow to:
1. Build a feedforward network with [number] hidden layers of sizes [list sizes]
2. Use appropriate activation functions and output layer
3. Compile with [optimizer] and [loss function]
4. Use callbacks: EarlyStopping, ReduceLROnPlateau, ModelCheckpoint
5. Plot training and validation loss/accuracy curves
6. Evaluate on the test set
```

---

## 9. Training on Imbalanced Data

**Prompt:**
```
My training dataset has [percentage]% samples in class 0 and [percentage]% in class 1.
I am training a [model name].

Write Python code to handle the imbalance during training using:
1. class_weight='balanced' parameter in the model
2. Oversampling the minority class with SMOTE before training
3. Undersampling the majority class with RandomUnderSampler

Compare the precision, recall, and F1-score for each approach on the test set.
```

---

## 10. Saving and Loading a Trained Model

**Prompt:**
```
I have trained a scikit-learn pipeline (including preprocessing and model) and want to
save it for production use.

Write Python code to:
1. Save the pipeline using joblib to 'pipeline.pkl'
2. Load the pipeline in a new Python session
3. Make predictions on a new DataFrame with the loaded pipeline
4. Verify that the predictions match those made before saving
5. Show how to version the model file (e.g., include date and model name in filename)
```
