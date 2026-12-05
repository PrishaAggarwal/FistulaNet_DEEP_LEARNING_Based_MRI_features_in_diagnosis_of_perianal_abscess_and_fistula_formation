# FISTULANET
### Deep Learning-Based MRI Features in Diagnosis of Perianal Abscess and Fistula Formation

FISTULANET is a deep learning-based framework designed to assist in the analysis of perianal fistulas and abscesses using MRI scans. The project integrates medical image preprocessing, segmentation, radiomic feature extraction, deep learning-based classification, and healing-time prediction into a unified workflow.

The system aims to explore how medical imaging and machine learning techniques can be combined to extract meaningful information from MRI scans and support the analysis of perianal fistula characteristics.

---

## Project Overview

Perianal fistulas are abnormal passages that develop between the anal canal and the surrounding skin. Their diagnosis and assessment require careful examination of medical imaging, particularly MRI scans.

FISTULANET explores an automated approach to MRI-based fistula analysis through multiple computational stages.

The framework consists of five major components:

1. **MRI Data Processing:** Preparation, organization, and preprocessing of MRI datasets for subsequent analysis.
2. **Image Segmentation:** Identification and segmentation of relevant anatomical structures and fistula regions using MedSAM-based segmentation.
3. **Radiomic Feature Extraction:** Extraction of quantitative imaging characteristics using PyRadiomics.
4. **Fistula Classification:** Deep learning-based classification of fistulas into four categories.
5. **Healing Time Prediction:** Estimation of healing time using relevant clinical and extracted morphological parameters.

---

## System Workflow

The overall workflow of FISTULANET follows these stages:

**MRI Data Collection → Preprocessing → Segmentation → Feature Extraction → Classification → Healing Time Prediction**

Each stage contributes to a different aspect of MRI-based fistula analysis.

### 1. Dataset Preparation and Preprocessing

MRI datasets are collected and organized into suitable structures for processing and experimentation.

The preprocessing pipeline handles MRI data preparation and standardization to make the scans suitable for subsequent segmentation and analysis.

The project includes:
- Primary FistulaNet dataset.
- External fistula datasets.
- Preprocessed external datasets.
- Hospital-based 2D MRI datasets.

### 2. MRI Segmentation

The segmentation module explores the use of MedSAM (Medical Segment Anything Model) for identifying relevant regions in MRI scans.

Segmentation helps isolate the anatomical structures and regions of interest required for further quantitative analysis.

### 3. Radiomic Feature Extraction

Following segmentation, quantitative imaging features are extracted using PyRadiomics.

These features capture different characteristics of the segmented regions, including:

- First-order statistical features.
- Shape-based features.
- Texture features.
- Other quantitative radiomic descriptors.

The extracted features are subsequently examined and processed for their suitability in downstream modeling.

### 4. Fistula Classification

The classification module focuses on categorizing perianal fistulas into four different classes using deep learning techniques.

The proposed approach explores a combination of Convolutional Neural Networks (CNNs) and Vision Transformers (ViTs) to learn both local image characteristics and broader spatial relationships.

The objective is to develop a model capable of distinguishing between different fistula categories based on MRI imaging information.

### 5. Healing Time Prediction

The healing-time prediction module explores the relationship between fistula characteristics and their associated healing duration.

A separate prediction pipeline is developed using relevant morphological and clinical parameters.

The modeling approach includes multivariable regression and XGBoost-based experimentation to investigate healing-time estimation.

---

## Repository Structure

The repository is organized into separate modules to maintain a structured workflow.

```text
FISTULANET/
│
├── 1_FistulaNet_Dataset/
│
├── 3_External_Fistula_Dataset/
│
├── 4_External_Fistula_Dataset_Preprocessing/
│
├── 5_Hospital_2D_Dataset_and_Preprocessing/
│
├── 6_Classification/
│
├── 7_Feature_Extraction/
│
├── 8_Segmentation/
│
├── 9_Healing_Time_Prediction/
│
└── README.md
```

**Module descriptions:**

| Directory | Description |
|---|---|
| `1_FistulaNet_Dataset` | Primary dataset used in the project. |
| `3_External_Fistula_Dataset` | External MRI dataset collection. |
| `4_External_Fistula_Dataset_Preprocessing` | Preprocessing workflows for external datasets. |
| `5_Hospital_2D_Dataset_and_Preprocessing` | Hospital-based 2D MRI data and associated preprocessing. |
| `6_Classification` | Deep learning-based fistula classification experiments. |
| `7_Feature_Extraction` | Radiomic feature extraction and analysis. |
| `8_Segmentation` | MedSAM-based MRI segmentation workflows. |
| `9_Healing_Time_Prediction` | Machine learning models for healing-time estimation. |

---

## Technologies and Tools

The project explores the following technologies and frameworks:

- **Python** – Primary programming language.
- **PyTorch** – Deep learning model development.
- **TensorFlow / Keras** – Deep learning experimentation, where applicable.
- **MedSAM** – Medical image segmentation.
- **PyRadiomics** – Quantitative radiomic feature extraction.
- **OpenCV** – Image processing.
- **NumPy and Pandas** – Data manipulation and analysis.
- **Scikit-learn** – Machine learning, preprocessing, and evaluation.
- **XGBoost** – Regression-based prediction.
- **Google Colab** – Cloud-based experimentation and GPU-supported model training.

---

## Project Objectives

The primary objectives of FISTULANET are:

- To explore automated analysis of perianal fistula MRI scans.
- To investigate medical image segmentation techniques for identifying relevant regions.
- To extract quantitative radiomic characteristics from segmented MRI regions.
- To develop a deep learning framework for four-class fistula classification.
- To investigate machine learning approaches for estimating healing time.
- To integrate the different analytical components into a structured workflow.

---

## Project Significance

FISTULANET brings together medical image processing, computer vision, radiomics, and machine learning within a single research framework.

By exploring multiple stages of MRI analysis, the project investigates the potential of computational techniques to support the characterization of perianal fistulas and provide additional quantitative insights.

---

## Project Status

**Ongoing Research and Development**

The project is being developed as a final-year undergraduate capstone project. Individual modules are developed and evaluated separately before integration into the overall framework.

---

## Disclaimer

FISTULANET is an academic research project developed for experimentation and educational purposes. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical advice, diagnosis, or treatment.

---

## Authors

**Prisha Aggarwal**  
**Devansh Gupta**
**Varda Bhandari**
**Gurmandeep Kaur**

B.Tech – Computer Engineering  
Thapar Institute of Engineering & Technology

**Project:** FISTULANET – Deep Learning-Based MRI Features in Diagnosis of Perianal Abscess and Fistula Formation.
