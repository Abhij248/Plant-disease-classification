# MobileNetV3 Paddy Disease Classification

## Overview

This project implements a deep learning-based paddy leaf disease classification system using MobileNetV3 Large and transfer learning in PyTorch.

## Best Validation Accuracy

97.12%

## Dataset
- 10 classes
- 10,407 training images
- Paddy Disease Classification Dataset from Kaggle

## Model
- MobileNetV3 Large
- Pretrained on ImageNet
- Fine-tuned for 10-class classification

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Optimizer | AdamW |
| Batch Size | 64 |
| Epochs | 10 |
| Image Size | 224x224 |

## Final Performance

| Metric | Value |
|---|---|
| Accuracy | 97% |
| Macro F1 | 0.97 |
| Weighted F1 | 0.97 |

## Key Achievements
- Achieved 97%+ validation accuracy
- Built complete inference pipeline
- Generated evaluation metrics and plots
- Created deployment-ready .pth model

## Technologies Used
- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
