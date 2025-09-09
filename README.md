# 🦴 Bone Fracture Detection with YOLOv8 and Supervision

## 📌 Project Overview

This project aims to detect bone fractures in medical images using YOLOv8 for object detection and Supervision for evaluation metrics. The pipeline includes training, prediction, data extraction, and performance analysis using precision, recall, and F1-score.

---

## 🧠 Architecture Summary

- **Model**: YOLOv8n (lightweight, fast; can be upgraded to YOLOv8m/l/x)
- **Frameworks**: Ultralytics YOLO, Supervision, OpenCV, Pandas
- **Metrics**: Precision, Recall, F1Score @ IoU=0.5
- **Evaluation**: Based on ground truth YOLO-format labels


---

## ⚙️ Pipeline Steps

### 1. Train the Model

from ultralytics import YOLO

model = YOLO("yolov8n")
model.train(data="data.yaml", epochs=50, imgsz=400, batch=20, patience=20)

### 2. Run Inference
model = YOLO("path/to/best.pt")
results = model.predict("path/to/test/images", save=True)

### 3. Extract Predictions to CSV
Extract bounding boxes, class IDs, and confidence scores
Save to data_bone.csv for further analysis


### 4. Load Ground Truth Labels
Convert YOLO format to xyxy using image dimensions
Create sv.Detections objects for evaluation


### 5. Evaluate Metrics
from supervision.metrics import Precision, Recall, F1Score


These results suggest the model detects some fractures but misses many true positives. Improvements may include using a stronger model (YOLOv8m/l), increasing image resolution, and applying medical-specific augmentations.


## 🚀 Next Steps
- Upgrade to YOLOv8m or YOLOv8l for better accuracy
- Increase imgsz to 640 or higher for more detail
- Apply targeted augmentations (rotation, contrast, zoom)
- Visualize predictions and errors for deeper analysis
- Log metrics across multiple thresholds (e.g., IoU@0.3–0.7)

## 🧪 Author Notes
This project is part of an ongoing effort to build reproducible, modular AI systems for healthcare diagnostics. All code is documented for clarity and onboarding, with a focus on engineering logic and real-world impact.

## 📫 Contact
Feel free to reach out via LinkedIn or GitHub for collaboration or freelance opportunities.
#### \https://www.linkedin.com/in/alireza-sobhani-385134245


```python
