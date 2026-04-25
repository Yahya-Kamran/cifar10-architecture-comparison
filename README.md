# 🧠 CIFAR-10 Architecture Comparison

[![Framework](https://img.shields.io/badge/Framework-PyTorch-red.svg)](#)
[![Dataset](https://img.shields.io/badge/Dataset-CIFAR--10-blue.svg)](#)

> An empirical benchmark comparing ANN, CNN, and Hybrid neural network architectures for image classification.

## 📖 Overview
Selecting the right neural network architecture is a balance between computational cost and predictive accuracy. This project trains and evaluates three distinct deep learning architectures on the CIFAR-10 dataset to clearly demonstrate the spatial superiority of Convolutional Neural Networks over traditional dense networks.

## ✨ Key Features
- **Multi-Model Training**: Ground-up implementations of:
  - Artificial Neural Network (ANN)
  - Convolutional Neural Network (CNN)
  - Custom Hybrid Architecture
- **Performance Benchmarking**: Comparative analysis of training times, parameter counts, and validation accuracy.
- **Feature Visualization**: Extraction and plotting of intermediate activation maps to understand how convolutions "see" the data.

## 📁 Repository Structure
```text
.
├── cifar10_ann_cnn_hybrid_comparison.ipynb   # Main experimental notebook
├── requirements.txt                          # Python dependencies
└── README.md                                 # Project documentation
```

## 🚀 Setup & Usage
1. Clone the repository and navigate to the directory.
2. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook to reproduce the benchmarks and view the feature maps:
   ```bash
   jupyter notebook cifar10_ann_cnn_hybrid_comparison.ipynb
   ```
