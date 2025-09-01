Digit Classification using NN vs CNN on MNIST Dataset
Overview

This project demonstrates handwritten digit classification using both Neural Networks (NN) and Convolutional Neural Networks (CNN) on the MNIST dataset. The aim is to compare the performance of a standard fully connected NN and a CNN in terms of accuracy, training time, and model parameters.

Problem Statement

Handwritten digit recognition is widely used in applications such as postal mail sorting, bank check processing, and digital forms. Traditional Neural Networks can classify digits but may fail to capture spatial features. CNNs, on the other hand, automatically extract features and preserve spatial information, resulting in higher accuracy.

Dataset

Name: MNIST (Modified National Institute of Standards and Technology)

Source: Kaggle
 or TensorFlow/Keras datasets

Details:

Grayscale images of size 28x28 pixels

10 classes (digits 0–9)

60,000 training images and 10,000 test images

Preprocessing:

Pixel values normalized to [0,1]

Input reshaped for CNN: (28,28,1)

Labels one-hot encoded

Approach

Neural Network (NN):

Fully connected layers: 128 and 64 neurons with ReLU activation

Dropout: 0.5 to reduce overfitting

Output: 10 neurons with Softmax activation

Convolutional Neural Network (CNN):

Conv2D layers: 32 and 64 filters with 3x3 kernel

MaxPooling layers: 2x2

Dense layer: 128 neurons with ReLU

Dropout: 0.5

Output: 10 neurons with Softmax activation

Hyperparameters:

Optimizer: Adam

Loss Function: Categorical Crossentropy

Batch Size: 16

Epochs: 10–15

Results
Model	Accuracy	Parameters	Training Time
NN	97.24%	109,386	8.43 sec
CNN	98.82%	121,930	187.12 sec

Observations:

CNN achieves higher accuracy than NN due to automatic feature extraction and spatial pattern recognition.

NN trains faster and has fewer parameters but is less accurate.

CNN is preferred for image-based classification tasks despite longer training time.

Usage

Clone the repository:

git clone https://github.com/your-username/digit-classification-nn-cnn.git


Install dependencies:

pip install tensorflow matplotlib


Run the notebook or Python script to train and evaluate NN and CNN models.

Modify sample_img_path to predict a new handwritten digit.

Conclusion

This project demonstrates the superiority of CNNs over standard NNs for image classification tasks. While NNs are faster and simpler, CNNs provide significantly better performance by capturing local and hierarchical features in images.

References

MNIST Dataset

TensorFlow Keras Documentation

Convolutional Neural Networks Tutorial
