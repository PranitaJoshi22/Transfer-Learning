# Face Mask Detection using MobileNetV2 😷

## 📌 Project Overview
This project implements a **Face Mask Detection System** using a **pre-trained MobileNetV2 model**.  
It detects whether a person is:
- Wearing a mask 😷
- Not wearing a mask ❌
- Wearing a mask incorrectly ⚠️

The model also performs **bounding box detection** to locate faces in images.

---

## 👩‍💻 Author
- Pranita Pramod Joshi

---

## 📚 Course Details
- Course: Deep Learning  
- Lab Title: Research Paper Implementation with Pre-trained Model  

---

## 🚀 Features
- Uses **Transfer Learning (MobileNetV2)**
- Multi-output model:
  - Classification (mask / no mask / incorrect)
  - Bounding box regression
- Image preprocessing and normalization
- Feature map visualization
- Model evaluation using:
  - Accuracy
  - Precision
  - Recall
  - F1-score
- Confusion matrix visualization

---

## 🧠 Technologies Used
- Python 🐍
- TensorFlow / Keras
- OpenCV
- NumPy, Pandas
- Matplotlib
- Scikit-learn

---

## 📂 Dataset
- Dataset used: Face Mask Detection Dataset (Kaggle)
- Contains:
  - Images
  - XML annotations (bounding boxes)

---

## ⚙️ Project Workflow

1. Data Loading & Extraction
2. Parsing XML annotations
3. Image preprocessing (resize, normalize)
4. Label encoding
5. Train-test split
6. Model building using MobileNetV2
7. Training (with callbacks like EarlyStopping)
8. Fine-tuning deeper layers
9. Evaluation & visualization

---

## 🏗️ Model Architecture
- Base Model: MobileNetV2 (pre-trained on ImageNet)
- Added layers:
  - GlobalAveragePooling
  - Dense (ReLU)
  - Dropout
  - Output Layers:
    - Classification (Softmax)
    - Bounding Box (Sigmoid)

---

## 📊 Results

| Metric        | Value   |
|--------------|--------|
| Accuracy     | 0.8098 |
| Precision    | 0.7814 |
| Recall       | 0.8098 |
| F1-Score     | 0.7408 |

📌 Confusion matrix and training graphs are included in the notebook.

---

## 📸 Sample Output
- Model predicts:
  - Label (mask / no mask)
  - Bounding box around face

---

## 🔧 How to Run

### Step 1: Clone the Repository
```bash
git clone https://github.com/your-username/face-mask-detection.git
cd face-mask-detectionr