# Experimental Results

This directory contains the final evaluation results and visualizations of three neural network models developed for Human Activity Recognition.

All models were evaluated using the same subject-aware data splitting and preprocessing protocol.

## Final Performance Comparison

| Model | Validation Macro F1 | Test Accuracy | Test Macro F1 | Test Loss |
|---|---:|---:|---:|---:|
| Baseline ANN | 94.89% | 94.13% | 94.08% | 0.2879 |
| Regularized ANN | **97.23%** | **94.54%** | **94.53%** | **0.1776** |
| Attention-inspired ANN | 96.37% | 93.18% | 93.04% | 0.2305 |

## Model Comparison

![Model Comparison](test_comparison.png)

## Learning Curves

![Learning Curves](learning_curves.png)

## Confusion Matrices

![Confusion Matrices](confusion_matrices.png)

## Per-Class Performance

![Per-Class Performance](per_class_f1.png)

## Results Files

- validation_metrics.csv
- test_metrics.csv
- efficiency.csv
- Per-model classification reports
- Per-model confusion matrices
- Per-model training histories

## Findings

The Regularized ANN achieved the highest validation macro F1-score and was selected as the final model.

The attention-inspired ANN introduced 8,352 additional parameters without improving overall test performance.

These findings demonstrate that increasing model complexity does not necessarily improve performance under the recorded experimental conditions.

Further experiments with multiple random seeds and subject-aware splits are recommended.
