# Tuberculosis Detection Using DenseNet121

## Overview

This project explores the use of deep learning for binary classification of chest X-ray images into two categories: **Normal** and **Tuberculosis (TB)**.

A transfer-learning approach using the pretrained DenseNet121 architecture was implemented with TensorFlow and Keras. The project covers image preprocessing, data augmentation, class weighting, model training and evaluation on an independent test dataset.

## Dataset

The dataset contains 55,336 chest X-ray images organised into three subsets:

| Dataset split | Normal | TB | Total |
|---|---:|---:|---:|
| Training | 27,236 | 19,799 | 47,035 |
| Validation | 3,204 | 2,329 | 5,533 |
| Testing | 1,603 | 1,165 | 2,768 |
| **Total** | **32,073** | **23,293** | **55,336** |

Images were resized to 224 × 224 pixels for model input.

## Dataset Source and Attribution

This project uses the **JU-TBv1 chest X-ray dataset** for binary classification of Normal and Tuberculosis (TB) images.

**Original dataset:** [JU-TBv1 – Mendeley Data, Version 4](https://data.mendeley.com/datasets/g46k8s49hj/4)

**Citation:**

Ghosh, D., & Singh, P. K. (2026). *JU-TBv1* (Version 4). Mendeley Data. https://doi.org/10.17632/g46k8s49hj.4

Users are requested to refer to the original dataset publication for its licence, terms of use and attribution requirements.

## Methodology

1. Dataset extraction and organisation into training, validation and testing subsets.
2. Image loading and preprocessing using TensorFlow.
3. Data augmentation using random rotation, zoom and translation.
4. Class-weight calculation to address class imbalance.
5. Transfer learning using ImageNet-pretrained DenseNet121.
6. Addition of a classification head consisting of Global Average Pooling, Dropout and a sigmoid output layer.
7. Model training with Adam optimiser and binary cross-entropy loss.
8. Evaluation using accuracy, precision, recall, F1-score, confusion matrix and ROC-AUC.

The initial training stage used a frozen DenseNet121 feature extractor.

## Test Results

The model achieved the following results on the independent test dataset:

| Metric | Result |
|---|---:|
| Test Accuracy | 90.75% |
| Test ROC-AUC | 0.9586 |
| Normal-class Recall | 95.07% |
| TB-class Recall | 84.81% |
| TB-class F1-score | 88.53% |

The confusion matrix was:

| Actual / Predicted | Normal | TB |
|---|---:|---:|
| Normal | 1,524 | 79 |
| TB | 177 | 988 |

## Technologies Used

- Python
- TensorFlow and Keras
- DenseNet121
- NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Google Colab
- Google Drive

## Repository Contents

- `TB_Classification_DenseNet121.ipynb` – Complete implementation and evaluation workflow.
- `README.md` – Project overview, methodology and results.
- `requirements.txt` – Python dependencies.

## Limitations

This is an educational and experimental deep-learning project. The model has not been clinically validated and is not intended to diagnose tuberculosis or replace professional medical assessment. Its performance may vary across datasets, populations and imaging conditions.

## Acknowledgement

The project uses a publicly available chest X-ray dataset. Please consult the original dataset source for attribution and licensing information.
