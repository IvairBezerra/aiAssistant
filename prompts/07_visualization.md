# 📈 Data Visualization Prompts

Clear, insightful visualizations communicate findings faster than tables. Use these prompts to create professional-quality charts.

---

## 1. Distribution Plots for All Features

**Prompt:**
```
I have a dataset with the following numeric columns: [list column names].
Write Python code using matplotlib and seaborn to:
1. Create a grid of histograms (one per column) with KDE curves
2. Create a grid of box plots (one per column)
3. Use a consistent color scheme and readable font sizes
4. Add a title and axis labels to each subplot
5. Save the figure to 'feature_distributions.png' at 150 DPI
```

---

## 2. Correlation Heatmap

**Prompt:**
```
Write Python code to create a publication-quality correlation heatmap for a DataFrame `df`
with [number] numeric features.

Requirements:
1. Use seaborn's heatmap with annotations
2. Only show the lower triangle (to avoid redundancy)
3. Use a diverging color palette centered at 0
4. Sort features by hierarchical clustering to group similar features
5. Highlight correlations above [threshold, e.g., 0.7] with a bold border
```

---

## 3. Target Variable Analysis by Category

**Prompt:**
```
I want to visualize how my target variable [target column] varies across categories.
The categorical columns are: [list column names].
The target is [continuous/binary].

Write Python code to:
1. For binary targets: plot stacked bar charts showing target class proportions per category
2. For continuous targets: plot violin plots showing target distribution per category
3. Add statistical annotation (e.g., p-value from ANOVA or chi-squared test)
4. Highlight categories with significantly different target distributions
```

---

## 4. Time Series Plot

**Prompt:**
```
I have a time series dataset with date column [date column] and value columns:
[list column names]. There may also be events/annotations at dates: [list key dates].

Write Python code using matplotlib to:
1. Plot all value columns on the same chart with a dual Y-axis if scales differ greatly
2. Add shaded regions for [specific time periods, e.g., recessions, lockdowns]
3. Annotate key events with vertical dashed lines and labels
4. Add a rolling mean line (window=[number])
5. Format the x-axis with readable date labels
```

---

## 5. Scatter Plot Matrix (Pairplot)

**Prompt:**
```
I want to create a pairplot to visualize relationships between features.
The features are: [list 4-6 column names].
The target/grouping variable is [column name] with values [list values].

Write Python code using seaborn to:
1. Create a pairplot colored by the target variable
2. Show histograms/KDE on the diagonal
3. Add regression lines on scatter plots (if applicable)
4. Set a custom color palette for the groups
5. Save the plot to 'pairplot.png'
```

---

## 6. Model Performance Dashboard

**Prompt:**
```
I want to create a single-page visualization dashboard summarizing my model's performance.
The model is a [classification/regression] model with the following results:
[paste metrics or describe them].

Write Python code using matplotlib to create a 2x2 subplot figure containing:
1. ROC curve (classification) or Predicted vs. Actual scatter (regression)
2. Confusion matrix heatmap (classification) or Residuals histogram (regression)
3. Feature importances bar chart (top 10)
4. Learning curves (training vs. validation score)
5. Add a title and model summary text box with key metrics
```

---

## 7. Interactive Visualization with Plotly

**Prompt:**
```
I want to create interactive visualizations for my data using Plotly.
The dataset is about [brief description].

Write Python code to create:
1. An interactive scatter plot of [column X] vs. [column Y], colored by [column Z],
   with hover tooltips showing [list columns to show on hover]
2. An interactive bar chart of [column] sorted by value
3. An interactive correlation heatmap
4. An interactive time series with a range slider

Export each chart as an HTML file.
```

---

## 8. Geospatial Visualization

**Prompt:**
```
I have a dataset with geographic coordinates: latitude column [lat_column] and
longitude column [lon_column]. Each point has attributes: [list columns].

Write Python code using [folium / plotly / geopandas] to:
1. Plot all points on an interactive map
2. Color points by [column] (categorical or continuous)
3. Add pop-up tooltips showing [list columns]
4. Add a choropleth layer if I have regional aggregations
5. Save the map to 'map.html'
```

---

## 9. Dimensionality Reduction Visualization

**Prompt:**
```
I want to visualize high-dimensional data in 2D.
I have [number] samples and [number] features. The target/label column is [column name].

Write Python code to:
1. Apply PCA and plot the first two principal components, colored by target
2. Apply t-SNE (perplexity=[value]) and plot the 2D embedding, colored by target
3. Apply UMAP (n_neighbors=[value]) and plot, colored by target
4. Create a 2x2 grid with all three methods plus the original data summary
5. Explain what each method shows and when to prefer each
```

---

## 10. Customizing Matplotlib for Publication

**Prompt:**
```
I need to create publication-ready figures for a research paper or business report.
The chart type is [describe: bar chart / line chart / scatter plot].

Write Python code to:
1. Set a clean, professional style (e.g., seaborn's 'whitegrid' or 'ticks')
2. Use a specific color palette: [describe palette or hex codes]
3. Set appropriate font sizes for title, axis labels, ticks, and legend
4. Remove top and right spines for a cleaner look
5. Add error bars where applicable
6. Export as both PNG (150 DPI for screen) and PDF (for print)
7. Show how to create consistent styles across multiple figures using rcParams
```
