# Financial Fraud Detection System

A Flask-based web app for detecting suspicious financial transactions using machine learning. The project includes a responsive dashboard, single-transaction prediction, CSV-based batch prediction, and a training pipeline for generating the fraud detection model.

## Features

- Modern fraud monitoring dashboard
- Single transaction prediction via form input
- Batch CSV prediction endpoint
- Live stats and recent prediction feed
- Model training pipeline using scikit-learn
- Synthetic dataset generation for experimentation

## Tech Stack

- Python
- Flask
- pandas
- NumPy
- scikit-learn
- Joblib
- HTML, CSS, JavaScript
- Chart.js

## Project Structure

```text
web/
|-- app.py
|-- data/
|-- models/
|-- src/
|   |-- predict.py
|   `-- train_model.py
|-- static/
|   |-- script.js
|   `-- style.css
|-- templates/
|   `-- index.html
|-- .gitignore
`-- README.md
```

## Setup

1. Create and activate a virtual environment.
2. Install the required packages.

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install flask pandas numpy scikit-learn joblib
```

## Train the Model

If you want to regenerate the dataset and model files:

```powershell
python src\train_model.py
```

This creates or updates:

- `data/financial_transactions.csv`
- `models/logistic_regression.pkl`
- `models/random_forest.pkl`
- `models/fraud_model.pkl`
- `models/training_metrics.json`

## Run the App

```powershell
python app.py
```

Open the app in your browser:

```text
http://127.0.0.1:5000
```

## API Endpoints

### `POST /predict`

Predicts fraud risk for a single transaction.

Example JSON payload:

```json
{
  "amount": 7450.5,
  "time": 84620,
  "transaction_type": "Online",
  "location": "Dubai",
  "device_type": "Mobile",
  "international_transaction": true,
  "previous_transaction_count": 14,
  "velocity_window_minutes": 20,
  "account_age": 2
}
```

### `POST /api/predict-csv`

Upload a CSV file containing these columns:

- `amount`
- `time`
- `transaction_type`
- `location`
- `device_type`
- `international_transaction`
- `previous_transaction_count`
- `velocity_window_minutes`
- `account_age`

### `GET /api/model-status`

Returns whether a trained model is available.

### `GET /api/recent-predictions`

Returns the latest prediction history from the app session.

### `GET /api/stats`

Returns aggregate stats for transactions checked in the current app session.

## Notes

- The app expects `models/fraud_model.pkl` to exist before prediction.
- Included model files let you run the dashboard without retraining first.
- The in-memory stats reset when the Flask server restarts.

## Author

Shubham Upadhyay
