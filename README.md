# 🧠 NeuroScan-MTL: Hybrid-Modality Brain Tumor Analysis

[![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)](https://python.org)
[![Framework](https://img.shields.io/badge/Framework-PyTorch-orange?logo=pytorch)](https://pytorch.org)
[![Backend](https://img.shields.io/badge/Backend-FastAPI-009688?logo=fastapi)](https://fastapi.tiangolo.com)
[![Status](https://img.shields.io/badge/Status-Project--Complete-success)]()

**NeuroScan-MTL** is a sophisticated deep learning workstation designed for the simultaneous **Classification** and **Segmentation** of brain tumors. By utilizing a Multi-Task Learning (MTL) framework, the system identifies tumor types and delineates precise boundaries from both MRI (T1-weighted CE) and CT clinical scans.

---

## 👥 Team & Roles

This was a collaborative group project. My specific contributions focused on the critical data infrastructure:

* **Nitish Prasad Shukla** | *Data Engineer & Preprocessing Specialist* 🛠️
    * Developed the end-to-end **Data Pipeline** to handle hybrid-modality (MRI/CT) inputs.
    * Implemented **Z-score Intensity Normalization** to standardize pixel distributions across different medical imaging hardware.
    * Executed **Spatial Normalization**, resizing all axial slices to a uniform $224 \times 224$ resolution for model compatibility.
    * Applied **Elastic Transformations** and Gaussian noise augmentations to simulate organic tumor variability and prevent model overfitting.

* **Collaborator** | *ML Architect & Backend Lead* 🏗️
    * Designed the ResNet-50 + U-Net hybrid architecture.
    * Developed the FastAPI inference engine and the frontend diagnostic interface.

---

## 🚀 Key Achievements

* **Classification Accuracy:** Verified **97.40%** across four classes (Glioma, Meningioma, Pituitary, and Normal).
* **Segmentation Precision:** Achieved a Mean **Dice Similarity Coefficient (DSC) of 0.843**.
* **Inference Speed:** Optimized for clinical environments with a latency of **~120ms** on standard CPU hardware.

---

## 🛠️ Technical Stack

* **Languages:** Python 3.11
* **AI Frameworks:** PyTorch, Torchvision, Segmentation Models (SMP)
* **Data Science:** NumPy, OpenCV, Albumentations
* **Backend:** FastAPI, Uvicorn
* **Frontend:** HTML5, Tailwind CSS, JavaScript (Canvas API)

---

## 📁 Repository Structure

```text
├── main.py                # FastAPI Router & API Implementation
├── inference.py           # Multi-Task Model Architecture & Prediction Logic
├── index.html             # Diagnostic Workstation UI
├── requirements.txt       # Project Dependencies & Libraries
├── Sample_MRI_images/     # Curated MRI test samples
└── Sample_CT_images/      # Curated CT test samples
