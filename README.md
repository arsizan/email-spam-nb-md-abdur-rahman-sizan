# Email Spam Classifier

**Author** — Md. Abdur Rahman Sizan  
Department of Computer Science and Engineering, Pabna University of Science and Technology

This project compares four Naive Bayes classifiers that use email bodies to distinguish legitimate mail (ham, 0) from spam (1). The best model caught 289 of 310 spam emails and incorrectly flagged 10 of 810 legitimate emails.

## Run the notebook

1. Install Python 3.12 and download this repository. Extract the ZIP if needed.
2. Download [Emails for spam or ham classification SpamAssassin by bayes2003](https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-spamassassin) from Kaggle. Extract `email_text.csv` and place it beside `solved.ipynb`. The notebook expects the columns `label` and `text`.
3. Open PowerShell in the project folder and run the commands below.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab solved.ipynb
```

4. Select the Python 3 kernel and choose **Run → Run All Cells**. The saved outputs are also available in the notebook. See [summary.pdf](summary.pdf) for the one-page report.

To test a new message, run this in a new cell after the notebook finishes.

```python
print(check("Can we review the database assignment after class tomorrow?"))
```

The function reuses the fitted model and reports the predicted class and estimated spam probability. It declines to classify blank input or text with no recognized words.

## Data and preparation

The Kaggle file contains 5,640 messages from the [Apache SpamAssassin Public Mail Corpus](https://spamassassin.apache.org/old/publiccorpus/), including 4,072 ham and 1,568 spam. The original senders retain rights to their messages. Keep the CSV local and exclude it from public commits. Use hypothetical messages for the demo.

The notebook checks missing values, labels, duplicates and class balance. It lowercases text, replaces digits with `escapenumber`, separates alphabetic tokens and removes common stopwords while retaining negations. It excludes 32 possible header matches, one message with no usable tokens and nine redundant messages with identical cleaned word counts. This leaves 4,048 ham and 1,550 spam.

A stratified split with seed 42 reserves 1,120 messages for testing and 4,478 for training. Five-fold cross-validation on the training set compares smoothing values of 0.1 and 1.0 for the text models. Each fold learns its own vocabulary. GaussianNB uses nine numerical features measuring length, vocabulary diversity, stopwords, number markers and links.

## Test results

Precision, recall, F1 and average precision (AP) use spam as the positive class.

| Model and input | Accuracy | Precision | Recall | F1 | ROC AUC | AP |
|---|---:|---:|---:|---:|---:|---:|
| Always ham | 0.7232 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.2768 |
| MultinomialNB · counts | 0.9705 | 0.9571 | 0.9355 | 0.9462 | 0.9909 | 0.9683 |
| **MultinomialNB · TF-IDF** | **0.9723** | 0.9666 | 0.9323 | **0.9491** | **0.9971** | **0.9931** |
| BernoulliNB · binary presence | 0.9580 | 0.9680 | 0.8774 | 0.9205 | 0.9941 | 0.9817 |
| GaussianNB · numerical features | 0.6848 | 0.3697 | 0.1968 | 0.2568 | 0.6373 | 0.3686 |

TF-IDF with MultinomialNB (alpha 0.1) narrowly led on training-fold F1 and achieved the highest test F1. Compared with raw counts, it avoided three false alarms at the cost of one more missed spam email.

The corpus dates from 2002–2005 and contains many mailing-list messages. Modern inboxes may differ substantially. Related words can also make Naive Bayes probabilities overconfident. This project is for coursework only. Keep it disconnected from live mail systems.
