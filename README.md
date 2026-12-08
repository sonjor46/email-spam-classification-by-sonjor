# Email Spam Classifier using Naive Bayes

## Project Overview

This project is an educational Machine Learning application that classifies email messages into two categories: **Spam** and **Ham (Legitimate Email)**.

The main objective is to build and compare different Naive Bayes classification models using email text data. The project includes data preprocessing, Exploratory Data Analysis (EDA), text vectorization, model training, performance evaluation and a prediction demo.

## Dataset Information

**Dataset Name:** Emails for Spam or Ham Classification – SpamAssassin

**Dataset Source:** [Kaggle – SpamAssassin Email Dataset](https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-spamassassin)

**Original Source:** [Apache SpamAssassin Public Mail Corpus](https://spamassassin.apache.org/old/publiccorpus/readme.html)

**CSV File:** `email_text.csv`

### Dataset Details

| Information | Description |
|---|---|
| Total Emails | 5,640 |
| Ham Emails | 4,072 |
| Spam Emails | 1,568 |
| Total Classes | 2 |
| Target Column | label |
| Text Column | text |

### Target Labels

- `0` = Ham (Legitimate Email)
- `1` = Spam (Unwanted Email)

The dataset contains approximately 72% Ham emails and 28% Spam emails.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Machine Learning
- Naive Bayes Classification

## Project Workflow

### 1. Dataset Loading and Inspection

- Load the CSV dataset using Pandas.
- Add a message ID column.
- Check dataset shape and data types.
- Find missing values and empty texts.
- Identify duplicate messages.
- Check valid labels and conflicting labels.

### 2. Exploratory Data Analysis (EDA)

Five different visualizations are created:

1. Ham and Spam class distribution.
2. Email character-length distribution.
3. Email word-count distribution.
4. Top 13 frequent words in Ham and Spam emails, including common and class-specific words.
5. Comparison of number tokens and URL tokens between Ham and Spam emails.

### 3. Text Preprocessing

The following preprocessing techniques are applied:

- Convert text into lowercase.
- Replace numbers with `escapenumber`.
- Remove punctuation and special characters.
- Tokenize email messages into words.
- Remove common English stopwords.
- Preserve important negation words such as `no` and `not`.
- Display email text before and after cleaning.

### 4. Train-Test Split

The dataset is divided into two parts:

- 80% Training Data
- 20% Testing Data

The split uses:

- `test_size=0.20`
- `random_state=42`
- `stratify=y`

Vectorizers are fitted only on training data to prevent data leakage.

## Machine Learning Models

Four Naive Bayes experiments are implemented and compared.

### Experiment A: Multinomial Naive Bayes

**Method:** CountVectorizer + MultinomialNB

CountVectorizer converts email messages into numerical word-count features. MultinomialNB uses word frequencies for classification.

### Experiment B: Multinomial Naive Bayes with TF-IDF

**Method:** TfidfVectorizer + MultinomialNB

TF-IDF converts email text into numerical importance weights instead of using only raw word counts.

### Experiment C: Bernoulli Naive Bayes

**Method:** Binary CountVectorizer + BernoulliNB

Binary CountVectorizer represents each word as:

- `1` = Word is present.
- `0` = Word is absent.

BernoulliNB uses these binary features for classification.

### Experiment D: Gaussian Naive Bayes

**Method:** Numerical Email Features + GaussianNB

GaussianNB uses numerical features extracted from email messages instead of word-frequency features.

The numerical features include:

- Character count
- Word count
- Average word length
- Unique word count
- Unique word ratio
- Stopword ratio
- Number-token count
- URL-token count
- Longest word length

## Model Evaluation

All four models are evaluated using the same test dataset.

The following evaluation metrics are used:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
- Precision-Recall AUC (PR-AUC)

### Confusion Matrix

| Result | Meaning |
|---|---|
| True Positive (TP) | Spam correctly identified as Spam |
| True Negative (TN) | Ham correctly identified as Ham |
| False Positive (FP) | Ham incorrectly classified as Spam |
| False Negative (FN) | Spam incorrectly classified as Ham |

A majority-class baseline is also calculated for comparison.

### Model Comparison Results

Run the notebook to calculate the actual results and complete this table.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| MultinomialNB | Add result | Add result | Add result | Add result |
| TF-IDF + MultinomialNB | Add result | Add result | Add result | Add result |
| BernoulliNB | Add result | Add result | Add result | Add result |
| GaussianNB | Add result | Add result | Add result | Add result |

**Best Model:** Update with the model that performs best based on F1-score, Precision, Recall and its confusion matrix.

## Prediction Demo

A prediction function is developed to classify new hypothetical email messages.

The prediction demo:

- Accepts new email text.
- Applies the same text preprocessing.
- Predicts Spam or Ham.
- Displays spam probability.
- Validates empty input.
- Handles messages containing unknown vocabulary words.
- Tests both spam and legitimate email examples.

The prediction demo uses the previously trained models and vectorizers without fitting a new vectorizer.

## Project Limitations

1. **Old Dataset:** The SpamAssassin corpus was collected between 2002 and 2005. It may not represent modern spam patterns.
2. **Class Imbalance:** The number of Ham emails is higher than the number of Spam emails.
3. **Source Bias:** The dataset may not represent every type of email communication.
4. **Conditional Independence:** Naive Bayes assumes features are conditionally independent, but real email words are often related.
5. **Limited Information:** The processed dataset has already removed most punctuation and capitalization information.

**Responsible Use:** This project is designed for educational purposes only. It is not a production email security system. Do not connect it to a live email account or automatically delete, forward or block messages.

## Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git
```

### Step 2: Open the Project Folder

```bash
cd YOUR_REPOSITORY_NAME
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Download the Dataset

Download `email_text.csv` from Kaggle:

https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-spamassassin

Place the CSV file in the same folder as the Jupyter Notebook.

### Step 5: Start Jupyter Notebook

```bash
jupyter notebook
```

### Step 6: Run the Notebook

Open `email_spam_classifier.ipynb` and run all cells in order.

## Project Structure

```text
Email-Spam-Classifier/
│
├── email_spam_classifier.ipynb
├── README.md
├── requirements.txt
├── summary.md
│
└── email_text.csv
```

**Note:** The dataset CSV is required locally but should not be uploaded to the public GitHub repository.

## Author

**Name:** [Your Name]

**Project:** Email Spam Classifier

**Technology:** Python | Machine Learning | Naive Bayes

## Dataset Attribution

This project uses the SpamAssassin email dataset distributed through Kaggle and derived from the Apache SpamAssassin Public Mail Corpus.

The project brief identifies the prepared dataset as Apache 2.0 licensed. Original email message content may remain copyrighted by its senders. Do not publish full original email bodies in this repository.

- [Kaggle Dataset](https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-spamassassin)
- [Apache SpamAssassin](https://spamassassin.apache.org/)

---

**Disclaimer:** This is an educational Machine Learning project developed for learning and demonstrating Naive Bayes classification techniques.
