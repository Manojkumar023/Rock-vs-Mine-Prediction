# Sonar Rock vs Mine Classification

This project uses a **Logistic Regression** model to classify sonar signals as either **R (Rock)** or **M (Mine)** based on frequency-based features. It demonstrates data preprocessing, model training, and prediction in a simple supervised machine learning workflow using **Python** and **scikit-learn**.

---

## 📘 Project Overview

Sonar signals bounced off different surfaces (metal cylinders or rocks) produce distinct patterns. This project aims to identify whether a sonar return indicates a **mine (M)** or a **rock (R)** using logistic regression.

---

## 🚀 Features

- Data loading and preprocessing with **pandas**  
- Splitting dataset into training and test sets  
- Training a **Logistic Regression** model  
- Evaluating model performance using **accuracy score**  
- Making predictions for new sonar input data  

---

## 📂 Dataset

The dataset used is **Sonar Data** (available from the UCI Machine Learning Repository).  
It consists of **208 samples** with **60 numeric attributes** corresponding to the energy within a particular frequency band, followed by a label (`M` for Mine, `R` for Rock).

Place the dataset file as:



---

## 🧰 Libraries Used

- `numpy`  
- `pandas`  
- `scikit-learn`  

Install dependencies using:

