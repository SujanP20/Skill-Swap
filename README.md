# 🔁 Skill Swap — Full-Stack Web Application

> A modern peer-to-peer skill exchange platform that enables users to learn new skills, share their expertise, and build meaningful connections.

## 📋 Overview

SkillSwap bridges the gap between skill seekers and skill sharers by providing an intuitive platform where anyone can **teach what they know** and **learn what they don't**.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6+) |
| Backend | Python, Flask |
| Database | PostgreSQL |
| Real-time | WebRTC (video), Socket.io (chat) |
| APIs | RESTful Architecture, JWT Auth |
| DevOps | Git, AWS Deployment |

## ✨ Key Features

- 🔐 **Secure Authentication** — JWT-based user registration and login
- 👤 **User Profiles** — Skill listings, bio, and portfolio display
- 💬 **Real-time Chat** — Instant messaging via Socket.io
- 📹 **Video Conferencing** — Peer-to-peer video calls via WebRTC
- 🏘️ **Community Forums** — Knowledge sharing and peer interaction
- 🔍 **Skill Discovery** — Search and filter users by skills offered/wanted
- 📊 **PostgreSQL Backend** — Optimized schema with indexing for fast queries

## 📁 Project Structure

```
Skill-Swap/
├── backend/
│   ├── app.py              # Flask application entry point
│   ├── models.py           # PostgreSQL database models
│   ├── routes/
│   │   ├── auth.py         # Authentication endpoints
│   │   ├── skills.py       # Skill management endpoints
│   │   └── users.py        # User profile endpoints
│   └── requirements.txt    # Python dependencies
├── frontend/
│   ├── index.html          # Main HTML file
│   ├── style.css           # Styles & responsive design
│   ├── script.js           # Frontend logic & API calls
│   └── socket.js           # Socket.io real-time logic
└── README.md
```

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/SujanP20/Skill-Swap.git

# Install backend dependencies
cd backend
pip install -r requirements.txt

# Run the Flask server
python app.py
```

## 👤 Author

**Sujan P** — Full-Stack Developer & Software Engineer
- 📧 sujan.p4444@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/sujan-p)
- 🐙 [GitHub](https://github.com/SujanP20)
- 🌐 [Portfolio](https://sujan.me)
