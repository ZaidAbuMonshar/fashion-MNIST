# Fashion-MNIST Image Classification (ANN)

This project implements a **basic Artificial Neural Network (ANN)** to classify images from the **Fashion-MNIST** dataset.  
The main goal of this project is to understand the fundamentals of image classification using fully connected neural networks.

## Project Overview

Fashion-MNIST is a dataset of grayscale images representing different types of clothing items such as shirts, shoes, and bags. Each image belongs to one of 10 classes.

In this project, images are flattened and passed through multiple dense layers to perform multi-class classification.

## Dataset

- Dataset: Fashion-MNIST
- Number of images: 70,000
- Image size: 28 × 28 (grayscale)
- Number of classes: 10

Each image represents a single clothing item with a corresponding label.

## Model Architecture

The model is a **fully connected neural network**, consisting of:

- Flatten layer to convert 2D images into 1D vectors
- Dense layer with 64 units and ReLU activation
- Dense layer with 32 units and ReLU activation
- Output Dense layer with 10 units and Softmax activation

This architecture serves as a baseline ANN model for image classification.

## Purpose of This Project

This project represents an early step in my deep learning journey.  
It was created to build intuition about neural networks before moving on to more advanced computer vision models such as CNNs and transfer learning.

