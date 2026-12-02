```markdown
# 🦷 Dental Caries Detector AI (UDC-Net v3.5)

An advanced, clinically-calibrated diagnostic support system utilizing a customized **Faster R-CNN (ResNet-50-FPN)** model. This system is specifically designed to detect and prioritize dental caries from panoramic dental X-rays while actively filtering out jaw muscles, joints, and background radiography noise.

---

## 🌟 Key Features

- **🎯 Strict Spatial Teeth Arch Constraints**: Restricts diagnostic predictions to the human teeth arch zone (Horizontal: `18% - 82%`, Vertical: `28% - 80%`). This successfully prevents false positives on jawbones, facial muscles, and spinal artifacts.
- **⚡ Dual-Scale CLAHE Image Optimization**: Leverages calibrated local (`clipLimit=3.0` on an `8x8` grid) and global (`clipLimit=1.8` on a `16x16` grid) histogram equalization for maximum teeth-boundary contrast.
- **🔍 Explainable AI (XAI Heatmaps)**: Utilizes custom Gaussian Grad-CAM maps to highlight areas of demineralized enamel, aiding dental practitioners with visual reasoning.
- **📋 Interactive Gradio Web App**: Comes with a built-in user interface equipped with sliders for dynamically adjusting Contrast and Confidence Thresholds in real-time.
- **🦷 Precise FDI Notation Mapping**: Automatically maps bounding boxes to standard FDI World Dental Federation tooth numbers (`#11 - #48`).

---

## 📊 Model Classification & Priority Matrix

| Class ID | Caries Stage | Diagnostic Depth | Clinical Action Priority | Color Indicator |
| :---: | :---: | :---: | :---: | :---: |
| **1** | **Incipient Caries** | Enamel (E1/E2) | **MODERATE** | 🟡 Yellow (`#00D7FF`) |
| **2** | **Dentinal Caries** | Dentin (D1/D2) | **HIGH** | 🟠 Orange (`#008CFF`) |
| **3** | **Deep Caries** | Pulpal (D3) | **CRITICAL** | 🔴 Red (`#0000FF`) |

---

## 📂 Repository Structure

```directory
├── app.py                  # Streamlined Gradio Application (Deployment Ready)
├── best_dental_model.pth   # Calibrated Faster R-CNN Model Weights
└── README.md               # Diagnostic Project Documentation
```

---

## 🚀 How to Run Locally

### 1. Clone the Repository
```bash
git clone https://github.com/vaishnaviii05/dental-caries-detector-ai.git
cd dental-caries-detector-ai
```

### 2. Install Dependencies
Make sure you have Python 3.8+ installed. Install the necessary lightweight libraries:
```bash
pip install gradio opencv-python-headless torch torchvision numpy pillow matplotlib
```

### 3. Launch the Application
Start the localized diagnostic app:
```bash
python app.py
```
Once started, open the local link (typically `http://127.0.0.1:7860`) in your web browser to upload X-rays and view interactive results!
```
