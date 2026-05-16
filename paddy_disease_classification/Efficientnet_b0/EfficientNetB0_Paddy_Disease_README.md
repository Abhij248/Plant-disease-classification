# EfficientNet-B0 Paddy Disease Classification

## Overview

This project implements a deep learning-based paddy leaf disease classification system using EfficientNet-B0 and transfer learning in PyTorch.

The objective of the project is to classify rice leaf diseases into 10 disease categories using convolutional neural networks trained on paddy leaf image data.

## Best Validation Accuracy

97.50%

## Dataset

Dataset Source:
https://www.kaggle.com/competitions/paddy-disease-classification

### Dataset Details
- Total Classes: 10
- Total Training Images: 10,407
- Image Type: Paddy leaf disease images

### Classes
- bacterial_leaf_blight
- bacterial_leaf_streak
- bacterial_panicle_blight
- blast
- brown_spot
- dead_heart
- downy_mildew
- hispa
- normal
- tungro

---

## Model Architecture

### Model Used
- EfficientNet-B0
- Pretrained on ImageNet
- Fine-tuned for 10-class classification

### Why EfficientNet-B0?

EfficientNet-B0 provides strong accuracy while maintaining relatively low parameter count and efficient computation.

Advantages:
- High accuracy
- Efficient scaling
- Strong feature extraction
- Lightweight compared to larger CNNs

---

## Training Configuration

| Parameter | Value |
|---|---|
| Framework | PyTorch |
| Model | EfficientNet-B0 |
| Input Image Size | 224 × 224 |
| Optimizer | AdamW |
| Learning Rate | 0.001 |
| Scheduler | CosineAnnealingLR |
| Loss Function | CrossEntropyLoss |
| Batch Size | 32 |
| Epochs | 10 |
| Train/Validation Split | 80/20 |
| Device | GPU (Kaggle T4) |

---

## Training Results

| Epoch | Train Accuracy | Validation Accuracy |
|---|---|---|
| 1 | 68.52% | 83.48% |
| 2 | 85.26% | 87.56% |
| 3 | 89.92% | 92.22% |
| 4 | 93.65% | 94.00% |
| 5 | 95.47% | 96.21% |
| 6 | 97.48% | 96.45% |
| 7 | 97.89% | 96.93% |
| 8 | 98.37% | 97.26% |
| 9 | 98.94% | 97.50% |
| 10 | 99.02% | 97.45% |

---

## Final Model Performance

| Metric | Value |
|---|---|
| Best Validation Accuracy | 97.50% |
| Final Validation Accuracy | 97.45% |

---

## Observations

### Strong Performance
The model achieved strong generalization performance with high validation accuracy and stable convergence.

### Minimal Overfitting
Training and validation curves remained close throughout training, indicating healthy learning behavior.

### Disease Confusion
Minor confusion likely occurred between visually similar disease categories such as:
- bacterial_leaf_blight
- bacterial_leaf_streak
- brown_spot
- downy_mildew

---

## Key Achievements

- Achieved 97.5% validation accuracy
- Successfully fine-tuned EfficientNet-B0
- Built full training and inference pipeline
- Generated evaluation metrics and plots
- Created deployment-ready `.pth` model weights

---

## Inference Pipeline

The trained model supports:
- Single image prediction
- Batch inference
- Deployment integration
- Real-time disease classification

Saved model file:
`best_paddy_model.pth`

---

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## Future Improvements

- EfficientNet-B3 experimentation
- Vision Transformer comparison
- Grad-CAM explainability
- Streamlit deployment
- Mobile deployment optimization
- Disease remedy recommendation system

---

## Author

Developed as part of an AI/ML internship project focused on agricultural disease classification using deep learning.
