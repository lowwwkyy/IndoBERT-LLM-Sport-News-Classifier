# IndoBERT LLM Sport News Classifier

[![Repo](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/lowwwkyy/IndoBERT-LLM-Sport-News-Classifier)

This repository contains an end-to-end Natural Language Processing (NLP) project that automates the categorization of Indonesian sports news. Due to the exponential growth of online news, manual tagging is highly inefficient. This project solves that by building an automated classification system capable of categorizing sports news into five specific classes using a pre-trained Large Language Model (LLM).

## 📌 Project Overview

Since no pre-existing dataset was available, this project starts from scratch with data collection via web scraping, followed by text preprocessing, and ultimately model training. 

The core of this research is a comparative experiment between two architectural approaches using **IndoBERT**:
1. **1-Stage Model:** Direct classification into 5 category labels.
2. **2-Stage Model (Pipeline):** A hierarchical approach starting with binary classification (Football vs. Non-Football), followed by league-specific classification.

### Target Categories
* Liga Inggris (English Premier League)
* Liga Spanyol (La Liga)
* Liga Italia (Serie A)
* Liga Indonesia (Liga 1)
* Non-Sepakbola (Other Sports: MotoGP, F1, Badminton, Basketball, Volleyball)

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.12
* **Data Collection:** `duckduckgo-search` (ddgs), `newspaper3k`
* **Data Manipulation:** `pandas`
* **Text Preprocessing:** `Sastrawi` (Indonesian Stemming & Stopword Removal), `re` (Regex)
* **Modeling:** `simpletransformers`, `scikit-learn`
* **Pre-trained Model:** `indobenchmark/indobert-base-p1`

---

## 🚀 Workflow Methodology

### 1. Web Scraping
Collected over 240+ articles from credible Indonesian media outlets (e.g., Detik, Liputan6, Bola, Kompas, Antaranews). The script uses DuckDuckGo Search to query specific keywords and `newspaper3k` to parse the article text, filtering explicitly for Indonesian domains and language.

### 2. Text Preprocessing
Raw text data undergoes rigorous cleaning to ensure high-quality input for the LLM:
* Removal of URLs, emails, domains, numbers, and special characters.
* Lowercasing and whitespace normalization.
* **Stopword Removal & Stemming** tailored for the Indonesian language using the Sastrawi library.

### 3. Model Building & Training
The dataset was split into 80% training and 20% testing using stratified sampling. Two architectures were trained and evaluated:
* **Model 1 (1-Stage):** A flat classifier predicting all 5 classes simultaneously.
* **Model 2 (2-Stage):** * *Stage 1:* A binary classifier distinguishing between Football and Non-Football news.
    * *Stage 2:* A 4-class classifier predicting the specific football league, trained exclusively on football-related text.

---

## 📊 Results & Comparison

Both models were evaluated based on Accuracy, Precision, Recall, and F1-Score.

| Model                             | Accuracy | Precision | Recall  | F1 Score | Loss   |
| :-------------------------------- | :------- | :-------- | :------ | :------- | :----- |
| **Model 1 (1-Stage Full)** | 95.92%   | 97.14%    | 95.28%  | 95.95%   | 0.2481 |
| **Model 2 - Stage 1 (Bola vs Non)**| 100.00% | 100.00%   | 100.00% | 100.00%  | 0.0178 |
| **Model 2 - Stage 2 (Liga Spesifik)**| 97.37%| 98.08%    | 96.88%  | 97.33%   | 0.1826 |

### 🏆 Conclusion
The **2-Stage Model** proved to be the superior architecture for this hierarchical data:
* **Higher Accuracy & F1-Score:** Splitting the task allowed the Stage 2 model to focus purely on league-specific features (like club and player names) without noise from other sports' vocabularies.
* **Zero Error Propagation:** The 100% accuracy in Stage 1 proves that the lexical structure of football news is highly distinct from other sports in Indonesian media, acting as a perfect filter.
* **Higher Confidence:** The 2-Stage approach yielded a lower evaluation loss (0.1826 vs 0.2481), indicating greater confidence in its predictions.

---

## 💻 How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/lowwwkyy/IndoBERT-LLM-Sport-News-Classifier.git](https://github.com/lowwwkyy/IndoBERT-LLM-Sport-News-Classifier.git)
   cd IndoBERT-LLM-Sport-News-Classifier
