# 🍷 Wine Quality Classification — Machine Learning

> **A complete Machine Learning classification project that predicts whether a wine is GOOD or BAD based on its physicochemical properties.**

---

## 📌 Project Overview

This project uses the **Wine Quality dataset** to build and evaluate Machine Learning classification models.

The original wine quality score is converted into a **binary classification problem**:

| Quality Score | Label       |
| ------------- | ----------- |
| **≥ 7**       | 🟢 GOOD (1) |
| **< 7**       | 🔴 BAD (0)  |

The project covers the complete Machine Learning workflow — from data exploration and preprocessing to model comparison, hyperparameter tuning, and feature importance analysis.

---

## 🎯 Objectives

* Explore and understand the Wine Quality dataset
* Analyze relationships between wine features and quality
* Convert wine quality into a binary classification target
* Build multiple classification models
* Evaluate models using multiple performance metrics
* Study the effect of feature scaling
* Select the best-performing model
* Optimize the selected model using GridSearchCV
* Identify the most influential features

---

## 🔄 Machine Learning Workflow

```text
Dataset
   ↓
Data Loading & Exploration
   ↓
Missing Value Analysis
   ↓
Correlation Analysis
   ↓
Binary Target Creation
(GOOD / BAD)
   ↓
Feature & Target Separation
   ↓
Train-Test Split
   ↓
Logistic Regression
   ├── Without Scaling
   └── With StandardScaler
   ↓
Model Comparison
   ├── Logistic Regression
   ├── KNN
   └── Decision Tree
   ↓
Best Model Selection
   ↓
GridSearchCV Hyperparameter Tuning
   ↓
Final Evaluation
   ↓
Feature Importance Analysis
```

---

## 📊 Dataset Features

The dataset contains **11 physicochemical features** used to predict wine quality:

| Feature              | Description                        |
| -------------------- | ---------------------------------- |
| Fixed Acidity        | Amount of fixed acids in wine      |
| Volatile Acidity     | Amount of volatile acids           |
| Citric Acid          | Citric acid content                |
| Residual Sugar       | Remaining sugar after fermentation |
| Chlorides            | Salt content                       |
| Free Sulfur Dioxide  | Free SO₂ content                   |
| Total Sulfur Dioxide | Total SO₂ content                  |
| Density              | Density of the wine                |
| pH                   | Acidity level                      |
| Sulphates            | Sulphate content                   |
| Alcohol              | Alcohol percentage                 |

---

## 🤖 Models Implemented

### 1. Logistic Regression

Used as the baseline classification model.

The model was evaluated:

* Without feature scaling
* With `StandardScaler`

### 2. K-Nearest Neighbors (KNN)

Classifies wines based on the similarity between their feature values.

### 3. Decision Tree

Uses a series of decision rules to classify wines into GOOD or BAD categories.

---

## 📈 Model Performance

| Model                |   Accuracy | Precision |     Recall |   F1-Score |
| -------------------- | ---------: | --------: | ---------: | ---------: |
| Logistic Regression  |     89.38% |    69.57% |     37.21% |     48.48% |
| KNN                  |     89.38% |    66.67% |     41.86% |     51.43% |
| **Decision Tree** 🏆 | **90.00%** |    61.70% | **67.44%** | **64.44%** |

### 🏆 Best Model: Decision Tree

The **Decision Tree** achieved the best overall performance among the three models, with:

* **Accuracy:** 90.00%
* **Recall:** 67.44%
* **F1-Score:** 64.44%

The F1-score and recall were given particular attention because the GOOD and BAD classes are not perfectly balanced.

---

## ⚙️ Hyperparameter Tuning

`GridSearchCV` was applied to the Decision Tree to search for a better combination of hyperparameters.

### Best Parameters

```text
criterion = entropy
max_depth = None
min_samples_leaf = 1
min_samples_split = 2
```

The tuned model was then evaluated on the test dataset and compared with the original Decision Tree.

---

## 🔍 Feature Importance

Feature importance analysis was performed using the tuned Decision Tree.

### Key Finding

**Alcohol** was the most influential feature in the model's prediction of the binary wine quality label.

> Note: This indicates that alcohol had the highest importance **within this Decision Tree model**; it does not mean alcohol alone determines actual wine quality.

---

## 📊 Model Evaluation

The project evaluates model performance using:

* **Accuracy** — Overall percentage of correct predictions
* **Precision** — Correctness of positive predictions
* **Recall** — Ability to identify GOOD wines
* **F1-Score** — Balance between precision and recall
* **Confusion Matrix** — Detailed view of correct and incorrect classifications

---

## 🛠️ Technologies & Libraries

**Language**

* Python

**Environment**

* Google Colab

**Libraries**

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

**Machine Learning Techniques**

* Logistic Regression
* KNN
* Decision Tree
* StandardScaler
* GridSearchCV
* Feature Importance

---

## 📂 Repository Structure

```text
Wine-Quality-Machine-Learning/
│
├── 📓 wine_quality_project.ipynb
├── 📊 winequality.csv
└── 📖 README.md
```

---

## 🚀 How to Run

### Option 1 — Google Colab

1. Open `wine_quality_project.ipynb`
2. Open it in Google Colab
3. Upload `winequality.csv` to the Colab session
4. Run the notebook cells sequentially

### Option 2 — Local Environment

Clone the repository:

```bash
git clone https://github.com/Devika-Datascience/Wine-Quality-Machine-Learning.git
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Open the notebook and run the cells sequentially.

---

## 💡 Key Takeaways

This project demonstrates a complete end-to-end Machine Learning workflow:

**Data → Analysis → Preprocessing → Classification → Evaluation → Model Selection → Hyperparameter Tuning → Feature Importance**

It provided practical experience in building classification models and comparing their performance using multiple evaluation metrics.

---

## 👨‍💻 Project

**Wine Quality Classification using Machine Learning**

📓 **Notebook:** `wine_quality_project.ipynb`
📊 **Dataset:** `winequality.csv`

---

⭐ If you find this project useful, feel free to explore the repository and the complete notebook.
