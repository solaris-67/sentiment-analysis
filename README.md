# Sentiment Analysis of Georgian Political Headlines

Created as a personal data analysis project exploring sentiment trends in political media coverage.

This project performs exploratory data analysis and sentiment analysis on English-language political headlines collected from **civil.ge**. The goal is to understand how sentiment in political reporting changes over time and to extract linguistic patterns from the dataset.

---

## Project Overview

The project includes:
- Data cleaning and preprocessing
- Time-series analysis of headline frequency
- Sentiment analysis using TextBlob
- Classification of headlines into positive, neutral, and negative categories
- Visualization of sentiment trends over time
- Most frequent word analysis

---

## Dataset

The dataset (`data-headlines.csv`) contains:
- `headline` — news headline text
- `date` — publication date of the article

The data spans political headlines from approximately 2020–2022 (depending on collection).

---

## Technologies Used

- Python 3
- pandas — data manipulation
- matplotlib — visualization
- TextBlob — sentiment analysis
- NLTK — stopword filtering
- collections.Counter — word frequency analysis

---

## Workflow

### 1. Data Preprocessing
- Convert date column to datetime format
- Extract year information
- Set date as index for time-series analysis

### 2. Time-Series Analysis
- Monthly aggregation of headline counts
- Visualization of publishing trends over time

### 3. Sentiment Analysis
- Apply TextBlob polarity scoring to each headline
- Categorize sentiment into:
  - Positive (> 0.1)
  - Neutral (-0.1 to 0.1)
  - Negative (< -0.1)

### 4. Visualization
- Sentiment distribution bar chart
- Average sentiment over time
- Most positive and negative headlines

### 5. Text Analysis
- Tokenization of headlines
- Removal of English stopwords
- Frequency analysis of most common terms

---

## Key Insights

- Trends in political news volume over time
- Overall sentiment distribution of headlines
- Changes in average sentiment across months
- Most frequently used political terms in reporting

---

## How to Run

1. Clone this repository:
```bash
git clone https://github.com/your-username/sentiment-analysis-headlines.git

Install dependencies:
```bash
pip install pandas matplotlib textblob nltk

Run the script or Jupyter notebook:
```bash
python main.py

Future Improvements
Use more advanced NLP models (e.g., VADER, BERT)
Add Georgian-language sentiment analysis support
Improve preprocessing (lemmatization, n-grams)
Build interactive dashboard (Plotly / Streamlit)
Expand dataset beyond Civil.ge
