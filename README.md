# Email-Phishing-Detection-SPM401

# Phishing Email Detection using fastText and Machine Learning

## 📌 Introduction
This project focuses on detecting phishing emails using Natural Language Processing (NLP) and classical Machine Learning (ML) models.  
We apply **fastText embeddings** and several ML classifiers (Naive Bayes, Logistic Regression, SVM, XGBoost) to evaluate performance on **Vietnamese and bilingual (Vietnamese-English) datasets**, with support from OSINT-driven features.  

The project is part of an academic research study in **Information Security**, aiming to explore multilingual phishing detection and the role of OSINT in improving accuracy.

---

## 📂 Repository Structure
phishing-detection/
│

├── data/ # Raw and preprocessed datasets

├── notebooks/ # Jupyter notebooks for experiments

├── src/ # Core ML training and evaluation scripts

├── reports/ # Evaluation results, figures, and charts

├── docs/ # Reference papers and project documentation

│

├── README.md # Project overview

├── requirements.txt # Python dependencies

└── .gitignore # Files excluded from Git

yaml
Copy code

---

## ⚙️ Setup Instructions

### 1. Clone the repository
```
git clone <repo_link>
cd phishing-detection
```
### 2. Create and activate virtual environment (using conda)

```
conda create -n phishing_env python=3.10
conda activate phishing_env
```
### 3. Install dependencies
```
pip install -r requirements.txt
```
### 🚀 Quick Start
Run a simple baseline experiment:

```
python src/baseline_logreg.py
```
Expected output: model trains on a dummy dataset and prints accuracy/precision/recall/F1.

📊 Planned Models
- Naive Bayes

- Logistic Regression

- Support Vector Machine (SVM)

- XGBoost

🧾 References
- [Classification of Phishing Email Using Word Embedding and Machine Learning Techniques](https://www.semanticscholar.org/paper/Classification-of-Phishing-Email-Using-Word-and-Somesha-Pais/50b53e4b3e1c387f180c2d2e24a644ae2f19b38a)

- [Phishing Email Detection Using NLP Techniques](https://www.sciencedirect.com/science/article/pii/S1877050921011741?utm_source=chatgpt.com)


yaml
Copy code

---

## 📄 requirements.txt

```txt
# Core
numpy
pandas
scikit-learn
xgboost
fasttext

# NLP
nltk
regex

# Visualization
matplotlib
seaborn

# Jupyter
notebook
