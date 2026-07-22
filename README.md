#  Flipkart Customer Satisfaction (CSAT) Prediction using Machine Learning

##  Project Overview

This project aims to predict **Customer Satisfaction (CSAT) Scores** for Flipkart customer support interactions using Machine Learning. By analyzing customer service data, the model helps identify customer satisfaction levels, enabling businesses to improve support quality and enhance the overall customer experience.

The project follows a complete end-to-end Machine Learning pipeline, including data preprocessing, exploratory data analysis, feature engineering, model building, hyperparameter tuning, model evaluation, explainability, and deployment preparation.

---

##  Problem Statement

Customer satisfaction plays a vital role in the success of an e-commerce platform. Flipkart receives thousands of customer support requests daily, making manual analysis difficult and time-consuming.

The objective of this project is to build a machine learning model capable of predicting Customer Satisfaction (CSAT) scores based on customer interaction data. Accurate predictions can help businesses proactively identify dissatisfied customers, improve service quality, and support data-driven decision-making.

---

##  Dataset

The dataset contains customer support interaction details such as:

- Customer Remarks
- Channel Name
- Category
- Sub-category
- Agent Information
- Supervisor
- Manager
- Agent Shift
- Tenure Bucket
- Survey Response Date
- CSAT Score (Target Variable)

---

##  Project Workflow

### 1. Data Preprocessing
- Handling missing values
- Removing irrelevant columns
- Encoding categorical variables
- Text preprocessing (NLP)
- Feature scaling
- Handling class imbalance using SMOTE

### 2. Exploratory Data Analysis (EDA)
- Data visualization
- Outlier detection
- Feature distribution analysis
- Hypothesis testing

### 3. Feature Engineering
- NLP preprocessing of customer remarks
- Feature selection
- Data transformation

### 4. Machine Learning Models

- Logistic Regression
- XGBoost
- Random Forest

### 5. Hyperparameter Tuning

- GridSearchCV
- Cross Validation

### 6. Model Evaluation

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Classification Report
- Confusion Matrix

---

##  Model Performance

| Model | Accuracy |
|--------|---------:|
| Logistic Regression | 36.60% |
| XGBoost (Tuned) | **59.87%** |
| Random Forest | 57.17% |

**Best Performing Model:** XGBoost

---

## 🔍 Model Explainability

The final XGBoost model was analyzed using its built-in **Feature Importance**, allowing better interpretation of which features contributed most to predicting customer satisfaction.

---

##  Technologies Used

### Programming Language

- Python

### Libraries

- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- NLTK
- Joblib

### Machine Learning Techniques

- StandardScaler
- SMOTE
- Logistic Regression
- Random Forest
- XGBoost
- GridSearchCV

---

##  Project Structure

```
Flipkart-CSAT-Prediction/
│
├── data/
│   └── flipkart_csat.csv
│
├── notebook/
│   └── Flipkart_CSAT_Prediction.ipynb
│
├── model/
│   └── best_xgboost_model.pkl
│
├── README.md
└── requirements.txt
```

---

##  How to Run

1. Clone the repository

```bash
git clone https://github.com/yourusername/Flipkart-CSAT-Prediction.git
```

2. Navigate to the project directory

```bash
cd Flipkart-CSAT-Prediction
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook and run all cells.

---

##  Future Improvements

- Deploy the model as a web application.
- Improve prediction accuracy using advanced feature engineering.
- Integrate sentiment analysis using transformer-based NLP models.
- Build a real-time customer satisfaction dashboard.

---

##  Author

**Yasminbano Sheikh**

B.Tech Computer Science Engineering 

---

##  Acknowledgement

This project was developed as part of a Machine Learning internship/capstone to demonstrate an end-to-end machine learning workflow for customer satisfaction prediction.