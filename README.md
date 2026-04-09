# Phishing URL Detector

A Random Forest classifier that detects phishing URLs from structural features alone — no page rendering or content fetching required.

Trained on the UCI Phishing Dataset with 0.9986 ROC-AUC.

---

## The Problem

Traditional phishing detection relies on fetching and analyzing page content (DOM structure, embedded scripts, forms). This is slow, exposes the analyst to malicious code, and fails when pages require authentication or geo-blocking. A lightweight classifier that operates purely on URL syntax can flag suspicious links instantly without ever loading the page.

---

## How It Works

1. **Parse** — extract structural features from the raw URL string
2. **Classify** — pass features to a trained Random Forest model
3. **Flag** — return binary prediction (phishing / legitimate)

The model learns that patterns like excessive subdomains, IP addresses in hostnames, abnormal URL length, and HTTPS inconsistencies correlate with phishing — without needing to visit the actual site.

---

## Features Extracted

| Feature Category | Examples |
|---|---|
| **URL Structure** | Length, subdomain count, path depth, query parameters |
| **Domain Analysis** | IP address in hostname, suspicious TLD, brand name abuse |
| **Protocol** | HTTP vs HTTPS, port anomalies |
| **Obfuscation Markers** | URL shorteners, hex encoding, excessive redirects |

All features are derived from string parsing — no network requests, no browser rendering.

---

## Results

Trained and evaluated on the **UCI Phishing Dataset** (11,430 URLs).

| Metric | Score |
|---|---|
| **ROC-AUC** | **0.9986** |
| **Accuracy** | 97.2% |
| **Precision** | 96.8% |
| **Recall** | 97.6% |

Random Forest outperformed Logistic Regression and SVM baselines by capturing non-linear feature interactions (e.g., short URL + IP hostname + no HTTPS = high phishing probability).

---

## Dataset

[UCI Phishing Website Dataset](https://archive.ics.uci.edu/ml/datasets/phishing+websites)  
11,430 URLs labeled as phishing or legitimate. Features are pre-extracted as binary/categorical indicators.

---

## Stack

- `scikit-learn` — Random Forest classifier
- `pandas` / `numpy` — data processing
- `matplotlib` / `seaborn` — evaluation plots
- `joblib` — model serialization

---

## Run It Yourself

```bash
git clone https://github.com/Brucee-ee/phishing-detector
cd phishing-detector
pip install -r requirements.txt

python train.py        # train and evaluate
python predict.py      # test on new URLs
```

---

## Project Structure

```
phishing-detector/
├── data/
│   └── phishing.csv           # UCI dataset
├── models/
│   └── rf_model.pkl           # trained Random Forest
├── train.py                   # training pipeline
├── predict.py                 # inference script
├── phishing_results.png       # confusion matrix + metrics
└── requirements.txt
```

---

## Limitations & Future Work

- Dataset is synthetic/dated — real-world phishing evolves faster than labeled datasets
- URL features alone miss sophisticated attacks that mimic legitimate site structure
- Could extend to real-time browser extension with live predictions
- Ensemble with content-based features (when safe to fetch) would improve robustness

---

## Why This Matters

Phishing is the entry point for 90% of targeted attacks. Fast, offline detection helps SOC analysts triage suspicious links in emails, Slack messages, and tickets without executing potentially malicious code. URL-only classification is the first line of defense before deeper inspection.

---

## Author

Luke Brace — CS student @ Swansea University  
[github.com/Brucee-ee](https://github.com/Brucee-ee)
