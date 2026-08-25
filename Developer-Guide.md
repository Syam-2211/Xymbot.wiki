# 🧑‍💻 Developer Guide

Want to build your own custom commands for Xymbot? This guide will show you how our plugin system works.

Xymbot uses a dynamic plugin loader. Any `.js` file added to the `plugins/` directory is automatically loaded when the bot starts.

---

## 🏗️ The `cmd()` Wrapper

We use a custom `cmd()` wrapper located in `command.js` to easily register new commands. It handles prefixes, descriptions, and automatically adds your command to the interactive `.menu`.

### Basic Plugin Template

Here is the exact template you should use when creating a new file inside the `plugins/` folder (e.g., `plugins/mycommand.js`):

```javascript
const { cmd, commands } = require('../command');

cmd({
    pattern: "hello",             // The trigger word (e.g., .hello)
    alias: ["hi", "hey"],         // Alternative triggers
    react: "👋",                  // Emoji the bot reacts with when triggered
    desc: "Says hello back",      // Description shown in the menu
    category: "general",          // Which menu category it belongs to
    filename: __filename          // Always required
},
async(conn, mek, m, { from, q, reply, isOwner }) => {
    try {
        // Your logic goes here
        reply("Hello! How are you doing today? 😊");
        
    } catch (e) {
        console.log(e);
        reply("❌ An error occurred!");
    }
});

---
## 📦 Understanding the Context Object

Notice the variables we pull from the context object in the function signature: async(conn, mek, m, { from, q, reply, isOwner }). Here is what those variables do:

conn: The main Baileys socket object. You can use this for advanced functions like conn.sendMessage().
mek: The raw message object from Baileys.
m: The formatted message object (easier to read).
from: The JID (WhatsApp ID) of the current chat or group.
q: The text the user sent after the command (e.g., if they send .hello John, q will be "John").
reply(text): A shortcut function to quickly reply to the user.
isOwner: A boolean (true or false) that checks if the sender is the bot owner.

---
## 🖼️ Working with Media
If you want your plugin to download an image or video that the user replied to (e.g., a sticker maker), you can use the m.quoted.download() helper:

javascript
// Check if the user replied to an image
if (m.quoted && m.quoted.type === 'imageMessage') {
    // Download the image to the local /tmp folder
    let mediaPath = await m.quoted.download();
    
    // ... Do something with the image file ...
}
---
## 🔄 Live Reloading
Xymbot is designed so that handler-style plugins will automatically clear their cache when the bot connects. However, for cmd() style plugins, it is highly recommended to restart the bot (npm start or pm2 restart sneha-bot) whenever you create or edit a file to ensure the command is registered to the menu properly!
