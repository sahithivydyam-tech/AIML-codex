# AIML-codex
# Task A: Cats vs Dogs Image Classification

Overview

This project implements a binary image classification system to distinguish between cats and dogs using Deep Learning.

Two approaches are implemented and compared:

1. Custom Convolutional Neural Network (CNN)
2. Transfer Learning using MobileNetV2

The objective is to train both models, evaluate their performance and compare their classification results.

 Dataset

The Cats and Dogs dataset is used for this project.

- **Training dataset:** 2,000 images
- **Training split:** 1,600 images
- **Validation split:** 400 images
- **Test dataset:** 1,000 images
- **Image size:** 160 × 160 pixels
- **Classes:** Cats and Dogs

The training dataset is divided into training and validation subsets using an 80:20 split.

 Models Implemented

 1. Custom CNN

A Convolutional Neural Network is developed from scratch using TensorFlow and Keras.

The architecture consists of:

- Three convolutional layers
- Three max-pooling layers
- Flatten layer
- Dense layer with ReLU activation
- Dropout layer
- Sigmoid output layer

The model is trained using the Adam optimizer and binary cross-entropy loss.

2. MobileNetV2 Transfer Learning

MobileNetV2, a pre-trained model with ImageNet weights, is used for transfer learning.

The pre-trained base model is frozen, and additional classification layers are added for cats and dogs classification.

Image preprocessing and random horizontal flipping are also applied.

Evaluation Metrics

Both models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Training and validation accuracy and loss graphs are also generated.

 Results

| Model | Test Accuracy |
|---|---:|
| Custom CNN | 66.00% |
| MobileNetV2 | 98.10% |

MobileNetV2 performs better than the custom CNN on the test dataset.

Files

- `Task_A_Cats_Dogs.ipynb` – Complete implementation, training, evaluation and visualizations.
- `predictions.csv` – Actual labels, predicted labels and prediction probabilities for both models.

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Pandas
- Google Colab

Conclusion
The project demonstrates the implementation of image classification using a custom CNN and transfer learning.

The results show that MobileNetV2 achieves higher test accuracy than the CNN trained from scratch for this dataset.

