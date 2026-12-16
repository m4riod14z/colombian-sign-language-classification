# Colombian Sign Language Alphabet Classification

Image classification of 10 letters from the Colombian Sign Language (LSC) alphabet using Machine Learning and Deep Learning techniques on a custom-built dataset.

## Project Overview

This project aims to evaluate and compare traditional Machine Learning algorithms and Deep Learning architectures for Colombian Sign Language alphabet recognition.

A custom image dataset was developed to train and evaluate 38 experimental configurations using different image representations and classification approaches.

## Dataset

- Total images: 5,000
- Number of classes: 10
- Images per class: 500
- Training set: 4,000 images (80%)
- Test set: 1,000 images (20%)
- Classes: A, B, C, D, E, F, I, K, O, U

## Methodology

Three image representation approaches were evaluated:

- Image Flattening
- Image Feature Extraction
- Image Resizing

The experiments included traditional Machine Learning classifiers, Multilayer Perceptrons, Convolutional Neural Networks, YOLO26 Classification, and EfficientNetV2B0 with and without fine-tuning.

## Results

| Model | Test Accuracy |
|---|---:|
| YOLO26 Classification | 99.2% |
| EfficientNetV2B0 (Fine-Tuning) | 97.8% |
| EfficientNetV2B0 (No Fine-Tuning) | 90.3% |
| Convolutional Neural Network | 82.5% |
| Random Forest (Image Flattening) | 74.6% |
| Random Forest (Image Featuring) | 65.8% |
| MLP (Image Flattening) | 48.9% |
| MLP (Image Featuring) | 44.9% |

YOLO26 Classification achieved the highest test accuracy among the evaluated configurations, followed by EfficientNetV2B0 with fine-tuning.

The models were evaluated using accuracy, precision, recall, and F1-score.

## Repository Structure

- `notebooks/`: Data preparation, model training, and evaluation.
- `dataset/`: Dataset information and sample images.
- `results/`: Model comparison and evaluation results.
- `assets/`: Project visualizations.

## Complete Results

The detailed experimental results, including class-level performance metrics, are available in `results/model_comparison.xlsx`.

## Development Environment

- Python
- Google Colab
- Jupyter Notebooks
- Machine Learning
- Deep Learning
- Computer Vision
