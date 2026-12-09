
# Student Field Request Management System (SFRMS)

A Web-Based System for Managing Student Field Placement Requests.

## 1. Project Overview

The Student Field Request Management System (SFRMS) is a web-based information management system designed to simplify and improve the process of managing student field placement requests.

The system provides a centralized platform where students can register, log in, view organizations offering field placement opportunities, submit placement requests and track their application status.

Administrators can manage students, organizations, field sessions, placement opportunities and student applications.

## 2. Project Objectives

- Develop student registration and login functionality.
- Allow students to manage their profiles.
- Enable students to view organizations offering field opportunities.
- Allow administrators to manage organizations and field sessions.
- Enable students to submit placement requests online.
- Allow administrators to approve or reject applications.
- Enable students to track their application status.
- Generate reports about students, organizations and applications.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Web page structure |
| CSS3 | Website styling |
| JavaScript | Frontend interactions |
| PHP | Backend development |
| MySQL | Database management |
| Apache | Web server |
| XAMPP | Local development environment |
| Git | Version control |
| GitHub | Source code management |

## 4. System Users

### Student
- Register and log in.
- Manage personal profile.
- View organizations.
- Search available field opportunities.
- Submit field placement requests.
- Track application status.
- Receive notifications.

### Administrator
- Log in to the administration dashboard.
- Manage student records.
- Manage organizations.
- Manage field sessions.
- Publish placement opportunities.
- Review student applications.
- Approve or reject requests.
- Generate application reports.

## 5. Main System Modules

1. User Registration and Authentication
2. Student Profile Management
3. Organization Management
4. Field Session Management
5. Field Opportunity Management
6. Field Request Submission
7. Application Approval and Rejection
8. Request Tracking
9. Notification Management
10. Reporting and Analytics

## 6. Database Design

Database Name: `student_field_request_db`

The proposed database contains eight main tables:

1. users
2. students
3. administrators
4. organizations
5. field_sessions
6. field_opportunities
7. field_requests
8. notifications

## 7. Installation and Setup

Follow these steps to run the project locally.

### Requirements

- XAMPP
- PHP
- MySQL
- Visual Studio Code
- Web browser

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/student-field-request-system.git
```

### Step 2: Move the Project

Move the project folder into the XAMPP `htdocs` directory.

Example:

```text
C:/xampp/htdocs/student-field-request-system/
```

### Step 3: Start XAMPP

Start the following services:

- Apache
- MySQL

### Step 4: Create the Database

Open phpMyAdmin:

```text
http://localhost/phpmyadmin
```

Create a database named:

```text
student_field_request_db
```

Import the SQL file from the project's `database` folder when it is available.

### Step 5: Configure Database Connection

Update the database configuration file:

```text
config/database.php
```

### Step 6: Run the Application

Open your browser and visit:

```text
http://localhost/student-field-request-system/
```

## 8. Project Folder Structure

```text
student-field-request-system/
│
├── index.php
├── login.php
├── register.php
├── logout.php
│
├── config/
│   └── database.php
│
├── student/
├── admin/
├── includes/
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
└── database/
    └── student_field_request_db.sql
```

## 9. Security Features

The proposed system will implement:

- Secure password hashing.
- User authentication.
- Role-based access control.
- PHP prepared statements.
- Input validation.
- Secure session management.
- Database backup and recovery.

## 10. Future Improvements

- Email and SMS notifications.
- Organization representative accounts.
- Mobile application integration.
- Automatic placement recommendations.
- Application document uploads.
- Digital acceptance letters.
- Maps showing organization locations.
- Integration with institutional student information systems.

## 11. Project Status

**Development in Progress**

This project is being developed as an academic software development project.

## 12. Author

**Project:** Student Field Request Management System

**Project Type:** Academic Software Development Project

**Frontend:** HTML, CSS, JavaScript

**Backend:** PHP

**Database:** MySQL

---

© 2026 Student Field Request Management System. All Rights Reserved.
