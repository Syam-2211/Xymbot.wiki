# 🚀 Installation Guide

There are several ways to install and run Xymbot. Choose the method that best fits your setup.

---

## 💻 Method 1: Local Setup (Windows / Mac / Linux)

If you want to run the bot on your own personal computer or a Virtual Private Server (VPS), follow these steps:

### Prerequisites
Before you begin, ensure you have the following installed on your machine:
* [Node.js](https://nodejs.org/en/download/) (v18 or higher)
* [Git](https://git-scm.com/downloads)
* **FFmpeg** (Required for sticker and audio conversion)
  * *Windows:* Install via Chocolatey (`choco install ffmpeg`)
  * *Linux/Ubuntu:* `sudo apt install ffmpeg`

### Installation Steps

1. **Clone the Repository:**
   Open your terminal and run:
   ```bash
   git clone https://github.com/syam-2211/Xymbot.git
   cd Xymbot
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Configure the Bot:**
   * Open the `config.js` file.
   * Enter your WhatsApp number in the `owner` array.
   * Add your AI API keys (See the [Configuration](Configuration) page for details).

4. **Start the Bot:**
   ```bash
   npm start
   ```

5. **Link to WhatsApp:**
   * A QR code will appear in the terminal.
   * Open WhatsApp on your phone -> **Linked Devices** -> **Link a Device**.
   * Scan the QR code. The bot will connect and say "✅ Connected!"

*(Note: Keep the terminal open. If you close it, the bot will turn off. To run it in the background 24/7, use [PM2](https://pm2.keymetrics.io/): `npm install -g pm2` then `pm2 start index.js --name "xymbot"`).*

---

## ☁️ Method 2: Cloud Deployment

If you want the bot to run 24/7 without keeping your computer on, you can host it on cloud platforms like Koyeb, Render, or Heroku.

### General Cloud Steps:
1. **Fork** this repository to your own GitHub account.
2. Edit the `config.js` in your forked repo with your owner number.
3. Sign up for a cloud provider (e.g., [Koyeb](https://app.koyeb.com/)).
4. Create a new App and connect your GitHub account.
5. Select your forked `Xymbot` repository.
6. The Build command should be `npm install` and the Run/Start command should be `npm start`.
7. Deploy! Check the web console logs to scan the QR code.

---

## 🔄 Updating the Bot

If new features are added to the official repository, you can update your local bot easily:

```bash
git pull origin main
npm install
npm start
```

---

## ⚡ Method 3: GitHub Actions Deployment (100% Free)

Xymbot comes with a built-in workflow to run the bot directly on GitHub servers using GitHub Actions. This method is completely free and requires zero external hosting!

### How to Deploy via GitHub Actions:
1. **Fork** this repository to your own GitHub account.
2. Edit the `config.js` in your forked repo and add your WhatsApp number to `global.owner`.
3. Go to the **Actions** tab at the top of your forked repository.
4. Click on **Run Xymbot** in the left sidebar.
5. Click the **Run workflow** dropdown on the right and click the green button.
6. The job will start building. Click on the running job and expand the `Start the Bot` section in the logs to see the terminal output.
7. Scan the QR code shown in the GitHub logs using your WhatsApp Linked Devices.

### 🕒 The 6-Hour Limit
*Note: GitHub Actions kills all background processes after 6 hours. To prevent your bot from going offline, our workflow is configured with a `cron` schedule that automatically triggers a fresh restart every 5 hours. You may still need to rescan the QR code if your WhatsApp session gets invalidated.*
