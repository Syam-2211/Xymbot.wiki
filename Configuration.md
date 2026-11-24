# ⚙️ Configuration & Customization Guide

## 1. Environment Variables (`.env`)

```env
# Pairing and Connection
SESSION_ID=                     # Leave blank for terminal QR code / Pairing Code
PORT=8000                       # Web health check port

# Bot Credentials
BOT_NAME=🕊🦋⃝♥⃝ѕиєнα🍁♥⃝🦋⃝🕊   # Display name of the bot
OWNER_NUMBER=919947121619       # Owner phone number (country code without +)
OWNER_NAME=Syam Ser             # Owner display name
PACKNAME=✪⃝⸸ꜛꪶ͢𝐒𝐘͔𝐀𝐌 𝐒𝐄𝐑͢ꫂꜜ™       # Sticker pack metadata
PREFIX=.                        # Command prefix (e.g. . or ! or #)
WORKTYPE=public                 # Access mode: public | private | sudo
SUDO=919947121619               # Comma-separated sudo numbers

# Security & Behavior
AUTO_READ_STATUS=true           # Automatically view contact status updates
ANTI_DELETE=true                # Capture deleted messages in chats
ANTI_LINK=false                 # Global anti-link default
AUTO_REACT=false                # Automatic emoji reactions
```

---

## 2. Auto-Mention Reply (`.cmention`)

### How to Configure:
* **Set Text Reply**:
  ```text
  .cmention set Hello there! I am currently busy, please leave a message.
  ```
* **Set Media Reply (Voice Note, Video, Photo, Sticker, Document)**:
  1. Reply to any media message in chat.
  2. Type `.cmention set`.
* **View Current Reply**:
  ```text
  .cmention get
  ```
* **Delete Custom Reply**:
  ```text
  .cmention del
  ```
* **Set Random Media Pool Mode**:
  ```text
  .cmention type audio   # Audio voice notes only
  .cmention type video   # Round video / videos only
  .cmention type both    # Random audio or video
  ```
* **Test Mention Function**:
  Type `.me` in any DM or group chat. The bot tags itself and immediately triggers your configured response.

---

## 3. Dynamic Menu Customization

### Visual Styles (`.setmenu <style>`):
1. `hydro` (Default aesthetic with border frames)
2. `nano` (Tech monospace style)
3. `ourin` (RPG character status layout with EXP, Level, Mana)
4. `alya` (Minimalist cute Japanese style)
5. `yori` (Multi-device clover theme)
6. `velynbot` (Crystal purple theme)
7. `queen anita` (Royal crown layout)
8. `trinity` (System tree directory navigation)
9. `maochan` (Cyber-shrine layout)

### Delivery Methods (`.setmenumethod <method>`):
* `button`: Interactive WhatsApp list menu with category buttons.
* `card`: Document card layout with official newsletter attribution and high-resolution thumbnail.
* `text`: Classic image banner with formatted markdown text and accompanying theme audio.