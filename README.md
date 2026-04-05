# Parent-Student AI Chatbot Portal

A full-stack MERN application with AI-powered chatbot for parent-student academic portal. Features multilingual support, JWT authentication with OTP verification, and comprehensive academic tracking.

## 🚀 Features

- **AI Chatbot** - Google Gemini-powered multilingual chatbot (Telugu, Hindi, English)
- **Authentication** - JWT-based auth with OTP email verification
- **Parent Portal** - Secure parent access to student information
- **Academic Tracking** - Attendance, marks, CGPA monitoring
- **Fee Management** - Track payments, pending amounts, scholarships
- **Notifications** - Academic alerts and announcements
- **Faculty Directory** - Subject-wise faculty information
- **PDF Reports** - Generate downloadable academic reports

## 🛠 Tech Stack

### Backend
- Node.js + Express.js
- MongoDB + Mongoose ODM
- JWT Authentication
- Google Gemini API
- Nodemailer (OTP)
- Swagger API Documentation

### Frontend
- React 19 + Vite
- TailwindCSS
- Framer Motion
- React Router DOM
- Axios
- jsPDF

## 📁 Project Structure

```
parent-student-chatbot/
├── backend/
│   ├── config/         # Database & environment config
│   ├── controllers/    # Route controllers
│   ├── middleware/     # Auth & validation middleware
│   ├── models/         # Mongoose schemas
│   ├── routes/         # API routes
│   ├── services/       # Business logic
│   ├── seed/           # Demo data
│   ├── utils/          # Helper functions
│   └── docs/           # API documentation
├── frontend/
│   ├── src/
│   │   ├── components/ # React components
│   │   ├── pages/      # Page components
│   │   ├── services/   # API calls
│   │   └── assets/     # Images & static files
│   └── public/
└── README.md
```

## ⚙️ Setup Instructions

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Gmail account (for OTP)
- Google Gemini API key

### Backend Setup

```bash
cd backend
npm install
```

Create `.env` file:
```
PORT=5000
MONGO_URI=mongodb://localhost:27017/studentPortal
JWT_SECRET=your_jwt_secret_key
NODE_ENV=development

# Gemini AI
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-1.5-flash

# SMTP (Gmail)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=your_email@gmail.com
```

Start server:
```bash
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
```

Create `.env.local` file:
```
VITE_API_BASE_URL=http://localhost:5000/api
```

Start dev server:
```bash
npm run dev
```

## 🌱 Seed Demo Data

```bash
cd backend
npm run seed:demo
```

**Demo Logins:**
| Student ID | Password |
|------------|----------|
| 231FA04331 | 123456   |
| 231FA04332 | 123456   |
| 231FA04355 | 123456   |
| 231FA04334 | 123456   |

## 📚 API Documentation

Once backend is running, visit:
- Swagger UI: `http://localhost:5000/api-docs`

## 🚀 Deployment

### Backend (Render/Railway)
1. Set environment variables in platform dashboard
2. Deploy from GitHub repo

### Frontend (Vercel/Netlify)
1. Set `VITE_API_BASE_URL` to deployed backend URL
2. Deploy from GitHub repo

## 👨‍💻 Authors

- Hackathon Team Project

## 📄 License

MIT
