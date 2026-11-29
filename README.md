# 🍎 Pomegranate Growth Stage Classification

## Project Overview
A deep learning-based computer vision project for classifying pomegranate growth stages into five categories: **Bud, Early-Fruit, Flower, Mid-growth, and Ripe**.

## Project Workflow
- **Dataset Preparation:** Download or upload the dataset.
- **Annotation Processing:** Extract labeled objects from Pascal VOC XML bounding boxes or use an existing five-class folder dataset.
- **Data Preprocessing:** Validate images and remove exact duplicate files.
- **Data Splitting:** Create group-disjoint train, validation, and test splits to prevent data leakage.
- **Baseline Models:** Train and compare ResNet50, MobileNetV3-Large, EfficientNet-B0, and DenseNet121.
- **Proposed Model:** Integrate CBAM attention into the best baseline architecture using pretrained baseline weights.
- **Training Optimization:** Apply ImageNet pretrained weights, mixed precision, partial fine-tuning, and early stopping.
- **Model Evaluation:** Evaluate using Accuracy, Macro Precision, Macro Recall, Macro F1-score, and Cohen's Kappa.
- **Model Selection:** Select the best architecture based on validation Macro F1-score.
- **Visualization:** Generate confusion matrices, classification reports, and learning curves.
- **Checkpointing:** Save model checkpoints and resumable training states.
- **Final Output:** Export trained models, metrics, and results into a ZIP archive.

## Models
- ResNet50
- MobileNetV3-Large
- EfficientNet-B0
- DenseNet121
- Best Baseline + CBAM Attention

## Runtime Configuration
- **Platform:** Google Colab
- **GPU:** NVIDIA T4
- **Framework:** PyTorch
- **Image Size:** 224 × 224
- **Batch Size:** 32
- **Maximum Epochs:** 8 per model
- **Training Strategy:** Partial fine-tuning
- **Early Stopping:** Enabled
