# ✍️ Handwritten Digit Recognition (ML Project)

## 📌 Project Overview
This project focuses on recognizing handwritten digits using Machine Learning.  
The model is trained on image data to classify digits from **0 to 9**.

---

## 🎯 Objective
- Load dataset using KaggleHub
- Perform data preprocessing
- Visualize digit images
- Train machine learning models
- Evaluate model performance
- Predict handwritten digits

---

## 📂 Dataset

The dataset is directly loaded from Kaggle using `kagglehub`.

```python
import kagglehub

# Download dataset
path = kagglehub.dataset_download("oddrationale/mnist-in-csv")

print("Dataset path:", path)
