# Real-Time Object Detection on Raspberry Pi 4 using YOLOv5 & OpenCV DNN

## Overview

This project demonstrates real-time object detection on a Raspberry Pi 4 using the Raspberry Pi Camera, OpenCV DNN, and a YOLOv5 ONNX model. The application is implemented in Modern C++ and performs CPU-based inference without relying on Python.

---

## Features

- Modern C++ (C++17)
- Raspberry Pi Camera Module
- OpenCV DNN
- YOLOv5 ONNX Model
- Real-Time Object Detection
- CPU Inference
- GStreamer Camera Pipeline

---

## Hardware

- Raspberry Pi 4
- Raspberry Pi Camera Module

---

## Software

- Raspberry Pi OS
- OpenCV 4.x
- GStreamer
- C++17

---

## Project Files

```
README.md
yolov5.cpp
yolov5n.onnx
coco.names
requirements.txt
```

---

## Build

```bash
g++ yolov5.cpp -o yolov5 $(pkg-config --cflags --libs opencv4)
```

---

## Run

```bash
./yolov5
```

---

## Camera Pipeline

```cpp
libcamerasrc ! videoconvert ! appsink
```

---

## Future Improvements

- FPS Counter
- YOLOv8 Support
- TensorRT Acceleration
- Multi-threaded Inference

---

## Author
Jeena George

**Jeena George**

Embedded Systems | Modern C++ | Embedded AI
