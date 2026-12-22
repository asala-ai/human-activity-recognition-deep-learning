# Human Activity Recognition Using Smartphones

## Deep Learning Course Project – 2026

**University:** University College of Applied Sciences (UCAS), Gaza, Palestine

**Major:** Data Science and Artificial Intelligence

**Course Instructor:** Dr. Shadi Abudalfa

## Project Overview

Human Activity Recognition (HAR) aims to identify daily human activities using smartphone accelerometer and gyroscope measurements.

This project investigates how regularization and attention-inspired feature weighting affect the performance and generalization of artificial neural networks.

We compare three models under a consistent experimental protocol to understand the relationship between model complexity and classification performance.

## Objectives

- Apply deep learning concepts studied throughout the course.
- Develop neural networks for multiclass activity classification.
- Investigate overfitting and regularization.
- Evaluate the effect of attention-inspired feature weighting.
- Compare models using multiple evaluation metrics.
- Select and save the best-performing model based on validation performance.

## Dataset

The project uses the UCI Human Activity Recognition Using Smartphones dataset.

| Property | Value |
|---|---:|
| Participants | 30 |
| Total activity windows | 10,299 |
| Features | 561 |
| Activity classes | 6 |
| Training samples | 5,551 |
| Validation samples | 1,801 |
| Test samples | 2,947 |

### Activity Classes

- Walking
- Walking Upstairs
- Walking Downstairs
- Sitting
- Standing
- Laying

Dataset source: [UCI HAR Dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)

## Methodology

1. Dataset loading and exploration
2. Data quality assessment
3. Subject-aware data splitting
4. Feature standardization
5. Neural network design
6. Model training and validation
7. Performance evaluation and error analysis
8. Final model selection and saving

Participants do not overlap between the training, validation, and test partitions.

## Implemented Models

| Model | Description |
|---|---|
| Baseline ANN | Fully connected neural network |
| Regularized ANN | ANN with dropout and early stopping |
| Attention-inspired ANN | Regularized ANN with learned hidden-feature weighting |

## Deep Learning Concepts Applied

- Fully connected neural networks
- ReLU and Softmax
- Sparse categorical cross-entropy
- Backpropagation
- Adam optimization
- He initialization
- Dropout
- Early stopping
- Attention-inspired feature weighting
- Overfitting and generalization

## Final Experimental Results

| Model | Validation Macro F1 | Test Accuracy | Test Macro F1 | Test Loss | Parameters |
|---|---:|---:|---:|---:|---:|
| Baseline ANN | 94.89% | 94.13% | 94.08% | 0.2879 | 80,582 |
| Regularized ANN | **97.23%** | **94.54%** | **94.53%** | **0.1776** | 80,582 |
| Attention-inspired ANN | 96.37% | 93.18% | 93.04% | 0.2305 | 88,934 |

### Performance Comparison

![Model Comparison](results/test_comparison.png)

### Learning Curves

![Learning Curves](results/learning_curves.png)

### Confusion Matrices

![Confusion Matrices](results/confusion_matrices.png)

## Key Findings

- The Regularized ANN achieved the highest validation macro F1-score.
- Regularization improved test performance compared with the baseline in this experiment.
- The attention-inspired ANN increased model complexity without improving overall classification performance.
- Model selection was based on validation performance, not test performance.

## Repository Structure

- [notebooks](notebooks/) — Deep learning implementation
- [results](results/) — Evaluation metrics and visualizations
- [models](models/) — Trained model and reproducibility artifacts
- requirements.txt — Required Python libraries
- [report](report/) — ACL research paper and Overleaf source
- - [data](data/) — Dataset source, documentation, and preprocessing protocol
    
## Technologies

Python, TensorFlow, Keras, NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn, and Google Colab.

## Limitations and Future Work

- Evaluate multiple random seeds and subject-aware splits.
- Investigate generalization to new participants and independent datasets.
- Explore temporal models using raw smartphone sensor signals.
- Study regularization methods independently.

## Project Team

- Asala Abu Gharara
- Haya Al-Hindi
- Nada Ismail Abu Al-Khair
- Baraa Bader Asleeh

## Acknowledgments

We thank Dr. Shadi Abudalfa for his guidance throughout the Deep Learning course.

## Academic Purpose

This project was developed as part of the Deep Learning course at UCAS, with an emphasis on practical understanding, reproducible experiments, and fair model comparison.
