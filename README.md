# Smart Vision Assist - AI Backend Server

AI-powered backend server for **Smart Vision Assist**, an indoor navigation system designed to assist visually impaired users through real-time object detection, relative depth estimation, risk assessment, and voice guidance.

---

## Overview

This repository contains the backend implementation of the Smart Vision Assist project. It receives frames from the Android application, performs AI inference using YOLOv11 and MiDaS, evaluates the surrounding environment through a custom risk assessment algorithm, and returns navigation guidance to the mobile application.

---

## Features

- Real-time indoor object detection using **YOLOv11**
- Relative depth estimation using **MiDaS**
- Multi-factor risk assessment algorithm
- Navigation guidance generation
- FastAPI REST API
- Integration with Android application

---

## System Architecture

```
Android Application
        │
        ▼
     FastAPI Server
        │
        ├── YOLOv11 → Object Detection
        │
        ├── MiDaS → Relative Depth Estimation
        │
        └── Risk Assessment
                │
                ▼
      Navigation Guidance
                │
                ▼
      Text-to-Speech Feedback
```

---

## Technologies Used

- Python
- FastAPI
- PyTorch
- Ultralytics YOLOv11
- MiDaS
- OpenCV
- NumPy

---

## Project Structure

```
IndoorNavigator/
│
├── models/
│   ├── navigation_best.pt
│   ├── yolo11n.pt
│   └── yolo11s.pt
│
├── navigation_server.py
├── navigation_engine.py
├── depth_helper.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/smart-vision-server.git
cd smart-vision-server
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the FastAPI server:

```bash
python navigation_server.py
```

---
## Install MiDaS

Clone the official MiDaS repository inside the project directory:

```bash
git clone https://github.com/isl-org/MiDaS.git
```

Download the pretrained model (`midas_v21_small_256.pt`) and place it in:

```
MiDaS/weights/
```
---

## AI Models

### YOLOv11
Used for detecting indoor objects such as:

- Doors
- Stairs
- People
- Chairs
- Elevators

### MiDaS
Used for estimating the **relative depth** of detected objects to improve navigation and risk assessment.

---

## Risk Assessment

The navigation system evaluates each detected object using five factors:

- Object Position
- Bounding Box Area
- Relative Depth
- Object Type
- Detection Confidence

The final risk score determines the navigation guidance provided to the user.

---

## Performance

The object detection model was fine-tuned using transfer learning on custom indoor datasets.

Training evaluation included:

- Precision
- Recall
- mAP@0.5
- mAP@0.5:0.95
- Training & Validation Loss

The trained model demonstrated stable convergence with no significant overfitting.

---

## Related Project

This backend communicates with the Android application developed for the Smart Vision Assist system.

---

## Author

**Habiba Abouraya**

Computer Science Student

Arab Academy for Science, Technology & Maritime Transport (AASTMT)

GitHub: https://github.com/HabibaAboraya