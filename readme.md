# 🚀 Fake Job Posting Detection using Machine Learning

## 📌 Overview
This project aims to detect fraudulent job postings using Machine Learning and Natural Language Processing (NLP) techniques. The system analyzes job descriptions and classifies them as **Real or Fake** based on learned patterns.

---

## 🎯 Problem Statement
Online job portals often contain fake job listings that can mislead job seekers. This project builds a model to automatically identify such fraudulent postings.

---

## 🧠 Approach
1. Data Cleaning and Preprocessing  
2. Combining text fields (title, description, requirements, benefits)  
3. Text transformation using **TF-IDF Vectorization**  
4. Training multiple machine learning models  
5. Evaluating models using performance metrics  
6. Selecting the best-performing model  

---

## ⚙️ Technologies Used
- Python  
- Pandas & NumPy  
- NLTK (Natural Language Processing)  
- Scikit-learn  
- Matplotlib & Seaborn  

---

## 🤖 Models Used
- Logistic Regression  
- Decision Tree  
- Random Forest ⭐ (Best Performing Model)

---

## 📊 Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-Score  

---

## 🏆 Results
Random Forest performed the best among all models due to its:
- High accuracy  
- Better recall for detecting fake jobs  
- Balanced precision and F1-score  
- Reduced overfitting  

---

## 📂 Dataset
- Fake Job Postings Dataset (Kaggle)  
- Contains job descriptions and a label (`fraudulent`: 0 = Real, 1 = Fake)

---

## 🔍 Features Used
- Job Title  
- Description  
- Requirements  
- Benefits  

These were combined into a single text column for better analysis.

---

## 🧪 How to Run the Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/fake-job-detection.git
