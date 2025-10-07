# 🧠 Handwritten Digit Recognition using Machine Learning

This project demonstrates how to recognize handwritten digits (0–9) using **Logistic Regression** and a **Neural Network (MLP)** with the popular **MNIST** and **Digits** datasets. It covers data preprocessing, model training, evaluation, and visualization — making it an excellent starting point for anyone learning **machine learning** and **neural networks** in Python.

---

## 📚 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Requirements](#requirements)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Example Output](#example-output)
- [Visualizations](#visualizations)
- [Author](#author)

---

## 🔍 Overview

This project includes two main parts:

1. **Logistic Regression Model** trained on the **MNIST** dataset using data fetched from OpenML.
2. **Multi-Layer Perceptron (Neural Network)** model trained on scikit-learn’s built-in **Digits dataset**.

Both models perform digit classification and provide visual and quantitative performance metrics.

---

## 🚀 Features

- Load and preprocess MNIST & Digits datasets
- Train and evaluate **Logistic Regression** and **Neural Network (MLP)** models
- Generate and save visualizations for sample digits, confusion matrices, and predictions
- Report performance using accuracy and classification metrics

---

## 🧰 Requirements

Install the dependencies using pip:

```bash
pip install scikit-learn matplotlib seaborn numpy
```

---

## 📁 Project Structure

```
main.py              # Main script for digit recognition
README.md            # Project documentation
sample_digits.png    # Visualization of sample digits
confusion_matrix.png # Confusion matrix visualization
predictions.png      # True vs predicted digits visualization
```

---

## ⚙️ How It Works

### 1. Logistic Regression (MNIST Dataset)
- Fetches MNIST data from OpenML
- Normalizes pixel values (0–1)
- Splits into training (80%) and testing (20%) sets
- Trains a logistic regression classifier
- Displays test accuracy and predicted vs actual digits

### 2. Neural Network (Digits Dataset)
- Loads scikit-learn’s built-in **digits dataset**
- Scales data using `StandardScaler`
- Trains a **Multi-Layer Perceptron (MLP)** classifier with ReLU activation
- Evaluates using accuracy, classification report, and confusion matrix
- Saves visualization images to disk

---

## ▶️ Usage

Run the project with:

```bash
python main.py
```

You’ll see the model’s performance printed in the console and images generated in your project directory.

---

## 📊 Example Output

```
Machine Learning Project: Digit Recognition
=== Step 1: Loading Digit Dataset ===
Total number of samples: 1797
Image shape: (8, 8)
Number of classes: 10
=== Step 4: Training Neural Network ===
Model Accuracy: 97.64%
```

---

## 📸 Visualizations

| Visualization | Description |
|----------------|--------------|
| **sample_digits.png** | Shows sample digits from the dataset |
| **confusion_matrix.png** | Displays model performance across all classes |
| **predictions.png** | Shows true vs predicted digits |

---

## ✍️ Author

**Isra Arbab**  
Machine Learning Enthusiast | Python Developer

---

⭐ *If you found this project useful, consider starring the repository!*

