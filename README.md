# Object, Face & Eye Detection System

## 📌 Overview

The Object, Face & Eye Detection System is a Computer Vision project developed using Python and OpenCV. The system detects objects, human faces, and eyes in real-time through a webcam or image input. It utilizes pre-trained Haar Cascade Classifiers and OpenCV image processing techniques to identify and highlight detected features with bounding boxes.

This project demonstrates the practical application of image processing and computer vision technologies in surveillance systems, security applications, attendance systems, and human-computer interaction.

---

## 🚀 Features

* Real-time face detection
* Real-time eye detection
* Object detection using OpenCV
* Webcam and image support
* Bounding box visualization
* Fast and lightweight implementation
* Easy-to-use interface

---

## 🛠️ Technologies Used

* Python
* OpenCV
* NumPy
* Haar Cascade Classifiers

---

## 📂 Project Structure

```bash
Object_Face_Eye_Detection_System/
│
├── haarcascade_frontalface_default.xml
├── haarcascade_eye.xml
├── object_detection.py
├── face_eye_detection.py
├── requirements.txt
├── README.md
└── images/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Princexhy07/Object_-_Face_-_Eye_Detection_System.git
cd Object_-_Face_-_Eye_Detection_System
```

### 2. Create a Virtual Environment

```bash
python -m venv env
```

### 3. Activate the Environment

#### Windows

```bash
env\Scripts\activate
```

#### Linux / Mac

```bash
source env/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

Run the detection system:

```bash
python face_eye_detection.py
```

or

```bash
python object_detection.py
```

Press **Q** to quit the webcam window.

---

## 📸 How It Works

1. Captures frames from webcam.
2. Converts frames to grayscale.
3. Loads Haar Cascade classifiers.
4. Detects faces and eyes.
5. Draws bounding rectangles around detected regions.
6. Displays the processed frame in real time.

---

## 🎯 Applications

* Security and Surveillance
* Biometric Systems
* Smart Attendance Systems
* Human-Computer Interaction
* Driver Monitoring Systems
* Research and Learning in Computer Vision

---

## 📈 Future Enhancements

* Deep Learning based object detection (YOLO)
* Face recognition integration
* Emotion detection
* Mask detection
* Attendance management system
* Multiple object tracking

---

## 🤝 Contributing

Contributions are welcome. Feel free to fork the repository, create a feature branch, and submit a pull request.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Raghabendra Chaudhary**

GitHub: https://github.com/Princexhy07
