This project applies Natural Language Processing (NLP) and Naive Bayes classification to detect whether an SMS message is spam or ham (not spam). It demonstrates how machine learning can be used to build efficient and interpretable spam filters.

📌 Project Overview

Spam messages are a major problem in communication systems. Traditional rule-based approaches are limited in accuracy and scalability. This project leverages the Naive Bayes algorithm, which is widely used in text classification due to its speed, simplicity, and effectiveness.

The workflow includes text preprocessing, feature extraction using CountVectorizer, and training a Naive Bayes classifier to classify SMS messages.

🚀 Features

Preprocessing SMS text (cleaning, tokenization, stopword removal).

Feature extraction using Bag of Words (CountVectorizer).

Model training with Multinomial Naive Bayes.

Performance evaluation with accuracy, precision, recall, F1-score, and confusion matrix.

Lightweight and fast for real-time spam detection.

🛠️ Tech Stack

Programming Language: Python

Libraries: Scikit-learn, Pandas, NumPy, Matplotlib

📊 Workflow

Load and preprocess SMS dataset.

Transform text data into numerical features using CountVectorizer.

Train a Naive Bayes classifier.

Evaluate model with test dataset.

Predict whether new SMS is spam or ham.

🎯 Applications

SMS spam filtering.

Email spam detection.

Fraudulent text message prevention.

✅ Conclusion

This project demonstrates the effectiveness of Naive Bayes in spam detection tasks. With simple preprocessing and text representation, it provides a highly accurate and efficient solution for filtering SMS spam.
