# CIFAR-10 Classification: ANN vs CNN vs Hybrid Models

## Overview
This project compares three neural network architectures for image classification on the CIFAR-10 dataset:

- Artificial Neural Network (ANN)
- Convolutional Neural Network (CNN)
- Hybrid CNN + ANN model

The objective is to evaluate how architecture choice impacts performance on a standard image classification benchmark.

---

## Dataset
- CIFAR-10 (10 classes of images)
- 60,000 images (50k training, 10k testing)

---

## Models Implemented

### 1. Artificial Neural Network (ANN)
- Fully connected layers
- No spatial feature extraction
- Serves as a baseline

### 2. Convolutional Neural Network (CNN)
- Convolution + pooling layers
- Learns spatial features
- Significantly better performance

### 3. Hybrid Model
- CNN feature extractor
- ANN classifier head
- Combines representation + classification

---

## Results

| Model   | Accuracy |
|--------|---------|
| ANN    | ~58%    |
| CNN    | ~88%    |
| Hybrid | ~85%    |

---

## Key Insights
- CNN significantly outperforms ANN for image tasks  
- Feature extraction is critical for visual data  
- Hybrid models can perform well but do not always surpass pure CNN  

---

## Technologies Used
- PyTorch
- NumPy
- Matplotlib

---

## How to Run
1. Open the notebook:
2. Run all cells in order

---

## Notes
This project demonstrates fundamental differences between fully connected and convolution-based architectures for image classification.
