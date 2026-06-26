# Handwritten-Digit-Classifier
Handwritten digit recognition using CNN trained on MNIST dataset (60,000 images). Achieves 97.89% accuracy with deep learning.

A deep learning project that recognises handwritten digits (0-9) using
a Convolutional Neural Network trained on the MNIST dataset.

## 📌 About
Built using Google Colab while learning CNN and deep learning concepts
during my first year of B.Tech Civil Engineering at MANIT Bhopal.

## 🛠️ Tech Stack
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab

## 📊 Dataset
- MNIST Dataset
- 60,000 training images
- 10,000 test images
- 28x28 grayscale images of handwritten digits (0-9)

## 🔍 What This Project Does
- Loads and preprocesses the MNIST dataset
- Builds a CNN architecture with multiple Conv2D layers
- Uses Dropout layers to prevent overfitting
- Trains the model and evaluates on test data
- Visualises predictions on sample images

## 🏗️ Model Architecture
- Conv2D → MaxPooling → Conv2D → MaxPooling
- Flatten → Dense → Dropout → Dense (Output)
- Activation: ReLU (hidden layers), Softmax (output)
- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy

## 📈 Results
- Test Accuracy: 97.89%
- Trained on 60,000 images
- Evaluated on 10,000 unseen images

## 🚀 How to Run
1. Open the notebook in Google Colab
2. Run all cells sequentially
3. Dataset downloads automatically via Keras

## 👤 Author
Milind Kumar Singh
B.Tech Civil Engineering, MANIT Bhopal (2025-29)
