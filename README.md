# Monocular Depth Estimation using MiDaS & FaceMesh

This project implements **real-time monocular depth estimation** using a single RGB camera.  
It combines **MiDaS** for depth map generation and **MediaPipe FaceMesh** for face-aware depth analysis.

---

## 🔍 Overview

The system estimates relative depth from live camera frames using a deep learning model, without requiring stereo cameras or depth sensors.  
FaceMesh is used to detect facial landmarks, enabling depth understanding focused on human faces.

---

## ✨ Features

- Real-time **monocular depth estimation**
- Depth map generation using **MiDaS**
- Face landmark detection using **MediaPipe FaceMesh**
- Single camera (RGB) input
- Low-latency inference suitable for live video

---

## 🛠️ Tech Stack

- **Language:** Python  
- **Depth Model:** MiDaS  
- **Face Detection:** MediaPipe FaceMesh  
- **Computer Vision:** OpenCV  
- **Framework:** PyTorch  

---

## ⚙️ How It Works

1. Capture live frames from a monocular RGB camera  
2. Generate depth maps using MiDaS  
3. Detect facial landmarks using FaceMesh  
4. Map relative depth values around facial regions  

---

## 📌 Notes

- Depth values are **relative**, not absolute distance
- Accuracy depends on lighting and camera quality
- Designed for real-time visualization and analysis

---

## 👤 Author

**Harsh Verma**  
Software Engineer | Computer Vision  

- GitHub: https://github.com/Harshverma893  
- LinkedIn: https://www.linkedin.com/in/harsh-verma-4a630a1ba  
