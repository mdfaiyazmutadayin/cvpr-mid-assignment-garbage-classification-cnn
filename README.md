# Dataset link: https://www.kaggle.com/datasets/namanjain001/garbage-classification-dataset?resource=download
# Garbage Classification using CNN (PyTorch)

This repository contains a Convolutional Neural Network (CNN) project for **garbage (waste) image classification**, implemented in **PyTorch**. The goal is to build a reliable image classifier that can recognize different categories of garbage from photos, supporting automated waste sorting and recycling workflows.

## Project Highlights
- **CNN-based image classification** using PyTorch
- **Data augmentation** to improve generalization (e.g., random flips/rotations, scaling, normalization)
- **Batch Normalization** for stable training and faster convergence
- **Dropout regularization** to reduce overfitting
- Strong evaluation using:
  - **Confusion Matrix**
  - **Classification Report** (Precision, Recall, F1-score)

## Workflow Overview
1. **Data Loading & Preprocessing**  
   Images are loaded into training/validation (and optionally test) splits. Preprocessing and normalization are applied to ensure consistent input format. Augmentation is used during training to expose the model to diverse variations of the same class, improving robustness.

2. **Model Architecture**  
   A CNN is built with multiple convolution + activation layers to learn spatial features from images. **Batch normalization** is used to stabilize intermediate activations, while **dropout** helps prevent the network from memorizing the training set.

3. **Training**  
   The notebook includes the training loop, loss monitoring, and model optimization using standard PyTorch practices. Hyperparameters such as learning rate, batch size, number of epochs, and dropout rate can be adjusted to experiment with performance.

4. **Evaluation**  
   After training, predictions are compared with ground-truth labels. Performance is summarized through a **confusion matrix** and a **classification report** to identify class-wise strengths and weaknesses.

