# 🧠 Neural Network From Scratch

A complete implementation of a multi-layer neural network built entirely from scratch using NumPy, without relying on deep learning frameworks such as PyTorch or TensorFlow.

---

## 📌 Project Overview

This project focuses on understanding the internal mechanics of neural networks by implementing all core components manually. It demonstrates how models learn through forward propagation, backpropagation, and gradient-based optimization.

The network is trained on an image classification task (MNIST-style dataset), showing how raw numerical operations can be used to build intelligent systems.

---

## 🚀 Features

- Fully connected neural network (multi-layer)
- Forward propagation implemented from scratch
- Backpropagation using chain rule (manual gradients)
- Gradient descent optimization
- ReLU activation for hidden layers
- Softmax activation for output layer
- Cross-entropy loss function
- Vectorized implementation using NumPy

---

## 🏗️ Model Architecture

- Input Layer: 784 neurons (28x28 images)
- Hidden Layer 1: 16 neurons (ReLU)
- Hidden Layer 2: 10 neurons (ReLU)
- Output Layer: 10 neurons (Softmax)
 ---

 
---

## ⚙️ How It Works

### 1. Data Preprocessing
- Load dataset from CSV files
- Normalize pixel values to range [0, 1]
- Separate features and labels

### 2. Initialization
- Weights initialized using He initialization
- Biases initialized to zeros

### 3. Forward Propagation
- Linear transformation: `Z = W.X + b`
- Activation:
  - ReLU for hidden layers
  - Softmax for output layer

### 4. Loss Function
- Cross-entropy loss to measure prediction error

### 5. Backpropagation
- Compute gradients using chain rule
- Propagate errors backward through layers

### 6. Optimization
- Update parameters using gradient descent

---

## 🔄 Training

- Optimizer: Gradient Descent  
- Learning Rate: 0.1  
- Epochs: 1500  

---

## 📊 Evaluation

- Predictions made using `argmax` on output probabilities
- Model tested on unseen data
- Visualization of predictions supported
---

## 💡 Why This Project?

Understanding how neural networks work internally is crucial for any Machine Learning Engineer. This project focuses on the mathematical foundations and core mechanics behind modern deep learning systems.

---
