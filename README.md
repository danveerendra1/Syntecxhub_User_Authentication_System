![Node.js](https://img.shields.io/badge/Node.js-Backend-green) 
![Express.js](https://img.shields.io/badge/Express.js-Framework-black)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-green)
![JWT](https://img.shields.io/badge/JWT-Authentication-blue)
![License](https://img.shields.io/badge/License-Educational-orange)
# 🔐 User Authentication System

A secure RESTful Authentication API built with Node.js, Express.js, MongoDB Atlas, Mongoose, bcryptjs, and JWT. This project was developed as part of the Week 2 Back-End Development Internship Task at Syntecxhub.

---

## 📌 Project Overview

This application provides a complete user authentication workflow, including:

- User Registration (Signup)
- User Login
- Password Hashing with bcryptjs
- JWT Token Generation
- Protected Routes
- Authentication Middleware
- Token Validation & Error Handling

The system ensures secure user authentication by storing encrypted passwords and allowing access to protected resources only through valid JWT tokens.

---

## 🚀 Features

### User Registration
- Create a new account
- Unique email validation
- Secure password encryption using bcryptjs

### User Login
- Authenticate registered users
- Verify hashed passwords
- Generate JWT token upon successful login

### Route Protection
- JWT-based authorization
- Middleware authentication
- Access control for private endpoints

### Error Handling
- Invalid credentials detection
- Missing token handling
- Expired token handling
- Duplicate user prevention

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Node.js | Runtime Environment |
| Express.js | Backend Framework |
| MongoDB Atlas | Cloud Database |
| Mongoose | ODM for MongoDB |
| bcryptjs | Password Hashing |
| JSON Web Token (JWT) | Authentication |
| dotenv | Environment Variables |
| Postman | API Testing |
| Git & GitHub | Version Control |

---

## 📂 Project Structure

```text
week2-auth-api/
│
├── config/
│   └── db.js
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   └── User.js
│
├── routes/
│   └── authRoutes.js
│
├── .env
├── .gitignore
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

### Run Application

```bash
npm run dev
```

Server will start on:

```text
http://localhost:5000
```

---

## 🔗 API Endpoints

### Signup

```http
POST /api/auth/signup
```

Request Body:

```json
{
  "username": "Veerendra",
  "email": "veerendra@gmail.com",
  "password": "961874"
}
```

---

### Login

```http
POST /api/auth/login
```

Request Body:

```json
{
  "email": "veerendra@gmail.com",
  "password": "961874"
}
```

---

### Protected Profile Route

```http
GET /api/auth/profile
```

Headers:

```http
Authorization: Bearer <JWT_TOKEN>
```

---

## 🔒 Security Implementation

- Passwords are hashed using bcryptjs before storage.
- JWT tokens are issued after successful authentication.
- Protected routes require valid authentication tokens.
- Sensitive credentials are stored using environment variables.
- Duplicate account creation is prevented through email validation.

---

## 👨‍💻 Author

### Lella Dan Veerendra

💻 [GitHub](https://github.com/danveerendra1/)

---
