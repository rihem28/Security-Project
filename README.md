# 🛡️ PhishGuard AI — Intelligent Email Threat Detection System

PhishGuard AI is a machine learning–powered web application that analyzes email content and classifies it as **legitimate** or **phishing/spam** in real time. It combines a classic NLP pipeline (TF-IDF + Logistic Regression) with a lightweight Flask web interface, giving users not just a verdict, but the confidence score and the specific keywords that drove the decision.

---

## 📖 Introduction

Phishing emails remain one of the most common and costly attack vectors in cybersecurity, relying on social engineering — urgency, spoofed links, fake rewards — to trick users into leaking sensitive information. PhishGuard AI was built to demonstrate how a relatively simple, interpretable machine learning pipeline can achieve strong, production-viable accuracy at detecting these threats directly from raw email text, with no external APIs or black-box services required.

## 🎯 Objective

- Build an end-to-end pipeline that ingests raw email text and reliably flags phishing/spam content.
- Prioritize **interpretability**: instead of a bare "phishing/legit" label, surface the top suspicious keywords behind each prediction.
- Package the model behind a simple, self-contained Flask web app with a clean UI and a JSON API for programmatic use.
- Keep the system lightweight and file-based (no database dependency), so it can be trained and deployed from a single script.

## 📊 Dataset

- **Source:** SpamAssassin public email corpus (`completeSpamAssassin.csv`)
- **Columns used:** `Body` (raw email text) and `Label` (`0` = legitimate, `1` = spam/phishing)
- **Size after cleaning:** 6,046 emails
  - Legitimate: 4,150 (68.6%)
  - Spam/Phishing: 1,895 (31.4%)
- **Split:** 80/20 stratified train/test split (`random_state=42`) to preserve class balance across both sets

---

## 🛠️ Tools & Technologies

| Category | Tools |
|---|---|
| Language | Python 3 |
| ML / Data | scikit-learn, pandas, NumPy |
| NLP Features | TF-IDF Vectorizer (1–2 grams, 50,000 max features) |
| Model | Logistic Regression (default) / LinearSVC + CalibratedClassifierCV (alternative) |
| Web Framework | Flask (server-rendered HTML + REST JSON API) |
| Frontend | Vanilla HTML/CSS/JavaScript (Fetch API, no page reloads) |
| Serialization | Pickle (`phishing_model.pkl`) |

---

## 🏗️ Architecture

The system is organized into four layers:

1. **Client (Browser):** Renders the UI, sends email text asynchronously to `/predict`, and dynamically displays the verdict, probability bars, and suspicious keyword chips.
2. **Flask Application Server:** Bootstraps the model at startup, exposes two routes (`GET /` for the UI, `POST /predict` for inference), and handles JSON I/O with graceful error handling (HTTP 400/500).
3. **ML Pipeline:** A scikit-learn `Pipeline` chaining the TF-IDF vectorizer and the classifier, ensuring identical preprocessing during training and inference (no train/test leakage).
4. **Data Storage:** Fully file-based — the raw CSV dataset and the serialized `.pkl` model — eliminating the need for a database.

```
Email Input → Preprocessing → Feature Extraction (TF-IDF) → ML Classifier → Prediction + Confidence → Alert/UI
```

---

## 🔄 Development Phases

### Phase 1 — Initialization
On startup, the app checks whether a trained model (`phishing_model.pkl`) already exists. If so, it loads it directly; otherwise, it trains from scratch on the raw dataset; if neither is found, it exits with an informative message.

### Phase 2 — Dataset Loading & Validation
`load_dataset()` reads the CSV with pandas, retains only the `Body`/`Label` columns, drops null rows, and casts labels to integers, logging the class distribution.

### Phase 3 — Text Preprocessing
Every email passes through `clean_text()` before feature extraction:
- Lowercasing
- HTML tag stripping (emails frequently contain HTML-formatted bodies)
- URL and email address normalization into abstract tokens (`URL`, `EMAIL`)
- Number normalization (`NUM`)
- Punctuation removal and whitespace collapsing

This is injected directly as the `preprocessor` for `TfidfVectorizer`, guaranteeing consistent transformation during both training and inference.

### Phase 4 — Pipeline Construction & Model Training
`build_pipeline()` builds a two-step scikit-learn `Pipeline`:
- **TF-IDF Vectorizer:** 1–2 grams, `max_features=50,000`, `sublinear_tf=True`, `min_df=2`
- **Classifier:** Logistic Regression (`class_weight="balanced"`) by default, or a calibrated LinearSVC as an alternative

The model is trained on an 80% stratified split, evaluated on the held-out 20%, and serialized to disk with its accuracy and confusion matrix.

### Phase 5 — Flask Web Server Startup
The trained pipeline and model metadata are loaded into memory, and the Flask dev server starts on port 5000, exposing the UI and the prediction API.

### Phase 6 — Inference & Keyword Extraction
On each request, `/predict` runs `predict_proba()` to get class probabilities, determines the verdict by argmax, and calls `get_top_features()` to extract the TF-IDF tokens with the highest positive contribution to the phishing class — turning a black-box verdict into explainable, actionable output.

---

## 📈 Results & Performance

Evaluated on a held-out test set of 1,209 emails:

| Class | Precision | Recall | F1-Score | Support |
|---|---|---|---|---|
| Legit (0) | 0.99 | 0.94 | 0.97 | 830 |
| Spam/Phishing (1) | 0.89 | 0.99 | 0.94 | 379 |
| **Weighted Avg** | **0.96** | **0.96** | **0.96** | 1,209 |

- **Overall Accuracy:** 95.86%
- **Confusion Matrix:** `[[784, 46], [4, 375]]`
- The model achieves very high recall (0.99) on the phishing class, meaning it misses very few actual phishing emails — the priority metric for a security-oriented classifier — while keeping false positives on legitimate mail low.

PHISHING CAUGHT
99%
THREATS MISSED
4

---

## ✅ Goals Achieved

- ✔️ End-to-end pipeline from raw email text to a real-time verdict, with no manual feature engineering
- ✔️ 95%+ accuracy and 0.99 recall on the phishing class using a simple, fast, and interpretable model
- ✔️ Explainable predictions via top contributing keywords, not just a raw label
- ✔️ Self-contained deployment: a single Python script trains the model (if needed) and serves the web app
- ✔️ Clean, dependency-light architecture (file-based storage, no database, no external ML API)

---

## 🚀 Usage

```bash
# Install dependencies
pip install flask pandas numpy scikit-learn

# Place completeSpamAssassin.csv in the project directory, then run:
python app.py
```

The app will train the model on first run (or load a saved one) and serve the UI at `http://127.0.0.1:5000`.

**API Example:**
```bash
curl -X POST http://127.0.0.1:5000/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "Congratulations! Click here to claim your prize now."}'
```
