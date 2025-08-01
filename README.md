# 🩺 Medicine Recommendation System using Machine Learning

This project predicts a disease based on user-input symptoms and recommends relevant medicines, precautions, workouts, and diet plans.

## 🚀 Features

- Predicts disease based on symptoms
- Provides:
  - Recommended medicines
  - Precautionary advice
  - Diet plans
  - Workout suggestions
- Built with Flask (Python) and deployed via Replit/GitHub Pages

## 🧠 Machine Learning

- Dataset: Symptoms vs. Disease dataset
- Model Used: **Support Vector Classifier (SVC)**
- Preprocessing:
  - Label Encoding for target (diseases)
  - Binary symptom vector creation
- Accuracy: ~XX% on test data

## 🛠 Tech Stack

- **Frontend**: HTML, CSS, JavaScript
- **Backend**: Python (Flask)
- **ML Libraries**: pandas, scikit-learn, numpy

## 📊 Project Workflow

1. User selects symptoms from UI
2. Backend converts symptoms to binary vector
3. SVC model predicts the disease
4. System fetches medicine, diet, and workout from mapping files
5. Results are shown to the user

## 📸 Screenshots

> _(Add 2–3 screenshots of UI, prediction result, and recommendation view)_

## ⚙️ How to Run Locally

```bash
git clone https://github.com/yourusername/medicine-recommendation-system.git
cd medicine-recommendation-system
pip install -r requirements.txt
python app.py
