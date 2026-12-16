# MockMate AI — AI-Powered Interview Preparation Platform

**Practice smarter. Improve faster. Get interview-ready.**

MockMate AI is an AI-powered interview preparation platform designed to help students and job seekers improve their interview skills through realistic mock interviews, AI-generated questions, automated answer evaluation, and personalized performance insights.

## 🚀 Live Demo

**Frontend:** https://mockmateai-t2b3.onrender.com

**Backend:** https://mockmate-ai-backend-e487.onrender.com

## ✨ Key Features

- **AI Interview Generation:** Generate interview questions based on job role, experience, interview type, and difficulty.
- **Multiple Interview Types:** Practice Technical, HR, Behavioral, and Mixed interviews.
- **AI Answer Evaluation:** Get AI-powered scores, feedback, and suggestions for improving answers.
- **Interview History:** Access previously completed interview sessions and their results.
- **Performance Analytics:** Track interview scores and monitor improvement over time.
- **Personalized Insights:** Identify strengths, weaknesses, and areas that need improvement.
- **User Authentication:** Register and log in using JWT-based authentication.
- **Notifications:** Receive application notifications.
- **Voice Interview Practice:** Practice interviews using voice-based interaction.
- **Smart Practice:** Improve interview readiness through focused preparation and feedback.

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, HTML, CSS |
| Frontend Build Tool | Vite |
| Backend | Java 21, Spring Boot |
| Database | MySQL |
| Authentication & Security | Spring Security, JWT |
| AI Integration | Google Gemini API |
| API Communication | REST APIs |
| ORM / Data Access | Spring Data JPA, Hibernate |
| Build Tool | Maven |
| Frontend & Backend Deployment | Render |
| Database Hosting | Railway |
| Version Control | Git, GitHub |

## 🏗️ Application Architecture

```text
                  USER
                    |
                    v
             React Frontend
                    |
                 REST APIs
                    |
                    v
            Spring Boot Backend
                    |
          +---------+----------+
          |                    |
          v                    v
      MySQL Database       Gemini API
          |                    |
          v                    v
      User Details        AI Question
      Interview Data      Generation
      History             Answer Evaluation
      Notifications       Feedback & Insights
```

## 🔄 How It Works

1. A user registers or logs into the application.
2. The user selects an interview role, type, experience level, and difficulty.
3. The backend processes the interview request.
4. AI generates relevant interview questions.
5. The user answers the interview questions.
6. Submitted answers are evaluated using AI.
7. The application displays scores, feedback, and improvement suggestions.
8. Interview results are stored for future reference.
9. Users can review interview history and track performance through analytics.

## ⚙️ Getting Started

### Prerequisites

- Java 21
- Node.js and npm
- MySQL database
- Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Harshini-Nandi/MockMate.git
cd MockMate
```

### 2. Run the Backend

Open the Backend folder in your Java IDE.

Configure the following environment variables:

```properties
DB_URL=your_database_jdbc_url
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
JWT_SECRET=your_secure_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Run the Spring Boot application.

Backend local URL:

```text
http://localhost:8080
```

### 3. Run the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## ☁️ Deployment

MockMate AI is deployed using Render and Railway.

- **Frontend:** Render Static Site
- **Backend:** Render Web Service
- **Database:** Railway MySQL

The deployed frontend communicates with the Spring Boot backend through REST APIs.

## 🎯 Project Objective

The objective of MockMate AI is to make interview preparation more accessible, interactive, and personalized by combining AI-powered question generation, answer evaluation, and performance tracking into one platform.

## 👩‍💻 Author

**Harshini Nandi**

B.Tech – Information Technology  
Shri Vishnu Engineering College for Women

**GitHub:** https://github.com/Harshini-Nandi

---

*MockMate AI — Practice Smarter. Interview Better.*
