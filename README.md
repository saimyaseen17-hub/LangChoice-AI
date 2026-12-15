# 📚 LangChoice AI – AI-Powered English Proficiency Assessment

**LangChoice AI** is an intelligent English proficiency assessment application that evaluates students' English language skills using Machine Learning and Artificial Intelligence.

The application assesses Grammar, Vocabulary, and Reading Comprehension, predicts the student's English proficiency level, and generates a personalized AI-powered performance report.

## 🚀 Features

- **Candidate Information:** Collects student name, age group, and learning goals.
- **Grammar Assessment:** Evaluates English grammar knowledge.
- **Vocabulary Assessment:** Tests vocabulary, synonyms, antonyms, and idioms.
- **Reading Comprehension:** Measures reading and understanding skills.
- **Machine Learning Prediction:** Uses a Random Forest model to predict English proficiency levels.
- **AI-Powered Feedback:** Generates personalized reports using the Groq API and Llama/Groq-supported AI models.
- **Personalized Study Plan:** Provides a simple 30-day English learning plan.
- **PDF Report Generation:** Allows students to download their assessment reports.

## 🛠️ Technologies Used

- Python
- Streamlit
- Machine Learning
- Random Forest Classifier
- Pandas
- Scikit-learn
- Groq API
- Llama AI Model
- Joblib
- ReportLab
- CSS

## 📂 Project Structure

```text
LangChoice-AI/
│
├── app.py
├── style.css
├── rf_model.pkl
├── label_encoder.pkl
├── requirements.txt
│
├── .streamlit/
│   └── secrets.toml
│
└── README.md
```

## ⚙️ Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd LangChoice-AI
```

**3. Install dependencies**

```bash
pip install streamlit pandas scikit-learn joblib groq reportlab
```

**4. Configure Groq API Key**

Create a `.streamlit/secrets.toml` file:

```toml
GROQ_API_KEY = "your_groq_api_key"
```

**5. Run the application**

```bash
streamlit run app.py
```

## 🤖 How It Works

1. Students enter their personal information.
2. Students complete 12 English assessment questions.
3. The application calculates Grammar, Vocabulary, and Reading scores.
4. A trained Random Forest model predicts the English proficiency level.
5. The Groq API generates a personalized English proficiency report.
6. Students can view and download their final report as a PDF.

## 📊 Assessment Structure

| Section | Questions | Marks |
|---|---:|---:|
| Grammar | 4 | 100 |
| Vocabulary | 4 | 100 |
| Reading | 4 | 100 |
| **Total** | **12** | **300** |

## 🔐 Security

- API keys are stored using Streamlit Secrets.
- Sensitive credentials should never be uploaded to GitHub.
- Add `.streamlit/secrets.toml` to `.gitignore`.

## 🎯 Project Objective

The main objective of LangChoice AI is to make English proficiency assessment smarter, easier, and more accessible through Machine Learning and Artificial Intelligence.

It aims to help students understand their language skills, identify weaknesses, and follow personalized learning recommendations.

## 👨‍💻 Developer

**Muhammad Saim**

Project: LangChoice AI

---

⭐ If you find this project interesting, consider giving it a star on GitHub!
