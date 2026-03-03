# -AI-Assessment-Monitoring-System
# 🤖 AI Assessment Monitoring System

An AI-powered real-time proctoring system designed to monitor candidates during online assessments using computer vision and deep learning.

The system uses YOLOv8 for object detection and pose estimation to identify suspicious activities such as excessive head movement, phone usage, multiple persons in frame, and candidate absence.

---

## 🚀 Features

* 🎯 **Head Movement Detection**

  * Detects excessive left/right head turns using pose keypoints
  * Flags abnormal movement behavior

* 📱 **Mobile Phone Detection**

  * Detects presence of phones using object detection
  * Tracks repeated phone usage events

* 👥 **Multiple Person Detection**

  * Detects more than one person in frame
  * Automatically terminates session if triggered

* 🚫 **Candidate Absence Monitoring**

  * Detects if candidate leaves camera view
  * Triggers alert if absent for more than 10 seconds

* 📊 **Risk Scoring System**

  * Dynamic session-based risk accumulation
  * Real-time monitoring metrics displayed on screen

---

## 🛠 Technologies Used

* Python 3.x
* OpenCV
* Ultralytics YOLOv8
* PyTorch
* NumPy

---

## 🧠 AI Models Used

* `yolov8n.pt` → Object detection (person, phone)
* `yolov8n-pose.pt` → Pose estimation (head direction tracking)

---

## 📂 Project Structure

```
AI-Assessment-Monitoring-System/
│
├── NewTask.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/AI-Assessment-Monitoring-System.git
cd AI-Assessment-Monitoring-System
```

### 2️⃣ Create Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

```bash
python NewTask.py
```

Press **Q** to exit the monitoring session.

---

## 📋 Monitoring Rules

The system will terminate the session if:

* Head turns exceed threshold (≥ 8 movements)
* Phone detected more than 3 times
* Multiple persons detected
* Candidate absent for 10+ seconds

---

## 📸 Output Display

The live camera feed displays:

* Head Turn Count
* Number of Persons Detected
* Phone Detection Events
* Accumulated Risk Score

---

## 🎯 Use Cases

* Online Examinations
* Remote Interviews
* Certification Proctoring
* Secure Skill Assessments
* AI-based Behavioral Monitoring

---

## ⚠️ Disclaimer

This system is designed for academic and experimental purposes.
Performance may vary depending on lighting conditions, camera quality, and hardware.

---

## 📌 Future Improvements

* Eye gaze tracking
* Face recognition authentication
* Audio-based cheating detection
* Web dashboard for monitoring
* Database logging system
* Cloud deployment support

---

## 👨‍💻 Author

Developed as an AI-powered assessment monitoring solution using computer vision.

---

⭐ If you find this project useful, consider giving it a star!
