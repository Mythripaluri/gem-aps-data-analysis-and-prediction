cat << 'EOF' > README.md

# GEM APS Data Analysis and Prediction

This project analyzes the **Global Entrepreneurship Monitor (GEM) Adult Population Survey (APS)** data (2019–2021) to **predict entrepreneurial intention** using demographic and attitude-based features.

The workflow includes **data preprocessing, exploratory analysis, and machine learning** to identify factors driving entrepreneurship.

---

## 🚀 Features

- Preprocessing of multi-year GEM APS data
- Visualization of feature relationships and correlations
- Prediction of entrepreneurial intention using ML models
- Evaluation with metrics like Accuracy, F1-score, and ROC-AUC

---

## 📊 Dataset

- **Source:** [GEM APS Dataset](https://www.gemconsortium.org/data/sets?id=aps)
- **Final shape:** 429,910 rows × 8 columns
- **Key predictors:** `gender`, `age`, `hhsize`, `EB_CRSTART`, `BB_CRSTART`, etc.
- **Target:** `entrepreneurial_intention`

---

## 🧠 Models Used

- Logistic Regression, KNN, Decision Tree, SVM
- **Random Forest & XGBoost** (best performers, ~87% accuracy, ROC-AUC ~0.83)

---

## 🔑 Insights

- Behavioral factors (`EB_CRSTART`, `BB_CRSTART`) are stronger predictors than demographics.
- Males showed slightly higher entrepreneurial intention rates.
- Ensemble models outperformed linear ones.

---

## ⚙️ Usage

```bash
git clone https://github.com/Mythripaluri/gem-aps-data-analysis-and-prediction.git
cd gem-aps-data-analysis-and-prediction
pip install -r requirements.txt
python train_model.py
```
