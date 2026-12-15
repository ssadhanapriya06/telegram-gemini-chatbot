# AI-Powered Telegram Chatbot (`@Kim97_bot`) with n8n & Google Gemini

An automated, context-aware Telegram assistant (**[@Kim97_bot](https://t.me/Kim97_bot)**) built with **n8n** and **Google Gemini**. It listens for incoming Telegram messages in real time, maintains per-user conversation history via a sliding context window, and sends intelligent replies back to the chat.

## Architecture

```text
┌──────────────────┐     ┌───────────────────────────┐     ┌──────────────────────────┐
│ Telegram Trigger │────▶│         AI Agent          │────▶│ Telegram: Send a Message │
│ (On New Message) │     │ (Prompt + Session Memory) │     │    (Reply to Chat ID)    │
└──────────────────┘     └─────────────┬─────────────┘     └──────────────────────────┘
                                       │
                         ┌─────────────┴─────────────┐
                         ▼                           ▼
              ┌─────────────────────┐     ┌─────────────────────┐
              │ Google Gemini Model │     │    Simple Memory    │
              │    (Chat LLM)       │     │ (Sliding Window: 5) │
              └─────────────────────┘     └─────────────────────┘
```
<img width="1745" height="801" alt="agent" src="https://github.com/user-attachments/assets/8e5f05d0-d348-4f36-80a7-a1c7380bd711" />


## Features
- **Real-Time Webhook Trigger:** Uses the n8n Telegram Trigger node to capture incoming messages immediately.
- **Google Gemini Integration:** Powered by the Google Gemini Chat Model for natural, conversational responses.
- **Per-User Conversation Memory:** Uses n8n's Simple Memory node keyed by Telegram `chat.id` with a 5-interaction sliding context window so the bot remembers recent turns in each chat.
- **24/7 Cloud Execution:** Deployed as a published n8n Cloud workflow for continuous availability.

## Prerequisites
- An [n8n](https://n8n.io/) instance (n8n Cloud or self-hosted)
- A Telegram Bot Token created via [@BotFather](https://t.me/BotFather)
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

## Setup & Import Guide

1. **Clone this repository:**
   ```bash
   git clone [https://github.com/ssadhanapriya06/telegram-gemini-chatbot.git](https://github.com/ssadhanapriya06/telegram-gemini-chatbot.git)
   cd telegram-gemini-chatbot
   ```

2. **Import the workflow into n8n:**
   - Open your n8n dashboard and create a new workflow.
   - Click the **`...`** menu in the top-right corner and select **Import JSON** (or **Import from File**).
   - Select `telegram-gemini-ai-chatbot.json`.

3. **Configure Credentials:**
   - **Telegram Trigger & Send a text message:** Open both nodes, create a new **Telegram API** credential, and paste your `@BotFather` access token.
   - **Google Gemini Chat Model:** Open the node, create a new **Google Gemini (PaLM) API** credential, and paste your Gemini API key.

4. **Publish & Test:**
   - Click **Publish** in the top-right corner of the n8n editor.
   - Open Telegram and send a message to your bot to verify live replies and multi-turn memory.

## Tech Stack
- **Workflow Orchestration:** n8n
- **LLM:** Google Gemini
- **Messaging Platform:** Telegram Bot API
