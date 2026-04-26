# Facial Recognition Attendance System

## Overview

This project is a Facial Recognition Attendance System that detects and recognizes faces using a webcam and automatically records attendance. It is designed to reduce manual work and improve accuracy in attendance tracking.

---

## Features

* Detect multiple faces in real-time
* Register new users (students)
* Recognize known faces
* Automatically mark attendance with date and time
* View attendance records
* Export attendance (CSV / Excel)
* Simple web-based dashboard

---

## Tech Stack

* **Python** – Core programming language
* **OpenCV** – Face detection & image processing
* **face_recognition** – Face encoding & recognition
* **Flask** – Backend API
* **Pandas** – Data handling and attendance records
* **SQLite / PostgreSQL** – Database (later phase)

---

## Setup

### 1. Create Virtual Environment

```bash
python -m venv venv
```

### 2. Activate Environment

```bash
venv\Scripts\activate   # Windows
source venv/bin/activate  # Mac/Linux
```

### 3. Install Dependencies

```bash
pip install opencv-python face_recognition flask pandas
```

---

## Run the Project

```bash
python main.py
```

---

## Project Structure

```
facial-attendance-system/
│── venv/
│── data/                # stored face data
│── attendance/          # attendance records
│── app/                 # backend (Flask)
│── main.py              # main application
│── requirements.txt
│── README.md
```

---

## Workflow

1. Register users with face data
2. Start camera for face detection
3. Recognize faces in real-time
4. Mark attendance automatically
5. Store and view attendance records

---

## Output

* Attendance saved with:

  * Name
  * Date
  * Time

---

## Future Improvements

* Admin login system
* Real-time dashboard UI
* Notifications (email or UI alerts)
* Advanced analytics and reports

---

## Author

Sithara Hansamali
Computer Science Undergraduate

---
