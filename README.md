# MERN Practical Exam Solutions (15 Mini Projects)

This repository contains complete, working, and simplified solutions for **15 MERN Stack Practical Exam Questions**.

Each question includes:
- **Requirements & Edge Cases**
- **Short Viva Answers** (What to explain to the examiner)
- **Step-by-Step Terminal Commands**
- **Full Backend Code (`server/server.js`)** (Express + Mongoose + CORS)
- **Full Frontend Code (`client/src/App.jsx`)** (React with inline CSS - zero CSS file configuration needed!)
- **Testing Checklist**

---

## Table of Contents

| # | Question Title | Highlights |
|---|---|---|
| **00** | [Quick Setup & Viva Guide](./00_READ_FIRST_Common_Setup.txt) | Common errors, viva cheatsheet, universal 3-step setup |
| **00** | [All-in-One Master Guide](./00_ALL_15_QUESTIONS_MASTER.txt) | All 15 solutions in one single searchable document |
| **01** | [Student Management Portal](./01_Student_Management_Portal.txt) | Full CRUD, live name/roll search, Pass/Fail table |
| **02** | [Online Bookstore](./02_Online_Bookstore.txt) | Auto-seeded books, category filter, cart & order API |
| **03** | [Library Management System](./03_Library_Management_System.txt) | Issue/return, prevents duplicate issue, issued list |
| **04** | [Employee Leave Management](./04_Employee_Leave_Management.txt) | Date validation, employee form, admin approve/reject |
| **05** | [Hospital Appointment Booking](./05_Hospital_Appointment_Booking.txt) | Blocks double-booking doctor slots, upcoming list |
| **06** | [Online Quiz Application](./06_Online_Quiz_Application.txt) | Auto-seeded 10 MCQs, 30s timer, score submit API |
| **07** | [Expense Tracker](./07_Expense_Tracker.txt) | CRUD entries, month picker, category filter, balance |
| **08** | [Event Registration Portal](./08_Event_Registration_Portal.txt) | JS validation, blocks duplicate email, admin view |
| **09** | [Notes App with Auth](./09_Notes_Blog_with_Authentication.txt) | Bcrypt hashing, JWT token auth, private user notes |
| **10** | [Hostel Room Allocation](./10_Hostel_Room_Allocation.txt) | Capacity check (rejects if full), Vacant/Full status |
| **11** | [Job Portal](./11_Job_Portal.txt) | Recruiter post/view apps, student search & apply |
| **12** | [Food Ordering System](./12_Food_Ordering_System.txt) | Auto-seeded menu, quantity picker, bill calc, history |
| **13** | [Inventory Management System](./13_Inventory_Management_System.txt) | CRUD, Low Stock (<5) highlight, Total Value API |
| **14** | [Complaint/Feedback Management](./14_Complaint_Feedback_Management.txt) | Complaint form, admin status dropdown & filter |
| **15** | [Mini Placement Portal](./15_Placement_Portal_Mini.txt) | Student profile, drive list, admin Selected/Rejected |

---

## Universal 3-Step Setup

### Step 1: Terminal 1 — Backend
```bash
mkdir qN && cd qN
mkdir server && cd server
npm init -y
npm install express mongoose cors
# (Only for Q09 Notes App with Auth, also run: npm install bcryptjs jsonwebtoken)
# Create server.js and paste the BACKEND CODE from the question file
node server.js
```

### Step 2: Terminal 2 — Frontend
```bash
# In the qN folder:
npm create vite@latest client -- --template react
cd client
npm install
# Open client/src/App.jsx -> Delete everything -> Paste the FRONTEND CODE
npm run dev
```

### Step 3: Test
Open `http://localhost:5173` in your browser. All frontend styling is inline—no CSS configuration required!
