# Healthcare Patient Risk Prediction & Power BI Visualization

## 🚀 Features
- ML-based patient risk prediction
- Flask API
- CSV export for Power BI dashboards
- Auto retraining system
- Docker support

## 🛠 Tech Stack
- Python
- Flask
- Scikit-learn
- Power BI

## ▶️ Run Project

### Train Model
python trainmodel.py

### Run API
python app.py

### Predict API (POST)
Send JSON:
{
  "age": 50,
  "gender": 1,
  "blood_pressure": 140,
  "cholesterol": 220,
  "glucose": 130,
  "heart_rate": 85,
  "bmi": 28,
  "smoking": 1
}

### Export CSV
http://127.0.0.1:5000/export_csv

## 🐳 Docker
docker build -t healthcare .
docker run -p 5000:5000 healthcare