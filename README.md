# 🌩️ Real-Time Cloudburst Prediction Using Bi-LSTM

## 📌 Overview
This project predicts **cloudburst events in real time** using live meteorological data. A **Bidirectional Long Short-Term Memory (Bi-LSTM)** neural network model is employed to capture complex temporal patterns for improved accuracy. The project includes both frontend (user interface) and backend (model + API) components for seamless real-time monitoring and custom predictions.

---

## 📊 Problem Statement
Cloudbursts, especially in hilly regions like Northeast India, cause sudden, intense rainfall leading to flash floods. Current forecasting models are either static or lack real-time capabilities. An intelligent and responsive system is required to prevent disasters through timely alerts.

---

## 🎯 Objective
To develop a **real-time Bi-LSTM-based cloudburst prediction system** integrated with weather APIs and a responsive user interface. It offers:
- Continuous live predictions (auto-refresh every 5 minutes)
- Manual predictions via user input
- Dashboard for weather condition monitoring

---

## 📁 Dataset

### 🔹 Parameters Collected:
- Temperature (Surface)
- Humidity
- Atmospheric Pressure
- Wind Speed
- Cloud Cover
- Ground-Level Pressure

### 🔹 Data Sources:
- **OpenWeatherMap API** for real-time input
- **Synthetic labeled dataset** for model training (High-risk vs Low-risk samples)

---

## ⚙️ Methodology

1. **Data Collection** – Real-time weather + synthetic labeled dataset
2. **Data Preprocessing** – Normalization, outlier removal, interpolation
3. **Model Development** – Bi-LSTM for temporal sequence prediction
4. **Training & Evaluation** – Split dataset with cross-validation
5. **Frontend Integration** – Auto-refresh weather dashboard
6. **User Input Module** – Predict cloudburst risk on-demand

---

## 🤖 Why Bi-LSTM?

- Captures **both past and future temporal patterns**
- Ideal for sequential meteorological data
- More accurate than traditional ML models (e.g., Logistic Regression, Decision Trees)
- Handles overfitting better using dropout and recurrent connections

---

## 🧪 Preprocessing Techniques

- Z-score normalization
- Outlier detection and removal
- Missing value interpolation
- Timestamp alignment

---

## 🌐 Real-Time Integration

- Fetches live weather data using OpenWeatherMap API
- Automatically updates every 5 minutes
- Separate route for **user-defined prediction inputs**
- Backend model deployed using **Flask / FastAPI**

---

## 💻 Frontend Features

- Displays current weather + cloudburst risk
- User-friendly web UI (built using Streamlit or HTML+JS)
- Inputs: Temp, Humidity, Pressure, Wind Speed, Cloud Cover, Ground Pressure
- Output: Risk level (High / Low), Visualized with color coding

---

## 🆚 Uniqueness Compared to Other Models

- **Bi-LSTM over traditional models** ensures better sequence learning
- Real-time API integration (no manual uploads)
- Custom prediction module
- Designed for **orographic terrain** cloudbursts (e.g., Tirupur, Assam)

---

## 💼 Commercialization Potential

- Can be integrated into disaster management systems
- Scalable as a SaaS product for state agencies
- Useful for **local alert systems, media, and civic apps**

---

## 🔧 How to Run Locally

1. Clone this repository:
```bash
git clone https://github.com/yourusername/cloudburst-predictor.git
cd cloudburst-predictor
```
2.Install required libraries:

```bash
pip install -r requirements.txt
```

3.Run backend:

```bash
python app.py
```

4.Run frontend (if using Streamlit):

```bash
streamlit run cloudburst_app.py
```
