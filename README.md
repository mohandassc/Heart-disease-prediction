# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview
This project uses Machine Learning classification algorithms to predict the possibility of heart disease based on patient medical attributes.

The objective is to analyze patient data, preprocess the dataset, and build predictive models to support heart disease risk prediction.

## 🎯 Objectives
- Analyze and understand patient health data.
- Perform data preprocessing and cleaning.
- Explore relationships between medical attributes.
- Build and evaluate classification models.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🤖 Machine Learning Algorithms
1. Logistic Regression
2. Random Forest Classifier

## 📈 Model Performance

The models were evaluated using an 80:20 train-test split with random_state=42.

| Model | Accuracy | ROC-AUC |
|---|---:|---:|
| Logistic Regression | 81% | — |
| Random Forest | 83% | 0.8891 |
| Tuned Random Forest | 83% | 0.8969 |

### Hyperparameter Tuning

GridSearchCV was used with 5-fold cross-validation and recall scoring to optimize the Random Forest model.

Best Parameters:
- n_estimators: 100
- max_depth: None
- min_samples_split: 5
- min_samples_leaf: 2

### Key Findings
- Random Forest achieved better accuracy than Logistic Regression.
- Hyperparameter tuning improved the ROC-AUC score.
- The tuned model achieved 0.8969 ROC-AUC.   

## ⚙️ Project Workflow
1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Encoding
5. Feature Scaling
6. Model Training
7. Model Evaluation

## 📊 Model Evaluation
The models are evaluated using appropriate classification metrics such as:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 📁 Repository Structure
- Jupyter Notebook
- Dataset files
- README documentation

## 🚀 Conclusion
This project demonstrates the application of supervised Machine Learning algorithms to a healthcare classification problem.

---
**Disclaimer:** This project is for educational purposes only and is not intended for medical diagnosis.
