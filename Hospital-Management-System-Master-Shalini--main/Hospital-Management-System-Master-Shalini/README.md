# 🏥 Hospital Management System

The **Hospital Management System** is a Java-based desktop application designed to manage hospital operations efficiently. It helps administrators, doctors, and staff manage patient details, appointments, billing, and medical records — all in one place.

---

## 📘 Overview

This project aims to computerize the existing manual hospital management process. It maintains accurate patient data, manages appointments, and generates reports seamlessly.  
Developed using **Java (NetBeans)** and **MySQL Workbench**, it provides a simple, secure, and user-friendly interface.

---

## 🌟 Features

- 🧑‍⚕️ **Doctor Management** – Add, update, and view doctor details  
- 🧍‍♀️ **Patient Management** – Register new patients and maintain medical history  
- 📅 **Appointment Scheduling** – Manage and track doctor appointments  
- 💊 **Medicine & Pharmacy Module** – Handle medicine inventory and issue records  
- 🧾 **Billing System** – Automatic calculation and bill generation  
- 🔐 **User Authentication** – Separate login for Admin, Doctor, and Staff  

---

## ⚙️ Technologies Used

| Category | Technologies |
|-----------|---------------|
| **Programming Language** | Java (JDK 8 / 11 / 17) |
| **IDE** | NetBeans |
| **Database** | MySQL (via MySQL Workbench) |
| **Connectivity** | JDBC (Java Database Connectivity) |
| **Libraries** | MySQL Connector/J |

---

## 🗂️ Database Setup (MySQL Workbench)

1. Open **MySQL Workbench**.  
2. Create a new database (for example):
   ```sql
   CREATE DATABASE hospital_db;
Import your project’s .sql file (if provided) to create tables.

Update your Java database connection in the code (usually in DBConnection.java):

java
Copy code
String url = "jdbc:mysql://localhost:3306/hospital_db";
String user = "root";
String password = "yourpassword";
Connection con = DriverManager.getConnection(url, user, password);
🚀 How to Run the Project (NetBeans)
Open NetBeans IDE.

Go to File → Open Project → select your Hospital Management System project folder.

Make sure the MySQL Connector/J JAR is added:

Right-click the project → Properties → Libraries → Add JAR/Folder

Add the mysql-connector-java-x.x.x.jar file.

Configure the database connection in your code (as shown above).

Click Run Project (F6).

📈 Future Enhancements
💳 Online payment integration

🌐 Cloud-based database support

📲 Mobile app or web portal version

📊 Analytics dashboard for hospital insights

🎯 Project Objective
To digitalize hospital operations, improve patient data management, and provide a reliable and efficient system for healthcare administration.

🧑‍💻 Developer
SHruthi.A.N
📧 shruthinandeesh2020@gmail.com
💼 GitHub Profile : Shruthi-nandeesh

📜 License
This project is open-source and available under the MIT License.

