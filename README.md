# 🔐 JWT Authentication REST API using Spring Boot

This project demonstrates JWT (JSON Web Token) based authentication and authorization using Spring Boot to secure REST APIs.

---

## 📌 Technologies Used
Java  
Spring Boot  
Spring Security  
JWT (JSON Web Token)  
Spring Data JPA (Hibernate)  
MySQL  
Postman  
Apache Tomcat (Embedded Server)  
Eclipse IDE  

---

## 🎯 Aim
To implement JWT authentication and authorize users to access secured APIs.

---

## ⚙️ Project Workflow
Run Spring Boot application → Initialize Tomcat → Connect to database → Store user credentials → Generate JWT token → Access secured APIs using token

---

## 🚀 Tomcat Initialization

<img width="1007" height="279" alt="Screenshot 2026-03-11 095450" src="https://github.com/user-attachments/assets/6573ff9e-1e15-4375-bcfe-ab4336f1ce2d" />


The application started successfully on port **8080** using the embedded Tomcat server.

---

## 🗄️ Database Verification

<img width="435" height="636" alt="Screenshot 2026-03-11 095027" src="https://github.com/user-attachments/assets/89b3772a-cda4-4ab3-acad-76b9c32c8c62" />



The application is connected to MySQL database **jwtauth** and the required tables are available.

---

## 🔑 Insert User Credentials

<img width="647" height="101" alt="Screenshot 2026-03-11 100717" src="https://github.com/user-attachments/assets/d5b8a156-cd5d-480e-a58f-c4bf420f73ce" />



User data is inserted into the database.

---


## 📋 Users Table Data

<img width="445" height="227" alt="Screenshot 2026-03-11 095014" src="https://github.com/user-attachments/assets/2529e9cc-fb49-45f8-a855-95063b37a6d9" />




User credentials are stored in the database and fetched successfully.

---



## 🔐 Generate JWT Token (POST)

<img width="1261" height="736" alt="Screenshot 2026-03-11 094958" src="https://github.com/user-attachments/assets/326f47c3-307b-4fe7-9167-70777d5ca00a" />


### Endpoint
POST http://localhost:8080/api/login

### Request Body (x-www-form-urlencoded)
username=ram  
password=1234  

### Response
JWT token is generated successfully.

---

## 🔓 Access Secured API (GET)

<img width="1260" height="770" alt="Screenshot 2026-03-11 094929" src="https://github.com/user-attachments/assets/e73f1f6a-b4cf-47de-87c0-e851520d7ea6" />


### Header
Authorization: Bearer <JWT_TOKEN>

### Response
Hello! JWT Authentication Successful

---

## 🔗 API Endpoints

| Method | Endpoint        | Description                     |
|--------|---------------|---------------------------------|
| POST   | /api/login     | Generate JWT token              |
| GET    | /api/hello     | Access secured API              |

---

## ✅ Result
JWT authentication was successfully implemented. The user was able to log in, generate a token, and access secured endpoints.

---

## 📚 Learning Outcome
- Implemented JWT authentication using Spring Security  
- Understood token-based authorization  
- Secured REST APIs using Bearer Token  
- Learned how authentication flow works  
- Tested APIs using Postman  

---
