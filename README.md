# Data Science & Machine Learning Experiments 🧪

This repository contains a comprehensive collection of Data Science experiments and Machine Learning implementations developed for practical exams and course work. The project covers a wide range of topics from basic data manipulation to advanced distributed computing with PySpark.

## 📁 Repository Overview

The repository is organized into multiple Jupyter Notebooks, each focusing on a specific experiment or algorithm.

### 📓 Experiments Index

| Exp No. | Title | Description | Dataset |
| :--- | :--- | :--- | :--- |
| **Exp 1** | Data Preprocessing | Handling missing values, feature scaling (MinMaxScaler), and encoding. | Titanic |
| **Exp 2** | Exploratory Data Analysis (EDA) | Basic data manipulation and statistical analysis using Pandas. | Various |
| **Exp 3** | EDA & Pandas Basics | Further exploration of Pandas functionalities and data cleaning. | Various |
| **Exp 4** | Linear Regression | Predicting house prices using the Linear Regression algorithm. | Boston Housing |
| **Exp 5** | Logistic Regression | Binary classification for predictive analysis (e.g., Social Network Ads). | Social Network Ads |
| **Exp 6** | Naive Bayes Classification | Implementation of Gaussian Naive Bayes for multiclass classification. | Iris |
| **Exp 8** | Advanced Titanic Analysis | Deep dive into survivor demographics and feature correlations. | Titanic |
| **Exp 9** | Data Visualization | Comparative visualization (Box Plots) across gender, age, and survival. | Titanic |
| **Exp 10**| Statistical Visualization | Advanced plotting using Seaborn for multi-dimensional data. | Iris / Various |
| **Exp 11**| Impala Database Lab | Database connectivity, SQL operations, and Parquet storage management. | Student DB |
| **Exp 12**| Distributed Computing | Big Data processing using PySpark RDDs and Word Count implementation. | Text Data |

## 📊 Datasets Included

The following datasets are used throughout the experiments:
- `iris.csv`: Classic flower classification data.
- `Titanic-Dataset.csv`: Survival prediction and demographic analysis.
- `BostonHousing_prc4.csv`: Regression data for property value prediction.
- `Social_Network_Ads_NJ.csv`: User purchase behavior data.
- `academic_performance_cleaned.csv`: Student performance metrics.

## 🛠️ Technology Stack

- **Languages**: Python 3.11+
- **Data Manipulation**: `pandas`, `numpy`
- **Machine Learning**: `scikit-learn`
- **Visualization**: `matplotlib`, `seaborn`
- **Big Data / DB**: `pyspark`, `impala-py`
- **Environment**: Jupyter Notebook / VS Code

## 🚀 Getting Started

### Prerequisites
Ensure you have Python installed. It is recommended to use a virtual environment.

### Setup Instructions
1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd CS
   ```
2. **Create and activate a virtual environment**:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux/Mac:
   source .venv/bin/activate
   ```
3. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn pyspark impyla
   ```
4. **Launch Jupyter**:
   ```bash
   jupyter notebook
   ```

---
**Author**: Priyanshu Manke (Roll No: B-37)
**Purpose**: Data Science Practical Examination Prep
