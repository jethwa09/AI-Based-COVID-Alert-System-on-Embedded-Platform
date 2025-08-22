# AI-Based COVID Alert System on Embedded Platform  

📌 **Published in Springer:** [AI-Driven Public Safety Solutions](https://link.springer.com/chapter/10.1007/978-3-031-21385-4_21)  

---

## 📖 Overview  
This project implements a **real-time computer vision system** on an **Nvidia Jetson embedded platform** to:  
- Detect whether people are **wearing masks properly**  
- Estimate **crowd density** in public areas  

It was designed during the COVID-19 pandemic as part of an AI-driven **public safety initiative**. The system achieved **~92% detection accuracy** and contributed to a **peer-reviewed Springer publication**.  

---

## ⚙️ Tech Stack  
- **Hardware:** Nvidia Jetson, Camera Module, Sensors  
- **Languages:** Python, C++ (embedded integration support)  
- **Libraries & Frameworks:** TensorFlow, OpenCV, NumPy  
- **Concepts:** Deep Learning, Image Classification, Crowd Density Estimation, Embedded AI  

---

## 📂 Project Structure  
├── src/ # Source code
│ ├── mask_detection.py # Real-time mask detection demo
│ └── crowd_density.py # Crowd estimation logic (coming soon)
├── models/ # Pretrained / TFLite models + labels.txt
├── results/ # Training curves, confusion matrix, metrics
├── requirements.txt # Python dependencies
└── README.md # Documentation





---

## 📊 Results  

- **Validation Accuracy:** ~92%  
- **Average Precision (Mask Class):** High precision across recall range  
- **Performance:** Runs at ~15–20 FPS on Nvidia Jetson  

### Accuracy Curve  
![Accuracy](results/accuracy_curve.png)  

### Loss Curve  
![Loss](results/loss_curve.png)  

### Confusion Matrix  
![Confusion Matrix](results/confusion_matrix.png)  

### Precision–Recall Curve  
![PR Curve](results/precision_recall.png)  

📄 Detailed metrics available in [`results/metrics.json`](results/metrics.json).  

future_work:
  - Optimize inference with TensorRT for Jetson devices
  - Expand dataset for varied real-world conditions (different mask types, occlusions, lighting)
  - Add IoT integration for alert notifications in crowded environments

reference:
  publication:
    title: "AI-Driven Public Safety Solutions"
    publisher: "Springer"
    year: 2022
    link: "https://link.springer.com/chapter/10.1007/978-3-031-21385-4_21"

author:
  name: "Vipul Jethwa"
  linkedin: "https://www.linkedin.com/in/vipuljethwa09/"
  github: "https://github.com/jethwa09"


