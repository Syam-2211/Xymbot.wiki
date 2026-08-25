# ❓ Troubleshooting & FAQ

If you are running into issues with Xymbot, check this list of frequently asked questions and common errors before opening a GitHub Issue.

---

### ❌ Error: "Please use your own number" or Owner Commands aren't working.
**Cause:** The bot does not recognize your phone number as the owner.
**Solution:** 
1. Open `config.js`.
2. Look at the `global.owner` line.
3. Make sure your number is entered **without** the `+` sign or any spaces/dashes. (e.g., `['919947121619']`).
4. Restart the bot for the changes to apply.

---

### ❌ Error: "Sticker command not working" or "Require FFmpeg"
**Cause:** The bot relies on a background tool called FFmpeg to convert videos and images into WebP sticker formats.
**Solution:**
You need to install FFmpeg on your host machine.
* **Windows:** Download FFmpeg, extract it, and add the `bin` folder to your system's Environment Variables (PATH).
* **Linux / VPS:** Run `sudo apt update && sudo apt install ffmpeg -y` in your terminal.
* **Cloud (Heroku/Render):** You must add the `ffmpeg` buildpack to your app settings before deploying.

---

### ❌ Error: The Bot randomly disconnected or won't scan the QR code.
**Cause:** WhatsApp sometimes invalidates Web sessions, or the encryption keys in your local database got corrupted.
**Solution:**
1. Stop the bot.
2. Delete the `session` folder inside your bot's directory. (This will force the bot to log out).
3. Start the bot again.
4. Scan the new QR code that appears in the terminal.

---

### ❌ Error: ".ai" or ".gpt" command isn't working
**Cause:** The AI command relies on external public APIs which can sometimes go down or get rate-limited.
**Solution:**
Ensure you have set up a personal Gemini or OpenAI API key in your `config.js` file. Refer to the [Configuration](Configuration) Wiki page for instructions on how to get a free API key.

---

### 💬 The bot doesn't reply to anyone except me!
**Cause:** The bot is currently in "Private" mode.
**Solution:**
Send the command `.mode public` in any WhatsApp chat to instantly switch the bot to public mode, or change `global.WORKTYPE = 'public'` inside `config.js` and restart.

---

### 💬 How do I change the bot's prefix?
**Cause:** You want to use `!` or `#` instead of `.`.
**Solution:**
As the owner, you can quickly change the prefix in WhatsApp by sending `.setprefix !` (replace `!` with your desired symbol).

---

If your issue is not listed here, please check the [Issues tab](../../issues) on GitHub!
