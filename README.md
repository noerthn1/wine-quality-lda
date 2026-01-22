# Linear Discriminant Analysis on Wine Quality Data

## 📌 Project Overview
This project explores the use of **Linear Discriminant Analysis (LDA)** for supervised dimensionality reduction and classification on a real-world tabular dataset: the **UCI Wine Quality (Red Wine)** dataset.

Rather than treating wine quality as a regression problem, the task is reframed as a **multi-class classification problem**, allowing an investigation into how well LDA can separate overlapping classes and whether it provides advantages over other linear methods.

---

## 🎯 Objectives
- Apply Linear Discriminant Analysis to a non-toy, real-world dataset
- Examine LDA’s assumptions and practical limitations
- Visualize class separation using discriminant components
- Compare LDA against:
  - Logistic Regression (baseline)
  - PCA + Logistic Regression
- Evaluate performance using appropriate classification metrics

---

## 📂 Dataset
- **Source:** UCI Machine Learning Repository  
- **Dataset:** Wine Quality – Red Wine  
- **Samples:** 1,599  
- **Features:** 11 numerical physicochemical properties  
- **Target:** Wine quality score (originally 0–10)

### Target Engineering
The original quality scores were grouped into three classes:
- **Low:** quality ≤ 5  
- **Medium:** quality = 6  
- **High:** quality ≥ 7  

This transformation addresses class sparsity and enables meaningful multi-class classification with LDA.

---

## 🧠 Methodology

### 1. Data Preprocessing
- Verified absence of missing values
- Stratified train–test split (80/20)
- Feature standardization using `StandardScaler`
- Careful prevention of data leakage

### 2. Exploratory Data Analysis
- Class distribution analysis
- Feature scale inspection
- Class-wise feature behavior
- Approximate normality checks
- Correlation analysis

### 3. Modeling
- **Linear Discriminant Analysis**
  - Used for both dimensionality reduction and classification
  - Reduced data from 11 features to 2 discriminant components
- **Baseline Comparison**
  - Logistic Regression (no dimensionality reduction)
  - PCA (2 components) + Logistic Regression

### 4. Evaluation Metrics
- Accuracy
- Precision, Recall, F1-score
- Confusion Matrix
- Cross-validation (optional)

---

## 📊 Results Summary

- **Overall accuracy (LDA):** ~61%
- LDA performed well in identifying **low-quality wines**
- Significant overlap observed between **medium and high-quality** classes
- Performance aligned with EDA findings and known data noise

### Key Insight
LDA provided **interpretable discriminant directions** and competitive performance relative to Logistic Regression, while PCA-based features were less aligned with class separation due to their unsupervised nature.

---

## ⚠️ Limitations
- LDA assumes equal covariance matrices across classes
- Linear decision boundaries struggle with overlapping class distributions
- Class imbalance impacts minority-class recall
- Wine quality labels are inherently subjective

---

## 🔮 Possible Improvements
- Quadratic Discriminant Analysis (QDA)
- Class-weighted models
- Feature selection prior to LDA
- Nonlinear classifiers (e.g., SVM, Random Forest)
- Alternative class binning strategies

---

## 🛠️ Technologies Used
- Python
- Google Colab
- NumPy, Pandas
- scikit-learn
- Matplotlib, Seaborn

---

## 📌 Takeaway
This project demonstrates that **LDA is a valuable supervised dimensionality reduction technique** when interpretability matters, even when classification performance is constrained by real-world data overlap and noise.

---

## 📎 References
- UCI Machine Learning Repository: Wine Quality Dataset
- scikit-learn documentation
