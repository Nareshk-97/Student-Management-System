# 🎓 Student Management System

### A Django-Based Web Application for Streamlined Student and Mentor Management

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.11+-blue?logo=python](https://img.shields.io/badge/Python-3.11+-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Django-5.2-green?logo=django](https://img.shields.io/badge/Django-5.2-green?logo=django)" />   \<img src="[https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white](https://img.shields.io/badge/HTML5-E34F26?logo=html5\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white](https://img.shields.io/badge/CSS3-1572B6?logo=css3\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Cloudinary-Image%20Storage-blue?logo=cloudinary](https://img.shields.io/badge/Cloudinary-Image%20Storage-blue?logo=cloudinary)" />   \<img src="[https://img.shields.io/badge/Status-Active-success](https://img.shields.io/badge/Status-Active-success)" /> \</p>

---

## 📌 Overview

The **Student Management System** is a web-based application developed using Python and Django to simplify and organize student-related information and mentor management.

The application follows a modular architecture, separating account management, student operations, and mentor-related functionality into dedicated Django applications.

It aims to provide a centralized platform for organizing academic information, managing user interactions, and improving the overall efficiency of student management activities.

---

## ✨ Key Modules

### 👤 Account Management

- Dedicated account management module.
- Organized user-related functionality.
- Centralized account handling.

### 🎓 Student Management

- Dedicated student management module.
- Structured organization of student-related information.
- Centralized student data management.

### 👨‍🏫 Mentor Management

- Separate mentor management module.
- Organized mentor-related functionality.
- Integration with the overall management system.

### ☁️ Cloud Media Management

- Cloudinary integration for media storage.
- Django Cloudinary Storage support.
- Simplified cloud-based media handling.

---

## 🛠️ Technology Stack

| Category                  | Technologies  |
| ------------------------- | ------------- |
| Programming Language      | Python        |
| Backend Framework         | Django        |
| Frontend                  | HTML5, CSS3   |
| Media Storage             | Cloudinary    |
| Image Processing          | Pillow        |
| Server                    | Gunicorn      |
| Static File Management    | WhiteNoise    |
| Environment Configuration | Python-dotenv |
| Version Control           | Git & GitHub  |

---

## 📂 Project Structure

```text
Student-Management-System/
│
├── accounts/
│   └── Account management module
│
├── config/
│   └── Django project configuration
│
├── mentors/
│   └── Mentor management module
│
├── students/
│   └── Student management module
│
├── static/
│   └── css/
│       └── Stylesheets
│
├── templates/
│   └── HTML templates
│
├── .gitignore
├── manage.py
└── requirements.txt
```

---

## ⚙️ Installation & Setup

Follow these instructions to run the application locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Nareshk-97/Student-Management-System.git
```

### 2. Navigate to the Project Directory

```bash
cd Student-Management-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### 7. Create a Superuser

```bash
python manage.py createsuperuser
```

### 8. Run the Development Server

```bash
python manage.py runserver
```

### 9. Open the Application

Visit:

```text
http://127.0.0.1:8000/
```

Django Admin:

```text
http://127.0.0.1:8000/admin/
```

---

## 📦 Dependencies

The project uses the following major dependencies:

- Django
- Cloudinary
- Django Cloudinary Storage
- Pillow
- Gunicorn
- Python-dotenv
- WhiteNoise

All dependencies are listed in `requirements.txt`.

---

## 🎯 Project Objectives

- Develop a centralized student management platform.
- Implement modular application architecture using Django.
- Organize student, mentor, and account-related operations.
- Integrate cloud-based media storage.
- Strengthen practical knowledge of Python web development.
- Understand Django's application structure and backend development workflow.

---

## 🚀 Future Enhancements

- Advanced role-based access control.
- Student attendance management.
- Academic performance tracking.
- Course and subject management.
- Mentor-student assignment functionality.
- Dashboard with analytical insights.
- Automated notifications and reporting.

---

## 💡 What I Learned

Through this project, I gained practical experience in:

- Building web applications using Python and Django.
- Structuring projects with multiple Django applications.
- Working with Django configurations and database migrations.
- Integrating third-party cloud storage services.
- Managing static files and media resources.
- Understanding backend application architecture.

---

## 👨‍💻 Developer

**Naresh K.**

Python Full Stack Developer | Aspiring Software Engineer

- GitHub: [@Nareshk-97](https://github.com/Nareshk-97)
- Project Repository: [Student Management System](https://github.com/Nareshk-97/Student-Management-System)

---

\<p align="center">
&#x20; \<b>Designed and Developed with Python & Django ❤️\</b>
&#x20; \<br>
&#x20; If you find this project interesting, consider giving it a ⭐.
\</p>
