# 🧠 Mental Health Text Classification (NLP Mini Project)

An end-to-end **Machine Learning project** that classifies mental health conditions from user text and provides supportive, safety-aware responses through an interactive **Streamlit UI**.

---

## 🚀 Overview

This project implements a **mental health classification system** that analyzes user-written text and predicts psychological conditions such as:

- Anxiety  
- Depression  
- Stress  
- Bipolar  
- Personality Disorder  
- Suicidal  
- Normal  

The system is designed with a **safety-first approach**, especially for detecting high-risk cases like suicidal intent.

---

## 🎯 Objective

- Build a reliable **NLP-based classification model**  
- Handle **class imbalance effectively**  
- Prioritize **recall for critical classes (e.g., Suicidal)**  
- Provide **real-time predictions via UI**  
- Deliver **supportive and meaningful responses**  

---

## 📊 Dataset

- Mental Health Sentiment Dataset (~26,350 samples)  
- 7 labeled mental health categories  
- Real-world user-like text inputs  

> ⚠️ Dataset is not included in this repository. Please place it inside:

data/raw/dataset.csv

---

## ⚙️ Project Workflow


Raw Text → Cleaning → Tokenization → Lemmatization → TF-IDF → Model Training → Evaluation → UI Deployment

---

## 🧹 Data Preprocessing

The following preprocessing steps were applied:

- Lowercasing text  
- Removing special characters and noise  
- Tokenization (NLTK)  
- Stopword removal *(keeping negations like "not")*  
- Lemmatization (WordNet)  
- Rejoining tokens  

👉 Ensures the model learns **meaningful linguistic patterns instead of noise**

---

## 🔍 Exploratory Data Analysis (EDA)

- Checked dataset structure and null values  
- Analyzed class distribution  
- Visualized class imbalance  

### 📌 Key Insight:
- Dataset is **imbalanced**
- Certain emotional classes dominate

---

## 🔢 Feature Engineering

Used **TF-IDF Vectorization**:

- `max_features = 6000`  
- `ngram_range = (1,2)`  
- `sublinear_tf = True`  
- `min_df = 2`  
- `max_df = 0.95`  

👉 Converts text into numerical form while preserving important features

---

## ✂️ Train-Test Split

- 80% Training  
- 20% Testing  
- Used **stratified sampling**  

---

## 🤖 Models Implemented

### 🔹 1. Support Vector Machine (SVM) ✅ *Best Model*

- Algorithm: `LinearSVC`  
- Handles high-dimensional sparse data efficiently  
- Used `class_weight='balanced'`  

---

### 🔹 2. Random Forest

- Ensemble-based model  
- Used for comparison  

---

## ⚖️ Class Imbalance Handling

- Stratified splitting  
- `class_weight='balanced'`  
- Optimized using **Weighted F1 Score**

---

## 📈 Model Evaluation

Metrics used:

- Accuracy  
- Precision  
- Recall  
- F1 Score  
- **Weighted F1 Score (Primary Metric)**  

---

### 🧠 Why Weighted F1?

- Treats all classes equally  
- Prevents bias toward majority classes  
- Crucial for detecting minority classes like *Suicidal*  

---

## 🏆 Model Comparison

| Model          | Accuracy | Macro F1 | Observation |
|---------------|---------|----------|------------|
| SVM           | ~0.77   | Best     | Balanced & stable |
| Random Forest | ~0.73   | Lower    | Weak on minority classes |

---

## 🔧 Hyperparameter Tuning

Performed using **GridSearchCV**:


param_grid = {
    'C': [0.01, 0.1, 1, 10],
    'loss': ['hinge', 'squared_hinge'],
    'max_iter': [3000, 5000]
}
✅ Best Parameters:
C = 0.1

👉 Improved generalization and reduced overfitting

---

## 🧪 Sample Prediction

Input:

I do not feel like living anymore

Output:

Prediction: Suicidal  
⚠️ Please seek immediate help  
📞 Helpline (India): 9272333922
💻 UI (Streamlit App)
Interactive text input
Real-time prediction
Color-coded outputs
Safety alerts for high-risk cases

---

## 📸 Screenshots

![Mental Health UI](images/ui.png)

---


## 🛠 Tech Stack
Python
Scikit-learn
NLTK
Pandas
Matplotlib / Seaborn
Streamlit

---

## 📁 Project Structure
src/              → core modules  
notebooks/        → experimentation  
artifacts/        → saved models  
data/             → (ignored via .gitignore)  
app.py            → Streamlit UI  

---

## ⚠️ Disclaimer

This project is not a medical diagnosis tool.
It is intended for educational purposes only.
Always consult a qualified professional for mental health support.

---

## 🚀 Future Improvements
Use transformer models (BERT)
Improve class balance
Add explainability (feature importance)
Deploy as web application

---

## 👨‍💻 Author

Samar Markande
