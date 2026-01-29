# 🌿 Medicinal Leaf Detection using Deep Learning
## 📌 Project Overview

Medicinal Leaf Detection is a deep learning–based image classification project that identifies different medicinal plant leaves from images. The system uses Convolutional Neural Networks (CNNs) with Transfer Learning to accurately classify leaves into predefined categories.

This project is useful in:

🌱 Herbal medicine identification

🌿 Botany research

🚜 Smart agriculture

📱 AI-powered plant recognition systems

## 🚀 Key Features

Image classification of 30 medicinal leaf classes

Uses ResNet50V2 pre-trained on ImageNet

Fine-tuned for better accuracy with limited data

Data augmentation for improved generalization

Interactive Gradio Web App for real-time prediction

Deployed and tested using Google Colab

### 🧠 Technologies Used

Python

TensorFlow / Keras

ResNet50V2 (Transfer Learning)

NumPy

Matplotlib & Seaborn

Scikit-learn

Gradio

Google Colab

### 📂 Dataset

Dataset consists of segmented medicinal leaf images

Images are organized into folders (one folder per class)

Loaded using image_dataset_from_directory

Train–validation split: 80% – 20%

### ⚙️ Model Architecture

Base Model: ResNet50V2 (ImageNet weights)

Frozen Layers: All except last 50 layers

Custom Layers Added:

Global Average Pooling

Dropout (0.3)

Dense layer with Softmax activation

Loss Function: Sparse Categorical Crossentropy

Optimizer: Adam (learning rate = 1e-4)

### 📊 Training Details

Image Size: 224 × 224

Batch Size: 32

Epochs: 30

Callbacks:

ReduceLROnPlateau

EarlyStopping

Training and validation accuracy/loss graphs are generated for performance evaluation.

### 📈 Model Evaluation

Classification report generated for:

Training dataset

Validation dataset

Metrics:

Precision

Recall

F1-score

Accuracy

### 🖥️ Web Application (Gradio)

An interactive web interface is built using Gradio, allowing users to:

Upload a medicinal leaf image

Get the predicted leaf class instantly

### UI Features:

Clean and responsive layout

Styled using custom CSS
