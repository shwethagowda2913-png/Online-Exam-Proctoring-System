# 🎓 Online Exam Proctoring System

An intelligent desktop application developed using **Python** that enables secure online examinations through automated monitoring and proctoring. The system provides user authentication, conducts online exams, monitors candidates using a webcam, and automatically evaluates objective-type questions.

---

## 📌 Table of Contents

- Overview
- Features
- Technology Stack
- Project Structure
- System Workflow
- Installation
- Usage
- Future Enhancements
- Author
- License

---

# 📖 Overview

The **Online Exam Proctoring System** is designed to make online examinations more secure and reliable by integrating computer vision with an easy-to-use examination platform.

The application authenticates students, presents multiple-choice questions, monitors candidates through a webcam during the examination, and automatically calculates the final score.

This project aims to minimize malpractice during online examinations while providing a smooth examination experience.

---

# ✨ Features

## 👤 User Authentication

- Student Registration
- Secure Login
- User Data Management
- Authentication Validation

## 📝 Examination Module

- Multiple Choice Questions (MCQs)
- Random Question Generation
- Timer-Based Examination
- Automatic Submission
- Instant Result Generation

## 🎥 Online Proctoring

- Live Webcam Monitoring
- Continuous Video Capture
- Suspicious Activity Monitoring
- Secure Examination Environment

## 📊 Result Management

- Automatic Evaluation
- Score Calculation
- Student Performance Display

---

# 🛠 Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| GUI Framework | Tkinter |
| Computer Vision | OpenCV |
| Image Processing | Pillow (PIL) |
| Data Processing | Pandas |
| Database | JSON, Excel |
| IDE | Visual Studio Code |

---

# 📂 Project Structure

```text
Online-Exam-Proctoring-System/
│
├── main.py
├── users.json
├── user_login_data.json
├── login_data.xlsx
├── users.xlsx
├── mcq.xlsx
├── data.xlsx
├── new_background.jpg
├── Collegelogo3.jpg
├── README.md
├── requirements.txt
└── screenshots/
```

---

# 🔄 System Workflow

```text
Student Registration/Login
            │
            ▼
      Authentication
            │
            ▼
      Start Examination
            │
            ▼
     Webcam Monitoring
            │
            ▼
     Answer Submission
            │
            ▼
   Automatic Evaluation
            │
            ▼
      Result Generation
```

---

# ⚙️ Installation

### Clone the Repository

```bash
git clone https://github.com/shwethagowda2913-png/Online-Exam-Proctoring-System.git
```

### Navigate to the Project

```bash
cd Online-Exam-Proctoring-System
```

### Install Dependencies

```bash
pip install opencv-python
pip install pillow
pip install pandas
pip install openpyxl
```

Or install everything together:

```bash
pip install opencv-python pillow pandas openpyxl
```

### Run the Application

```bash
python main.py
```

---

# 🚀 Usage

1. Register as a new user.
2. Log in using your credentials.
3. Start the examination.
4. Answer the displayed MCQs.
5. The webcam monitors the candidate throughout the exam.
6. Submit the exam before the timer expires.
7. View the final score instantly.

---

# 📸 Screenshots

Add screenshots of your application here.

```
screenshots/
├── Home.png
├── Login.png
├── Register.png
├── Exam.png
└── Result.png
```

---

# 🎯 Applications

- Online College Examinations
- School Assessments
- Recruitment Tests
- Certification Exams
- Distance Learning Platforms
- Skill Assessment Systems

---

# 🚀 Future Enhancements

- Face Recognition Authentication
- AI-Based Cheating Detection
- Eye Movement Tracking
- Head Pose Detection
- Voice Detection
- Cloud Database Integration
- Admin Dashboard
- Email Result Notification
- Mobile Application Support

---

# 📋 Requirements

- Python 3.x
- OpenCV
- Pillow
- Pandas
- OpenPyXL
- Tkinter

Install using:

```bash
pip install -r requirements.txt
```

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Added new feature"
```

4. Push the branch.

```bash
git push origin feature-name
```

5. Create a Pull Request.

---

# 👩‍💻 Author

**Shwetha Gowda*

GitHub: https://github.com/shwethagowda2913-png

---

# 📜 License

This project is developed for **educational and academic purposes**.

---

# 🙏 Acknowledgements

- Python Documentation
- OpenCV Documentation
- Tkinter Documentation
- Pandas Documentation
- Open Source Community

---

# ⭐ Support

If you found this project useful:

⭐ Star this repository

🍴 Fork the repository

📢 Share it with others

Your support motivates future improvements and open-source contributions.
