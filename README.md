# Iris Flower Classification using k-NN

This project implements a Machine Learning model to classify Iris flowers into three species—**Setosa**, **Versicolor**, and **Virginica**—based on sepal and petal measurements. It utilizes the **k-Nearest Neighbors (k-NN)** algorithm, a versatile supervised learning method.

## 🚀 Project Overview
The goal of this project is to demonstrate the application of k-NN on the classic Iris dataset. The workflow involves data exploration, preprocessing, model training, and performance evaluation to achieve accurate multiclass classification.

## 🛠️ Tech Stack
* **Language:** Python
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-learn

## 📊 Dataset
The Iris dataset contains 150 records with 4 features:
1. Sepal Length (cm)
2. Sepal Width (cm)
3. Petal Length (cm)
4. Petal Width (cm)

## 🧠 Model Implementation
The k-NN algorithm classifies a data point based on how its neighbors are classified. Key steps in this implementation include:
- **Data Splitting:** Using `train_test_split` to create training and testing sets.
- **Feature Scaling:** Normalizing data to ensure distance calculations are accurate.
- **Hyperparameter Tuning:** Selecting the optimal value for `k` (number of neighbors).
- **Evaluation:** Using a **Confusion Matrix** and **Classification Report** to measure precision and recall.

## 📈 Results
The model achieved high accuracy on the test set. (Optional: Mention your specific accuracy score here, e.g., *Accuracy: 96%*).

## 📂 Project Structure
```text
├── iris_classification.ipynb  # Jupyter Notebook with code
├── requirements.txt           # Required libraries
└── README.md                  # Project description
