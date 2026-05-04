#  InterviewIQ – MERN Stack Project

##  Overview

InterviewIQ is a full-stack web application designed to help users prepare for technical interviews. It allows users to practice questions, manage profiles, and access structured interview content.

---

## 🛠 Tech Stack

### Frontend

* React (Vite)
* JavaScript
* CSS

### Backend

* Node.js
* Express.js
* MongoDB (Mongoose)

### Other Tools

* JWT Authentication
* Razorpay (Payment Integration)

---

## ✨ Features

* 🔐 User Authentication (Login / Signup)
* 👤 User Profile Management
* 📚 Interview Question Practice
* 💳 Payment Integration (Razorpay)
* ⚡ Fast frontend using Vite

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository

```bash
git clone <https://github.com/aakriti-mishra/interviewiq-mern-stack.git>
cd interviewIQ
```

---

### 2️⃣ Setup Backend (Server)

```bash
cd server
npm install
npm run dev
```

---

### Setup Frontend (Client)

```bash
cd client
npm install
npm run dev
```

---

## Environment Variables

### Backend (`server/.env`)

```
PORT=8000
MONGODB_URL=your_mongodb_url
JWT_SECRET=your_secret
OPENROUTER_API_KEY=your_api_key
RAZORPAY_KEY_ID=your_key
RAZORPAY_KEY_SECRET=your_secret
```

---

### Frontend (`client/.env`)

```
VITE_FIREBASE_APIKEY=your_key
VITE_RAZORPAY_KEY_ID=your_key
```

---

## Important Notes

* Do NOT upload `.env` files to GitHub
* Use `.env.example` for reference
* Keep API keys secure

---

## Future Improvements

* Add admin dashboard
* Add more interview categories
* Improve UI/UX
* Add analytics for user performance

---

## Author

Aakriti Mishra
