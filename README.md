# Human Activity Recognition Using Smartphones

## Deep Learning Course Project – 2026

**University:** University College of Applied Sciences (UCAS), Gaza, Palestine  
**Major:** Data Science and Artificial Intelligence  
**Course Instructor:** Dr. Shadi Abudalfa

## Project Overview

This project investigates Human Activity Recognition (HAR) using smartphone accelerometer and gyroscope measurements. We develop and compare three artificial neural network architectures to classify six daily human activities.

The main goal is to apply deep learning concepts studied throughout the course and investigate how regularization and attention-inspired feature weighting affect model performance and generalization.

## Dataset

We use the UCI Human Activity Recognition Using Smartphones dataset.

- 30 participants
- 10,299 activity windows
- 561 extracted features
- 6 activity classes

### Activity Classes

1. Walking
2. Walking Upstairs
3. Walking Downstairs
4. Sitting
5. Standing
6. Laying

Dataset source: [UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

## Project Methodology

1. Dataset loading and exploration
2. Data quality assessment
3. Subject-aware training, validation, and test splitting
4. Feature standardization using training data only
5. Neural network design and implementation
6. Model training and validation
7. Performance evaluation and error analysis
8. Model selection and saving

## Implemented Models

| Model | Architecture |
|---|---|
| Baseline ANN | Fully connected neural network |
| Regularized ANN | ANN with dropout and early stopping |
| Attention-inspired ANN | Regularized ANN with learned hidden-feature weighting |

## Deep Learning Concepts Applied

- Fully connected neural networks
- ReLU and Softmax activation functions
- Sparse categorical cross-entropy
- Backpropagation and Adam optimization
- He initialization
- Dropout and early stopping
- Overfitting and generalization
- Attention-inspired feature weighting

## Evaluation Metrics

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-score
- Cross-entropy loss
- Confusion matrix
- Trainable parameter count

Model selection is based on validation performance rather than test performance.

## Experimental Results

The three models were evaluated using the same subject-aware data splitting and preprocessing protocol.

| Model | Validation Macro F1 | Test Accuracy | Test Macro F1 | Test Loss | Parameters |
|---|---:|---:|---:|---:|---:|
| Baseline ANN | 94.89% | 94.13% | 94.08% | 0.2879 | 80,582 |
| Regularized ANN | **97.23%** | **94.54%** | **94.53%** | **0.1776** | 80,582 |
| Attention-inspired ANN | 96.37% | 93.18% | 93.04% | 0.2305 | 88,934 |

### Model Performance Comparison

![Model Comparison](results/test_comparison.png)

### Training and Validation Curves

![Learning Curves](results/learning_curves.png)

### Confusion Matrices

![Confusion Matrices](results/confusion_matrices.png)

### Per-Class Performance

![Per-Class F1 Score](results/per_class_f1.png)

## Key Findings

- Regularized ANN achieved the best validation macro F1-score.
- Dropout and early stopping improved generalization compared with the baseline in this experiment.
- The attention-inspired model added 8,352 parameters without improving overall test performance.
- Increasing model complexity does not necessarily improve classification performance.
- Further experiments using different random seeds and subject-aware splits are needed to confirm the findings.

## Final Model

The Regularized ANN was selected based on validation performance.

The trained model, fitted feature scaler, and experimental configuration are available in the [models](models/) directory.

Detailed evaluation results are available in the [results](results/) directory.


## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Project Team

- Asala Abu Gharara
- Haya Al-Hindi
- Nada Ismail Abu Al-Khair
- Baraa Bader Asleeh

## Academic Purpose

This project was developed for the Deep Learning course at UCAS. It emphasizes reproducible experiments, fair model comparison, and practical understanding of neural network design.

## Acknowledgments

We thank Dr. Shadi Abudalfa for his guidance throughout the Deep Learning course.
