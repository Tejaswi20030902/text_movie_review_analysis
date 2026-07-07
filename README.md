# 🎬 Movie Review Sentiment Analysis using NLP

## 📌 Project Overview

This project uses **Natural Language Processing (NLP)** and **Machine Learning** to classify movie reviews as **Positive** or **Negative**. The model analyzes the textual content of reviews and predicts the sentiment expressed by the reviewer.

Sentiment analysis is widely used in industries such as entertainment, e-commerce, social media monitoring, and customer feedback analysis to understand user opinions and make data-driven decisions.

---

# 🎯 Problem Statement

Movie reviews provide valuable insights into audience opinions. However, manually analyzing thousands of reviews is time-consuming.

The objective of this project is to automatically classify movie reviews into:

- 😊 Positive
- 😞 Negative

using Natural Language Processing and Machine Learning techniques.

---

# 📂 Dataset

**Dataset:** IMDb Movie Reviews Dataset

The dataset contains:

- Movie Reviews (Text)
- Sentiment Label

### Target Variable

| Sentiment | Label |
|-----------|-------|
| Positive | 1 |
| Negative | 0 |

---

# 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- WordCloud
- Scikit-learn
- Jupyter Notebook

---

# 📊 Exploratory Data Analysis (EDA)

Performed EDA to understand the dataset.

### Analysis Included

- Dataset Information
- Missing Value Analysis
- Duplicate Value Check
- Review Length Distribution
- Sentiment Distribution
- Word Frequency Analysis
- Positive vs Negative Review Comparison
- WordCloud Visualization

---

# 🧹 Text Preprocessing

The following NLP preprocessing techniques were applied:

- Convert text to lowercase
- Remove punctuation
- Remove special characters
- Remove numbers
- Tokenization
- Stopword Removal
- Stemming
- Lemmatization
- Remove extra spaces

These preprocessing steps improve text quality before feature extraction.

---

# 🔤 Feature Extraction

Text data was converted into numerical features using:

### Bag of Words (BoW)

- Counts word frequency
- Simple and effective
- Generates sparse vectors

### TF-IDF (Term Frequency–Inverse Document Frequency)

- Measures word importance
- Reduces the influence of common words
- Produces better representations for many NLP tasks

---

# 🤖 Machine Learning Models

The following classification algorithms were implemented:

## Logistic Regression

- Strong baseline model for text classification
- Efficient and interpretable

## Naive Bayes

- Probabilistic classifier
- Performs exceptionally well on text data

## K-Nearest Neighbors (KNN)

- Classifies reviews based on similarity
- Simple but computationally expensive

## Decision Tree

- Learns decision rules from extracted features
- Easy to understand and visualize

---

# 📈 Model Evaluation

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

# 📊 Project Workflow

```
Movie Reviews
       │
       ▼
Text Cleaning
       │
       ▼
Tokenization
       │
       ▼
Stopword Removal
       │
       ▼
Stemming / Lemmatization
       │
       ▼
Feature Extraction
 (BoW / TF-IDF)
       │
       ▼
Train-Test Split
       │
       ▼
Model Training
       │
       ▼
Prediction
       │
       ▼
Evaluation
```

---

# 📁 Project Structure

```
Movie-Review-Sentiment-Analysis/
│
├── dataset/
│   └── IMDB_Dataset.csv
│
├── notebooks/
│   └── Movie_Review_Sentiment_Analysis.ipynb
│
├── images/
│   ├── wordcloud_positive.png
│   ├── wordcloud_negative.png
│   ├── confusion_matrix.png
│   └── sentiment_distribution.png
│
├── models/
│   └── sentiment_model.pkl
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Movie-Review-Sentiment-Analysis.git
```

Navigate to the project folder

```bash
cd Movie-Review-Sentiment-Analysis
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook

```bash
jupyter notebook
```

---

# ▶️ How to Run

1. Clone the repository.
2. Install the required libraries.
3. Open the Jupyter Notebook.
4. Run all cells sequentially.
5. Preprocess the text data.
6. Extract features using BoW or TF-IDF.
7. Train the machine learning model.
8. Evaluate the model and predict sentiments for new reviews.

---

# 📌 Results

- Successfully classified movie reviews into Positive and Negative sentiments.
- Compared multiple machine learning classification algorithms.
- Evaluated performance using standard classification metrics.
- Demonstrated the effectiveness of NLP techniques for sentiment analysis.

---

# 💡 Future Improvements

- Hyperparameter tuning with GridSearchCV
- Cross-validation
- N-gram feature extraction
- Word Embeddings (Word2Vec, GloVe, FastText)
- Deep Learning (LSTM, GRU)
- Transformer Models (BERT, RoBERTa)
- Real-time sentiment analysis using Flask or Streamlit
- Deployment on cloud platforms

---

# 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Natural Language Processing (NLP)
- Text Preprocessing
- Feature Extraction
- Machine Learning Classification
- Model Evaluation
- Sentiment Analysis
- Business Problem Solving

---

# 📚 Libraries Used

```python
pandas
numpy
matplotlib
seaborn
nltk
wordcloud
scikit-learn
joblib
```

---

