# 🧠 Metal Surface Defect Classification using CNN

Deep learning image classification project using PyTorch to automatically classify **6 types of metal surface defects**, achieving **96.4% test accuracy** with a pretrained ResNet-18.

---

## 🎯 Problem

Manual inspection of metal surfaces can be time-consuming and inconsistent.

This project explores how computer vision and deep learning can be used to automatically classify surface defects and support automated quality inspection.

---

## 🔍 Approach

The project followed a complete image classification workflow:

### 1. Data Preparation

- Preprocessed a grayscale metal surface image dataset
- Organised images into **6 defect classes**
- Applied image transformations and data augmentation

### 2. Model Development

- Built a Convolutional Neural Network (CNN) from scratch using **PyTorch** as a baseline (89% test accuracy)
- Applied transfer learning with a pretrained **ResNet-18**, freezing the pretrained layers and training the final layers on the defect images
- Used GPU-based training to accelerate model development

### 3. Model Evaluation

- Evaluated performance on unseen test images
- Analysed accuracy, confusion matrix, precision, recall and F1-score
- Examined class-level performance to identify visually similar defect categories

---

## 📈 Results

| Metric | Result |
|---|---:|
| Test Accuracy (ResNet-18) | **96.4%** |
| Test Accuracy (custom CNN) | **89%** |
| Number of Classes | **6** |
| Test Images | **360** |

The model achieved strong classification performance across the six defect categories, with some visually similar defect types accounting for the majority of misclassifications.

---

## 📊 Model Performance

### Confusion Matrix

![Confusion Matrix](images/Defect-Confusion-Matrix.png)

### F1 Score

![F1 Score](images/F1-Score.png)

### Precision vs Recall

![Precision vs Recall](images/Precision-vs-Recall.png)

### Results by Class

![Results Per Class](images/Results-Per-Class.png)

---

## 🖼️ Sample Predictions

![Sample Predictions](images/Metal-Defect-Prediction.png)

**Green:** Correct prediction  
**Red:** Incorrect prediction

---

## 🔍 Key Insights

- The CNN successfully learned spatial patterns associated with different surface defect types.
- Strong overall classification performance was achieved across the six classes.
- Some defect categories are visually similar, resulting in occasional misclassification.
- Class-level evaluation provided additional insight beyond overall accuracy.

---

## 🔄 Computer Vision Pipeline

```text
Metal Surface Images
        ↓
Image Preprocessing
        ↓
Image Transformation & Augmentation
        ↓
CNN Training
        ↓
Model Evaluation
        ↓
Confusion Matrix & Class Metrics
        ↓
Prediction on Unseen Images
