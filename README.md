# decision-tree-iris
Decision Tree Classifier trained on the Iris dataset — includes tree visualization, entropy-based splitting, and full evaluation with accuracy, confusion matrix &amp; classification report.
# 🌳 Decision Tree Classifier on Iris Dataset

A beginner-friendly implementation of a **Decision Tree Classifier** using Python and Scikit-learn. This project trains a model on the classic Iris dataset, visualizes the decision tree, and evaluates performance using accuracy, confusion matrix, and a full classification report.

---

## 🔍 Overview

This notebook walks through a complete supervised classification workflow:

1. **Load** the Iris dataset from Scikit-learn
2. **Split** data into training and test sets (70/30, stratified)
3. **Train** a Decision Tree Classifier using entropy as the splitting criterion
4. **Visualize** the trained decision tree with color-coded nodes
5. **Evaluate** model performance with accuracy score, confusion matrix, and classification report

---

## 📁 Project Structure

```
decision-tree-iris/
│
├── Decision_Tree_.ipynb   # Main Jupyter Notebook
└── README.md              # Project documentation
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Core language |
| NumPy | Array and numerical operations |
| Scikit-learn | Dataset, model training & evaluation |
| Matplotlib | Decision tree visualization |
| Jupyter Notebook | Interactive development environment |

---

## 📊 Dataset — Iris

The built-in **Iris dataset** from Scikit-learn consists of 150 samples across 3 flower classes:

| Class | Label |
|---|---|
| Setosa | 0 |
| Versicolor | 1 |
| Virginica | 2 |

**Features:** Sepal length, Sepal width, Petal length, Petal width

---

## ⚙️ Model Configuration

```python
DecisionTreeClassifier(
    max_depth=3,
    criterion="entropy",
    random_state=42
)
```

- **`max_depth=3`** — limits tree depth to avoid overfitting
- **`criterion="entropy"`** — uses Information Gain for splitting decisions
- **`stratify=y`** — ensures balanced class distribution in train/test split

---

## 📈 Evaluation Metrics

The model is evaluated on the held-out test set (30%) using:

- **Accuracy Score** — overall percentage of correct predictions
- **Confusion Matrix** — breakdown of true vs. predicted labels per class
- **Classification Report** — precision, recall, and F1-score per class

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/decision-tree-iris.git
cd decision-tree-iris
```

### 2. Install dependencies

```bash
pip install numpy scikit-learn matplotlib notebook
```

### 3. Launch the notebook

```bash
jupyter notebook Decision_Tree_.ipynb
```

---

## 💡 Key Concepts Covered

- What is a Decision Tree and how it works
- Information Gain and Entropy as splitting criteria
- Stratified train/test splitting
- Tree visualization with `plot_tree()`
- Model evaluation with confusion matrix and classification report

---

## 🙌 Acknowledgements

Built as a learning project to explore classification algorithms and model evaluation techniques using the Scikit-learn library.
