# Tuition Management System

A web-based Tuition Management System developed to simplify the management of students, tutors, classes, schedules, and payments. The system provides separate functionalities for administrators, tutors, and students, making tuition management more efficient and organized.

---

## Features

### Admin
- Admin Login
- Dashboard
- Manage Students
- Manage Tutors
- Manage Courses
- Manage Class Schedules
- Manage Payments
- Generate Reports

### Tutor
- Tutor Profile Management
- View Assigned Classes
- View Schedule
- Salary Calculation
- Tutor Dashboard

### Student
- Student Registration
- Student Login
- View Available Courses
- Enroll in Classes
- View Class Schedule
- View Payment Details

---

## Technologies Used

- Java
- JSP (Java Server Pages)
- Jakarta Servlet
- Maven
- MySQL
- HTML5
- CSS3
- JavaScript
- Bootstrap

---

## Project Structure

```
TutionManagementSystem/
│── src/
│   ├── main/
│   ├── test/
│── pom.xml
│── README.md
│── .gitignore
```

---

## Requirements

- Java JDK 17 or above
- Apache Maven
- MySQL Server
- Apache Tomcat 10+
- IntelliJ IDEA / Eclipse

---

## Database Setup

1. Create a MySQL database.

```sql
CREATE DATABASE tuition_management;
```

2. Import the provided SQL file.

3. Update the database connection settings.

Example:

```java
URL = jdbc:mysql://localhost:3306/tuition_management
Username = root
Password = your_password
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YourUsername/TutionManagementSystem.git
```

Go to the project directory:

```bash
cd TutionManagementSystem
```

Build the project:

```bash
mvn clean install
```

Deploy the generated WAR file to Apache Tomcat and start the server.

Open your browser:

```
http://localhost:8080/TutionManagementSystem
```

---

## Screenshots

You can add screenshots here.

- Home Page
- Login Page
- Admin Dashboard
- Tutor Dashboard
- Student Dashboard

---

## Future Enhancements

- Online Payment Gateway
- Email Notifications
- SMS Notifications
- Attendance Management
- QR Code Student ID
- Mobile Responsive Design

---

## Developed By

**Thinam Selvara**

Bachelor of Information Technology (BIT)

---

## License

This project is developed for educational purposes only.