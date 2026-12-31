<div align="center">

# Gesture Object Vision

[![CI](https://img.shields.io/github/actions/workflow/status/janamirashed/gesture-obj-vision/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/janamirashed/gesture-obj-vision/actions/workflows/ci.yml)
[![Python](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)](https://opencv.org/)

<sub>
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#architecture">Architecture</a> &nbsp;·&nbsp;
<a href="#structure">Structure</a> &nbsp;·&nbsp;
<a href="#run-locally">Run Locally</a>
</sub>

</div>

---

A real-time computer vision system for hand gesture classification and object detection, powered by MediaPipe, TensorFlow, and YOLO11 via FastAPI WebSockets to a React dashboard.

## Overview

Gesture Object Vision combines real-time hand gesture recognition and object tracking in a single dashboard. Live webcam frames stream continuously over a bi-directional WebSocket connection between a FastAPI backend and a React frontend. The backend extracts 21 3D hand landmarks using MediaPipe, normalizes spatial vectors, and predicts hand gestures (`thumbs_up`, `peace`, `heart`, `wave`, `fist`) using a custom Keras neural network. Simultaneously, a concurrent YOLO11 model identifies surrounding objects and returns normalized bounding boxes rendered live on HTML5 canvas overlays.

## Demo


https://github.com/user-attachments/assets/61275753-61e1-44cf-8579-d344b144c1b6


<p align="center">
  <sub>Interface preview: <a href="frontend/public/interface.png">frontend/public/interface.png</a> &nbsp;·&nbsp; Training plot: <a href="model/plots/training_history.png">model/plots/training_history.png</a></sub>
</p>

## Model Training & Validation Performance

<p align="center">
  <img src="model/plots/training_history.png" alt="Model Training Loss and Accuracy History" width="100%" />
</p>

## Features

- Bi-directional WebSocket streaming: real-time request-response loop (`send frame → receive inference`) eliminating frame queue buffering
- MediaPipe feature engineering: extracts 21 3D hand landmarks per frame normalized relative to the wrist for scale and position invariance
- Custom Keras neural network: classifies 5 hand gesture poses (`thumbs_up`, `peace`, `heart`, `wave`, `fist`) with confidence scoring
- Concurrent YOLO11 object detection: detects surrounding desk and room objects (`cell phone`, `cup`, `bottle`, `laptop`, `mouse`, `keyboard`) with normalized bounding boxes
- Gesture hold stabilization (debouncing): rolling 6-frame history queue requiring a pose to be held for ~0.3s to prevent flickering

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Frontend | React 19, Vite, HTML5 Canvas, Vanilla CSS |
| Backend | Python, FastAPI, Uvicorn, WebSockets |
| Machine Learning | TensorFlow, Keras, MediaPipe, Ultralytics YOLO11 |
| Vision Processing | OpenCV, NumPy |

## Architecture

| Component | Technology | Role |
| :--- | :--- | :--- |
| Feature Extractor | MediaPipe Hands | Extracts 21 3D hand joint coordinates `(x, y, z)` per frame |
| Gesture Classifier | Custom Keras MLP | Processes 42 normalized spatial features to predict gesture probabilities |
| Object Detector | YOLO11 | Detects bounding boxes and returns normalized `[0..1]` relative coordinates |
| Streaming Engine | FastAPI WebSockets | Manages continuous bi-directional Base64 frame transport |
| Dashboard UI | React + Canvas API | Renders mirrored video feed, object overlays, and gesture stickers |

## Structure

<details>
<summary><b>View directory tree</b></summary>

```text
gesture-obj-vision/
├── .github/workflows/ci.yml
├── backend/
│   ├── main.py                  # FastAPI entrypoint
│   ├── routes/                  # WebSocket stream & REST inference routes
│   └── utils/                   # Video processing helpers
├── collection/                  # Data collection & preprocessing scripts
├── data/processed/              # Processed landmarks & labels CSVs
├── detection/                   # Gesture & YOLO11 object detectors
├── frontend/
│   ├── package.json
│   ├── public/interface.png     # Web dashboard screenshot
│   └── src/                     # React app, WebSocket hook, canvas drawing
├── model/
│   ├── architecture.py          # Keras MLP definition
│   ├── train.py / evaluate.py   # Training & evaluation scripts
│   ├── plots/training_history.png
│   └── saved_models/            # Trained gesture_classifier.keras
├── requirements.txt
└── start.sh
```

</details>

## Run Locally

**Prerequisites:** Python 3.11+, Node.js 18+, Webcam

**Backend**
```bash
cd backend
source ../venv/bin/activate
PYTHONPATH=.. python main.py
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```
App available at `http://localhost:5173`.

---

<div align="center">
<sub>
<strong>Jana Rashed</strong> &nbsp;·&nbsp;
<a href="https://github.com/janamirashed">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/jana-rashed/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://janamirashed.github.io/my-portfolio/">Portfolio</a>
</sub>
</div>
