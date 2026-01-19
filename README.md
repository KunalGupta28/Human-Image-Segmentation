# Human-Image-Segmentation

# 🖼️ Human Image Segmentation using PyTorch

## 📖 Project Overview
This project implements a **deep learning–based image segmentation system** using **PyTorch**. The goal is to perform **pixel-level classification**, where each pixel in an image is classified as either foreground (human) or background.

The model is built using a **U-Net architecture** with a **pretrained EfficientNet-B0 encoder**, enabling accurate segmentation even with limited training data.

This project is suitable for:
- Human segmentation
- Foreground–background separation
- Medical or biological image segmentation
- Object-level pixel classification

---

## 🧠 Key Concept: Image Segmentation
Image segmentation is a computer vision task where **each pixel** in an image is assigned a class label.

- **Input**: RGB image  
- **Output**: Binary segmentation mask  
- **Ground Truth Mask**: Manually labeled image showing correct segmentation  

Unlike classification or detection, segmentation provides **fine-grained spatial understanding** of objects.

---

## 🔁 Complete Project Pipeline

### 1️⃣ Data Preparation
- Images and corresponding segmentation masks are loaded from disk
- Each image has a **binary ground truth mask**
- Dataset is split into **training** and **validation** sets
- Images and masks are resized to a fixed resolution
- Pixel values are normalized

---

### 2️⃣ Data Augmentation
Data augmentation is applied using **Albumentations** to improve generalization:
- Horizontal and vertical flips
- Random rotations
- Scaling and cropping
- Brightness and contrast adjustment

Augmentations are applied **consistently** to both image and mask.

---

### 3️⃣ Custom Dataset Class
A custom PyTorch `Dataset`:
- Loads image–mask pairs
- Applies augmentations
- Converts data to PyTorch tensors
- Ensures masks are correctly formatted for loss computation

---

### 4️⃣ Model Architecture

#### 🔹 U-Net
- Encoder–decoder architecture
- Skip connections preserve spatial details
- Designed specifically for segmentation tasks

#### 🔹 Encoder (Backbone)
- **EfficientNet-B0**
- Pretrained on ImageNet
- Extracts rich hierarchical features

#### 🔹 Decoder
- Upsampling layers reconstruct spatial resolution
- Combines encoder features via skip connections
- Outputs a segmentation mask

---

### 5️⃣ Loss Function
The model is trained using a **combined loss**:

- **Binary Cross-Entropy (BCE) Loss**
- **Dice Loss**

This combination balances:
- Pixel-wise accuracy (BCE)
- Region-level overlap (Dice)

---

### 6️⃣ Training Loop
- Forward pass through the segmentation model
- Compute combined loss
- Backpropagation using **Adam optimizer**
- Batch-wise training using `DataLoader`
- Validation loss tracked after each epoch

---

### 7️⃣ Model Evaluation & Inference
- Model predictions are compared with ground truth masks
- Dice score used as a performance metric
- Inference results are visualized:
  - Original image
  - Ground truth mask
  - Predicted mask

---

## 📊 Technologies Used & Justification

| Technology | Purpose |
|---------|--------|
| PyTorch | Core deep learning framework |
| segmentation-models-pytorch | U-Net implementation |
| EfficientNet-B0 | Pretrained encoder |
| Albumentations | Data augmentation |
| NumPy | Numerical operations |
| OpenCV | Image processing |
| Matplotlib | Visualization |
| scikit-learn | Dataset splitting |
| tqdm | Training progress tracking |

---

## 📁 Project Structure
├── Deep_Learning_with_PyTorch_ImageSegmentation.ipynb
├── data/
│ ├── images/
│ └── masks/
├── config.yaml
├── requirements.txt
└── README.md
---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies
```bash
pip install -r requirements.txt

2️⃣ Open the Notebook
jupyter notebook Deep_Learning_with_PyTorch_ImageSegmentation.ipynb

3️⃣ Run All Cells

Train the segmentation model

Validate performance

Visualize predictions
