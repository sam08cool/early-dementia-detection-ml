# early-dementia-detection-ml


# Multimodal Data Analytics for Early Detection of Dementia Using Machine Learning

## 1. Project Overview

Dementia is a progressive neurodegenerative disorder that affects memory, speech, behaviour, and cognitive abilities. Early detection plays an important role in improving patient care and quality of life.

This project develops a multimodal machine learning approach for early dementia detection by analysing different types of patient data, including speech, text, clinical information, and MRI scans. It explores how combining multiple data modalities can improve classification performance compared to individual models.

## 2. Project Objectives

- Develop machine learning models to classify dementia and non-dementia cases.
- Analyse speech, linguistic, clinical, and MRI data.
- Evaluate different machine learning and deep learning algorithms.
- Implement multimodal late fusion to combine predictions from different models.
- Compare unimodal and multimodal classification performance.

## 3. Datasets Used

The project uses data from two research datasets:

### ADReSS (Alzheimer's Dementia Recognition through Spontaneous Speech)
- Acoustic features extracted from speech.
- Linguistic and textual features.

### OASIS-1 (Open Access Series of Imaging Studies)
- Clinical data.
- MRI data.

## 4. Machine Learning Algorithms

The following algorithms and models were used:

- Random Forest
- Convolutional Neural Network (CNN)
- Logistic Regression
- DistilBERT

## 5. Methodology

1. Data collection from ADReSS and OASIS-1 datasets.
2. Data preprocessing and feature preparation for individual modalities.
3. Development of modality-specific machine learning and deep learning models.
4. Application of five-fold cross-validation for model evaluation, except for the MRI-based model.
5. Generation of out-of-fold (OOF) probabilities to support unbiased late fusion.
6. Implementation of multimodal late fusion to combine model predictions.
7. Comparative evaluation of unimodal and multimodal approaches.

## 6. Model Performance

The multimodal approach achieved the following F1-scores:

| Dataset | Modalities | F1-Score |
|---|---|---:|
| OASIS-1 | MRI + Clinical | 78.8% |
| ADReSS | Audio + Text | 86.0% |

### ADReSS Dataset – Audio and Text Fusion

| Evaluation Metric | Audio | Text | Fusion |
|---|---:|---:|---:|
| Accuracy | 79.6% | 81.5% | **86.1%** |
| F1-Score | 80.0% | 81.5% | **86.0%** |
| Precision | 78.6% | 81.5% | **86.8%** |
| Recall | 81.5% | 81.5% | **85.2%** |
| ROC-AUC | 83.0% | 88.3% | **89.8%** |

### Optimal Fusion Configuration

- Text Weight: 0.63 (63%)
- Audio Weight: 0.37 (37%)

The audio-text fusion model improved the F1-score by 6 percentage points compared to the audio-only model.

## 7. Key Findings

- Multimodal learning demonstrated better classification performance than individual modalities.
- Audio-text fusion achieved an F1-score of 86%.
- MRI and clinical data fusion achieved an F1-score of 78.8%.
- Out-of-fold probability generation helped support unbiased late fusion.
- Combining complementary patient data provided improved dementia classification performance.

## 8. Technologies Used

- Python
- Machine Learning
- Deep Learning
- Random Forest
- CNN
- Logistic Regression
- DistilBERT
- Five-Fold Cross-Validation
- Out-of-Fold Probability Estimation
- Multimodal Late Fusion

## 9. Project Information

- **Project Type:** Individual Academic Project
- **Duration:** 6 Months
- **Domain:** Machine Learning, Deep Learning, Data Analytics, Healthcare AI

## 10. Conclusion

This project demonstrates the potential of multimodal machine learning for early dementia detection. By combining speech, text, clinical, and MRI data, the developed approaches achieved improved classification performance, highlighting the value of integrating multiple data sources in healthcare-related machine learning applications.

