# NLP Sentiment Analysis - Data Preprocessing

This project preprocesses Twitter data for sentiment analysis using various NLP techniques.

### Dataset
- **Source:** Kaggle Twitter Entity Sentiment Analysis
- **Size:** 998 tweets
- **Sentiments:** Positive, Negative, Neutral, Irrelevant

### Files
- `twitter_sample_1000.csv` - Original dataset
- `Twitter_Sentiment_Preprocessing.ipynb` - Jupyter notebook with all preprocessing steps
- `twitter_preprocessed_1000.csv` - Final preprocessed data (generated after running notebook)
- `preprocessing_analysis.png` - Statistical visualizations
- `pos_distribution.png` - Part-of-speech analysis

### Preprocessing Techniques Applied
1. Lowercasing
2. URL removal
3. @mention removal
4. Hashtag symbol removal (kept words)
5. Number removal
6. Emoji removal
7. Punctuation removal
8. Tokenization (NLTK)
9. Stopword removal (NLTK)
10. Lemmatization (spaCy)

### How to Run
1. Make sure you have the required libraries installed:
   ```
   pip install pandas numpy matplotlib seaborn nltk spacy
   python -m spacy download en_core_web_sm
   ```

2. Open the Jupyter notebook:
   ```
   jupyter notebook Twitter_Sentiment_Preprocessing.ipynb
   ```

3. Run all cells (Cell → Run All)

4. Output files will be generated in the same directory

### Results
- Average word count reduced from 18.68 to 10.01 words per tweet (46.4% reduction)
- Final vocabulary: 3,372 unique words
- All preprocessing steps demonstrated with examples

