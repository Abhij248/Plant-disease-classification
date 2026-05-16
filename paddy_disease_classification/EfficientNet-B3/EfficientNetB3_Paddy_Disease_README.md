
# EfficientNet-B3 Paddy Disease Classification

## Overview

This project implements a deep learning-based paddy leaf disease classification system using EfficientNet-B3 and transfer learning in PyTorch.

## Best Validation Accuracy

97.55%

## Dataset
- 10 classes
- 10,407 training images
- Paddy Disease Classification Dataset from Kaggle

## Model
- EfficientNet-B3
- Pretrained on ImageNet
- Fine-tuned for 10-class classification

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Optimizer | AdamW |
| Batch Size | 16 |
| Epochs | 15 |
| Image Size | 300x300 |

## Final Performance

| Metric | Value |
|---|---|
| Accuracy | 97.55% |
| Macro F1 | 0.97 |
| Weighted F1 | 0.98 |

## Key Achievements
- Achieved 97.55% validation accuracy
- Improved performance over EfficientNet-B0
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
