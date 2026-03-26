# AI-Powered Resume Ranking System (Hybrid NLP)

An intelligent resume screening system that ranks candidates based on a given job description using a **hybrid NLP approach combining TF-IDF and transformer-based semantic embeddings**.

---

## Overview

Recruiters often receive hundreds of resumes for a single role. Manually screening them is time-consuming and inconsistent.

This project solves that problem by:

* Automatically analyzing resumes
* Comparing them with job descriptions
* Ranking candidates based on relevance

It combines **keyword matching (TF-IDF)** and **contextual understanding (BERT embeddings)** to achieve high accuracy and robustness.

---

## Key Features

* 🔹 Hybrid ranking system (TF-IDF + Semantic Embeddings)
* 🔹 Top-K accuracy evaluation (Top-1, Top-3, Top-5)
* 🔹 Explainable AI (matched vs missing skills)
* 🔹 Failure case analysis for model limitations
* 🔹 Real-world dataset (PDF resume parsing)
* 🔹 Multiple evaluation metrics (Accuracy, Precision, Recall, F1-score)

---

## Approach

### 1. Data Processing

* Extract text from PDF resumes
* Clean and preprocess text (lowercase, remove noise, stopwords)

### 2. Feature Engineering

* **TF-IDF Vectorization** → captures keyword similarity
* **Sentence Transformers (MiniLM)** → captures semantic similarity

### 3. Scoring Mechanism

* Compute cosine similarity for both methods
* Combine using hybrid scoring:

Final Score = 0.4 × TF-IDF + 0.6 × Semantic Similarity

### 4. Ranking

* Resumes are sorted based on final hybrid score

---

## Evaluation Metrics

### 🔹 Classification Metrics (XGBoost Benchmark)

* Accuracy: **0.92**
* Precision: **0.93**
* Recall: **0.92**
* F1 Score: **0.92**

### 🔹 Ranking Metrics

* Top-1 Accuracy: **91%**
* Top-3 Accuracy: **100%**
* Top-5 Accuracy: **100%**

---

## Model Comparison

| Model    | Performance                              |
| -------- | ---------------------------------------- |
| TF-IDF   | Weak for synonyms, keyword-based         |
| Semantic | Better contextual understanding          |
| Hybrid   | **Best performance (balanced approach)** |

---

## Analysis & Observations

* TF-IDF fails when synonyms or different phrasing are used
* Semantic model captures meaning but may ignore exact keywords
* Hybrid model combines both strengths and performs best

---

## Failure Case Analysis

* Some resumes ranked high due to keyword overlap
* Example: Frontend developer resume ranked for ML role
* Shows limitation of keyword-based approaches

---

## Conclusion

The hybrid approach significantly improves resume ranking performance by combining lexical and semantic similarity.

It achieves high Top-K accuracy and demonstrates robustness against:

* Keyword stuffing
* Vocabulary mismatch
* Contextual variations

This system can be effectively used in **Applicant Tracking Systems (ATS)** to automate and enhance resume screening.

---

## Tech Stack

* Python
* NumPy, Pandas
* Scikit-learn
* NLTK
* Sentence Transformers
* XGBoost
* Matplotlib / Seaborn

---

## Project Structure

```
AI-Resume-Ranking-System/
│
├── AI_Resume_Ranking_System.ipynb
├── requirements.txt
└── README.md
```

---

## ▶ How to Run

1. Clone the repository:

```
git clone https://github.com/seratul03/AI-Resume-Ranking-System.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
jupyter notebook
```

---

## Notes

* Models are trained dynamically within the notebook
* No pre-trained model files are stored to keep the repository lightweight

---

## Resume Highlight

Built a hybrid NLP-based resume ranking system using TF-IDF and transformer embeddings, achieving **91% Top-1 and 100% Top-3 accuracy**, with explainable scoring and real-world dataset evaluation.

---

## If You Like This Project

Give it a ⭐ on GitHub and feel free to contribute!
