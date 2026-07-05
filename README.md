# n8n Automation Basics — Workshop Lab Materials

Participant materials for the internal 2-hour n8n workshop.

## Contents

| File | Purpose |
|------|---------|
| `index.html` | Self-paced lab guide (open the GitHub Pages URL) |
| `Daily_Hacker_News.json` | Lab 1 finished workflow — HN digest → Gemini summary → Telegram |
| `Budget.json` | Lab 2 finished workflow — financial tracker + budget alerts (Mistral OCR bonus) |

## Importing a workflow

In n8n: **⋮ menu** (top-right of the canvas) → **Import from File** → pick the JSON.
Then reconnect your own credentials (Telegram, Google Sheets, Gemini, Mistral) and
replace `YOUR_CHAT_ID` in the Telegram nodes with your own chat ID.

## Prerequisites

- n8n account (Cloud trial or internal instance)
- Telegram bot token (@BotFather → /newbot)
- Your own copy of the budget sheet (link in the lab guide)
- Gemini API key (aistudio.google.com) · Mistral API key (console.mistral.ai, Lab 2 bonus)
