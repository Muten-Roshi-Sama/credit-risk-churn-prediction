

# Assignment 2: bank churn

Goal : Help a bank predict customer churn.


`Bank_Churn.csv`: 20,000 customers and 162 columns

|Role    | Variable  |   Meaning|
|------|------|------|
|Target (outcome)|churn    | 0 = stayed, 1 = left the bank|
|Treatment (action)| contacted   |0 = not contacted, 1 = contacted|
|Customer inputs |  160 variables   |Anonymised customer characteristics|


Answer those 3 questions : 
1. Aim for the highest ROC AUC
    Predict who will churn. Compare three model types and try to improve each.
2. Sampling and thresholds
    Use your best Q1 model: compare no resampling, random undersampling and random oversampling and optimize the threshold.
3. Estimate the causal effect of contact
    Estimate how contact changes churn probability using an S-learner and a T-learner.

Deadline: 14 December 2026 at 23:59 (Belgian time)


```bash
# Create environment
python -m venv venv
source venv/bin/activate         # Windows: venv\Scripts\activate

# Install
pip install -r requirements.txt
```