# aiAssistant

This repository contains AI prompt techniques and practical examples of how to use ChatGPT in Data Science projects.

Whether you are exploring a new dataset, cleaning messy data, engineering features, training models, or communicating results, the prompts here help you work faster and smarter with the help of ChatGPT.

---

## 📂 Repository Structure

```
aiAssistant/
├── prompts/
│   ├── 01_data_exploration.md       # Prompts for EDA and understanding data
│   ├── 02_data_cleaning.md          # Prompts for cleaning and preprocessing
│   ├── 03_feature_engineering.md    # Prompts for creating and selecting features
│   ├── 04_model_selection.md        # Prompts for choosing the right model
│   ├── 05_model_training.md         # Prompts for training and hyperparameter tuning
│   ├── 06_model_evaluation.md       # Prompts for evaluating model performance
│   ├── 07_visualization.md          # Prompts for creating charts and dashboards
│   └── 08_reporting.md              # Prompts for writing reports and summaries
└── examples/
    └── titanic_example.ipynb        # End-to-end example using the Titanic dataset
```

---

## 🚀 How to Use

1. **Browse the `prompts/` folder** and find the category that matches your current step in the Data Science workflow.
2. **Copy a prompt**, paste it into ChatGPT (or any LLM interface), and replace the bracketed placeholders (e.g., `[dataset name]`, `[column name]`) with your specific context.
3. **Iterate** – treat the first response as a starting point. Ask follow-up questions to drill deeper or request code in a specific library.

---

## 📋 Data Science Workflow & Prompt Categories

| Step | Category | Description |
|------|----------|-------------|
| 1 | [Data Exploration](prompts/01_data_exploration.md) | Understand distributions, correlations, and data quality |
| 2 | [Data Cleaning](prompts/02_data_cleaning.md) | Handle missing values, outliers, and inconsistencies |
| 3 | [Feature Engineering](prompts/03_feature_engineering.md) | Create, transform, and select features |
| 4 | [Model Selection](prompts/04_model_selection.md) | Choose algorithms based on problem type and data |
| 5 | [Model Training](prompts/05_model_training.md) | Train models and tune hyperparameters |
| 6 | [Model Evaluation](prompts/06_model_evaluation.md) | Measure and interpret model performance |
| 7 | [Visualization](prompts/07_visualization.md) | Produce clear, insightful charts |
| 8 | [Reporting](prompts/08_reporting.md) | Communicate findings to stakeholders |

---

## 💡 Tips for Better Prompts

- **Provide context**: Include your dataset description, target variable, and business goal.
- **Ask for code**: Specify the library (pandas, scikit-learn, matplotlib, etc.) you want to use.
- **Request explanations**: Ask ChatGPT to explain *why* it suggests a particular approach.
- **Iterate**: Start broad and narrow down with follow-up prompts.
- **Request alternatives**: Ask for multiple options so you can choose the best fit.

---

## 🛠️ Requirements

The code examples use the following Python libraries:
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `jupyter`

Install them with:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

---

## 📖 Example

See the [Titanic End-to-End Example](examples/titanic_example.ipynb) for a walkthrough of the complete Data Science workflow with ChatGPT prompts embedded at each step.

