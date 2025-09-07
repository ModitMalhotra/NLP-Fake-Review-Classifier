# NLP-Fake-Review-Classifier
This project implements a fake review detection system that classifies product reviews as computer-generated (CG) or original (OR) using Natural Language Processing (NLP) and sentiment analysis. The pipeline includes text preprocessing, feature extraction with TF-IDF, sentiment scoring, and classification using a Random Forest model, achieving ~85% accuracy.

## Dataset
The dataset used contains:
category: Type of product/service
rating: Numerical rating given in the review
label: Target variable, either CG (computer-generated/fake) or OR (original/genuine)
review: Text of the review

## Features
### Text Preprocessing
1. Lowercasing
2. Removal of special characters and numbers
3. Tokenization and lemmatization
4. Stopword removal

### Sentiment Analysis
1. Sentiment score using VADER (compound score)
2. Captures the emotional tone of each review

### Feature Extraction
1. TF-IDF vectors of cleaned review text
2. Sentiment score as an additional numeric feature

## Model & Results
1. Classifier: Random Forest
2. Train/Test Split: 80/20
3. Accuracy: ~85%
