# Counterfeit Medicine Detection using CNN

## Overview
This project detects counterfeit medicines using image classification with a Convolutional Neural Network (CNN).

## Dataset
The dataset is divided into:
- train/
- val/
- test/

Each subset contains:
- real/
- fake/

## Methodology
- Image preprocessing and augmentation
- CNN model with Conv2D, MaxPooling, and Dropout layers
- Training with EarlyStopping and ModelCheckpoint
- Evaluation using classification metrics and confusion matrix

## Results
- Model evaluated on unseen test data
- Achieved strong classification performance
- Effectively distinguishes real vs counterfeit medicines

Detailed metrics available in `results.txt`.

## Project Structure