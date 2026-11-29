# 🧠 NeuroPlay – Online Gamified Test for Dyslexia Risk Screening

**NeuroPlay** is a web-based, gamified screening platform designed to identify potential dyslexia risk among children and teenagers aged **7–17 years** through interactive language-based activities.

The project combines an engaging adventure-themed frontend, a FastAPI backend, Machine Learning, and a database to collect responses, analyze performance, and predict potential dyslexia risk.

> **Note:** NeuroPlay is an educational screening tool, not a medical diagnostic system. Its predictions do not replace professional assessment.

---

## 🚀 Project Objectives

- Develop an interactive and child-friendly dyslexia screening platform.
- Identify potential dyslexia risk through gamified language activities.
- Collect user responses and performance data.
- Analyze performance using Machine Learning.
- Provide risk predictions based on the trained ML model.
- Adapt the screening experience for Indian children and teenagers.

---

## ✨ Key Features

### 1. User Registration and Login
- User registration with username and password.
- Collects age and gender.
- Supports native language information.
- Age-based question selection.

### 2. Gamified Screening Test

NeuroPlay uses an adventure-themed interface to make the screening experience engaging.

The questions are divided into three age groups:

| Age Group | Number of Questions |
|---|---:|
| 7–8 years | 27 |
| 9–12 years | 30 |
| 13–17 years | 32 |

Activities involve language-related tasks such as:
- Letter and word recognition.
- Reading-related activities.
- Sound and syllable recognition.
- Spelling identification.
- Other language-based challenges.

### 3. Timer System
- Individual question timer.
- 15-minute overall test duration.
- Tracks the time taken to complete questions.

### 4. Performance Tracking

The system collects performance-related information, including:
- Number of clicks.
- Correct answers (hits).
- Time taken for each question.
- Total score.
- Accuracy.
- Age and gender.
- Native language.

### 5. Machine Learning Prediction
- Uses a trained Machine Learning model.
- Random Forest is used for risk prediction.
- Analyzes collected performance features.
- Predicts potential dyslexia risk.

---

## 🏗️ System Architecture

NeuroPlay consists of four major components:

1. **Frontend:** Provides the user interface, registration, login, and gamified screening test.
2. **Backend (FastAPI):** Handles API requests, processes responses, and connects the frontend with the ML model and database.
3. **Machine Learning:** Analyzes screening data and generates risk predictions using the trained model.
4. **Database:** Stores user information, test responses, and screening results.

### Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Machine Learning | Python, Scikit-learn |
| ML Algorithm | Random Forest |
| Data Processing | Pandas, NumPy |
| Database | MySQL (if configured in the application) |
| Development Tools | VS Code, Git, GitHub |

---

## 📂 Project Structure

```text
NeuroPlay/
│
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── signup.html
│   ├── game.html
│   ├── css/
│   ├── js/
│   └── assets/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── ...
│
├── ml/
│   ├── ml.ipynb
│   ├── dataset.csv
│   └── ...
│
├── README.md
└── .gitignore
```

*Note: Adjust the folder structure above to match your actual repository.*

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following:

- Python 3.10 or later
- Visual Studio Code
- Git
- MySQL (if using MySQL database)
- Modern web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/hasini2431/Neuroplay.git
```

Navigate into the project:

```bash
cd Neuroplay
```

### Step 2: Set Up the Python Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

### Step 3: Install Dependencies

Navigate to the backend folder:

```bash
cd backend
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### Step 4: Configure the Database

If MySQL is configured:

1. Start your MySQL server.
2. Create the required database.
3. Configure the database connection details in your backend environment variables.
4. Run the database initialization process used by your application.

Do not upload database passwords or secret credentials to GitHub.

### Step 5: Start the Backend

Run the FastAPI application:

```bash
uvicorn main:app --reload
```

The backend will generally be available at:

```text
http://127.0.0.1:8000
```

FastAPI API documentation:

```text
http://127.0.0.1:8000/docs
```

*Run the command from the directory containing your FastAPI main.py file.*

### Step 6: Run the Frontend

Open the frontend `index.html` file using the VS Code Live Server extension or your preferred local web server.

Make sure the frontend API URL matches the running backend URL.

---

## 🤖 Machine Learning Workflow

The Machine Learning component follows these steps:

1. Dataset collection.
2. Data preprocessing.
3. Feature selection.
4. Model training.
5. Model evaluation.
6. Dyslexia risk prediction.

**Algorithm:** Random Forest Classifier.

The trained model analyzes screening-related features to estimate potential dyslexia risk.

---

## 🎯 Expected Outcome

NeuroPlay aims to provide:

- An engaging screening experience for children and teenagers.
- Age-appropriate language activities.
- Automated performance analysis.
- Machine Learning-based dyslexia risk screening.
- A technology-assisted approach to early risk identification.

---

## 🔮 Future Enhancements

- Improve prediction accuracy using larger and more diverse datasets.
- Support additional Indian languages.
- Add personalized screening feedback.
- Improve accessibility for children with different learning needs.
- Enhance the screening model through further research and evaluation.

---

## 📌 Disclaimer

NeuroPlay is developed as an educational and research-oriented dyslexia-risk screening project. 
It is not intended to diagnose dyslexia or replace evaluation by qualified healthcare or educational professionals.

---

⭐ **NeuroPlay – Explore • Play • Discover**

*Making early dyslexia-risk screening more engaging through technology and gamification.*
