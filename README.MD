# 🔐 Full-Stack Authentication System (React + FastAPI + JWT)
![App Preview](public/screenshot.jpeg)
## 📌 Project Overview

This project is a **working full-stack authentication system** built with:

- ✅ **React frontend**
- ✅ **FastAPI backend**
- ✅ **JWT-based authentication**
- ✅ **Secure password hashing using Argon2**
- ✅ **SQLite database**

The main goal of this project is to **practically understand and implement how frontend, backend, authentication, and database connect together in a real-world application**.

This is not just a UI demo — this is a **real authentication system with real security practices**.

---

## ✅ What Is Already Implemented

- ✅ User **Registration (Signup)**
- ✅ User **Login**
- ✅ **JWT Token Generation**
- ✅ **Secure Password Hashing using Argon2**
- ✅ **React UI connected to FastAPI**
- ✅ **CORS properly configured**
- ✅ **SQLite database integration**
- ✅ **Hashed passwords stored in DB (not plain text)**
- ✅ **JWT token stored in browser (localStorage)**
- ✅ **Swagger API testing (`/docs`)**

---

## 🚀 What I Have Learned From This Project

By building this project, I learned:

- ✅ How a **real authentication system works**
- ✅ How to connect:React → FastAPI → Database
- ✅ How **JWT authentication** works end-to-end
- ✅ How **password hashing** works using **Argon2**
- ✅ Why **plain-text passwords are dangerous**
- ✅ How **CORS actually works**
- ✅ How to structure a **proper FastAPI backend**
- ✅ How to debug **real production-level errors**
- ✅ How to manage **virtual environments properly**
- ✅ How frontend communicates with backend using `fetch()`

---

## 🛠 Tech Stack

### Frontend:
- React.js
- Fetch API
- Lucide Icons

### Backend:
- FastAPI
- SQLAlchemy
- JWT (python-jose)
- Argon2 password hashing
- Uvicorn

### Database:
- SQLite (for development & hackathons)
- Can be upgraded to PostgreSQL later

---

## 📂 Project Structure (Backend)

fastapi/
├── main.py # FastAPI app + JWT auth
├── database.py # Database connection
├── models.py # User model
├── requirements.txt
├── .gitignore
└── venv/

---

## 🔒 Authentication Flow (Current Working Flow)

1. User signs up from **Swagger or React UI**
2. Data is sent to **FastAPI backend**
3. Password is **hashed using Argon2**
4. Hashed password is stored in **SQLite database**
5. User logs in using email & password
6. Backend **verifies hashed password**
7. Backend generates a **JWT token**
8. JWT token is sent to frontend
9. Frontend stores JWT in **localStorage**

---

## 🧪 Current Status

✅ Virtual Environment Setup  
✅ FastAPI Backend Setup  
✅ Database Connected  
✅ Secure Password Hashing (Argon2)  
✅ JWT Authentication Working  
✅ React Login UI Connected  
✅ Token Storage in Browser  
⏳ Protected Routes (Coming Next)  
⏳ React Dashboard (Coming Next)  

---

## 📈 Future Improvements

- 🔹 Protected `/me` API route using JWT
- 🔹 React Dashboard Page
- 🔹 Logout System
- 🔹 Refresh Tokens
- 🔹 Role-based Authentication (Admin/User)
- 🔹 Password Reset System
- 🔹 Email Verification
- 🔹 PostgreSQL Migration
- 🔹 Cloud Deployment (Render / Railway)

---

## 👨‍💻 Author

**Sanjay Rohith**  
Computer Science Student | Full Stack & Backend Developer  
Learning by building real-world systems 🚀

---

## ⭐ Security Note

- ✅ Passwords are **never stored in plain text**
- ✅ **Argon2 hashing** is used for password security
- ✅ Authentication is handled using **JWT tokens**
- ✅ This project follows **real-world security practices**
