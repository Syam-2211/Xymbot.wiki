# 🚀 Deployment Guide

## 1. Local / VPS (Ubuntu, Debian, Windows)

### Prerequisites:
* **Node.js**: v20.x or higher
* **FFmpeg**: Required for audio/video converters
* **Git**

```bash
# Clone the repository
git clone https://github.com/Syam-2211/Xymbot.git
cd Xymbot

# Install dependencies
npm install

# Start the bot
npm start
```

### Running 24/7 with PM2 (Recommended):
```bash
npm install -g pm2
pm2 start ecosystem.config.js
pm2 save
pm2 startup
```

---

## 2. Docker Deployment

```bash
# Build the Docker image
docker build -t xymbot .

# Run the container in the background
docker run -d --name xymbot-app --restart always -p 8000:8000 xymbot
```

---

## 3. Cloud Deployment (Railway / Render)

### Railway:
1. Link your repository in [Railway.app](https://railway.app).
2. Under **Variables**, add your environment variables (`OWNER_NUMBER`, `PREFIX`, `WORKTYPE`, etc.).
3. Railway automatically detects `railway.json` and starts the app.

### Render:
1. Connect repository in [Render.com](https://render.com) as a **Web Service**.
2. Build Command: `npm install`
3. Start Command: `npm start`
4. Set Environment Variables matching your `.env`.