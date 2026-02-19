EEG-Based Schizophrenia Detection Using Transfer Learning (ResNet)

Project Overview
This project implements a deep learning approach for schizophrenia detection using EEG signals and transfer learning. A pre-trained ResNet50 model (trained on ImageNet) was fine-tuned to classify EEG-derived spectrogram images into two classes:
1. Healthy Control
2. Schizophrenia
The methodology is inspired by the 2023 research paper:
Exploring Deep Residual Network-Based Features for Automatic Schizophrenia Detection from EEG Signals

Dataset
Dataset Used: RepOD EEG Schizophrenia Dataset
14 Schizophrenia subjects
14 Healthy control subjects
19 EEG channels
Sampling frequency: 250 Hz
File format: .edf
Due to computational constraints, a smaller publicly available dataset (RepOD) was used instead of the Kaggle dataset used in the original paper.

Methodology

1. Preprocessing
EEG signals loaded using mne
First EEG channel selected
Spectrogram generated using STFT
Converted to 224×224 RGB images
Dataset split into:
  70% Training
  15% Validation
  15% Testing
   
2. Model Architecture
Pre-trained ResNet50
ImageNet weights
Top layers removed
Custom classifier added:
Dense(128, ReLU)
Dropout(0.5)
Dense(1, Sigmoid)

3. Fine-Tuning Strategy
Initial layers frozen
Top layers fine-tuned
Binary cross-entropy loss used
Transfer learning applied

4. Hyperparameter Optimization
The following parameters were tuned:
Learning Rate: 0.001, 0.0001
Batch Size: 4, 8
Epochs: 15, 25
Optimizers: Adam, SGD, RMSprop
Best model selected based on validation accuracy.

Performance Metrics (Test Set)
| Metric    | Value |
| --------- | ----- |
| Accuracy  | 0.80  |
| Precision | 1.00  |
| Recall    | 0.50  |
| F1-Score  | 0.67  |

Confusion Matrix
Correctly classified 3 Healthy subjects
Correctly classified 1 Schizophrenia subject
1 Schizophrenia case misclassified

Observations
Model performed well on healthy subjects.
Moderate sensitivity toward schizophrenia detection.
Small dataset size led to potential overfitting.
Deep ResNet architecture may be too complex for limited samples.

Limitations
Very small dataset (28 samples)
Single EEG channel used
No cross-validation
Possible overfitting
