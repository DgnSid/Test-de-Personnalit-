# NYOTA Personality Test — Scoring API

Flask API that scores the answers of the **NYOTA personality test** and produces a written report with charts.

Front end: [DgnSid/Test-de-Personnalit--Frontend](https://github.com/DgnSid/Test-de-Personnalit--Frontend)

## How it works

1. The front end sends the candidate's answers as JSON.
2. `nyota_calculator.py` computes the score of each personality dimension and the data for a radar chart.
3. `diag.py` turns the scores into a written diagnostic report (HTML), with charts made with Matplotlib.

## API

| Method | Route | Purpose |
|---|---|---|
| `POST` | `/api/calculate` | Compute the scores and radar-chart data from the answers |
| `POST` | `/api/generate-pdf` | Generate the full report |
| `GET` | `/health` | Health check |

An example request body is in [`reponse_per1.json`](reponse_per1.json).

## Stack

Python, Flask, NumPy, pandas, Matplotlib, Plotly, Gunicorn

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

## Author

**Sid DEGUENON**, full stack developer — [GitHub](https://github.com/DgnSid) · [LinkedIn](https://linkedin.com/in/sid-deguenon368561313)
