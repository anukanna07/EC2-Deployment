# README – Attendance Management System Deployment on AWS EC2

## Project Overview
The Attendance Management System is a full-stack web application deployed on AWS EC2 using Spring Boot, React, and MariaDB.

The system allows administrators to manage:
- Students
- Teachers
- Subjects
- Departments
- Semesters
- Attendance Records

---

# Technology Stack

| Component | Technology |
|---|---|
| Backend | Spring Boot 3.1.0 |
| Frontend | React |
| Database | MariaDB/MySQL |
| Java Version | Java 17 |
| Build Tool | Maven |
| Cloud Platform | AWS EC2 |
| Process Managers | PM2 and systemd |

---

# Project Architecture

```text
Browser
   ↓
React Frontend (Port 3000)
   ↓
Spring Boot Backend (Port 8080)
   ↓
MariaDB Database
```

---

# AWS Services Used

- Amazon EC2
- Security Groups
- Public IP Address
- Linux Server Environment

---

# Ports Used

| Port | Purpose |
|---|---|
| 3000 | React Frontend |
| 8080 | Spring Boot Backend |
| 22 | SSH |
| 80 | HTTP |
| 443 | HTTPS |

---

# GitHub Repository

```bash
git clone https://github.com/nileshdgaikwad8805/attendance_system.git
```

---

# Installation and Deployment Steps

## 1. Launch EC2 Instance
- Select Amazon Linux 2023
- Choose t2.micro
- Configure Security Groups

---

## 2. Install Required Software

```bash
sudo dnf update -y
sudo dnf install java-17-amazon-corretto -y
sudo dnf install maven -y
sudo dnf install git -y
sudo dnf install mariadb105-server -y
```

---

## 3. Install NodeJS

```bash
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -

sudo dnf install nodejs -y
```

---

## 4. Clone Repository

```bash
git clone https://github.com/nileshdgaikwad8805/attendance_system.git

cd attendance_system
```

---

## 5. Setup Database

```sql
CREATE DATABASE college_attendance_db;

CREATE USER 'attendance_user'@'localhost' IDENTIFIED BY 'Password123';

GRANT ALL PRIVILEGES ON college_attendance_db.* TO 'attendance_user'@'localhost';

FLUSH PRIVILEGES;
```

---

## 6. Build Backend

```bash
mvn clean package -DskipTests
```

---

## 7. Run Backend

```bash
java -jar target/attendance-system-0.0.1-SNAPSHOT.jar
```

---

## 8. Run Frontend

```bash
cd frontend

npm install

npm start
```

---

## 9. Configure PM2

```bash
sudo npm install -g pm2

pm2 start npm --name attendance-frontend -- start

pm2 save

pm2 startup
```

---

## 10. Configure Backend Service

```bash
sudo nano /etc/systemd/system/attendance.service
```

Service File:

```ini
[Unit]
Description=Attendance Management System
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user/attendance_system
ExecStart=/usr/bin/java -jar target/attendance-system-0.0.1-SNAPSHOT.jar
Restart=always

[Install]
WantedBy=multi-user.target
```

---

# Frontend URL

```text
http://PUBLIC_IP:3000
```

---

# Backend URL

```text
http://PUBLIC_IP:8080
```

---

# Default Login Credentials

```text
Username: admin
Password: admin123
```

---

# Useful Commands

## Check PM2 Status

```bash
pm2 list
```

## View Frontend Logs

```bash
pm2 logs attendance-frontend
```

## Check Backend Status

```bash
sudo systemctl status attendance
```

## View Backend Logs

```bash
sudo journalctl -u attendance -f
```

---

# Features

- Student Management
- Teacher Management
- Attendance Tracking
- Role-Based Authentication
- Responsive UI

---

# Conclusion

The Attendance Management System was successfully deployed on AWS EC2 using Spring Boot, React, and MariaDB.

The application is permanently managed using:
- PM2 for frontend
- systemd for backend

The application is accessible through the EC2 Public IP.
