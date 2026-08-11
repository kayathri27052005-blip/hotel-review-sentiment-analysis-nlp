# hotel-review-sentiment-analysis-nlp
Hotel Review Sentiment Analysis using NLP, TF-IDF, and Machine Learning
This project applies Natural Language Processing and Machine Learning techniques to analyze hotel reviews and classify their sentiment based on review ratings.
Text Preprocessing

The following NLP preprocessing techniques were applied:

Text cleaning
Lowercasing
Stopword removal
POS tagging
Lemmatization using WordNet

Special attention was given to words such as "no" and "not", since they can change the meaning of a review.

Sentiment Classification

Sentiment labels were created from the review ratings:

Rating > 3 → Positive
Rating = 3 → Neutral
Rating < 3 → Negative
 Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to transform the processed review text into numerical feature vectors suitable for Machine Learning models.

 Machine Learning Models

Three classification algorithms were trained and compared:

1. Multinomial Naive Bayes

Accuracy: 69.02%

2. Linear Support Vector Machine

Accuracy: 74.84%

3. Logistic Regression

Accuracy: 74.84%

Both Linear SVM and Logistic Regression achieved the highest accuracy of 74.84% in this project.

Model Comparison
Model	Accuracy
Multinomial Naive Bayes	69.02%
Linear SVM	74.84%
Logistic Regression	74.84%
 Technologies Used
Python
Pandas
NumPy
NLTK
Scikit-learn
TF-IDF
Natural Language Processing
Machine Learning
Project Structure
hotel-review-sentiment-analysis-nlp/
│
├── NLP PROJECT.ipynb
├── README.md
├── requirements.txt
└── .gitignore
 Jupyter Notebook

The complete implementation is available in:

NLP PROJECT.ipynb

The notebook contains data loading, preprocessing, sentiment labeling, TF-IDF feature extraction, model training, and evaluation.

Key Learning

Through this project, I strengthened my understanding of:

Natural Language Processing
Text preprocessing
POS tagging
Lemmatization
TF-IDF feature extraction
Sentiment classification
Machine Learning model comparison
Model evaluation
 Future Improvements
Experiment with advanced NLP techniques
Try word embeddings
Explore deep learning-based sentiment classification
Improve model performance through hyperparameter tuning
Deploy the sentiment analysis model as a web application
Author

Gayathri B

Aspiring AI/ML Engineer

Skills: Machine Learning | Deep Learning | Generative AI | NLP | Computer Vision | Python | SQL | RAG
