# AI/ML Internship Task - End-to-End ML Pipeline using Scikit-learn

##  Objective of the Task
The objective of this project is to build a production-ready machine learning pipeline using Scikit-learn to predict customer churn. The pipeline ensures reusable preprocessing, model training, evaluation, and deployment.

---

##  Methodology / Approach

### 1. Dataset
- Telco Customer Churn Dataset
- Contains customer demographics, account information, and service usage details

### 2. Data Preprocessing
- Handled missing values in numerical features
- Converted categorical variables using One-Hot Encoding
- Scaled numerical features using StandardScaler
- Removed irrelevant columns (e.g., Customer ID)

### 3. Pipeline Development
- Built a unified ML Pipeline using Scikit-learn Pipeline API
- Combined preprocessing and model training into a single workflow

### 4. Models Used
- Logistic Regression (baseline model)
- Random Forest Classifier (improved performance model)

### 5. Hyperparameter Tuning
- Used GridSearchCV to optimize Random Forest parameters
- Cross-validation applied for better generalization

### 6. Model Evaluation
- Accuracy Score
- Precision, Recall, F1-score
- Confusion Matrix

### 7. Model Export
- Final trained pipeline saved using Joblib for reuse and deployment

---

##  Key Results / Observations

- Random Forest performed better than Logistic Regression in capturing non-linear relationships
- Feature encoding and scaling significantly improved model performance
- Pipeline approach ensured clean, reusable, and production-ready workflow
- Model achieved strong accuracy and balanced F1-score on test data
- GridSearchCV improved model performance through optimal parameter selection

---

##  Technologies Used
- Python
- Scikit-learn
- Pandas
- NumPy
- Joblib
- Matplotlib / Seaborn
