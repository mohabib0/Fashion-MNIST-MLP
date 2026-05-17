# Fashion-MNIST Classification using MLP Neural Network

## Project Description

This project implements a Multilayer Perceptron (MLP) Neural Network for image classification using the Fashion-MNIST dataset.

The model is built using TensorFlow and Keras and trained to classify fashion product images into 10 different categories such as shirts, shoes, bags, and dresses.

The project includes:
- Data preprocessing
- Building and training an MLP model
- Model evaluation
- Performance visualization
- Two different experiments for comparison

---

# Dataset

Dataset Used: Fashion-MNIST

Official Dataset Link:
https://github.com/zalandoresearch/fashion-mnist

The dataset contains:
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 grayscale images
- 10 classes

---

# Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

---

# Data Preprocessing

The following preprocessing steps were applied:

1. Normalization
- Pixel values were scaled from 0-255 to 0-1

2. One Hot Encoding
- Labels were converted into categorical vectors.

3. Train / Validation Split
- 80% Training
- 20% Validation

---

# Model Architecture

| Layer | Details |
|---|---|
| Flatten | Converts 28×28 image into 784 vector |
| Dense | 128 neurons + ReLU |
| Dropout | 0.2 |
| Dense | 64 neurons + ReLU |
| Output Layer | 10 neurons + Softmax |

---

# First Experiment

## Configuration
- Activation Function: ReLU
- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Epochs: 15
- Batch Size: 32

## Results
- Test Accuracy: ~89%
- Test Loss: ~0.30

---

# Second Experiment

## Configuration
- Activation Function: Sigmoid
- Increased number of neurons

## Results
- Test Accuracy: ~84%
- Test Loss: ~0.45

---

# Comparison Table

| Experiment | Activation Function | Accuracy | Loss |
|---|---|---|---|
| Experiment 1 | ReLU | 89% | 0.30 |
| Experiment 2 | Sigmoid | 84% | 0.45 |

---

# Visualization

The project includes:
- Training vs Validation Loss Curve
- Training vs Validation Accuracy Curve

---

# Regularization Technique

Dropout was used to reduce overfitting and improve generalization.

---

# How to Run the Project

1. Open the notebook using Google Colab
2. Run all cells in order
3. The Fashion-MNIST dataset will download automatically
4. The model will begin training
5. Evaluation results and graphs will be displayed automatically

---

# Project Structure

Fashion-MNIST-MLP/
│
├── Fashion_MNIST_Project.ipynb
├── README.md
├── loss_curve.png
├── accuracy_curve.png
└── saved_model.h5

---

# Author

Neural Networks Course Project  
Fashion-MNIST Classification using MLP Neural Network
