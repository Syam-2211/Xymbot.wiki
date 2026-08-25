# ⚙️ Configuration Guide
Before running Xymbot, you need to configure the bot to recognize you as the owner and set up necessary API keys for advanced features like AI.
All primary settings are located in the `config.js` file in the root directory of the bot.
---
## 📝 Basic Settings
Open `config.js` in any text editor and look for these lines:
```javascript
global.owner = ['919947121619'] // Replace with your WhatsApp number (Include country code, no +)
global.ownerName = '🤍⃞𝄟ꪶ𝐒͢ʏ᪳ᴀ͓ᴍ͎ ͢𝐒ᴇ͓ꪳʀ͎𖦻⃞🍓' // Your display name
global.botName = '🕊🦋⃝♥⃝ѕиєнα🍁♥⃝🦋⃝🕊' // The bot's display name
global.WORKTYPE = 'public' // Set to 'private' if you only want the bot to reply to you
Important: When entering your phone number in global.owner, do not include the + sign, spaces, or dashes.


## 🧠 Setting Up AI (Gemini / OpenAI)
/To use the .ai command, you must provide an API key. We recommend Google Gemini because it offers a very generous free tier.

1. Using Google Gemini (Recommended & Free)
Go to [Google AI Studio](https://aistudio.google.com/apikey).
Sign in with your Google Account.
Click Create API Key and copy the generated key (it starts with AIzaSy...).
Paste the key into your config.js file:
javascript
global.GEMINI_API_KEY = 'AIzaSyXXXXXXXXXXXXXXXXXXXXX'
2. Using OpenAI (ChatGPT)
If you have a paid OpenAI account with available credits, you can use GPT-3.5/GPT-4 instead.

Go to [OpenAI API Keys](https://platform.openai.com/api-keys).
Create a new secret key and copy it.
Paste the key into your config.js file:
javascript
global.OPENAI_API_KEY = 'sk-proj-XXXXXXXXXXXXXXXXXXXXX'
(Note: If you provide both keys, the bot will attempt to use OpenAI first, and will automatically fall back to Gemini if your OpenAI quota runs out).

## 🗄️ Database & Settings
Xymbot uses a lightweight local JSON database to remember group settings (like anti-link, welcome messages, etc.).

javascript
global.db = { data: { chats: {}, users: {} } }
You generally do not need to touch this line. If you ever need to completely reset the bot's memory of all groups, you can delete the database.json file that gets automatically generated when the bot runs.

## 🔄 Applying Changes
Whenever you make a change to config.js, you must restart the bot for the changes to take effect!

If running in a normal terminal: Press Ctrl + C, then type npm start.
If running via PM2: Type pm2 restart sneha-bot / xymbot.