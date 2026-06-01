# Email Spam Classification

A machine learning project that automatically detects whether an email is spam or legitimate 
(ham). The project tests multiple models and vectorization strategies to find the best 
performing combination, then uses it to classify new emails in real time.

## Overview

Spam detection is one of the most practical applications of Natural Language Processing. 
This project takes a raw email dataset, cleans and processes the text, runs it through 
six different model and vectorizer combinations, and identifies the best classifier based 
on F1 score. The final model achieved 98% accuracy with strong precision and recall across 
both classes.

## What This Project Does

- Loads email datasets in both CSV and Excel formats with automatic encoding detection
- Detects text and label columns automatically without manual configuration
- Cleans raw email text by removing URLs, HTML tags, stopwords, and applying stemming
- Tests three classifiers across two vectorizers to find the best combination
- Evaluates each model using accuracy, precision, recall, and F1 score
- Visualizes results through a confusion matrix
- Predicts spam or ham on new custom email inputs

## Models Tested

| Model | Vectorizer |
|-------|------------|
| Multinomial Naive Bayes | CountVectorizer |
| Logistic Regression | TF-IDF Vectorizer |
| Linear SVM | CountVectorizer / TF-IDF |

## Key Results

- Best model achieved 98% accuracy on the test set
- Near-perfect recall on spam detection — 134 spam emails correctly flagged
- Only 15 false negatives across the entire test set
- Logistic Regression with TF-IDF Vectorizer emerged as the top performer

## Tech Stack

- Python (Pandas, NumPy, Matplotlib)
- Scikit-learn (Naive Bayes, Logistic Regression, LinearSVC)
- NLTK (Porter Stemmer)
- Google Colab

## Dataset

The model was trained and tested on a labeled email dataset containing spam and ham 
messages provided as an Excel file.

## Author

M. Talal Bin Waheed
