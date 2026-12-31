# AI-Based Career Counselling System with Aptitude Assessment and Deep Learning

## Project Overview

The AI-Based Career Counselling System is a web-based application designed to help students identify suitable career paths based on their academic performance, aptitude, technical skills, interests, and preferences.

The application provides online assessments, personalized career recommendations, strengths and weaknesses analysis, skill-gap identification, and learning roadmaps.

It also incorporates security and privacy mechanisms to protect student information.

## Objectives

- Conduct online aptitude and domain-based assessments.
- Analyze academic performance and student abilities.
- Evaluate technical skills and career interests.
- Apply machine learning and deep learning techniques for career prediction.
- Generate personalized career recommendations.
- Identify strengths, weaknesses, and skill gaps.
- Suggest personalized learning paths.
- Protect student information through security mechanisms.

## Key Features

- Student registration and login
- Secure authentication and password management
- Student profile management
- Adaptive aptitude assessments
- Academic performance analysis
- Interest and domain assessments
- Deep learning-based career prediction
- Personalized career recommendations
- Career comparison
- Strength and weakness analysis
- Skill-gap analysis
- Personalized learning roadmaps
- PDF report generation
- Admin dashboard
- Student privacy management
- Security monitoring and audit logging

## Deep Learning and Machine Learning

The system uses student assessment information and profile features to support career recommendations.

The project includes:

- Data preprocessing and validation
- Dataset generation
- Baseline Random Forest model
- Deep learning model
- Model evaluation and comparison
- Career scoring and recommendation mechanisms

Evaluation includes metrics such as accuracy, precision, recall, and F1-score.

## Security Features

- Secure password hashing
- AES-256-GCM encryption
- Role-based access control
- Input validation
- Student data privacy management
- Audit logging
- Anomaly detection
- Protection against unauthorized student data access

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Machine Learning | Scikit-learn |
| Deep Learning | Scikit-learn MLPClassifier |
| Database | MySQL, SQLite for testing |
| Data Processing | Pandas, NumPy |
| Security | Cryptography, password hashing |
| Testing | Pytest |
| Version Control | Git, GitHub |

## Project Structure

```text
AI-Career-Counselling-DeepLearning/
│
├── database/              # Database models and initialization
├── docs/                  # Project and security documentation
├── ml/                    # Machine learning and deep learning
│   └── saved_models/      # Trained model files and metadata
├── routes/                # Flask application routes
├── security/              # Security and privacy modules
├── services/              # Business logic and recommendation services
├── static/                # CSS and JavaScript files
├── templates/             # HTML templates
├── tests/                 # Automated test cases
│
├── app.py
├── config.py
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/Akanksha-bk/AI-Career-Counselling-DeepLearning.git
```

2. Navigate to the project directory:

```bash
cd AI-Career-Counselling-DeepLearning
```

3. Create and activate a virtual environment:

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

4. Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

5. Create your local environment configuration using `.env.example` as a reference. Configure the required secret keys, encryption key, database connection, and API credentials. Never upload your actual `.env` file.

6. Initialize the database with `python database/init_db.py`, then run `python app.py` and open http://127.0.0.1:5000.

## Running Tests

Execute the automated test suite:

```bash
python -m pytest -v
```

## Screenshots

![Landing page](screenshots/01-landing-page.png)
![Engineering branches](screenshots/02-engineering-branches.png)
![CSE specializations](screenshots/03-cse-specializations.png)
![Student dashboard](screenshots/04-student-dashboard.png)
![Aptitude question](screenshots/05-aptitude-question.png)
![Answer feedback](screenshots/06-answer-feedback.png)
![Career match report](screenshots/07-career-match-report.png)
![Skill gap analysis](screenshots/08-skill-gap-analysis.png)
![Learning plan](screenshots/09-learning-plan.png)

## Team Contributions

This project was developed collaboratively as part of the final-year B.Tech Computer Science and Engineering project.

**Team Members:**
- Akanksha B K
- Pooja Shivakumar Yalawar
- Manasa K M

**Source Repository:** [CareerCompass](https://github.com/poojayalawar8-bit/CareerCompass)

The implementation includes contributions from the project team. The original source repository is acknowledged here.

## Project Status

Final-year B.Tech Computer Science and Engineering project.
