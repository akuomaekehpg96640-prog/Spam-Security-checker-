# Spam Security Check

An interactive SMS spam detection application built with Python, NLP, machine learning, and Streamlit.

**Live app:** https://bwiyypucxuvs3w6grr4frw.streamlit.app/

## About

Spam Security Check analyzes a message and predicts whether it is most likely **HAM** (legitimate) or **SPAM** (unwanted or potentially fraudulent). The app combines TF-IDF text features with URL and email indicators, so users can quickly test a message and review the detected details.

This project is intended as an educational screening tool. It does not open links, verify website reputation, or guarantee that a message is safe.

## Features

- Enter or paste an SMS message for classification
- Try built-in legitimate, spam, and shortened-URL examples
- Receive a clear HAM or SPAM prediction
- Detect URLs and email addresses in the message
- Identify shortened URLs and URLs that use an IP address
- View a prediction safely without links being opened

## Live Demo

Open the deployed application:

https://bwiyypucxuvs3w6grr4frw.streamlit.app/

## Model

The project compares three supervised machine-learning classifiers:

| Model | Accuracy | Spam Precision | Spam Recall | Spam F1 |
|---|---:|---:|---:|---:|
| Linear SVM | 98.16% | 95.16% | 90.08% | 92.55% |
| Logistic Regression | 97.78% | 90.91% | 91.60% | 91.25% |
| Multinomial Naive Bayes | 96.23% | 100.00% | 70.23% | 82.51% |

Linear SVM is used for the deployed application because it provides the strongest overall balance across accuracy and spam-classification metrics.

## Dataset

The project uses the [SMS Spam Collection Dataset](https://archive.ics.uci.edu/dataset/228/sms+spam+collection) from the UCI Machine Learning Repository.

| Dataset detail | Count |
|---|---:|
| Original messages | 5,572 |
| Original HAM messages | 4,825 |
| Original SPAM messages | 747 |
| Duplicate messages removed | 403 |
| Final messages | 5,169 |
| Final HAM messages | 4,516 |
| Final SPAM messages | 653 |

The cleaned data is split into 80% training and 20% test data using stratified sampling.

## How It Works

1. The message text is converted to lowercase.
2. Email addresses and URLs are replaced with placeholders.
3. Whitespace is normalized.
4. Text features are generated with TF-IDF using unigrams and bigrams.
5. URL count, email count, shortened-URL status, and IP-address URL status are added as supporting features.
6. The trained Linear SVM pipeline predicts **spam** or **ham**.

## Technology Stack

- Python
- Streamlit
- Pandas
- Scikit-learn
- TF-IDF
- Linear Support Vector Machine
- Joblib

## Run Locally

### Prerequisites

- Python 3.10 or later
- `pip`

### Installation

```bash
git clone https://github.com/akuomaekehpg96640-prog/Spam-Security-checker-.git
cd Spam-Security-checker-
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### Start the app

```bash
streamlit run app.py
```

Open the local address shown in the terminal, usually `http://localhost:8501`.

## Repository Structure

```text
.
|-- app.py                            # Streamlit user interface and prediction logic
|-- messageguard_model.joblib         # Saved trained machine-learning pipeline
|-- Spam_Identifiaction_Model.ipynb   # Data preparation, training, and evaluation
|-- requirements.txt                  # Python dependencies
`-- README.md                         # Project documentation
```

## Limitations

- Results are predictions, not guarantees.
- A legitimate-looking message can be fraudulent.
- A legitimate message can be classified as spam.
- Performance on the dataset may not transfer to new or modern message styles.
- The app does not scan websites or determine whether a destination is malicious.

Always verify suspicious requests through a trusted, separate channel.

## Possible Improvements

- Add URL reputation and threat-intelligence checks
- Retrain with larger and more recent datasets
- Improve handling of multilingual and heavily shortened text
- Add confidence scores and explainable predictions
- Provide an API for integration with messaging systems
- Expand testing with screenshot and OCR-based message analysis

## License

No license has been added to this repository. Add a license file if you want to define how others may reuse the project.

## Author

**Akuoma Ekeh**

- GitHub: https://github.com/akuomaekehpg96640-prog
- Live app: https://bwiyypucxuvs3w6grr4frw.streamlit.app/
