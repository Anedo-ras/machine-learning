# AI Tools Assignment – Task 2 & Task 3

This repository contains the implementation of **Task 2 (Classical Machine Learning with Scikit-learn)** and **Task 3 (Natural Language Processing with spaCy)** as part of the AI Tools and Frameworks Assignment.

---

## 🧠 Overview

The goal of these tasks is to demonstrate understanding and application of:
- Classical machine learning techniques using **Scikit-learn**
- Natural Language Processing (NLP) using **spaCy** and **TextBlob**
- Model evaluation and ethical reflection in AI development

---

## ⚙️ Task 2: Classical ML with Scikit-learn

### **Objective**
Use the **Iris dataset** to build and evaluate a **Decision Tree Classifier** that predicts the species of iris flowers based on their sepal and petal dimensions.

### **Steps Performed**
1. **Data Loading**  
   - Loaded the Iris dataset from Scikit-learn.
   - Converted it into a Pandas DataFrame.

2. **Data Preprocessing**
   - Checked for missing values.
   - Encoded target labels (`setosa`, `versicolor`, `virginica`).

3. **Model Training**
   - Split the dataset into training and testing sets.
   - Trained a `DecisionTreeClassifier` model.

4. **Model Evaluation**
   - Evaluated using Accuracy, Precision, and Recall.
   - Visualized the confusion matrix and decision tree.

### **Key Libraries**
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `seaborn`
- `joblib` (for saving the model)

### **Example Output**

---

## 💬 Task 3: NLP with spaCy

### **Objective**
Perform **Named Entity Recognition (NER)** and **Sentiment Analysis** on user reviews from Amazon product feedback.

### **Steps Performed**
1. **Text Data Preparation**
   - Collected sample reviews about popular tech products.

2. **Named Entity Recognition (NER)**
   - Used `spaCy` to extract product names, brands, and organizations from text.

3. **Sentiment Analysis**
   - Applied a rule-based sentiment analysis using `TextBlob`.
   - Classified each review as **Positive** or **Negative**.

4. **Results Display**
   - Printed extracted entities and sentiment scores for each review.

### **Key Libraries**
- `spacy`
- `textblob`

### **Example Output**
