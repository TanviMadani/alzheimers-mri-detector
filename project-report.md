# Project Report: Cloud-Based Deep Learning Framework for Alzheimer's Disease Detection Using Medical Image Data

*B.Tech Semester IV — Cloud Computing (3CS402CC24)*
*Computer Science and Engineering Department, Institute of Technology, Nirma University*
*Submitted by: Tanisha Desai (23BCE341), Tanvi Madani (23BCE344) — March 2026*

## 1. Abstract

Alzheimer's disease is a progressive neurological disorder affecting memory, thinking, and behavior. This project presents a cloud-based deep learning framework for detecting Alzheimer's disease using MRI image data. A convolutional neural network (CNN) model is trained to classify brain MRI images into multiple disease stages. The system integrates deep learning with cloud deployment for accessibility and scalability, using a Streamlit-based web interface for real-time predictions.

## 2. Background

### 2.1 Problem Statement
Alzheimer's diagnosis traditionally relies on manual MRI interpretation, which is slow, subjective, and dependent on specialist availability. This project builds an automated, scalable system accessible via the cloud.

### 2.2 Objectives
- Design and train a CNN model to classify Alzheimer's stages from MRI images
- Preprocess and augment medical imaging data for effective training
- Evaluate the model using accuracy, precision, recall, and F1-score
- Deploy the trained model on a cloud platform for remote accessibility
- Build a user-friendly web interface for real-time predictions

### 2.3 Scope
Limited to research/educational classification of MRI images into predefined categories using CNN/transfer learning, deployed via a basic web interface. Does not include clinical validation or hospital system integration.

## 3. System Design and Architecture

**Pipeline:** Input Layer (MRI upload) → Preprocessing Layer (resize, normalize) → Model Layer (CNN inference) → Prediction Layer (class probabilities) → Output Layer (results displayed on web UI)

**Technology stack:** Python, TensorFlow/Keras, NumPy, Pandas, OpenCV, Matplotlib/Seaborn, Streamlit, Streamlit Cloud.

## 4. Dataset

**Source:** [Alzheimer's Multiclass MRI Dataset (Kaggle)](https://www.kaggle.com/datasets/aryansinghal10/alzheimers-multiclass-dataset-equal-and-augmented)

Classes: Non-Demented, Very Mild Demented, Mild Demented, Moderate Demented (class-imbalanced; addressed via augmentation).

**Preprocessing:** resizing to a fixed size (128×128 in the deployed app), pixel normalization (0–1), label encoding, train/validation split.

## 5. Model Development

- **Architecture:** CNN (Conv → Pool → Dense → Softmax), or transfer learning (MobileNet/ResNet/EfficientNet) with a custom classification head
- **Training:** categorical cross-entropy loss, Adam optimizer, early stopping and checkpointing
- **Tuning:** learning rate, batch size, epochs, dropout rate, number of trainable layers

## 6. Implementation

Implemented in Python (TensorFlow/Keras) using Jupyter/VS Code, with Matplotlib for training visualizations. The trained model is saved (`.h5` / `.keras`) and integrated into a Streamlit app that lets users upload an MRI image, runs inference, and displays the predicted class with probability scores.

## 7. Cloud Deployment

Deployed via **Streamlit Cloud**, connected to GitHub for CI: pushing to the repo triggers dependency installation from `requirements.txt` and redeployment. Produces a public URL, accessible cross-platform without local installation.

> **Deployment note:** During deployment, a model-loading version mismatch was encountered with the original `.keras` export. This was resolved by re-exporting the model as `model_clean.h5` (loaded with `compile=False` for inference-only use) and pinning `tensorflow-cpu==2.13.0`, `keras==2.13.1`, `numpy==1.23.5`, and `runtime.txt` (`python-3.10`) for a reproducible environment.

## 8. Results and Analysis

**Metrics used:** Accuracy, Loss, Precision, Recall, F1-score, Confusion Matrix.

Training accuracy increased steadily with validation accuracy following a similar trend, indicating good generalization without significant overfitting. The confusion matrix was used to identify commonly confused classes (e.g., Mild vs. Very Mild Demented).

## 9. Conclusion

This project demonstrates a working, cloud-deployed AI pipeline for Alzheimer's disease detection from MRI data — from data preprocessing and CNN model training through to a live, publicly accessible web application. It highlights the feasibility of combining deep learning and cloud computing for accessible healthcare-adjacent tools, while noting that further work (larger datasets, multimodal data, clinical validation) would be needed for real-world diagnostic use.

## 10. References

- World Health Organization — [Dementia Fact Sheet](https://www.who.int/)
- Alzheimer's Association — [Alzheimer's Disease Facts and Figures](https://www.alz.org/)
- National Institute on Aging — [Alzheimer's Disease Information](https://www.nia.nih.gov/)
- [TensorFlow Documentation](https://www.tensorflow.org/)
- [Keras Documentation](https://keras.io/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Kaggle — Alzheimer's Multiclass MRI Dataset](https://www.kaggle.com/datasets/aryansinghal10/alzheimers-multiclass-dataset-equal-and-augmented)
