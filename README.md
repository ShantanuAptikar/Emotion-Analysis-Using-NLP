# Emotion-Analysis-Using-NLP
Emotion Detection using NLP

Project Overview

This project focuses on detecting human emotions from text using Natural Language Processing (NLP) and Machine Learning.

The model classifies text into six emotion categories: Joy, Sadness, Anger, Fear, Love, and Surprise.

Technologies Used

Python

Pandas

NumPy

Scikit-learn

NLTK

Matplotlib

Google Colab

Project Workflow

Loaded and explored the emotion dataset.

Performed text preprocessing and cleaning.

Applied Porter Stemming for word normalization.

Used TF-IDF Vectorizer for feature extraction.

Split the dataset into training and testing sets (80:20).

Trained the model using Multinomial Naive Bayes.

Evaluated the model using accuracy score.

Tested the model with new text inputs.

Model Details

Algorithm: Multinomial Naive Bayes

Feature Extraction: TF-IDF Vectorizer

Train-Test Split: 80:20

Test Accuracy: 100%

Note: The reported accuracy is based on the provided dataset and the selected train-test split. Performance may vary on real-world text.

Emotion Categories

Joy

Sadness

Anger

Fear

Love

Surprise

Project Structure

Emotion-Analysis-Using-NLP/
│
├── Emotion analysis using NLP.ipynb
├── emotion_dataset_1000.csv
└── README.md

How to Run

Clone or download this repository.

Open the notebook in Google Colab or Jupyter Notebook.

Ensure the dataset is available in the same working directory.

Run the notebook cells sequentially.

Conclusion

This project demonstrates how NLP preprocessing, TF-IDF feature extraction, and Multinomial Naive Bayes can be used together to classify emotions from text.
