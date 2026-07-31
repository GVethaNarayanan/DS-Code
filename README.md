# DS-Code: Data Science & Machine Learning Experiments

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=flat&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository contains a curated set of data science, statistical analysis, and machine learning experiments implemented using Jupyter Notebooks. These experiments cover fundamental data manipulation, exploratory data analysis (EDA), statistical hypothesis testing, predictive modeling, and introductory time series analysis.

---

## 📂 Repository Structure

The repository is organized into five structured experiments:

```text
DS-Code/
├── .gitignore
├── README.md
├── Experiment 1/
│   └── experiment1.ipynb
├── Experiment 2/
│   ├── experiment2.ipynb
│   ├── sample.csv
│   └── sample.xlsx
├── Experiment 3/
│   ├── experiment3.ipynb
│   ├── Pima Indian.csv
│   └── uci_diabetes.csv
├── Experiment 4/
│   ├── experiment4.ipynb
│   └── uci_diabetes.csv
└── Experiment 5/
    ├── experiment5.ipynb
    ├── Pima Indian.csv
    └── uci_diabetes.csv
```

---

## 🔬 Experiment Details

### 🧪 [Experiment 1](file:///c:/Users/Dell/OneDrive/Desktop/DS%20Code/Experiment%201/experiment1.ipynb) — Environment Setup & Verification
* **Objective:** Establish and verify a robust Python environment for data science.
* **Details:**
  * Checks and prints versions of critical libraries: **NumPy**, **Pandas**, **Matplotlib**, **Seaborn**, **SciPy**, **Plotly**, **Bokeh**, and **Statsmodels**.
  * Verifies dependency compatibility for subsequent computational notebooks.

### 🧪 [Experiment 2](file:///c:/Users/Dell/OneDrive/Desktop/DS%20Code/Experiment%202/experiment2.ipynb) — Scientific Computing & Data Wrangling
* **Objective:** Implement fundamental array computations and data manipulation techniques.
* **Details:**
  * **NumPy Operations:** Multidimensional array creation, indexing, slicing, reshaping, Boolean operations, fancy indexing, and structured arrays.
  * **Pandas Operations:** Series and DataFrame manipulation, reading/writing CSV and Excel files, group by operations, sorting, and deduplication.
  * **Visualization:** Exploratory plotting (Histograms, Box Plots, and Pair Plots) on the classic *Iris Dataset* using Seaborn and Matplotlib.

### 🧪 [Experiment 3](file:///c:/Users/Dell/OneDrive/Desktop/DS%20Code/Experiment%203/experiment3.ipynb) — Regression Analysis & Dataset Comparisons
* **Objective:** Perform statistical analyses and build basic regression models on diabetes clinical data.
* **Details:**
  * **Part A:** Univariate statistical analysis of features in Pima Indian and UCI Diabetes datasets.
  * **Part B:** Training and evaluation of baseline **Linear** and **Logistic Regression** models.
  * **Part C:** Implementation of **Multiple Linear Regression** on the UCI Diabetes dataset to study multi-feature relationships.
  * **Part D:** Comparative analysis between the Pima Indian Diabetes dataset and the UCI Diabetes dataset.

### 🧪 [Experiment 4](file:///c:/Users/Dell/OneDrive/Desktop/DS%20Code/Experiment%204/experiment4.ipynb) — Exploratory Data Visualization & Hypothesis Testing
* **Objective:** Perform statistical validation of data observations using statistical inference.
* **Details:**
  * **Data Visualization:** Deeper visual analysis of feature distributions and target correlations.
  * **T-Test:** Conducting two-sample independent t-tests to evaluate differences between sample means (e.g., comparing attributes based on patient sex).
  * **ANOVA (Analysis of Variance):** Performing one-way ANOVA to evaluate differences across multiple group means (e.g., across distinct BMI categories).

### 🧪 [Experiment 5](file:///c:/Users/Dell/OneDrive/Desktop/DS%20Code/Experiment%205/experiment5.ipynb) — Predictive Modeling & Time Series Basics
* **Objective:** Construct, validate, and evaluate predictive machine learning models and explore temporal analysis.
* **Details:**
  * **Linear Regression:** Building and validating a regression pipeline with split-train-test steps, evaluating via Mean Squared Error (MSE) and R-squared ($R^2$).
  * **Logistic Regression:** Training a classification pipeline to predict diabetes diagnosis, evaluating with Accuracy, Confusion Matrix, and Classification Report (Precision, Recall, F1-score).
  * **Time Series Analysis:** Converting static records into a daily frequency time series, setting datetime indices, resampling data, and performing basic trend visualization.

---

## 📊 Datasets Used

This project utilizes several benchmark datasets:
1. **Pima Indian Diabetes Dataset (`Pima Indian.csv`):** Contains clinical measurements for female patients of Pima Indian heritage, used for binary classification tasks.
2. **UCI Diabetes Dataset (`uci_diabetes.csv`):** A clinical dataset from the UCI Machine Learning Repository, ideal for regression and classification tasks.
3. **Iris Dataset:** Loaded directly from `sklearn.datasets`, representing flowers and their petal/sepal measurements.
4. **Sample Files (`sample.csv`, `sample.xlsx`):** Toy files used to verify input/output (IO) parsing functionality.

---

## ⚙️ Installation & Usage

To run these experiments locally, follow the steps below:

### 1. Clone the Repository
```bash
git clone https://github.com/GVethaNarayanan/DS-Code.git
cd DS-Code
```

### 2. Install Required Dependencies
Create a virtual environment (optional but recommended) and install the libraries:
```bash
pip install -r requirements.txt
```
*(If a `requirements.txt` is not present, you can install them directly)*:
```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn statsmodels plotly bokeh openpyxl
```

### 3. Start Jupyter Notebook / Lab
```bash
jupyter notebook
```
Navigate to any folder (`Experiment 1` to `Experiment 5`) and open the respective `.ipynb` file.

---

## 📜 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
