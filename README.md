# Insurance Fraud Detection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/yourusername/Insurance_fraud_detection/blob/main/Fraud_detection_clasifier.ipynb)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.7+](https://img.shields.io/badge/python-3.7+-blue.svg)](https://www.python.org/downloads/)

A machine learning project to detect fraudulent insurance claims using classification algorithms.

## 📦 Required Packages

```bash
# Core Data Science Libraries
pandas>=1.3.0
numpy>=1.21.0

# Visualization
matplotlib>=3.4.0
seaborn>=0.11.0

# Machine Learning
scikit-learn>=0.24.0
```

### Installation

Install all required packages using pip:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Or using the requirements file (if available):

```bash
pip install -r requirements.txt
```


## 📋 Project Overview

This project implements a fraud detection system for insurance claims using machine learning techniques. The model analyzes various features of insurance claims to predict whether a claim is fraudulent or legitimate.

## 📊 Dataset

The dataset (`insurance_claims.csv`) contains insurance claim records with the following key features:

- **Customer Information**: months_as_customer, age, policy details
- **Policy Details**: policy_number, policy_bind_date, policy_state, policy_csl, policy_deductable, policy_annual_premium, umbrella_limit
- **Insured Information**: insured_zip, insured_sex, insured_education_level, insured_occupation, insured_hobbies, insured_relationship, capital-gains, capital-loss
- **Incident Details**: incident_date, incident_type, collision_type, incident_severity, authorities_contacted, incident_state, incident_city, incident_location, incident_hour_of_the_day, number_of_vehicles_involved, property_damage, bodily_injuries, witnesses, police_report_available
- **Claim Information**: total_claim_amount, injury_claim, property_claim, vehicle_claim
- **Vehicle Information**: auto_make, auto_model, auto_year
- **Target Variable**: fraud_reported (Y/N)

### Missing Values
The dataset contains some missing values in the following columns:
- collision_type: 178 missing values
- authorities_contacted: 91 missing values
- property_damage: 360 missing values
- police_report_available: 343 missing values
- _c39: 1000 missing values (dropped from analysis)

## 🔧 Technologies Used

- **Python 3.x**
- **pandas** - Data manipulation and analysis
- **numpy** - Numerical computing
- **matplotlib** - Data visualization
- **seaborn** - Statistical data visualization
- **scikit-learn** - Machine learning library
  - train_test_split
  - StandardScaler
  - LogisticRegression
  - accuracy_score, confusion_matrix, classification_report

## 🚀 Methodology

### 1. Data Loading and Preprocessing
- Load the insurance claims dataset
- Handle missing values (replace "?" with NaN)
- Drop irrelevant columns (_c39)
- Remove columns with \u003e70% missing values

### 2. Exploratory Data Analysis (EDA)
- Analyze data distributions
- Visualize relationships between features
- Identify patterns in fraudulent vs. legitimate claims

### 3. Feature Engineering
- Handle missing values
- Encode categorical variables
- Scale numerical features using StandardScaler

### 4. Model Training
- Split data into training and testing sets
- Train Logistic Regression classifier
- Evaluate model performance

### 5. Model Evaluation
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

## 📁 Project Structure

```
Insurance_fraud_detection/
│
├── data/
│   └── insurance_claims.csv          # Dataset
│
├── Fraud_detection_clasifier.ipynb   # Main Jupyter notebook
├── catboost_info/                    # CatBoost model information
└── README.md                          # Project documentation
```

## 💻 Installation and Usage

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Running the Project

1. Clone the repository:
```bash
git clone https://github.com/yourusername/Insurance_fraud_detection.git
cd Insurance_fraud_detection
```

2. Open the Jupyter notebook:
```bash
jupyter notebook Fraud_detection_clasifier.ipynb
```

3. Run all cells to:
   - Load and preprocess the data
   - Perform exploratory data analysis
   - Train the fraud detection model
   - Evaluate model performance

## 📈 Results

The model's performance metrics will be displayed in the notebook, including:
- **Accuracy**: Overall prediction accuracy
- **Precision**: Proportion of predicted frauds that are actually fraudulent
- **Recall**: Proportion of actual frauds that are correctly identified
- **F1-Score**: Harmonic mean of precision and recall

## 🔍 Key Insights

- The dataset contains 1000 insurance claim records
- Multiple features contribute to fraud detection including incident details, claim amounts, and policy information
- Missing data handling is crucial for model performance
- Logistic Regression provides a baseline for fraud classification

## 🎯 Future Improvements

- [ ] Implement additional classification algorithms (Random Forest, XGBoost, Neural Networks)
- [ ] Perform feature importance analysis
- [ ] Handle class imbalance if present
- [ ] Implement cross-validation for robust evaluation
- [ ] Create a web interface for real-time fraud prediction
- [ ] Add more advanced feature engineering techniques
- [ ] Optimize hyperparameters using GridSearchCV or RandomizedSearchCV

## 📝 License

This project is licensed under the MIT License - see below for details:

```
MIT License

Copyright (c) 2025 Mehdi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```


## 👤 Author

**Mehdi**

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## ⭐ Show your support

Give a ⭐️ if this project helped you!

---

**Note**: This is an educational project for learning machine learning and fraud detection techniques. The model should be further validated and tested before any production use.
