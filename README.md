# 🛡️ AI-JobGuard
### Explainable Fake Job Posting & Recruitment Scam Detector

AI-JobGuard is a Machine Learning and Natural Language Processing (NLP) based project designed to identify potentially fraudulent job postings.

The system analyzes job descriptions and uses multiple machine learning algorithms to classify job advertisements as **Genuine** or **Fraudulent**.

## 🎯 Project Objectives

- Detect potentially fake job postings.
- Apply NLP techniques to process job descriptions.
- Train and compare multiple machine learning models.
- Identify suspicious recruitment advertisements.
- Help job seekers make safer decisions.

## ✨ Features

- Fake and genuine job classification.
- Text preprocessing and cleaning.
- TF-IDF feature extraction.
- Four machine learning classification models.
- Model performance comparison.
- Fraud prediction using majority voting.
- Interactive Streamlit dashboard.

## 🤖 Machine Learning Models

AI-JobGuard uses four machine learning algorithms:

| Model | Description |
|---|---|
| Logistic Regression | Linear classification algorithm |
| Random Forest | Ensemble learning using decision trees |
| Multinomial Naive Bayes | Probabilistic text classification |
| Linear SVM | Classification using an optimal separating hyperplane |

### Feature Extraction

**TF-IDF (Term Frequency–Inverse Document Frequency)** converts job posting text into numerical features that machine learning models can understand.

### Prediction System

The application combines predictions from four trained models using majority voting:

- More than two fraud predictions: Fraudulent.
- More than two genuine predictions: Genuine.
- Two votes each: Manual review recommended.

## 📊 Dataset

The project uses the Fake Job Postings dataset.

- Total job postings: 17,880
- Genuine postings: 17,014
- Fraudulent postings: 866
- Dataset format: CSV

**Dataset source:** [Kaggle – Real or Fake Fake Job Posting Prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

## 🛠️ Technology Stack

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **NLP:** TF-IDF
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Dashboard:** Streamlit
- **Development Environment:** VS Code
- **Version Control:** Git and GitHub

## 📁 Project Structure

```text
AI-JobGuard/
│
├── dataset/
│   └── fake_job_postings.csv
│
├── models/
│   ├── tfidf_vectorizer.pkl
│   ├── logistic_model.pkl
│   ├── random_forest_model.pkl
│   ├── naive_bayes_model.pkl
│   └── linear_svm_model.pkl
│
├── notebooks/
│
├── src/
│   ├── __init__.py
│   ├── preprocessing.py
│   ├── train.py
│   ├── evaluate.py
│   └── test_prediction.py
│
├── static/
├── templates/
├── tests/
│
├── app.py
├── streamlit_app.py
├── model_comparison.csv
├── requirements.txt
└── README.md
```

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/riyarani6180/AI-JobGuard.git
```

### 2. Navigate to the project directory

```bash
cd AI-JobGuard
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

For Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Train the machine learning models

```bash
python -m src.train
```

This generates the trained models and TF-IDF vectorizer inside the `models/` directory.

### 7. Run the Streamlit application

```bash
streamlit run streamlit_app.py
```

Open the local URL displayed in your terminal.

## 📈 Model Evaluation

The project evaluates its models using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Because the dataset is imbalanced, Precision, Recall, and F1-score are also important when comparing model performance.

The model comparison results are saved in `model_comparison.csv`.

## 🔮 Future Improvements

- Integrate advanced NLP models such as BERT.
- Improve detection of recruitment scams.
- Add explainable AI techniques.
- Introduce company verification.
- Support multilingual job descriptions.
- Deploy the application online.

## ⚠️ Disclaimer

AI-JobGuard is an academic project intended to assist in identifying potentially fraudulent job postings. Its predictions are not definitive proof that a job advertisement is genuine or fraudulent.

Users should independently verify employers and job opportunities before sharing personal information or making payments.

## 👩‍💻 Contributors

Developed as a collaborative Machine Learning project.

**GitHub Repository:**  
https://github.com/riyarani6180/AI-JobGuard

---

⭐ If you find this project useful, consider giving the repository a star!
