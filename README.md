# Automation Bot — Personal AI Telegram Assistant

A personal AI automation bot connected to my own Telegram account. When someone sends a message to my account, the bot thinks with AI and replies automatically on my behalf.

## How it works

1. A message arrives on my Telegram account.
2. The bot reads the incoming message.
3. The message is sent to the **Gemini API**, which generates a thoughtful reply.
4. The bot sends the AI-generated reply back automatically.

## Features

- Connected directly to a personal Telegram account (not a separate bot account)
- Automatic AI replies to incoming messages
- AI "thinking" powered by Google's Gemini API
- Built as a personal automation tool to handle messages when I am busy or offline
- Per-person memory — the bot remembers each person separately

## Memory system

The bot has a two-layer memory stored in a Neon (PostgreSQL) database:

- **Short-term memory** — recent conversation context for each person, so replies stay coherent within a chat. It has a storage limit: when a conversation grows too long, old messages are automatically deleted so the database never fills up. After a very long conversation the bot may forget small details — just like a person would.
- **Long-term memory** — important facts about each person are extracted and kept permanently, so even after short-term memory is cleaned up, the bot still remembers what matters.

## Tech stack

- **Language:** Python
- **AI:** Google Gemini API
- **Platform:** Telegram
- **Database:** Neon (PostgreSQL) — per-person short-term + long-term memory
- **Deployment:** Vercel

## Why I built it

I wanted a personal assistant that could keep conversations going on my own Telegram account even when I am not holding my phone. This project combines Python automation with a modern LLM API — the same combination I use for backend tools and bots.
