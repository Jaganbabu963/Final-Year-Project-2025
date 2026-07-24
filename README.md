# ARCNN-Based Noise Classification and U-Net-Guided Image Denoising

A deep learning-based image restoration system that identifies the type of
noise present in an image and applies a suitable denoising approach.

The project combines **image noise classification** using CNN architectures
with **non-blind image denoising** using U-Net. It also compares the
deep-learning approach against traditional Wavelet-based blind denoising.

## Project Overview

Noise introduced during image acquisition, transmission, or processing can
significantly degrade image quality and affect downstream computer vision
tasks.

Instead of applying the same denoising technique to every corrupted image,
this project follows a two-stage pipeline:

1. Classify the type of noise present in the image.
2. Apply noise-specific denoising to restore the image.

For noise classification, Inception-V3 and a custom ARCNN-based CNN were
implemented and compared.

For image restoration, U-Net-based non-blind denoising was compared with
traditional Wavelet-based blind denoising.

## Architecture

Input Noisy Image
|
v
Noise Classification
(Inception-V3 / ARCNN)
|
v
Predicted Noise Type
|
+-----------------------+
| |
v v
Wavelet Denoising U-Net Denoising
(Blind Approach) (Non-Blind Approach)
| |
+-----------+-----------+
|
v
Restored Image
|
v
PSNR / SSIM / SNR

## Noise Types

The classification system was designed to distinguish between nine types
of image noise:

- Gaussian
- Lognormal
- Exponential
- Poisson
- Uniform
- Erlang
- Salt & Pepper
- Speckle
- Rayleigh

## Models

### Inception-V3

Inception-V3 was used as one of the baseline deep learning architectures
for noise-type classification.

### ARCNN-Based Classifier

A lightweight custom CNN inspired by ARCNN was developed for noise
classification.

The architecture uses:

- Convolutional layers
- Batch Normalization
- ReLU activation
- Max Pooling
- Global Average Pooling
- Fully Connected layer
- Dropout regularization
- Softmax classification

The network accepts RGB images of size 224 × 224 × 3.

### U-Net Denoising

A U-Net encoder-decoder architecture was used for non-blind image
denoising.

The network uses:

- Encoder and decoder blocks
- Convolutional layers
- Max pooling
- Transposed convolutions
- Skip connections
- Sigmoid output activation

The model was trained using noisy-clean image pairs for targeted
noise removal.

## Blind Denoising

Wavelet-based denoising was implemented as a traditional baseline.

The process consists of:

1. Wavelet decomposition
2. Thresholding noisy coefficients
3. Image reconstruction using inverse wavelet transformation

This allows comparison between a general blind denoising technique and
noise-aware deep learning-based denoising.

## Dataset and Preprocessing

The noisy image dataset was collected and organized from Kaggle.

Preprocessing included:

- Dataset organization
- Image augmentation
- Image format normalization
- Resizing images for model compatibility
- Preparing training and validation data

## Training

The models were trained in a GPU-enabled Kaggle environment.

Key configuration:

- Python 3.9+
- TensorFlow 2.x
- Adam Optimizer
- Sparse Categorical Cross-Entropy
- Batch Size: 32

## Evaluation Metrics

Classification performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Denoising performance was evaluated using:

- PSNR — Peak Signal-to-Noise Ratio
- SSIM — Structural Similarity Index
- SNR — Signal-to-Noise Ratio

## Results

The initial ARCNN-based classifier achieved approximately 70% validation
accuracy across the complete noise-classification problem.

Analysis of the confusion matrix showed substantial overlap among some
noise categories.

After retraining on six more distinguishable noise classes, classification
performance improved substantially, reaching approximately 90% validation
accuracy.

For denoising, the U-Net-based targeted approach consistently achieved
better PSNR, SSIM, and SNR results than the traditional Wavelet-based
blind denoising approach.

For example, Rayleigh-corrupted images improved from approximately
17.96 dB PSNR to 30.14 dB after CNN-based denoising.

## Tech Stack

- Python
- TensorFlow
- Keras
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Scikit-image
- Kaggle GPU

## My Contribution

My responsibilities in the project included:

- Collected and organized noisy-image datasets from Kaggle.
- Implemented image augmentation and preprocessing techniques.
- Normalized image formats for model compatibility.
- Trained the Inception-V3 noise-classification model.
- Compared Inception-V3 performance with the ARCNN-based classifier.
- Analyzed model accuracy and confusion matrices.
- Contributed to the methodology and technical documentation.

## Key Learnings

- CNN-based image classification
- Image preprocessing and augmentation
- Transfer learning with Inception-V3
- U-Net-based image restoration
- Noise classification and denoising
- Model evaluation using confusion matrices
- Image-quality evaluation using PSNR, SSIM, and SNR
- TensorFlow/Keras model training

## Future Improvements

- Improve classification of visually similar noise distributions.
- Explore DnCNN and FFDNet architectures.
- Train using larger real-world noisy-image datasets.
- Develop an end-to-end model for joint noise detection and restoration.
- Deploy the pipeline as a web application or REST API.

## Authors

B.Tech Project  
Department of Electronics and Communication Engineering  
National Institute of Technology Durgapur  
2025
