# WhatsApp AI Agent

Automated WhatsApp customer-reply agent built with **Node.js**, **Baileys** (`@whiskeysockets/baileys`), and **Google Gemini** (`gemini-2.5-flash`).

## Features

- QR-code terminal pairing (`qrcode-terminal`) with persistent multi-file session state (`useMultiFileAuthState`)
- Per-sender conversation memory (`MAX_HISTORY = 10` exchanges) for contextual replies
- Customizable assistant behavior via `prompt.txt`
- Automatic reconnection handling for dropped sessions

## Tech Stack

- Node.js
- `@whiskeysockets/baileys`
- `@google/generative-ai` (`gemini-2.5-flash`)
- `dotenv`, `pino`, `qrcode-terminal`

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file with your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key
   ```
3. Start the agent and scan the QR code under **WhatsApp -> Linked Devices**:
   ```bash
   npm start
   ```