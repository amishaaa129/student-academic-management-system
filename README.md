# Student Academic Management System

A Java-based Student Academic Management System designed to manage students, faculty, courses, subjects, and academic operations through a role-based console application.

## Features

### 1. User Authentication

- User login and authentication.
- Role-based access for Admin, Faculty, and Students.
- Separate dashboards for different user roles.

### 2. Student Management

- Register new students.
- View all registered students.
- Search students using roll numbers.
- Delete student records.

### 3. Faculty Management

- Register faculty members.
- View faculty records.
- Search faculty using faculty codes.
- Delete faculty records.

### 4. Course Management

- Add new courses.
- View available courses.
- Search courses using course codes.
- Delete courses.

### 5. Subject Management

- Add subjects.
- View all subjects.
- Search subjects using subject codes.
- Delete subjects.

### 6. Academic Operations

- Assign faculty to subjects.
- Register students for subjects.
- Add and view timetable entries.
- Post and view college notices.

## Technologies Used

- Java 17
- Maven
- MySQL
- JDBC (MySQL Connector/J)

## Project Structure

```text
student-academic-management-system/
│
├── src/
│   └── main/
│       ├── java/com/college/
│       │   ├── config/
│       │   ├── controller/
│       │   ├── dao/
│       │   ├── exception/
│       │   ├── model/
│       │   ├── service/
│       │   ├── util/
│       │   ├── CreateAdmin.java
│       │   └── Main.java
│       │
│       └── resources/
│           └── db.properties
│
├── pom.xml
└── README.md
```

## Prerequisites

Make sure you have installed:

- JDK 17 or later
- Apache Maven
- MySQL Server
- An IDE such as IntelliJ IDEA or VS Code

## Database Configuration

1. Configure your MySQL database.
2. Update the database connection settings in `src/main/resources/db.properties`.
3. Use your own database URL, username, and password.
4. Ensure that database credentials are not committed to version control.

Example configuration:

```properties
db.url=jdbc:mysql://localhost:3306/your_database
db.username=your_username
db.password=your_password
```

The required database and tables must be configured before running the application.

## How to Build

Clone the repository:

```bash
git clone <repository-url>
```

Navigate
