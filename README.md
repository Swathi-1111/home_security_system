
# 🏠 AI-Powered Home Security System

> **Real-Time Intelligent Home Surveillance using Python, Flask and OpenCV**

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Flask](https://img.shields.io/badge/Flask-Web_Framework-black)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## 📌 Overview

The AI-Powered Home Security System is a real-time surveillance application that monitors a home environment using a webcam and computer vision techniques. The system continuously analyzes video frames to identify suspicious activity and environmental risks such as motion, smoke, door status, and window conditions.

This project demonstrates practical software engineering skills including backend development, REST APIs, image processing, real-time streaming, and computer vision.

---

## 🎯 Problem Statement

Traditional CCTV systems only record video and require humans to monitor footage.

Challenges include:

- Delayed response to security incidents
- Continuous manual monitoring
- Lack of intelligent detection
- Limited real-time alerts

---

## 💡 Proposed Solution

Develop an intelligent surveillance system capable of:

- Detecting movement
- Monitoring door status
- Monitoring window conditions
- Detecting smoke-like conditions
- Providing live camera streaming
- Returning detection results through Flask APIs

---

## ⭐ Features

- Real-time webcam streaming
- Motion detection
- Door monitoring
- Window monitoring
- Smoke detection
- Video upload support
- REST API endpoints
- Web dashboard

---

## 🏗️ System Architecture

```text
Camera
   │
   ▼
Flask Server
   │
   ▼
Video Frame Capture
   │
   ▼
OpenCV Processing
   │
   ├── Motion Detection
   ├── Door Detection
   ├── Window Detection
   └── Smoke Detection
   │
   ▼
JSON Response
   │
   ▼
Web Dashboard
```

---

## 🧠 Computer Vision Methodology

The project primarily uses **rule-based computer vision** instead of deep learning.

### Motion Detection
- Frame differencing
- Grayscale conversion
- Thresholding
- Contour detection

### Door Detection
- HSV color thresholding
- Region analysis

### Window Detection
- Brightness and intensity analysis

### Smoke Detection
- Blur estimation
- Laplacian variance
- Visibility analysis

---

## 🛠️ Technology Stack

| Layer | Technology |
|--------|------------|
| Programming Language | Python |
| Framework | Flask |
| Computer Vision | OpenCV |
| Numerical Computing | NumPy |
| Frontend | HTML, CSS, JavaScript |
| APIs | REST |
| Streaming | Webcam |

---

## 📂 Typical Project Structure

```text
home_security_system/
│
├── app.py
├── templates/
├── static/
├── uploads/
├── requirements.txt
├── README.md
└── ...
```

---

## ⚙️ Installation

```bash
git clone https://github.com/Swathi-1111/home_security_system.git

cd home_security_system

python -m venv venv

# Windows
venv\Scripts\activate

pip install -r requirements.txt

python app.py
```

Open:

http://127.0.0.1:5000

---

## 🔄 Workflow

1. Start Flask server.
2. Capture webcam frames.
3. Process frames using OpenCV.
4. Detect motion and environmental conditions.
5. Send results to frontend.
6. Display alerts in real time.

---

## 📡 API Overview

| Endpoint | Description |
|----------|-------------|
| / | Home page |
| /video_feed | Live video stream |
| /upload | Upload video |
| Other Flask routes | Sensor monitoring and status updates |

---

## 🧪 Software Engineering Methodology

- Requirement Analysis
- System Design
- Implementation
- Testing
- Evaluation
- Deployment
- Future Enhancement

---

## 🚀 Future Enhancements

- YOLO object detection
- Face recognition
- Fire detection using deep learning
- Mobile application
- Email & SMS alerts
- IoT sensors
- Raspberry Pi deployment
- Cloud storage
- Multi-camera support

---

## 💼 Skills Demonstrated

- Python Development
- Flask Backend
- REST APIs
- OpenCV
- Computer Vision
- Image Processing
- Real-Time Systems
- Problem Solving
- Software Engineering
- Git & GitHub

---

## 🇯🇵 Why This Project Matters

This repository demonstrates practical knowledge in:

- Backend application development
- Computer vision fundamentals
- Real-time video processing
- API development
- Software architecture
- Engineering documentation

It is designed as a portfolio project for Software Engineer, AI Engineer, Computer Vision Engineer, and Python Developer roles.

---

## 📄 License

MIT License

---

## 👩‍💻 Author

**Swathi**

AI & Machine Learning Engineer

GitHub: https://github.com/Swathi-1111

---

⭐ If you found this project useful, consider giving it a star on GitHub.
