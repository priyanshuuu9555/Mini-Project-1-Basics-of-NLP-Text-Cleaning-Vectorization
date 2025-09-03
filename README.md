
---

## 🎯 Objectives  
- Preprocess review text (lowercasing, cleaning, stopword removal, stemming)  
- Convert text into numerical vectors (BoW, TF-IDF, N-Grams)  
- Train ML models (Random Forest, Multinomial Naive Bayes)  
- Evaluate using accuracy, F1-score, confusion matrix, classification report  

---

## 📊 Dataset  
**File:** `Product_Reviews.csv`  

**Columns:**  
- **Product ID** → Unique identifier  
- **Product Review** → Customer feedback text  
- **Sentiment** → POSITIVE / NEGATIVE / NEUTRAL  

---

## 🛠️ Technologies & Libraries  
- **Language:** Python  
- **Libraries:**  
  - `pandas`, `numpy` → Data handling  
  - `nltk` → Text preprocessing (stopwords, stemming)  
  - `scikit-learn` → Vectorization & ML models  
  - `matplotlib`, `seaborn` → Visualization  

---

## 🚀 How to Run  

### ▶️ Run in Google Colab  
Click the badge below to open and run the notebook directly in Colab:  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/priyanshuuu9555/Mini-Project-1-Basics-of-NLP-Text-Cleaning-Vectorization/blob/main/miniproject1.ipynb)

---

📈 Results

Best Model: Naive Bayes with Bag of Words

Accuracy: ~82%

Macro F1-Score: ~0.56

Positive sentiment → classified well

Neutral & Negative → more challenging to classify
