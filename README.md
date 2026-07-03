# Smart Vision Assist - Server

## Overview

Smart Vision Assist is an AI-powered indoor navigation system designed to assist visually impaired users. This repository contains the backend server responsible for object detection, depth estimation, risk assessment, and navigation guidance.

## Features

- Real-time object detection using YOLOv11
- Relative depth estimation using MiDaS
- Risk Assessment Algorithm
- Navigation Guidance Generation
- FastAPI REST API

## Technologies

- Python
- FastAPI
- PyTorch
- Ultralytics YOLOv11
- MiDaS
- OpenCV

## Project Structure

```
├── models/
├── MiDaS/
├── navigation_server.py
├── navigation_engine.py
├── depth_helper.py
├── requirements.txt
```

## Run

```bash
pip install -r requirements.txt
python navigation_server.py
```

## Author

**Habiba Abouraya**