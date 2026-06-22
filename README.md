# AI-MED Prognosis 🏥

An AI-powered multi-disease prediction system using machine learning. Predicts risk for **Diabetes**, **Heart Disease**, and **Liver Disease** from patient health parameters — with a FastAPI backend ready for clinical or app integration.

---

## Features

- Multi-disease prediction (Diabetes, Heart Disease, Liver Disease)
- Risk level classification: Low / Medium / High
- REST API with auto-generated Swagger docs
- Modular, extensible model pipeline
- SHAP-based interpretability support

---

## Project structure

```
ai-med-prognosis/
├── backend/
│   └── main.py          # FastAPI app with prediction endpoints
├── model/
│   ├── train.py         # Model training script
│   └── saved/           # Trained model files (generated after training)
├── data/                # Dataset folder (add your CSVs here)
├── notebooks/           # Exploratory notebooks
├── requirements.txt
└── README.md
```

---

## Quickstart

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Train the models
```bash
python model/train.py
```

### 3. Start the API
```bash
uvicorn backend.main:app --reload
```

### 4. Open API docs
Visit `http://localhost:8000/docs` for interactive Swagger UI.

---

## API endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/` | API status + loaded models |
| POST | `/predict/diabetes` | Predict diabetes risk |
| POST | `/predict/heart_disease` | Predict heart disease risk |
| POST | `/predict/liver_disease` | Predict liver disease risk |
| GET | `/metrics` | Model performance metrics |
| GET | `/health` | Health check |

---

## Sample request

```bash
curl -X POST "http://localhost:8000/predict/diabetes" \
  -H "Content-Type: application/json" \
  -d '{"Pregnancies":2,"Glucose":120,"BloodPressure":70,"SkinThickness":20,"Insulin":80,"BMI":28.5,"DiabetesPedigreeFunction":0.5,"Age":30}'
```

**Response:**
```json
{
  "prediction": 0,
  "probability": 0.32,
  "risk_level": "Low"
}
```

---

## Tech stack

`Python` · `FastAPI` · `Scikit-learn` · `Pandas` · `NumPy` · `SHAP` · `Uvicorn`

---

## Author

**Kushmitha Janapamula** — [Portfolio](https://kushmitha-janapamula.netlify.app) · [LinkedIn](https://linkedin.com/in/kushmitha-janapamula) · [GitHub](https://github.com/KushmithaJ)
