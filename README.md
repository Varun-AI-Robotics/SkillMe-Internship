# IMDB Movie Review Sentiment Analysis

## Project Overview

This project implements a machine learning-based sentiment classification system that predicts whether a movie review is **Positive or Negative** using Natural Language Processing (NLP).

The model is trained on the IMDB Dataset containing 50,000 movie reviews. It uses text preprocessing, Bag of Words feature extraction, and Logistic Regression to classify movie reviews.

## Objectives

- Understand the fundamentals of Natural Language Processing.
- Perform text cleaning and preprocessing.
- Convert text data into numerical features.
- Train a machine learning classification model.
- Evaluate model performance using accuracy and classification metrics.
- Predict sentiment for custom movie reviews.

## Dataset

**IMDB Dataset of 50K Movie Reviews**

- Total reviews: 50,000
- Positive reviews: 25,000
- Negative reviews: 25,000
- Features: Review and Sentiment

Dataset source: [Kaggle – IMDB Dataset](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Natural Language Processing (NLP)

## Machine Learning Workflow

1. **Data Loading:** Load the IMDB dataset using Pandas.
2. **Data Exploration:** Analyze reviews and sentiment distribution.
3. **Text Preprocessing:** Convert text to lowercase and remove HTML tags and punctuation.
4. **Label Encoding:** Convert positive and negative labels into numerical values.
5. **Data Splitting:** Divide the dataset into 80% training and 20% testing data.
6. **Feature Extraction:** Apply CountVectorizer with a maximum of 10,000 features.
7. **Model Training:** Train a Logistic Regression classifier.
8. **Model Evaluation:** Measure accuracy and generate a classification report and confusion matrix.
9. **Prediction:** Test the trained model on custom movie reviews.

## Model Details

**Algorithm:** Logistic Regression

**Feature Extraction:** Bag of Words (CountVectorizer)

**Maximum Features:** 10,000

**Training Data:** 80%

**Testing Data:** 20%

**Random State:** 42

## Project Structure

```text
IMDB-Sentiment-Analysis/
│
├── IMDB_Sentiment_Classifier.ipynb
├── IMDB Dataset.csv
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Varun-AI-Robotics/IMDB-Sentiment-Analysis.git
```

Navigate to the project directory:

```bash
cd IMDB-Sentiment-Analysis
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from Kaggle and place `IMDB Dataset.csv` in the project directory.

Open the notebook using Jupyter Notebook or Google Colab.

## Requirements

```text
pandas
numpy
matplotlib
scikit-learn
```

## Sample Predictions

| Movie Review | Predicted Sentiment |
|---|---|
| This movie was absolutely amazing! | Positive |
| The acting was terrible and boring. | Negative |
| I really enjoyed watching this film. | Positive |
| The movie was not good at all. | Negative |
| The movie was not bad at all. | Positive |

*Sample predictions are illustrative; actual results depend on the trained model.*

## Evaluation Metrics

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

**Model Accuracy:** Add your actual test accuracy after running the notebook.

## Future Improvements

- Implement TF-IDF feature extraction.
- Compare Logistic Regression with Naive Bayes and Random Forest.
- Improve handling of negation and contextual meaning.
- Experiment with advanced NLP models such as LSTM and BERT.
- Develop a web application for real-time sentiment prediction.

## Learning Outcomes

Through this project, I learned how to preprocess textual data, extract numerical features using CountVectorizer, train a Logistic Regression model, evaluate classification performance, and build a basic NLP-based sentiment prediction system.

## Author

**Varun Kumar**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [Varun-AI-Robotics](https://github.com/Varun-AI-Robotics)

---

*This project was developed as part of my hands-on learning journey in Machine Learning and Natural Language Processing.*
