# 📜 Xymbot Command Reference

This is the complete list of commands available in the bot. 
*(Note: Replace `.` with your actual prefix if you changed it in settings).*

---

## 🛡️ Admin & Group Commands
*These commands only work inside a WhatsApp Group, and some require the bot or the user to be a Group Admin.*

* `.kick @user` - Remove a user from the group.
* `.promote @user` - Make a user a group admin.
* `.demote @user` - Remove admin rights from a user.
* `.mute` / `.close` - Close the group (Only Admins can send messages).
* `.unmute` / `.open` - Open the group (Everyone can send messages).
* `.invite` / `.link` - Get the group invite link.
* `.antilink on/off` - Enable/disable anti-link protection.
* `.antidelete on/off` - Enable/disable anti-delete protection.
* `.welcome on/off` - Toggle welcome messages for new members.
* `.goodbye on/off` - Toggle goodbye messages.
* `.setwelcome <text>` - Set a custom welcome message.
* `.setgoodbye <text>` - Set a custom goodbye message.
* `.ginfo` / `.gsettings` - View current group security/greeting settings.
* `.tagall` - Tag everyone in the group.
* `.hidetag` - Tag everyone secretly (without long lists).
* `.warn @user` - Issue a warning to a group member.
* `.autoclose <hours>` - Schedule the group to close automatically.
* `.autopen <hours>` - Schedule the group to open automatically.

---

## 📥 Downloaders
*Download media from various platforms directly into WhatsApp.*

* `.play <song name>` - Search and download audio from YouTube.
* `.video <video name>` - Search and download video from YouTube.
* `.instagram <link>` (or `.ig`, `.insta`) - Download Instagram reels or posts.
* `.facebook <link>` (or `.fb`) - Download Facebook videos.
* `.tiktok <link>` - Download TikTok videos without watermarks.
* `.vv` - Download/recover a "View Once" media message.

---

## 🎨 Tools & Converters
*Manipulate media and text.*

* `.sticker` (or `.s`) - Convert an image or video to a WhatsApp sticker.
* `.toimg` - Convert a sticker back into a normal image.
* `.take <packname> | <author>` - Steal/rename a sticker with your own name.
* `.tomp3` - Convert a video or voice note into an MP3 audio file.
* `.toblack` - Keep the audio of a video but turn the video screen black.
* `.fancy <text>` - Generate fancy fonts for your text.
* `.trt <language code> <text>` - Translate text to a specific language (e.g., `.trt en Bonjour`).
* `.tts <text>` - Convert text to speech.
* `.jid` - Get the unique WhatsApp JID of the chat or a tagged user.
* `.whois @user` - Get information about a WhatsApp user.

---

## 🎧 Audio Effects
*Reply to any audio or voice note with these commands to apply effects:*

* `.bass` - Add Bass Boost to audio.
* `.underwater` - Make audio sound like it's underwater.
* `.chipmunk` - Make audio sound like a chipmunk.
* `.robot` - Make audio sound like a robot.
* `.slow` - Slow down the audio.

---

## 🧠 AI Commands
*Interact with Artificial Intelligence.*

* `.ai <question>` (or `.gpt`, `.gemini`) - Chat with Google Gemini / ChatGPT.
* `.aigen <prompt>` - Generate images using AI.

---

## 👑 Owner & Settings Commands
*These commands are restricted to the bot owner.*

* `.menu` / `.fullmenu` - Display the bot's interactive menu.
* `.mode` - Switch the bot between Public and Private mode.
* `.sudo` / `.addsudo` / `.delsudo` - Manage users who have owner privileges.
* `.settings` - Open the interactive settings dashboard.
* `.setprefix <prefix>` - Change the bot's command prefix.
* `.setbotname <name>` - Change the bot's display name.
* `.setownername <name>` - Change the owner's display name.
* `.setowner <number>` - Change the owner's phone number.
* `.block @user` - Block a user from using the bot.
* `.blockchat` - Stop the bot from responding in the current chat.
* `.unblockchat` - Re-enable the bot in the current chat.
* `.join <link>` - Make the bot join a group via an invite link.
* `.ping` - Check the bot's response latency.
* `.runtime` / `.alive` - Check how long the bot has been running.
* `.restart` - Reboot the bot.
* `.owner` - Get the owner's contact card.