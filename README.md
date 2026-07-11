# 🚀 Autonomous Visual Intelligence System

A complete Computer Vision project developed for the **CS-456 Computer Vision Complex Computing Problem (CCP)** at the **University of Management and Technology (UMT)**.

This project demonstrates how **classical computer vision** and **deep learning** can be integrated into a single autonomous visual perception pipeline for outdoor scene understanding.

---

# 📌 Project Overview

The Autonomous Visual Intelligence System simulates the visual perception pipeline of an autonomous robot by combining traditional computer vision algorithms with modern deep learning techniques.

The complete pipeline performs:

- Image preprocessing
- Edge detection
- Structural line detection
- SIFT feature extraction
- Feature matching
- Panorama construction
- Scene classification using Deep Learning
- Model interpretability using Grad-CAM

Unlike many existing implementations, the panorama stitching pipeline is implemented manually without using OpenCV's built-in `cv2.Stitcher()` API.

---

# 🎯 Project Objectives

The objective of this project is to build an end-to-end computer vision system capable of:

- Detecting structural edges
- Detecting road and building lines
- Extracting robust image features
- Matching visual landmarks
- Constructing panoramic images
- Classifying outdoor scenes
- Explaining CNN predictions using Grad-CAM
- Evaluating performance using quantitative metrics

---

# 🧠 Technologies Used

- Python 3
- OpenCV
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- PyTorch
- Torchvision
- Google Colab

---

# 📂 Project Structure

```text
Autonomous-Visual-Intelligence-System/

│
├── notebooks/
│   ├── Task1_Edge_Detection.ipynb
│   ├── Task2_SIFT_Matching_&_Task3_Panorama.ipynb
│   └── Task4_Scene_Classification.ipynb
│
├── outputs/
│   ├── task1/
│   ├── task2 & 3/
│   └── task4/
│
├── report/
│   └── Autonomous_Visual_Intelligence_System_Report.pdf
│
├── requirements.txt
│
└── README.md
```

---

# ✅ Notebook 1 — Task 1: Edge Detection & Hough Transform

### Implemented

- Gaussian Blur
- Canny Edge Detection
- Probabilistic Hough Line Transform

### Experiments

- Multiple Gaussian kernel sizes
- Multiple sigma values
- Three Canny threshold combinations
- Four Hough Transform parameter configurations

### Outputs

- Original image
- Edge maps
- Hough line detection
- Parameter comparison
- Best Hough result

---

# ✅ Notebook 2 — Task 2 & Task 3: SIFT Matching & Panorama Construction

## Task 2 — SIFT Feature Matching

Implemented using classical computer vision.

Pipeline:

1. Image loading
2. SIFT keypoint detection
3. Descriptor extraction
4. BFMatcher feature matching
5. Lowe Ratio Test
6. RANSAC Homography Estimation

Outputs:

- Keypoint visualization
- Feature matching visualization
- Homography estimation

---

## Task 3 — Panorama Construction

Pipeline:

1. Perspective warping
2. Translation correction
3. Automatic cropping
4. Feather blending

Outputs:

- Initial panorama
- Corrected panorama
- Feather blended panorama

---

# ✅ Notebook 3 — Task 4: CNN Scene Classification

Transfer Learning using **ResNet-18**

### Dataset

Intel Image Classification Dataset

### Scene Classes

- Buildings
- Forest
- Glacier
- Mountain
- Sea
- Street

### Techniques Used

- Data augmentation
- Transfer learning
- Fine-tuning
- Validation
- Testing
- Confusion Matrix
- Classification Report
- Grad-CAM visualization

---

# 📊 Final Results

| Metric | Value |
|---------|-------|
| Validation Accuracy | **91.36%** |
| Test Accuracy | **91.47%** |
| Macro Precision | **91.68%** |
| Macro Recall | **91.66%** |
| Macro F1 Score | **91.57%** |

---

# 📷 Sample Outputs

## Final Panorama

![Panorama](outputs/task2 & 3/final_panorama_feather.jpg)

---

## Confusion Matrix

![Confusion Matrix](outputs/task4/confusion_matrix.png)

---

## Grad-CAM Visualization

![GradCAM](outputs/task4/gradcam_comparison_1.png)

---

# 📚 Datasets

The datasets are **not included** in this repository because of their large size.

Please download them from the links below and place them in the appropriate directories before running the notebooks.

---

## Intel Image Classification Dataset

https://www.kaggle.com/datasets/puneet6060/intel-image-classification

Place inside:

```text
intel_dataset/
```

---

## Panorama Dataset

https://github.com/Rwik2000/Panorama-Stitching-v2.0

Use the panorama image folders and place them inside:

```text
datasets/panorama_dataset/
```

---

## Cityscapes Dataset

https://www.kaggle.com/datasets/dansbecker/cityscapes-image-pairs

Place inside:

```text
datasets/cityscapes/
```

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Autonomous-Visual-Intelligence-System.git
```

Move into the project

```bash
cd Autonomous-Visual-Intelligence-System
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

Execute the notebooks in the following order:

1. **Task1_Edge_Detection.ipynb**
2. **Task2_SIFT_Matching_&_Task3_Panorama.ipynb**
3. **Task4_Scene_Classification.ipynb**

The trained **ResNet-18** model is included inside the `models/` directory and can be used directly for inference without retraining.

---

# 📄 Report

A complete technical report describing the methodology, experiments, quantitative evaluation, failure analysis, and conclusions is included in:

```text
report/Autonomous_Visual_Intelligence_System_Report.pdf
```

---

# 👨‍💻 Author

**Muhammad Zeeshan**

BS Computer Science

University of Management and Technology (UMT)

Course: **CS-456 Computer Vision**

---

# 📜 License

This project was developed solely for educational purposes as part of the **CS-456 Computer Vision** course at the **University of Management and Technology (UMT)**.