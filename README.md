# Praveen AI Project

## 📂 Project Structure
- `server/` → Backend (Node.js + Express + OpenAI API)
- `client/` → Frontend (HTML + CSS + JS)
- `README.md` → Instructions

## 🚀 Steps to Deploy
1. Upload `server/` folder to **GitHub** repo.
2. Connect repo to **Render** → Create New Web Service.
3. Set:
   - Build Command: `npm install`
   - Start Command: `npm start`
   - Add Environment Variable: `OPENAI_API_KEY = your_api_key`
4. After deploy, copy Render URL (example: `https://praveen-ai-1.onrender.com`).
5. In `client/script.js`, update `API_URL` with Render URL.
6. Open `client/index.html` → Your chatbot is ready 🎉.
