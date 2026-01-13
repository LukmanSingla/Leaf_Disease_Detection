#  Leaf Disease Detection using Deep Learning

This project detects plant leaf diseases using a Convolutional Neural Network (CNN) trained on the **PlantVillage (Augmented)** dataset.

The model classifies leaf images into multiple disease categories with **~96% validation accuracy**.

---

##  Features
- CNN-based image classification
- Multi-class disease detection
- Trained on PlantVillage dataset
- Works on real leaf images
- Simple and clean inference code

---

##  Model Details
- Framework: TensorFlow / Keras
- Image size: 224 × 224
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Accuracy: ~96%

---

##  Project Structure
Leaf-Disease-Detection/
├── main.py
├── train_model.ipynb
├── class_names.json
├── requirements.txt
├── README.md
└── sample_images/

---

## ▶️ How to Run

### 1️⃣ Install dependencies
``bash
pip install -r requirements.txt

### 2️⃣ Run prediction
python Leaf_Disease_Detection.ipynb

Make sure:
- leaf_disease_model.h5
- class_names.json
- test image
are in the same folder.

## Model File
The trained model can be downloaded from:   
https://drive.google.com/file/d/1PFM9gaQvyt_fn6lDFvBuHMt-W9vSX32C/view?usp=sharing

## Dataset

PlantVillage (Augmented) Dataset
Source: Kaggle

## Use Case
- Academic projects
- Smart agriculture
- Plant disease diagnosis
- Computer vision learning

## Author 
Lukman Singla

