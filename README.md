# 🎓 The Chalkboard Circle

### A Unified Academic Communication and Management Platform

The Chalkboard Circle is a comprehensive, full-stack web-based academic portal developed for the University of Liberal Arts Bangladesh (ULAB). It connects students and teachers through a centralized digital platform that integrates academic communication, resource sharing, online assessments, consultation requests, and complaint management.

Designed with a nostalgic chalkboard-inspired interface, the platform aims to bring the entire university community under one digital roof.

---

## 📌 Project Overview

Traditional academic communication often relies on disconnected platforms, emails, social media groups, and separate learning management systems. This creates difficulties in accessing course materials, communicating with teachers, tracking complaints, and managing academic activities.

The Chalkboard Circle addresses these challenges by combining essential academic services into a single, intuitive, database-driven web application.

---

## ✨ Key Features

### 🔐 Role-Based Authentication

- Student and teacher registration and login
- Password hashing and credential validation
- PHP session-based authentication
- Role-specific dashboards and access control
- Login and logout functionality
- Protection against unauthorized access to restricted features

### 👤 Personalized User Profiles

- Dedicated student and teacher dashboards
- Editable personal and academic information
- Profile picture uploads
- Department, semester, and academic year information
- Personalized biographies
- Database-driven profile updates

### 💬 Real-Time Discussion Portal

- Course-based discussion groups
- Live communication between students and teachers
- Asynchronous message sending and retrieval
- Role-based message identification
- Persistent conversation history
- Dynamic chat updates without full-page reloading

### 📚 Course Materials Library

- Upload and share academic resources
- Separate student and teacher content sections
- Download lecture slides, PDF documents, and study materials
- Centralized academic resource management
- Database-connected material records

### 📝 Interactive Quiz Platform

- Course-specific online assessments
- Teacher-controlled quiz creation
- Multiple-choice questions
- Student quiz participation
- Automatic score calculation
- Immediate result generation
- Course-based performance records

### 🤝 Consultation Management

- Students can request consultations with teachers
- Teachers can view incoming consultation requests
- Centralized storage of consultation records
- Improved academic communication outside the classroom

### 📢 Complaint Management System

- Structured academic and administrative complaint submission
- Identified and anonymous reporting options
- Complaint categorization
- Complaint submission for both students and teachers
- Database-driven complaint storage
- Designed to improve institutional transparency

### 🔍 Global Search Engine

- Search for students and teachers
- Search using names, departments, and course information
- Dynamic search results
- Direct navigation to relevant profiles and academic resources
- Centralized information retrieval

### 🎨 Classroom-Inspired User Interface

- Traditional green chalkboard backgrounds
- Corkboard-inspired discussion panels
- Colorful sticky-note navigation cards
- Consistent visual design across modules
- Distinct student and teacher interfaces

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Styling and user interface design |
| JavaScript | Dynamic functionality and interactivity |
| AJAX | Asynchronous communication and live chat updates |
| PHP | Server-side application logic |
| MySQL | Relational database management |
| Apache | Local web server |
| XAMPP | Local development environment |
| phpMyAdmin | Database administration |

---

## 🏗️ System Architecture

The application follows a three-tier architecture consisting of a presentation layer, application layer, and database layer.

```text
             Students / Teachers
                      |
                      v
          +-----------------------+
          |  Presentation Layer   |
          | HTML, CSS, JavaScript |
          +-----------------------+
                      |
                 HTTP / AJAX
                      |
                      v
          +-----------------------+
          |   Application Layer   |
          |      PHP Backend      |
          +-----------------------+
                      |
          +-----------------------+
          | Authentication        |
          | Profile Management    |
          | Discussion Portal     |
          | Complaint Management  |
          | Quiz Management       |
          | Consultation System   |
          | Resource Sharing      |
          | Global Search         |
          +-----------------------+
                      |
                      v
          +-----------------------+
          |    Database Layer     |
          |        MySQL          |
          +-----------------------+
```

---

## 👥 User Roles and Permissions

| Functionality | Student | Teacher |
|---|---|---|
| Register and log in | ✅ | ✅ |
| Edit personal profile | ✅ | ✅ |
| Participate in discussions | ✅ | ✅ |
| Submit complaints | ✅ | ✅ |
| Anonymous reporting | ✅ | ✅ |
| Search users and courses | ✅ | ✅ |
| Upload course materials | ✅ | ✅ |
| Download course materials | ✅ | ✅ |
| Attempt quizzes | ✅ | — |
| Create quizzes | — | ✅ |
| Request consultations | ✅ | — |
| View consultation requests | — | ✅ |

The system design also includes an administrative role for user management, complaint processing, and system monitoring.

---

## 🗄️ Database Architecture

The system uses a centralized relational database to manage academic information and interactions.

### Core Database Entities

- Users
- Teachers
- Administrators
- Courses
- Course Materials
- Discussion Groups
- Discussion Messages
- Complaints
- Consultations
- Quizzes
- Questions
- Quiz Results

### Database Concepts Applied

- Primary and foreign keys
- Relational database modeling
- CRUD operations
- Parameterized SQL queries
- Data persistence
- Referential integrity
- User authentication and authorization

---

## 📐 Software Engineering and System Design

The project was developed using an iterative, phase-based development methodology.

The system documentation includes:

- Functional requirements analysis
- Non-functional requirements analysis
- Use Case Diagram
- Data Flow Diagram (DFD)
- Entity-Relationship Diagram (ERD)
- Database Class Diagram
- Activity Diagram
- Module-level system design
- Functional testing

---

## ⚙️ Installation and Local Setup

### Prerequisites

- XAMPP
- Apache Web Server
- PHP
- MySQL
- A modern web browser

### Step 1: Clone or Download the Repository

Clone this repository using Git or download the source code as a ZIP file.

### Step 2: Move the Project

Place the project folder inside the XAMPP `htdocs` directory.

```text
C:\xampp\htdocs\chalkboard
```

### Step 3: Start XAMPP

Open the XAMPP Control Panel and start:

- Apache
- MySQL

### Step 4: Configure the Database

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

- Create the required database.
- Import the project's SQL database file if provided, or create the required database tables.
- Update the PHP database connection configuration with your local database credentials.

### Step 5: Run the Application

Open the following URL in your browser:

```text
http://localhost/chalkboard/
```

Register as a student or teacher to explore the platform.

---

## 🔒 Security Features

- Password hashing
- Session-based access control
- Role-based authorization
- Credential validation
- Parameterized database queries
- Form input validation
- Anonymous complaint submission

The current version is an academic prototype and requires additional security hardening before production deployment.

---

## 🎯 Project Objectives

- Centralize academic communication and resource sharing.
- Strengthen student-teacher relationships.
- Reduce dependency on disconnected academic platforms.
- Encourage students to participate in academic discussions.
- Simplify complaint submission and consultation requests.
- Provide accessible online assessments.
- Promote collaboration and institutional transparency.

---

## 🚀 Future Enhancements

- [ ] Real-time notification system
- [ ] Email notification integration
- [ ] Advanced academic performance analytics
- [ ] Comprehensive grade management
- [ ] Mobile application
- [ ] Enhanced administrative dashboard
- [ ] Institutional single sign-on (SSO)
- [ ] Advanced security implementation
- [ ] Cloud deployment
- [ ] University ERP and LMS integration
- [ ] Database performance optimization
- [ ] Advanced quiz formats and assessment tools

---

## 💡 Skills Demonstrated

- Full-Stack Web Development
- Software Engineering
- Relational Database Management
- Backend Development with PHP
- Frontend Development
- UI/UX Design
- Asynchronous Web Communication
- Authentication and Authorization
- Requirements Engineering
- System Architecture
- Software Testing and Debugging

---

## 🎓 Academic Project Information

| Field | Details |
|---|---|
| Project | The Chalkboard Circle |
| Course | CSE2200 — Design Project I |
| Semester | Fall 2025 |
| Institution | University of Liberal Arts Bangladesh (ULAB) |
| Department | Computer Science and Engineering |
| Supervisor | Wahida Ferdose Urmi |
| Project Type | Full-Stack Academic Management Portal |
| Status | Functional Academic Prototype |

---

## 👩‍💻 Developer

### Zinnatun Tasnim

Computer Science and Engineering  
University of Liberal Arts Bangladesh

Developed as part of the CSE2200 Design Project I coursework.

---

## 🌟 Project Vision

The Chalkboard Circle is more than an academic management portal. It is an initiative to create a connected, collaborative, and transparent university community where students and teachers can communicate, share knowledge, resolve concerns, and grow together.

### Bringing the entire academic community under one digital roof. 🎓
