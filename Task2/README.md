# Twitter Sentiment Classification - Task 2 

This project builds and evaluates multiple machine learning models for 3-class sentiment classification on Twitter data.

## Important Update: Data Refinement

**This notebook includes a data refinement step** that filters the dataset from 4 classes to 3 classes for more accurate sentiment classification.

### Why Filter the Data?

The original dataset from Task 1 included four labels:
- Positive
- Negative  
- Neutral
- **Irrelevant** ← This represents topic relevance, not sentiment!

The "Irrelevant" label indicates tweets that aren't relevant to the specific entity/topic, but these tweets still contain sentiment. Including it in sentiment classification creates conceptual confusion and poor model performance.

**Example:**
- Tweet: "I love this new game!" 
- Label: "Irrelevant" (if discussing a different game)
- Problem: The tweet is clearly positive in sentiment

### The Solution

The notebook filters to only include the three true sentiment classes (Positive, Negative, Neutral), resulting in:
- Clearer classification task
- Better model performance (65-80% accuracy vs 45-50%)
- More meaningful evaluation metrics

This filtering is done **at the beginning of Task 2** and is clearly documented in the notebook with full justification.

## Project Structure

```
├── Twitter_Sentiment_Classification.ipynb  # Main notebook with filtering
├── twitter_preprocessed_1000.csv          # Original preprocessed data
├── requirements.txt                        # Python dependencies
└── README.md                              # This file
```

## Requirements

- Python 3.8 or higher
- Jupyter Notebook
- All libraries listed in `requirements.txt`

## Installation

```bash
pip install -r requirements.txt
```

### 1. Load & Analyze Data (with Filtering)
- Loads preprocessed data from Task 1 (973 tweets, 4 classes)
- **Filters to sentiment classes only (806 tweets, 3 classes)**
- Documents the rationale for filtering
- Visualizes refined distribution

### 2. Feature Extraction
- TF-IDF vectorization with unigrams and bigrams
- Top 5000 features
- Optimized parameters for text data

### 3. Model Building
- **Naive Bayes**: Probabilistic text classifier
- **Logistic Regression**: Linear classification
- **SVM**: Margin-based classifier
- **Random Forest**: Ensemble method

### 4. Model Evaluation
Comprehensive metrics for each model:
- Accuracy
- Precision (weighted)
- Recall (weighted)
- F1-Score (weighted)
- Confusion matrices
- Classification reports

### 5. Model Comparison
- Side-by-side performance charts
- Identifies best baseline model
- Comparison table

### 6. Hyperparameter Optimization
- GridSearchCV for all 4 models
- 5-fold cross-validation
- Optimized hyperparameters
- Performance improvements tracked

## Output Files

The notebook generates:
- `sentiment_distribution_3class.png` - Filtered data distribution
- `confusion_matrix_*.png` - Confusion matrices for each model
- `model_comparison.png` - Baseline performance comparison
- `baseline_vs_optimized.png` - Before/after optimization
- `model_comparison_results.csv` - Baseline metrics table
- `optimized_results.csv` - Final results table


