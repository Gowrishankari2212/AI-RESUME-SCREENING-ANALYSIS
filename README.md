# 🤖 AI Resume Screening Analysis

## 📌 Project Overview

The **AI Resume Screening Analysis** project uses Python, Machine Learning, and Power BI to analyze candidate resumes and predict whether candidates are likely to be shortlisted.

The project analyzes candidate profiles based on work experience, skills match score, education level, project count, resume length, and GitHub activity.

The main objective is to automate the first-level resume screening process and provide useful insights to recruiters through an interactive Power BI dashboard.

## 🎯 Project Objectives

- Analyze candidate resume data.
- Identify the important factors influencing candidate shortlisting.
- Perform data cleaning and preprocessing using Python.
- Apply Machine Learning classification algorithms.
- Compare model performance and select the best model.
- Build an interactive Power BI dashboard to visualize recruitment insights.

## 📂 Dataset Information

- **Dataset:** AI Resume Screening Dataset
- **Source:** Kaggle
- **File Name:** `ai_resume_screening.csv`
- **Total Records:** 30,000
- **Total Columns:** 7

### Dataset Features

| Column | Description |
|---|---|
| years_experience | Candidate's work experience |
| skills_match_score | Skills matching score (0–100) |
| education_level | Highest educational qualification |
| project_count | Number of projects |
| resume_length | Length of the resume |
| github_activity | Candidate's GitHub activity |
| shortlisted | Target variable (Yes/No) |

## 🛠️ Technologies Used

- **Python** – Data analysis and preprocessing
- **Pandas & NumPy** – Data manipulation
- **Matplotlib & Seaborn** – Data visualization
- **Scikit-learn** – Machine Learning
- **Power BI** – Interactive dashboard and reporting
- **Jupyter Notebook / Google Colab** – Model development

## ⚙️ Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Encoding and Standardization
6. Machine Learning Model Building
7. Model Evaluation and Comparison
8. Power BI Dashboard Development

## 🤖 Machine Learning Algorithms

Four classification algorithms were implemented:

1. Logistic Regression
2. Support Vector Machine (SVM)
3. Decision Tree
4. Random Forest

### 📊 Model Performance Comparison

| Machine Learning Model | Accuracy |
|---|---:|
| Support Vector Machine (SVM) | **90.60%** |
| Logistic Regression | 90.53% |
| Random Forest | 89.87% |
| Decision Tree | 86.42% |

**Best Performing Model:** Support Vector Machine (SVM) with 90.60% accuracy.

## 📈 Power BI Dashboard

An interactive Power BI dashboard was developed to visualize candidate screening results.

Dashboard features include:

- Total Candidates
- Shortlisted Candidates
- Not Shortlisted Candidates
- Shortlisting Rate
- Education Level Analysis
- Skills Score Group Analysis
- Candidate Experience Analysis
- Shortlisting Status

  <img width="1343" height="734" alt="image" src="https://github.com/user-attachments/assets/5a3c7404-031c-4862-a31e-0f5e61ab7834" />



Interactive slicers allow users to filter the dashboard based on education level, years of experience, and shortlisting status.

## 🔍 Key Findings

- The dataset contains 30,000 candidate records.
- 20,966 candidates (69.89%) were shortlisted.
- 9,034 candidates (30.11%) were not shortlisted.
- Candidates with higher work experience showed higher shortlisting rates.
- Candidates with higher skills match scores were more likely to be shortlisted.
- GitHub activity and project count were also associated with shortlisting.
- PhD candidates had the highest shortlisting rate (84.8%).

## 🏆 Project Outcome

The Support Vector Machine achieved the highest accuracy of 90.60% among the four classification models.

The project demonstrates how Machine Learning can support first-level resume screening and how Power BI can help recruiters understand candidate data through interactive visualizations.

## 🚀 Future Enhancements

- Implement advanced Machine Learning algorithms.
- Improve model evaluation using precision, recall, F1-score, and ROC-AUC.
- Develop a web-based resume screening application.
- Integrate real-time resume uploads and predictions.
- Improve candidate ranking and recommendation features.

## 👩‍💻 Author

**Gowri Shankari Sakthivel**

MBA – Business Analytics & HR

**Areas of Interest:** Data Analytics | Business Analytics | Machine Learning | Power BI

---

⭐ If you find this project useful, feel free to explore and contribute!
