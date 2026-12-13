# 📊 Customer Churn Prediction – Supervised Machine Learning

## 📌 Project Overview

Customer churn refers to the situation when customers stop using a company's products or services. Predicting customer churn helps businesses identify customers who are likely to leave and take preventive actions to retain them.

This project focuses on predicting customer churn in the telecommunications industry using Supervised Machine Learning techniques.

Using the IBM Telco Customer Churn dataset, I performed Exploratory Data Analysis (EDA), data preprocessing, feature engineering, handling class imbalance, and implemented multiple classification algorithms to predict customer churn.

The project also compares different machine learning models based on their performance and identifies the most suitable model for customer retention strategies.

## 🎯 Project Objectives

- Understand customer churn and its impact on businesses.
- Perform Exploratory Data Analysis (EDA) to identify churn patterns.
- Clean and preprocess the dataset.
- Handle missing values and categorical variables.
- Perform feature engineering.
- Handle class imbalance using SMOTE.
- Implement and compare multiple classification algorithms.
- Perform hyperparameter tuning.
- Evaluate models using classification metrics.
- Save the final trained model pipeline for future predictions.

## 📂 Dataset Information

**Dataset:** IBM Telco Customer Churn

**Source:** IBM Telco Customer Churn Dataset

- Total Records: 7,043
- Total Features: 21
- Target Variable: `Churn`

The dataset contains customer information such as:

- Customer demographics
- Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Services
- Payment Methods
- Additional Services
- Customer Churn Status

The target variable indicates whether a customer has left the company.

## 🛠️ Technologies & Libraries Used

**Programming Language:**
- Python

**Libraries:**
- Pandas – Data manipulation and analysis
- NumPy – Numerical computations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine Learning algorithms and evaluation
- Imbalanced-learn – Handling class imbalance using SMOTE
- Joblib – Saving and loading the trained model

## 🔍 Project Workflow

### 1. Problem Understanding
- Understanding customer churn.
- Identifying why churn prediction is important for telecom companies.
- Understanding business applications of customer retention.

### 2. Exploratory Data Analysis (EDA)
- Dataset inspection and statistical analysis.
- Univariate analysis.
- Bivariate analysis.
- Churn distribution analysis.
- Analysis of customer tenure and monthly charges.
- Churn analysis based on contract types.
- Correlation analysis using heatmaps.

**Key Findings:**
- Month-to-month contract customers show higher churn risk.
- Customers with shorter tenure are more likely to leave.
- Higher monthly charges are associated with increased churn risk.
- Longer-term contracts are associated with better customer retention.

### 3. Data Preprocessing & Feature Engineering
- Removed unnecessary customer ID column.
- Handled missing values in `TotalCharges`.
- Converted `TotalCharges` into numeric format.
- Created tenure groups.
- Created a feature to count additional services.
- Encoded categorical variables.
- Applied One-Hot Encoding where required.
- Performed an 80:20 stratified train-test split.
- Applied StandardScaler to numerical features.

### 4. Handling Class Imbalance
Used **SMOTE (Synthetic Minority Oversampling Technique)** to balance the training dataset.

SMOTE was applied only to the training data to prevent data leakage and maintain the original distribution of the test dataset.

### 5. Machine Learning Models

Implemented the following Supervised Learning classification algorithms:

**1. K-Nearest Neighbors (KNN)**
- Implemented KNN classification.
- Tuned the value of K.
- Evaluated model performance using classification metrics.

**2. Naive Bayes (GaussianNB)**
- Implemented Gaussian Naive Bayes.
- Evaluated predictions using confusion matrix and ROC curve.
- Studied the conditional independence assumption.

**3. Support Vector Machine (SVM)**
- Implemented SVM using an RBF kernel.
- Performed hyperparameter tuning using different C values.
- Used 3-fold cross-validation.

**4. Decision Tree Classifier**
- Implemented Decision Tree classification.
- Tuned maximum tree depth.
- Analyzed feature importance.
- Compared SMOTE with class-weight balancing.

### 6. Model Evaluation & Comparison

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- AUC-ROC
- Training Time

Additional visualizations included:
- Confusion Matrices
- ROC Curves
- Precision vs Recall Comparison
- Feature Importance Graphs

### 7. Error Analysis & Business Insights

- Analyzed False Negatives to understand missed churn customers.
- Identified important features influencing churn predictions.
- Studied customer characteristics associated with higher churn risk.
- Developed business recommendations for customer retention.

### 8. Model Deployment Preparation

- Created a machine learning pipeline.
- Integrated StandardScaler, SMOTE, and the selected classification model.
- Saved the trained pipeline using Joblib.
- Loaded the saved pipeline for future predictions.
- Tested predictions on sample customers.

## 📈 Model Performance Comparison

The following results were obtained during model evaluation:

| Model | Accuracy | Precision | Recall | F1-Score | AUC-ROC |
|---|---:|---:|---:|---:|---:|
| KNN | 73.31% | 49.82% | 73.26% | 59.31% | 79.31% |
| Naive Bayes | 73.60% | 50.17% | 78.61% | 61.25% | 82.17% |
| SVM | 77.00% | 55.58% | 66.58% | 60.58% | 80.08% |
| Decision Tree | 73.88% | 50.56% | 72.99% | 59.74% | 80.13% |

### Best Model Observations

- **Highest Accuracy:** SVM
- **Highest Recall:** Naive Bayes
- **Highest F1-Score:** Naive Bayes
- **Highest AUC-ROC:** Naive Bayes

Naive Bayes achieved the highest recall of approximately 78.61%, making it effective at identifying customers who are likely to churn.

Since identifying potential churners is an important business objective, recall plays a significant role in selecting an appropriate model.

## 💡 Key Business Insights

1. Customers with month-to-month contracts have a higher likelihood of leaving.
2. Customers in their initial months of subscription require additional attention.
3. Higher monthly charges can increase customer dissatisfaction and price sensitivity.
4. Additional services can improve customer engagement and retention.
5. Companies can use churn predictions to prioritize retention campaigns and personalized offers.

## 🚀 Business Application

This project can be applied to telecom companies such as Jio and Airtel.

A customer retention team can use churn predictions to:

- Identify customers who are at risk of leaving.
- Prioritize high-risk customers.
- Offer personalized discounts and retention plans.
- Improve customer satisfaction.
- Reduce customer acquisition costs.
- Increase customer lifetime value.

## 📁 Project Structure

```text
Customer-Churn-Prediction/
│
├── CustomerChurn_SupervisedLearning.ipynb
│
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── churn_model.pkl
│
└── README.md
```

## ⚙️ How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone https://github.com/your-username/Customer-Churn-Prediction.git
```

**Step 2:** Navigate to the project directory.

```bash
cd Customer-Churn-Prediction
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn joblib
```

**Step 4:** Open the Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `CustomerChurn_SupervisedLearning.ipynb` and execute the cells.

Make sure the dataset is available in the project directory and update the dataset path in the notebook if required.

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis.
- Data Cleaning and Preprocessing.
- Feature Engineering.
- Categorical Encoding.
- Feature Scaling.
- Handling Imbalanced Datasets.
- SMOTE.
- Supervised Machine Learning.
- Classification Algorithms.
- Hyperparameter Tuning.
- Cross-Validation.
- Model Evaluation.
- ROC-AUC Analysis.
- Machine Learning Pipelines.
- Model Saving and Loading.
- Business-oriented Data Analysis.

---

⭐ If you find this project interesting, feel free to explore the repository!
