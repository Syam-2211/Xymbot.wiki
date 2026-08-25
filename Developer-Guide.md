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