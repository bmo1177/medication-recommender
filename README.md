<div align="center">

# 🩺 Personalized Medical Recommendation System

### AI-powered symptom-based disease prediction with medications, diet, workouts & precautions

> **Disclaimer:** Educational Flask demo. Symptom-based disease prediction with medication and diet suggestions. **Not medical advice.**

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0.3-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3.2-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![CI](https://img.shields.io/badge/CI-19_tests_passing-brightgreen?style=for-the-badge&logo=githubactions)](https://github.com/bmo1177/medication-recommender/actions)

**[Quick Start](#-quick-start)** · **[JSON API](#-endpoints)** · **[How It Works](#️-how-it-works)** · **[Model Training](#-model-training)** · **[Deployment](#-deployment)** · **[Contributing](#-contributing)**

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [⚡ Try It](#-try-it)
- [🖼️ Screenshots](#️-screenshots)
- [⚙️ How It Works](#️-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [🚀 Quick Start](#-quick-start)
- [🔧 Configuration](#-configuration)
- [☁️ Deployment](#-deployment)
- [📁 Project Structure](#-project-structure)
- [🔌 Endpoints](#-endpoints)
- [📊 Datasets & Model](#-datasets--model)
- [🧠 Model Training](#-model-training)
- [🧪 Testing](#-testing)
- [🛠 Troubleshooting](#-troubleshooting)
- [🤝 Contributing](#-contributing)
- [🗺️ Roadmap](#️-roadmap)
- [⚠️ Disclaimer](#️-important-disclaimer)
- [📄 License](#-license)
- [👥 Authors](#-authors)

---

## ✨ Features

| Feature | Description |
|---|---|
| **Symptom-based prediction** | Enter comma-separated symptoms → instant disease prediction (132 symptoms, 41 diseases) |
| **Voice input** | Mic-enabled symptom entry on supported browsers (Chrome/Edge Web Speech API) |
| **Personalized recommendations** | Medications, precautions, diet plan and workout routine per predicted disease |
| **Real confidence** | Platt-calibrated probabilities from `SVC(probability=True)` — low values on sparse input are shown as-is, not faked |
| **Severity scoring** | Weighted score from `Symptom-severity.csv` (real weights, not index sums) |
| **Input validation** | Unknown / misspelled symptoms are reported instead of crashing; capped at 30 symptoms / 2000 chars per request |
| **JSON API** | `GET /api/symptoms` and `POST /api/predict` with structured errors (`400` bad input, `422` unknown-only) |
| **Hardened web layer** | CSRF protection on the HTML form, CSP / `nosniff` / frame / referrer / permissions headers, 64 KB body cap |
| **Production-ready** | `$PORT` / `DEBUG` env handling, `/health` check, Gunicorn + slim non-root Docker, Railway/Render blueprints |
| **CI** | GitHub Actions on every push/PR: import + `/health` + full pytest suite |
| **Privacy-focused** | All inference runs locally on the server — no symptom data is stored or sent anywhere |

---

## ⚡ Try It

Sample symptom sets are also in [`tests.txt`](./tests.txt):

```text
fatigue, weight_loss, restlessness, lethargy
chills, fatigue, cough, high_fever
itching, skin_rash, burning_micturition
```

Via the JSON API (the stateless API endpoint is CSRF-exempt by design — no token needed):

```bash
curl -s -X POST http://127.0.0.1:5000/api/predict \
  -H 'Content-Type: application/json' \
  -d '{"symptoms": ["fatigue", "weight_loss", "restlessness", "lethargy"]}'
```

Real response (abridged, verified against a local run):

```json
{
  "predicted_disease": "Diabetes ",
  "confidence": 0.069,
  "severity_score": 14,
  "recognized": ["fatigue", "weight_loss", "restlessness", "lethargy"],
  "unknown": [],
  "description": "Diabetes is a chronic condition that affects how the body processes blood sugar.",
  "medications": ["Insulin", "Metformin", "Sulfonylureas", "DPP-4 inhibitors", "GLP-1 receptor agonists"],
  "precautions": ["have balanced diet", "exercise", "consult doctor", "follow up"],
  "diet": ["Low-Glycemic Diet", "Fiber-rich foods", "Lean proteins", "Healthy fats", "Low-fat dairy"],
  "workouts": ["Monitor carbohydrate intake", "..."]
}
```

> **Reading the confidence:** `0.069` is honest, not a bug. With only four symptoms the posterior over
> 41 diseases is naturally diffuse, even though the model scores 1.0 on its synthetic holdout
> (see [Limitations](#5-limitations--what-10-accuracy-really-means)). The UI shows it the same way
> and prompts for more symptoms rather than displaying a fake "100%".

---

## 🖼️ Screenshots

| Homepage | Prediction result |
|---|---|
| ![Homepage](screenshots/home.png) | ![Prediction — Diabetes, severity 14](screenshots/prediction.png) |

| About | Blog |
|---|---|
| ![About](screenshots/about.png) | ![Blog](screenshots/blog.png) |

| Contact | Developer |
|---|---|
| ![Contact](screenshots/contact.png) | ![Developer](screenshots/developer.png) |

> Prediction demo: `fatigue, weight_loss, restlessness, lethargy` → **Diabetes** (severity 14). Captured 2026-11-08 from the redesigned UI.

---

## ⚙️ How It Works

```text
User symptoms  →  normalize (lowercase, _-separated, strip)
                 →  binary vector of length 132
                 →  SVC model (models/svc.pkl, scikit-learn 1.3.2)
                 →  predicted disease (41 classes) + Platt probability
                 →  lookup in datasets/*.csv
                      ├─ description.csv       → description
                      ├─ medications.csv       → medications
                      ├─ precautions_df.csv    → precautions
                      ├─ diets.csv             → diet plan
                      └─ workout_df.csv        → workout plan
                 →  severity score = Σ weight(symptom) from Symptom-severity.csv
                 →  rendered in templates/index.html (or returned as JSON)
```

### Code architecture (`main.py`)

| Component | Role |
|---|---|
| `create_app()` factory + `Config` | App built from env vars; testable with injected fakes, deployable via `gunicorn main:app` |
| `ModelPredictor` | Thin adapter over any sklearn classifier with `.predict()` (and `.predict_proba()` when present) — swap `models/svc.pkl` with no route changes |
| `DiseaseKnowledgeBase` | Loads every CSV **once at startup** into O(1) dict indexes; no per-request file I/O or DataFrame scans |
| `normalize_symptom()` | Canonicalizes case, spaces, hyphens, quotes/brackets (plus a known dataset alias for `spotting_ urination`) |
| Legacy shims | `helper()`, `get_predicted_value()`, `calculate_severity_score()`, `symptoms_dict`, `diseases_list`, `svc` preserved for notebook/import compatibility |

- **Model:** `Support Vector Classifier` (linear, `probability=True`), exported as `models/svc.pkl`
- **Training data:** `datasets/Training.csv` (4920 × 133)
- **Routes:** `/` · `/predict` (POST) · `/about` · `/contact` · `/developer` · `/blog` · `/health` · `/api/symptoms` · `/api/predict`

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, Flask 3.0.3, Flask-WTF (CSRF), Gunicorn |
| ML | scikit-learn 1.3.2 (SVC), pandas, numpy |
| Frontend | Jinja2 templates, vanilla HTML/CSS/JS, Font Awesome |
| Container | Docker (`python:3.11-slim`, non-root user, `HEALTHCHECK`) |
| Hosting | Railway (Dockerfile / Procfile), Render (`render.yaml`) |
| CI / tests | GitHub Actions, pytest (`requirements-dev.txt`) |

---

## 🚀 Quick Start

> **Local-first:** your laptop is the server — no cloud account, no card, no Docker required. Full guide: **[LOCAL_SETUP.md](./LOCAL_SETUP.md)**

### Prerequisites

- Python 3.11+ (3.12 works) — or Docker (no local Python needed)

### 30 seconds to a running app

```bash
git clone https://github.com/bmo1177/medication-recommender.git
cd medication-recommender
make install
make run
```

Open **http://127.0.0.1:5000** — health check at **http://127.0.0.1:5000/health**.

No `make`? One-script alternative (venv + install + smoke test + run):

```bash
./scripts/bootstrap.sh
```

Docker alternative:

```bash
docker compose up --build   # or: make docker
# open http://localhost:5000
```

Manual (Windows / no make):

```bash
python3 -m venv venv
# Windows:    venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
python main.py
```

Production-like (Gunicorn) / custom port:

```bash
gunicorn main:app --bind 0.0.0.0:5000 --workers 2 --timeout 120
PORT=8080 python main.py
```

---

## 🔧 Configuration

All settings come from environment variables (see [`.env.example`](./.env.example)). The app does
**not** auto-load a `.env` file — export the variables in your shell, or set them in your host's
dashboard (Railway/Render).

| Variable | Default | Effect |
|---|---|---|
| `PORT` | `5000` | Listen port (hosts like Railway/Render set this automatically) |
| `HOST` | `0.0.0.0` | Bind address |
| `DEBUG` | `false` | Flask debug mode — **local debugging only, never in production** |
| `SECRET_KEY` | insecure dev default | **Required in production** (CSRF + sessions). Generate: `python -c "import secrets; print(secrets.token_hex(32))"` |
| `MAX_SYMPTOMS` | `30` | Max symptoms accepted per request |
| `MAX_INPUT_LEN` | `2000` | Max input length in characters |

---

## ☁️ Deployment

### Railway (recommended)

Railway auto-detects the `Dockerfile` — it binds to `$PORT`, so no env vars are required
(set `SECRET_KEY`; keep `DEBUG=false`, see [Configuration](#-configuration)).

1. Go to [railway.app](https://railway.app) → **Login with GitHub**
2. **+ New Project** → **Deploy from GitHub Repo** → `bmo1177/medication-recommender` → branch `main`
3. Click the service → **Settings** → **Networking** → **Generate Domain** → copy your live URL
4. Verify: `<your-domain>/health` → `{"status":"ok","symptoms":132,"diseases":41,"kb_diseases":41,"model":"SVC"}`

### Render

1. [render.com](https://render.com) → **New → Web Service** → connect `bmo1177/medication-recommender`
2. `render.yaml` auto-fills: Build `pip install -r requirements.txt`, Start `gunicorn main:app --bind 0.0.0.0:$PORT`, Health `/health`
3. Deploy — Render assigns the public URL; verify it with `/health` as above. Set `SECRET_KEY` in the dashboard.

### Docker (any host)

The image is slim and layered: dependencies first, then only the runtime files
(`main.py`, `datasets/`, `models/`, `templates/`, `static/`). It runs as a non-root user
and ships a `HEALTHCHECK` against `/health`.

```bash
docker build -t medication-recommender .
docker run -d --name medication-recommender -p 5000:5000 medication-recommender
curl http://localhost:5000/health
# ...or with Compose: docker compose up --build
```

---

## 📁 Project Structure

```text
medication-recommender/
├── main.py                        # Flask app factory, routes, predictor, knowledge base
├── train.py                       # Reproducible retrain → models/svc.pkl + models/metadata.json
├── requirements.txt               # Pinned runtime deps (sklearn pin matches the pickle)
├── requirements-dev.txt           # pytest (tests only)
├── Dockerfile                     # Slim, non-root, HEALTHCHECK, binds to $PORT
├── docker-compose.yml             # Local Docker run (port 5000, healthcheck)
├── Procfile                       # gunicorn main:app
├── render.yaml                    # Render blueprint
├── .python-version                # 3.11.9
├── .env.example                   # Copy/export these env vars (see Configuration)
├── Makefile                       # make install / run / dev / test / docker / clean
├── LOCAL_SETUP.md                 # Full local-first setup + troubleshooting guide
├── scripts/
│   ├── bootstrap.sh               # venv + install + smoke test + run (no make needed)
│   └── run.sh                     # Re-run the app after bootstrap
├── .github/workflows/python-app.yml  # CI: install + import + /health + pytest
├── datasets/                      # Canonical data (runtime + training)
│   ├── symtoms_df.csv
│   ├── Training.csv
│   ├── description.csv
│   ├── medications.csv
│   ├── diets.csv
│   ├── precautions_df.csv
│   ├── workout_df.csv
│   └── Symptom-severity.csv
├── models/
│   ├── svc.pkl                    # Trained SVC, probability=True (sklearn 1.3.2)
│   └── metadata.json              # Training record (features, classes, holdout metrics)
├── templates/                     # Jinja2 templates
│   ├── base.html
│   ├── index.html                 # Symptom form + results
│   ├── about.html
│   ├── contact.html
│   ├── developer.html
│   └── blog.html
├── static/
│   ├── css/style.css
│   └── js/app.js
├── tests/
│   ├── conftest.py                # Fixtures (CSRF disabled only inside tests)
│   ├── test_predictor.py          # normalize / severity / knowledge-base unit tests
│   └── test_routes.py             # Routes, API, security headers, CSRF regression test
├── diagrams/                      # Activity, class, object, sequence, use-case diagrams
├── screenshots/                   # UI captures used above
├── Medicine Recommendation System.ipynb  # Original exploration/training notebook
└── tests.txt                      # Sample symptom inputs
```

---

## 🔌 Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Symptom form (index) |
| `POST` | `/predict` | Predict from the `symptoms` form field (comma-separated, HTML; CSRF token required) |
| `GET` | `/health` | `{"status":"ok","symptoms":132,"diseases":41,"kb_diseases":41,"model":"SVC"}` |
| `GET` | `/api/symptoms` | JSON: `{"count":132,"symptoms":[...]}` — the valid symptom vocabulary |
| `POST` | `/api/predict` | JSON in `{"symptoms": [...]}` or `{"symptoms": "..."}` → `{predicted_disease, confidence, severity_score, recognized, unknown, description, precautions, medications, diet, workouts}` |
| `GET` | `/about` `/contact` `/developer` `/blog` | Static pages |

**Error semantics for `/api/predict`:**

| Case | Response |
|---|---|
| Missing/non-JSON body, wrong types, empty input, >30 symptoms, >2000 chars | `400` with `{"error": "..."}` |
| All symptoms unrecognized | `422` with `{"error": "...", "unknown": [...]}` |
| Some symptoms unrecognized | `200` — prediction from the recognized ones; ignored tokens listed in `unknown` |
| Body over 64 KB | `413` |

> The HTML form (`POST /predict`) is CSRF-protected — posting to it with `curl` without a token
> returns `400` by design. Use the JSON API above for scripted calls; it is stateless and exempt.

---

## 📊 Datasets & Model

| File | Data rows* | Purpose |
|---|---|---|
| `datasets/symtoms_df.csv` | 4920 | Symptom list / encoding source |
| `datasets/Training.csv` | 4920 | Training matrix (132 symptom columns + `prognosis`) |
| `datasets/description.csv` | 41 | Disease descriptions |
| `datasets/medications.csv` | 41 | Medication per disease |
| `datasets/precautions_df.csv` | 41 | 4 precautions per disease |
| `datasets/diets.csv` | 41 | Diet plan per disease |
| `datasets/workout_df.csv` | 410 | Workout routine per disease |
| `datasets/Symptom-severity.csv` | 133 | Symptom → severity weight |

\*Excluding the header row, counted from the committed files.

> ⚠️ `models/svc.pkl` is loaded with `pickle`. It is **trusted-only** — never load a pickle from an untrusted source. The version-matched `scikit-learn==1.3.2` pin (see `requirements.txt`) avoids pickle version warnings.

---

## 🧠 Model Training

Exploration lives in **[`Medicine Recommendation System.ipynb`](./Medicine%20Recommendation%20System.ipynb)**;
the deployed artifact is produced reproducibly by **[`train.py`](./train.py)** — same pipeline, plus
`probability=True` for real confidence.

### 1. Dataset

| Property | Value |
|---|---|
| File | `datasets/Training.csv` |
| Shape | **(4920, 133)** → 132 symptom columns + `prognosis` target |
| Features | 132 binary (0/1) symptoms (e.g. `itching`, `skin_rash`, `chills`, `high_fever` …) |
| Target | 41 diseases (`Fungal infection`, `Allergy`, `GERD`, `Diabetes`, …) |
| Type | Synthetic / curated symptom patterns (not EHR data) |

### 2. Preprocessing

```python
import pandas as pd
from sklearn.preprocessing import LabelEncoder
from sklearn.model_selection import train_test_split

dataset = pd.read_csv("Training.csv")          # (4920, 133)
X = dataset.drop("prognosis", axis=1)          # 132 binary symptoms
y = dataset["prognosis"]

le = LabelEncoder()                            # disease name -> int 0..40
Y = le.fit_transform(y)

X_train, X_test, y_train, y_test = train_test_split(
    X, Y, test_size=0.3, random_state=20       # 70/30 split, reproducible
)
```

- **No imputation / scaling** — features are already clean 0/1 indicators.
- **Label encoding** maps 41 string diagnoses to ints for the classifier; `main.py` mirrors this with `diseases_list` / `symptoms_dict`.

### 3. Models compared

Five candidates were trained and scored with `accuracy_score` + `confusion_matrix`:

| Model | Config | Notebook result |
|---|---|---|
| **SVC** | `SVC(kernel="linear")` | **1.0** accuracy |
| RandomForest | `RandomForestClassifier(n_estimators=100, random_state=42)` | **1.0** accuracy |
| GradientBoosting | `GradientBoostingClassifier(n_estimators=100, random_state=42)` | (see notebook) |
| KNeighbors | `KNeighborsClassifier(n_neighbors=5)` | (see notebook) |
| MultinomialNB | `MultinomialNB()` | (see notebook) |

The linear **SVC** was selected (simplest perfect scorer). The deployed artifact is
`SVC(kernel="linear", probability=True, random_state=42)` — **real Platt-calibrated probabilities** —
produced by [`train.py`](./train.py): holdout validation first (accuracy 1.0, log-loss 0.235),
then refit on the full 4920 rows. `models/metadata.json` records features, classes, split,
metrics and the sklearn version for every artifact it writes.

### 4. Retrain (one command)

```bash
.venv/bin/python train.py
# → rewrites models/svc.pkl and models/metadata.json
```

```python
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score
import pickle

svc = SVC(kernel="linear", probability=True, random_state=42)
svc.fit(X_train, y_train)
accuracy_score(y_test, svc.predict(X_test))    # 1.0 on the 30% holdout
svc.fit(X, Y)                                   # refit on full data
pickle.dump(svc, open("svc.pkl", "wb"))        # -> models/svc.pkl
```

Environment verified in the notebook: **`scikit-learn 1.3.2`** — hence the exact pin in
`requirements.txt` (avoid pickle version warnings). After retraining, confirm the app still boots:

```bash
.venv/bin/python -c "from main import app; print(app.test_client().get('/health').json)"
```

### 5. Inference (what `main.py` does)

```text
raw input "itching, cough, high_fever"
  -> normalize (lower, _-separated, dedupe)
  -> binary vector len 132
  -> ModelPredictor.predict() -> disease label + probability
  -> DiseaseKnowledgeBase.details(disease) -> O(1) dict lookup
       description + precautions + medications + diet + workouts
  -> + severity score = Σ weight(symptom) from Symptom-severity.csv
```

`ModelPredictor` wraps **any** sklearn classifier with `.predict()` (and `.predict_proba()` if present), so swapping a retrained SVC / Random Forest / calibrated model needs no route changes — just replace `models/svc.pkl` and keep `scikit-learn` pinned to the training version.

### 6. Limitations & what "1.0 accuracy" really means

- **Synthetic data:** 1.0 on a holdout means the 132 patterns separate cleanly — it does **not** imply clinical accuracy. Real-world symptoms overlap and require clinician judgment.
- **Sparse-input uncertainty:** with few symptoms the 41-way posterior is naturally diffuse (even at 1.0 holdout accuracy) — the UI/API shows the Platt probability with "add more symptoms for certainty" rather than a fixed 100%.
- **No drift / validation:** single 70/30 split, no cross-validation, no patient-level split.
- **Pickle trust:** only load pickles you trained yourself.

---

## 🧪 Testing

The suite (19 tests) covers route rendering, the form flow, the JSON API (success + `400`/`422`
paths), symptom normalization, severity weights, knowledge-base lookups, security headers, and a
CSRF regression test that runs against a production-configured app.

```bash
make test                                   # smoke test + pytest (if installed)
pip install -r requirements-dev.txt         # once, for pytest
python -m pytest tests/ -q                  # same suite CI runs
```

- **Quick smoke test** (also part of CI):
  ```bash
  python -c "import main; print('OK: app imported')"
  python -c "from main import app; c=app.test_client(); print(c.get('/health').json)"
  ```
- **Sample inputs:** [`tests.txt`](./tests.txt)
- **CI:** `.github/workflows/python-app.yml` — install + import + `/health` + `pytest tests/ -q` on every push/PR to `main`

> Tests disable CSRF via fixture config for deterministic form posts. The dedicated regression
> test builds a fresh app with production defaults to prove the JSON API stays reachable while
> the HTML form remains protected.

---

## 🛠 Troubleshooting

Full table in **[LOCAL_SETUP.md](./LOCAL_SETUP.md#troubleshooting-local)**. The common ones:

| Symptom | Fix |
|---|---|
| `ModuleNotFoundError: flask` | Venv not active — use `make run` or `source .venv/bin/activate` |
| `Address already in use :5000` | `lsof -i :5000` → kill the process, or `PORT=8080 make run` |
| `400` posting symptoms with `curl` | The form route needs a CSRF token — call `POST /api/predict` instead |
| `InconsistentVersionWarning` from sklearn | You're not on 1.3.2: `pip install scikit-learn==1.3.2` |
| `X does not have valid feature names` warning | Harmless — the SVC was fit with column names. Ignore. |
| `FileNotFoundError: models/svc.pkl` | Incomplete clone — re-clone and check `ls models/` |

---

## 🤝 Contributing

Contributions are welcome!

1. Fork `bmo1177/medication-recommender`
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Install dev deps (`pip install -r requirements-dev.txt`), make your change, and keep it focused
4. Run `make test` (or `python -m pytest tests/ -q`) — all tests must pass
5. Commit with a clear message, push, and open a Pull Request against `main` (CI runs automatically)

Please update `README.md` when behavior changes.

---

## 🗺️ Roadmap

- [x] Production-ready Flask (`$PORT`, `/health`, input validation)
- [x] Severity scoring from weights file
- [x] Docker + Railway + Render + GitHub Actions CI
- [x] `POST /api/predict` JSON endpoint (+ `GET /api/symptoms`)
- [x] Real confidence via `probability=True` (`train.py` + `models/metadata.json`)
- [x] Unit tests (`pytest` for predictor + routes, incl. security/CSRF regressions)
- [x] CSRF protection + security headers (CSP, `nosniff`, frame/referrer/permissions policies)
- [x] Slim non-root Docker image with `HEALTHCHECK`
- [ ] Cross-validation / calibration study before any stronger accuracy claims
- [ ] Frontend polish (loading states, error toasts, mobile layout)
- [ ] Rate limiting on the public API before exposing it widely

---

## ⚠️ Important Disclaimer

> **Warning:** This system is for **educational purposes only**. It is **not** intended to replace professional medical advice. Always consult a qualified healthcare provider for medical decisions.

---

## 📄 License

Academic / educational project. No warranty, and no `LICENSE` file is committed yet — treat the
code as all-rights-reserved unless you ask the author. See repository history for attribution.

---

## 👥 Authors

- **Mohamed Oussama Belalia** ([@bmo1177](https://github.com/bmo1177)) — creator
- Educational project only.

<div align="center">

Made with Flask, scikit-learn & ❤️ · <a href="https://github.com/bmo1177/medication-recommender">⭐ Star on GitHub</a>

</div>
