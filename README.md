# Twitter Sentiment Analysis Project
## Natural Language Processing

A complete NLP sentiment classification pipeline from data preprocessing through model optimization.

---

## Project Overview

This project implements an end-to-end sentiment analysis system for Twitter data, demonstrating the full machine learning workflow from raw text preprocessing to optimized classification models.

**Final Results:** 58% accuracy on 3-class sentiment classification (Positive, Negative, Neutral) using Support Vector Machine with optimized hyperparameters.

---

## Project Structure

### Task 1: Data Preprocessing
- **Dataset:** 806 tweets (stratified sample from Kaggle Twitter Entity Sentiment Analysis)
- **Pipeline:** 10-step preprocessing including tokenization, lemmatization, stopword removal
- **Output:** Clean, preprocessed dataset ready for machine learning

### Task 2: Model Building & Optimization
- **Models:** Naive Bayes, Logistic Regression, SVM, Random Forest
- **Evaluation:** Accuracy, Precision, Recall, F1-Score, Confusion Matrices
- **Optimization:** GridSearchCV with 5-fold cross-validation
- **Best Model:** SVM with linear kernel (58.4% accuracy, 0.5840 F1-score)

---

## Key Technologies

- **Python 3.8+**
- **Libraries:** scikit-learn, NLTK, pandas, NumPy, matplotlib, seaborn
- **Development:** Jupyter Notebook
- **Version Control:** GitLab

---

## Quick Start

```bash
# Clone repository
git clone https://github.com/dennisbrody/nlp_sentimet_analysis

# Install dependencies
pip install -r requirements.txt

# Run Task 1 (Preprocessing)
jupyter notebook Twitter_Sentiment_Preprocessing.ipynb

# Run Task 2 (Classification)
jupyter notebook Twitter_Sentiment_Classification.ipynb
```

---

## Repository Contents

```
├── Task1_Preprocessing/
│   ├── Twitter_Sentiment_Preprocessing.ipynb
│   ├── twitter_sample_1000.csv
│   ├── twitter_preprocessed_1000.csv
│   └── README.md
│
├── Task2_Classification/
│   ├── Twitter_Sentiment_Classification.ipynb
│   ├── twitter_preprocessed_1000.csv
│   ├── model_comparison_results.csv
│   ├── optimized_results.csv
│   └── README.md
│
├── requirements.txt
└── README.md
```

---

## Results Summary

| Model | Baseline Accuracy | Optimized Accuracy | F1-Score |
|-------|------------------|-------------------|----------|
| Naive Bayes | 57.41% | 57.50% | 0.5750 |
| Logistic Regression | 56.79% | 53.64% | 0.5364 |
| **SVM** | **54.94%** | **58.40%** | **0.5840** |
| Random Forest | 54.32% | 54.53% | 0.5453 |

**Key Finding:** Neutral sentiment proved most challenging (28-34% recall), consistent with sentiment analysis literature.

---

## Data Refinement Note

The original dataset included an "Irrelevant" class representing topic relevance rather than sentiment. For focused sentiment classification, this project filtered to three sentiment classes (Positive, Negative, Neutral), improving model clarity and performance.

---

## Future Improvements

- **Less aggressive preprocessing** to retain sentiment-bearing features (punctuation, capitalization, emojis)
- **Larger dataset** (2,000-5,000 samples) for improved generalization
- **Character-level n-grams** to capture informal language and misspellings
- **Class balancing** techniques (SMOTE) for neutral sentiment
- **Ensemble methods** combining multiple optimized models

Implementing these could potentially achieve 70-80% accuracy.

---
