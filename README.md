
<div align="center">

# 📘 SirajBook

### Connect • Share • Explore • Communicate

**A Full-Stack MERN Social Media Platform**

A modern social networking application built with React, Node.js, Express, MongoDB and Socket.IO, featuring social interactions, real-time messaging, stories, reels and more.

<br/>

<a href="https://github.com/SirajAbid17/Siraj_book">
<img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" />
</a>

<img src="https://img.shields.io/badge/React-Vite-blue?style=for-the-badge&logo=react" />
<img src="https://img.shields.io/badge/Node.js-Backend-green?style=for-the-badge&logo=node.js" />
<img src="https://img.shields.io/badge/MongoDB-Database-green?style=for-the-badge&logo=mongodb" />

</div>

---

## 📖 About The Project

**SirajBook** is a full-stack social media platform designed to provide users with an interactive environment where they can connect, share content, communicate, and explore.

The application is developed using the MERN stack with a modern React frontend and a Node.js/Express backend. MongoDB handles application data, while Socket.IO enables real-time communication and online presence.

The platform includes social networking features such as posts, reels, stories, user profiles, messaging, notifications, and AI-powered image functionality.

## ✨ Features

### 🔐 Authentication & Security
- User Registration
- User Login
- Cookie-Based Authentication
- JWT Authentication
- Forgot Password
- Secure Password Hashing

### 👤 User Management
- User Profiles
- Edit Profile
- Profile Information Management
- Search Users
- Online/Offline Status

### 📝 Posts & Social Interactions
- Create Posts
- Upload Images
- Like Posts
- Comment on Posts
- Save Posts
- View Saved Posts
- Explore Social Content

### 🎬 Reels
- Create and Upload Reels
- Explore Reels
- Interactive Reel Experience

### 📸 Stories
- Create Stories
- Upload Story Media
- View Stories

### 💬 Real-Time Messaging
- Instant Messaging
- Socket.IO Integration
- Real-Time Message Delivery
- Conversation Rooms
- Typing Indicators
- Read Receipts
- Online/Offline Presence
- Real-Time Notifications

### 🤖 AI Image Features
- AI Image Generation Interface
- AI-Powered Image Functionality

### 🔔 Notifications
- Real-Time Notifications
- Message Notifications
- User Activity Updates

---

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Redux Toolkit
- React Router
- JavaScript
- CSS

### Backend
- Node.js
- Express.js
- REST APIs
- Socket.IO
- JWT
- Cookie-Based Authentication
- bcrypt

### Database
- MongoDB
- Mongoose

### Media & Utilities
- Cloudinary
- Multer
- Nodemailer

### Development Tools
- Git
- GitHub
- VS Code
- Postman
- npm

---

## 🏗️ Project Architecture

SirajBook follows a client-server architecture.

```text
             SIRAJBOOK APPLICATION
                      |
          +-----------+-----------+
          |                       |
      FRONTEND                 BACKEND
          |                       |
      React.js                Node.js
          |                       |
        Vite                  Express.js
          |                       |
     Redux Toolkit          REST APIs
          |                       |
    React Router            Socket.IO
          |                       |
          |                   MongoDB
          |                       |
          +----------+------------+
                     |
              Cloudinary
```

---

## 📂 Folder Structure

```text
Siraj_book/
│
├── frontend/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── redux/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── public/
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── public/
│   ├── server.js
│   ├── package.json
│   └── .env
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/SirajAbid17/Siraj_book.git
```

### 2. Navigate to Project

```bash
cd Siraj_book
```

### 3. Setup Backend

```bash
cd backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
NODE_ENV=development
PORT=4000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

FRONTEND_URL=http://localhost:5173

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

Add other email or AI credentials if required by your configured features.

### 5. Start Backend

```bash
npm run dev
```

Or:

```bash
npm start
```

### 6. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
```

### 7. Start Frontend

```bash
npm run dev
```

### 8. Open Application

```text
http://localhost:5173
```

---

## 🔌 API Structure

Backend REST APIs are organized under the `/api` prefix.

| Module | Endpoint |
|---|---|
| Authentication | `/api/auth` |
| Users | `/api/users` |
| Posts | `/api/posts` |
| Reels | `/api/reels` |
| Stories | `/api/stories` |
| Messages | `/api/messages` |
| Health Check | `/health` |

Additional user presence endpoints:

```text
/api/user/online
/api/user/offline
```

---

## ⚡ Real-Time Communication

SirajBook uses **Socket.IO** to provide real-time communication between connected users.

### Socket.IO Capabilities

- User Online/Offline Status
- Real-Time Messaging
- Conversation Room Management
- Typing Indicators
- Message Read Receipts
- Real-Time Notifications
- Disconnect Presence Management

This allows users to communicate without manually refreshing the application.

---

## 🌐 Deployment

SirajBook uses a separate frontend and backend deployment architecture.

### Frontend Deployment
- Platform: Vercel
- Build Tool: Vite
- Production Build:

```bash
npm run build
```

### Backend Deployment
- Platform: Persistent Node.js Server
- Runtime: Node.js
- Database: MongoDB
- Real-Time Communication: Socket.IO

### Production Configuration

Configure the following environment variables:

```env
NODE_ENV=production
PORT=4000
MONGO_URI=your_production_mongodb_uri
JWT_SECRET=your_secure_secret
FRONTEND_URL=your_vercel_frontend_url
```

Configure Cloudinary and other required credentials as well.

**Important:** Socket.IO requires a persistent backend server. Configure CORS and cookie settings for your deployed frontend domain.

---

## 🔒 Security

- JWT-Based Authentication
- Secure Password Hashing
- HTTP Cookie-Based Authentication
- Environment Variable Configuration
- Protected API Routes
- CORS Configuration

---

## 🎯 Future Improvements

- Advanced Recommendation System
- Enhanced AI-Powered Features
- Improved Content Discovery
- Advanced User Analytics
- Performance Optimization
- Enhanced Security

---

## 👨‍💻 Developer

<div align="center">

### Siraj Abid

**Full-Stack Developer | MERN Stack | Generative AI Engineer**

Building modern web applications and intelligent digital experiences.

<a href="https://github.com/SirajAbid17">
<img src="https://img.shields.io/badge/GitHub-SirajAbid17-black?style=for-the-badge&logo=github" />
</a>

<a href="https://m-siraj-abid-hs17.vercel.app">
<img src="https://img.shields.io/badge/Portfolio-Visit-blue?style=for-the-badge&logo=vercel" />
</a>

<a href="https://www.linkedin.com/in/siraj-abid-0b9124340/">
<img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin" />
</a>

</div>

---

<div align="center">

### ⭐ If you like SirajBook, don't forget to star the repository!

**Made with ❤️ by Siraj Abid**

</div>
