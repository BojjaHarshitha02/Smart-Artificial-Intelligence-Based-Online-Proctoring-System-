# Smart-Artificial-Intelligence-Based-Online-Proctoring-System-
Developed by Bojja harshitha-237R1A6773   CMR TECHNICAL CAMPUS

The **Smart AI Based Online Proctoring System** is an Artificial Intelligence-powered application that monitors students during online examinations using **Computer Vision** and **Deep Learning (CNN)**. The system analyzes the webcam feed in real time to detect suspicious activities such as **multiple persons, mobile phone usage, abnormal head movement, and facial emotions**, helping maintain the integrity of online examinations.


## Features

* 👤 Real-time face detection
* 👥 Multiple person detection
* 📱 Mobile phone detection
* 😊 Emotion detection (e.g., Angry)
* 🎯 Head pose monitoring
* 📷 Live webcam monitoring
* 📊 CNN model performance evaluation
* ⚠️ Automatic violation detection
* 🖥️ User-friendly GUI
* 📈 Displays Accuracy, Precision, Recall, and F1-Score

---

## Technologies Used

### Programming Language

* Python 3.7

### Libraries

* OpenCV
* TensorFlow / Keras
* NumPy
* Pandas
* Scikit-learn
* Tkinter (GUI)
* Mediapipe (optional)
* YOLO/Object Detection Model (if used)



## Project Structure


Smart-AI-Online-Proctoring-System/
│
├── dataset/                  # Training images and datasets
├── models/                   # Trained CNN model
├── output/                   # Prediction results
├── screenshots/              # Application screenshots
├── gui.py                    # GUI application
├── train_model.py            # CNN model training
├── proctoring.py             # Webcam monitoring
├── emotion_detection.py      # Emotion detection
├── object_detection.py       # Mobile phone/person detection
├── utils.py                  # Utility functions
├── requirements.txt
├── run.bat
└── README.md

## System Requirements

### Hardware

* Intel i3 Processor or above
* 4 GB RAM (8 GB Recommended)
* Webcam
* 2 GB Free Storage

### Software

* Windows 10/11
* Python 3.9+
* Visual Studio Code / PyCharm
* Git (Optional)


## Installation

### Step 1

Clone the repository

```bash
git clone https://github.com/BojjaHashitha02/Smart-AI-Online-Proctoring-System.git
```

### Step 2

Go to the project folder

bash
cd Smart-AI-Online-Proctoring-System

### Step 3

Install dependencies

bash
pip install -r requirements.txt



## How to Run

### Option 1

Run the batch file

```
run.bat
```

### Option 2

Run using Python

```bash
python gui.py
```

---

## Working Procedure

### Step 1

Launch the application.

### Step 2

Click **Generate & Load CNN Model**.

* Loads the trained CNN model.
* Displays model performance.
* Accuracy ≈ **97%**

### Step 3

Click **Webcam Based Proctoring System**.

The webcam starts monitoring the student.

The system detects:

* Face
* Multiple Persons
* Mobile Phone
* Head Movement
* Facial Emotion

### Step 4

If suspicious activity is detected:

* Mobile Phone Found
* Multiple Persons Found
* Abnormal Head Movement
* Suspicious Emotion

The system highlights violations using **bounding boxes** and confidence scores.



## Detection Modules

### Face Detection

Detects whether the candidate is present.

---

### Multiple Person Detection

Raises an alert if more than one person appears.

---

### Mobile Phone Detection

Detects unauthorized mobile phones during the examination.

---

### Emotion Detection

Recognizes emotions such as:

* Angry
* Neutral
* Happy
* Sad

---

### Head Pose Detection

Monitors abnormal head movement indicating possible cheating.

---

## Performance

| Metric    | Value  |
| --------- | ------ |
| Accuracy  | 97.28% |
| Precision | High   |
| Recall    | High   |
| F1-Score  | High   |

---

## Advantages

* Real-time monitoring
* AI-based automatic proctoring
* High detection accuracy
* Less human intervention
* Scalable for large examinations
* Easy-to-use interface
* Improves exam integrity

---

## Future Enhancements

* Eye gaze tracking
* Voice detection
* Browser activity monitoring
* ID card verification
* Face recognition authentication
* Cloud-based report generation
* Live dashboard for administrators
* AI-generated exam reports
* Anti-spoofing (photo/video attack detection)
* Multi-camera support

---

## Applications

* Universities
* Colleges
* Schools
* Online Certification Platforms
* Recruitment Assessments
* Government Competitive Exams
* Corporate Training Programs

---

## Expected Output

* Detects suspicious activities in real time.
* Flags multiple persons and mobile phone usage.
* Monitors emotions and head movement.
* Displays alerts with confidence scores.
* Generates reliable AI-assisted proctoring.

---

## Authors

**Project Title:** Smart AI Based Online Proctoring System

**Developed By:** *(Bojja Harshitha-237R1A6773)*


**Department:** Computer Science & Engineering (Data Science)

**College:** CMR Technical Campus

---

## License

This project is developed for **academic and educational purposes**. You are free to use and modify it for learning and research with proper acknowledgment.
