# 🌳 Decision Tree Classifier

A Machine Learning project that uses a **Decision Tree Classifier** to predict passenger survival using the **Titanic dataset**.

## 📌 Project Overview

This project demonstrates how to build and evaluate a Decision Tree classification model using Python and Scikit-learn.

The notebook includes:

* Loading the Titanic dataset using Seaborn
* Exploring the dataset and checking missing values
* Handling missing values
* Encoding categorical features
* Splitting the dataset into training and testing sets
* Training a Decision Tree Classifier
* Evaluating model accuracy
* Visualizing the Decision Tree
* Exploring **pre-pruning**
* Exploring **post-pruning**
* Selecting a better-performing pruned model

## 📊 Dataset

The project uses the built-in **Titanic dataset** available through Seaborn.

The target variable is:

* `survived` — whether the passenger survived

The features used for prediction are:

* `pclass` — passenger class
* `sex` — passenger gender
* `fare` — ticket fare
* `embarked` — port of embarkation
* `age` — passenger age

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Seaborn
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 🔄 Project Workflow

```text
Titanic Dataset
      ↓
Data Exploration
      ↓
Missing Value Handling
      ↓
Categorical Encoding
      ↓
Feature & Target Selection
      ↓
Train/Test Split
      ↓
Decision Tree Classifier
      ↓
Model Evaluation
      ↓
Pre-Pruning
      ↓
Post-Pruning
      ↓
Best Model
```

## 🧹 Data Preprocessing

Missing values were handled using `SimpleImputer`.

* `age` → median value
* `embarked` → most frequent value

Categorical variables such as `sex` and `embarked` were converted into numerical values using `LabelEncoder`.

## 🌳 Decision Tree Model

A basic Decision Tree Classifier was first trained without pruning.

The initial model achieved an accuracy of approximately:

**75.75%**

The project then explored different tree depths as part of pre-pruning. A maximum depth of **4** achieved approximately **82.46%** accuracy on the test set.

## ✂️ Pre-Pruning

Different values of `max_depth` were tested:

```text
max_depth = 2 → 77.24%
max_depth = 3 → 80.60%
max_depth = 4 → 82.46%
```

Other values were also tested to compare their performance.

The notebook also explores `min_samples_split` to control how the tree grows.

## ✂️ Post-Pruning

The project also uses **Cost Complexity Pruning** with `ccp_alpha`.

The pruning path is calculated using:

```python
full_tree.cost_complexity_pruning_path(X_train, y_train)
```

Different `ccp_alpha` values are then evaluated to find a better-performing tree.

The selected model uses a pruned Decision Tree with `max_depth=4` and the best `ccp_alpha`.

## 📈 Result

The final model achieved approximately:

**Test Accuracy: 82.46%**

```text
0.8246268656716418
```

## 📁 Project Structure

```text
DecisionTreeClassifier/
│
├── decision_tree_classifier.ipynb
├── README.md
└── .gitignore
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/mayamandal-matureDeveloper/DecisionTreeClassifier.git
```

### 2. Install required libraries

```bash
pip install pandas numpy seaborn matplotlib scikit-learn jupyter
```

### 3. Open the notebook

```bash
jupyter notebook decision_tree_classifier.ipynb
```

Run the cells from top to bottom.

## 🎯 Learning Objectives

This project helped me understand:

* Data preprocessing
* Handling missing data
* Label encoding
* Train/test splitting
* Decision Tree classification
* Model evaluation
* Tree visualization
* Pre-pruning
* Post-pruning
* Cost Complexity Pruning
* Hyperparameter experimentation

## 👩‍💻 Author

**Maya Mandal**

GitHub: `https://github.com/mayamandal-matureDeveloper`
