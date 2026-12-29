
# 📊 Principal Component Analysis (PCA) – Dimensionality Reduction

## 📌 Project Overview

Principal Component Analysis (PCA) is a dimensionality reduction technique used to transform correlated variables into a new set of uncorrelated variables called **Principal Components**.

In this project, PCA is implemented using Python to reduce a synthetic dataset containing 500 samples and 7 features while preserving maximum information (variance).

The project successfully reduces the original 7 features to 5 principal components while retaining **98.64% of the total variance**.

## 🎯 Project Objectives

- Understand dimensionality reduction using PCA.
- Identify correlations between dataset features.
- Reduce the number of features using PCA.
- Preserve important information from the original dataset.
- Determine the optimal number of principal components.
- Analyze explained variance and cumulative explained variance.
- Visualize PCA results using a Scree Plot.

## 📂 Dataset Description

A synthetic dataset containing 500 samples is generated using NumPy.

### Features Used

| Feature | Description |
|---|---|
| income | Customer income |
| age | Customer age |
| spending_score | Customer spending score |
| purchase_freq | Customer purchase frequency |
| website_time | Time spent on the website |
| discount | Customer discount-related score |
| loyal_score | Customer loyalty score |

**Dataset Information:**

- Total Samples: 500
- Original Features: 7
- Dataset Type: Synthetic Dataset
- Data Generation: NumPy

## 🛠️ Technologies & Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Generation

Generated a synthetic dataset containing 500 samples and 7 features using NumPy.

### 2. Data Exploration

- Examined the first five records.
- Checked dataset information and data types.
- Analyzed the dataset structure.

### 3. Correlation Analysis

Used a correlation matrix and Seaborn heatmap to identify relationships between features.

This helps identify highly correlated and redundant variables.

### 4. Feature Scaling

Applied `StandardScaler` to standardize the features before PCA.

Feature scaling is important because PCA is sensitive to differences in feature magnitudes.

### 5. PCA Implementation

Applied Principal Component Analysis using Scikit-learn to transform the standardized dataset into principal components.

### 6. Explained Variance Ratio

Calculated the explained variance ratio to understand how much information each principal component captures from the original dataset.

### 7. Scree Plot

Created a Scree Plot to visualize the explained variance captured by individual principal components.

### 8. Cumulative Explained Variance

Calculated cumulative explained variance using NumPy's `cumsum()` function.

It helps determine the optimal number of principal components required to retain the desired amount of information.

### 9. Final PCA Transformation

Applied PCA with 5 principal components and created a new DataFrame containing:

- PC1
- PC2
- PC3
- PC4
- PC5

## 📈 PCA Results

The PCA transformation successfully reduced the original dataset from 7 features to 5 principal components.

| Parameter | Result |
|---|---:|
| Original Samples | 500 |
| Original Features | 7 |
| Selected Components | 5 |
| Variance Retained | 98.64% |
| Information Lost | 1.36% |
| Business Requirement | 98% |

### Business Decision

- Required variance retention: 98%.
- Actual variance retained: **98.64%**.
- Information lost: **1.36%**.
- Five principal components successfully satisfy the business requirement.

Therefore, the dataset can be reduced from 7 original features to 5 principal components while preserving more than 98% of the total variance.

## 📚 Key Concepts

### Principal Component Analysis (PCA)

PCA transforms correlated variables into uncorrelated principal components while preserving as much information as possible.

### Explained Variance Ratio

Indicates the proportion of total variance captured by each principal component.

### Cumulative Explained Variance

Represents the total variance captured by the selected principal components.

It acts as a decision boundary for determining the optimal number of components.

### StandardScaler

StandardScaler standardizes features by removing the mean and scaling them to unit variance.

## 📁 Project Structure

```text
Principal-Component-Analysis-PCA/
│
├── Principal_Component_Analysis_PCA.ipynb
└── README.md
```



