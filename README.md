# Heart Disease Prediction App ❤️

A machine learning web app that predicts the likelihood of heart disease from 13 clinical measurements. A neural network trained with **TensorFlow/Keras** is served through an interactive **Streamlit** interface.

> ⚠️ **Disclaimer:** This project is for learning and demonstration only. It is not a medical device and must not be used for diagnosis or treatment decisions.

## Features

- Simple form for entering patient data (age, blood pressure, cholesterol, ECG results and more)
- Inputs are scaled with the same scaler used during training (`scaler.pkl`)
- A trained Keras neural network (`heart_disease_model.h5`) returns a prediction with a probability score
- Clear result messages: *Heart Disease Detected* or *No Heart Disease Detected*

## Input Features

| Feature | Description |
|---------|-------------|
| age | Age in years |
| sex | 1 = male, 0 = female |
| cp | Chest pain type (0–3) |
| trestbps | Resting blood pressure (mm Hg) |
| chol | Serum cholesterol (mg/dl) |
| fbs | Fasting blood sugar > 120 mg/dl (1 = true, 0 = false) |
| restecg | Resting ECG results (0–2) |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina (1 = yes, 0 = no) |
| oldpeak | ST depression induced by exercise |
| slope | Slope of the peak exercise ST segment (0–2) |
| ca | Number of major vessels (0–4) |
| thal | Thalassemia (0 = null, 1 = fixed, 2 = normal, 3 = reversible) |

## Tech Stack

Python · TensorFlow/Keras · Scikit-learn · Streamlit · NumPy · Pandas

## How to Run

```bash
git clone https://github.com/IsraYaqoob55/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
pip install -r requirements.txt
streamlit run app.py
```

Then open `http://localhost:8501` in your browser.

## Project Structure

```
├── app.py                    # Streamlit app
├── heart_disease_model.h5    # Trained Keras model
├── scaler.pkl                # Fitted feature scaler
└── requirements.txt
```

## Author

**Isra Yaqoob**, Full-Stack Web & AI Developer
[LinkedIn](https://linkedin.com/in/isra-yaqoob-9422202b7) · [GitHub](https://github.com/IsraYaqoob55)
