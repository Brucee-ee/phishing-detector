[README-threat-intel.md](https://github.com/user-attachments/files/26405302/README-threat-intel.md)
# Threat Intel — CVE Severity Classifier

An NLP classifier that predicts CVE severity (Critical / High / Medium / Low) from vulnerability description text alone — no CVSS score required.

Built as part of a personal cybersecurity ML portfolio.

## The problem

CVSS scores require manual analysis by security researchers. New vulnerabilities sit unscored for hours or days after disclosure. A text classifier that predicts severity from the description can help triage incoming CVEs faster before they receive a formal score.

## Results

| Metric | Score |
|---|---|
| Macro ROC-AUC (OvR) | reported per run |
| Classes | CRITICAL / HIGH / MEDIUM / LOW |

## How it works

CVE descriptions are vectorized using TF-IDF (10,000 features, unigrams + bigrams). A Logistic Regression classifier is trained on these sparse vectors to predict one of four NIST severity levels.

The model learns that phrases like "remote code execution" and "unauthenticated" correlate with CRITICAL, while "local", "requires user interaction", and "limited impact" correlate with LOW — without being explicitly told this.

Training data is fetched live from the NVD API via `fetch_nvd.py`.

## Tech stack

- Python 3.13
- scikit-learn (TF-IDF + Logistic Regression)
- NVD API (NIST National Vulnerability Database)
- pandas / numpy / matplotlib / seaborn

## Setup

```bash
pip install scikit-learn pandas numpy matplotlib seaborn joblib tqdm
```

Fetch CVE data from NVD:

```bash
python fetch_nvd.py
```

Train the classifier:

```bash
python train.py
```

Run the Streamlit app:

```bash
streamlit run app.py
```

## Output

- `threat_model.pkl` — saved model + TF-IDF vectorizer + label encoder
- `threat_confusion_matrix.png` — per-class confusion matrix
- `nvd_cves.csv` — fetched CVE data

## Project structure

```
threat-intel/
├── fetch_nvd.py              # pulls CVE data from NVD API
├── train.py                  # TF-IDF + LR training pipeline
├── app.py                    # Streamlit demo
├── threat_model.pkl          # saved model artifacts
├── threat_confusion_matrix.png
└── nvd_cves.csv              # training data
```

## What I learned

Logistic Regression with TF-IDF is a surprisingly strong baseline for short, domain-specific text like CVE descriptions. The top keywords per class are interpretable and match real security intuitions — CRITICAL descriptions cluster around execution primitives and network accessibility, LOW descriptions cluster around local access and user interaction requirements. A transformer like SecBERT would likely improve accuracy further, especially on ambiguous descriptions.

## Author

Luke — CS student at Swansea University  
[github.com/Brucee-ee](https://github.com/Brucee-ee)
