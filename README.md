# 👕 Fashion-MNIST Image Classification using Deep Learning & CNNs

An image classification project where I explored how different neural network architectures perform on the Fashion-MNIST dataset.

I built two models: a Fully Connected Neural Network (ANN) as a baseline and a Convolutional Neural Network (CNN) for image classification. The main goal was to understand how CNNs learn visual patterns and why they are better suited for image-related tasks.

## 🎯 Project Objectives

- Load and explore the Fashion-MNIST dataset.
- Preprocess and normalize image data.
- Build a baseline Fully Connected Neural Network.
- Develop a CNN using convolutional and pooling layers.
- Apply Batch Normalization and Dropout.
- Compare ANN and CNN performance.
- Analyze model predictions using a confusion matrix.
- Investigate incorrectly classified images.

## 🏗️ Project Architecture

The project follows a simple deep learning workflow:

1. **Data Preparation:** Load Fashion-MNIST, normalize pixel values, and split the data into training, validation, and testing sets.
2. **Baseline ANN:** Flatten 28×28 images and pass them through fully connected Dense layers.
3. **CNN Model:** Extract spatial features using Conv2D and MaxPooling layers.
4. **Regularization:** Apply Batch Normalization and Dropout to improve training stability and reduce overfitting.
5. **Model Training:** Train both models using Adam optimizer and Sparse Categorical Crossentropy.
6. **Evaluation:** Compare test accuracy, loss, and trainable parameters.
7. **Error Analysis:** Generate a confusion matrix and examine misclassified images.

## 🧠 Models Implemented

### 1. Artificial Neural Network (ANN)

A baseline fully connected neural network with:
- Flatten layer
- Dense layer (256 neurons, ReLU)
- Dense layer (128 neurons, ReLU)
- Output layer (10 classes, Softmax)

### 2. Convolutional Neural Network (CNN)

A CNN designed to learn visual patterns from images:
- Two convolutional blocks with 32 and 64 filters
- Batch Normalization
- MaxPooling
- Dropout
- Dense classification layer (128 neurons)
- Softmax output layer

## 📊 Model Performance

Both models were evaluated on the same Fashion-MNIST test dataset.

| Metric | ANN | CNN |
|---|---:|---:|
| Test Accuracy | 88.66% | **92.32%** |
| Test Loss | 0.3356 | **0.2221** |
| Trainable Parameters | 235,146 | 422,090 |

### Key Findings

- CNN achieved 92.32% test accuracy, outperforming the baseline ANN.
- CNN achieved lower test loss.
- CNN learned spatial features that are important for recognizing clothing patterns.
- The CNN used more trainable parameters in this particular implementation.

## 📁 Project Architecture

```text
fashion-mnist-image-classification/
│
├── results/
│   ├── ann_training_accuracy.png
│   ├── ann_training_loss.png
│   ├── cnn_training_accuracy.png
│   ├── cnn_training_loss.png
│   └── cnn_confusion_matrix.png
│
├── README.md
├── requirements.txt
├── .gitignore
└── fashion_mnist_image_classification.ipynb
```

## 🛠️ Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## ⚙️ Training Configuration

- Dataset: Fashion-MNIST
- Image Size: 28 × 28
- Number of Classes: 10
- Training Images: 48,000
- Validation Images: 12,000
- Testing Images: 10,000
- Epochs: 15
- Batch Size: 128
- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy

## 💡 What I Learned

This project helped me understand the practical difference between traditional fully connected neural networks and convolutional neural networks.

One interesting observation was that the CNN performed better than the ANN, even though its architecture was different and it had more trainable parameters in this experiment.

I learned how convolutional filters identify important image features, how pooling reduces spatial dimensions, and how Batch Normalization and Dropout help during training.

I also gained practical experience in model evaluation, confusion matrix interpretation, and identifying reasons behind incorrect predictions.

Overall, this project strengthened my understanding of deep learning fundamentals and computer vision.

---

**Project Focus:** Deep Learning | Computer Vision | ANN | CNN | Fashion-MNIST | Image Classification
