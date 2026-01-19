# 📧 Email / SMS Spam Classification System

An end-to-end **NLP-based machine learning application** that automatically classifies emails and SMS messages as **Spam** or **Not Spam**. The system focuses on text preprocessing, feature extraction using TF-IDF, and efficient classification using machine learning models.
<img width="986" height="459" alt="image" src="https://github.com/user-attachments/assets/fd275055-1670-4b4e-b837-acade0d54b74" />

---

## 🚀 Features

* Classifies messages into **Spam** or **Ham (Not Spam)**
* Complete NLP pipeline: data cleaning → preprocessing → vectorization → prediction
* Uses **TF-IDF** for text feature extraction
* High-precision machine learning model for spam detection
* Interactive **Streamlit web application** for real-time prediction

---

## 🛠️ Technologies Used

* **Python**
* **Natural Language Processing (NLP)**
* **Scikit-learn**
* **Pandas & NumPy**
* **NLTK**
* **Streamlit**

---

## 📂 Project Structure

```
├── spam.csv                 # Dataset
├── model.pkl                # Trained ML model
├── vectorizer.pkl           # TF-IDF vectorizer
├── app.py                   # Streamlit application
├── spam_classifier.ipynb    # Jupyter Notebook (training & analysis)
├── requirements.txt         # Project dependencies
└── README.md                # Project documentation
```

---

## 🧠 Model Pipeline

1. **Data Cleaning** – Removed duplicates and unnecessary columns
2. **Text Preprocessing**

   * Lowercasing
   * Tokenization
   * Removing stopwords & punctuation
   * Stemming
3. **Feature Extraction** – TF-IDF Vectorization
4. **Model Training** – Naive Bayes classifier
5. **Evaluation** – Accuracy, Precision, Confusion Matrix

---

## 📊 Model Performance

* Achieved **~98% accuracy** on test data
* High precision to minimize false spam detection
* Evaluated using confusion matrix and precision score

---

## 🖥️ How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Abhishek10075/EmailSpamClassifier.git
cd Email-Spam-Classifier
```

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 3️⃣ Run Streamlit App

```bash
streamlit run app.py
```

---

## 📸 Sample Output

* User enters email or SMS text
* Model predicts:

  * **Spam** or **Not Spam**

---

## 📌 Use Case

* Email filtering systems
* SMS spam detection
* Message security applications
* NLP-based text classification projects

---

## ⚠️ Disclaimer

This project is intended for **educational purposes only** and should not be used as a production-level security system.

---

## 👤 Author

**Abhishek Nishad**

If you find this project useful, ⭐ star the repository on GitHub!
