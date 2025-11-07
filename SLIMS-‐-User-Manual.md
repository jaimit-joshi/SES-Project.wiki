# 🧭 SLIMS - Student Learning and Information Management System  
*A Web-Based Platform for Attendance, Marks, and Complaint Management*

---

## 📘 Overview

**SLIMS (Student Learning and Information Management System)** is a centralized web application designed to simplify academic operations for **Admins**, **Teachers**, and **Students**.  
It allows efficient management of attendance, marks, and complaints through an easy-to-use and responsive web interface.

The system is developed using **ReactJS (Frontend)**, **Node.js + Express (Backend)**, and **MongoDB (Database)** to ensure flexibility, reliability, and performance.

---

## 🧩 System Architecture

SLIMS follows a **layered MVP-inspired architecture** for clear separation of responsibilities and maintainability.

- **Frontend (View):** Built with ReactJS for dynamic and role-based UI.  
- **Presentation Layer (Presenter):** Uses React hooks and state management to handle data flow between UI and backend.  
- **Backend (Model):** Node.js and Express REST APIs communicate with MongoDB for data storage and retrieval.

![UI Architecture](link-to-your-diagram.png)
---
## ⚙️ Installation & Setup

### 📦 Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)
- npm / yarn

### 🚀 Quickstart

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/school-management-system.git
cd school-management-system

# 2. Install backend dependencies
cd backend
npm install

# 3. Install frontend dependencies
cd ../frontend
npm install

# 4. Add environment variables
# backend/.env
PORT=5000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

# frontend/.env
REACT_APP_BASE_URL = http://localhost:5001

# 5. Run the application
# Start backend
cd ../backend
npm start

# Start frontend
cd ../frontend
npm start
```

📍 Visit: `http://localhost:3000`
---

## 👥 User Roles and Workflows

### 🧑‍💼 Admin Dashboard

Admins oversee all system operations, including user management, attendance monitoring, and complaint resolution.

#### 🔹 Features
- Add, edit, or remove Teachers and Students.  
- View and monitor attendance and performance reports.  
- Manage student complaints and resolve issues.

#### 🖼️ Workflow
1. Log in as an **Admin**.  
2. Go to **Dashboard → User Management** to manage user profiles.  
3. Access **Attendance Reports** for monitoring.  
4. Review and resolve complaints under **Complaints → Manage**.  

![Admin Dashboard Screenshot](link-to-admin-screenshot.png)

---

### 🧑‍🏫 Teacher Panel

Teachers are responsible for marking attendance, managing grades, and responding to student complaints.

#### 🔹 Features
- Mark and update attendance for each class.  
- Add or modify student grades.  
- Review and respond to student complaints.  

#### 🖼️ Workflow
1. Log in as a **Teacher**.  
2. Navigate to **Class Management → Attendance** and mark daily attendance.  
3. Go to **Marks → Add Grades** to enter scores.  
4. Review and respond to **Complaints → View & Reply**.  

![Teacher Panel Screenshot](link-to-teacher-screenshot.png)

---

### 🎓 Student Portal

Students can view their progress, attendance, and raise complaints.

#### 🔹 Features
- View attendance and performance.  
- Check marks and grades.  
- File and track complaints.  

#### 🖼️ Workflow
1. Log in as a **Student**.  
2. Open **My Attendance** to view attendance percentage.  
3. Go to **Marks → View Grades** for academic performance.  
4. Submit new complaints under **Complaints → New Complaint**.  
5. Track progress in **My Complaints**.  

![Student Portal Screenshot](link-to-student-screenshot.png)

---

## ⚙️ Installation & Deployment Guide

### 🖥️ Prerequisites

Before starting, make sure you have:
- Node.js (v18 or higher)  
- MongoDB (local or Atlas)  
- npm or yarn  

---

