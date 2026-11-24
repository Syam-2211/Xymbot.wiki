# ❓ Troubleshooting & Frequently Asked Questions

### Q1: How do I link the bot to WhatsApp?
When you start the bot with `npm start`, you can link using:
* **Terminal QR Code**: Open WhatsApp > Linked Devices > Link a Device > Scan QR.
* **Pairing Code**: Enter your phone number in the terminal prompt to receive an 8-character pairing code directly inside WhatsApp.

---

### Q2: Why are `.vv` (view-once) media failing to download?
Modern WhatsApp stubs expire quickly once viewed on mobile devices.
* Make sure you reply to the View-Once message as soon as it arrives using `.vv`.
* The bot automatically handles `viewOnceMessageV2`, `viewOnceMessageV2Extension`, ephemeral wrappers, voice notes, and text view-once.

---

### Q3: Why does `.logo` say `@napi-rs/canvas` is needed?
The logo engine uses high-performance hardware canvas rendering.
If your platform doesn't have pre-built binaries, install it:
```bash
npm install @napi-rs/canvas --save
```
*Note: If canvas is not installed, the bot will automatically fall back to an online generation API.*

---

### Q4: How does Anti-Ban Shield work?
To protect your account from WhatsApp automated rate-limit detection:
1. **Command Cooldown**: Non-owner users cannot send more than 4 commands in 10 seconds.
2. **Mention Throttling**: Auto-mention responses have an 8-second cooldown per chat.
3. **Mass Mention Protection**: `.tagall` and `.hidetag` enforce a 45-second delay between uses.