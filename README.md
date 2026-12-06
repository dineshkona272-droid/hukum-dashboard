# HUKUM DASHBOARD

A starter web dashboard for managing **official Discord bot accounts**. It includes admin-created User/Reseller accounts, per-account bot limits (up to 500), encrypted bot-token storage, bot server/voice-channel discovery, voice join/leave, per-bot voice connection isolation, uploaded audio playback controls, account password resets, and one-click announcements.

## Important limits in this starter
- The maximum is **500 bots total per account**, with the admin setting each User/Reseller limit. The owner admin starts with a limit of 500. The configured `OWNER_USERNAME` / `OWNER_PASSWORD` pair is synchronized at startup as the admin recovery login. Admins can also reset user/reseller passwords from Account Control.
- Audio playback supports uploaded MP3/WAV/OGG/M4A files. YouTube page URL extraction is deliberately not included; the URL endpoint explains that a YouTube page is not a direct audio stream.
- Volume is capped at 100% to reduce hearing risk. This starter does not include extreme gain, siren/blast presets, timed announcement loops, or bulk message blasting.
- Announcements are one message per click, with mention parsing disabled. The bot must have Send Messages permission in the selected channel.
- Bots must be official Discord bot accounts. Do not use user-account tokens or self-bots.

## Run locally
1. Install Node.js 20 or newer.
2. Extract the ZIP and open a terminal in this folder.
3. Run `npm install`.
4. Copy `.env.example` to `.env`.
5. Generate secrets:
   - `JWT_SECRET`: a long random secret.
   - `TOKEN_ENCRYPTION_KEY`: exactly 64 hexadecimal characters (32 random bytes).
6. Set `OWNER_USERNAME` and a strong `OWNER_PASSWORD` in `.env`.
7. Run `npm start` and open `http://localhost:3000`.

Example key generation:
- Linux/macOS: `openssl rand -hex 32`
- Node: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`

## Render deployment
- Create a **Node** Web Service from the repository.
- Build command: `npm install`
- Start command: `npm start`
- Add environment variables from `.env.example` in Render.
- Set a persistent disk mounted at `/opt/render/project/src` (or adjust database path) so `hukum.db` and uploaded files survive restarts. Do not commit `.env`, database files, or bot tokens to GitHub.

## Discord bot setup
For each bot, create an application in the Discord Developer Portal, add a Bot, copy its bot token, and invite it to your server with only the permissions it needs:
- View Channels
- Connect
- Speak
- Send Messages (only if announcements are enabled)

The bot must be able to see the relevant server and voice/text channels. Enable no privileged intents unless a feature requires them.

## Security notes
- Tokens are encrypted at rest using AES-256-GCM and are never sent back to the browser.
- Use HTTPS in production, a strong unique admin password, and a persistent encrypted database backup.
- If the encryption key is lost, saved bot tokens cannot be decrypted.
- This is a starter project, not a security audit. Review it before exposing it publicly.
