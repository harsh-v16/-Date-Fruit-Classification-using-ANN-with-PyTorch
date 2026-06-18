<div align="center">

# 🌴 Date Fruit Classifier — ANN Classification with PyTorch

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge\&logo=python\&logoColor=white)](https://python.org)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?style=for-the-badge\&logo=pytorch\&logoColor=white)](https://pytorch.org)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge\&logo=scikit-learn\&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)](https://jupyter.org)
[![Dataset](https://img.shields.io/badge/Dataset-Date%20Fruit-blue?style=for-the-badge)](#)

> A Deep Learning classification project that uses an Artificial Neural Network (ANN) built with PyTorch to classify different varieties of date fruits based on their physical and image-derived characteristics.

</div>

---

# 🎯 Project Overview

This project demonstrates how to build a Multi-Class Classification model using Artificial Neural Networks (ANNs) in PyTorch.

The model learns patterns from 34 fruit characteristics and predicts the correct date fruit variety among 7 different classes, achieving **93.89% test accuracy** on unseen data.

The project covers the complete machine learning workflow from preprocessing to model evaluation.

---

# 📌 Problem Statement

Date fruits have different physical and morphological properties.

Identifying the correct variety manually can be difficult and time-consuming.

This project uses Deep Learning techniques to automatically classify date fruits based on their measured characteristics.

---

# 📊 Dataset Information

The Date Fruit Dataset contains 34 numerical features extracted from images and physical measurements of fruits.

## Input Features

* Area
* Perimeter
* Major Axis Length
* Minor Axis Length
* Eccentricity
* Convex Area
* Solidity
* Roundness
* Aspect Ratio
* And many more...

## Target Variable

| Column | Description        |
| ------ | ------------------ |
| Class  | Date Fruit Variety |

## Date Fruit Classes

* BERHI
* DEGLET
* DOKOL
* IRAQI
* ROTANA
* SAFAWI
* SOGAY

**Total Classes: 7**

---

# 🚀 Features

* Multi-Class Classification using ANN
* Deep Learning Implementation with PyTorch
* Label Encoding
* Feature Scaling using StandardScaler
* Batch Training using DataLoader
* CrossEntropyLoss for Classification
* Accuracy Evaluation
* Complete Deep Learning Workflow

---

# 🧠 Deep Learning Pipeline

## Data Preprocessing

* Load dataset using Pandas
* Separate features and labels
* Apply Label Encoding
* Train-Test Split
* StandardScaler normalization
* Convert data into PyTorch tensors

## Model Training

* Create TensorDataset
* Create DataLoader
* Forward Propagation
* Backpropagation
* Parameter Optimization using Adam Optimizer

---

# 🏗️ Neural Network Architecture

```text
Input Layer (34 Features)

        ↓

Hidden Layer 1 (64 Neurons + ReLU)

        ↓

Hidden Layer 2 (64 Neurons + ReLU)

        ↓

Output Layer (7 Classes)
```

---

# ⚙️ Training Configuration

| Parameter     | Value            |
| ------------- | ---------------- |
| Framework     | PyTorch          |
| Optimizer     | Adam             |
| Loss Function | CrossEntropyLoss |
| Epochs        | 100              |
| Batch Size    | 32               |
| Classes       | 7                |

---

# 📈 Model Results

| Metric            | Score      |
| ----------------- | ---------- |
| Accuracy          | **93.89%** |
| Number of Classes | 7          |
| Input Features    | 34         |
| Epochs            | 100        |

The Artificial Neural Network successfully learned patterns from the Date Fruit dataset and achieved an impressive **93.89% classification accuracy** on unseen test data.

The model demonstrates strong predictive performance in distinguishing between seven different varieties of date fruits using morphological and image-derived characteristics.

---

# 📂 Project Structure

```text
Date-Fruit-Classification-using-ANN-with-PyTorch/
│
├── ANN_Classification.ipynb      # Complete ANN Classification notebook
├── DateFruit_Dataset.csv         # Dataset
├── requirements.txt             # Project dependencies
└── README.md                    # Project documentation
```

---

# 🖥️ Run Locally

### 1. Clone the Repository

```bash
git clone https://github.com/harsh-v16/-Date-Fruit-Classification-using-ANN-with-PyTorch.git

cd -Date-Fruit-Classification-using-ANN-with-PyTorch
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook ANN_Classification.ipynb
```

---

# 📦 Dependencies

| Package      | Purpose                    |
| ------------ | -------------------------- |
| PyTorch      | Neural Network Development |
| Pandas       | Data Analysis              |
| NumPy        | Numerical Computing        |
| Scikit-Learn | Data Preprocessing         |
| Jupyter      | Notebook Environment       |

---

# 🛠️ Tech Stack

| Tool             | Purpose                    |
| ---------------- | -------------------------- |
| Python           | Programming Language       |
| PyTorch          | Deep Learning Framework    |
| Pandas           | Data Analysis              |
| NumPy            | Numerical Computing        |
| Scikit-Learn     | Machine Learning Utilities |
| Jupyter Notebook | Development Environment    |
| GitHub           | Version Control            |

---

# 📚 Learning Outcomes

Through this project, I learned:

* Building Multi-Class Neural Networks
* Classification using PyTorch
* Label Encoding Techniques
* Feature Scaling using StandardScaler
* Working with TensorDataset and DataLoader
* Training Deep Learning Models
* Using CrossEntropyLoss
* Evaluating Classification Models using Accuracy Score

---

# 🔮 Future Improvements

* Hyperparameter Tuning
* Early Stopping
* Dropout Layers
* Confusion Matrix Visualization
* Streamlit Deployment
* Model Explainability with SHAP

---

# 👤 Author

<div align="center">

**Harsh Chaudhary**

Computer Engineering Student | Machine Learning & Deep Learning Enthusiast

[![GitHub](https://img.shields.io/badge/GitHub-harsh--v16-181717?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/harsh-v16)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Harsh%20Chaudhary-0077B5?style=for-the-badge\&logo=linkedin\&logoColor=white)](https://www.linkedin.com/in/harsh-chaudhary-6ba5b8395/)

</div>

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
