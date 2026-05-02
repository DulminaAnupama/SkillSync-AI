# 🚀 SkillSync AI

An AI-powered career assistant that analyzes resumes, identifies skill gaps, and provides a personalized learning roadmap to help users achieve their target job roles.

---

## 📌 Features

- 📄 Resume Parsing & Skill Extraction
- 🎯 Job Role Fit Score Calculation
- 📊 Skill Gap Analysis
- 🛤 Personalized Learning Roadmap
- 📈 Real-time Market Insights (optional extension)

---

## 🧠 How It Works

1. User uploads or pastes their resume
2. AI extracts key skills using NLP techniques
3. Compares skills with target job requirements
4. Generates:
   - Fit Score
   - Missing Skills
   - Learning Path

---

## 🛠 Tech Stack

- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn
- **NLP:** spaCy / NLTK
- **Framework:** Flask / Streamlit
- **Visualization:** Matplotlib / Plotly

---

## 📂 Project Structure

---SkillSync-AI/
│── app.py
│── requirements.txt
│── README.md
│── data/
│── models/
│── utils/
│── templates/
│── static/

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/your-username/SkillSync-AI.git

# Navigate into the folder
cd SkillSync-AI

# Install dependencies
pip install -r requirements.txt

python -m streamlit run app.py
