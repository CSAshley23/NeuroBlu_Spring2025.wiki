# 1. Project Overview 

## Objective 

* The goal of this project is to develop a machine learning (ML) model that detects and cleans invalid or incorrect days_supply values in the drug_exposure table of NeuroBlu. 

## Motivation 

* Data Quality Issues: Inconsistencies in days_supply can lead to incorrect medication adherence studies, inaccurate dosage analysis, and flawed downstream analyses. 

* Manual Cleaning Challenges: Traditional rule-based cleaning is often incomplete or inaccurate due to the complexity of prescription patterns for mental health treatments. 

* ML-Based Solution: By leveraging historical patterns, medication dosage rules, and patient behavior, an ML model can automate and improve the detection and correction of days_supply values. 

# 2. Data Sources & Preprocessing 

## CDM Tables Involved 

* drug_exposure: Contains records of prescribed and dispensed drugs, including days_supply, quantity, dose, route, sig, etc. 

*  drug_era: Aggregates drug exposure episodes for a patient, providing a longitudinal view of medication history. 

* condition_occurrence: Provides diagnostic context (e.g., mental disorders related to prescriptions). 

* visit_occurrence: Links drug exposures to inpatient/outpatient settings. 

## Data Cleaning & Feature Engineering 

* Handling missing and inconsistent data (e.g., null or extreme values of days_supply). 

* Deriving new features: 

*   Drug-based: Strength, route, formulation, dosage, sig, and therapeutic class. 

*   Patient-based: Age, comorbidities, history of similar prescriptions. 

*   Prescribing patterns: Physician specialty, prescription setting (inpatient vs. outpatient). 

# 3. Machine Learning Model 

## Problem Definition 

* Classification Task: Predict whether days_supply is valid or incorrect. 
* Regression Task: If incorrect, predict the corrected days_supply. 

## Model Selection 

* Baseline Models: Logistic Regression, Decision Trees. 

* Advanced Models: Random Forest, Gradient Boosting (XGBoost, LightGBM), Deep Learning (LSTMs for sequence modeling). 

* Outlier Detection Approaches: Isolation Forest, One-Class SVM, Autoencoders. 

 
## Model Training & Evaluation  

### Training Data Generation:  

* Use valid historical data (confirmed correct days_supply values). 

* Simulate incorrect values by applying known error patterns (e.g., truncated, excessive, or default values). 

### Evaluation Metrics: 

* Classification: Precision, Recall, F1-Score for detecting incorrect records 

* Regression (if applicable): Mean Absolute Error (MAE), Root Mean Squared Error (RMSE). 

* Data Quality Metrics: Improvement in data completeness, consistency, and reliability post-cleaning. 
 
