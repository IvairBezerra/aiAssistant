# 📝 Reporting & Communication Prompts

Great Data Science work communicates clearly to both technical and non-technical audiences. Use these prompts to turn your analysis into compelling narratives.

---

## 1. Executive Summary

**Prompt:**
```
I completed a Data Science project with the following results:
- Problem: [describe the business problem]
- Dataset: [number] rows, [number] features
- Model: [model name]
- Key metrics: [list metrics and values]
- Main findings: [list 3-5 key insights]

Write a concise executive summary (max 200 words) suitable for a non-technical audience.
Focus on business impact, not technical details. Avoid jargon.
```

---

## 2. Methods Section for a Technical Report

**Prompt:**
```
Write a Methods section for a technical report describing my Data Science project.
Include:
1. Data collection and description
2. Preprocessing steps: [list steps applied]
3. Feature engineering: [list features created]
4. Model selection rationale: [models tried and why the final model was chosen]
5. Validation approach: [cross-validation strategy]
6. Evaluation metrics: [metrics used and why they were chosen]

Write in a formal, academic style with clear section headings.
```

---

## 3. Turning Model Results into Business Recommendations

**Prompt:**
```
My model found the following key drivers of [target variable]:
1. [Feature 1]: [importance/direction, e.g., "higher values increase risk by X%"]
2. [Feature 2]: [importance/direction]
3. [Feature 3]: [importance/direction]

The business context is: [describe the domain and goal].

Convert these findings into 3-5 actionable business recommendations.
For each recommendation, describe:
- The action to take
- The expected impact
- How to measure success
```

---

## 4. Slide Deck Outline for a Data Science Presentation

**Prompt:**
```
I need to present my Data Science project to [audience: management / technical team / clients].
The project is about [brief description].
The presentation should be [number] minutes long.

Create a slide-by-slide outline including:
- Slide title
- Key message for the slide
- Suggested visuals
- Talking points

The structure should include: problem framing, approach, key findings, model performance, recommendations, and next steps.
```

---

## 5. Writing a Data Story

**Prompt:**
```
I want to write a data story (narrative with data) for my blog or LinkedIn about my project.
The project was about [brief description] and the key finding was [main insight].

Write a 500-word engaging data story that:
1. Opens with a relatable hook
2. Explains the problem in plain language
3. Describes the data journey (exploration, cleaning, modeling)
4. Reveals the key insight dramatically
5. Ends with a clear takeaway or call to action
```

---

## 6. Translating Technical Metrics to Business Language

**Prompt:**
```
Help me explain the following technical metrics to a non-technical business audience:
- The model has AUC-ROC = [value]
- Precision = [value], Recall = [value], F1 = [value]
- The model correctly identifies [TP] true positives and misses [FN] true positives per week
- Each false positive costs the business $[amount]
- Each false negative costs the business $[amount]

Calculate the expected business impact (cost savings or revenue) of using this model
versus no model (random guessing), and present it in a clear table.
```

---

## 7. README for a GitHub Data Science Repository

**Prompt:**
```
Write a professional README.md for a GitHub repository about a Data Science project.
The project is: [describe project].
The tech stack is: Python, [list libraries].
The key results are: [list key metrics or findings].

The README should include:
1. Project title and one-line description
2. Table of contents
3. Problem statement
4. Dataset description
5. Project structure (folder tree)
6. Setup instructions (virtual environment, requirements.txt)
7. How to run the project
8. Key results with a sample visualization
9. Next steps / future work
10. License
```

---

## 8. Code Documentation and Docstrings

**Prompt:**
```
I have a Python function that [describe what the function does]:

[paste the function code]

Write:
1. A NumPy-style docstring for the function
2. Inline comments for complex logic
3. A usage example in the docstring
4. Type hints for all parameters and return values
5. Any important warnings or notes about edge cases
```

---

## 9. Creating a Model Card

**Prompt:**
```
I trained a machine learning model for [task description].
Help me write a Model Card documenting it with the following sections:
1. Model description (type, purpose, training data)
2. Intended use cases and out-of-scope uses
3. Performance metrics (overall and broken down by [group: age, gender, region, etc.])
4. Limitations and biases
5. Ethical considerations
6. How to use the model (API example or code snippet)

Format it as a structured markdown document.
```

---

## 10. Peer Review Checklist for a Data Science Project

**Prompt:**
```
Create a comprehensive peer review checklist for reviewing a Data Science project.
The reviewer should check for issues in:
1. Data quality and preprocessing
2. Feature engineering soundness
3. Model selection justification
4. Evaluation methodology (data leakage, proper CV, correct metrics)
5. Reproducibility (random seeds, versioned dependencies, clear code)
6. Interpretability and bias
7. Documentation and communication quality

For each category, list 3-5 specific questions or criteria.
Format as a checklist in markdown.
```
