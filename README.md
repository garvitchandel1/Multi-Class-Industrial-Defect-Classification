Cost-Sensitive Multi-Class Industrial Defect Classification
📌 Overview

This project builds an economically optimized deep learning system for automated steel surface inspection.

Instead of optimizing purely for classification accuracy, the system incorporates:

A misclassification cost matrix

Expected cost minimization

Probability calibration (temperature scaling)

Factory-scale economic simulation

Grad-CAM explainability

Real-time latency benchmarking

The objective is to minimize operational loss rather than maximize raw accuracy.

🗂 Dataset

Severstal Steel Surface Defect Dataset

12,568 training images

Converted from segmentation to 5-class classification:
| Class ID | Label                |
| -------- | -------------------- |
| 0        | No Defect            |
| 1        | Defect Type 1        |
| 2        | Defect Type 2 (Rare) |
| 3        | Defect Type 3        |
| 4        | Defect Type 4        |
Class imbalance handled explicitly through evaluation and decision optimization.

🧠 Model Architecture

Backbone: ResNet18 (ImageNet pretrained)

Input Size: 224×224

Output: 5-class softmax

Optimizer: Adam (LR scheduler applied)

Training: 10 epochs

Final Model Performance
🎯 Validation Accuracy

| Metric                    | Value      |
| ------------------------- | ---------- |
| Final Validation Accuracy | **93.48%** |
| Validation Loss           | 0.205      |


💰 Cost-Sensitive Evaluation
Cost Matrix Applied

High penalty for missed defects

Moderate penalty for defect-type confusion

Lower penalty for false alarms

📈 Total Validation Cost Comparison
| Strategy                    | Total Cost |
| --------------------------- | ---------- |
| Argmax (Accuracy-based)     | **12,965** |
| Cost-Based (Uncalibrated)   | 9,825      |
| **Calibrated + Cost-Based** | **8,885**  |


✅ Cost Reduction
12,965→8,885

31.5% reduction in operational loss

🏭 Factory Simulation (10,000 Items/Day)

| Strategy              | Cost per Item | Daily Cost |
| --------------------- | ------------- | ---------- |
| Argmax                | 5.16          | 51,571     |
| Calibrated Cost-Based | 3.53          | 35,342     |
| **Daily Savings**     | —             | **16,229** |

Projected Annual Savings:

16,229×365≈5.9M(simulatedunits)

🔎 Cost Breakdown by True Class
| Class    | Argmax Cost | Calibrated Cost-Based |
| -------- | ----------- | --------------------- |
| 0        | 975         | 2045                  |
| 1        | 1640        | 1060                  |
| 2 (Rare) | 2040        | 740                   |
| 3        | 7080        | 4080                  |
| 4        | 1230        | 960                   |

Most savings came from reducing high-cost defect misses (Class 2 & 3).

📏 Calibration

Temperature Scaling applied

Optimal Temperature: 1.1087

Reliability diagram shows improved confidence alignment

Calibration significantly improved cost-sensitive decisions.

🔍 Explainability (Grad-CAM)

Localized defect region focus

No background shortcut learning

Even misclassifications showed spatially meaningful attention

Confirms industrial reliability.

⚡ Deployment Metrics
| Metric               | Value            |
| -------------------- | ---------------- |
| Single Image Latency | 2.85 ms          |
| FPS                  | 350              |
| Batch Throughput     | 1,238 images/sec |

🧠 Key Insights

Accuracy ≠ Economic Optimality

Cost-based decision without calibration can worsen outcomes

Calibration significantly improves expected cost minimization

Economically optimized inference reduced operational loss by 31%

🚀 Future Improvements

Cross-validation

Multi-architecture comparison (EfficientNet, ConvNeXt)

Edge deployment benchmarking

Dynamic cost matrix learning

Real factory validation

## 👤 Author

**Garvit Chandel**  