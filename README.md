# WhatsApp AI Agent (Gemini & ChatGPT)

Multi-turn WhatsApp AI assistant built with **Node.js** and **Baileys** (`@whiskeysockets/baileys`) supporting **Google Gemini** and **OpenAI ChatGPT**. Reads incoming WhatsApp messages, preserves per-chat conversation history, and replies automatically.

**Portfolio:** [brian-maroa-portfolio.vercel.app](https://brian-maroa-portfolio.vercel.app)

---

## Features

- **Dual AI Provider Support:** Configurable via environment variables (`AI_PROVIDER=gemini` or OpenAI).
- **Multi-Turn Conversation Memory:** Tracks recent message history per sender (`src/memory.js`) for contextual responses.
- **Persistent WhatsApp Session:** Multi-file Baileys auth (`useMultiFileAuthState`) with QR-code pairing via `qrcode-terminal`.
- **Self-Reply Loop Guard:** Caches sent message IDs (`sentMessageIds`) to avoid infinite reply loops.

---

## Tech Stack

- **Runtime:** Node.js (ES Modules)
- **WhatsApp Protocol:** `@whiskeysockets/baileys`
- **AI SDK:** `openai` (compatible with Gemini & OpenAI endpoints)
- **Utilities:** `dotenv`, `pino`, `qrcode-terminal`

---

## Project Structure

```text
src/
├── index.js    # Baileys WhatsApp socket, QR pairing & message listener
├── ai.js       # AI prompt & response generation
├── config.js   # Environment configuration & validation
└── memory.js   # Per-sender conversation history
```

---

## Quick Start

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file and add your API key:
   ```env
   AI_PROVIDER=gemini
   GEMINI_API_KEY=your_gemini_key_here
   GEMINI_MODEL=gemini-2.5-flash
   ```
3. Start the agent:
   ```bash
   npm start
   ```
4. Scan the terminal QR code on your phone (`WhatsApp -> Linked Devices -> Link a Device`).
