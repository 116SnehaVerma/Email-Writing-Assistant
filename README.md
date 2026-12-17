# 📧 Email Reply Generator (AI-Powered)

An AI-powered **Email Reply Generator** that helps users generate context-aware, tone-based email replies instantly.

The project consists of:
- ✅ Spring Boot Backend (AI + API layer)
- ✅ React (Vite) Frontend (Web UI)
- ✅ Chrome Extension (Gmail integration)
- ✅ Cloud Deployment Ready (Render / Railway + Vercel)

---

## 🚀 Live URLs

### Live Demo (Frontend)
_Add your Vercel URL here after deployment_

### Backend API
_Add your Render / Railway URL here after deployment_

### API Endpoint
POST /api/email/generate

---

## 🏗️ Tech Stack

### Backend
- Java 21
- Spring Boot 3.5.x
- REST APIs
- Groq LLM API
- Maven

### Frontend
- React
- Vite
- Material UI
- Axios

### Browser Extension
- Chrome Extension (Manifest v3)
- Content Scripts
- Gmail DOM Injection

### Deployment
- Render / Railway (Backend) & Vercel (Frontend)

---

## 📂 Project Structure

Email-Writing-Assistant/
│
├── email-writer-sb/        # Spring Boot backend
├── email-writer-react/     # React frontend
├── email-writer-ext/       # Browser extension
└── README.md

---

## ⚙️ Backend Setup (Local)

### Prerequisites
- Java 21
- Maven

### Environment Variable
GROQ_API_KEY=your_groq_api_key

### Run Backend
mvn spring-boot:run

---

## 🌐 Frontend Setup (Local)

cd email-writer-react
npm install
npm run dev

Create .env:
VITE_API_BASE=http://localhost:8080

---

## 🔌 API Usage

POST /api/email/generate

Request Body:
{
  "emailContent": "Can we reschedule the meeting?",
  "tone": "Professional",
  "senderName": "John"
}

---

## 🧩 Chrome Extension Setup

1. Open Chrome → chrome://extensions
2. Enable Developer Mode
3. Click Load unpacked
4. Select `email-writer-ext` folder (update the backend URL in `manifest.json` and `content.js` if using a deployed API)

---

## ☁️ Deployment (Railway)

### Backend
Build:
mvn clean package

Start:
java -jar target/*.jar

### Frontend
Build:
npm install && npm run build

Start:
npx serve -s dist -l $PORT

---

## 👨‍💻 Author

[Sneha Verma](https://github.com/116SnehaVerma)
