# Dataset Documentation

## Dataset Source

Human Activity Recognition Using Smartphones (UCI HAR).

- Repository: UCI Machine Learning Repository
- Dataset ID: 240
- DOI: 10.24432/C54S4K
- Dataset link:
  https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones

## Dataset Description

The dataset contains smartphone accelerometer and gyroscope measurements collected from 30 participants performing six daily activities.

| Property | Value |
|---|---:|
| Total samples | 10,299 |
| Extracted features | 561 |
| Participants | 30 |
| Activity classes | 6 |
| Sampling frequency | 50 Hz |
| Window duration | 2.56 seconds |

## Activity Labels

1. Walking
2. Walking Upstairs
3. Walking Downstairs
4. Sitting
5. Standing
6. Laying

## Original Dataset Structure

The original archive includes:

- train/X_train.txt
- train/y_train.txt
- train/subject_train.txt
- test/X_test.txt
- test/y_test.txt
- test/subject_test.txt
- features.txt
- activity_labels.txt
- README.txt

## Experimental Data Split

| Partition | Samples | Participants |
|---|---:|---:|
| Training | 5,551 | 16 |
| Validation | 1,801 | 5 |
| Testing | 2,947 | 9 |

The original test partition is preserved.

The official development partition is divided into training and validation subsets using GroupShuffleSplit with random seed 42.

Participants do not overlap between partitions.

## Data Preprocessing

- Checking for non-finite values and duplicate feature rows
- Mapping activity labels to indices from 0 to 5
- Subject-aware data splitting
- Feature standardization using training data only

No additional feature selection, resampling, or synthetic data augmentation is applied.

## How to Load the Dataset

The project notebook automatically downloads the original dataset archive from the UCI repository if it is not already available locally.

The dataset is loaded using Python, NumPy, and zipfile.

The original dataset is not redistributed in this GitHub repository.

## License and Terms

The UCI repository lists the dataset under the Creative Commons Attribution 4.0 International (CC BY 4.0) license.

The original archive documentation should also be consulted for its historical usage notices.

This project uses the dataset for non-commercial academic purposes.

## Citation

Reyes-Ortiz, J., Anguita, D., Ghio, A., Oneto, L., & Parra, X. (2013).
Human Activity Recognition Using Smartphones [Dataset].
UCI Machine Learning Repository.

https://doi.org/10.24432/C54S4K
