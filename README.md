# 🐱🐶 Cats vs Dogs — Fine-tuned MobileNetV2

An image classifier built with **transfer learning**: a MobileNetV2 network pre-trained on ImageNet is fine-tuned to tell cats from dogs, then evaluated on a **completely new, unseen dataset** to check how well it generalises.

[![Kaggle](https://img.shields.io/badge/Kaggle-View%20notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/wafaaelhusseini/ft-mobilenetv2-cats-vs-dogs-on-new-data)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

## 📂 Data
[Cats and Dogs Image Classification](https://www.kaggle.com/datasets/samuelcortinhas/cats-and-dogs-image-classification)

## 🔍 What's inside
- Load and preprocess images (resizing, normalisation, augmentation)
- Fine-tune a pre-trained MobileNetV2 backbone (TensorFlow / Keras)
- Evaluate on an unseen dataset with a classification report and confusion matrix

## 📊 Results
- **Accuracy on unseen data: ~94.8%**
- **F1-score: 0.95** for both classes

## 🛠️ Tech stack
Python · TensorFlow / Keras · scikit-learn · NumPy · Pandas · Matplotlib

## 🚀 Run it
Open `cats_vs_dogs_mobilenetv2.ipynb` here on GitHub, or run it with the data directly on [Kaggle](https://www.kaggle.com/code/wafaaelhusseini/ft-mobilenetv2-cats-vs-dogs-on-new-data) (charts and full outputs are there).

## 👥 Authors
Kaggle team notebook, originally published by [@wafaaelhusseini](https://www.kaggle.com/wafaaelhusseini) with **Umair Ali Liaqat** as collaborator. · [Kaggle](https://www.kaggle.com/umairaliliaqat) · [LinkedIn](https://www.linkedin.com/in/umair-ali-498453156/)
