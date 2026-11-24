# Welcome to the XYMBOT (Sneha Bot) Wiki!

**XYMBOT** (🕊🦋⃝♥⃝ѕиєнα🍁♥⃝🦋⃝🕊) is an enterprise-grade, modular, plugin-powered WhatsApp Multi-Device assistant built on `@whiskeysockets/baileys`. It provides automated group moderation, universal media downloading across 13+ services, AI vision & generation tools, Ultra HD canvas logo makers, interactive multiplayer games, and customizable mention responses.

---

## ⚡ Quick Navigation

| Wiki Page | Description |
| :--- | :--- |
| [Commands List](Commands-List) | Comprehensive index of all 127+ commands with arguments & permissions |
| [Configuration & Customization](Configuration-&-Customization) | Guide to `.env`, `config.js`, auto-mentions, and dynamic menu styles |
| [Deployment Guide](Deployment-Guide) | Run locally, on VPS (PM2), Docker, Railway, or Render |
| [Troubleshooting & FAQ](Troubleshooting-&-FAQ) | Fix pairing issues, FFmpeg dependencies, canvas, and anti-ban limits |

---

## 🌟 Architecture Highlights

* **Modular Plugin System**: Every feature is an isolated plugin in `/plugins/`, enabling dynamic reloading and zero-downtime additions.
* **Anti-Ban Protection Engine**:
  * Command burst rate-limiting (maximum 4 commands per 10 seconds per user).
  * Auto-cooldown on mass mentions (`.tagall` and `.hidetag` capped at safe member quotas with 45s intervals).
  * Safe mention reply interval (8 seconds per chat) preventing automated flood bans.
* **Multi-Platform Universal Downloader**:
  * Unified `.dl <url>` engine auto-detects and extracts content from TikTok, Instagram, Facebook, Twitter/X, Pinterest, MediaFire, Spotify, YouTube, Threads, Mega, SoundCloud, Videy, and Sfile.
* **Ultra HD Canvas Graphics**:
  * Over 50 unique styles (`.neon`, `.fire`, `.cyber`, `.dragon`, etc.) rendered via `@napi-rs/canvas` and Pixabay photo backdrops.
* **Anti-ViewOnce Recovery**:
  * Seamless unwrapping of modern WhatsApp ephemeral stubs (`viewOnceMessage`, `viewOnceMessageV2`, `viewOnceMessageV2Extension`, audio voice notes, text).
* **Multi-Style Dynamic Menu**:
  * 9 rotating visual designs (Hydro, Nano, Ourin, Alya, Yori, Velynbot, Queen Anita, Trinity, Maochan).
  * 3 interactive delivery methods (Button list, rich card with newsletter context, and image banner text).

---

## 👤 Author & Support
* **Developer**: Syam Ser (複| xʏᴀᴍツ)
* **GitHub**: [github.com/Syam-2211](https://github.com/Syam-2211)
* **WhatsApp**: [wa.me/919947121619](https://wa.me/919947121619)