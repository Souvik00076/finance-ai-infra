![High Level Design](https://github.com/Souvik00076/my-all-gifs/blob/master/design.gif)
<p align="center">
 <a href="https://github.com/Souvik00076/finance-ai-backend">
    <img src="https://img.shields.io/badge/Visit%20Backend%20Code-Click%20Here-blue?style=for-the-badge"/>
  </a>
  <a href="https://github.com/Souvik00076/finance-ai-frontend">
    <img src="https://img.shields.io/badge/Visit%20Frontend%20Code-Click%20Here-blue?style=for-the-badge"/>
  </a>
  <a href="https://github.com/Souvik00076/finance-ai-api">
    <img src="https://img.shields.io/badge/Visit%20API%20Code-Click%20Here-blue?style=for-the-badge"/>
  </a>
</p>


## 💡 Project Motivation

We all want to track our expenses… but opening an app every time we spend feels like a chore. Slowly, we stop doing it — and by the end of the month, we’re left wondering:  
**“Where did all my money go?”** 💸

So I thought — what if expense tracking was as simple as sending a WhatsApp message?  
No new app. No friction. Just type it out like you would text a friend.  
That’s how this project was born. 🚀

---

## ⚙️ Tech Stack & Architecture

This project combines messaging simplicity with backend intelligence:

| Component            | Role                                                                 |
|----------------------|----------------------------------------------------------------------|
| **Twilio + WhatsApp**| Users send expense messages via WhatsApp                             |
| **Hookdeck**         | Manages and retries webhooks reliably                                |
| **Node.js Backend**  | Parses and processes incoming expense data                           |
| **RabbitMQ**         | Controls access to Gemini API for scalable insight generation        |
| **LangChain.js + Gemini** | Analyzes expenses and generates financial insights ✨         |
| **MongoDB Atlas**    | Secure cloud storage for all expense records                         |
| **React Dashboard**  | (In progress) Visualizes insights and trends beautifully 📊          |
| **Nginx Load Balancer** | Configured with 2-step rate limiting for request control       |
| **Docker Compose**   | Mimics a production-grade environment with scaled service instances  |

---

## 🚀 Current Status

✅ Core functionality is complete  
✅ Backend deployment setup is live and stable  
✅ Nginx load balancer configured with dual-layer rate limiting  
✅ Scaled services using Docker Compose to mimic production environment  
🔧 React dashboard is under development

---

## 🛠️ How to Run Locally

To run the project locally, follow these steps:

### 1️⃣ Create a `.env` file in the root directory with the following variables:

> ⚠️ **Important:** Replace sensitive values with your own credentials. Never commit `.env` files to version control.

```env
RABBIT_MQ_DEFAULT_USER=guest
RABBIT_MQ_PASS=guest
MONGO_URI="your-mongodb-uri"
RABBIT_MQ_URL=amqp://guest:guest@rabbitmq:5672
PORT=8000
HD_SIG=your-hookdeck-signature
```

---

## 🧪 Local development (`docker-compose.dev.yml`)

Runs the broker, Redis, a **local MongoDB**, the backend, the API and the frontend, with live reload.

```bash
docker compose -f docker-compose.dev.yml up --build
```

| Service  | URL                                                        |
|----------|------------------------------------------------------------|
| Frontend | http://localhost:3001                                      |
| API      | http://localhost:8002 (docs at `/docs`)                    |
| Backend  | http://localhost:8000                                      |
| RabbitMQ | http://localhost:15672                                     |
| MongoDB  | `mongodb://localhost:27018/finance-ai?directConnection=true` |

MongoDB runs as a single-node replica set (the backend uses transactions). The compose file
sets `MONGO_URI` / `MONGODB_URL` itself, so dev never uses the production database, even if
the env files were copied from production.

### Files to create in this folder (all git-ignored)

| File            | Needed for | Variables                                                                                   |
|-----------------|------------|---------------------------------------------------------------------------------------------|
| `.env.broker`   | broker, redis | `RABBITMQ_DEFAULT_USER`, `RABBITMQ_DEFAULT_PASS`, `REDIS_USER`, `REDIS_PASSWORD`         |
| `.env.backend`  | backend    | `RABBIT_MQ_URL` (e.g. `amqp://user:pass@broker:5672`), `GROQ_API_KEY`, `GROQ_MODEL`, `TELEGRAM_BOT_TOKEN`, `HD_SIG`; optional `AI_PROMPT=full`, `AI_JSON_MODE=off` |
| `.env.api`      | api        | see `finance-ai-api/.env.example`; set `REDIS_URL` (e.g. `redis://user:pass@redis:6379/0`) and include `http://localhost:3001` in `CORS_ORIGINS` |
| `.env.frontend` | frontend   | can be empty (`NEXT_PUBLIC_APP_ENV=local` is set by compose → API at `localhost:8002`)      |
| `firebase.json` | api        | Firebase service-account key (Google login)                                                |

Notes:
- The local database starts empty: log in, then link Telegram/WhatsApp in Settings.
- Chat messages reach whichever backend the Telegram/Hookdeck webhook points to (production by
  default). To test chat locally, point the webhook at a tunnel (e.g. ngrok) to `localhost:8000`.
- Wipe the local database: `docker compose -f docker-compose.dev.yml down && docker volume rm finance-ai-infra_mongo-data`.
