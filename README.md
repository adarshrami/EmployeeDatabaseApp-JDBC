## 🧑‍💻 Employee Database App (Java JDBC)

A simple Java console-based application that connects to a MySQL database using JDBC and allows performing basic CRUD (Create, Read, Update, Delete) operations on an Employee table.

---

## 📘 Overview

This project demonstrates how to:

Establish a connection between Java and MySQL using JDBC.

Use PreparedStatement and ResultSet for safe and efficient SQL operations.

Perform CRUD operations — Add, View, Update, and Delete employees.

Handle SQL exceptions and prevent SQL Injection.

---

## 🧠 Key Concepts

JDBC Connectivity

PreparedStatement

ResultSet

CRUD Operations

SQL Exception Handling

---

## ⚙️ Technologies Used

Java 21

MySQL 8+

JDBC Driver (MySQL Connector/J)

IntelliJ IDE

---

## 🗄️ Database Setup

Run these SQL commands in your MySQL terminal or workbench before executing the app:
CREATE DATABASE employeeDb;

USE employeeDb;

CREATE TABLE employee (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    department VARCHAR(100),
    salary DOUBLE
);

## Update your MySQL credentials inside ConnectionProvider.java
"jdbc:mysql://localhost:3306/employeeDb",
"root",
"your_password"

---
## 📸 Screenshot
<img width="624" height="674" alt="image" src="https://github.com/user-attachments/assets/5dbc5cca-a5f9-4780-bc49-88fb951090e3" />
<img width="372" height="624" alt="image" src="https://github.com/user-attachments/assets/97dad0e7-c3df-473f-ad46-c97186e3ac47" />
<img width="333" height="237" alt="image" src="https://github.com/user-attachments/assets/5d45fb9b-5784-4257-b3f8-1221dcc8123a" />

