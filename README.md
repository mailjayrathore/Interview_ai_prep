# Interview AI Prep 🚀

An AI-powered interview preparation platform built using the MERN stack and Google Gemini API. It analyzes candidate profiles and job descriptions to generate personalized interview preparation reports.

## 🌐 Live Demo

[**Try Interview AI Prep**](https://interview-ai-prep-xxrp.onrender.com/login)

## ✨ Features

- **AI-Powered Interview Preparation:** Uses Google Gemini API to generate personalized interview insights.
- **Candidate Profile Analysis:** Analyzes candidate information to understand skills and experience.
- **Job Description Analysis:** Evaluates job descriptions to identify relevant skills and requirements.
- **Personalized Interview Reports:** Generates AI-driven reports to help candidates prepare for interviews.
- **Authentication:** Secure user authentication using JWT.
- **Database Integration:** MongoDB for storing application data.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| AI Integration | Google Gemini API |
| Authentication | JSON Web Token (JWT) |
| API Communication | REST APIs |

## 📁 Project Structure

```text
Interview_ai_prep/
│
├── Backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── ...
│
├── Frontend/
│   ├── src/
│   ├── public/
│   └── ...
│
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/mailjayrathore/Interview_ai_prep.git
cd Interview_ai_prep
```

### 2. Setup Backend

```bash
cd Backend
npm install
```

Configure your backend environment variables in a `.env` file. Use the exact variable names expected by your backend code.

Example:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend using the start script defined in `Backend/package.json`.

### 3. Setup Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

Configure the frontend API URL to point to your running backend, then start it using the script defined in `Frontend/package.json`.

## 🔐 Environment Variables

Keep API keys, database credentials, and JWT secrets private. Never commit your `.env` files to GitHub.

## 🎯 Project Objective

The goal of Interview AI Prep is to make interview preparation more personalized and accessible by using Generative AI to analyze candidate profiles and job requirements and provide targeted preparation insights.

## 👨‍💻 Author

**Jay Rathore**

- GitHub: [@mailjayrathore](https://github.com/mailjayrathore)
- Project Repository: [Interview AI Prep](https://github.com/mailjayrathore/Interview_ai_prep)
- Live Application: [Interview AI Prep](https://interview-ai-prep-xxrp.onrender.com/login)

---

⭐ If you find this project useful, consider giving it a star!
