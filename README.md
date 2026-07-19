# Telegram Gmail Assistant 

An AI-powered email assistant built with **n8n**, **Google Gemini**, **Gmail**, and **Telegram**.

Instead of manually searching through your inbox, simply send a message to your Telegram bot in plain English. Jarvis will search your Gmail, summarize emails, answer questions about your inbox, and label emails for later review—all through a conversational interface.

---

## ✨ Features

- 🔎 Search Gmail using natural language
- 🧠 AI-powered email summarization
- 📰 Summarize newsletters into concise bullet points
- 📅 Understand relative timeframes like:
  - Today
  - Recent
  - This week
- 🏷️ Mark emails with a **To Review** label
- 💬 Telegram chat interface
- 🧠 Conversation memory for follow-up questions
- ⚡ Fast responses powered by Google Gemini

---

---

# Workflow Overview

The workflow follows this pipeline:

```
Telegram
    │
    ▼
Telegram Trigger
    │
    ▼
AI Agent (Google Gemini)
    │
    ├── Gmail Search Tool
    ├── Gmail Label Tool
    └── Conversation Memory
    │
    ▼
Telegram Response
```

The AI agent determines which Gmail tool to call based on your request, retrieves the relevant emails, summarizes them, and sends the result back through Telegram.

---

# Prerequisites

Before importing the workflow, you'll need:

- n8n (self-hosted or n8n Cloud)
- A Google account
- A Gmail account
- A Google Gemini API key
- A Telegram Bot created with BotFather

---

# Setup

## 1. Import the Workflow

Import the provided JSON file into your n8n instance.

After importing, some nodes will display **Missing Credentials**. This is expected since credentials are not included in the exported workflow.

---

## 2. Configure Credentials

Reconnect credentials for the following nodes:

### Telegram Trigger

Create or select a Telegram credential connected to your bot.

---

### Send a Text Message

Use the **same Telegram credential** used by the trigger.

---

### Google Gemini Chat Model

Create a Google Gemini credential using your own API key.

---

### Gmail Search Tool

Authenticate your Gmail account using Gmail OAuth2.

---

### Gmail Apply Review Label Tool

Use the same Gmail OAuth credential as above.

---

# 3. Create a Gmail Label

The workflow expects a Gmail label named:

```
To Review
```

Create this label inside Gmail if it doesn't already exist.

Then open the **gmail_apply_review_label** node and replace the placeholder label ID with your own Gmail label ID.

---

# 4. Customize Newsletter Senders (Optional)

Inside the AI Agent's system prompt you'll find a section similar to:

```text
newsletter1@example.com
newsletter2@example.com
newsletter3@example.com
```

Replace these placeholder email addresses with the newsletter senders you actually subscribe to.

For example:

```text
newsletter@substack.com
updates@beehiiv.com
hello@example.com
```

This helps the assistant quickly identify newsletters when you ask for:

- "Summarize today's newsletters"
- "Any recent AI newsletters?"
- "Show me this week's newsletters"

You can remove this section entirely if you don't need newsletter-specific behavior.

---

# 5. Customize the Assistant (Optional)

The AI Agent's system prompt controls the assistant's behavior.

You can modify it to:

- Change the assistant's personality
- Add new Gmail workflows
- Change default search windows
- Add additional tools
- Customize response formatting

---

# 6. Activate the Workflow

Enable the workflow.

Open Telegram and send your bot a message.

Example:

```
Summarize today's newsletters.
```

You're ready to go.

---

# Tech Stack

- **n8n**
- **Google Gemini**
- **Gmail API**
- **Telegram Bot API**

---

# Security

This repository **does not include**:

- Gmail OAuth tokens
- Google API keys
- Gemini API keys
- Telegram Bot tokens

After importing the workflow, you'll need to connect **your own credentials** before it can be used.

---


Feel free to modify, improve, and use this workflow in your own projects.
