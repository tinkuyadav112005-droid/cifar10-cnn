# CIFAR-10 Image Classification with a CNN

A convolutional neural network, built in PyTorch, that classifies CIFAR-10 images into 10 classes.

## Features
- Three convolutional blocks (convolution, batch normalisation, ReLU, max pooling) and a fully connected classifier
- Data augmentation: random crop, flip, rotation and zoom
- At least 10 training epochs, with early stopping on validation loss
- Classification report (precision, recall, F1-score) and confusion matrix

## Run in Google Colab
1. Upload `CIFAR10_CNN_Assignment.ipynb` to https://colab.research.google.com
2. Select Runtime > Change runtime type > GPU
3. Select Runtime > Run all

## Run locally
    pip install -r requirements.txt notebook
    jupyter notebook CIFAR10_CNN_Assignment.ipynb

## Results
Run the notebook to produce the test accuracy, classification report and confusion matrix.
