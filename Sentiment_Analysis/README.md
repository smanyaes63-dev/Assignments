# Sentiment Analysis Using Machine Learning

## Project Overview

This project focuses on classifying emotions from text comments using Machine Learning and Natural Language Processing (NLP) techniques.

The system analyses text comments and predicts the associated emotion category. Three emotion categories are considered:

- Anger
- Fear
- Joy

Two machine learning algorithms, Naive Bayes and Support Vector Machine (SVM), are implemented and compared to identify the better-performing model.

## Objectives

- Load and explore the text dataset.
- Perform text preprocessing and cleaning.
- Tokenize text and remove unnecessary stopwords.
- Convert text into numerical features using TF-IDF.
- Train Naive Bayes and SVM classification models.
- Evaluate model performance using different metrics.
- Compare both models and select the best-performing model.
- Predict emotions from new text samples.

## Dataset Description

The dataset contains **5,937 text comments** with two columns:

| Column | Description |
|---|---|
| Comment | Text comment provided as input |
| Emotion | Emotion category associated with the comment |

**Dataset Details:**
- Total records: 5,937
- Total columns: 2
- Missing values: 0
- Emotion classes: Anger, Fear and Joy

## Technologies and Libraries Used

- Python
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

1. Dataset Loading
2. Data Exploration
3. Text Cleaning and Preprocessing
4. Tokenization
5. Stopword Removal
6. Feature Extraction using TF-IDF
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Emotion Prediction using New Text Samples

## Machine Learning Algorithms

### 1. Naive Bayes

Naive Bayes is a probabilistic machine learning algorithm commonly used for text classification tasks.

### 2. Support Vector Machine (SVM)

Support Vector Machine is a supervised machine learning algorithm that identifies an optimal decision boundary to classify data into different categories.

## Model Performance

The models were evaluated using Accuracy, Precision, Recall and F1-score.

| Evaluation Metric | Naive Bayes | SVM |
|---|---:|---:|
| Accuracy | 91.08% | **94.02%** |
| Weighted Precision | 91% | **94%** |
| Weighted Recall | 91% | **94%** |
| Weighted F1-score | 91.08% | **94.02%** |

### Best Performing Model

SVM achieved the highest accuracy of **94.02%**, outperforming Naive Bayes.

Therefore, SVM was selected as the best-performing model for emotion classification.

## Testing with New Text Samples

The trained model was tested using new text inputs.

| Input Text | Predicted Emotion |
|---|---|
| I am extremely happy today | Joy |
| I feel very sad and lonely | Anger |
| I am angry about this situation | Anger |

The model predicts one of the three emotion categories available in the training dataset.

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd YOUR_PROJECT_FOLDER
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy nltk scikit-learn matplotlib seaborn jupyter
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

**Note:** Place the dataset file in the appropriate project folder before running the notebook.

## Conclusion

This project demonstrates the application of Natural Language Processing and Machine Learning for emotion classification from text comments.

After preprocessing the text data and extracting features using TF-IDF, two classification models were developed and compared.

SVM achieved an accuracy of 94.02%, making it the better-performing model in this experiment.

The project provides practical experience in text preprocessing, feature extraction, machine learning model development and evaluation.
