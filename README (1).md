# Smart Emotion Analysis Web Platform for Healthcare Consultations

A real-time emotion detection and analytics platform designed for counselors, therapists, psychologists, teachers, and students.
Built using **React**, **Node.js**, **MongoDB**, and **Python (Flask)**, the system analyzes emotions from live webcam video using deep-learning models and visualizes engagement during sessions.

## ⭐ Features

### 👨‍⚕️ Doctor / Patient Module
Visualize patient emotions throughout a consultation to help doctors understand emotional responses and engagement.

### 👩‍🏫 Teacher / Student Module
Monitor student attentiveness and emotional state during classes.

### 🎥 Real-Time Emotion Detection
Uses webcam input and deep-learning models for instant emotion recognition.

### 📊 Analytics Dashboard
Interactive charts showing emotion patterns, engagement levels, and session insights.

### 🔐 User Authentication
Secure login & registration for multiple user roles.

## 📁 Project Structure

backend/ → Node.js/Express API (auth, DB, session management)
frontend/ → React UI + Python Flask server (emotion detection)

## 🛠️ Prerequisites

- Node.js (v16+ recommended)
- Python 3.8+
- MongoDB (local or cloud)

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <repo-url>
cd Advance-Emotion-Detection-WebApp-main
```

### 2. Install Dependencies

#### Backend (Node.js)
```bash
cd backend
npm install
```

#### Frontend (React + Python/Flask)
```bash
cd ../frontend
npm install
pip install -r requirements.txt
```

## ⚙️ Configure Environment Variables

### Backend (`backend/.env`)
- MongoDB URI
- JWT Secret
- Email configuration (if required)

### Frontend (`frontend/.env`)
- API URLs
- Model paths (if needed)

## ▶️ Run the Application

### 1. Start Node.js Backend (port 5000)
```bash
cd backend
npm start
```

### 2. Start Python Flask Server (port 5005)
```bash
cd ../frontend
python app.py
```

### 3. Start React Frontend (port 5173)
```bash
cd frontend
npm run dev
```

## 🌐 Access the Platform

Open in your browser:

**http://localhost:5173**

## 🧩 Usage

1. Register or log in as doctor, patient, teacher, or student.
2. Start a session with webcam enabled.
3. View real-time emotion detection results.
4. Explore detailed analytics through the dashboard.

## 🔎 Notes

- All three servers (Node.js, Flask, React) must be running.
- Flask handles real-time emotion detection and must stay active.
- Ensure MongoDB is connected using the URI in `backend/.env`.
