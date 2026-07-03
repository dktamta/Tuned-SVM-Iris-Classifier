# 🌸 Tuned SVM Iris Classifier

> Classifying Iris flower species from petal/sepal measurements using Support Vector Machines — with systematic hyperparameter tuning via GridSearchCV.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)

---

## 📖 Overview

The **Iris dataset** is one of the most famous datasets in statistics, introduced by Ronald Fisher in 1936. It contains 150 flower samples from **3 species** — *setosa*, *versicolor*, and *virginica* — with 4 measurements per flower: sepal length, sepal width, petal length, and petal width.

> 💭 *"Can we correctly identify a flower's species using just these 4 measurements?"*

This project builds a **Support Vector Machine (SVM)** classifier to answer that — and goes a step further than a typical tutorial by using **GridSearchCV** to systematically search for the best hyperparameters (`C` and `gamma`), instead of just accepting the defaults.

---

## 📁 Project Structure

```
📦 Tuned-SVM-Iris-Classifier
 ┣ 📓 Tuned SVM Iris Classifier.ipynb   # Main notebook with full analysis
 ┣ 🖼️ images/                           # Plots used in this README
 ┗ 📘 README.md                         # Project overview (you are here)
```

> Note: No separate dataset file needed — Iris loads directly via `sns.load_dataset('iris')`.

---

## 🎯 Objective

| Goal | Description |
|------|-------------|
| 🔍 Explore | Visualize how separable the 3 species are individually and together |
| 🤖 Model | Train a baseline SVM classifier |
| 🎯 Tune | Use GridSearchCV to search C and gamma |
| 📊 Evaluate | Compare baseline vs. tuned model performance |

---

## 🗂️ Dataset

| Column | Description |
|--------|-------------|
| 🌿 `sepal_length`, `sepal_width` | Sepal dimensions (cm) |
| 🌸 `petal_length`, `petal_width` | Petal dimensions (cm) |
| 🏷️ `species` | **Target** — setosa, versicolor, or virginica |

---

## 🧠 Skills Used

- 🐍 Python
- 🐼 Pandas — data handling
- 📊 Matplotlib & Seaborn — data visualization
- 🤖 Scikit-learn `SVC` — Support Vector Machine modeling
- 🎯 Scikit-learn `GridSearchCV` — hyperparameter tuning
- 📈 Exploratory Data Analysis (EDA)
- 🧮 Model evaluation (Precision, Recall, F1-score, Confusion Matrix)
- 📓 Jupyter Notebook

---

## 🚀 Project Workflow

```
📥 Load Data → 🔎 Explore All 3 Species (EDA) → ✂️ Train/Test Split → 🤖 Train Baseline SVM → 📏 Evaluate → 🎯 GridSearchCV Tuning → 📏 Re-Evaluate → ⚖️ Compare
```

---

## 🔎 Exploratory Data Analysis

### 🧩 Pairplot — All 3 Species at Once
Every feature plotted against every other, colored by species.

![Pairplot](images/pairplot.png)

> **Observation:** *Setosa* forms a clearly isolated cluster in almost every plot. *Versicolor* and *virginica* overlap more with each other — making them the harder pair for the model to distinguish.

---

### 🌸 Species Deep Dive — Sepal & Petal Distributions

#### 🔵 Setosa
Smallest petal dimensions of all 3 species — tightly clustered and very easy to identify.

![Setosa](images/setosa.png)

#### 🟠 Versicolor
Sits in the middle ground — medium sepal and petal sizes. Distributions overlap with virginica, which is why the model occasionally confuses the two.

![Versicolor](images/versicolor.png)

#### 🟣 Virginica
Largest species — widest spread in both sepal and petal dimensions. Its overlap with versicolor makes it the trickiest to classify correctly.

![Virginica](images/virginica.png)

---

## 🤖 Model Training & Evaluation

### 📊 Baseline SVM (Default Settings)

![Baseline Confusion Matrix](images/baseline_svm_matrix.png)

| Metric | Setosa | Versicolor | Virginica |
|--------|:------:|:----------:|:---------:|
| Precision | 1.00 | 1.00 | 0.92 |
| Recall | 1.00 | 0.95 | 1.00 |
| F1-score | 1.00 | 0.97 | 0.96 |

**Baseline Accuracy: 98%** — only 1 flower misclassified (versicolor → virginica, the overlap we saw in EDA).

---

### 🎯 Hyperparameter Tuning with GridSearchCV

Two key SVM hyperparameters were searched:

- **C** — controls the trade-off between a smooth decision boundary and classifying every training point correctly
- **gamma** — controls how far a single training point's influence reaches

```python
param_grid = {'C': [0.1, 1, 10, 100], 'gamma': [1, 0.1, 0.01, 0.001]}
```

**Best parameters found:** `{'C': 1, 'gamma': 0.1}`

### 📊 Tuned SVM (GridSearchCV)

![Tuned Confusion Matrix](images/tuned_svm_matrix.png)

| Metric | Setosa | Versicolor | Virginica |
|--------|:------:|:----------:|:---------:|
| Precision | 1.00 | 1.00 | 0.92 |
| Recall | 1.00 | 0.95 | 1.00 |
| F1-score | 1.00 | 0.97 | 0.96 |

**Tuned Accuracy: 98%**

---

## 💡 Conclusion

The tuned model performed **identically** to the baseline (98% accuracy) — and that's the right outcome, not a failure.

🏆 **Key takeaway:** The 1 remaining misclassification (versicolor → virginica) is a genuine edge case — a flower sitting in the overlap zone we spotted clearly in EDA. Forcing the model to catch it would risk overfitting to noise. Knowing *when* tuning helps — and when your baseline is already near-optimal — is itself an important data science skill.

---

## 📦 How to Run This Project

```bash
# Clone the repo
git clone https://github.com/dktamta/Tuned-SVM-Iris-Classifier.git
cd Tuned-SVM-Iris-Classifier

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter

# Launch the notebook
jupyter notebook "Tuned SVM Iris Classifier.ipynb"
```

---

## 🌟 What I Learned

- 📐 Building and training a Support Vector Machine classifier
- 🎯 Using GridSearchCV to systematically tune C and gamma hyperparameters
- 📏 Evaluating multi-class classifiers using precision, recall, F1-score, and confusion matrices
- 🔍 Analyzing each class's feature distribution individually before modeling
- 🧠 Recognizing when hyperparameter tuning helps — and when it doesn't

---

## 🙌 Acknowledgements

Dataset: the classic Iris flower dataset introduced by Ronald Fisher (1936), accessed via Seaborn's built-in datasets.

---

## 👤 Author

**Deepak Kumar Tamta**
🧑‍💻 Data Scientist
🔗 [LinkedIn](https://www.linkedin.com/in/deepak-tamta/)
🐙 [GitHub](https://github.com/dktamta/)

---
