# Network Traffic Anomaly Detection Using Machine Learning and Deep Learning

**Project Status: Work in Progress**

## Overview

This project explores the detection of anomalous network traffic using machine learning and deep learning techniques.

The current implementation uses the NSL-KDD dataset and converts network traffic classification into a binary problem: normal traffic versus anomalous traffic.

## Current Implementations

- Dataset loading and preprocessing
- Exploratory Data Analysis
- Binary anomaly classification
- Categorical feature encoding
- Numerical feature scaling
- Random Forest classifier
- Neural Network using TensorFlow/Keras
- Model evaluation and comparison

## Preliminary Results

Results from the current 20% stratified holdout split:

| Metric | Random Forest | Neural Network |
|---|---:|---:|
| Accuracy | 99.90% | 99.38% |
| Precision | 99.95% | 99.19% |
| Recall | 99.85% | 99.49% |
| F1-score | 99.90% | 99.34% |

These are preliminary results and require further validation on independent test datasets.

## Dataset

NSL-KDD network intrusion detection dataset.

The dataset is not included in this repository. Users must obtain it separately.

## Project Structure

```text
network-traffic-anomaly-detection/
├── notebooks/
│   └── anomaly_detection.ipynb
├── README.md
└── .gitignore
```

## Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- TensorFlow/Keras
- Matplotlib

## Project Maintainer

Nitin Gupta

Primary Maintainer

---

This project is actively under development. The current implementation is a supervised binary classification prototype, not yet a complete real-time anomaly detection system.