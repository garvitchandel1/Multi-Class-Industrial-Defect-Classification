# Cost-Sensitive Industrial Defect Classification

Economically optimized deep learning system for automated **steel surface defect detection** that minimizes **operational loss instead of maximizing raw accuracy**.

---

## 🚀 Key Highlights

- 93.48% validation accuracy using **ResNet18**
- **31.5% reduction in operational cost**
- **Cost-sensitive inference pipeline**
- **Probability calibration (temperature scaling)**
- **Grad-CAM explainability**
- **Real-time inference benchmarking**
- **Factory-scale economic simulation**

---

## 📌 Problem Motivation

Traditional defect classification systems optimize **accuracy**, but real factories care about **economic loss**.

Missing a critical defect can cost significantly more than a false alarm.

This project reframes defect detection as a **cost-minimization problem** by integrating:

- Misclassification cost matrix
- Expected cost minimization
- Probability calibration
- Production-scale simulation

---

## 🗂 Dataset

**Severstal Steel Surface Defect Dataset**

- 12,568 training images
- Originally segmentation labels
- Converted to **5-class classification**

| Class | Label |
|------|------|
| 0 | No Defect |
| 1 | Defect Type 1 |
| 2 | Defect Type 2 (Rare) |
| 3 | Defect Type 3 |
| 4 | Defect Type 4 |

Class imbalance is handled through **decision optimization instead of naive resampling**.

---

## 🧠 Model Architecture

Backbone: **ResNet18 (ImageNet pretrained)**  

Input size: **224 × 224**

Output layer: **5-class softmax**

### Training Setup

- Optimizer: Adam  
- Learning rate scheduler  
- Training epochs: 10  

---

## ⚙️ System Pipeline

Images → Preprocessing → CNN Feature Extraction → Softmax Probabilities → Temperature Scaling Calibration → Cost-Based Decision Rule → Industrial Cost Evaluation → Factory Simulation

---

## 🎯 Model Performance

| Metric | Value |
|------|------|
| Validation Accuracy | **93.48%** |
| Validation Loss | **0.205** |

---

## 💰 Cost-Sensitive Optimization

A **misclassification cost matrix** is introduced:

- High penalty for **missed defects**
- Moderate penalty for **defect-type confusion**
- Lower penalty for **false alarms**

---

## 📊 Cost Comparison

| Strategy | Total Validation Cost |
|---------|----------------------|
| Argmax (Accuracy-based) | 12,965 |
| Cost-Based | 9,825 |
| Calibrated Cost-Based | **8,885** |

### Result

**31.5% reduction in operational loss**

Cost reduced from **12,965 → 8,885**

---

## 🏭 Factory Simulation

Simulated **10,000 items per day production line**

| Strategy | Cost per Item | Daily Cost |
|---------|---------------|-----------|
| Accuracy-based | 5.16 | 51,571 |
| Cost-optimized | **3.53** | **35,342** |

### Daily Savings

**16,229**

### Annual Savings

Approximately **5.9M simulated units**

---

## 📏 Probability Calibration

Temperature scaling applied to improve probability reliability.

Optimal temperature:

**T = 1.1087**

Calibration improved **cost-sensitive decision making**.

---

## 🔍 Explainability

Grad-CAM visualization shows:

- Model focuses on **true defect regions**
- No **background shortcut learning**
- Misclassifications still show **meaningful attention maps**

This increases **industrial trustworthiness of predictions**.

---

## ⚡ Inference Performance

| Metric | Value |
|------|------|
| Single Image Latency | **2.85 ms** |
| FPS | **350** |
| Batch Throughput | **1238 images/sec** |

Suitable for **real-time factory inspection systems**.

---

## 🧠 Key Insights

- **Accuracy ≠ Economic optimality**
- Calibration significantly improves **cost-based decision rules**
- Rare defect detection provides **largest economic benefit**
- Cost-aware inference reduced operational loss by **31%**

---

## 📂 Repository Structure

project/

data/

notebooks/

src/

train.py

calibration.py

cost_evaluation.py

factory_simulation.py

gradcam.py

models/

results/

cost_analysis/

reliability_diagram/

gradcam_examples/

README.md

---

## 🚀 Future Improvements

- Cross-validation experiments
- EfficientNet / ConvNeXt comparison
- Edge deployment benchmarking
- Dynamic cost matrix learning
- Real factory validation

---

## 👤 Author

**Garvit Chandel**
