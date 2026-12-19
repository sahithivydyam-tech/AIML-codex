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

# Task B: MNIST Unsupervised Learning

Overview
This project explores unsupervised learning using the MNIST handwritten digit dataset. K-Means clustering is used to group similar handwritten digit images without using their labels during training.

Dataset
- Dataset: MNIST Handwritten Digits
- Total training images available: 60,000
- Images used for clustering: 10,000
- Image dimensions: 28 × 28 pixels
- Number of digit categories: 10 (0–9)

Algorithms and Techniques

 1. K-Means Clustering
Used to group handwritten digit images into 10 clusters based on similarities in their pixel values.

 2. Principal Component Analysis (PCA)
Reduced the dimensionality of the image data from 784 features to 2 components for visualization.

 3. t-SNE
Used to visualize the clustering results in two dimensions while preserving local similarities between data points.

 4. Cluster Centres
Visualized the centroids of the 10 clusters as 28 × 28 images.

 Evaluation Metrics

- **Adjusted Rand Index (ARI):** Measures agreement between predicted clusters and actual digit labels.
- **Normalized Mutual Information (NMI):** Measures the shared information between clustering assignments and actual labels.

Actual labels were used only for evaluation, not for training the clustering algorithm.

 Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

 Conclusion
This project demonstrates how unsupervised learning can group handwritten digit images using K-Means clustering. PCA and t-SNE help visualize the resulting clusters, while ARI and NMI measure their agreement with the actual digit labels.
