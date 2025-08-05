# MLP Term-2 Assignment 2: Customer Exit Prediction (Kaggle)

This repository contains the complete solution for **MLP Assignment 2 (Term-2, 2025)** which involves building a machine learning model to predict customer exit behavior for a financial institution.

📌 **Kaggle Competition Link**: [Kaggle Notebook](https://www.kaggle.com/code/dewanggandhi/mlp-assignment-2)  
🎥 **Walkthrough Video**: [Watch Video](https://drive.google.com/file/d/19qcotmghwCcWXFpHnqCo3DxMCrWQTyDY/view?usp=sharing)  
🗓️ **Submission Deadline**: July 23, 2025

---

## 📂 Contents

- `mlp-assignment-2.ipynb` – Jupyter Notebook containing full code and analysis
- `README.md` – This file

---

## 🎯 Objective

To predict whether a customer will **exit** or **stay** using features in the dataset provided via Kaggle. This involves data analysis, preprocessing, model building, hyperparameter tuning, and generating predictions.

---

## ✅ Rubric Checklist

| Criteria | Status |
|---------|--------|
| ✔️ Identified data types of columns | ✅ Completed |
| ✔️ Presented descriptive statistics | ✅ Completed |
| ✔️ Handled missing values | ✅ Imputed |
| ✔️ Identified and removed duplicates | ✅ Done |
| ✔️ Handled outliers | ✅ Analyzed |
| ✔️ At least 3 visualizations | ✅ Provided |
| ✔️ Scaled & encoded features | ✅ Applied |
| ✔️ Built at least 7 models | ✅ 8 models built |
| ✔️ Hyperparameter tuning (3 models) | ✅ Done |
| ✔️ Compared model performances | ✅ Included |

---

## 🛠️ Tools and Libraries Used

- **Pandas / NumPy** – Data manipulation
- **Matplotlib / Seaborn** – Visualization
- **Scikit-learn** – Modeling & preprocessing
- **XGBoost** – Advanced gradient boosting
- **GridSearchCV / RandomizedSearchCV** – Hyperparameter tuning

---

## 📊 Key Visualizations

- Distribution of target variable (`exit_status`)
- Correlation heatmap of features
- Boxplots and histograms to detect outliers

---

## 🤖 Models Built

1. Logistic Regression  
2. Decision Tree Classifier  
3. Random Forest Classifier  
4. K-Nearest Neighbors  
5. Support Vector Classifier  
6. Gradient Boosting  
7. XGBoost  
8. Multi-Layer Perceptron (MLP Classifier)

Each model was evaluated using accuracy, precision, recall, and F1-score on a validation set.

---

## 🧪 Hyperparameter Tuning

- **Random Forest** – Tuned using GridSearchCV  
- **XGBoost** – Tuned using RandomizedSearchCV  
- **KNN** – Tuned manually with cross-validation

---

## 🧠 Final Model Selection

The best-performing model based on validation accuracy and Kaggle submission was **XGBoost**, which was used to generate the final predictions for the test dataset.

---

## 📤 Submission Format

Predictions were stored in the format specified in `sample_submission.csv` and uploaded to Kaggle for leaderboard scoring.

---

## 📎 Submission Instructions Followed

- [x] Joined Kaggle competition and submitted predictions  
- [x] Recorded video walkthrough under 10 minutes  
- [x] Made Kaggle Notebook public on submission day  
- [x] Filled submission form and shared video + notebook URLs

---

## 📌 Useful Links

- 🔗 [Competition Join Link](https://www.kaggle.com/t/acfeb22080454b3899eea94f01e64573)  
- 📄 [Submission & Peer Review Rubric](https://docs.google.com/document/d/e/2PACX-1vTGt489Zx6hsJUsAWXzsbPTpqnHPBrl7wtQkEoRkxGWptLTti53fOKtKpuZvLWpNva9KMarV-V25pUN/pub)  
- 📝 [Form Submission Link](https://forms.gle/7gtRvm5hB3FtuQA57)

---

## 📬 Contact

For any queries or clarifications, feel free to open an issue or contact the author via Kaggle profile.

---

**Note:** This project is a part of the MLP course curriculum and follows the academic guidelines for peer review and evaluation.
