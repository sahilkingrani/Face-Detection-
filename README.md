# 🤖 Smart Face Analysis: MediaPipe + DeepFace

This project is an upgraded real-time computer vision application. It replaces traditional Haar Cascades with **MediaPipe** for robust face tracking and integrates **DeepFace** to analyze the user's emotion and gender in real-time.

## ✨ Features
* **High-Accuracy Tracking:** Uses Google's MediaPipe for stable face detection even in low light or side profiles.
* **Emotion Recognition:** Detects 7 emotional states (Happy, Sad, Angry, Surprise, Neutral, Fear, Disgust).
* **Gender Classification:** Real-time gender prediction displayed above the bounding box.
* **Optimized Performance:** Processes cropped Regions of Interest (ROI) for faster inference.

---

## 📸 How it Works
1. **Frame Capture:** The app accesses the webcam using OpenCV.
2. **Detection:** MediaPipe identifies the face and provides normalized coordinates.
3. **Analysis:** The face is cropped and passed to DeepFace's pre-trained neural networks.
4. **Overlay:** Results are drawn back onto the live video feed.



---

## 🛠️ Setup & Installation

### 1. Prerequisites
Ensure you have **Python 3.8 - 3.11** installed. 

### 2. Install Dependencies
Clone this repository and run the following command to install the required libraries:
```bash
pip install -r requirements.txt
