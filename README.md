# AI Development Workflow Assignment

## Part 1: Short Answer Questions

### 1. Problem Definition
**Problem:** Predicting student dropout rates in a university.

**Objectives:**
1. Identify students at high risk of dropping out early.
2. Provide personalized interventions to improve retention.
3. Reduce overall dropout rate by 10% within an academic year.

**Stakeholders:**
- University administrators
- Academic advisors

**Key Performance Indicator (KPI):**
- Accuracy of predicting dropout risk (percentage of correctly classified students)

---

### 2. Data Collection & Preprocessing
**Data Sources:**
1. Student academic records (grades, attendance)
2. Demographic and socio-economic information (age, financial aid status)

**Potential Bias:**
- Socioeconomic bias: Students from underrepresented or low-income backgrounds may have higher dropout rates due to external factors.

**Preprocessing Steps:**
1. Handle missing values using imputation (mean for numerical, mode for categorical)
2. Normalize numerical features (e.g., GPA, attendance percentage)
3. Encode categorical variables (e.g., one-hot encoding for majors or departments)

---

### 3. Model Development
**Model Choice:**
- Random Forest – robust to outliers, handles mixed data types, interpretable via feature importance

**Data Split:**
- Training: 70%
- Validation: 15%
- Test: 15%

**Hyperparameters to Tune:**
1. `n_estimators` (number of trees) – affects stability and accuracy
2. `max_depth` – controls overfitting vs underfitting

---

### 4. Evaluation & Deployment
**Evaluation Metrics:**
1. F1-score – balances precision and recall for dropout prediction
2. ROC-AUC – evaluates model’s ability to discriminate between high and low-risk students

**Concept Drift:**
- When the relationship between student features and dropout changes over time
- **Monitoring:** Periodically retrain the model on recent data and track KPI trends

**Technical Challenge:**
- Scalability – handling increasing volumes of student records while maintaining prediction speed

---

## Part 2: Case Study Application

**Scenario:** Predicting 30-day patient readmission risk

### Problem Scope
**Problem:** Predict patients at risk of readmission within 30 days post-discharge

**Objectives:**
1. Reduce preventable readmissions
2. Improve patient outcomes
3. Optimize hospital resource allocation

**Stakeholders:**
- Hospital administrators
- Physicians and nurses

---

### Data Strategy
**Data Sources:**
1. Electronic Health Records (EHRs) – diagnoses, treatments, lab results
2. Demographics and lifestyle data – age, gender, comorbidities

**Ethical Concerns:**
1. Patient privacy and data confidentiality
2. Bias against minority or underserved populations

**Preprocessing Pipeline:**
1. Handle missing lab values using median imputation
2. Encode categorical variables (diagnosis codes, medications)
3. Normalize continuous variables (age, lab measurements)
4. Feature engineering: number of prior admissions, length of stay, comorbidity index

---

### Model Development
**Model Choice:** Gradient Boosted Trees (XGBoost) – effective on tabular data, handles missing values, interpretable

**Confusion Matrix (Hypothetical):**

|                | Predicted Readmit | Predicted No Readmit |
|----------------|-----------------|-------------------|
| Actual Readmit | 80              | 20                |
| Actual No Readmit | 30           | 170               |

**Precision:** 80 / (80 + 30) = 0.727  
**Recall:** 80 / (80 + 20) = 0.8

---

### Deployment
**Integration Steps:**
1. Deploy model as a REST API within hospital IT system
2. Connect EHR database for real-time predictions
3. Visualize risk scores in dashboards for clinicians
4. Set up automated alerts for high-risk patients

**Compliance:**
- Encrypt patient data in transit and at rest
- Access control and audit logs to ensure HIPAA compliance

---

### Optimization
- Apply regularization and cross-validation to prevent overfitting

---

## Part 3: Critical Thinking

### Ethics & Bias
**Impact of Biased Data:**
- Underrepresented groups may receive inaccurate risk predictions, leading to worse outcomes

**Mitigation Strategy:**
- Oversampling or reweighting for underrepresented groups and auditing predictions across demographics

### Trade-offs
- Complex models (XGBoost, deep learning) = higher accuracy, lower interpretability  
- Limited computational resources may require simpler models (logistic regression or small trees) sacrificing some accuracy

---

## Part 4: Reflection & Workflow Diagram

### Reflection
**Challenge:** Designing preprocessing pipeline balancing missing data, feature engineering, and ethical concerns  
**Improvement:** Use external datasets, more thorough feature selection, fairness audits

### Workflow Diagram
