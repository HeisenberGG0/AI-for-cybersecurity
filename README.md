# AI-for-cybersecurity
Artificial Intelligence · Cybersecurity
# URL Phishing Detection – Machine Learning for Cybersecurity

**Course:** Artificial Intelligence for Cybersecurity  
**Project Type:** Machine Learning · Cybersecurity · Classification  
**Development Environment:** Google Colab · Python

## Overview

This project was developed as part of the *Artificial Intelligence for Cybersecurity* university course.

The objective was to investigate the problem of identifying fraudulent URLs associated with phishing websites and develop a machine learning application capable of distinguishing between legitimate and malicious URLs.

Phishing attacks exploit deceptive web addresses to redirect users to fraudulent websites, potentially resulting in credential theft, financial fraud and unauthorized access to sensitive information.

The project explores the application of supervised machine learning techniques to phishing URL detection, comparing two classification algorithms to evaluate their predictive performance.

## Project Objectives

- Understand the cybersecurity challenges associated with phishing URL identification.
- Analyze a dataset containing URL-related features and classification labels.
- Develop a machine learning application for binary URL classification.
- Implement and train two different classification models.
- Compare model performance using statistical evaluation metrics.
- Analyze the importance and contribution of individual features.

## Dataset and Preprocessing

The application uses a phishing URL dataset containing **30 input features**, an index column and a target classification column (`Result`).

The target variable identifies two classes:

- `-1`: Legitimate URLs.
- `1`: Phishing URLs.

The preprocessing and preparation workflow includes:

- Dataset inspection and descriptive statistical analysis.
- Verification of missing values and data types.
- Feature and target separation.
- Stratified train-test split, using 80% of the data for training and 20% for testing.
- Feature standardization using `StandardScaler` for Logistic Regression.

The same training and testing split was used to compare both classification models.

## Machine Learning Models

Two supervised learning algorithms were implemented using Scikit-learn.

### 1. Logistic Regression

A Logistic Regression classifier was trained using standardized input features.

The model was configured with a maximum of 1,000 iterations and used to estimate the probability that a URL belongs to the phishing or legitimate class.

### 2. Random Forest Classifier

A Random Forest classifier was implemented using 100 decision trees.

Unlike Logistic Regression, Random Forest was trained on the original, non-standardized features, since feature scaling is not required by this algorithm.

The model was also used to investigate feature importance and identify which input characteristics contributed most to the classification process.

## Model Evaluation and Comparison

Both models were evaluated on the same test dataset using several classification metrics.

The evaluation included:

| Metric | Purpose |
|---|---|
| Accuracy | Overall proportion of correctly classified URLs |
| Precision | Reliability of positive phishing predictions |
| Recall | Ability to identify actual phishing URLs |
| F1-score | Balance between precision and recall |
| ROC Curve | Comparison of classification performance across different thresholds |
| AUC | Overall ability to distinguish between the two classes |

Additional evaluation and visualization techniques included:

- Confusion matrices for both models.
- Classification reports.
- Comparative ROC curves.
- AUC calculation.
- Summary table comparing Accuracy, F1-score and AUC.

## Feature Analysis

To better understand the behavior of the classification algorithms, two additional analyses were performed.

**Random Forest Feature Importance**

The feature importance scores extracted from the trained Random Forest model were used to identify and rank the most relevant input features.

**Logistic Regression Coefficients**

The model coefficients were analyzed to investigate the direction and relative contribution of individual features to the classification decision.

These analyses provide additional insight into the characteristics associated with phishing URL identification.

## Technologies and Libraries

- **Python** – Main programming language.
- **Google Colab** – Cloud-based development and execution environment.
- **Jupyter Notebook** – Interactive development and experimentation.
- **NumPy** – Numerical operations.
- **Pandas** – Dataset manipulation and analysis.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Data preprocessing, machine learning models and performance evaluation.

## Repository Structure

```text
URL-Phishing-Detection/
│
├── Phishing_Detection.ipynb
├── phishing_data.csv
├── presentation.pptx
└── README.md
```

## How to Run

The project was developed and tested using Google Colab.

1. Open `Phishing_Detection.ipynb` in Google Colab.
2. Upload the phishing dataset when prompted by the notebook.
3. Execute the notebook cells sequentially.
4. Review the model evaluation reports, comparison metrics and visualizations.

Alternatively, the notebook can be executed in a local Jupyter environment after installing the required Python libraries.

## Key Skills and Concepts

- Artificial Intelligence for Cybersecurity
- Supervised Machine Learning
- Phishing Detection
- Malicious URL Classification
- Logistic Regression
- Random Forest
- Data Preprocessing and Standardization
- Feature Importance Analysis
- Model Evaluation and Performance Comparison
- ROC Curves and AUC
- Python and Scikit-learn

## Academic Context

Developed as a university project for the course **Artificial Intelligence for Cybersecurity**.
