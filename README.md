# U-Net Image Segmentation

This repository contains a U-Net based image segmentation project.
The notebook trains and evaluates a convolutional neural network for pixel level segmentation.
It uses the Oxford IIIT Pet Dataset.

## Project Overview
- Task. Semantic segmentation.
- Model. U-Net built from scratch using TensorFlow Keras.
- Data. Oxford IIIT Pet Dataset from Kaggle.
- Output. Binary or multi class segmentation masks.

## Tech Stack
- Python 3.x
- TensorFlow Keras
- OpenCV
- NumPy
- Matplotlib
- KaggleHub

## Dataset
- Source. Oxford IIIT Pet Dataset.
- Content. Pet images with ground truth segmentation masks.
- Download. Handled programmatically using KaggleHub.

## Model Architecture
- Encoder decoder U-Net architecture.
- Convolution. 3x3 kernels with ReLU activation.
- Downsampling. Max pooling.
- Upsampling. Transposed convolution.
- Skip connections. Feature map concatenation.
- Optimizer. Adam.
- Loss. Suitable segmentation loss defined in notebook.

## Workflow
- Download dataset automatically.
- Read and preprocess images and masks.
- Resize inputs to fixed shape.
- Normalize pixel values.
- Build U-Net model.
- Train on training set.
- Validate on validation set.
- Visualize predictions and masks.

## How to Run
- Clone the repository.
- Open the notebook `segmentation_u_net.ipynb`.
- Install required libraries.
- Run cells sequentially from top to bottom.

## Installation
```bash
pip install tensorflow numpy matplotlib opencv-python kagglehub

**## Use Cases**

- Medical image segmentation.
- Object segmentation in computer vision.
- Academic learning for CNN and U-Net.
- Portfolio project for deep learning roles.
