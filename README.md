# Understanding the Machine Learning Workflow

## 1. Complete Workflow

### Raw Data
Unprocessed data collected from sources like databases, logs, or user activity.  
Example: customer details, transactions, usage history  

### Feature Engineering
Transform raw data into meaningful inputs (features).  
Example: number of complaints, monthly usage  

**Raw Data = original data**  
**Features = processed inputs used by the model**

### Model Training
The model learns patterns from features and finds relationships with the target output.

### Prediction
The trained model predicts outcomes for new data.  
Example: whether a customer will churn  

### Evaluation
Measures model performance using metrics like accuracy.

### Monitoring
Tracks model performance after deployment and detects changes over time.

---

## 2. Real-World Example: Churn Prediction

### Raw Data
Customer age, subscription type, usage, complaints  

### Features
Monthly usage, number of complaints, payment delays  

### What the Model Learns
Low usage + high complaints → higher chance of churn  

### Prediction
Probability or label (Will churn / Will not churn)

---

## 3. Failure Scenario

### Poor Feature Engineering
If features are not meaningful:
- Model learns wrong patterns  
- Accuracy decreases  

Example: ignoring usage behavior and using only age  

---

## 4. Scenario-Based Reasoning

### Problem
Model accuracy decreases after deployment  

### Failure Stage
Monitoring  

### Reason
- Data drift (customer behavior changes over time)  
- Old patterns no longer work  

### Solution
- Monitor performance  
- Retrain model with new data  

---

## Final Insight

Machine Learning is a continuous cycle:

**Data → Features → Model → Prediction → Evaluation → Monitoring → Retraining**