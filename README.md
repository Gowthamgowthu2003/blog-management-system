# Blog Management System

A Full Stack Blog Application built using Spring Boot and ReactJS with JWT-based authentication and MySQL integration. The application follows a clean layered architecture and demonstrates secure REST API development with modern frontend integration.

---

## 🚀 Tech Stack

**Backend**
- Java, Spring Boot
- Spring Security & JWT Authentication
- JPA / Hibernate
- MySQL

**Frontend**
- ReactJS
- JavaScript
- Tailwind CSS
- Axios (API integration)

---

## 📌 Key Features

- Secure User Registration & Login using JWT
- Create, Read, Update, Delete (CRUD) Blog functionality
- Comment and Like system
- Global Exception Handling
- Structured REST API architecture
- Responsive UI design

---

## 🏗 Architecture Overview

The backend follows a layered architecture:

Controller → Service → Repository → Database

- Controllers handle API requests
- Service layer contains business logic
- Repository layer manages database interaction
- JWT filter secures protected endpoints
- Global exception handler ensures structured error responses

---

## 🔗 Sample API Endpoints

**Authentication**
- POST /api/auth/signup  
- POST /api/auth/login  

**Blogs**
- GET /api/blogs  
- POST /api/blogs  
- PUT /api/blogs/{id}  
- DELETE /api/blogs/{id}  

**Comments & Likes**
- POST /api/comments  
- POST /api/likes  

---

## 📂 Project Structure

backend/ → Spring Boot REST API  
frontend/ → React Application  

---

## ▶ How to Run

### Backend
1. Configure MySQL in `application.properties`
2. Run the Spring Boot application

### Frontend
```bash
npm install
npm run dev
