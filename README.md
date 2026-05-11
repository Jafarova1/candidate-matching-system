![Python](https://img.shields.io/badge/Python-3.11-blue)
![ML](https://img.shields.io/badge/Machine%20Learning-TF--IDF-green)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

# 🤖 AI Candidate Matching System

## 📌 Overview

This project implements an intelligent candidate-job matching system using Natural Language Processing (NLP).

The goal is to recommend the **Top 5 job offers** for each candidate based on their profile and job descriptions.

---

## ⚙️ How It Works

1. Combine candidate and job data into text format
2. Apply **TF-IDF vectorization**
3. Compute **cosine similarity**
4. Rank top 5 job offers per candidate

---

## 🧠 Core Idea

We treat both:

- Candidate profiles
- Job descriptions

as text data and measure similarity between them.

---

## 📊 Output Format

| CANDIDATE_ID | RANK | OFFER_ID  |
| ------------ | ---- | --------- |
| 22755        | 1    | 163_10684 |

Each candidate gets up to 5 ranked job matches.

---

## 🛠️ Tech Stack

- Python
- Pandas
- Scikit-learn (TF-IDF + Cosine Similarity)

---

## 🚀 Run Locally

```bash
pip install -r requirements.txt
```

Then run the notebook.

---

## 📈 Future Improvements

- Use **BERT embeddings**
- Integrate **vector database (FAISS)**
- Add real-time API
- Improve ranking logic

---

## 🎯 Use Case

This system can be used in:

- Recruitment platforms
- HR automation systems
- Job recommendation engines

---
